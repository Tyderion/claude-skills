---
name: plan-review
description: Reviews an implementation plan before it is built, with one fresh reviewer per lens on the most capable model. The lenses are whether the plan matches the code, gaps, simplicity, order and verification, and clarity. Applies the corrections it is sure of and asks about anything that changes what gets built. USE WHEN plan review, review the plan, review my implementation plan, review your plan, review the plan you just wrote, sanity check the plan, review the build order, is the plan complete, what is the plan missing, check the plan against the code, simplicity review of a plan, can the plan be smaller, top-model or max-model review of a plan, review the plan before I build it, review the design doc, review the spec or proposal before building it. NOT FOR reviewing code or a diff (use review-loop), reviewing a skill, CLAUDE.md, README or other doc that proposes no change to build (use skill-review), or writing the plan itself.
argument-hint: "[code|gaps|simplicity|order|clarity ...] [<paths...>]"
---

# plan-review

## 1. Parse the arguments

Arguments: `$ARGUMENTS`. If that is empty, take lenses and target from the user's request.

- **Target:** the plan file or files named. With no target, take the plan written in this session (a plan-mode plan, or a plan file this session wrote); if there is none, ask.
- **The goal:** what the plan is meant to achieve. Use the spec, issue, requirements or acceptance criteria the plan links to or the user names; otherwise the goal the plan itself states. With no linked source, say the gaps lens can only check the plan against its own goal statement. With no stated goal either, ask for one.
- **The code:** the repo the plan changes, which is the current repo unless the plan or the user names another.
- **Lenses:** `code`, `gaps`, `simplicity`, `order` and `clarity`. If any are named, run only those. With none named, run every lens that applies:
  - `code` applies when the plan changes code that already exists and the reviewer can read it. A plan for a new repo from scratch skips it.
  - `gaps` always applies.
  - `simplicity` always applies.
  - `order` applies when the plan has more than one step.
  - `clarity` always applies.
- **Model:** the most capable alias the `Agent` tool offers, even when the session itself runs on a smaller one.

Tell the user in one line what will run: the target, the goal source, the lenses, and the model. If the request asked for the review by a model's name, add that `top model` or `max model` asks for the same thing and keeps working when the models are renamed.

## 2. Dispatch the reviewers

Start one fresh `Agent` (general-purpose) per lens, all in the same message so they run in parallel, with `model` set to that alias. Never omit `model`: an omitted one inherits the session's.

Build each prompt from:

- the path of the brief for its lens in this skill's folder (`CodeBrief.md`, `GapsBrief.md`, `SimplicityBrief.md`, `OrderBrief.md` or `ClarityBrief.md`), with a line telling the reviewer to read it first and follow it
- the paths of the plan files
- the path of the goal, or the line from the plan that states it
- for `code`, `gaps`, `simplicity` and `order`: the root of the repo the plan changes
- the **declined list**: findings the user answered with `Skip` earlier in this session for the same plan, as `file:line — problem`, with a line telling the reviewer not to raise them again

## 3. Triage

If a reply is neither `NO FINDINGS` nor findings in the brief's shape, that lens has not run. Dispatch it once more; if that fails too, report the lens as not reviewed, never as clean.

Read the cited plan text, and the cited code, yourself before acting on any finding. Drop it if the claim is wrong, it is on the declined list, or it belongs to another lens. Two lenses often flag the same step: merge those into one finding and keep both reasons.

## 4. Decide

Apply a finding without asking when one fix is clearly the best and it changes how the plan reads or corrects a fact about the code (a wrong path, function name or signature), but not what gets built.

Ask about every other finding with `AskUserQuestion`, one question per finding, your recommendation first and `Skip` last. Always ask when the fix:

- adds, removes, splits or reorders a step
- changes the scope, or a decision the plan records
- chooses between designs, libraries or data shapes
- touches something the plan says the user decided

Also ask when two lenses want opposite things for the same step. Add skipped findings to the declined list.

## 5. Apply

Edit the plan only. Never change the code: when the plan is wrong about the code, fix the plan; when the code looks wrong, report it.

If the plan lives in a repo with checks that read it (a linter for its pages, tests on its format), run them and repair or reverse any edit that breaks one.

Do not commit, stage or push.

## 6. Report

One short summary:

- each lens: the model its reviewer ran on, or why it did not run. Say so if the harness gave it a smaller model than asked for.
- the changes applied, one line each, and the alternative you passed over if there was one
- the findings the user decided, and the ones skipped
- the check results, if any ran
- problems in the code that the reviewers turned up

No diffs in the report.
