<p align="center"><img src="assets/header.png" alt="Way of the Samurai 3 - Audio Fix" width="640"></p>

# WotS3 Audio Fix

*A fix by Melankolio.*

Makes the PC version of **Way of the Samurai 3** sound like the original PS3 version.

## Download

Get **`WotS3AudioFix_1.00.zip`** from the [latest release](../../releases/latest).

## What it fixes

- Background music loops again (towns, maps, battles, night, menu) instead of stopping after one play.
- The area music fades out when a battle starts.
- 3D sound placement: correct left/right and front/back positioning, using the PS3 sound engine's rules.
- Sound distance: volume over distance and the cut-off distance match the PS3.
- Menu and interface sounds no longer play muffled or from a wrong place in the world.
- Volume fades, footstep volume and ambient loops (insects, wind...) behave as on PS3.
- Stereo sound effects placed in the world are no longer too loud.

## Requirements

- **Steam version** of the game, with **unmodified files**. If the game files were changed before, use Steam first: right-click the game > Properties > Installed Files > *Verify integrity of game files*.
- Stereo output (speakers or headphones): the game's audio is set to 2 channels.

## How to install

1. Close the game.
2. Extract the zip and run `WotS3AudioFix.exe`.
3. Check the game folder (found automatically, or use *Browse...*), then click *Install fix*.

Windows may show *"Windows protected your PC"* because the installer is not signed: click *More info*, then *Run anyway*.

## Backup and uninstall

Before anything is changed, the original `WayOfTheSamurai3.exe` and `Sound.bra` are copied to the `WotS3AudioFix_Backup` folder inside the game folder. Run the installer again and click *Restore original files* to put them back.

If Steam verifies or updates the game files, the fix is removed: just run the installer again.

## Notes

- No game files are included: the installer patches your own copy.
- Way of the Samurai 3 is a trademark of its respective owners. This is an unofficial fan fix.
