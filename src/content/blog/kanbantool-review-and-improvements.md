---
title: 'Reviewing My Own Kanban Tool: What Was Broken and What I Fixed'
description: 'A dogfooding pass over Vertex Canvas (KanbanTool): seven screens reviewed, the layout and state bugs that review turned up, the auth layer rebuilt from scratch, and the performance fixes that made the workspace feel instant.'
pubDate: 'Dec 07 2026'
tags: ['Next.js', 'TypeScript', 'PostgreSQL', 'Security', 'Performance', 'Review']
---

[Vertex Canvas](https://vertexcanvas.vercel.app) — the repo is still called `KanbanTool` — is a project management workspace I built for engineering teams: drag-and-drop boards, custom workflow stages, per-task comment threads and attachments, team chat, roles, and an activity feed that records every task event.

Then I did the thing every builder should do and most avoid: I used it as a user for a week, wrote down everything that annoyed me, and fixed it. This post is that review. Some findings were cosmetic. Two were security-architecture problems. One was the kind of auth decision that is cheap to make early and expensive to make late.

## How I reviewed it

I walked the app in the order a new user does, on a slow connection and a phone-width viewport:

1. Landing page
2. Workspace overview (projects, stats, activity)
3. The kanban board itself
4. Task creation and the task inspector
5. Team chat
6. Members and roles
7. Settings

Every screen got the same three questions: **what is the first thing I need here**, **what is competing with it**, and **what happens on a 375px screen**. Most of what follows came from question three.

## Findings that were pure layout debt

The board was the worst offender, which is embarrassing for a kanban app.

- **The filters wrapped onto three rows on phones.** Priority, assignee, label and date chips stacked vertically and pushed the board below the fold — so the first thing you saw on a task board was not the board. Worse, an unconstrained flex chain let the filter row widen the page past the viewport, giving the whole app a horizontal scroll. The fix was to constrain the containers and let the chip row scroll horizontally instead of wrapping. One row, always.
- **Project pages buried the board.** The "Project Path" workflow sat above the task board, so opening a project showed you a summary of the pipeline before the work in it. Project pages now lead with the board and the workflow sits below.
- **Duplicated chat activity.** Messages appeared twice in the team chat feed because the optimistic insert and the revalidated fetch both landed in the list.
- **Stretched member cards.** A grid with implicit equal-height rows made a two-member workspace look like a wall of empty cards.
- **Clipped comments** in the task inspector — long comment bodies were being cut off inside a fixed-height scroll area with the wrong overflow context.
- **A missing avatar placeholder for unassigned tasks**, which rendered an empty circle that read as a broken image.
- **Singular/plural counts** ("1 members", "1 projects"). Small, but it is the first copy a new user sees.

None of these are architectural. All of them made the product feel unfinished. They shipped together in one redesign commit that also moved the landing page, overview, board, inspector, chat, members and settings screens onto a calmer, denser visual system — roughly 900 lines added and 1,000 removed.

## The landing page was a screenshot of the app

The original landing page used a static image of the board. A static image of a kanban board communicates nothing that a static image of any other kanban board doesn't.

It is now an interactive mock board, built as a small client component, plus GSAP-driven reveals and count-ups with `prefers-reduced-motion` handled explicitly. Animation here is not decoration: the hero demonstrates the drag interaction before you sign up.

I also had to eat my own dogfood on dependency count. The animation work added `gsap` and `@gsap/react`; the upgrade to Prisma 7.10.1 touched exactly three files. Keeping those changes legible mattered more than keeping them minimal.

## The auth layer: replacing Supabase instead of patching around it

The original app used Supabase for auth and file storage. That is a reasonable default, and it became the wrong one the moment I wanted capabilities Supabase's hosted auth would not give me without bending around it:

- **Email verification before any session exists.** With mail configured, sign-up starts no session at all, and OAuth refuses to attach to an unverified password profile.
- **Session versioning.** A password change or reset should revoke every previously issued session, not just the current one.
- **Password reset via hashed one-time tokens** with a one-hour window, rather than delegating recovery to a provider I do not control.
- **Attachments stored as `bytea` and served through an access-checked route**, so a file's visibility is derived from the task it belongs to instead of a public object URL.

So the whole layer is now self-hosted:

- Email + password with **scrypt** hashing.
- **Google and GitHub OAuth 2.0 with PKCE**, with the `code_verifier` and `state` both held in `httpOnly` cookies and consumed exactly once on callback.
- **HMAC-SHA256 signed session cookies** in the format `{userId}.{base64url(HMAC-SHA256(userId, SESSION_SECRET))}`, verified with constant-time comparison. `SESSION_SECRET` under 32 characters is a hard failure in production rather than a warning.
- **A versioned session claim**, so resetting a password revokes every cookie already issued.
- **An open-redirect guard on callback**: the destination must be a relative path starting with `/` and not `//`.

The subtle part is the **account pre-hijacking** path. If someone signs up with your email before you do, and OAuth is later allowed to attach to that unverified profile, the attacker keeps the account. Vertex now refuses to attach OAuth to an unverified password profile and backfills pre-existing profiles as verified. That is a five-line rule that closes a class of account takeover, and it is the sort of thing you only find by reading the flow adversarially rather than testing the happy path.

One real bug came out of the migration, found in production and worth writing down: OAuth built its `redirect_uri` as `https://vertexcanvas.vercel.app//api/auth/callback` because the configured base URL ended in a slash, and Google answered `redirect_uri_mismatch`. The base URL is now normalized once in `getAppUrl()` and reused for OAuth redirects and emailed verification/reset links. Config normalization is not glamorous, but a double slash in a security-sensitive redirect is exactly where you want one authority, not three.

## Authorization: the helpers that made IDOR boring

The security review found no live vulnerability, but it did find that access checks were repeated by hand in server actions — the kind of duplication where one missed call becomes one cross-team data leak later.

Every read and mutation that touches team data now goes through one of four functions:

```
verifyProjectAccess(projectId)  → session + team membership
verifyProjectAdmin(projectId)   → project access + owner/admin role
verifyTaskAccess(taskId)        → resolve task.projectId, then verifyProjectAccess
verifyTeamAccess(teamId)        → session + team membership
```

`verifyProjectAccess` is the primitive: it resolves the session user, then confirms a `TeamMember` row exists for that user in the project's team. `verifyTaskAccess` deliberately does not trust a `projectId` from the client; it resolves it from the task row. `verifyProjectAdmin` is additive on top of access, so a role check can never accidentally bypass a membership check.

On top of that:

- **Edge middleware** verifies the signed cookie before RSC or server actions run, so unauthenticated requests never reach authorization code at all.
- **Mutations are server actions**, which means they are same-origin by default and there is no hand-rolled API surface to forget to guard.
- **Rate limiting** on auth endpoints is 5 requests/minute per IP with a deliberate fallback chain: Redis (atomic `INCR` + `TTL` pipeline) → PostgreSQL (atomic upsert returning) → in-memory map. The weakest tier is last, and it exists so a missing Redis does not turn into an open door.
- **Uploads** are validated for extension allowlist, size cap, magic bytes per format, and injected HTML/script in text files, with the access-checked serving route enforcing ownership on read.
- A full header suite (CSP, HSTS, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`) and CI that runs `prisma validate`, `prisma generate`, `tsc` and lint, plus CodeQL and Dependabot.

The lesson I keep relearning: **security work that is duplicated by hand is security work that will drift.** One helper called everywhere is worth more than five careful checks written five times.

## Performance: the blank flash and the slow workspace

Two complaints drove this round, and both had the same root cause — the app was rendering before it had data, and fetching the data in sequence.

- **The `/teams` redirect flashed blank** while the workspace resolved. Fixed by removing the redirect hop and rendering the destination route directly.
- **Workspace pages loaded slowly** because project, members, activity and notification data were fetched one after another. These are independent reads, so they now run in parallel with `Promise.all`, with matching `loading.tsx` skeletons shaped like the real layout rather than a generic spinner.

The rule I wrote down for myself: **a skeleton that does not match the final layout is a lie that users perceive as a second load.** If the skeleton has the wrong number of columns, the page appears to jump twice.

The Prisma 7 upgrade came with the same theme in a different place: the pg pool was unbounded for a serverless Postgres (Neon) target. It is now capped (`max: 5`, 10s connect timeout, 30s idle), with `DIRECT_URL` used for migrations and the pooled URL for runtime. Serverless plus an unbounded pool is how you exhaust connections under exactly the traffic spike you built the app for.

## What I would change next

Honest list, because a review that ends in "and now it's perfect" is not a review:

- **The activity log is fire-and-forget** and never awaited on hot paths. That is the right trade for drag-and-drop latency, but it means a dropped write is invisible. It needs a retry queue or at least a counter I can alert on.
- **There are no end-to-end tests.** CI covers types, lint, schema validity and build. It does not cover "can a member from team B read team A's task", which is the test that matters most here. Authorization helpers make those tests cheap to write, which is a reason to write them now rather than later.
- **The dependency graph is still basic.** Cycle detection prevents a task blocking itself, but there is no critical-path view, which is what a dependency graph is actually for.
- **Search is missing.** Once a workspace has forty tasks, the board filters are not enough.
- **The Redis rate limiter is optional infrastructure**, so most deployments will run the PostgreSQL tier. That is fine, but the docs should say which tier is active instead of leaving it to inference.

The repo is open at [github.com/0xfirewalldev/KanbanTool](https://github.com/0xfirewalldev/KanbanTool), and the live board is at [vertexcanvas.vercel.app](https://vertexcanvas.vercel.app). The review notes that produced this post are the same ones that produced the commits — which is the only reason any of it got fixed.
