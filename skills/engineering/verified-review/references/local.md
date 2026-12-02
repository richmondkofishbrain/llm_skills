# The private local/ folder

`local/` sits next to `SKILL.md` and is gitignored. It holds what the skill learns and what is
specific to one repo, so none of it reaches the public repo. Create any missing file from the
templates below.

```text
local/
  LESSONS.md               general lessons the retro writes
  LESSONS.md.prev          the version before the last retro
  runs.jsonl               one line per review (format in retro.md)
  repos/<owner>-<repo>.md  one repo's rule files, commands, extra checks and lessons
```

## LESSONS.md template

```markdown
# Lessons

Written by the retro. One line each: `- [finder] what to do differently. (evidence: N, last YYYY-MM-DD)`

```

## repos/<owner>-<repo>.md template

```markdown
# <owner>/<repo>

## Rule files
Files the rules-nits finder applies, and the parts the crash finder treats as bug-causing.

## Bug-causing rules
Repo rules whose breach crashes or breaks behavior. The crash and functional finders get these.

## Test conventions
Test frameworks, where tests live, snapshot standards, how references are recorded.

## Known flake patterns
Flake causes this repo has already hit, with pointers to notes about them.

## Runtime commands
How to build, run one test class, repeat a test under load, and record a snapshot here.

## Handoff
Default branch, and any workflow the repo uses to apply review findings.

## Lessons
Written by the retro.

```
