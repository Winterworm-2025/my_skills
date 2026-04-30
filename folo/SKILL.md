---
name: folo
description: RSS feed subscription and timeline reader for AI agents. Use this whenever the user mentions RSS feeds, feed subscriptions, reading timelines, following blogs or news sources, unread articles, OPML import/export, or wants to browse or manage RSS/Atom feeds. This skill supports the Folo CLI (RSSNext/Folo) and can help users subscribe to feeds, read articles, check unread counts, and manage their RSS subscriptions. Trigger whenever the user asks about RSS, Atom feeds, feed readers, or following content via RSS.
version: 1.0.0
---

# Folo Skill

Folo is an RSS feed subscription and timeline reading tool. This skill enables Claude to manage RSS subscriptions, browse timeline entries, read article content, and more using the `folocli` command-line interface.

## Quick Start

**Always use this execution pattern — no global install needed:**
```
npx --yes folocli@latest <command>
```

## Authentication

Before using Folo, authenticate with one of these methods:

1. **Interactive login:**
   ```bash
   npx --yes folocli@latest login
   ```

2. **Token-based login** (automated/CI environments):
   ```bash
   export FOLO_TOKEN="your-token-here"
   ```

## Output Formats

Default output is JSON: `{"ok": true, "data": {}, "error": null}`

Switch output format with `--format`:
- `--format json` — JSON (default)
- `--format table` — Human-readable table
- `--format text` — Plain text

## Core Commands

### Timeline
Fetch entries from your subscription timeline.

```bash
# List recent timeline entries
npx --yes folocli@latest timeline

# Fetch timeline entries with limit
npx --yes folocli@latest timeline --limit 20
```

### Entries
View and read individual entries/articles.

```bash
# Get entry details by ID
npx --yes folocli@latest entry get <entry-id>

# Read entry content
npx --yes folocli@latest entry read <entry-id>
```

### Subscriptions
Manage your RSS feed subscriptions.

```bash
# List all subscriptions
npx --yes folocli@latest subscription list

# Add a new subscription
npx --yes folocli@latest subscription add <feed-url>

# Remove a subscription
npx --yes folocli@latest subscription remove <feed-url>
```

### Unread
Check and manage unread items.

```bash
# Get unread count
npx --yes folocli@latest unread count

# List unread items
npx --yes folocli@latest unread list
```

### OPML
Import and export your feed subscriptions.

```bash
# Export subscriptions to OPML
npx --yes folocli@latest opml export

# Import subscriptions from OPML
npx --yes folocli@latest opml import <file-path>
```

### Search
Discover new feed sources.

```bash
# Search for feeds by keyword
npx --yes folocli@latest search discover <keyword>
```

## Common Workflows

### Subscribe to a new feed
1. Find the feed URL (often ends in `.rss`, `.atom`, or `/feed`)
2. Add it: `npx --yes folocli@latest subscription add <feed-url>`
3. Verify: `npx --yes folocli@latest subscription list`

### Read articles from your timeline
1. Check unread: `npx --yes folocli@latest unread count`
2. List items: `npx --yes folocli@latest timeline --limit 10`
3. Read specific entry: `npx --yes folocli@latest entry read <entry-id>`

### Backup and restore subscriptions
1. Export: `npx --yes folocli@latest opml export > subscriptions.opml`
2. Import on another system: `npx --yes folocli@latest opml import subscriptions.opml`

## Troubleshooting

- **Authentication errors**: Re-run `npx --yes folocli@latest login` or check `FOLO_TOKEN` is set
- **Feed not found**: Verify the URL is a valid RSS/Atom feed
- **Command not found**: Ensure you're using `npx --yes folocli@latest` (not `folocli` directly)

## Requirements

- Node.js/npm must be installed on the system