# [Skipbox](https://skipbox.dev/?ref=github-profile)

**Your own warm GitHub Actions runner at a flat monthly price.** Minutes are unlimited, there are no usage charges, and Docker layers and package caches stay on your machine between jobs.

[Skipbox](https://skipbox.dev/?ref=github-profile) · [Pricing](https://skipbox.dev/pricing?ref=github-profile) · [Docs](https://docs.skipbox.dev/quickstart) · [Cost calculator](https://skipbox.dev/tools/github-actions-cost?ref=github-profile)

## Find your most expensive GitHub Actions workflow

[Run a local cost audit](https://github.com/skipbox-dev/gh-cost) with GitHub CLI and Python 3.9+. The demo runs offline. Omit `--demo` in your checkout to inspect your repository with your GitHub login. No Skipbox account required.

```sh
gh extension install skipbox-dev/gh-cost
gh cost --demo --included-minutes 3000
```

[See a public sample and a private cost example](https://github.com/skipbox-dev/.github/blob/main/profile/runner-minutes.md) · [Add a weekly GitHub job summary](https://github.com/skipbox-dev/gh-cost/blob/main/ACTION.md) · [Audit CI with Claude Code or Codex](https://github.com/skipbox-dev/skills/tree/main/skills/github-actions-cost-audit)

## Move a job in one line

```yaml
jobs:
  build:
    runs-on: skipbox   # was: ubuntu-latest
```

Install the Skipbox GitHub App on a GitHub organization or a personal account, change `runs-on`, and the job runs on Skipbox. Everything else in the workflow stays as it is. Skipbox can also open the pull request that changes the `runs-on` lines for you.

## Plans

| Plan | Price a month | CPU · memory · disk | Largest `runs-on` label |
| --- | --- | --- | --- |
| S | $39 | 4 vCPU · 16 GB · 80 GB | `skipbox` |
| M | $79 | 8 vCPU · 16 GB · 160 GB | `skipbox-8x16` |
| L | $149 | 16 vCPU · 32 GB · 320 GB | `skipbox-16x32` |

- Unlimited minutes on every plan. Hold any number of plans in any mix, and their concurrent jobs add up.
- Jobs at once, in 4 vCPU jobs: S 1, M 2, L 4. A job that doesn't fit waits in your account's queue, at no charge.
- Free trial: plan S for 7 days, one job at a time, with no minute cap. A card starts it; unless you cancel before it ends, it goes on at $39 a month ([Free trial](https://docs.skipbox.dev/trial)). Adding plans during the trial ends it immediately and charges for S and the added plans that day.

For eight independent six-minute jobs on `runs-on: skipbox`, plan L runs four at once. Two batches take 12 minutes of test time, plus startup and queue time. [Estimate the time and monthly price for your matrix](https://skipbox.dev/guides/skipbox-pricing-matrix-jobs?ref=github-profile#calculator) and share the result with your team.

[Four concurrent 8 vCPU jobs](https://skipbox.dev/guides/skipbox-pricing-matrix-jobs?ref=github-profile&cpu=8&jobs=4&duration=10&target=10&parallel=4#calculator) with 16 GB each fit two L plans ($298/month) or four M plans ($316/month). Use `runs-on: skipbox-8x16`. [Move a single test from Depot or Blacksmith](https://skipbox.dev/guides/migrate-from-depot-and-blacksmith?ref=gh-profile-switch) and compare the same commit before switching more jobs.

## What a job gets

- **Kept between jobs:** The checkout and build output, Docker images, layers and build cache, npm, pip, Go, Gradle and Cargo caches; the tool cache that `setup-*` actions fill.
- **Wiped after every job:** runner and Git credentials, the runner user's processes, containers, and credential files such as `~/.npmrc`.
- **A fresh VM, deleted after the job,** for pull requests from forks, or for every job if you turn on "Clean every job".
- Ubuntu 24.04 on x64 with Docker, Node 22 and Python 3.12. Up to 6 hours per job.
- Linux x64 jobs in public and private repositories. macOS, Windows and Arm jobs stay where they run today.

## Track record

From November 12 to December 13, 2026 Skipbox ran 37,530 jobs for accounts other than Fluxenic's, and in 99.6% of them no Skipbox machine failed during the job. The security model on one page, with how to report a vulnerability: [Security overview](https://docs.skipbox.dev/security). How jobs are kept apart: [VM isolation](https://docs.skipbox.dev/isolation). What the apps can and can't do: [GitHub App permissions](https://docs.skipbox.dev/permissions).

## Why teams move

For private repositories, GitHub charges for standard hosted runner usage beyond your included allowance. With Skipbox, choose how many jobs can run at once and pay a fixed monthly price for those runners.

- [Flat-price GitHub Actions runners](https://skipbox.dev/guides/flat-price-github-actions-runners)
- [GitHub Actions cost calculator: work out your bill](https://skipbox.dev/guides/github-actions-cost-calculator)
- [Jobs stopped by a spending limit: get CI running today](https://skipbox.dev/guides/github-actions-spending-limit-job-not-started)
- [Are GitHub self-hosted runners free?](https://skipbox.dev/guides/are-github-self-hosted-runners-free)
- [GitHub Actions runners compared](https://skipbox.dev/compare/github-actions-runners-compared)
- [GitHub Actions pricing changes in 2026](https://skipbox.dev/blog/github-actions-pricing-changes-2026)

## For coding agents

[skipbox-dev/skills](https://github.com/skipbox-dev/skills) teaches Claude Code, Codex and other agents to move a repository's jobs to Skipbox. Every page on skipbox.dev and docs.skipbox.dev is also served as Markdown: see [llms.txt](https://skipbox.dev/llms.txt).

## Show your team where CI runs

If you run your tests on Skipbox, copy this optional badge into your README. It identifies your runner provider. GitHub’s own workflow badge shows the build result.

```markdown
[![CI on Skipbox](https://img.shields.io/badge/CI-Skipbox-2147D5)](https://skipbox.dev/?ref=gh-readme-badge)
```

## Contact

hello@skipbox.dev · [Support](https://skipbox.dev/support) · Skipbox is run by [Fluxenic Inc.](https://skipbox.dev/company), Tokyo.
