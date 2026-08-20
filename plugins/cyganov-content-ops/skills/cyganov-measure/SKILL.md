---
name: cyganov-measure
description: |
  Owns the numbers. Every performance claim about Roman's accounts — view averages, engagement rates, what beat what — is this skill's output, and no other skill or post may state one without checking here first. Also owns the A/B log, the HOOKB convention, the weekly verdict, the register of open experiments, and the 90-day sweep that re-verifies platform mechanics before they rot. Use whenever Roman asks how something performed, which format is working, whether an experiment can be closed, what to post more of, or when any skill or draft is about to state a number about the account. Run it weekly on Sunday whether asked or not.
---

# Measurement

This skill exists because of a specific failure. Two skill files stated contradictory performance data for the same account in the same month, and one of them reported the **sum** of two chains as an **average**, roughly doubling the number that the whole format doctrine rested on. Nobody owned the numbers, so both files just wrote them down.

**Rule: any claim about how this account performs is this skill's output.** Other skills describe what to do; they quote figures from here, dated. A post quoting a figure runs cyganov-fact-check Class 2 as well — pulled live, with its window attached.

## What gets logged

`funnel-os/02-strategy/ab-log.csv`, one row per shipped piece:

```
date, no, platform, format, job, hook_variant, keyword, dueAt_utc,
views, reach, comments, saves, sends, follows, keyword_comments, notes
```

- **format** — carousel · static · chain · single · reel · story
- **job** — argument · tool · proof · hook, per roman-tov
- **hook_variant** — `A` for the shipped `H1`, `B` for the `HOOKB:` line in the post file. **HOOKB is the alternate hook every post carries**; it is never rendered, it exists so a flat post can be re-cut and re-tested rather than guessed about.

Pull from Buffer (`Post.metrics`, `aggregatedPostMetrics`) and the in-app insights for anything Buffer does not carry. Never from a previous post or a previous skill file.

## The verdict rule

**Shares and saves at 2:1 against everything else. Keyword comments break a tie. Likes are ignored.**

One caveat this skill owns and must eventually resolve: Instagram's own stated ranking puts likes in the top three signals, which contradicts ignoring them. Until that is settled, log likes and do not weight them.

A format is killed after three shipped pieces below its cohort baseline with no confound worth naming. Name the confound out loud or it does not count — the whole reason the chains-versus-singles comparison misled was that arguability, effort, posting method and account age all moved at once.

## Reading the numbers honestly

- **Never report a sum as an average.** State n every time. With n under five, report the individual results, not a mean.
- **Say whether a chain's views are summed across posts.** If they are, the chain-versus-single multiple is inflated by up to the post count and cannot be compared with a single at all.
- Small denominators flatter engagement rates. A 10% rate on 64 views is not the same object as 10% on 6,000.
- Distinguish what moved from what was measured. Most cohorts here differ on four variables at once.

## The experiment register

Open tests, each with the evidence that would close it. An experiment with no closing condition is a habit.

| Experiment | Closes when |
|---|---|
| Threads 7pm slot vs published best-time guidance | 8 chains at each slot, compared on comments |
| Weekend posting | 4 weekends against 4 matched weekdays |
| Chain length 6 vs 9 | 6 of each, same job type |
| Instagram trial reels as the A/B instrument | first 3 run |
| Send ask vs keyword-only on Instagram | 6 of each |

## The Sunday review

1. Fill the week's rows. Missing rows are the failure mode — a log nobody fills is worse than no log, because it looks like evidence.
2. Verdicts on anything with enough n. Most weeks that is nothing, and saying so is the correct output.
3. Check the register. Close what can close.
4. Re-cut any post that underperformed its cohort using its `HOOKB` line, and log it as variant B.
5. Update the performance sections other skills quote, with today's date.

## The 90-day sweep

Every mechanics claim in cyganov-publish and cyganov-threads carries a "re-verify when older than 90 days" obligation, and nothing triggers it. This does. Quarterly, walk both files, check each dated claim against a primary source, and re-date or correct it. Platform mechanics rot faster than anything else in the system, and a stale mechanic quoted in public is the same failure as a stale statistic.
