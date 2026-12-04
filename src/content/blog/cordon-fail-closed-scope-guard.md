---
title: 'Cordon: A Fail-Closed Guardrail for Authorized Security Tooling'
description: 'How I built a scope enforcement layer where no scan can reach an out-of-scope host — even via DNS rebinding, URL parser differentials, or a direct socket — and every decision lands in a tamper-evident audit chain.'
pubDate: 'Dec 04 2026'
tags: ['Security', 'TypeScript', 'Architecture', 'Audit', 'DNS']
---

Every pentest tool starts with a scope document and ends with someone explaining how a scanner touched a host nobody authorized. Usually it isn't malice. It's a redirect, a shared CDN IP, a wildcard that resolved somewhere unexpected, or a subdomain that started pointing at a production box between the day you scoped the engagement and the day you ran the scan.

[Cordon](https://github.com/0xfirewalldev/Cordon) is my attempt to make that failure mode structurally impossible rather than procedurally discouraged. It's a security engagement platform: you define a scope, a second person approves it, tools run inside that scope, and every authorization decision and connection attempt is written to a hash-chained audit log.

The whole system is built around one sentence from the README:

> no security tool can connect to an out-of-scope target — even via DNS rebinding, URL parser differentials, unapproved scope changes, or direct socket bypasses — and every decision and connection attempt is recorded in a tamper-evident audit log.

That sentence is the design constraint. Everything below is what it forced.

## The shape of the problem

The naive implementation of "only scan what's in scope" is a check at the top of the tool:

```ts
if (scope.allows(target)) {
  await fetch(target); // ...and hope
}
```

That check loses to at least four things:

1. **Time of check vs. time of use.** The name resolves to an in-scope IP when you check, and an out-of-scope one when the socket opens.
2. **Parser differentials.** The scope checker and the HTTP client disagree about what the URL means.
3. **Scope drift.** The approved scope says `*.staging.example.com`; someone approves a new, wider version and nobody notices the old one is still in force.
4. **Bypass.** A tool imports `net` directly and never calls your checker at all.

So the architecture is: one decision point, evidence-backed approvals, IP pinning instead of name resolution, and a network layer that physically can't reach anything else.

## One place that says yes

Cordon is an npm workspaces monorepo (`apps/web` plus ten `packages/*`, TypeScript strict, ES2022). Every package is a single-purpose piece, and the authorization logic lives in exactly one function: `gate.check()` in `@scope-guard/gate`.

Its contract is written into the source, because the ordering is the security property:

```ts
/**
 * Fail-closed by construction: `allowed: true` is returned only after
 *   1. the request is well formed,
 *   2. the scope belongs to the engagement and is its latest approved version,
 *   3. the target (and every resolved hop) passes `evaluate`, and
 *   4. the decision was written to the audit log.
 * Anything else, including any exception, is a denial. This function never throws.
 */
```

Point 4 is the one people skip. In Cordon, the audit append happens **before** the caller is told `allowed: true`. If the append fails, the answer is `allowed: false` with `audited: false` — and a denial that could not be recorded is itself the signal to alert on, not a reason to proceed.

The gate also refuses to throw. Every failure path — malformed request, unparseable target, engagement mismatch, missing approval, a resolver timeout, a store error — collapses into a denial with reasons, so a caller can't `try/catch` its way into an action. Pre-conditions are all collected rather than short-circuited, so the audit record lists every reason a request failed, not just the first one.

## Scope as content-addressed data

A scope version in Cordon is a list of `include`/`exclude` rules with a `[notBefore, notAfter)` window. Rules are typed by target kind:

```ts
export const RawRule = z
  .object({
    id: Id,
    targetType: TargetType,
    effect: Effect,
    pattern: z
      .string()
      .min(1, 'Rule pattern is required')
      .max(1024, 'Rule pattern cannot exceed 1024 characters'),
    // absent = any; an empty array is invalid so it can't be misread
    toolClasses: z
      .array(ToolClass)
      .min(1)
      .max(ToolClass.options.length)
      .optional(),
    ports: z
      .array(z.number().int().min(1).max(65535))
      .min(1)
      .max(100)
      .optional(),
    protocols: z.array(Protocol).min(1).max(Protocol.options.length).optional(),
    notes: z.string().max(500, 'Notes cannot exceed 500 characters').optional(),
  })
  .strict();
```

Note the comment on `toolClasses`: absent means "any", but an empty array is rejected so it can never be misread as "none". That's the fail-closed habit showing up in the schema. `ToolClass` is the lever that keeps a rule approved for `active-intrusive` work from being satisfied by a lighter `active-light` probe like `http-head`.

The important design decision is that the scope version is **content-addressed**. The hash covers the scope's content — not its id, not its creation time:

```ts
const FORMAT_TAG = 'scope-guard.scope.v1\n';

export function computeScopeHash(scope: HashableScope): string {
  const content: Record<string, unknown> = { ...scope };
  delete content.id;
  delete content.createdAt;
  delete content.hash;
  return sha256Hex(FORMAT_TAG + canonicalJson(content));
}
```

Two things are doing work here. The `FORMAT_TAG` prefix means a record can never verify under two different serialization formats — if the hashed field set changes, the version bumps and old hashes stop validating. And `canonicalJson` is a purpose-built serializer that throws on anything ambiguous (`NaN`, `Infinity`, `bigint`, `Date`, `Map`, `Set`, sparse arrays, cycles, accessors) instead of silently producing a string that two different values could share.

`engagementId` is inside the hash, so an approval can't be replayed against a different engagement. Rules are hashed as written, in order, so the hash identifies exactly what a human approved — reordering or rewording a rule makes a new hash.

## Two people, and the audit log is the source of truth

The two-person rule is the part I'd defend hardest in review. A scope version can't be enforced until a **different** human actor appends a `scope_version_approved` record. And that approval isn't stored in a separate `approved: true` column — it's derived by replaying the engagement's audit chain:

```ts
function isValidApprover(creator: Actor, approver: Actor): boolean {
  if (approver.kind !== 'user') return false;
  return !(creator.kind === approver.kind && creator.id === approver.id);
}
```

Because approval state is folded out of the verified chain, there's no second source of truth to desync. The fold also keeps only the **most recent** valid approval, so approving a new version retires the old one — you can't accidentally roll back to a more permissive scope. And a duplicate `scope_version_created` for the same hash can't overwrite the original creator, otherwise a colluding second account could launder a self-approval.

If the chain can't be read, `latestApprovedHash()` throws, and the gate treats a throw as "not approved". Fail closed, all the way down.

## Making DNS rebinding useless

This is the core of Cordon, and it's where most tools give up.

For an active tool with a hostname target, resolution is mandatory (`RESOLUTION_REQUIRED`). The gate then evaluates **every CNAME hop and every resolved A/AAAA IP** independently against the compiled scope — not just the final answer. A name that resolves through an out-of-scope CNAME is denied even if the terminal IP happens to be allowed.

If the decision is `allowed: true`, the gate pins the result for the caller:

```ts
/**
 * Pin the connection to these addresses and nothing else. For a name
 * target they are the resolved IPs (use the name only for SNI / Host);
 * for an IP target, that IP; for a passive tool with no lookup, empty.
 */
readonly ips: readonly string[];
```

From there the host-side `ConnectionBroker` puts the exact `(ip, port)` pairs into a per-run `EgressProxy` allowlist, and the proxy refuses to resolve anything. Its target parser only accepts IP literals with an explicit port:

```ts
export function parseConnectTarget(rawTarget: string): ParsedProxyTarget {
  const parts = splitAuthority(rawTarget);
  if (parts === null) {
    return { ok: false, reason: 'INVALID_TARGET' };
  }

  const port = parsePort(parts.portStr);
  if (port === null) {
    return { ok: false, reason: 'INVALID_TARGET' };
  }

  const parsed = parseIp(parts.host);
  if (parsed === null) {
    // Valid-looking authority with a non-IP host (e.g. a domain name).
    return { ok: false, reason: 'NON_IP_TARGET' };
  }
  // ...
}
```

A hostname arriving at the proxy is `NON_IP_TARGET`, then `NOT_IN_ALLOWLIST` from the allowlist itself. As defence in depth, the proxy's outbound `http.request` calls pass `lookup: noDnsLookup`, so if a name ever did slip through, Node's resolution fails with `EDNS_DISABLED` rather than answering. Meanwhile `PinnedClient` keeps the original hostname for TLS SNI and the `Host` header, so servers still serve the right vhost — it just dials the pinned IP through a `CONNECT` tunnel.

The result: the DNS answer that was authorized is the only one that can be reached. Rebinding after the check changes nothing, because nothing downstream ever asks DNS again.

That pinning is also why `apps/web` can enforce role and status at the API boundary — a `tester` can only start a run on an `active` engagement, and the run's `scope_version_hash` is recorded with it, so the report can prove which approved scope was in force.

## An audit log you can't quietly rewrite

A hash chain is easy to describe and easy to get subtly wrong. Each record carries `seq`, `timestamp`, `prevHash`, and `hash`, and starts from a genesis `prevHash` of sixty-four zeros. The hash covers **every field except `hash`**:

```ts
export function computeRecordHash(record: UnsignedRecord): string {
  const hashable: Record<string, unknown> = { ...record };
  delete hashable.hash;
  return sha256Hex(FORMAT_TAG + canonicalJson(hashable));
}
```

Excluding by name rather than allowlisting fields means a field added to the record schema later is covered automatically instead of silently becoming tamperable. `verifyChain` checks seq continuity, `prevHash` linkage, timestamp monotonicity, and each hash — and it can be told an `expectedHead`, which is what makes truncation and rewrite detectable rather than invisible.

Detecting truncation needs an anchor outside the database, so there's a second mechanism: an append-only checkpoint file where each head is signed with HMAC-SHA256 over `engagementId:seq:hash:timestamp`, with an optional hook to push the same entry to WORM storage or a remote syslog. Verification passes the last anchored head as `expectedHead`. If someone deletes the tail of the chain, the anchor disagrees.

The audit layer also redacts for display without redacting the stored record — `redactRecord()` is presentation-only, so the chain still verifies while exported reports don't spill internal detail.

## Making the kernel agree

Application-layer enforcement is only as good as the process's cooperation. A tool that opens its own socket isn't asking the proxy for permission.

Cordon's `infra/` directory handles that with primitives: `net-isolate.sh` wraps a runner in `unshare --user --map-root-user --net` so the child has no external interfaces or routes at all; a non-root `node:26-slim` runner image carries `iptables` and `iproute2`; and `egress-iptables.sh` sets a default-deny `OUTPUT` policy that permits only established/related packets plus loopback TCP to the proxy and broker ports, rejecting everything else with `icmp-port-unreachable`.

Tools run under `buildSandboxEnv()`, which builds the child environment from scratch — host secrets aren't filtered out, they're never copied in. It injects `PATH`, `HTTP_PROXY` / `HTTPS_PROXY` / `ALL_PROXY` (with the per-run proxy token embedded in the URL), an empty `NO_PROXY`, and the scoped proxy and broker coordinates, and it throws if a caller tries to override any of those protected variables through `extraEnv`.

## What I'd be honest about

The README calls out two limitations and I'd rather they stay in the README than get discovered in a report:

- **Unisolated `kind: 'process'` sandboxing is experimental.** Without netns or `iptables`, enforcement degrades to cooperative proxy environment variables — which is a convention, not a boundary.
- **The allowlist enforces IP and port, not path or vhost.** A permitted `(ip, port)` can reach any path on any virtual host served from that address. Path-level scope rules are enforced by the gate on each request, not by the network layer, so the proxy is a floor and not the whole story.

And one framing point that matters legally as much as technically: `computeScopeHash` is an integrity check, not authentication. Anyone who can write a scope version can compute its hash. The claim "this hash was approved" comes from the `scope_version_approved` audit record and the two-person rule — the hash only binds the approval to exact content.

## What this changed about how I build

Building Cordon moved my default. Now, when a system makes a security decision, I ask four questions in order: where is the single decision point, what happens on exception, what did the check actually observe versus what will be used later, and where's the record. The last one is the one I used to skip, and it's the one that turns an incident into a postmortem instead of an argument.

The repo is open at [github.com/0xfirewalldev/Cordon](https://github.com/0xfirewalldev/Cordon) — 164 files across ten packages plus the `apps/web` dashboard (eleven npm workspaces), Vitest suites in nine of the ten packages including fake-DNS helpers for the rebinding paths, and `npm run typecheck --workspaces --if-present` to keep the whole thing honest.
