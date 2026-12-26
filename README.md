<p align="center">
  <img src="assets/icon.png" width="80" height="80" alt="Meta">
</p>

<h1 align="center">Meta MCP Server</h1>

<p align="center">
  <strong>Facebook, Instagram, Threads and Meta ads, from your AI assistant</strong><br>
  <sub>Facebook Pages &middot; Instagram &middot; Threads &middot; Ads Manager &middot; Commerce &middot; Conversions API &middot; Insights</sub>
</p>

> **Archived.** Development continues at [holms/meta-mcp-server-next](https://github.com/holms/meta-mcp-server-next) (`meta-mcp-server-next` on npm).

<p align="center">
  <code>200 tools</code> &bull;
  <code>Graph API v21.0</code> &bull;
  <code>Node.js 20+</code>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@oliverames/meta-mcp-server"><img src="https://img.shields.io/npm/v/@oliverames/meta-mcp-server?style=flat-square&color=f5a542" alt="npm"></a>
  <a href="https://github.com/oliverames/meta-mcp-server/releases/tag/v2.0.2"><img src="https://img.shields.io/github/v/release/oliverames/meta-mcp-server?style=flat-square&color=f5a542&label=MCPB" alt="MCPB release"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-f5a542?style=flat-square" alt="License"></a>
  <a href="https://www.buymeacoffee.com/oliverames"><img src="https://img.shields.io/badge/Buy_Me_a_Coffee-support-f5a542?style=flat-square&logo=buy-me-a-coffee&logoColor=white" alt="Buy Me a Coffee"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &bull;
  <a href="#what-you-can-do">What you can do</a> &bull;
  <a href="docs/tools.md">All 200 tools</a> &bull;
  <a href="#configuration">Configuration</a> &bull;
  <a href="#architecture">Architecture</a>
</p>

---

Meta MCP Server is a connector for AI assistants that support the Model Context Protocol (MCP). Once it's set up with your Meta access token, you can ask your assistant to publish posts, answer comments and messages, check analytics and manage ad campaigns across Meta's business platforms.

## Why this exists

Managing social media across Facebook Pages, Instagram, Threads, Ads Manager and Commerce means juggling several dashboards, each with its own API quirks and token flows. This server puts the Meta Graph API behind one MCP interface, so your assistant can publish, analyze, run ads and moderate in one conversation. When something goes wrong, the error says what to do: an expired token comes with a link to make a new one, and a missing permission is named along with where to grant it.

## Quick start

You need Node.js 20 or newer. Add this to your MCP client config:

```json
{
  "mcpServers": {
    "meta": {
      "command": "npx",
      "args": ["-y", "@oliverames/meta-mcp-server"],
      "env": {
        "META_ACCESS_TOKEN": "your_token_here"
      }
    }
  }
}
```

> Need a token? Go to the [Graph API Explorer](https://developers.facebook.com/tools/explorer), select your app, and generate one. See [Configuration](#configuration) for details.

### Install with MCPB

For Claude Desktop and other MCPB-compatible clients, [download `meta-mcp-server-2.0.2.mcpb`](https://github.com/oliverames/meta-mcp-server/releases/download/v2.0.2/meta-mcp-server-2.0.2.mcpb) from the [v2.0.2 release](https://github.com/oliverames/meta-mcp-server/releases/tag/v2.0.2). The bundle includes the Meta favicon, production runtime dependencies, and setup prompts for your Meta token and an optional Threads token.

The desktop bundle stays on 2.0.2. The source in this repository is version 3.0.1, with the security updates and the Node 20 minimum.

### From source

```bash
git clone https://github.com/oliverames/meta-mcp-server.git
cd meta-mcp-server
npm install && npm run build
```

## What you can do

The server covers publishing to Facebook Pages, Instagram and Threads, comments and direct messages, analytics, ad campaigns, product catalogs, live video, and searches of Meta's public Ad Library. A few things you can ask:

```
> Schedule tomorrow's Facebook post for 9am
> Show me unanswered Instagram DMs
> How did our Instagram perform this month?
> Create an automated rule: pause ads over $5 CPA
> What ads is Nike running in the US right now?
```

There are many more in [example requests](docs/examples.md), and every tool is listed in the [tool reference](docs/tools.md).

## Configuration

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `META_ACCESS_TOKEN` | Yes | None | Long-lived Meta Graph API token for Facebook Pages, Instagram, Ads Manager, Commerce, Conversions API, Audiences, Insights, and utility tools. |
| `THREADS_ACCESS_TOKEN` | No | None | Threads API token. Required only for Threads publishing, replies, and insights tools. |
| `SENTRY_DSN` | No | None | Turns on optional error reporting to that Sentry project. See [Error reporting](#error-reporting). |

### 1. Create a Meta App

Go to [developers.facebook.com](https://developers.facebook.com) → **My Apps** → **Create App** → choose **Business** type. Add **Facebook Login**, **Pages API**, **Instagram Graph API**, and **Marketing API**.

### 2. Generate Tokens

Get a token from the [Graph API Explorer](https://developers.facebook.com/tools/explorer), then exchange it for a long-lived token (60 days):

```bash
curl "https://graph.facebook.com/oauth/access_token?\
grant_type=fb_exchange_token&\
client_id=YOUR_APP_ID&\
client_secret=YOUR_APP_SECRET&\
fb_exchange_token=SHORT_LIVED_TOKEN"
```

> **For permanent access**, create a System User token in Business Manager → System Users.

Threads uses a separate token via `graph.threads.net` OAuth, so see [Threads API docs](https://developers.facebook.com/docs/threads/get-started).

### Error reporting

Error reporting is off by default. If you set `SENTRY_DSN`, unexpected tool failures (code errors, Graph API 5xx responses, network failures, and timeouts) and fatal errors are sent to that Sentry project. Without it, `@sentry/node` is never loaded. Reporting needs Node 20.19 or newer and is skipped quietly on older runtimes.

Each report carries only the error type, a fixed message, stack frames with package-relative paths, the tool name, and the HTTP status of a failed Graph API response. Access tokens, post and message content, comments, ad and audience data, customer data, tool arguments, error messages, Graph API responses, breadcrumbs, user data, and request data are removed before anything is sent. Missing tokens and Graph API 4xx answers are not reported.

### 1Password Integration

If `META_ACCESS_TOKEN` or `THREADS_ACCESS_TOKEN` are not set in the environment, the server automatically attempts to resolve them from [1Password CLI](https://developer.1password.com/docs/cli/):

```
op://Development/Meta Access Token/credential
op://Development/Threads Access Token/credential
```

This means you can skip setting env vars entirely if you have `op` installed and a service account or session active. The fallback adds ~1-2s to startup per token and is silently skipped if 1Password is unavailable.

### 3. Grant Permissions

| Permission | Required for |
|:---|:---|
| `pages_show_list` | Listing pages |
| `pages_read_engagement` | Page insights, reactions |
| `pages_manage_posts` | Creating, editing, deleting posts |
| `pages_manage_metadata` | Page settings, webhooks, profile picture, cover photo |
| `pages_read_user_content` | Tagged posts, visitor posts, ratings |
| `pages_messaging` | Reading and sending messages, automated responses |
| `instagram_basic` | Instagram account info |
| `instagram_content_publish` | Publishing photos, reels, stories, carousels |
| `instagram_manage_insights` | Instagram analytics |
| `instagram_manage_comments` | Comment management |
| `instagram_manage_messages` | Instagram DMs |
| `ads_read` | Reading campaigns, ad sets, ads, insights |
| `ads_management` | Creating and managing ads, A/B tests |
| `business_management` | Business Manager assets, product catalogs |
| `catalog_management` | Product catalog CRUD |
| `threads_basic` | Threads profile and posts |
| `threads_content_publish` | Publishing to Threads |
| `threads_manage_insights` | Threads analytics |
| `threads_manage_replies` | Managing Threads replies |

### 4. Connect to Your MCP Client

For Claude Code, add this to `~/.claude/settings.json`:

```json
{
  "mcpServers": {
    "meta": {
      "command": "node",
      "args": ["/absolute/path/to/meta-mcp-server/dist/index.js"],
      "env": {
        "META_ACCESS_TOKEN": "your_long_lived_token",
        "THREADS_ACCESS_TOKEN": "your_threads_token"
      }
    }
  }
}
```

It works with any MCP client that supports stdio transport. `THREADS_ACCESS_TOKEN` is optional, and only the Threads tools need it.

---

## How it works

The server starts without any tokens configured, so it won't crash or show as "failed" in your MCP settings. When you call a tool without proper auth, you get a clear setup message.

Call `meta_list_pages` first, because it caches the page-scoped access tokens required for all Page and Instagram operations.

### Error messages

Every error message tells you what went wrong, why, and how to fix it:

| What happened | What you see |
|:---|:---|
| No token set | Step-by-step setup instructions with link to Graph Explorer |
| Token expired (code 190) | Direct link to regenerate at developers.facebook.com |
| Missing permission (code 10/200) | Names the exact permission needed and where to grant it |
| Rate limited (429) | Tells you to wait, links to Meta's rate limit docs |
| Page token missing | Reminds you to call `meta_list_pages` first |
| Network unreachable | "Cannot reach graph.facebook.com: check your connection" |

### Refreshing tokens

Long-lived tokens expire after 60 days. Use `meta_debug_token` to check expiry, then refresh:

```bash
curl "https://graph.facebook.com/oauth/access_token?\
grant_type=fb_exchange_token&\
client_id=APP_ID&client_secret=APP_SECRET&\
fb_exchange_token=CURRENT_TOKEN"
```

> For permanent tokens, create a System User in Business Manager → System Users.

---

## Architecture

```
src/
├── index.ts              Server entry point (stdio transport)
├── constants.ts          API versions, base URLs, field constants
├── types.ts              TypeScript interfaces for Meta entities
├── services/
│   ├── api.ts            MetaApiClient, dual Graph + Threads API
│   └── utils.ts          Error handling, formatting, shared schemas
└── tools/
    ├── pages.ts          53 Facebook Page tools
    ├── instagram.ts      37 Instagram tools
    ├── ads.ts            62 Ads Manager tools
    ├── threads.ts        22 Threads tools
    ├── commerce.ts       10 Commerce/Catalog tools
    ├── conversions.ts     2 Conversions API tools
    ├── audiences.ts       5 Audience tools
    ├── insights.ts        4 Insight tools
    ├── charts.ts          2 Chart generation tools
    ├── ad_library.ts      1 Ad Library tool
    └── utility.ts         2 Utility tools
```

### Design decisions

- One client talks to both `graph.facebook.com/v21.0` and `graph.threads.net/v1.0`, with separate base URLs and tokens.
- `meta_list_pages` caches page-scoped tokens, and later tools look them up by page ID.
- Instagram and Threads publish in two steps (create a container, then publish it), and the server handles that, including polling while video processes.
- Carousel items are created concurrently with `Promise.allSettled`, and a partial failure reports which items succeeded.
- Every tool validates its parameters with a strict Zod schema.
- Every read tool accepts `response_format: "markdown"` or `"json"`.
- Without tokens, the server starts and returns setup instructions on the first tool call.
- Charts are rendered to PNG through QuickChart.

---

## Graph API compatibility notes

Legacy `meta_search_places` was removed because Meta retired Places Search. `meta_search_targeting_geolocations` finds advertising targeting locations, not replacement place IDs for tagging posts. The legacy fan-demographics tool now reports retired selectors without calling Graph API. Check current Page Insights documentation before choosing replacement metrics and periods.

Page reads retry once after error 190/subcode 2069032 when the failed token maps to exactly one cached Page. The client obtains a fresh token from the documented accounts list using the configured user token. It never refreshes or replays writes. Permission and refresh failures remain errors.

## API coverage

Targets **Meta Graph API v21.0** and **Threads API v1.0**.

| API | Status |
|:---|:---|
| Facebook Pages API | Covered: posts, comments, messaging, insights, events, media, Stories, Reels, Live Video, automated responses |
| Instagram Graph API | Covered: publishing, comments, DMs, broadcast channels, hashtags, business discovery, insights |
| Marketing API | Covered: campaigns, ad sets, ads, creatives, targeting, audiences, pixels, CAPI, A/B testing, Advantage+ |
| Threads API | Covered: publishing (text, image, video, GIF, carousel, link), reply controls, location, insights |
| Commerce API | Supported: product catalog CRUD, product sets |
| Conversions API | Supported: server-side event tracking with test mode |
| Ad Library API | Supported: public transparency search |
| WhatsApp Business API | Not covered, because it needs separate infrastructure and its own token flow |

---

## Development

Use the same commands for local development and contribution checks:

```bash
npm install
npm test            # Vitest
npm run build       # TypeScript compilation
npm run test:watch  # Development mode
```

Development conventions: Zod `.strict()` schemas, `response_format` parameter on read tools, and `errorResult()` for tool errors with `isError: true`.

---

## License

MIT. See [LICENSE](LICENSE).

---

<p align="center">
  <sub>Not affiliated with or endorsed by Meta Platforms, Inc.</sub>
</p>

---

<p align="center">
  <a href="https://www.buymeacoffee.com/oliverames">
    <img src="https://img.shields.io/badge/Buy_Me_a_Coffee-support-f5a542?style=for-the-badge&logo=buy-me-a-coffee&logoColor=white" alt="Buy Me a Coffee">
  </a>
</p>

<p align="center">
  <sub>
    Built by <a href="https://ames.consulting">Oliver Ames</a> in Vermont
    &bull; <a href="https://github.com/oliverames">GitHub</a>
    &bull; <a href="https://linkedin.com/in/oliverames">LinkedIn</a>
    &bull; <a href="https://bsky.app/profile/oliverames.bsky.social">Bluesky</a>
  </sub>
</p>
