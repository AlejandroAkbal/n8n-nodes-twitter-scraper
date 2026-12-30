<p align="center">
  <img src=".github/art/icon.png" alt="n8n Twitter Scraper node icon" width="96" height="96" />
</p>

<h1 align="center">n8n Twitter Scraper</h1>

<p align="center">
  <strong>Automate X (Twitter) inside self-hosted n8n workflows without official API subscription fees.</strong><br />
  Community node (<code>n8n-nodes-twitter-scraper</code>) powered by <code>rettiwt-api</code> with 10 Tweet and User operations, binary media uploads, search filters, and optional proxy support.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/n8n-nodes-twitter-scraper">
    <img src="https://img.shields.io/npm/v/n8n-nodes-twitter-scraper?color=E5483F&logo=npm&logoColor=white" alt="npm package version" />
  </a>
  <a href="https://docs.n8n.io/integrations/community-nodes/">
    <img src="https://img.shields.io/badge/n8n-community%20node-FF6D5A?logo=n8n&logoColor=white" alt="n8n community node" />
  </a>
  <a href="LICENSE.md">
    <img src="https://img.shields.io/github/license/AlejandroAkbal/n8n-nodes-twitter-scraper" alt="MIT License" />
  </a>
  <a href="package.json">
    <img src="https://img.shields.io/badge/node-%3E%3D18.10-339933?logo=node.js&logoColor=white" alt="Node.js 18.10 or newer" />
  </a>
</p>

## Workflow overview

<p align="center">
  <img
    src=".github/art/workflow-preview.png"
    alt="n8n workflow canvas connecting Schedule Trigger to the Twitter Scraper community node and returning structured tweet JSON items"
    width="800"
  />
</p>

Connect any trigger in n8n to the **Twitter Scraper** node to search tweets, fetch user profiles and timelines, upload binary media, or publish posts and replies.

## Quick start in n8n

### Option 1: Install from the n8n UI (recommended)

1. Open your self-hosted n8n instance and go to **Settings > Community Nodes**.
2. Click **Install a community node**.
3. Enter `n8n-nodes-twitter-scraper` and confirm installation.

For details on enabling community nodes, follow the [n8n community nodes installation guide](https://docs.n8n.io/integrations/community-nodes/installation/).

### Option 2: Manual installation

```bash
pnpm i n8n-nodes-twitter-scraper
```

### Copyable starter workflow

Paste this JSON directly onto an n8n canvas to test **Tweet > Search**, then attach your `Twitter Scraper API` credentials:

```json
{
  "name": "Search recent tweets",
  "nodes": [
    {
      "parameters": {},
      "id": "manual-trigger-1",
      "name": "Manual Trigger",
      "type": "n8n-nodes-base.manualTrigger",
      "typeVersion": 1,
      "position": [240, 300]
    },
    {
      "parameters": {
        "resource": "tweet",
        "operation": "search",
        "searchText": "n8n",
        "limit": 20,
        "additionalFields": {}
      },
      "id": "twitter-scraper-1",
      "name": "Twitter Scraper",
      "type": "n8n-nodes-twitter-scraper.twitterScraper",
      "typeVersion": 1,
      "position": [480, 300]
    }
  ],
  "connections": {
    "Manual Trigger": {
      "main": [
        [
          {
            "node": "Twitter Scraper",
            "type": "main",
            "index": 0
          }
        ]
      ]
    }
  }
}
```

## Supported operations

The node exposes 10 operations across two resources (`Tweet` and `User`). Tweet targets accept either a numeric Tweet ID or a `twitter.com` status URL.

### Tweet operations

| Operation | Inputs and options | Output |
| :--- | :--- | :--- |
| **Create** | `text` (required), optional `mediaId`, optional `inReplyToStatusId` (ID or URL) | `{ tweetId }` |
| **Delete** | `tweetId` (ID or URL) | Deletion status |
| **Upload Media** | `binaryPropertyName` (binary input property name) | `{ mediaId }` |
| **Retweet** | `tweetId` (ID or URL) | Action status |
| **Unretweet** | `tweetId` (ID or URL) | Action status |
| **Like** | `tweetId` (ID or URL) | Action status |
| **Unlike** | `tweetId` (ID or URL) | Action status |
| **Search** | `searchText`, `limit` (default `20`), optional `startTime`, `endTime`, `fromUsers` (comma-separated without `@`) | Array of tweet objects |

### User operations

| Operation | Inputs and options | Output |
| :--- | :--- | :--- |
| **Get** | `user` (username without `@`) | User profile object |
| **Get Timeline** | `user` (username without `@`), `limit` (default `20`) | Array of user tweets |

## Credentials and proxy setup

Create a **Twitter Scraper API** credential (`twitterScraperApi`) in n8n with:

1. **API Key:** A cookie-derived authentication key generated through [Rettiwt-API](https://github.com/Rishikant181/Rettiwt-API#Authentication). It authenticates against X's web interface instead of the paid official API.
2. **Proxy URL (optional):** An HTTP/HTTPS proxy string such as `http://user:pass@host:port`. The node validates the URL before calling `rettiwt-api` and routes requests through it to help manage rate limits.

## Comparison with official X API nodes

| Feature | n8n Twitter Scraper | Built-in n8n X (Twitter) v2 node | Paid scraping SaaS APIs |
| :--- | :--- | :--- | :--- |
| **License** | MIT (open source) | Fair-code (n8n) | Proprietary |
| **Official X API fee** | $0 (web cookie auth via `rettiwt-api`) | Paid Basic/Pro tier required for search and read | Per-request or monthly credit fee |
| **Search and timelines** | Included (`tweet:search`, `user:getTimeline`) | Restricted on Free tier | Included |
| **Post, reply, and media upload** | Included | Included (rate-capped on Free tier) | Read-only on most services |
| **Custom proxy support** | Built into node credentials | Not applicable | Managed by vendor |
| **Stability** | Depends on X web endpoints | Official versioned API | Vendor-maintained |

## Compatibility

- **n8n:** Self-hosted n8n instances supporting community nodes (`n8nNodesApiVersion: 1`).
- **Node.js:** `>= 18.10`
- **Package manager:** `pnpm >= 9.1` (for local development)
- **Underlying client:** `rettiwt-api ^4.2.0`

## Development

```bash
git clone https://github.com/AlejandroAkbal/n8n-nodes-twitter-scraper.git
cd n8n-nodes-twitter-scraper
pnpm install
pnpm build
pnpm lint
```

To test your local build inside a local n8n instance:

```bash
pnpm link --global
mkdir -p ~/.n8n/custom/n8n-nodes-twitter-scraper
cd ~/.n8n/custom/n8n-nodes-twitter-scraper
pnpm link n8n-nodes-twitter-scraper
n8n start
```

## Known limits

- Unverified community nodes run on self-hosted n8n instances and are not installable on managed n8n Cloud.
- Because `rettiwt-api` interacts with X's web interface, upstream endpoint or cookie-format changes on X can require updating `rettiwt-api` and refreshing your API key.
- URL-mode tweet locators match `twitter.com/<user>/status/<id>` URLs (use the numeric Tweet ID directly if copying an `x.com` link).
- Aggressive polling from a single IP can trigger X rate limits. Use a reasonable schedule interval or configure the optional `Proxy URL` field.

## License

[MIT](LICENSE.md)
