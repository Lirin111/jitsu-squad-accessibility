# Jitsu Squad Accessibility Mod

**Full Screen Reader & Audio Cue Support**

This mod adds comprehensive accessibility features to Jitsu Squad for blind and
visually impaired players:

- Full screen reader support (NVDA, JAWS, or other SAPI-compatible)
- All menus, settings, and navigation announced via text-to-speech
- Dialogue subtitles and story panels read aloud
- Tutorial messages and button prompts announced
- Combat HUD information (HP, fury, damage) read aloud
- Boss health and enemy information announced
- Score screen and victory results read aloud
- Spatial audio cues for enemies, items, chests, interactables, bosses,
  breakables, and portals with distance-based volume and pitch

## Requirements

- Jitsu Squad (Steam version)
- A screen reader: NVDA (recommended, free), JAWS, or Windows Narrator
- The screen reader must be running **before** starting the game

## Installation

1. Make sure your screen reader (NVDA recommended) is running.
2. Download the installer from the [Releases](../../releases) page.
3. Run the installer. It auto-detects your Jitsu Squad folder (or use **Browse**
   to point to the folder that contains `data.win`).
4. Press **Install Mod**. Your original `data.win` is backed up first, the
   accessibility patch is applied, and the required DLLs are copied.
5. Launch the game and enjoy.

## Uninstalling

- Run the installer again and choose **Uninstall / Restore Original**, **or**
- Verify game files through Steam (Properties → Installed Files → Verify), **or**
- If Steam updated the game after you installed the mod, do not restore `data.win.backup`:
  it belongs to the old game version. Use Verify game files instead.
- Manually: in the game folder delete `data.win`, rename `data.win.backup` to
  `data.win`, and delete `tolk_gm.dll`, `Tolk.dll`, `nvdaControllerClient64.dll`,
  and `SAAPI64.dll`.

## Troubleshooting

**No speech output**
- Make sure your screen reader is running before starting the game.
- NVDA is recommended for best compatibility.
- Check that `tolk_gm.dll` and `Tolk.dll` are in the game folder.

**"Patch failed" error**
- Your `data.win` may be from a different game version.
- If you previously installed the mod, uninstall/restore first, then try again.
- Verify game files through Steam, then try again.

**Game crashes on startup**
- Uninstall/restore the original files, verify game files through Steam, and
  report the issue with your game version number.

The mod writes a log to `accessibility_log.txt` (in the GameMaker save folder,
`%LOCALAPPDATA%\Jitsu_Squad`) which can help diagnose issues.

## Credits

Accessibility mod created for the Jitsu Squad community. Uses the Tolk library
for screen reader output and xdelta3 for binary patching (Apache License 2.0).

Jitsu Squad is developed by Tanuki Creative Studio.
