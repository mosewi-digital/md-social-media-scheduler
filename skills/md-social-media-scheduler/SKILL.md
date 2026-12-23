---
name: md-social-media-scheduler
description: Plan, schedule, move, cancel and check social media posts in MD (mosewidigital.com), the social media scheduler for Instagram, TikTok, Facebook and more, through MD's MCP connector. Use when the person asks to plan or schedule posts, post a photo or video, move or cancel a scheduled post, or see which of their posts did best. Posts made this way wait in MD's Approvals until the person approves them in MD.
license: MIT
---

# MD social media scheduler

MD is a social media scheduler: the person writes a post once, picks their accounts and a time, and MD posts it for them.
This skill works through MD's MCP connector at `https://mosewidigital.com/mcp`. The person signs in with their own MD
account (OAuth). If the MD tools below are not available, help them connect first (see the README of this repository).

## The one rule

**Every post you create goes to MD's Approvals and is only published after the person approves it in MD.** You never
publish anything yourself. After creating posts, tell the person they are waiting in MD's Approvals, and share the link
that `create_post` returns.

## Tools

| Tool | What it does |
| --- | --- |
| `get_overview` | Plan and posts used this month, brands, connected accounts (and any that need reconnecting), posts waiting for approval, failed posts in the last 7 days, the next scheduled posts. |
| `list_accounts` | Connected accounts with the `account_id` that `create_post` needs, the platform, the brand, whether it works, and the post types it accepts. |
| `list_posts` | Posts with `post_id`, time (UTC), platform, type, status, account and any error. Filter by `status`, `platform`, `from`/`to`, `limit`. |
| `get_results` | How published posts did per account for the last 7, 30 or 90 days, with the 5 best and 5 weakest posts. TikTok views are not in MD yet. |
| `import_media_from_link` | Save a photo or video from a public https link into MD. Returns a `media_id`. Max 100 MB. |
| `create_upload_link` | For a file on the person's computer: a one-hour link for one HTTP PUT of the file (the exact curl command is in the answer) plus an `upload_key`. |
| `finish_upload` | After that PUT: registers the file in MD and returns its `media_id`. |
| `create_post` | Creates a post for 1-5 accounts. It waits in Approvals until the person approves it. |
| `reschedule_post` | Moves a post that hasn't gone out yet to a new time. An approved post keeps its approval. |
| `cancel_post` | Stops a post that hasn't gone out yet. It stays in MD marked cancelled; nothing is deleted. |

## How to do common jobs

**Plan a week of posts**
1. `get_results` (days 30) to see what worked for this person: best posts, best hours, best post types.
2. `list_accounts` to get the `account_id`s and the post types each account accepts.
3. Get media for each post: `import_media_from_link` for a public link, or `create_upload_link` -> HTTP PUT ->
   `finish_upload` for a local file.
4. `create_post` once per post, with `post_at` in ISO 8601 **with a time zone** (for example
   `2027-01-12T18:00:00+01:00`). Ask the person for their time zone if you don't know it.
5. Tell the person how many posts are waiting in MD's Approvals and give them the link.

**Post a video from this computer (for example in Claude Code)**
1. `create_upload_link` with `file_name`, `content_type` and the file's exact `size_bytes`.
2. Run the curl PUT command from the answer, unchanged.
3. `finish_upload` with the `upload_key` -> `media_id`.
4. `create_post` with that `media_id`.

**Move or stop a post**
1. `list_posts` with `status` `scheduled` or `waiting_for_approval` to find the `post_id`.
2. `reschedule_post` (new `post_at` with a time zone) or `cancel_post`.

## Writing the post

- `caption` is the text. Use a different `caption` per account in `accounts` when the platforms need different text.
- `hashtags`: words without `#`, up to 30.
- `title`: the YouTube video title or Pinterest pin title, max 100 characters. `link`: the page a Pinterest pin opens.
- Media: up to 10 per post. Instagram and TikTok need a photo or video, YouTube a video, Pinterest an image. Several
  images = a carousel where the platform supports it.
- TikTok asks the person to choose who can see each post, and Pinterest needs a board: the person picks these in MD
  before approving. Mention it when you create such posts.
- Write only what is true about the person's business. Don't invent numbers, quotes or results, and don't promise
  views or reach.

## When something goes wrong

- An account that "needs reconnecting" (from `list_accounts` or `get_overview`): the person reconnects it in
  MD > Connections. Until then, posts for that account can't go out.
- A failed post: `list_posts` with `status` `failed` shows the error. MD retries many failures by itself.
- Help and privacy: https://mosewidigital.com/claude and https://mosewidigital.com/privacy, or email info@mosewidigital.com.
