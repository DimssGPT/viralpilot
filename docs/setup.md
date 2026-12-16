# Setup guide

## 1. Install the Skill

```bash
npx skills add DimssGPT/viralpilot --skill viralpilot -a claude-code -g
```

Restart Claude Code. Check that `/viralpilot` is available. If not:

```bash
npx skills list -a claude-code
```

Expected installed skill name: `viralpilot`.

## 2. Enable browser research (recommended)

1. Install the Claude in Chrome extension in Google Chrome.
2. Sign in to X manually in the same Chrome profile.
3. Start Claude Code using `claude --chrome`.
4. Run `/chrome` and confirm that the browser connection is active.
5. Ask ViralPilot to open one profile and one post as a smoke test.

If the extension asks you to sign in, solve CAPTCHA or confirm access, do it yourself. ViralPilot must not bypass those checks.

Official docs: https://code.claude.com/docs/en/chrome

## 3. Connect Typefully (optional)

```bash
claude mcp add typefully --transport http --url "https://mcp.typefully.com/mcp" --scope user
```

Then run `/mcp`, select Typefully and finish OAuth. Restart Claude Code if tools do not appear. Confirm the connected account and available tool set before using any write action.

Official docs: https://support.typefully.com/en/articles/13128440-typefully-mcp-server

## 4. First smoke test

```text
/viralpilot

Check my current search, browser and Typefully connections.
Open https://x.com/x and one recent public post in the live browser.
Tell me whether you actually opened each page and which metrics are visible.
Do not research competitors or create content yet.
```

A successful test means the agent reports the actual rendered content and metrics from the opened page. A list of search snippets is not a successful browser test.

## 5. Run a full audit

Use the prompt in `skills/viralpilot/examples/first-run-prompt.md`.

## Troubleshooting

- **Skill command missing:** check `npx skills list -a claude-code`, confirm the skill is installed globally, then restart Claude Code.
- **Browser unavailable:** run `claude --chrome` and check `/chrome`. If unavailable in the current plan/environment, use search-only mode.
- **X blocks access:** handle login/challenge manually. If access remains blocked, return search leads and disclose that profiles/posts were not verified.
- **Typefully tools missing:** run `/mcp`, finish OAuth, and start a new session.
- **No analytics returned:** the connection may not expose the requested metric. Do not infer it.
