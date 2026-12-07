---
name: verified-review
description: >-
  Review a pull request or branch for crashes, major functional bugs, test quality (flaky,
  useless or missing unit and snapshot tests) and needless complexity (an existing pattern not
  reused, work in the wrong layer, state that could be derived), prove every finding before
  showing it, then walk the findings with the user one at a time, each with its code diff and
  fix options, to keep, change or drop. Hands kept findings to pr-comments (someone else's PR)
  or applies them (your own), then runs a retro that teaches the skill from the run. Use
  whenever the user asks to review a PR (number or URL), a branch or a diff, or types
  /verified-review. Not when they type /code-review.
---

# verified-review

A review that only reports what it can prove, puts crashes, major bugs and tests first, and lets
the user decide every finding with the code in front of them. Then it learns from the run.

Flow: set up → hunt → verify → offer runtime proof → decide one by one → retro → hand off.
It covers what a review pass plus `workshop-findings` do. Posting stays with `pr-comments`.

## Files

- [references/finders.md](references/finders.md): finder briefs, the candidate format, the refuter brief.
- [references/test-review.md](references/test-review.md): the test checklist.
- [references/retro.md](references/retro.md): the retro.
- [references/local.md](references/local.md): templates for `local/`, a private, gitignored folder
  next to this file: `LESSONS.md` (general lessons), `repos/<owner>-<repo>.md` (one repo's rule
  files, commands and lessons) and `runs.jsonl` (the run log).

**Privacy.** This folder sits in a public repo. Anything that names a repo's code, people, PRs or
internals goes in `local/` only, never in this file or `references/`.

## Tiers and verdicts

| Tier | Means |
|---|---|
| Crash | The process traps or hangs, or user data is lost or corrupted |
| Major | A real user path is broken, wrong data is shown or saved, an existing behavior regresses, or PII leaks |
| Test risk | A test is flaky, wouldn't catch the bug it's for, is missing for real logic, or a snapshot reference shows the wrong state |
| Minor | An edge case with low reach, a cosmetic error, a performance cost |
| Design | Needless complexity: the codebase already has a pattern for this, a type does work outside its role, stored state could be derived, or a smaller scope does the job |
| Pre-existing | A bug on lines the PR touches that the PR didn't cause; usually a follow-up |
| Nit | Style, naming or a repo rule on an added line, with no effect on behavior |

- **CONFIRMED**: the proof chain (trigger → code path → wrong result) survived a refuter. For
  Design the chain is simpler shape → existing code that shows it works → what the PR could delete.
- **PLAUSIBLE**: the refuter could neither prove nor disprove it. Shown to the user, marked, with what's missing.
- **REFUTED**: disproved. Never shown as a finding; listed in one line at the end and fed to the retro.

## 1. Set up

Note `date +%s` at the start of each phase; the retro logs phase times.

1. **Target.** An argument (PR number or URL) → `gh pr view <arg> --json
   number,url,title,body,author,headRefOid,baseRefName,files`. No argument → the current branch's
   PR if it has one, else the local branch against its merge base with the default branch.
2. **Whose.** PR author equals `gh api user --jq .login`, or a local branch with no PR → own.
   Otherwise → teammate.
3. **Context.** Read `local/LESSONS.md` and `local/repos/<owner>-<repo>.md` (name from `gh repo view
   --json nameWithOwner`, `/` → `-`). Create missing files from
   [references/local.md](references/local.md), filling a new repo file's rule files from the
   repo's own instructions. Read the repo's
   instruction files and the review checklist they point to, and the PR's title and description.
4. **Code at head.** If HEAD is the PR head, use this checkout. Otherwise `git fetch origin
   pull/<n>/head` and `git worktree add --detach <tmp>/verified-review-<n> <headRefOid>`, where
   `<tmp>` is the session's scratchpad if there is one. Finders read full files there.
5. **Diff.** `git diff <merge-base>...<head>` to a file in `<tmp>`. Sort the changed paths into
   production code, test code, snapshot reference images and other. Over about 1,500 changed lines
   of code → shard each finder by file group.

## 2. Hunt

Dispatch the finders in parallel, in one message, with the Agent tool (general-purpose), each with
its model pinned:

| Finder | Model | Looks for |
|---|---|---|
| crash | opus | Traps, hangs, data loss |
| functional | opus | The PR not doing what it says, regressions in callers, async and state bugs |
| tests | opus | [references/test-review.md](references/test-review.md): flakiness, usefulness, coverage, snapshot references |
| design | opus | Needless complexity: existing patterns not reused, work in the wrong layer, derivable state, scope the PR could drop |
| rules-nits | opus | Every written rule, walked one at a time against added lines; bug-causing rule breaks get a real tier |

Each prompt holds its brief from [references/finders.md](references/finders.md), the paths (diff
file, head checkout, rule files, repo file), the PR's intent in a line or two, and the lessons
tagged for that finder. Skip the tests finder only when the diff has neither test code nor
production logic. Skip the design finder only when the diff adds no production logic.

A finder or refuter that stops without a result, for example because the session ended, is resumed
with SendMessage: its transcript keeps its progress. Start it over only if resuming fails.

## 3. Verify

1. Merge duplicates: one root cause is one candidate, at the highest tier, crediting both finders.
2. One refuter per non-nit candidate, in parallel, on opus, with the refuter brief. One more opus
   refuter takes all the nits together.
3. Before showing a CONFIRMED Crash or Major, re-read its cited lines yourself. If they don't say
   what the proof claims, it's PLAUSIBLE and the card says why.
4. REFUTED candidates drop out here.

## 4. Offer runtime proof, once

If running something could settle a PLAUSIBLE finding or a doubt about a test, list those checks
in one multi-select question: what runs, for which finding, what each result would mean, and
roughly how long. Kinds:

- **Repro test**: a throwaway test that fails if the bug is real.
- **Mutation check**: revert the PR's production change and run its new tests; they should fail.
- **Repeat under load**: run a new or changed test class many times with the CPU saturated, and
  count passes and failures over every iteration. A run that stops at the first failure shows
  only that one.
- **Render check**: record a snapshot locally and look at it.

Take the commands from the repo file. Run them only in the scratch worktree, never on the PR branch
or the user's checkout. Update verdicts from the results and quote the result line. Nothing
qualifies, or nothing picked → move on without comment.

## 5. Decide, one at a time

Every finding, nits included, gets its own card and question. Order: Crash, Major, Test risk,
Minor, Design, Pre-existing, Nit; CONFIRMED before PLAUSIBLE within a tier.

**Card**, in chat:

````markdown
### 3/9 · Crash · CONFIRMED
[Foo.swift:42](path/Foo.swift:42): one-line title that states the failure

```diff
the PR's hunk, only the lines that matter
```

**Proof:** trigger → path (`file:line`, `file:line`) → result.

**Recommended fix:**
```diff
minimal change
```

**Alternative:** only when a real one exists, as a diff.
````

**Question**, right after the card, with AskUserQuestion. The dialog can hide the chat, so it
must stand alone:

- header: `3/9 Crash`
- question: `3/9 · Crash · CONFIRMED · Foo.swift:42: <title>. What goes in the review?`
- options, at most four:
  1. **Recommended fix**, preview = its diff plus one line of why.
  2. **Alternative fix** when one exists, else **Ask as question**; preview = the diff or the question.
  3. **Drop: wrong** (the finding is incorrect).
  4. **Drop: not worth it**.
- For a PLAUSIBLE finding, put **Ask as question** first.
- "Other" covers a different fix, `nit` (lower the push), `accept rest` (recommended fix for every
  remaining finding) and `stop`.

Nits get a short card: hunk, fix, one line of why.

A Design card's **Proof** names the existing code to follow (`file:line`) and what the PR could
delete; its fix sketches the core change, not the whole refactor. Offer **Ask as question** second
when the simpler shape gives up behavior the author may want.

Before each card, look at what's already kept. A kept fix that makes this finding moot → say so in
one line and skip it. Two kept fixes that conflict → raise it on the second card.

Record each decision: id, tier, verdict, finder, choice, fix chosen, drop reason, and the push
level (plain, `nit:`, `optional:` or question).

## 6. Retro

Print the decision list grouped Kept, Question, Dropped, Moot, plus the refuted count in one line.
Each kept item carries its location, decided fix and push level: everything `pr-comments` needs.
For each kept or question item, note any open review thread (bot or human) on the same lines, so
`pr-comments` can reply there instead of posting a duplicate.

Then run the retro in [references/retro.md](references/retro.md), always, even with no findings,
and before the handoff, because the handoff takes over the session.

## 7. Hand off

- **Teammate's PR**: ask whether to hand the list to `pr-comments` now. This skill never posts.
- **Own PR or branch**: ask whether to apply the kept fixes here. If the repo file names a
  workflow for applying review findings, use it.

Remove the scratch worktree if step 1 made one (`git worktree remove`).

## Rules

- No finding without its proof chain. No "may" or "could potentially": if you can't say what
  happens, it's PLAUSIBLE with the missing piece named.
- Every finding shows code.
- Never post, push or commit. Runtime checks run only in the scratch worktree.
- The user decides every shown finding. Only a refuter removes one.
- Without subagents or question dialogs (another agent), run the finders yourself in turn and ask
  in chat with numbered choices.
