# ViralPilot

**An AI social growth workflow for Claude Code.** Audit your X account, discover comparable creators, learn from high-performing public content patterns, create original posts in your voice, and prepare an approved publishing schedule through Typefully.

> ViralPilot is the strategy layer. Typefully provides the publishing connection. Installing this Skill does not, by itself, connect social accounts or publish posts.

## What it does

- Audits an X account's positioning, voice, topics, formats, and available performance data.
- Finds relevant creators and examples of strong public posts.
- Distinguishes visible engagement signals from private reach/impression metrics.
- Extracts reusable writing and content patterns without copying creators.
- Builds content pillars, experiments, and a 7-day content calendar.
- Drafts original platform-native content.
- Uses Typefully MCP tools to create drafts, schedule, and publish only after user approval.
- Reviews available analytics and adjusts future experiments.

## Requirements

- Claude Code with Agent Skills support.
- Web/search access for public account and competitor research.
- A Typefully account with the relevant social accounts connected.
- Typefully MCP connected to Claude Code for drafting/scheduling/publishing actions.

## Repository layout

```text
viralpilot/
├── README.md
├── LICENSE
└── skills/
    └── viralpilot/
        ├── SKILL.md
        ├── references/
        └── examples/
```

## Install the Skill

```bash
npx skills add YOUR_GITHUB_USERNAME/viralpilot --skill viralpilot -a claude-code
```

Replace `YOUR_GITHUB_USERNAME` with your GitHub username after publishing this repository.

## Connect Typefully

Add the official Typefully MCP server to Claude Code:

```bash
claude mcp add typefully --transport http --url "https://mcp.typefully.com/mcp" --scope user
```

Then run `/mcp` in Claude Code and complete Typefully's OAuth authorization in your browser. Confirm that Typefully tools are available before asking ViralPilot to schedule content.

Typefully MCP endpoint: `https://mcp.typefully.com/mcp`

Official setup guide: https://support.typefully.com/en/articles/13128440-typefully-mcp-server

## Try it

```text
Audit my X account: https://x.com/YOUR_HANDLE
Find 15 comparable accounts in my niche.
Analyze their strongest recent posts and build a 7-day content strategy.
Draft 5 original posts in my voice. Do not schedule anything yet.
```

When you are ready:

```text
Prepare these approved posts in Typefully for next week.
Show me every post, destination, date, time, and timezone before scheduling.
```

## Important limitations

- Public X pages do not reliably expose private impressions or full account analytics. Connect authorized analytics or provide an export when those metrics are needed.
- Competitor discovery depends on the web/search tools available in the Claude Code environment.
- Scheduling and publishing require a working Typefully MCP connection and supported connected social accounts.
- No growth or virality outcome is guaranteed.

## Safety

ViralPilot defaults to drafts and explicit approval before scheduling or publishing. Never put passwords, OAuth tokens, or session cookies in prompts, source files, or GitHub.

## Project status

Initial MVP skill instructions. Real-world validation with Claude Code, web search, and Typefully MCP is still required. Contributions and issue reports are welcome.

## License

MIT — see [LICENSE](LICENSE).
