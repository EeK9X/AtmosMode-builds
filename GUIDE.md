# Aether guide

One-click Dolby Atmos and 7.1 for PC games, on a PC connected to a Denon receiver and a TV.

## Portable

Nothing is installed. Everything stays in this folder: `data\` (settings, games, Atmos list), `logs\` and `reports\`. Deleting the folder removes Aether completely. No Start menu entry, no Apps-list entry, no scheduled tasks, no background services.

Outside this folder it changes only:

- Windows' default sound device (and the communications device)
- the display layout while Atmos is on (put back by Turn off; the TV-only layout is what Windows keeps)
- the Denon's input and sound mode
- the Desktop shortcuts you make

Your choice only: a settings copy outside the folder (settings, games and your Atmos marks, updated on every save). Default: no copy. Settings from another copy found there are moved to a "before" folder, not overwritten.

## First start

1. Turn on the Harmony PC activity (TV and Denon on).
2. Extract the zip to a new folder and double-click `Aether.exe`. SmartScreen: More info > Run anyway (the exe isn't code-signed).
3. It looks for earlier settings (your settings copy, `OneDrive\Apps\Settings\Aether` or `...\Atmos Mode`, or an Atmos or Aether folder next to this one) and offers to import them, or lets you pick the folder.
4. It asks about the settings copy: No copy, the suggested folder (`OneDrive\Apps\Settings\Aether` when OneDrive has an `Apps\Settings` folder), or a folder you choose.
5. New setup without imported settings: Settings > Denon address, and enter the Denon's IP address (Denon: Setup > Network > Information).

Game shortcuts made by 2.x are pointed at the new exe automatically.

## One-time step (skip if done before)

Turn on Atmos, then Sound settings > DENON-AVRHD > Spatial sound > Dolby Atmos for Home Theater. Windows remembers it.

## Using it

- Turn on / Turn off: switches sound between the Denon (Atmos) and the TV.
- Play with Atmos (or double-click a game): Atmos on, starts the game, Atmos off when the game closes, then the 7.1 check.
- Right-click a game: marks, desktop shortcut, program to watch, remove.
- Add games: find installed games (Steam, Xbox, Epic, Ubisoft, EA, GOG), add a game's program, List of Atmos games, Update Atmos list.
- Keys: Ctrl+F search, Esc clear search, Enter play, Delete remove, F5 refresh. Left / Right change tab; Page Up / Page Down scroll Settings.

If Atmos doesn't turn off after a game closes: right-click the game > Choose the game's program, and pick the game's .exe.

## Where "Atmos: Yes" comes from

PCGamingWiki's list, the built-in list (Xbox store "Dolby Atmos" capability plus Dolby's game showcase), the Xbox store check for your games, and your own marks (they always win).

Find installed games and Update Atmos list go online only when you click them. By itself Aether only looks for a newer version, once a day (see Updating). When PCGamingWiki blocks the app, it asks you to save the page in your browser (Ctrl+S) and picks the file up by itself.

## Denon and 7.1

The 7.1 check when the app opens only reads the Denon and Windows (only when the Denon is on AUX 2 and the TV is the sound device). After Atmos turns off it also sets the Denon to Auto and tries the input switch, with a soft hiss playing. The status card shows the result.

The card button shows only when there is a problem: Fix 7.1 ("stereo only", "Windows not on 7.1") or Use TV sound (Windows sound goes to another device).

Fix 7.1 goes one step at a time:

1. It plays a soft hiss on all 8 channels and switches the Denon input away and back.
2. If still stereo, it turns only the Denon off and on (press Power on the Denon if asked).
3. If still stereo, "Restart activity" turns the Harmony PC activity off and on (through the Harmony Hub if set up in Settings > Harmony Hub, otherwise with the remote). Put the TV first in the activity, then a 12 s delay, then the Denon.

Nothing keeps running after you close the window.

Settings > Denon > Open DRIP starts the separate DRIP app (`DRIP.exe`, or `Denon Control.exe` from before). Both use the Denon's single network connection: if a check fails while DRIP is busy, try again.

If the app can't reach the Denon while it is on, or can't turn it back on, set the Denon's Setup > Network > Network Control to Always On.

## What on and off do

**On:** Denon input CBL/SAT, Denon display on for this session only, Denon becomes the default sound device, a hidden helper keeps a silent stream open and turns Atmos off if the Denon disappears.

**Off:** TV becomes the default sound device, Denon display off, Denon input AUX 2, helper ends, 7.1 check runs.

The communications device (headset) is never changed; if Windows moves it, it is put back. The layout Windows uses at the next start always stays TV-only, so restarting while Atmos is on is safe.

## Advanced settings

Settings > Advanced is closed until you click it. Both settings in it are off by default.

- Quick shutdown: at a restart or shutdown with Atmos on, Aether only switches the sound back to the TV and leaves the display alone, if Windows will start TV-only anyway.
- Unsaved layout: the first time Atmos turns on, Aether switches on the Denon display without Windows saving that layout. If that fails, Windows saves it as usual.

## Updating

Games > Check for updates. When there is a newer version, the button turns blue and names it. Click it to see what's new, then Install update or Not now. Turn Atmos off first.

Aether also looks for a newer version about 10 seconds after it starts, at most once a day. It asks GitHub for one small file, so GitHub sees your IP address. Nothing else is sent, and nothing is downloaded or installed until you click. To turn this off, use About > Check at startup.

Install update downloads it, checks its SHA-256, backs up your settings to `data\settings.pre-update`, replaces `Aether.exe` and `README.txt`, and restarts. If anything fails, the old version stays.

Builds come from the public repository EeK9X/AtmosMode-builds (the source code stays private), so no token is needed. A token saved by an older version is deleted.

## Removing

Settings > Tools > Uninstall > Remove Aether, or run `Aether.exe --uninstall`.

- **Remove, keep settings** saves settings, games and marks to your settings copy (or the suggested folder, or one you pick).
- **Remove everything** deletes the settings in this folder too. Your settings copy and any backup folder you keep yourself are never touched.

It turns Atmos off, closes its helper and game launchers, deletes its shortcuts and its own files, and the folder only if nothing else is in it. Files and programs that aren't Aether's stay, and it lists them. Denon settings it changed are listed, not changed back.

Settings > Tools > Status report > "Outside this folder" lists everything Aether touches outside its folder.
