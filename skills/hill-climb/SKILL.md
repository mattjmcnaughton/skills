---
name: hill-climb
description: Improves a codebase toward a stated objective, such as faster pages, smoother UI, or fewer network calls, by measuring it, surveying techniques ranked by expected return, and running keep-or-revert experiments until an agreed end state, round limit, or plateau. Kept wins are either fixed through /ship-ticket or written up as detailed tickets. Use when asked to hill climb, optimize toward a goal, or find and try tactical improvements for a metric.
---

# Hill climb toward an objective

Hill climbing is a loop: measure an objective, try a small change, keep it only if the measure improves beyond noise, otherwise revert, and repeat. It can stall at a local optimum, a point where no small change helps even though a larger redesign might. This skill adds an up-front survey: profile first, then try candidate techniques in order of expected return instead of at random.

This skill owns measuring, exploring, and deciding what to keep. It does not reimplement delivery: fixes go through `/ship-ticket` (or `/run-waves` for several), which owns the coding loop, review, proof, and publication. Every round needs a score from a repeatable method. Without one there is no climb, only a list of ideas.

## Set up the climb with the user

Accept an objective, such as `/hill-climb reduce API calls on the dashboard`, plus any limits the user already gave. Use `/create-worktree` for an isolated workspace, or reuse the current `.agentic/<slug>/`. On resume, read `plan.md` and `diary.md`, reconcile them with Git, and continue from the recorded round.

Work through these with the user in one conversation, proposing a concrete value for each rather than asking open questions. Record the agreed values in `plan.md`.

1. **Metric.** Turn the objective into one primary number and the exact command or script that produces it, such as "requests during a scripted dashboard load, counted from the HAR file" or "frames over 16 ms during a scripted 5-second scroll". Prefer an existing benchmark, test, or trace. If none exists, writing the measurement script is round 0. Use the judge (below) only when the user agrees that no affordable number captures the objective.
2. **Guardrails.** Checks that must not get worse: the repository gate, plus any secondary metrics the objective could trade against, such as bundle size, memory, or correctness tests for the touched path.
3. **Baseline and noise.** Run the measurement at least 5 times on the unchanged code and record the median and spread. A change counts as a win only if it moves the median by more than that spread. Lower the count only when one run is expensive, and say so.
4. **End state.** After the baseline exists, propose a target value for the metric, such as "under 12 requests" or "p95 under 200 ms". The climb stops when it reaches it.
5. **Round limit.** Propose a maximum number of rounds, default 8, where one round is one experiment. Also agree the plateau rule: stop after 3 rounds in a row without a kept win, unless the user picks another number.
6. **Mode.** `fix` ships each kept win through `/ship-ticket`; `ticket` writes each kept win up as a detailed ticket for later. Ask which the user wants and record it; the user can switch modes between rounds.
7. **Permissions.** Read the installed sibling `ship-ticket/references/run-contract.md` and follow it for external writes. By default the climb makes none: tickets stay local drafts and nothing is pushed. Ask upfront only for writes this run needs, such as creating tracker tickets or pushing fix branches, and record the answer.
8. **Local commits.** Ask once whether to checkpoint each kept experiment as a local commit on the climb branch. Either way, save each experiment's diff as a patch file.

Do not start experiments until the metric, baseline, end state, round limit, and mode are recorded.

## Survey before climbing

Find where the cost actually sits before proposing fixes: profile, trace, count, or read the code path the metric exercises. Then list candidates in `plan.md`. Each candidate is a hypothesis with:

- the change, in one sentence, and the evidence that points at it, such as a profile line, trace, or file;
- the expected effect on the metric, as a number or range;
- the effort, as small, medium, or large;
- the risk to guardrails or behavior;
- the confidence, as low, medium, or high.

Rank by expected gain times confidence divided by effort, and break ties toward lower risk. Include techniques the objective commonly benefits from, such as caching, batching, removing work, lazy loading, or indexing, but only where the survey shows they apply here. Present the ranked list to the user before the first round and take any reordering they give.

## Climb one round at a time

For each round, take the top remaining candidate:

1. Make the smallest version of the change that tests the hypothesis, on top of all previously kept wins. Keep it narrow enough that a result can be attributed to it.
2. Run the measurement the same number of times as the baseline, back to back with a fresh baseline run when conditions can drift, such as on shared machines or with warm caches.
3. Run the guardrails.
4. **Keep** the change only if the median beats the current baseline by more than the noise and every guardrail holds. Otherwise **revert** it completely. A guardrail failure reverts even a large win; log the trade-off as a candidate for the user to decide on.
5. Record the round in `diary.md` (format below). After a kept win, the new measurement becomes the baseline. Profile again, because the bottleneck moves, and re-rank the remaining candidates, adding new ones the profile reveals.

Stop when the end state is reached, the round limit is used, the plateau rule fires, no candidate remains, or the user stops the climb. When the plateau rule fires, say that the climb has likely reached a local optimum and offer `/imagine-simple` on the objective to look for a constraint whose relaxation allows a bigger move. Its suggestions become new candidates only after the user accepts them.

## Judge-scored objectives

Use this fallback only after the user agrees no measurable number fits, such as for "the settings page feels clearer". The judge must be a different agent from the one making changes, such as a fresh subagent with no access to this conversation, so the agent that wrote a change never scores it. If the client cannot start a separate agent, say so and stop instead of judging yourself.

Make the judging repeatable:

- Write a rubric with 3 to 5 criteria, each scored 1 to 5 with a one-line description of what a 1, a 3, and a 5 look like. Agree it with the user and store the full judge prompt verbatim in `plan.md`. Use the same prompt and model every round.
- Give the judge only the artifacts to compare, such as screenshots, recordings, or output, labeled A and B in an order you randomize each time. Do not tell it which is the baseline, what changed, or what you hoped for.
- Run the judge 3 times per round. Keep a change only if the candidate wins at least 2 of 3 comparisons and no criterion's median score drops. Record every score.
- Before round 1, run the judge on the baseline against itself. If it reports a clear winner between two identical inputs, the rubric is too loose; tighten it with the user before climbing.

## Hand off the wins

At the end of the session, or earlier if the user asks, hand off every kept win in the agreed mode. Wins that build on earlier ones keep their order and name the win they depend on.

In **ticket** mode, write one draft per kept win to `.agentic/<slug>/tickets/<NN>-<name>.md`, so `/ship-ticket` can take it as supplied ticket text later. Each draft contains:

- the problem, with the evidence from the survey;
- the measured before and after, the measurement command, the number of runs, and the noise;
- the proposed change and the path to its experiment patch;
- risks, guardrails checked, and anything the experiment did not cover, such as error paths;
- acceptance criteria, including the target metric value and the command that verifies it;
- an effort estimate and any dependency on another win.

Create tracker tickets only when permission covers that tracker.

In **fix** mode, invoke `/ship-ticket` for each kept win with the draft above as its ticket text, the original base revision, the experiment patch as the starting point for `/build`, and the recorded permission record. Suggest lite workflow for small, low-risk wins, with the measurement command as the lightweight before/after check, and full workflow otherwise; `/ship-ticket` asks and owns that choice. Hand several independent wins to `/run-waves` instead. Experiment code was written to test a hypothesis, so it goes through the coding loop rather than shipping as-is.

In both modes, also write candidates that were never tried as backlog drafts with their estimates, and list reverted experiments with the reason, so nobody retries them blindly.

## Records

`plan.md` holds the objective, metric and command, guardrails, baseline, end state, round limit, plateau rule, mode, permission record, judge prompt if used, and the ranked candidate list, which you update after each round. `diary.md` gets one entry per round:

```markdown
## Round 3: batch user lookups
**Status**: kept | reverted | blocked
**Hypothesis**: Batching the per-row user fetch removes N-1 requests.
**Baseline**: median 41 requests, spread 40-42, 5 runs
**Result**: median 23 requests, spread 23-23, 5 runs
**Guardrails**: gate pass; bundle size +0.2 KB
**Decision**: kept, beats noise and guardrails hold
**Patch**: .agentic/<slug>/experiments/03-batch-user-lookups.patch
**Commit**: <sha-short, if checkpointing>
**Next**: re-profiled; candidate 5 moved up
```

## Final report

Report the start and end metric, the end state and whether it was reached, rounds used out of the limit, why the climb stopped, the kept wins and where each one went (ticket draft path or `/ship-ticket` outcome), reverted experiments, remaining candidates, external writes performed, and the exact command to resume. A kept experiment is a measured result, not a shipped fix; say which wins are delivered and which are still drafts.
