---
title: 'secret-check: Catching Leaked Secrets Before the Pull Request Merges'
description: 'How I built a GitHub Action that scans only the files a pull request changes, posts one masked comment, and fails the check when a key looks real — with one engine shared with LeakLens.'
pubDate: 'Dec 29 2026'
tags: ['Security', 'GitHub Actions', 'DevSecOps', 'Secrets', 'TypeScript']
---

A leaked key is cheap to prevent and expensive to find. Most teams find one late: after a full-repo scan, a cloud bill, or a message from a security team. The leak usually starts small. A staging `.env` gets committed. A webhook URL lands in a README. A key is pasted into a test file.

[LeakLens](https://leaklens-psi.vercel.app) already finds these keys in your browser or on your machine. But a scanner you have to run by hand is easy to forget. I wanted the check to run where the change happens: in the pull request.

That is [secret-check](https://github.com/0xfirewalldev/secret-check). It is a small, open-source GitHub Action. It scans the files a pull request changes, posts one comment with every value masked, and fails the check when a key looks real.

## Why the pull request is the right place

Most secret tools do one of two things:

1. They scan the whole repository on every push. That is slow and noisy.
2. They run only when someone remembers to start them. That is too late.

A pull request is the moment a key is about to enter the main branch. It is also the moment a reviewer is already reading the diff. A check there gives the reviewer two things: a clear list of what was found, and a failed check that blocks the merge.

secret-check looks only at what the pull request changes. It does not walk the repository. That keeps each run fast and keeps the output short enough to read.

## The comment is the product

The work does not end when a detector fires. A finding must be clear and safe to share. Here is the real comment text from a test pull request:

![secret-check comment on a pull request](https://raw.githubusercontent.com/0xfirewalldev/secret-check/main/assets/comment-demo.png)

The comment has one row per finding, with severity, file, line, detector name and a masked value. Below the table it tells the reader what to do: rotate the key, then remove it from the branch.

Three rules shape this comment:

- **Every value is masked.** You can paste the comment into a ticket without leaking the key again.
- **One comment per pull request.** New commits edit that same comment, so the thread does not fill up.
- **A clean pull request has no comment.** When a later commit fixes the leak, the action removes the old comment.

If a comment only said "secret found", the reviewer would still have to search the diff. The table ends that search.

## The five steps

On each pull request run, the action:

1. Lists the files the pull request changed.
2. Reads each file and runs the LeakLens detectors on it.
3. Drops placeholders and low-entropy values.
4. Posts one comment with the findings.
5. Fails the check when findings reach the `fail-on` level.

Steps 3 and 5 matter most. Step 3 keeps the comment trusted: a value like `your_api_key_here` or `AKIAXXXXXXXXXXXXXXXX` is not a finding. Step 5 turns the comment into a gate.

## Using it

Add one workflow file to a repository:

```yaml
name: secret check

on:
  pull_request:

permissions:
  contents: read
  pull-requests: write

jobs:
  secret-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: 0xfirewalldev/secret-check@v1
        with:
          fail-on: high
```

There is no API key and no account. The action uses the `GITHUB_TOKEN` that GitHub gives the workflow. It needs two permissions. `contents: read` lets it read the changed files. `pull-requests: write` lets it post and update the comment. Without the second one, the check result and the job log still work.

The action has five inputs:

| Input | Default | What it does |
| --- | --- | --- |
| `paths` | changed files | Files or folders to scan. Space separated. |
| `fail-on` | `high` | Lowest severity that fails the check. |
| `comment` | `true` | Set to `false` to skip the comment. |
| `max-size` | `1024` | Skip files larger than this, in kilobytes. |
| `exclude` | empty | File patterns to skip, such as `*.lock docs/**`. |

It also reads `.secret-checkignore` at the repo root, one pattern per line. That gives a team a simple way to say "these test keys are safe" in a file that reviewers can see and edit.

The action has two outputs: `findings` (the count) and `report` (a path to a JSON file with the full findings). To keep the report, add one step:

```yaml
      - uses: 0xfirewalldev/secret-check@v1
        id: scan
        with:
          fail-on: high

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: secret-check-report
          path: ${{ steps.scan.outputs.report }}
```

## Bad input must never pass

The action exits with code 1 when findings reach `fail-on`. It exits with code 2 on bad input. That second code matters more than it looks. If a typo in an input could produce a clean run, the gate would not be a gate. A typo must fail the run loudly.

## One engine, bundled on purpose

secret-check does not re-implement detection. It uses the LeakLens engine, the same code that powers the browser playground and the CLI. The engine is bundled in the action at `engine/leaklens.js` and pinned to one LeakLens commit.

That gives two benefits:

- **No download at setup.** The action does not fetch a scanner from a server at run time.
- **No drift between tools.** A detector that fires in the browser fires in the pull request too.

The trade is that the engine is a copy until I update it. A small script rebuilds the bundle from a chosen LeakLens commit, and the commit hash sits in the repository next to the bundle.

## What testing taught me

The project has 8 end-to-end tests. They run the action against a mock GitHub API, so the test suite needs no network and no real token. `npm test` runs syntax checks and the full suite. I ran the suite on a fresh clone to confirm it passes from a clean start.

One test fixture caused a surprise. I wrote a fake Stripe key to test a Stripe detector. GitHub secret scanning blocked the push. The value looked real enough to trip GitHub's own scanner. I replaced it with a fake Postgres URL, and the push went through.

That is a small lesson with a wide reach: test data must not look like a live key. A test push that fails is easy to fix. The same value in a public repo could trigger alerts for people who clone it.

## Forks and permissions

Pull requests from forks get a read-only token. The action cannot post a comment with that token. It then sends a warning, not an error, and the check still works.

If you do not want that warning, turn comments off for forks with an expression:

```yaml
      - uses: 0xfirewalldev/secret-check@v1
        with:
          fail-on: high
          comment: ${{ github.event.pull_request.head.repo.full_name == github.repository }}
```

## Honest limits

A scanner should state where it stops. Here is where secret-check stops:

- **Patterns, not live checks.** It does not call any provider to check if a key is still active.
- **No git history.** It reads the pull request, not old commits. Use [gitleaks](https://github.com/gitleaks/gitleaks) for history, and rotate the key first if one was real.
- **Prose secrets are missed.** A key written in a sentence with no key name or prefix usually slips through.
- **False positives happen.** Use `exclude` or `.secret-checkignore` for known test values.
- **A clean check is not proof.** It means the detectors did not match. It does not mean the branch is safe.

## What comes next

The README lists the ideas I want next:

- An allowlist for safe test keys.
- A severity label added to the pull request.
- A SARIF report for GitHub code scanning (SARIF is a report format that code scanning reads).
- Scanning only the added lines in a diff, so an untouched context line does not trigger a finding.

The detector list is not the roadmap. The roadmap is about fitting the check into the moment a key is about to be committed.

## Try it

- Repo: [github.com/0xfirewalldev/secret-check](https://github.com/0xfirewalldev/secret-check)
- Release: [v1.0.0](https://github.com/0xfirewalldev/secret-check/releases/tag/v1)
- Demo: [leaklens-psi.vercel.app](https://leaklens-psi.vercel.app)
- Engine: [github.com/0xfirewalldev/leaklens](https://github.com/0xfirewalldev/leaklens)

secret-check is MIT licensed. Issues with the `good first issue` label are open. If your team needs a detector or a workflow case that is not covered, open an issue and say so.
