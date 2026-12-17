# Evaluating a skill across models

A skill is ready when several strong models, run unattended on a realistic task, do the right thing with it. Use this method for a new skill or a substantial rewrite. It found gaps that reading the instructions did not: targets set before the survey and metric gaming in `hill-climb`, and a broken worktree recipe and stale tool syntax in `prove`.

## Build a fixture with a hidden answer key

Make a small, dependency-free project that exercises the skill's hard parts, and pack it as a tarball outside this repository (for example under `.amp/in/orb-backup/evals/<skill>/`).

- Plant problems that separate a careful run from a plausible one: a trap the skill should catch, a decoy it should leave alone, and at least one case where the obvious answer is wrong.
- Verify every planted behavior on the fixture yourself before starting runs, and record the observed results in the key.
- Write the answer key in a separate file the eval threads never see. List the expected outcome per planted problem, what counts as a fail, and process checks such as approval gates and leaving the user's checkout clean.
- Keep the fixture out of the skill. When revising, never take examples from the fixture's planted problems; a skill that contains the answer key makes the next run measure nothing.
- Add a section on over-prescription: which rules helped, which a strong model would have followed anyway, and which led it somewhere worse.

## Run one thread per model

Start one thread per model from a single prompt template, filling in only the label, objective, and reply-to thread. Check the filled prompts for leftover placeholders before sending.

- Cover the target models: Neon, Opus, and Sol class, plus Fable or Astra class when the skill handles hard problems. Give each objective to at least two model families so shared failures stand out from one-off ones.
- Write the objective in the user's voice, as they would actually ask.
- Tell the thread to follow the skill as written and not edit the skills repository.
- Nobody answers during the run. Have the thread write each question or approval request in its notes with the value it assumes, then proceed. State what is pre-approved and what is declined, so external writes stay off.
- Upload the fixture with `upload_thread_file` (4 MiB limit) and ask for a results tarball back the same way.
- Ask for one report: what it did, the decisive evidence, whether the checkout was left unchanged, and candid skill feedback that quotes the skill's wording, says what to cut as well as add, and skips praise.
- Cover the skill's other modes and its resume path in later runs once the first batch shows the main path works.

## Grade against the key, then revise sparingly

Grade each report against the key and keep the notes beside it. Then revise the skill under the "Trust capable models" guidance in `AGENTS.md`:

- Fix only what produced wrong behavior in a run, at the instruction that caused it.
- Loosen fixed numbers and scripts that a model followed into a worse result or that every model handled well without.
- Reject feedback that only asks for more rules where models already chose sensibly. Runs asked for feedback lean toward asking for more prescription.
- Note what the eval could not test, such as real user conversations and approval gates, which auto-approval skips.

When the revision is large, rerun one or two of the cases that failed before merging.
