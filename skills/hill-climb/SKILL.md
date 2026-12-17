---
name: hill-climb
description: Improves a codebase toward a stated objective, such as faster pages, smoother UI, or fewer network calls, by measuring it, surveying techniques ranked by expected return, and running keep-or-revert experiments until an agreed end state, round limit, or plateau. Kept wins are either fixed through /ship-ticket or written up as detailed tickets. Use when asked to hill climb, optimize toward a goal, or find and try tactical improvements for a metric.
---

# Hill climb toward an objective

Hill climbing is a loop: measure an objective, try a small change, keep it only if the measure improves beyond noise, otherwise revert, and repeat. It can stall at a local optimum, where no small change helps even though a larger redesign might. This skill adds an up-front survey, so candidates are tried in order of expected return instead of at random.

This skill owns measuring, exploring, and deciding what to keep; `/ship-ticket` owns delivery. Every round needs a score from a repeatable method; without one there is no climb, only a list of ideas.

**The metric serves the objective, not the other way around.** A change that moves the number without helping the user's outcome is not a win, even when every guardrail passes; inlining a script to save one request, for example, gives up caching on every later load. When a candidate wins mainly by exploiting how the metric is counted, leave it for the user to decide instead of keeping it.

## Set up the climb with the user

Accept an objective, such as `/hill-climb reduce API calls on the dashboard`, plus any limits the user gave. Reuse an isolated checkout the user supplies or an existing `.agentic/<slug>/`; otherwise run `/create-worktree` and continue the climb in its worktree instead of stopping for `/prep`. `.agentic/` is not committed, so include it in any handoff.

Settle setup in two passes, proposing concrete values rather than asking open questions, and record each answer in `plan.md`.

**Before measuring:**

1. **Metric.** One primary measure and the exact command that produces it, including what it counts and excludes, cache state, and when a run ends. Prefer an existing benchmark, test, or trace; if none exists, building the measurement is round 0, which does not count against the round limit. Use the judge (below) only when the user agrees no affordable number captures the objective.
2. **Guardrails.** What must not get worse: the repository's tests, behavior users rely on, and where a change could push cost instead, such as caching, payload size, API surface, or database load. Wasteful existing work is a candidate, not something to protect.
3. **Mode.** `fix` ships kept wins through `/ship-ticket`; `ticket` writes them up as detailed tickets. The user can switch between rounds.
4. **Permissions.** Follow the "Ask upfront; default to no external writes" section of the installed sibling `ship-ticket/references/run-contract.md`. By default the climb makes none: tickets stay local drafts and nothing is pushed. Leave `/ship-ticket`'s workflow choices until a fix-mode handoff.
5. **Local commits.** Whether to checkpoint each kept experiment as a local commit. Either way, save each experiment's diff as a patch.

**After the baseline and survey:**

6. **Baseline.** Measure the unchanged code enough times to know its noise, and record the runs and the rule a change must meet to count as a win. A deterministic count needs fewer runs than a timing. If the baseline differs materially from what the user described, show both and confirm the metric before climbing.
7. **End state.** Propose a target from what the survey suggests the top candidates can reach, not before seeing them. The climb stops when it reaches it.
8. **Round limit and plateau.** Propose a maximum number of experiments, default 8, and a plateau rule, default 3 rounds in a row without a kept win.

Do not start experiments until all eight are recorded.

## Survey before climbing

Find where the cost actually sits before proposing fixes: profile, trace, count, or read the code path the metric exercises. List candidates in `plan.md`, each a hypothesis with the change, the evidence that points at it, the expected effect against the current baseline, effort, risk, and confidence. Note which candidates overlap, so one that a bigger candidate would make moot does not get its own round.

Rank by expected return for the effort, break ties toward lower risk, and say in a line why each sits where it does. Present the ranked list to the user before the first round and take any reordering they give.

## Climb one round at a time

For each round, take the top remaining candidate:

1. Make the smallest version of the change that tests the hypothesis, on top of all previously kept wins. If a correctness fix is a prerequisite, it may ride along; log it as a confound.
2. Measure it the same way as the baseline. When conditions can drift, as with timings on a shared machine, measure the current baseline again alongside it.
3. Run the guardrails. If one fails in a way that looks like flakiness, rerun it once before deciding.
4. **Keep** the change only if it meets the recorded win rule, every guardrail holds, and it helps the objective rather than only the count. Otherwise **revert** it completely and log why. A corrected retry of a reverted change is a new round.
5. Record the round in `diary.md`. After a kept win, the new measurement becomes the baseline. Profile again, because the bottleneck moves, and re-estimate the remaining candidates against the new baseline, adding ones the profile reveals and marking ones a win made moot as superseded.

Stop when the end state is reached, the round limit is used, the plateau rule fires, no candidate remains, or the user stops the climb. When the end state is reached with promising candidates left, offer to set a new target. When the plateau rule fires, the climb has likely reached a local optimum: offer `/imagine-simple` on the objective to find a constraint whose relaxation allows a bigger move. Its suggestions become candidates only after the user accepts them.

## Judge-scored objectives

Use this fallback only after the user agrees no measurable number fits, such as for "the settings page feels clearer". The judge must be a different agent from the one making changes, such as a fresh subagent without this conversation, so no agent scores its own change. If the client cannot start a separate agent, say so and stop.

The judge replaces the baseline noise and win rule above. Make it repeatable and hard to game:

- Write the rubric from the objective before the survey, so its descriptors describe outcomes rather than the changes you plan. Use 3 to 5 criteria scored 1 to 5, with what a 1, a 3, and a 5 look like. Have the user approve it, store the full judge prompt verbatim in `plan.md`, and use the same prompt every round.
- Give the judge only the artifacts to compare, labeled A and B, and keep which is which out of its reach. Do not tell it which is the baseline, what changed, or what you hoped for. Across a round's comparisons, put the candidate in each position at least once.
- Run at least 3 independent comparisons per round. Keep a change when the candidate wins a majority and no criterion scores lower than the baseline within the same comparisons. Record every prompt, mapping, and score.
- Before round 1, check that the rubric is stable: compare two separate captures of the unchanged artifact. A clear winner between them means the rubric is too loose; tighten it with the user before climbing.
- Set the end state as a score, such as every criterion at a median of 4 or more. Use the judges' reasons as the profile when re-ranking candidates.

## Hand off the wins

When the climb stops, or earlier if the user asks, hand off every kept win in the agreed mode. A win that a later win superseded is folded into the later one instead of getting its own handoff. Wins that build on earlier ones keep their order and name the win they depend on.

In **ticket** mode, write one draft per kept win to `.agentic/<slug>/tickets/<NN>-<name>.md`, so `/ship-ticket` can take it as ticket text later. Each draft gives the problem and evidence; the measured before and after with command and noise; the change, its patch, and the revision the patch applies to; risks and what the experiment did not cover; acceptance criteria with the target and the command that verifies it; and effort and dependencies. The drafts and patches are the handoff; experiment code stays on the local climb branch. Create tracker tickets only when permission covers that tracker.

In **fix** mode, invoke `/ship-ticket` for each kept win (or `/run-waves` for several independent ones) with the draft above as its ticket text, the original base and current candidate revisions, and the permission record. Continue from the change already on the climb branch rather than applying its patch again, and keep the climb's sections of `plan.md` and `diary.md` intact. Suggest lite workflow for small, low-risk wins, with the measurement as the before/after check; `/ship-ticket` owns that choice. Experiment code goes through the coding loop rather than shipping as-is, and a delivered win counts only if the final candidate still meets the metric and guardrails.

In both modes, write untried candidates and their estimates to `.agentic/<slug>/tickets/backlog.md`, and list reverted experiments with the reason, so nobody retries them blindly.

## Records and resuming

`plan.md` holds the setup answers, the judge prompt if used, and the ranked candidate list with each candidate's status. `diary.md` gets one entry per round, for example:

```markdown
## Round 3: batch user lookups
**Status**: kept
**Hypothesis**: Batching the per-row user fetch removes N-1 requests.
**Before**: median 41 requests, spread 40-42, 5 runs
**After**: median 23 requests, spread 23-23, 5 runs
**Guardrails**: tests pass; payload +0.2 KB
**Decision**: kept, meets the win rule and guardrails hold
**Patch**: .agentic/<slug>/experiments/03-batch-user-lookups.patch
**Next**: re-profiled; candidate 5 moved up, candidate 2 superseded
```

To resume, run `/hill-climb` in the climb's worktree, naming the slug if there are several. Read `plan.md` and `diary.md`, check that Git matches the recorded kept wins, and ask about any difference you cannot explain. Used rounds still count, and a finished climb reopens only with a new target. A changed metric needs a new command and a fresh baseline; label earlier results as not directly comparable.

## Final report

Report the start and end metric, the end state and whether it was reached, rounds used out of the limit, why the climb stopped, each kept win and where it went (ticket draft path or `/ship-ticket` outcome), reverted experiments, remaining candidates, external writes performed, and how to resume. A kept experiment is a measured result, not a shipped fix; say which wins are delivered and which are still drafts.
