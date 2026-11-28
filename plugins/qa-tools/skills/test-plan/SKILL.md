---
name: test-plan
description: Write a structured test plan for a feature, change or screen. Use when asked for a "test plan", "test cases", "what should I test" or "QA checklist".
---

# Test plan

Create a concise test plan for the feature or change the user describes. If it is unclear what is being tested, ask one short question first.

## Output

1. **Scope** — what is and isn't covered (1-3 lines).
2. **Test cases** — a table with columns: ID, Scenario, Steps, Expected result, Priority (High/Med/Low).
3. **Edge cases** — empty input, very long input, special characters, slow or offline network, rapid repeated taps, small screens.
4. **Regression risks** — existing behaviour the change might break.

Cover the happy path first, then failures. Keep each case independent and verifiable. Match the user's language.
