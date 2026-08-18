# Discord Bot

nodetech also runs as a Discord bot — the same `run_command()` every other frontend uses, wrapped in slash commands, so it plays out identically to the CLI/[[Web Terminal]] under the hood. What's different is the shape: instead of one player running one local session, it's built for a Discord server to share a world.

This page is a player-facing overview. For setup instructions and the exhaustive command list, see [`discord_bot/README.md`](https://github.com/sanguinius-exe/nodetech/blob/main/discord_bot/README.md) in the repository — it's kept in its own README rather than duplicated here since it covers 60+ slash commands.

## The big structural difference: one world per server

Every Discord server (guild) that adds the bot gets its **own** world, auto-saved to disk after every command that changes it — there's no `save`/`open`/`list-worlds` here, because there's nothing to switch between; each guild already has exactly the one world. This also means, unlike the CLI or web terminal, **multiple people can genuinely act on the same world at once** — different Discord members running commands against their server's shared world, each affecting the same countries, nodes, and divisions everyone else sees.

## Everything's a slash command

Almost every command in [[Commands]] has a direct `/slash` equivalent, with real Discord UX — typed arguments, dropdown choices for fixed enums (terrain, division type, government, ...), and autocomplete against the server's actual world state for node IDs and country names. `/admin <command>` is a raw passthrough for anything that doesn't have a dedicated command yet.

## Who can do what

Anyone can run the read-only commands — checking a country's status, viewing a node, looking at the map — the same way any CLI/web-terminal user already can with zero access control. Commands that **change** the world (deploying divisions, declaring war, advancing the year, ...) need the **Manage Server** Discord permission by default.

Server admins can go further with `/permit <command> <role>` — grant a specific role access to one specific admin command, without giving them full server admin. `/revoke` undoes a grant, and `/permissions` lists everything currently granted. (`/permit`/`/revoke`/`/permissions` themselves always require real Manage Server, specifically so a role granted access to one command can never use that access to grant itself more.)

`/assign <member> <country>` binds a Discord member to a country, so commands like `/status`/`/divisions` default to their own country instead of requiring them to type its name every time.

## A few things with no CLI equivalent

- **Automatic backups.** `/newworld`/`/import` back up whatever world they're about to replace before doing it — posted back as a downloadable file, so switching a server's world is never silently destructive.
- **`/map [country]`** can crop the render to just one country's territory (plus a bit of surrounding context) instead of always rendering the whole grid — handy on a large world where one country is a small fraction of it.
- **`/export_country`/`/world_report`** are the Discord equivalents of `export-country`/`export-world`, generating the same markdown report content directly rather than through the CLI's shared-file-path export flow (which doesn't have a sensible per-guild meaning here).
- **`/botstatus`** reports on the bot process itself — uptime, latency, server count, and which commit it's running — separate from anything about a particular world.

## Setup

See [`discord_bot/README.md`](https://github.com/sanguinius-exe/nodetech/blob/main/discord_bot/README.md) for creating the bot application, inviting it to a server, and running it. It needs one external dependency set (`discord.py`, `python-dotenv`, `Pillow`) beyond the core engine, which otherwise stays standard-library-only — see [[Architecture]].
