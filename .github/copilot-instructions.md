Use Swift Testing (`import Testing`) as the default testing style for new tests.

Project testing conventions:
- Prefer `#expect` for assertions and `#require` for preconditions/unwraps.
- Prefer parameterized tests over repetitive test functions.
- Keep tests parallel-safe and deterministic (no hidden shared state).
- Keep XCTest migration incremental and non-disruptive.
- Include clear, descriptive test names that encode behavior and expected outcomes.

When producing test changes:
- Explain migration boundaries if both XCTest and Swift Testing are present.
- Avoid broad refactors unrelated to the test objective.
