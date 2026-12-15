# blood moon smp boy

A Discord ticket bot and responsive dashboard using Node.js 24, Express and discord.js.

## Run locally

1. Run `npm install` in this directory.
2. Copy `.env.example` to `.env` and supply your credentials locally. Never share your bot token in chat or commit it.
3. In the Discord Developer Portal, create an application named **blood moon smp boy**, add its bot, and copy the token, client ID and client secret into `.env`. Set a random SESSION_SECRET using `openssl rand -hex 32`.
4. Add `http://localhost:3000/auth/callback` as an OAuth2 redirect. For hosting, set BASE_URL to your HTTPS origin and register that origin's `/auth/callback` URL.
5. Invite the application using scopes `bot` and `applications.commands`, with View Channels, Send Messages, Read Message History and Manage Channels permissions. No privileged gateway intents are required.
6. Run `npm start` and visit http://localhost:3000. Sign in, select your server, ticket category and support role, then save.
7. Players use `/ticket`. The owner or support staff can close a ticket with its button. Closed channels remain accessible to staff as an archive.

Without credentials, the dashboard starts in a setup preview with no fabricated ticket data. Discord command registration may take time to propagate.

## Access and storage

Dashboard configuration requires Discord Manage Server or Administrator permission, or server ownership. Each API request checks Discord membership. Configuration writes use a session CSRF token. Tickets are private to the owner, support role and bot. Discord administrators can access all channels by design.

Settings and ticket metadata persist to `data.json`. Back up this file and run one process only. Sessions use Express's in-memory store and expire on restart. Before scaling or public production use, replace this with a persistent session store and database, add deployment rate limits, and establish an archive retention policy. The app retains closed ticket channels and does not export transcripts or delete them automatically.

## Verify

Run `npm run check`. Live bot behavior and OAuth require your own Discord application and test server.

## Ticket panel and custom emojis

Select a separate manager role in the dashboard. Staff Report tickets grant access to that role instead of the support role. Discord administrators retain access. Save your settings, then use `/ticket-panel` in the channel where you want the panel. It posts Staff Report, Player Report, Other, Tebex and Bug Report buttons in two rows. `/ticket` opens a general support ticket. Each player can have one open ticket per server.

In Custom button emojis, enter each Discord emoji ID or full `<:name:id>` / `<a:name:id>` value. Use emojis from the bot's server. Blank values use built-in emoji defaults. Changes apply to newly posted panels, so repost the panel after editing emojis. Existing ticket permissions remain unchanged when role settings change. No appeal link is included because one has not been supplied.

## Railway deployment

Upload the project to a private GitHub repository and deploy that repository on Railway. The Dockerfile installs and starts the app. Add a persistent volume mounted at `/data` and set `DATA_DIR=/data`. Set DISCORD_CLIENT_ID to `1582515524288385158`. Enter DISCORD_TOKEN, DISCORD_CLIENT_SECRET and a random SESSION_SECRET only in hosting variables. Generate a public HTTPS domain, set BASE_URL to that origin without a trailing slash, and add the exact BASE_URL plus `/auth/callback` to your application's OAuth2 redirects. Restart after variable changes. Keep one replica. Sessions currently reset on restart. Review the hosting provider's current price and usage limits before purchasing.
