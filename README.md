# MD: social media scheduler for AI agents

[MD](https://mosewidigital.com) is a social media scheduler: write a post once, pick your accounts and a time, and MD
posts it for you on Instagram, TikTok, Facebook and more.

This repository teaches AI agents how to use MD through its MCP connector, so you can plan and schedule posts by just
asking Claude (or another MCP-capable assistant). Posts an agent creates always wait in MD's Approvals: nothing is
published until you approve it in MD.

## 1. Connect MD to your assistant

MD's MCP server: `https://mosewidigital.com/mcp` (streamable HTTP, OAuth: you sign in with your own MD account).

- **Claude (web, desktop, phone):** find **MD: Social Media Scheduler** in Claude's connector directory, or add a custom
  connector with the address above. Then click **Connect** and allow MD.
- **Claude Code:** `claude mcp add --transport http md https://mosewidigital.com/mcp`, then run `/mcp` to sign in.
- **Other MCP clients:** add a remote MCP server with the address above; the client opens MD's sign-in page.

No MD account yet? Start free at https://mosewidigital.com: 30 posts a month, no card.

## 2. Add the skill (optional)

`skills/md-social-media-scheduler/SKILL.md` is an [Agent Skill](https://agentskills.io) with MD's tools, the usual jobs
step by step and the rules for writing posts. Copy that folder into your agent's skills folder (for Claude Code:
`.claude/skills/` in a project, or the same folder in your home directory for every project), or install it with
`npx skills add mosewi-digital/md-social-media-scheduler`.

## 3. Ask

- "Look at my MD results and plan next week's posts."
- "Upload the video on my desktop and schedule it for Friday 18:00 on Instagram and TikTok."
- "Move my Thursday post to Saturday morning."

## What the connector can do

| Tool | What it does |
| --- | --- |
| `get_overview` | Your plan, brands, connected accounts, posts waiting for approval, failed and upcoming posts. |
| `list_accounts` | Your connected accounts and the post types each one accepts. |
| `list_posts` | Your posts, filtered by status, platform and dates. |
| `get_results` | How your posts did: views, reach, likes, comments, shares, saves, best and weakest posts. |
| `import_media_from_link` | Save a photo or video from a public link (max 100 MB). |
| `create_upload_link` + `finish_upload` | Upload a file from your computer (max 100 MB). |
| `create_post` | Create a post for up to 5 accounts. It waits in Approvals. |
| `reschedule_post` | Move a post that hasn't gone out yet. |
| `cancel_post` | Stop a post that hasn't gone out yet (nothing is deleted). |

The connector only works with your own MD data, after you sign in. You can disconnect it at any time in
MD > Settings > Use MD in Claude.

## Help

- Docs: https://mosewidigital.com/claude
- Privacy: https://mosewidigital.com/privacy
- Email: info@mosewidigital.com

The MD team
