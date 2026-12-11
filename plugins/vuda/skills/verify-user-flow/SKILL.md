---
name: verify-user-flow
description: Verify a multi-step staging or local web journey with Playwright, explicit assertions, and evidence for each failure. Use for onboarding, navigation, form, and release smoke tests.
---

# Verify a user flow

1. Define the starting URL, test data, success criteria, and the states that must already exist. For actions that could make a lasting change, use a test system or an explicitly authorized fixture.
2. Use `ui_workflow_validator` for sequenced interactions in one browser session. Give each step a short description and place observable assertions after meaningful transitions. Prefer verifying a stable visible label, URL, or rendered state. Use `captureScreenshots: "failure"` for routine runs and capture the final screen separately if it is useful evidence.
3. If an assertion fails, record the first failed step, URL, visible state, and associated console output. Retry from a known starting point after a fix. Inspect input values and screenshots for test secrets before sharing artifacts.
4. Summarize which assertions passed, where the flow stopped, and the evidence that supports the outcome. A screen that loads establishes that the screen was reached. Confirm an expected result through the page’s actual success state.
