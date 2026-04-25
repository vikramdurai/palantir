# ka-monitor
Monitors a list of Khan Academy users and reports activity to Discord.

## What It Does
- Detects profile bio changes
- Detects project creations, updates, and deletions
- Detects comment creations and deletions
- Backs up new and edited projects
- Scans public discussion content for configured keywords
- Posts updates into a Discord channel

The project stores monitoring data locally or through `megatools`, depending on how `src/Store.js` is configured.

## Project Status
This is an old personal project that has not been maintained in years. It is being published for reference, not as a polished or actively supported tool.

Some parts of the integration are likely broken against current Khan Academy or Discord APIs.

## Repository Layout
- `index.js`: main polling loop and web process bootstrap
- `src/API.js`: Khan Academy API requests
- `src/ProfileCache.js`: profile/project/comment monitoring logic
- `src/KeywordWatcher.js`: keyword scanning
- `src/Bot.js`: Discord bot login and slash command handling
- `src/UpdateCommands.js`: Discord slash command registration
- `src/commands/`: slash command implementations
- `user-watchlist.json`: usernames to monitor
- `keyword-watchlist.json`: keywords to detect

## Configuration
The code expects a local `secrets.json` file. It is intentionally gitignored and not included in the repository.

At minimum, the current code references these keys:

```json
{
  "KAAS": "...",
  "DISCORD_API_TOKEN": "...",
  "CLIENT_ID": "...",
  "SERVER_ID": "...",
  "CHANNEL_ID": "..."
}
```

For Mega-backed storage, the repository also expects a local `.megarc` file:

```ini
[Login]
Username = (mega.nz username)
Password = (password)
```

## Installation
You need Node.js and npm.

Install dependencies with:

```bash
npm install
```

## Running
1. Add usernames to `user-watchlist.json`.
2. Optionally add keywords to `keyword-watchlist.json`.
3. Provide local `secrets.json` and, if needed, `.megarc`.
4. Start the process:

```bash
npm start
```

If you need to register Discord slash commands, run:

```bash
npm run deploy-commands
```

## Notes
- The current code in `src/Store.js` is hardcoded to use Mega storage.
- The slash command set is experimental and not documented as stable.
- This repository is being published in a mostly archival state.
