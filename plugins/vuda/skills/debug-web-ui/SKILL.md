---
name: debug-web-ui
description: Reproduce a web UI defect using Playwright, inspect DOM and console evidence, and verify a fix in the browser. Use for layout bugs, broken controls, blank screens, and responsive regressions.
---

# Debug a web UI

1. Establish the URL, expected behavior, viewport, and steps to reproduce. Use test data and a page the user is authorized to test.
2. Call `playwright_navigate` and keep the same browser session for steps that depend on navigation or state. Capture the initial screen with `playwright_screenshot` or `screenshot_url` and record the viewport.
3. Use `dom_inspector` to identify the relevant element, and `playwright_console_logs` to check errors from the reproduction. Use `enhanced_page_analyzer` for context when the failure spans several controls or sections. Treat console warnings as supporting evidence until they explain an observed symptom.
4. If the user asked for a fix, make the smallest change that addresses the observed cause. Repeat the original steps at the same viewport and check the nearest related interaction. For responsive failures, include a narrow viewport and the width where the issue appears.
5. Report the URL, steps, expected and actual behavior, evidence, and the final reproduction result. If tools or an authenticated test state are unavailable, preserve the known evidence and identify which checks remain.
