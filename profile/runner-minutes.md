# How many GitHub Actions minutes does a pull request use?

A green check after 12 minutes can mean 48 minutes of runner time. If four jobs start together and each runs for 12 minutes, you wait for the slowest one and pay for all four. With coding agents pushing new commits throughout the day, measure both numbers before changing runners.

## A public example you can repeat

On December 14, 2026 we sampled the latest 30 completed runs from [cli/cli](https://github.com/cli/cli/actions) using [gh-cost v1](https://github.com/skipbox-dev/gh-cost/releases/tag/v1). It reads GitHub run and job metadata. It sends no report to Skipbox.

```sh
gh extension install skipbox-dev/gh-cost
gh cost --repo cli/cli --days 7 --max-runs 30 --max-jobs-pages 45 --json
```

GitHub returned a count of 1,107 completed runs in the window. Our 30-run sample contained 47 timed jobs and 65 rounded job minutes. Five jobs overlapped at the peak. Just one workflow, Issue Triage (skills-driven), accounted for 20 of the 65 minutes. The latest 30 will change as new jobs finish.

Only 38 jobs matched our standard Linux classification. Those 47 rounded minutes cost $0 on this public repository. We left nine jobs out of the pricing calculation. A sample this small can tell you where to look next. For a monthly total use your billing report. [Check the sample totals](cli-sample.json).

## A private repository with four concurrent tests

Here is a separate, synthetic 30-day example you can run offline.

```sh
gh cost --demo --included-minutes 3000
```

| Input | Amount |
| --- | ---: |
| Workflow runs | 720 |
| Parallel jobs per run | 4 |
| Minutes per job | 12 |
| Total job minutes | 34,560 |
| Included minutes allocated to this repository | 3,000 |
| Paid minutes | 31,560 |

At the [standard GitHub-hosted Linux x64 rate](https://docs.github.com/en/billing/reference/actions-runner-pricing) of $0.006/min, the estimate is $189.36. [Skipbox L](https://skipbox.dev/pricing?ref=gh-report) runs four 4 vCPU, 16 GB jobs at once for $149/month. At equal runtimes the difference is $40.36, before any other discounts or costs. If 10,000 minutes remain available, GitHub's estimate falls to $147.36. Use the allowance remaining after your other repositories.

The same 720 runs can behave very differently if two pull requests land together. Eight jobs arriving at the same time on four slots take two batches, or 24 minutes of test time before startup. Use the [parallel job calculator](https://skipbox.dev/guides/skipbox-pricing-matrix-jobs?jobs=8&duration=12&target=24&ref=gh-report-matrix#calculator) to try a different target.

## Which change should you test first?

Check whether the busiest workflow reruns tests on superseded commits. Compare job minutes per merged change and time to the last required check. Keep deployment jobs separate. For a runner comparison, run one representative test on the same commit, once cold and again warm. Compare completed test counts as well as elapsed time.

[Check your own usage report locally in the browser](https://skipbox.dev/tools/github-actions-cost?ref=gh-report-csv) or [add an optional weekly summary to GitHub Actions](https://github.com/skipbox-dev/gh-cost/blob/main/ACTION.md).
