# Produce regression evidence

## Tests

- Make the broken behavior executable before changing production code. The test fails before the fix for the intended reason and passes after it.
- Assert what callers can observe through the interface: return values, errors, state they can read back and effects on outside systems. Derive the expected value from the requirement, not from the code under test.
- Check each test against two edits. Breaking the behavior must fail it. Changing only the internals must not.
- Assert the error type that callers branch on, not the message. Pair "this never happens" with a case where it does happen.
- When a test would need broad harness setup, brittle mocks, timing or production-only state, use the closest executable check instead: a targeted script, a reproduction command, browser automation or a log assertion. Prefer no new test over a bad one.
- Never change a test to match a wrong implementation. Weaken an assertion only when the intended behavior changed, and say why.

## Debugging

- Reproduce first. Fix the first place the system did something it should not do, not the place the symptom surfaced.
- Decide whether the triggering state is legitimate. If it is, handle it where the code broke. If it should never exist, find what produced it. Guards, retries, swallowed errors and clamped values hide bugs.
- Fix every instance of the same fault.
- When two fixes that share one premise fail the same check, write the premise down and test it directly before writing another fix.

## Done

- Verify against the real artifact: run the feature, read the actual value and inspect the diff. Compilation, cached output and self-reports do not count. When a check fails, suspect the observation before the system.
- Report the failing-before and passing-after evidence. If it could not be shown, say why and name the check that replaced it.

## Recurring failures

- When the same correction appears twice, encode it as a lint, type, runtime check or script, and delete the prose it replaces. If the lesson needs judgment, keep the instruction and add an example of the failure.
- After a deep investigation, propose the cheap, always-on signal that would have shown the cause at first look.

Adapted from pstack's **tdd** skill and its prove-it-works, test-behavior-not-implementation, fix-root-causes, attack-the-premise and encode-lessons-in-structure principles. See the [notice](../NOTICE.md).
