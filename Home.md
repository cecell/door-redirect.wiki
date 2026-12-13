# DoorRedirect

DoorRedirect is an SKSE plugin for Skyrim Anniversary Edition. It changes **where a load door takes you** (and NPCs). You do not edit any plugin, and you do not touch the navmesh.

A "load door" is a door with a loading screen, like the front door of a house or inn.

> **Status: in testing.** DoorRedirect is not released yet. Please try it and tell us what you find. Feedback is very welcome: open an issue on the [Issues](https://github.com/cecell/door-redirect/issues) page. Bug reports, confusing wiki text and "I wish it could..." ideas are all useful.

## What it does

You say: "when someone uses *this* door, they arrive *there* instead." "There" can be a spot inside any interior cell, or any spot outside in a worldspace. You can also:

- choose the direction the player faces on arrival,
- make a redirect apply only when another mod is (or is not) installed,
- make a redirect apply only to the player, or only to NPCs,
- ask for a safe landing spot, so nobody arrives inside a wall.

You can build redirects **inside the game** with console commands, or write them **by hand** in a small text file.

## What you need

- Skyrim Anniversary Edition, version 1.6.1170 or 1.7.104. No other version is supported: the plugin does nothing there and shows one notification after a save loads (doors work normally).
- [SKSE](https://skse.silverlock.org/)
- Address Library for SKSE Plugins
- Optional: po3's Tweaks. It is only needed if you want to name door references by editor ID (`edid:`). See [[Patch file format]].

## Install

1. Install DoorRedirect with your mod manager (or copy the files into `Skyrim Special Edition\Data`).
2. You should end up with `Data\SKSE\Plugins\DoorRedirect.dll` and `Data\SKSE\Plugins\DoorRedirect.ini`.
3. Start the game through SKSE.

## Uninstall

Remove the DoorRedirect files. All doors go back to normal. Your patch files (in `Data\DoorRedirect\`) stay on disk, but nothing reads them without the plugin.

## Quick start: your first redirect in 5 steps

Open the console with `~`.

1. Choose a patch file name: `dr patch MyPatch`
2. With the console open, click a load door to select it and run `dr add-door`. (Or run it with nothing selected, close the console and walk through the door: the door is registered and you are brought back to where you stood.)
3. Go to where the door should lead. Stand where you want to arrive, facing the way you want to face, and run `dr set-destination`
4. Run `dr write-patch my first redirect`
5. Walk through the door. It takes effect at once; no restart needed.

Step by step with all the messages: [[Creating a patch in game]].

## Pages

- [[I want to]]: a task index. Start here if you know what you want.
- [[Creating a patch in game]]: the full in-game flow.
- [[Console commands]]: every `dr` command.
- [[Patch file format]]: writing patch files by hand.
- [[Load order and precedence]]: which entry wins when several touch the same door.
- [[Placement modes]]: navmesh, exact, ground and safe.
- [[Facing and compass]]: angle numbers, compass letters and tilt.
- [[JSON rules]]: the advanced rule format.
- [[Risky doors]]: which doors a quest, script or trigger depends on, and the `; DR-RISK` comments (0.10).
- [[Scanning plugins]]: check a plugin of your Data folder (loaded or not) against your patches and rate its load doors (0.11).
- [[Troubleshooting and FAQ]]: the log file and common problems.

## Known limits

- Since 0.3 NPCs plan their routes through a redirected door to its new destination (the destination needs navmesh). Since 0.5 a backwards route through the interior's exit door is dropped when its partner is redirected elsewhere (no more loops); what remains is that far-away NPCs do not yet route **into** the interior through your redirected door, and the exit door is still worth giving a rule. See [[Troubleshooting and FAQ]] ("Return doors").
- Since 0.7b the door prompt and the map's door tooltip show the redirect's name (the entry's `prompt:` text, else the destination's name), and the game's travel-time and route estimates follow redirects too. Two small leftovers: a `who:player` entry does not change those estimates for the player, and the check "may this actor use this locked door" of a locked redirected door still reads the vanilla destination. See [[Troubleshooting and FAQ]].
- Followers and your horse need nothing special: they are placed by the same navmesh snap DoorRedirect already replaces.
- The game preloads interiors that nearby doors lead to. A redirected destination is not preloaded, so its loading screen may take a little longer.
