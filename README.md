# EXECUTE AUTHORITY

Repository foundation for the existing EXECUTE AUTHORITY Roblox game.

## Status

This is a source-management scaffold, not a playable copy of the game. Existing game scripts have not been imported or verified. No maps, models, textures, audio, credentials, or place files are included. The existing Studio game remains the source of truth until an intentional migration is completed.

Intended GitHub visibility: **private**, confirmed by the owner on December 1, 2026. Proposed repository name: `execute-authority`.

## Layout

```text
src/server/       Reviewed server Scripts and ModuleScripts
src/client/       Reviewed player LocalScripts and ModuleScripts
src/shared/       Reviewed modules safe to replicate to clients
docs/            Migration, rights, and publication guidance
default.project.json  Optional Rojo mapping for a disposable development place
```

The initial source folders are intentionally empty. Use `.server.luau` for server entry scripts, `.client.luau` for client entry scripts, and `.luau` for modules. Preserve existing hierarchy and dependency paths when importing; the proposed mapping must be adapted to the real game first.

## Getting started

Read [Source management](docs/SOURCE_MANAGEMENT.md) before using Rojo. This repository neither connects to Studio nor publishes an experience automatically. Source imports should be reviewed in small batches and tested against an independent development copy.

Read [Licensing](docs/LICENSING.md) and [Publication](docs/PUBLICATION.md) before sharing anything. No open-source license has been granted. Creating this repository does not establish eligibility for Anthropic's open-source program.
