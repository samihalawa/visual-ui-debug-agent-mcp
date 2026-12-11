# VUDA (Visual UI Debug Agent)

VUDA pairs a local Playwright MCP server with three skills for reproducing UI defects, verifying multi-step user flows, and comparing responsive layouts. Use it with a development site, staging environment, or another web interface you are authorized to test.

## What’s included

| Skill | When to use it |
|---|---|
| `debug-web-ui` | Reproduce a defect, inspect the DOM and console, and verify a fix. |
| `verify-user-flow` | Run a browser journey with explicit assertions and evidence for the first failure. |
| `compare-responsive-ui` | Compare desktop and mobile states using matched screenshots. |

The plugin launches the published `visual-ui-debug-agent-mcp@1.1.0` package using Node.js 20 or newer. It starts an isolated browser context with Playwright Chromium or installed Google Chrome. The first launch needs access to npm. On a machine without either browser, install Chromium with `npx playwright install chromium`.

## Install

For Claude Code, add the GitHub repository as a marketplace and install the plugin:

```text
/plugin marketplace add samihalawa/visual-ui-debug-agent-mcp
/plugin install vuda@vuda-plugins
```

In Codex, add the same marketplace and install VUDA in a local desktop workspace:

```sh
codex plugin marketplace add samihalawa/visual-ui-debug-agent-mcp
codex plugin add vuda@vuda-plugins
```

For Antigravity, from the root of a clone of the VUDA repository:

```sh
agy plugin install ./plugins/vuda
```

Try asking VUDA to check a local or staging route at two viewport sizes and list what it verified, with screenshots and console evidence. The browser and its artifacts run on your machine, and selected tool results are returned to the host application.

For project documentation and support, see the [VUDA repository](https://github.com/samihalawa/visual-ui-debug-agent-mcp) and [issue tracker](https://github.com/samihalawa/visual-ui-debug-agent-mcp/issues).
