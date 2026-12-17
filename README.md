# JAÏR Minecraft — updates

This public repository is the update source for JAÏR Minecraft.

## Current files
- `JAIR_Minecraft_Launcher.html` — launcher V2.5 with automatic version checking.
- `JAIR_Minecraft_V60.5.3_Skin_Compatibility.html` — current game build (internal game version V60.5.5).
- `version.json` — version information used by the launcher.

## Update flow
The launcher checks `version.json` on startup. When `latestVersion` is newer than the launcher's local game version, it shows the release notes and a download link.

To publish a game update:
1. Replace the game HTML at the same repository path so the existing download URL stays valid.
2. Update `latestVersion`, `gameVersion`, `downloadUrl`, and `releaseNotes` in `version.json`.
3. Keep the JSON valid.

The local HTML launcher can detect an update and offer the game download. It cannot silently overwrite files on the user's computer; users must confirm the download and replace the old game HTML.
