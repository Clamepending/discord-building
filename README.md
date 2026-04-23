# Discord Building

Repo-first BuildingHub package for Discord.

Route Discord server or DM activity through a dedicated provider connector.

This package mirrors the reviewed BuildingHub manifest for `discord`. Installing the building contributes setup guidance, Agent Town placement metadata, and agent-facing capability notes only. It does not grant credentials, run service actions, or install executable code from this repository.

## What It Connects

- Requires a Discord bot, webhook, or provider MCP configured where the agent runs. Vibe Research does not inject Discord credentials into local terminal agents.
- Tool surface: `MCP`
- Tool surface: `Discord MCP`
- Endpoint: `Discord MCP`
- Capability: `MCP`
- Capability: `Discord MCP`

## Setup Expectations

1. Create an app: Create a Discord bot or webhook with the narrow channel permissions agents need.
2. Connect the provider: Add the Discord connector to the host/provider that will handle messages.
3. Install the building: Add this building to Agent Town once the external connector is ready.

## Safety Notes

- Keep secrets, tokens, private keys, account IDs, local-only data, transcripts, screenshots, and private user content out of this package repository and the BuildingHub catalog.
- Treat this repository as declarative metadata. Executable helpers belong in separately reviewed integrations.
- No secret setup variables are declared in this manifest.

## Source Files

- `buildinghub/building.json` is the source manifest submitted to BuildingHub.
- `assets/thumbnail.svg` is the catalog thumbnail.
- `docs/review-notes.md` records the review checklist for this version.


