---
name: prove
description: Challenges behavioral claims with proportional, falsifiable evidence on changed and counterfactual code. Use for "prove it", "show it works", "irrefutable proof", acceptance evidence, or before/after verification. Requires capture-plan approval; never edits source or index.
---

`/prove` answers one question a reviewer cannot answer from a diff: **does this change actually do what it claims?** It gathers evidence per claim, then attacks each piece of evidence to see whether it survives.

It is the acceptance-criteria counterpart to `/review-suite`. `/review-suite` judges how the code is written; `/prove` judges whether it works. Neither substitutes for the other.

The normal order is `/build` → `/review-suite` → `/prove`: `/build` already runs the task's verification plan, while `/prove` packages evidence from the final reviewed diff. Steps 1–3 can run alongside review to prepare the capture plan, but capture only after review findings are resolved; otherwise a later edit makes the evidence stale. If build verification is uncertain, run `/prove` early as a diagnostic and rerun it after later edits. Under wave proof placement, or when reusing earlier proof, also follow [Wave proof and reuse](#wave-proof-and-reuse).

## The rule

**Evidence that would look identical if the change did not work is not evidence.**

**Push for irrefutable proof: actively seek a case where the claim is false but your evidence still passes. Close that hole, propose a narrower claim for approval, or report it UNPROVEN. More artifacts do not compensate for a non-distinguishing check.**

PROVEN applies only to the behavior, inputs, and environment exercised, not universal correctness or an untested "breaks nothing" promise.

Every artifact offered as proof that the change works needs a counterfactual: the exact same test, harness, script, input, and command run against a world without the implementation change. A test never seen failing, a screenshot with no "before", a single benchmark run: these are decorations. A missing test file, missing function, import error, setup failure, or absent dependency on the base tree is not a successful falsification; it says the comparison was invalid.

## When not to use

- On a diff with no behavioral claim, such as formatting, comments, or a dependency bump with no version-gated behavior. Say so and exit. A refactor that promises no behavior change does make a claim; prove it with the refactor row in Step 2.
- As a code review. `/review-suite` owns that.
- As a gate. `/prove` reports; it never blocks and never fixes.

## Target

Default is branch-vs-main. Use `--against <ref>` to match the base selected for code review; `/prove` does not support `/review-suite`'s `--working-tree` mode.

| Invocation | Scope |
|---|---|
| `/prove` | `git diff main...HEAD` plus staged, unstaged, and untracked non-ignored files |
| `/prove --against <ref>` | `git diff <ref>...HEAD` plus the same uncommitted state |

If the target has no diff, report that and exit.

The candidate is the working tree, but the PR ships the commits. When uncommitted or untracked files change behavior, for example a test that needs an untracked fixture, report a **ship hazard**: say what committed HEAD alone does differently. Checking it is part of the approved plan, not an extra capture; run committed HEAD as committed, before any proof overlay, so the overlay cannot hide a missing file.

## Step 1: Claims

A claim is one falsifiable statement about behavior. "Rejects a token that expired a second ago with 401" is a claim; "improves auth" is not.

- If `.agentic/<slug>/plan.md` exists, preserve each acceptance criterion's wording and intent. Split a compound criterion into separately falsifiable claims, but keep a clause that preserves existing behavior ("and still allows the 100th request in the window") with its claim as a control. Mark vague or non-falsifiable criteria UNPROVEN rather than silently rewriting their promise.
- Otherwise, infer only the claims needed to describe the diff.

Read the plan and diff, then confirm the claims with the user before capture. With a plan, ask only about readings that would change a verdict, such as whether "per user" means per account or per API key, or whether a limit counts a sliding or fixed window; put that question in the Step 3 approval rather than pausing twice, and skip it when the criteria are unambiguous. Getting the claims wrong wastes the whole run.

For each claim, name the observable result, relevant input boundaries, environment, and exclusions. Distinguish the promised behavior from the subset an affordable check can establish. A narrower check does not silently narrow an acceptance criterion: retain the original as UNPROVEN unless the user approves the revised claim.

Claims the diff implies but nobody stated, such as a changed default, a new outbound call, or a widened permission, get added as claims too. Unstated behavior changes are exactly what reviewers miss.

## Step 2: Pick evidence per claim

Start with the tests the change already ships, and plan to run each on the base tree in Step 4: one that also passes there is VACUOUS for its claim, and one that fails there only because a new function or file is missing gives no counterfactual. Report those findings about the author's tests in plain words, separately from the claim's own verdict, then prove the claim with an artifact that does distinguish.

Use the cheapest evidence that is still falsifiable, not the most impressive. A pure-function change gets a unit test, never a video. Prefer a boundary both trees share, such as the public API, CLI, or HTTP route, so the same artifact runs on base without modification; fall back to mutation only when no shared boundary can host it.

Before proposing capture, name a plausible wrong implementation or alternative explanation that could pass the initial check. Choose a distinguishing input, boundary case, or unaffected control that rules it out, deriving expected results from the requirement rather than the implementation. For example, a webhook signature check can be wrong by comparing only a prefix or by skipping verification when the header is missing; a truncated signature and a request with no header tell those apart from a correct check.

Keep this challenge proportional: one focused before/after test may be enough. Add cases only to distinguish a named failure mode or support the claim's stated boundaries. A mocked boundary cannot establish a claim about the real dependency beyond it. Record remaining holes rather than compensating with more artifacts.

| Claim shape | Evidence | Counterfactual |
|---|---|---|
| Pure function, new validation, deterministic bug fix | Unit or interface-level test | Same test on the base tree must fail |
| Behavior spanning modules, a DB, or an HTTP boundary | Integration test | Same |
| User-visible flow through the real stack | E2E test | Same |
| CLI output, API response, generated file, server-rendered markup | Command or HTML transcript from both trees, dynamic values masked | The diff between the two transcripts |
| Visible text or state in a client-rendered page | DOM text, visibility, or accessibility assertions in a browser | Same assertions against base |
| Appearance, layout | Screenshot pair | The "before" shot lacks the thing |
| Interaction, timing, animation, multi-step flow | Screencast | Base-tree run of the identical script |
| Latency, throughput, memory | Repository benchmark harness, both trees | Compare the statistic and uncertainty named by the claim under identical conditions |
| Refactor with no intended behavior change | Existing suite green on both trees, plus coverage of the touched lines | A behavior difference would surface |

If a claim has no affordable falsifiable evidence, say so and move on. That gap is a finding, not a failure.

For tests and executable harnesses, identify the **proof artifact** separately from the implementation: the smallest test, fixture, script, or external harness needed to ask the claim's question. Freeze it before either run and use byte-identical content and the identical command on both sides. Do not let the base run omit a new test or receive implementation code disguised as test setup.

## Step 3: Propose the capture plan and wait

**Capture nothing and install nothing before the user approves this plan.** Reading the diff, detecting available tooling, and recording the checkout's starting state are fine; running checks and producing artifacts are not.

Present one table covering every claim, then stop and wait. The user sees the tooling choice, cost, and external effects before any of it is spent: swapping a video for a transcript, redirecting a test away from a shared database, or dropping a claim is nearly free here and expensive afterwards.

| Claim | Evidence | Challenge / control | Tool | Counterfactual | Cost | Side effects |
|---|---|---|---|---|---|---|
| 1. Rejects expired tokens with 401 | Unit test | Reject-all bug: a token valid for another minute still accepted on both trees | pytest, existing | artifact over base tree | seconds | none |
| 2. Banner renders on checkout | DOM text assertion | Wrong route: inspect checkout with a fixed fixture | agent-browser | same assertion on base | ~2 min, needs both dev servers | local fixture DB writes |
| 3. Retry animation is smooth | Screencast | Define smoothness and observable timing first; otherwise UNPROVEN | **Playwright `recordVideo`, not installed** | base-tree run of same script | ~10 min plus a new dependency | browser download, local server |
| 4. No SSO regression | none | No exercised SSO boundary | n/a | n/a | UNPROVEN, no test covers this path | n/a |

Include the claim's scope and known gaps with its row. Name the expected outcome of each control on candidate and counterfactual; an unaffected control should pass on both. Flag anything that would be installed, in bold. Name network calls, database or filesystem writes, credentials, paid APIs, shared services, and any production-like target. Default to local, seeded, disposable dependencies.

Name browser tools explicitly, never just "a screenshot". Prefer `agent-browser` when it is installed (see `docs/browser.md`); if it is not, propose Playwright, reusing an existing installation where one exists. Approval of the plan must name the browser tool, even when it is already installed, and approval of one tool does not cover the other. Never use the other tool to get around a permission denial or security restriction. If the user declines browser tools or installs, use non-browser evidence where it suffices; otherwise report the affected claims UNPROVEN.

The approved plan is an envelope of tools, environments, data, and side effects. Inside it, adding a distinguishing input, a control, or a committed-HEAD check needs no new approval; record it in the report. A new tool, install, external effect, cost well beyond the estimate, or a changed claim needs an amended plan and approval first. Honor the user's amendments without re-arguing them.

## Step 4: Falsify

All execution happens in throwaway worktrees. The source files and index in the user's working tree are never modified. Capture the complete candidate state, including staged, unstaged, and untracked non-ignored files; otherwise the HEAD proof may not represent the change under review.

```bash
AGAINST=<resolved target ref>   # main unless --against supplied another ref
BASE=$(git merge-base "$AGAINST" HEAD)
WORK=$(mktemp -d)
ROOT=$(git rev-parse --show-toplevel)

git diff --binary HEAD > "$WORK/tracked.patch"
git -C "$ROOT" ls-files --others --exclude-standard -z > "$WORK/untracked.list"

git worktree add --detach "$WORK/base" "$BASE"
git worktree add --detach "$WORK/head" HEAD
if [ -s "$WORK/tracked.patch" ]; then (cd "$WORK/head" && git apply "$WORK/tracked.patch"); fi
if [ -s "$WORK/untracked.list" ]; then
  tar -C "$ROOT" --null -T "$WORK/untracked.list" -cf - | tar -C "$WORK/head" -xf -
fi
```

`git apply` rejects an empty patch, so keep the guards: a fully committed branch is the common case. When the patch or untracked list is not empty, run the committed-HEAD ship-hazard check in a separate `HEAD` worktree, or in `$WORK/head` before the overlay is applied. Remove both worktrees and `$WORK` when finished, on failure too, and confirm with `git worktree list`.

### Freeze and transport the proof artifact

The HEAD worktree gets the complete candidate change. The base worktree gets **only the proof artifact**, never the implementation change.

1. Materialize the approved proof artifact under `$WORK/artifact`: an external harness, or an evidence-only patch with a test and the minimum fixtures it needs. If the test already lives in the candidate diff, extract only its evidence paths, and check that no production implementation, generated output embedding the expected answer, or fixture that bypasses the behavior crosses into base.
2. Put byte-identical artifact content in both worktrees and verify its digest there. Record the identical invocation and relevant non-secret environment for both runs.
3. Run HEAD first. If it fails with a behavioral assertion tied to the claim, the claim is FAILED. You may still run the same case on base to say whether the change introduced the failure, but base output never upgrades a candidate failure. If HEAD fails for setup reasons, the claim is UNPROVEN.
4. Run base. Only a behavioral assertion mismatch tied to the claim is a valid falsification. Test-not-found, missing exports, compile or import errors, missing dependencies, migration failures, and setup errors make the comparison invalid: move the artifact to a shared boundary, or use the mutation fallback; if neither works, report UNPROVEN.

For an unchanged existing test already present in both trees, the test itself is the frozen artifact; record its path and command. For a transcript, screenshot, or benchmark, the command or capture script plus its inputs is the artifact and must likewise be identical.

**Mutation fallback.** Use this only when no boundary shared by both trees can host the frozen artifact. In `$WORK/head`, confirm the artifact passes. Make one minimal semantic mutation that negates the claimed behavior, for example restoring the changed comparison or old constant, and save the mutation diff. The same artifact must now fail with a behavioral assertion tied to the claim. Reverse only that recorded mutation, verify the candidate and artifact digests, and rerun to confirm it passes. A syntax, import, compile, setup, or unrelated failure does not count.

Record the artifact digest and which mode was used. They prove different things: base-ref proves *this diff* causes the behavior; mutation proves the recorded semantic delta is necessary for it.

Run the approved distinguishing cases and controls, recording expected versus actual outcomes. If a candidate control fails, the claim that includes it is not PROVEN even when the main reproducer passes. If an unaffected control fails on the counterfactual, check whether the comparison is valid; an unrelated failure does not establish causality. A surviving alternative explanation leaves the claim UNPROVEN. Do not fix the implementation here.

### Capturing visual evidence

Screenshots and video are the artifacts most likely to come out VACUOUS, because two captures of the same page differ for reasons unrelated to the change. Both captures must come from one script run against both trees, with the same viewport and device scale, the same seeded fixture data, animations disabled, and dynamic regions such as timestamps, generated IDs, and avatars masked or excluded. A before/after pair that differs in a rendered timestamp and nothing else is VACUOUS.

For claims about what text or state appears, assert on DOM text, visibility, or a masked HTML transcript instead of pixels; they diff, need no masking script, and hold up across rendering noise. Use screenshots for appearance. Look at the captured images yourself: a pixel diff percentage does not show whether the change looks right.

agent-browser's commands change between versions, so check `agent-browser --help` before scripting. Recent versions compare the live page to a baseline image (`diff screenshot --baseline <base.png>` while the head server's page is loaded) and record video (`record start`/`record stop`). Pass absolute file paths. Masking with `eval` is gated by the `confirmActions` setting in `docs/browser.md` and is denied without a terminal; when it is, assert on text instead, mask after capture, or ask the user to approve `eval` for this run. Playwright does not inherit agent-browser's allowlist or action gates: disclose its target and network scope in the plan and enforce the approved restrictions in the harness.

Prefer not to use video. It is not diffable, not searchable, and not regression protection. Most claims that feel like they need video are better served by assertions or screenshots at the two interesting moments. Reserve it for claims about motion, timing, or a multi-step interaction. For terminal claims, a plain transcript beats a recording; use asciinema or vhs only when the claim is about interactivity or timing.

## Step 5: Verdicts

| Verdict | Meaning |
|---|---|
| FAILED | The candidate fails a behavioral check of the claim: the change does not do what it promises in the exercised scope |
| VACUOUS | A check meant to show the change also passes without it: the test is green on base, or the screenshots are identical. A control expected to pass on both trees is not vacuous |
| UNPROVEN | No falsifiable artifact could be produced, the claim is not falsifiable, HEAD could not run, or the counterfactual failed only because its setup was invalid |
| PROVEN | The frozen artifact passes on HEAD and produces a claim-specific behavioral failure under a valid base-ref or mutation counterfactual; approved distinguishing cases and controls support the stated scope with no unresolved challenge that defeats it |
| ASSERTED | Prose reasoning only. Never counts as evidence; label it so the reviewer knows what they are trusting |

When a verdict depends on a reading the user has not settled, name the reading you assumed and what the verdict would be under the other. Lead the report with FAILED, VACUOUS, and UNPROVEN. The claims that did not prove are the most useful thing `/prove` produces. Route a FAILED claim back to `/build`; do not fix it here.

For every verdict, state the exercised scope and remaining limitations, including mocked boundaries, untested environments, and missing controls. A narrow PROVEN result does not prove a broader acceptance criterion. Use "irrefutable" as the challenge standard, not as a result label.

## Does not count as evidence

- A test written after the implementation that was never observed failing.
- An assertion that restates the implementation (`assert format(x) == format(x)`).
- A test whose mocks are deep enough that it asserts the mock, not the system.
- A base run that uses a different test, input, command, or fixture from HEAD.
- A test-not-found, missing-export, import, compile, dependency, migration, or setup failure presented as red evidence.
- An "after" screenshot with no "before".
- A single benchmark run, or two runs on different machines or trees with different build flags.
- A green CI badge. It proves the suite passes, not that the suite tests the claim.

## Output

Prefer `.agentic/<slug>/evidence/` only when a task workspace exists **and** `git check-ignore -q .agentic/<slug>/evidence/` confirms the path is ignored. Otherwise use `$(mktemp -d)` and print the path. Never add an ignore rule, stage an artifact, or assume every target repository ignores `.agentic/`.

```
evidence/
  EVIDENCE.md      reviewer-facing summary, pasteable into a PR or MR
  logs/            raw transcripts from both trees
  media/           screenshots and casts, only when approved
```

`EVIDENCE.md` leads with the matrix, then the author's-test findings and any ship hazard:

```
Claim 2: webhook endpoint rejects requests whose signature does not match
  Scope:        local server; valid, wrong-secret, truncated, and missing signatures
  Evidence:     test_webhook_proof.py (integration)
  Artifact:     sha256:23a... (identical test + command on both trees)
  Result:       HEAD -> missing signature header returned 200, expected 401
  Verdict:      FAILED -- verification is skipped when the header is absent; base also
                returned 200, so the gap predates this change

Claim 1: expired tokens are rejected with 401
  Scope:        local API; tokens expired 1s and 1d ago, valid for 1 more minute; not production
  Evidence:     test_auth_proof.py (integration)
  Artifact:     sha256:8e7... (identical test + command on both trees)
  Falsified by: base ref a1b2c3d -> ASSERTION FAILED (token expired 1s ago returned 200, expected 401)
  Challenge:    reject-all bug ruled out: valid token accepted on both trees
  Verdict:      PROVEN

Claim 3: 30% faster under load
  Evidence:     logs/bench.txt (repo harness, p50 412ms head vs 588ms base)
  Falsified by: same harness, both trees
  Verdict:      PROVEN (reported uncertainty excludes 0 for p50; p95 intervals
                overlap, so a p95 claim would be UNPROVEN)

Claim 4: login is more robust
  Evidence:     none -- no observable result or threshold
  Verdict:      UNPROVEN

Author's tests:  test_tokens.py::test_expired VACUOUS (token expired a day ago; base already rejected it);
                 test_webhooks.py::test_verify no counterfactual (verify_signature missing on base)
Ship hazard:     committed HEAD fails test_webhooks.py; tests/fixtures/webhook.json is untracked
```

Print the same matrix to the terminal. The file exists so it can be pasted.

## Delivery

Text-shaped evidence pastes inline and needs no hosting; prefer it for everything that is not inherently visual.

1. Print the matrix.
2. If the branch has an open PR or MR, offer once to post `EVIDENCE.md` as a comment. With no remote or no open review, print local paths and stop.
3. Include media only for claims the Step 3 plan approved.

Media handling depends on the forge, so resolve it from `git remote get-url origin` before planning visual evidence. On GitLab, `glab api --method POST "projects/:fullpath/uploads" --form "file=@<path>"` returns a ready-to-paste `markdown` field, private projects included; if `glab` is missing or unauthenticated, print local paths instead of hand-rolling the upload. GitHub has no upload API, so print the local paths and tell the user to drag the files into the comment; do not push media to a branch or invoke third-party upload extensions. On GitHub, when a transcript and a screenshot would prove the same claim, produce the transcript.

## Wave proof and reuse

**Wave proof.** When the run contract selects wave proof placement, a full-mode worker does not capture; it records the responsible parent, deferred claims, exact ticket base and candidate, artifacts, and pending capture approvals in the existing plan/diary, and returns proof-pending status rather than a completed proof stage. The parent runs `/prove` once on the integrated candidate after combined checks and review/integration fixes settle, preserving each claim's ticket provenance. Each ticket claim needs a counterfactual that isolates its own ticket: the wave baseline only when no other included ticket can affect that check; otherwise a mutation of the integrated candidate reverting only that ticket's change, or the ticket's own candidate against its original base when the claim does not depend on integration. Claims introduced by integration may use the wave baseline. A wave-wide comparison must not attribute another ticket's behavior to this one. Confirm the capture plan covers the integrated target, tools, cost, and effects; obtain approval for any amended scope before capture. Deferral does not waive proof or the approval gates.

**Reuse.** Reuse existing proof only when its retained record establishes the same claims, complete candidate content, counterfactual base or mutation, frozen artifact digest, command, dependencies, configuration, environment, and fixtures. Unknown or changed inputs require fresh proof for the affected claims. Build or TDD logs may inform the capture plan but do not bypass approval or replace the scratch-worktree and counterfactual requirements. A prior green gate alone is never proof. Identify reused evidence and its original approval and provenance in the report.

## Guidelines

- `/prove` never edits repo source or index and never pushes. It writes approved evidence only to a confirmed ignored path or a temporary directory.
- Never chain into `/create-pr` or `/build`. A FAILED or UNPROVEN claim routes the user back to `/build`; say so and stop.
- Report FAILED and VACUOUS findings first and without softening. A reviewer trusting a vacuous test is the failure this skill exists to prevent.
- Do not judge code quality, naming, or structure. That is `/review-suite`.
- Prefer under-claiming. "The p50 claim holds, the p95 claim does not" beats "faster".
- Plain text only. No emojis. No AI attribution in any posted comment.
