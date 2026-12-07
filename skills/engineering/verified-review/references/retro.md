# Retro

Runs at the end of every review, even with no findings. It writes to `local/` without asking.
Changes to the public skill files (`SKILL.md`, `references/`) are proposed and need a yes.

## 1. Log the run

Append one JSON line to `local/runs.jsonl`. No people's names or logins.

```json
{"date": "YYYY-MM-DD", "repo": "owner/repo", "pr": 123, "head": "<sha>", "whose": "own",
 "changed_lines": 640,
 "phase_seconds": {"setup": 40, "hunt": 300, "verify": 240, "runtime": 0, "decide": 600},
 "candidates": {"crash": 3, "functional": 4, "tests": 5, "design": 2, "rules-nits": 6},
 "refuted": {"crash": 2, "functional": 1, "tests": 1, "design": 0, "rules-nits": 2},
 "runtime_checks": [{"kind": "mutation", "finding": "tests-2", "changed_verdict": true}],
 "findings": [{"id": "crash-1", "tier": "Crash", "verdict": "CONFIRMED", "finder": "crash",
   "location": "path/File.swift:42", "title": "...", "decision": "kept",
   "drop_reason": null, "fix": "recommended"}],
 "miss_checked": false}
```

`pr` is null for a local branch. `decision` is kept, question, dropped or moot; `drop_reason` is
wrong, not worth it, or null; `fix` is recommended, alternative or custom.

## 2. Check earlier runs for misses

For up to 5 entries in `runs.jsonl` with `miss_checked: false`, at least a day old and with a PR:

1. `gh pr view <n> --json state,headRefOid,mergedAt,closedAt`.
2. Read what others said: `gh api repos/<o>/<r>/pulls/<n>/comments --paginate`,
   `.../pulls/<n>/reviews --paginate` (review bodies too: some bots put findings only there) and
   `.../issues/<n>/comments --paginate`. Skip the user's own; they came from this skill. Keep code
   review bots; skip CI and status bots.
3. `git log <reviewed head>..<current head> --oneline`: later commits whose subject says fix,
   crash or flaky.
4. Classify each substantive comment or commit:
   - **MISS**: a real issue the run never raised. A written-rule break on an added line counts.
   - **DESIGN-MISS**: a simplification the run never raised: an existing pattern to reuse, work to
     move to another type, state to derive, scope to drop, a clearer name.
   - **DROPPED-RAISED**: the run raised it, the user dropped it, someone else raised it too.
   - **CAUGHT**: matches a kept finding.
   - **NOISE**: a preference with no rule or existing code behind it, or a question that names no
     issue.
5. Set `miss_checked: true` once the PR is merged or closed, or the entry is 14 days old.

Each MISS becomes a lesson for the finder that owns that angle. Each DESIGN-MISS becomes a lesson
for the design finder: the kind of simplification in general words, plus the existing pattern in
the repo file when it's repo-specific. DROPPED-RAISED is calibration: note it, but the user's drop
may still have been right.

## 3. Read this run's signals

Look across this run and the earlier lines in `runs.jsonl`:

- **Drop: wrong** → a false positive got past the refuter. The same kind twice → lesson for that
  finder and the refuter.
- **Drop: not worth it** → the tier or the kind is off. The same kind three times → lesson.
- **Custom fixes** → the recommended fix's style was off.
- **Refuted share** over 60% for one finder across its last 5 runs → tighten its brief.
- **PLAUSIBLE** findings mostly dropped → tighten the proof bar; mostly kept → leave it.
- **Runtime checks** of one kind that changed no verdict in 5 tries → stop offering that kind.
- **Decide phase** long because of many similar nits → merge similar nits into one finding.

## 4. Write lessons, without asking

- A lesson true for any repo goes in `local/LESSONS.md`. One that's specific to this repo goes
  under `## Lessons` in `local/repos/<owner>-<repo>.md`.
- Format: `- [finder] what to do differently. (evidence: N, last YYYY-MM-DD)`. One actionable
  line. On a repeat, bump the evidence instead of adding a duplicate.
- Copy the file to `<file>.prev` first, so one bad retro can be undone.
- Over 40 lessons in a file → merge overlaps, and drop lessons with evidence 1 that are older than
  60 days.
- Show what changed as a diff in chat.

## 5. Propose skill edits, with a yes

When a lesson is general and structural (a new check in a finder brief, a step in the flow, a
check that never pays off), propose an edit to `SKILL.md` or a reference as a diff. At most two per
retro. Strip anything repo-specific first: no repo names, code identifiers, PR numbers or people.
Apply on a yes. Don't commit; the user commits that repo by hand.

## 6. Report

Two or three lines: what was learned, which files changed, which proposals wait for a yes.
