# Capability and evidence matrix

ViralPilot is a Claude Code Skill. It supplies instructions and workflows; it does not itself provide a browser, search engine, X API credentials, social login or publishing authorization.

## Capability matrix

| Task | Primary path | Fallback | Cannot honestly claim |
|---|---|---|---|
| Discover X creators | Search/web tools | User-supplied handles | That a search result was opened |
| Verify a profile | Live authenticated browser | User-provided profile evidence | Identity confirmation from handle text alone |
| Verify a post | Open exact post URL in browser | User-provided screenshot/export | Post authorship from a search snippet |
| Read public metrics | Exact post page or authorized source | Mark unavailable | Private impressions from public likes/views |
| Audit own analytics | Typefully analytics tools if actually exposed, X export or authorized connector | Public post sample | Full account analytics without a data source |
| Draft content | Skill + verified facts + user's voice | Ask for missing personal context | User experiences or facts not supplied |
| Create/schedule posts | Typefully MCP | Copy-ready drafts in chat | Successful publication without tool confirmation |

## Evidence labels

- **Browser-verified:** exact page opened and relevant content inspected.
- **Connected-source verified:** returned by an authorized integration; name the source.
- **User-provided:** user supplied the evidence.
- **Search-index lead:** snippet/result only; not verified.
- **Unavailable:** no trustworthy observation was possible.

Never combine these into a single "verified" total.

## Browser integration: Claude in Chrome

Claude Code can integrate with the Claude in Chrome extension. It uses the user's signed-in browser session and performs visible browser actions. The user handles login and human verification. This is the preferred path for X pages that require an authenticated session.

Requirements and availability may change; follow the current official guide:
https://code.claude.com/docs/en/chrome

Start with `claude --chrome` or enable the integration with `/chrome`. Check `/chrome` for connection status. If the extension is disconnected, reconnect it or restart the browser/session.

A browser connection does not guarantee X access. X may still deny, challenge, rate-limit or hide content. Stop when that happens; do not evade controls.

## Search-only mode

Without browser access, search can identify candidate profiles and URLs. Search snippets may be stale or misattributed. They are leads only. The report must say that zero profiles/posts were opened if that is what happened.

## Typefully

Typefully MCP uses OAuth and may expose drafting, scheduling, queue, published-post and analytics capabilities. The actual tools and fields can vary. Inspect the current MCP tool list and schemas before acting. Do not assume analytics fields exist merely because Typefully is connected.

Official guide:
https://support.typefully.com/en/articles/13128440-typefully-mcp-server

Endpoint:
https://mcp.typefully.com/mcp

## X metrics terminology

- Views: public view count displayed by X where available; not necessarily unique viewers.
- Impressions/reach: use only when an authorized analytics source returns them.
- Likes, replies, reposts: engagement metrics, not impressions.
- Follower count: account-level context, not a post reach metric.

Metric availability depends on post type, page access and source. Record unavailable fields instead of estimating.
