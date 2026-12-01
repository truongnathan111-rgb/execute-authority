# Source management and migration

## Current baseline

The working Studio game has not been changed. No Studio session was connected during preparation. Local files named `LastLight-R28-Recovered.rbxl` and `ExAuth Backups.rbxl` were located but were neither copied nor parsed for source. The backup's relationship to the current main game is unverified. The separate Last Light experience must not be imported as the main game's source.

## Choose a workflow

For a small initial import, Roblox Studio Script Sync can keep Studio as the source of truth. For a reviewed migration, a partially managed Rojo workflow can put code in Git while content stays in Studio and Roblox packages. Choose one synchronization owner for each script; do not run competing sync tools over the same subtree.

The included Rojo project is an optional development scaffold, not an export or accurate representation of the current game's hierarchy. It has no Workspace mapping and changes no game settings. It maps three dedicated `ExecuteAuthority` folders, with unknown instances ignored at every mapped node. That setting does not prevent Rojo from updating known mapped instances and is not a backup mechanism.

## Import procedure

1. Confirm the main EXECUTE AUTHORITY place and make a dated backup through Studio. Work only on an independent development copy, not the working game.
2. Inventory scripts by full instance path, class, ownership, dependencies, attributes, enabled state, and required companion instances. Review source locally for credentials, private endpoints, personal data, embedded assets, and third-party restrictions before copying approved code.
3. Preserve dependency hierarchy when exporting. Keep server-only modules in `src/server`; put only client-safe material in `src/shared`. Existing UI scripts, character scripts, StarterGui, ServerStorage, remotes, and other services require explicit mapping decisions beyond this initial template. Do not move everything into these three folders blindly.
4. Adapt the project mapping to the inventory. Start with one small, owned script subtree. Check instance names for collisions and review changes before sync. Save required properties in reviewed metadata rather than assuming script text is a full export.
5. Install a compatible Rojo CLI and Studio plugin using the official guide, record the tested version, and then run `rojo build default.project.json --output build/execute-authority-dev.rbxlx` after creating the ignored `build` directory. This produces a development scaffold, not the existing game.
6. For sync testing, run `rojo serve default.project.json` locally and connect only the independent development place. The scaffold does not initiate this connection. Review the sync proposal first; disconnect if unexpected deletions or replacements appear.
7. Verify imports in Studio: module paths, remotes, startup behavior, UI, respawning, and multiplayer behavior. Test weapon and round behavior when relevant to imported scripts. Keep the original place available for comparison and rollback.
8. Commit reviewed text files in small batches. Reconcile the development copy before considering any migration of the working game. Publishing to Roblox is a separate decision.

No Rojo installation, build, Studio sync, source import, or gameplay test was performed for this scaffold.

## References

- [Roblox external tools and Script Sync](https://create.roblox.com/docs/projects/external-tools)
- [Roblox partially managed Rojo workflow](https://create.roblox.com/docs/projects/rojo/partially-managed)
- [Rojo project format](https://rojo.space/docs/v7/project-format/)
- [Rojo file mapping](https://rojo.space/docs/v7/sync-details/)
