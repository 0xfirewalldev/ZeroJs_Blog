---
title: 'LeakLens: A Secret Scanner That Never Uploads Your Secrets'
description: 'Why I built a zero-upload secret scanner with 37 detectors, one framework-free core shared by a browser playground, a zero-dependency CLI and a GitHub Action — and the detector-noise problems that decided the whole pipeline.'
pubDate: 'Dec 07 2026'
tags: ['Security', 'TypeScript', 'React', 'DevSecOps', 'Secrets', 'CLI']
---

A leaked credential is the cheapest way to lose a company. It almost never happens through a clever attack. It happens because someone copies a staging `.env` into a commit, a webhook URL ends up in a README, or a service-role key gets pasted into a support thread.

Secret scanners already exist, and the good ones are heavy to install while the fast ones want your source code. That trade is the whole reason [LeakLens](https://leaklens-psi.vercel.app) exists:

- **Zero upload.** The playground runs the entire engine in the browser tab — no account, no network request, no log.
- **Zero dependencies.** The CLI is one bundled file: `node leaklens.js .` and you are done.
- **One rule file.** Every detector is about ten lines in `src/core/rules.ts`, so adding a provider is a first-PR-sized task.
- **A redacted copy, not just a warning.** Every finding ships with a shareable version of the input.

The repo is at [github.com/0xfirewalldev/leaklens](https://github.com/0xfirewalldev/leaklens). Here is what building it taught me about scanners — mostly that detection is the easy half and noise rejection is the product.

## The architecture is one sentence

The core is deliberately framework-free and pure TypeScript: rules, entropy, scanning and scoring. No DOM, no Node APIs. That single decision is why the browser, the CLI and the test suite can share it without a build matrix:

```
src/
  core/          engine — rules, entropy, scan, scoring (no DOM, no Node)
  web/           React playground (imports the same core)
  cli/           argument parsing, tree walk, ANSI/JSON reporting
test/            vitest suite: detectors, false positives, redaction, scoring
action.yml       composite GitHub Action
samples/         fabricated fixtures used by CI
```

Three delivery surfaces, one engine. If a detector fires in the browser but not in CI, that is a bug in the wiring, not in two divergent implementations — and that is a class of bug I have paid for before.

## A scan is five stages, and the order is the design

The naive scanner is "regex the file, print matches". That version is unusable in a real repo because it cries wolf on every `example` string and every `AKIAXXXXXXXXXXXX` placeholder. LeakLens runs five ordered stages:

1. **Match.** Each rule is a regex. Named providers run before generic heuristics so a specific hit is never shadowed by a generic one.
2. **Reject noise.** Placeholders (`your_api_key_here`, `AKIAXXXXXXXXXXXXXXXX`, `changeme`, `$ENV_VAR`, `process.env.X`) and low-entropy values are dropped before they become findings.
3. **Collapse.** A secret nested inside a larger detected secret is reported once, not twice. Otherwise a database URL with an embedded password produces both a `DATABASE_URL` finding and a password finding for the same bytes.
4. **Score.** Critical 34, high 16, medium 6, low 2, capped at 100 and mapped to a letter grade.
5. **Redact.** The middle of every secret is masked while the host and key prefix stay readable, so the report is safe to share.

Stage two and three are the ones that decide whether anyone keeps the tool installed. A scanner that reports eleven findings on a clean config gets muted in a week, and a muted scanner is worse than none because it manufactures confidence.

The score deserves a caveat that is in the README, not buried: it is a **prioritization aid, not a CVSS**. Two critical findings do not mean "twice as bad as one".

## What it actually detects

37 detectors across the categories that leak in the wild:

| Area | Examples |
| --- | --- |
| Cloud | AWS access key + secret, GCP service accounts, Google API keys, Azure storage keys, DigitalOcean, Cloudflare |
| Source control & CI | GitHub PATs (`ghp_`, `github_pat_`), GitLab PATs, npm, PyPI, Docker Hub |
| Payments & commerce | Stripe secret/restricted keys, Shopify admin tokens |
| AI providers | OpenAI, Anthropic, Hugging Face, Replicate, Groq |
| Email & messaging | SendGrid, Mailgun, Mailchimp, Resend, Slack tokens + webhooks, Discord webhooks, Telegram bots, Twilio |
| Databases & auth | Postgres/MySQL/Mongo/Redis URLs with passwords, Supabase service-role JWTs, private key blocks, bearer tokens |
| Heuristics | High-entropy `secret` / `api_key` / `token` assignments, high-entropy passwords |

The heuristic tier is the risky one, which is why it runs last. It is also why there is an entropy floor: without it, every minified bundle in the repo becomes a finding.

## The CLI contract is exit codes

A scanner in CI is a build step, so its behaviour in failure has to be as designed as its behaviour in success:

| Exit | Meaning |
| --- | --- |
| `0` | Clean scan |
| `1` | Findings at or above `--fail-on` |
| `2` | Bad arguments |

That `2` matters more than it looks. Without it, a typo in a flag becomes a clean scan, and a CI gate that silently passes on a typo is a gate that does not exist. The same logic drives the Action's inputs (`paths`, `fail-on`, `max-size`), which builds the scanner from source on first run — so there is no published package to trust and no version drift between the Action and the CLI.

A run looks like this:

```
leaklens v0.1.0 · 37 detectors · 1 files · 0.5 KB · 5ms

samples/leaky.env
  CRITICAL  Database URL with password       :4  Zq7········9wK
  └ Rotate the database user's password — the URL grants direct access to your data.
  DATABASE_URL=postgres://app_user:Zq7········9wK@db.prod-gh.internal:5432/app
  HIGH      High-entropy secret assignment   :5  b7f3········1b3c0
  └ Confirm what this value unlocks, rotate it, and load it from a secret store.
  JWT_SIGNING_SECRET=b7f3········1b3c0
  MEDIUM    High-entropy password assignment :6  Qw8r········X0cV
  MEDIUM    JSON Web Token                   :7  eyJh········zS8U

4 findings · 1 critical · 1 high · 2 medium
fail-on=critical → exit 1
```

Every value in that output is fabricated. So is everything in `samples/`, the demo and the tests.

## The decision I care most about: no network at all

The web app performs no network requests after load — no analytics, no fonts from a CDN, no error reporting. The CLI reads files and writes to stdout. That is the entire data flow.

This is not a marketing bullet. The tool's most valuable use case is scanning a file you already suspect is dangerous, often on a machine where you should not be shipping source code anywhere. "We send your code to our servers to check it" is a hard no in that moment. Making the browser path fully local is what makes the playground usable for the thing the playground is actually for.

It also means the honest limits can be stated without hedging. From the README, and I would rather they live there than be discovered in a report:

- **Pattern scanning, not secret validation.** It cannot tell a dead test key from a live production key. Nothing calls out to a provider to check.
- **Working tree only.** The CLI scans files; it does not walk git history. A secret deleted in a later commit is still in your history — use `gitleaks`/`trufflehog` for archaeology, and rotate whatever either tool finds.
- **Prose-shaped secrets are missed.** A credential pasted into a sentence without a key name or a recognizable prefix will usually slip through.
- **False positives are tuned, not eliminated.** Entropy floors cut most of them; use `--quiet` or the rule list when a repo legitimately contains token-shaped fixtures.
- **A clean scan is one control, not proof.** Rotate first, investigate second.

That last one is the sentence I want a user to remember. A green check from a pattern scanner is evidence that a specific set of regexes did not match, nothing more.

## What I would build next

The README lists the ideas I actually want:

- **stdin support** (`git log -p | leaklens -`), because scanning a diff is the highest-value place to catch a leak and the CLI currently only walks the working tree.
- **Baseline/allowlist files**, so an existing repo with known fixtures can adopt the tool without a hundred-finding first run.
- **SARIF output** for GitHub code scanning, so findings land in the Security tab instead of a log line.
- **An MCP server**, so an agent can pre-commit scan before it writes a file.

The pattern here is that the detector list is not the roadmap. The roadmap is everything that makes the scanner fit into the moment a secret is about to be committed — a diff, a baseline, an annotation, an agent hook.

## What it changed about how I build

Two habits, both about defaults rather than tools.

First: **make the safe path the local path.** If the check requires sending code somewhere, it will not be run on the machine where it matters most.

Second: **the noise budget is a feature.** The reason LeakLens has placeholder rejection, entropy floors and nested-finding collapse is not elegance — it is that a scanner people mute is a scanner that has failed, no matter how many detectors it shipped with.

Try it at [leaklens-psi.vercel.app](https://leaklens-psi.vercel.app) (nothing leaves the tab), or run `node leaklens.js .` from the [repo](https://github.com/0xfirewalldev/leaklens). Detectors are the easiest contribution: one rule, one positive test, one negative test.
