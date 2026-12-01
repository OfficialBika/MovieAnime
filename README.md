# Anime Movie Bot

A production-oriented Telegram anime and movie catalog bot built with TypeScript, grammY, Teleproto (MTProto), and MongoDB.

## Capabilities

- Anime catalog with paginated episode and resolution selection
- Helper uploads through private bot chat, with caption parsing and review handling
- MTProto session-based source-channel history forwarding and live auto-forwarding
- MongoDB-backed media indexing and duplicate protection
- User media delivery with scheduled message cleanup and retry handling
- Separate bot, session-forwarder, historical importer, and delete-worker processes
- Structured logs, environment validation, Docker Compose deployment, and CI checks

## Architecture

| Process | Entry point | Responsibility |
| --- | --- | --- |
| Bot | `src/bot/index.ts` | Telegram commands, catalog UI, helper inbox, media delivery |
| Session forwarder | `src/importer/auto-forwarder.ts` | Reads source-channel history and forwards new video posts into the bot inbox |
| Historical importer | `src/importer/index.ts` | Parses and indexes an authorized channel's existing history |
| Delete worker | `src/workers/delete-entry.ts` | Processes scheduled message deletion jobs |

The bot uses the Bot API. The forwarder and importer use a separately authorized Telegram user session through Teleproto. Keep the bot token and user session private.

## Requirements

- Node.js 22+
- MongoDB 7+ (or a compatible MongoDB deployment)
- Telegram Bot API token
- For MTProto import/forwarding: Telegram API ID, API hash, and an authorized user session

## Local setup

1. Clone the repository and install dependencies:

   ```bash
   npm install
   cp .env.example .env
   ```

2. Fill in the required values in `.env`. At minimum, set `BOT_TOKEN` and `ADMIN_USER_IDS`.

3. Start MongoDB and run the bot:

   ```bash
   npm run db:indexes
   npm run dev:bot
   ```

For the MTProto forwarder, configure all three session variables (`TELEGRAM_API_ID`, `TELEGRAM_API_HASH`, and `TELEGRAM_USER_SESSION`) and run:

```bash
npm run dev:forwarder
```

The session account must be authorized and must have access to each source channel.

## Docker Compose deployment

Copy `.env.example` to `.env`, configure secrets and IDs, then build and start the long-running services:

```bash
docker compose up -d --build
docker compose ps
docker compose logs -f anime-bot anime-delete-worker
```

By default, Compose starts MongoDB, the bot, and the delete worker. MongoDB data is stored in the `anime_mongodb_data` named volume. The MTProto forwarder is optional and uses the `session` profile so it does not restart-loop when no user session has been configured. After configuring all three MTProto variables, start it with:

```bash
docker compose --profile session up -d --build anime-forwarder
docker compose logs -f anime-forwarder
```

Run a one-time historical import for a registered channel:

```bash
docker compose --profile import run --rm --entrypoint node anime-importer dist/importer/index.js -1001234567890
```

Replace the example channel ID with the registered source channel ID. The MTProto account must already have joined or opened that channel.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `BOT_TOKEN` | Telegram bot token (required) |
| `BOT_API_ROOT` | Bot API endpoint; defaults to the official Telegram endpoint |
| `MONGODB_URI` | MongoDB connection string |
| `MONGODB_DATABASE` | Database name; defaults to `bika_anime` |
| `ADMIN_USER_IDS` | Comma-separated Telegram numeric user IDs allowed to administer the bot |
| `MAIN_CHANNEL_URL` | Optional channel link shown in the start menu |
| `TELEGRAM_API_ID` | MTProto API ID |
| `TELEGRAM_API_HASH` | MTProto API hash |
| `TELEGRAM_USER_SESSION` | Authorized MTProto string session; treat as a password |
| `IMPORT_BATCH_SIZE` | Maximum messages processed per importer batch |
| `AUTO_FORWARD_POLL_INTERVAL_SECONDS` | Delay between forwarder polling passes |
| `IMPORT_MAX_CONCURRENCY` | Reserved importer concurrency setting; current importer processes a channel sequentially |
| `DELETE_DELAY_SECONDS` | Delay before user-delivered media is deleted |
| `DELETE_WORKER_INTERVAL_SECONDS` | Delete-worker polling interval |
| `LOG_LEVEL` | `debug`, `info`, `warn`, or `error` |

The three MTProto variables must be configured together or all left empty. Never commit `.env`, bot tokens, API hashes, or session strings.

## Bot commands

### Users

- `/start` — open the anime catalog
- `/helperguide` — show helper upload instructions

### Administrators

- `/admin` — show the administrator command list
- `/addchannel -100...` — register a source/catalog channel
- `/channels` — list enabled catalog channels
- `/startfw SOURCE_ID DESTINATION_ID Anime Name` — create or re-enable an auto-forward route
- `/forwards` — list active auto-forward routes
- `/stopforward SOURCE_ID` — pause an auto-forward route
- `/addhelper USER_ID`, `/removehelper USER_ID`, `/helpers` — manage helper accounts
- `/addroute Anime Name | -100...` — connect a helper anime title to its destination channel
- `/routes`, `/removeroute Anime Name` — manage helper routes
- `/helperreviews` — inspect pending metadata reviews

The bot must be an administrator with permission to post in destination channels. The MTProto session account must be able to read the source channels. The forwarder must be running for session-based auto-forwarding.

## Development and verification

```bash
npm run lint:types
npm test
npm run build
```

CI runs dependency auditing, TypeScript checks, unit tests, and the production build on pushes to the primary/session-forwarding branches and on pull requests.

## Operational notes

- Auto-forward progress is persisted per source channel. Re-enabling an existing route should continue from its saved message cursor rather than replaying its entire history.
- Failed helper deliveries can be retried; active or completed submissions remain protected against duplicate processing.
- Review records should be checked when source captions omit an episode number or a recognized resolution.
- Back up MongoDB regularly and test restores before relying on the database for production data.
- Monitor the forwarder and delete-worker logs after deployment. Telegram permissions, session authorization, flood limits, and source-channel accessibility can affect delivery.
