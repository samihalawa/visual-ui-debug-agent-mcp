---
name: compare-responsive-ui
description: Compare desktop and mobile web layouts with repeatable screenshots and DOM evidence. Use for visual regression checks, viewport breakpoints, and before-and-after UI reviews.
---

# Compare responsive UI

1. Establish the reference route or screenshot, viewport dimensions, theme, and page state. Keep fixture data, zoom, and device settings consistent across baseline and candidate captures.
2. Use `screenshot_url` for each matched viewport and use `visual_comparison` when comparable captures are available. Inspect differences around the changed component. Use `dom_inspector` to check clipping, overflow, and whether a control is still visible and usable.
3. Exercise at least one affected interaction at the narrow viewport and again at the corresponding desktop viewport when the interaction differs. Separate intentional design changes from observed defects.
4. Return the routes and viewport dimensions, matched evidence, concrete visual findings, and the interactions run. Mark any viewport or state that was unavailable.
