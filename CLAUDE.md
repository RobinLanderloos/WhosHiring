# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

"Who's Hiring?", a World of Warcraft addon for the **WoW Forever** client (`## Interface: 16001`, retail-style API). It watches numbered channels, Say, Yell and Whisper for guild recruitment ads and keeps an account-wide list of guilds (tags, posters, star/dismiss). SavedVariable: `WhosHiringDB`. Opened with `/wh`, `/whoshiring` or the minimap button.

## Commands

Run from the repository root:

- `luajit tests/run.lua` - unit tests for the pure `Core/` logic. Exits non-zero on failure.
- `luajit tests/smoke_test.lua` - loads every file the `.toc` lists, in order, against a stand-in for the game API, fires events and checks the UI builds. Catches missing files, syntax errors and nil calls; it does not prove the real client behaves the same.
- `pwsh scripts/package.ps1` - builds `dist/WhosHiring-<version>.zip` and `dist/release.json` (WowUp metadata, flavor `forever`). The version comes from `## Version:` in `WhosHiring.toc`. Only `Core/`, `Game/`, `Locales/`, the `.toc`, README and LICENSE ship.
- `python tools/make_logo.py` - redraws `media/logo.png`.

There is no single-test filter: `tests/run.lua` runs every test file it lists. To focus, temporarily run fewer files, or read the `FAIL` lines it prints.

## Architecture

Every file gets `local addonName, ns = ...` and hangs its module on the shared `ns` table (`ns.Detect`, `ns.Store`, `ns.Game`, ...). **Load order is the `.toc` order**, so a file may only use modules listed above it.

- **`Core/` is pure**: plain strings and tables in and out, no game API calls. This is what `tests/run.lua` loads (its own list mirrors the `.toc` Core order; keep both in sync when adding a Core file or test file).
  - `Text` normalises text (lowercase, collapsed spaces); all rule patterns run on that.
  - `Detect` decides if a message is recruitment: strong signals count alone, weak signals only next to "guild" or a `<Name>`, exclusions (LF guild, WTS/WTB, dungeon LFG) veto (ADR 0002).
  - `GuildName` parses and normalises the guild name; entries are keyed `realm|normalizedName`, not by sender, since chat never carries the sender's guild (ADR 0001). Unparsable messages go into an "Unknown guild, posted by X" entry that merges into the named guild later.
  - `Tags` extracts tags (Focus, Intensity, Wants, Schedule, Language/Region, Other) and remembers the trigger word for the tooltip.
  - `Lang/<code>.lua` adds per-language rules via `Detect.addRules`, `GuildName.direct/stopwords/guildWords`, `Tags.add/addPatterns`; listed in the `.toc` after `Core\Tags.lua`, each with `tests/lang_<code>_test.lua` built from real chat lines (ADR 0005).
  - `Store` records messages into the saved table: dedup, max 20 messages per guild, stale after 14 days, pruned after 60 unless starred (ADR 0004); dismissed guilds stop recording and are kept forever (ADR 0003). **Bump `Store.RULES_VERSION` whenever Detect/Tags/language rules change** so saved entries are re-checked and re-tagged.
  - `Query` (filter chips: same row OR, rows AND; search; sort), `Who` (/who result filtering), `Alert` (saved-filter alerts), `Geometry` (layout maths).
- **`Game/` touches the client**: `Main` listens to chat events, skips own/own-guild messages and secret values, feeds `Store.record`, prunes at login. `Window`, `WhoWindow`, `Filters`, `MinimapButton`, `Alerts`, `Options`, `Slash` are UI.
  - `Skin.lua` is a shared skin copied identically into the user's other addons (DustOrGold, FieldGuide, OpenSpot, RouteKeeper, Warehouse, WhosHiring); keep the copies identical, only the per-addon accent differs. Widgets are built without Blizzard templates but keep template field names (`TitleText`, `CloseButton`, `.Text`).
  - `Report.lua`: anything said through `ns.Report` is printed and stored in SavedVariables, because the player cannot copy chat. Read in-game output from `<WoW>\_forever_\WTF\Account\<account>\SavedVariables\WhosHiring.lua` after a `/reload`. `/wh debug` logs near-miss messages; `/wh report` writes a report.
- **`Locales/enUS.lua`**: all UI strings in `ns.L`.

## Docs

- `docs/prd/whos-hiring.md` - product design. `docs/adr/` - decisions (read before changing detection, keys, dismiss or retention behaviour). `docs/issues/` - work items, mirrored in `.agents/tasks/prd-whos-hiring.json`.
