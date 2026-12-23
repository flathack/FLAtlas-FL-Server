# Changelog

All notable changes to FLAtlas Server. Each release has one section `## v<version> - <date>`;
`tools/make-release.ps1` takes that section as the notes of the GitHub release, and the web
administration shows this file under **Updates > Changelogs**.

## v0.4.0 - 2026-12-23

### Added
- Hanging servers are noticed: a server that shows no sign of life for 60 seconds is ended and
  restarted, counted like a crash. The server list shows for how long a server has not responded.
- Crash reports: a crash, a hang or a sudden end of a server leaves a report with the time, the
  exception, the module it happened in, the plugins, a minidump and the end of the server log. The
  administration writes one when it crashes itself. Administrators see, download and delete the
  reports on the **Server** page.
- Planned restarts at set times and on chosen days, per server under **Settings > Planned
  restarts**, in the time of the server PC. With players online the grace period starts early
  enough for the restart to fall on the planned time.
- Discord messages through a webhook, per server under **Settings > Discord**: server online,
  stopped, restarting or crashed, kills and deaths, players joining and leaving, and anti-cheat
  reports, each switchable. The last two are off by default.
- Chat bridge between the game and a Discord channel, under **Settings > Chat with Discord**. It
  needs a Discord bot of your own with Message Content Intent. Universe chat and, switchable,
  star system chat go to Discord; private and group messages never do. Messages from Discord
  reach all players marked with `[Discord]` and cannot run commands.
- The webhook address and the bot token are stored unencrypted in `data\manager\discord.json`.
  They appear in no log and not in the change history; keep the `data` folder to yourself.

### Fixed
- A plugin that crashed while it held the server lock froze the whole server.
- Switching a plugin on or off no longer shows as done when saving failed, and a damaged
  `plugins.json` is reported in the log.
- `add_cargo` for plugins refuses cargo that does not fit into the hold, as documented.
- FLHook compatibility layer: `GFGoodBuy` hooks get the right client id, large `AddCash` and
  `RemoveCash` amounts keep their sign, all listeners of a communicator are called, `LoadSettings`
  hooks of the Before step run, and only real `.dll` files are loaded.

## v0.3.0 - 2026-11-25

### Added
- Plugins: DLLs in `<data>\plugins` with a plain C interface. They hook into all client requests
  (and can skip the game's handling), add chat commands with the usual rights check, run timers,
  and use host services: player system, base, position, credits, rank, role and reputation;
  credits, cargo and reputation changes, kick, beam to a base, chat to a system or everyone. A
  plugin that crashes is switched off.
- **Plugins** page in the web administration: switch plugins on and off (effective at the next
  start), edit each plugin's settings as JSON, see state and SHA-256. Changes are recorded in the
  change history.
- A compatibility layer that loads FLHook 4 plugins rebuilt from their source against it. It is
  not part of the release package yet.

### Fixed
- Re-buying the ship you already fly and then undocking no longer reports you as a cheater for
  the equipment that comes with the ship.
- An unknown ship in a character file no longer crashes the server; the error is logged.
- Launchers with several barrels now take one round per barrel from the cargo, like the game
  client, instead of one round per shot.
- A DLL listed in `freelancer.ini` that does not exist no longer crashes the server.
- These four fixes follow FLSharp by BC46.

## v0.2.0 - 2026-11-21

### Added
- Restart with a grace period: a restart waits 60 seconds by default and warns the players with a
  message. Both are set per server under **Settings > Restart**; `{seconds}` in the message becomes
  the seconds left, and a reminder goes out ten seconds before. Without players online the server
  restarts at once. While it waits, the button becomes Force restart, which restarts at once.
- **Updates > Changelogs** shows this changelog in the web administration.
- Linux release: a package that runs the Windows server under Wine, with start, connect and
  systemd scripts. Ctrl+C and `systemctl stop` stop all servers in order. Under Wine the
  built-in update is not available; update by hand with the new Linux package (see
  `docs/RELEASING.md`). The service installer warns when the service would share the user's
  `~/.wine`; a Wine prefix of its own is recommended.

### Changed
- English is the default language everywhere: server messages, logs, scripts and everything in
  the game. Only the web administration can be switched to German.
- The setting for the language of command answers in the game is gone; the game always answers
  in English.
- The start scripts have English names: `Start server.cmd`, `Connect game.cmd`,
  `Install service.cmd`, `Remove service.cmd` and `Build server.cmd`. The new version removes the
  old German-named files at its first start.

### Fixed
- The server hung at full load when a single network message was larger than 1 KB, e.g. the
  character list after creating a character with a fully equipped ship in a mod.
- The server crashed when a player entered a base whose mission offers involve a faction that
  lists an npc ship missing from the npc ship files (seen with mods).
- `/setcash` on online players, lost duel and free-for-all stakes on a server stop, payouts above
  the credit limit, and several restore and restart issues found in two code reviews.

## v0.1.0 - 2026-11-19

### Added
- First release: a dedicated server for Freelancer built from the Freelancer Decomp source (1.1),
  with a web administration that runs several game servers on one PC, as a Windows service or in
  a console.
- Players, accounts, characters, backups and restoring earlier states, new player profile,
  anti-cheat, change history, admin logins and team messages.
- Universe and system map with drag-and-drop teleport.
- Chat commands for players, moderators and administrators, game roles and connection limits.
- Game mechanics: kills, death penalty, bounties, duels, free-for-all, automatic purchase,
  storage, tolls, arena, wardrobe, purchase restrictions, races and NPC spawning.
- Update check and installation from GitHub releases.
