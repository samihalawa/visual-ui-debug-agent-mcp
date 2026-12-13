# VUDA Hosted

VUDA Hosted checks what a browser renders on two supported public hosts. Connect an MCP client using Streamable HTTP at `https://aiplugins.megawebs.com/mcp/vuda`. The service does not require an account or API key. Start with the [VUDA demo page](https://aiplugins.megawebs.com/vuda/demo) or `https://example.com/`.

| Tool | Inputs | Result |
| --- | --- | --- |
| `inspect_page` | `url`, optional `viewport` | Rendered text, title, HTTP status, and recent console errors |
| `compare_viewports` | `url` | Separate desktop and mobile viewport screenshots, with page status and title |
| `verify_visible_text` | `url`, `expected`, optional `viewport` | Whether the exact text is visible at the selected viewport |

The viewport defaults to `desktop` and also accepts `mobile`. Checks use fresh browser contexts. A page may render without assets from unsupported hosts. The service accepts only HTTPS URLs on `aiplugins.megawebs.com` and `example.com`.

For a quick test, ask your client to compare desktop and mobile screenshots of the demo page or check whether the exact text “Visible text check” is visible on mobile.

[Privacy](hosted-privacy.md) · [Service terms](hosted-terms.md) · [Support](https://github.com/samihalawa/visual-ui-debug-agent-mcp/issues)
