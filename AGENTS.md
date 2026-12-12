# Agent instructions

This repository plays one IdleQuest account: 72 characters in twelve groups of six, each group in its own browser tab. Three parts do the playing. The bot (`src/bot.js`) runs in each game page and keeps its group hunting. The adapter (`src/bridge.js`) is the bot's interface to the game client. The collector (`tools/iqd.mjs`) reads every tab, keeps the history in `runs/iq.db`, serves the dashboard and, as the coordinator, decides what each group does.

[docs/plans/controller.md](docs/plans/controller.md) describes the design the bot, adapter, and collector are moving toward. Update it when measurements change that design.

## What to know before you change anything

- The game is live while you work. `bun tools/iqd.mjs status` and <http://127.0.0.1:4790/> show what every group does.
- `tools/play.sh` runs the collector and browser relay in the foreground. The collector keeps the game tabs focused, signs them in, and assigns tasks. Leave stopped play stopped. For an authorized immediate restart after changing collector code, use [the Tern skill](skill://tern) to identify the collector's existing block. Stop and restart it there.
- Once deploy state exists, tabs run the deployed commit's `src/bridge.js` and `src/bot.js`, not the working tree. Ask before deploying page code or restarting the live collector to load changed `tools/` code. Start an approved page deployment with a one-group canary, compare its results, then roll out to all groups if play has not worsened. Revert if it gets worse. See [Deploying page code](README.md#deploying-page-code).
- Reloading or navigating a game tab signs it out. The page supervisor (`tools/lib/page.mjs`) signs it back in from the stored login, which takes a minute or two. The relay can see private tabs in the same browser. Use only game tabs and tabs you open yourself for this project.

## Development

- Set up with `bun install` and the [account and content setup](README.md#setup). Run `bun test <file>` for the behavior you change. Use `--timeout=30000` when the game tabs are playing. `bun tools/iqd.mjs deploy` runs `bun test` before the canary or rollout.
- Check a change to how the account plays in a game tab or in the collector's measurements. Base claims about game behavior on the running game or a recording of the same build.
- When the account gets stuck, repair the mechanism that should have handled it. [docs/runbook.md](docs/runbook.md) describes how to operate a tab by hand. Use it to find the fault and to get a group playing again, not in place of the repair.
- Pushing `main` to `origin` publishes the repository on GitHub and needs an explicit request.
- Write one diary entry per session in `diary/`: what changed, what was measured, and under "Decisions to review" the choices a reader may want to undo. Screenshots go to `diary/media/`, one for each milestone, never for a raid kill.

## Limits

- Play as the game's own client could. Send only requests the client can send, and gain no items, XP or coin outside normal play. Requests that only read are fine for learning how the game works, also in a state where the client would not send them, a few at a time, because the server is someone else's. The runbook has the call.
- The account keeps to itself: no trades, messages or guilds with other players.
- Ask before deleting a character, because that cannot be undone.
- When the game or its developer warns about automation or blocks it, stop the bots and report it.

Make routine play decisions within these limits and record choices worth revisiting in the diary.

## Where things are

- Setup and running: [README.md](README.md). The collector, its commands and the dashboard: [docs/collector.md](docs/collector.md). The tools and measuring: [docs/tools.md](docs/tools.md). Calls a script makes in a tab: [docs/sdk.md](docs/sdk.md). How the client behaves: [docs/client-internals.md](docs/client-internals.md). Plans and their measurements: `docs/plans/`.
- Open work and the handoff between sessions: the vault note `Projects/IdleQuest player.md`.
- The goal this work serves: [docs/goal.md](docs/goal.md). A new session takes it with `omp --goal "$(cat docs/goal.md)"`.
