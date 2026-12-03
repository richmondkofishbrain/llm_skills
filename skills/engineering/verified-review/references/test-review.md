# Test review

Every finding here is tier Test risk. Name which kind it is: **flaky** (can fail with no code
change), **useless** (wouldn't fail if the code broke), **missing**, or **wrong reference**.

## Flaky: can this test fail with no code change?

- **Fixed waits before a positive assertion**: N × `Task.yield()`, `sleep`, `asyncAfter`, or an
  expectation timeout racing a debounce or animation. Under CI load N isn't enough. Poll for the
  end state instead. A fixed wait is fine only when asserting something is still absent: it can
  only give a false pass. Call such a check too weak only after a mutation run shows it passing
  wrongly: reasoning about scheduling alone is not proof.
- **One mock, two subjects, one continuation slot.** The second call overwrites the first, a
  continuation leaks, and the test resumes the wrong one. Logs show `SWIFT TASK CONTINUATION
  MISUSE`. Each subject needs its own mock, or the test waits until the request is parked.
- **Polling for a transient state** that lasts one animation. A stalled main thread misses the
  window. Drive the race directly.
- **Snapshot inside an outer wait**: `wait(for:)` around `asyncAfter { assertSnapshot; fulfill }`.
  A render stall times out the outer wait and the snapshot fails with "Couldn't snapshot value".
  Wait first, snapshot after.
- **Snapshot before async work settles**: `.task` or `onAppear` loads, image loading,
  `.receive(on:)` hops, animations, debounces. The reference may hold a spinner or a half state
  that differs between machines.
- **Machine-dependent values**: now, time zone, locale, calendar, region formats, device size,
  appearance, text size, random values and UUIDs, `Set` and `Dictionary` order.
- **State shared between tests**: singletons, statics, `UserDefaults`, keychain, files, dependency
  containers one test registers and another reads, observers left behind, global flags. Breaks
  under parallel or random order.
- **Real I/O**: network, real map or SDK views, remote config, files outside a temp directory.
- **Leaked work**: tasks or timers that outlive the test and fire during the next one.
- **Expectations** fulfilled twice, never awaited, or inverted with a short timeout.

## Useless: would this test fail if the code were wrong?

- Break the PR's production change in your head (or for real, as a mutation check). Still
  passing → it doesn't test the change.
- It asserts what it set up itself: the mock returns X, the test asserts X.
- Not-nil or true assertions where the value should be checked.
- "Doesn't crash" tests with no assertion.
- The unit under test is itself mocked away.
- It duplicates an existing test.
- Equality checked through a type whose hand-written `==` is always true or always false.
- The name doesn't state the scenario and the expected outcome.

Flag tests that pin implementation details (call counts, private ordering) only when they also
miss the behavior.

## Missing: what should be tested and isn't?

- New business logic, branches or error paths with no test.
- A bug-fix PR with no test that fails before the fix.
- Edge cases of the changed code: empty, nil, error, cancellation, rapid repeats, boundaries.

Only where a test is cheap and the logic is real; not for layout or glue code.
Judge a gap by reverting or leaving out part of the change, not by inventing a future refactor: an
assertion that only a reorder or shortcut of today's correct code would trip isn't worth reporting.

## Wrong reference: snapshot images

- Precision or perceptual precision lowered below the repo's standard hides real changes. The fix
  is a deterministic render.
- **Look at every added or changed reference image.** `git show <head>:<path> > <tmp>/<name>.png`
  works even in sparse checkouts; then Read the file. For a changed image, view the base version
  too. Confirm it shows the state the test name claims, not a spinner, blank, placeholder, clipped
  view or wrong theme. Up to 20 images, new ones first.
- Renamed or removed tests that leave orphaned references; rendering changes with no updated
  references.
- A local re-render that matches proves nothing until you've confirmed it shows the state under
  test: local and CI renders differ.
