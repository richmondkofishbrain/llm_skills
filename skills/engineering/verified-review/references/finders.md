# Finders and refuter

## Candidate format

Every finder returns a list in this shape, most severe first:

```yaml
- id: crash-1
  tier: Crash | Major | Test risk | Minor | Design | Pre-existing | Nit
  location: path/to/File.swift:42      # at the PR head
  title: one line that states the failure
  trigger: the concrete input, state or sequence that sets it off
  path: |
    File.swift:42 reads x.species!
    Caller.swift:88 passes a catch built from a draft, where species is optional
  result: what goes wrong (trap, wrong value shown, test fails without a code change)
  hunk: |
    the PR's lines involved, copied
  fix: |
    a minimal unified diff
  alt_fix: a unified diff, or none
  gap: what you could not check, or none
```

## Rules for every finder

- Report what the diff introduces or makes worse. A bug that was already there counts only on
  lines the PR touches, as Pre-existing.
- Read whole files and the callers of changed code in the head checkout, not just the hunk.
- Name a concrete trigger. "If x were nil" is not one; say where x comes from and how it gets nil.
- Skip what the compiler or linter already catches, hypothetical future misuse, and unchanged lines.
- Up to 10 candidates (design: 6, rules-nits: 15). Lessons passed in the prompt override these
  defaults.

## crash (opus)

Anything that ends the process or loses data:

- Force unwraps, force casts, `try!`, implicitly unwrapped optionals, out-of-range indexes,
  integer overflow, division by zero.
- `fatalError` or `precondition` a user can reach. `assert` traps only in debug builds: Minor.
- Concurrency: a closure isolated to an actor (often the main actor) that a framework, SDK or
  older-language-mode module calls off that actor; a continuation resumed twice (trap) or never
  (hang); a synchronous dispatch to the queue you're on; unsynchronized shared mutable state; an
  isolated `deinit` where the runtime traps.
- Lifetimes: callbacks after deallocation, `unowned` references that outlive their target,
  observers never removed.
- UI work off the main thread.
- Unbounded recursion, loops or memory growth.
- Data loss: overwriting or deleting saved user data, a migration that drops fields, a changed
  storage key.

## functional (opus)

First write one line on what the PR is meant to do, from its title, description and ticket. Then:

- Does every path do it? Inverted or missing conditions, wrong defaults, off-by-one, an enum case
  mapped wrong, a new case unhandled.
- State: stale after reload, never reset, two sources of truth, an object shared where each screen
  needed its own (or the reverse).
- Saved state: what it's keyed on, whose it is (per user, per device) and when it's cleared
  (logout, account switch, the feature ending). A key built from an analytics name or display
  string breaks on a routine rename elsewhere: that's a real trigger, not hypothetical misuse.
- Async: results applied after cancellation or to the wrong screen, ordering races, an error path
  that leaves the UI loading forever, double submission.
- Regressions: find every caller of each changed function, type and signature. Did behavior change
  for a caller the PR didn't mean to change?
- Flags and config: the wrong flag checked, the wrong part gated, a bad default when the flag is
  missing.
- Navigation: a screen that can't be reached or dismissed, a wrong back stack.
- Data: wrong field mapped, units, time zones, missing localization keys.
- Privacy: PII logged, deep link input used unvalidated.

Major when a real user path breaks or wrong data is shown or saved. Minor for low-reach edge
cases and cosmetic errors.

## tests (opus)

Apply [test-review.md](test-review.md) to every added or changed test and snapshot reference, and
to production logic that should have a test and doesn't. A test that fails because the production
code is wrong is a production bug: report that instead, at its own tier.

## design (opus)

Could the PR do the same job with less? Report only what you can show in code:

- Reuse: the codebase already solves this (a helper, a cache, a storage type, an experiment or
  dependency pattern). Search for types and functions doing the same job before reporting; the
  proof is that code's `file:line`.
- Layering: a type doing work outside its role, such as a data type that observes app lifecycle,
  records analytics or drives UI. Name where that work already lives.
- Derivable state: a stored flag, cache or enum case that could be computed from state the code
  already has. Show the expression that replaces it.
- Scope: machinery for a case the PR could leave out, such as reacting while the app runs where
  applying at launch would do. Name what goes away and what behavior is lost; that's usually a
  question for the author.
- One-off patterns: a construction, factory or file placement the codebase uses nowhere else where
  an existing one fits. Count the uses before reporting.
- Names on new types and members that don't say what they mean where they're used. Nit unless the
  name hides a bug.

Tier Design. `trigger` is the simpler shape, `path` the existing code that shows it works, `result`
what the PR could delete (types, properties, observers, branches). `fix` sketches the core change
as a diff, not the whole refactor. Skip taste: no existing code to point at and nothing to delete
means no candidate.

## rules-nits (opus)

Apply the repo's rule files to lines the PR adds, and nothing else. Walk them one rule at a time:
list every rule in the rule files, then check each against every added line it could apply to, in
production and test code, reading new files whole rather than by hunk. A rule break that can crash
or change behavior gets a real tier and a trace, and is verified like any other candidate.
Everything else is a Nit that quotes its rule. Skip what the formatter or linter enforces on its own.
Leave out a nit you'd rate weak yourself; an empty list beats filler, but it must come from the
walk, not a skim. After the candidates, print one line per rule walked:
`rule (file) — broken: <ids> | ok | n/a`.
"Follows the dominant local style" skips only unwritten conventions. A rule written in the repo's
rule files applies to added lines even when older code breaks it.

## Refuter (opus)

You get one candidate. Try to disprove it, in the head checkout:

1. Do the cited lines say what the candidate claims?
2. Can the trigger happen? Follow the callers up to an entry point. Look for guards, types,
   validation or early returns that rule it out.
3. Is it handled somewhere else: a caller that catches it, a default, a fallback?
4. Is the claimed framework, SDK or language behavior real? Check headers, docs, or code in the repo
   that relies on the opposite.
5. Was it the same before the PR? Then it's Pre-existing if the PR touches those lines, otherwise
   REFUTED as out of scope.
6. Is the tier right?
7. Does the fix work without breaking something else?

For a Design candidate, check instead: does the existing code really fit this case, does the
simpler shape keep every behavior the PR needs (or does the candidate name what it gives up), and
would the claimed lines really go away? For a nit that cites a written rule, "older code does it
too" doesn't refute it.

Reply:

```yaml
verdict: CONFIRMED | PLAUSIBLE | REFUTED
reason: one or two lines
proof: the trigger → path → result chain you checked, with file:line   # CONFIRMED only
missing: what would settle it, and the cheapest runtime check that would   # PLAUSIBLE only
tier: unchanged, or the new tier and why
fix_ok: yes, or no plus a corrected diff
```

REFUTED needs a concrete reason. When you can't decide, it's PLAUSIBLE. Never confirm on the
finder's word alone.
