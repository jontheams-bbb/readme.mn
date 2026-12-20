# RSS Digest Automation (n8n workflow)

A free, ready-to-import **n8n** workflow that checks one or more RSS/Atom feeds on a schedule and sends you a clean email digest of new articles. Useful for following blogs, news sites, job boards or GitHub release feeds without checking them manually.

No code needed — just import the file into n8n and fill in your feed URL and email settings.

## What it does

1. Runs on a schedule (default: every day at 08:00).
2. Reads one or more RSS feeds you list.
3. Filters out articles it has already sent before (so you never get duplicates).
4. Builds a simple HTML digest (title + link + short summary for each item).
5. Sends it to your email.

## Requirements

- A free [n8n](https://n8n.io) instance — either:
  - [n8n Cloud](https://n8n.io/cloud/) free trial, or
  - self-hosted for free with Docker: `docker run -it --rm -p 5678:5678 n8nio/n8n`
- An email account n8n can send from (Gmail, Outlook, or any SMTP account)

## How to use it

1. Download [`rss-digest.json`](./rss-digest.json) from this folder.
2. Open your n8n instance → **Workflows** → **Import from File** → select `rss-digest.json`.
3. Open the **"Set your feeds"** node and replace the example URL with the RSS feed(s) you want to follow.
4. Open the **"Send Email"** node and connect your email credentials (n8n walks you through this).
5. Turn the workflow **Active**. It will now run automatically on the schedule you set.

## Customizing

- **Change the schedule:** edit the *Schedule Trigger* node (e.g. every hour, every Monday, etc.).
- **Follow multiple feeds:** add more URLs in the *Set your feeds* node, one per line.
- **Send to Slack/Telegram instead of email:** swap the *Send Email* node for n8n's Slack or Telegram node — the data format stays the same.

## Why this is safe to use

- It only reads public RSS feeds and sends you an email — it does not access, modify or transmit any of your accounts' data beyond what you connect it to.
- No external scripts, no hidden network calls, no credentials are embedded in the file. You provide your own feed URLs and email connection inside n8n.
- You can open `rss-digest.json` in any text editor before importing it — it's a plain JSON workflow definition, fully readable.

## License

Free to use, copy and adapt.
