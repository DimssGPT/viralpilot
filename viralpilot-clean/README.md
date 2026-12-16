# ViralPilot

**An evidence-first AI social growth research agent for Claude Code.** ViralPilot audits your X account, discovers relevant creators, verifies examples of high-performing public posts, extracts reusable content patterns, creates original posts in your voice, and prepares approved content for publishing through Typefully.

> ViralPilot is the research and strategy layer. Typefully provides the publishing connection. Installing this Skill alone does not connect social accounts or publish posts.

## What it does

- Audits account positioning, voice, topics, formats, and available performance data.
- Discovers up to 20 relevant competitor or inspiration accounts when accessible evidence allows.
- Links directly to researched profiles and example posts.
- Separates verified post metrics from visible engagement signals and unavailable private analytics.
- Avoids unsupported claims about reach, originality, or who published a story first.
- Extracts repeatable content mechanics without copying creators' wording or personal stories.
- Builds content pillars, a 7-day calendar, and measurable experiments.
- Drafts complete, original X posts in the user's voice.
- Uses Typefully MCP tools to create drafts or schedule approved content.
- Reviews connected analytics and adjusts future experiments.

## Evidence standards

ViralPilot must never invent accounts, post URLs, dates, views, likes, reposts, follower counts, or quotes. Every researched account should have a profile link; every example post should have its own direct link. Metrics must be visibly attributable to the exact post and labelled with the date checked when available.

Public likes, replies, and reposts are engagement signals — they are not impressions. Public X pages do not reliably expose private impressions or full account analytics. ViralPilot must disclose the actual number of accounts and posts reviewed and must not fill a requested quota with unrelated examples.

## Repository layout

```text
viralpilot/
├── README.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── .gitignore
└── skills/
    └── viralpilot/
        ├── SKILL.md
        ├── references/
        │   └── workflow.md
        └── examples/
            └── first-run-prompt.md
```

## Install

```bash
npx skills add DimssGPT/viralpilot --skill viralpilot -a claude-code
```

## Connect Typefully

Add the official Typefully MCP server to Claude Code:

```bash
claude mcp add typefully --transport http --url "https://mcp.typefully.com/mcp" --scope user
```

Then run `/mcp` in Claude Code and complete Typefully's OAuth authorization in your browser. Confirm that Typefully tools are available before asking ViralPilot to schedule content.

- Typefully MCP endpoint: <https://mcp.typefully.com/mcp>
- Official setup guide: <https://support.typefully.com/en/articles/13128440-typefully-mcp-server>

## Try it

```text
/viralpilot

Audit my X account: https://x.com/YOUR_HANDLE
Find 20 comparable accounts in my niche. Include direct profile links and up to 3 verified recent posts per account.
Show the visible metrics and clearly label unavailable data.
Create 10 complete, original posts based on the verified patterns.
Do not schedule or publish anything.
```

When ready to schedule:

```text
Prepare these approved posts in Typefully for next week.
Show me every post, destination, date, time, and timezone. Ask for my approval before scheduling.
```

## Requirements and limitations

- Claude Code with Agent Skills support.
- Web/search access for public account and competitor research.
- A Typefully account with the relevant social accounts connected.
- Typefully MCP connected to Claude Code for scheduling/publishing actions.
- Research coverage depends on accessible sources and tools. If 20 qualified accounts or three posts per account cannot be verified, ViralPilot must report the actual coverage instead of guessing.
- Private impressions and full account analytics require an authorized analytics connection or user-provided export.
- No growth or virality outcome is guaranteed.

## Safety

ViralPilot defaults to drafts and explicit approval before scheduling or publishing. Never put passwords, OAuth tokens, or session cookies in prompts, source files, or GitHub. Do not bypass platform restrictions or automate spam, fake engagement, mass follows, or unsolicited DMs.

## Project status

Open-source MVP. Research and publishing behavior should be validated in the user's Claude Code environment with the available web/search tools and Typefully MCP connection.

## License

MIT — see [LICENSE](LICENSE).
