# Spectre Client

A launcher, theme and add-on manager for **Counter-Strike 1.6 on Linux (CachyOS)**. It uses your existing Steam copy of the
game and gives you three ways to play, a light-blue / black / white theme, motion blur, a bhop practice mode, a server browser,
crosshair and HUD options, AMX Mod X plugins for your own local game, and your own add-ons.

> Inspired by NextClient and GoldClient (both Windows-only, closed-source engines). Spectre is not a copy of either: it builds
> similar features from Xash3D's own settings plus a launcher. Things that can't be done outside a custom engine are listed under
> [What it can't do](#what-it-cant-do).

---

## 1. Install and update

**Requirements:** CS 1.6 installed through Steam, Python 3, and Pillow (`sudo pacman -S python python-pillow`).
Optional: `sudo pacman -S tk` (the blur slider window) and `lib32-glibc` (compiling AMX Mod X plugins; Steam normally has it).

```
unzip -o "/path/to/spectre-client-vNN.zip" -d ~     # extract over the old folder to update; your settings are kept
cd ~/spectre-client
./spectre.py install                                # applies the theme (re-run after any update or Steam file check)
```
Lost the zip's location? `find ~ -iname "spectre-client*.zip" 2>/dev/null`.
Check you have the newest version with `./spectre.py -h` (the list of commands should include `amxx`).

Always run commands from inside the folder (`cd ~/spectre-client`). For a shortcut that works from anywhere, in fish:
`alias spectre="~/spectre-client/spectre.py"` then `funcsave spectre`.

## 2. Quick start

```
./spectre.py launch                         # start in your default mode
./spectre.py launch --mode bhop             # bhop practice, opens at the main menu
./spectre.py launch --mode xash --panel     # Xash3D plus the motion blur slider window
```

## 3. The three modes

| Mode | What it is | Good for |
|---|---|---|
| `steam` (default) | The normal Steam client with the Spectre theme | Online play on VAC servers, AMX Mod X plugins on local games |
| `xash` | Xash3D FWGS + the open-source cs16-client, reading your Steam game files read-only | Light-blue HUD, motion blur, full crosshair options |
| `bhop` | `xash` plus patched copies of the game DLLs with the speed clamp removed, a custom startup video, and bhop settings | Bunnyhop practice on your own local game |

Xash3D (and so bhop mode) can't join VAC-secured servers, and bhop mode is local-only.

```
./spectre.py mode              # show the default mode
./spectre.py mode bhop         # set the default: steam | xash | bhop
./spectre.py toggle            # cycle steam -> xash -> bhop
./spectre.py setup-xash        # download Xash3D now (otherwise it happens on the first xash/bhop launch, ~55 MB)
./spectre.py update            # update Xash3D FWGS + cs16-client
./spectre.py desktop           # add all three modes to your app menu
```

### Launch options
```
./spectre.py launch --mode steam|xash|bhop
        --map de_dust2                  # start on a map (default: main menu)
        --connect 1.2.3.4:27015         # join a server (not in bhop mode)
        --bots 5 --difficulty 0-3       # your own local game with bots (Xash3D modes)
        --window fullscreen|windowed|borderless    --res 1920x1080    --display 1
        --panel                         # also open the motion blur slider (Xash3D modes)
        --no-blur                       # without the blur library (troubleshooting)
        --no-plugins                    # Steam without Metamod / AMX Mod X for this launch
        --dry-run                       # show the command without starting the game
        -- -nointro                     # anything after `--` goes straight to the game
```

## 4. Theme

`./spectre.py install` applies, to the Steam game (originals are backed up):
- your banner as the menu and loading background
- white text in the in-game panels (`ClientScheme.res`) and the main menu (`TrackerScheme.res`), light-blue highlights
- a Spectre config: white console text and a light-blue crosshair

`./spectre.py uninstall` restores every original file (and removes AMX Mod X if you installed it).
Verifying game files in Steam undoes the theme: just run `install` again.
The HUD colour and radar can't be recoloured in the Steam client (hardcoded in the game); that's what Xash3D mode is for.

## 5. Motion blur (Xash3D and bhop modes)

Modelled on the *Natural Motion Blur* Minecraft mod. Methods:
- **velocity** (default): blur follows camera movement per pixel; HUD and weapon stay sharp, a still camera isn't blurred
- **blend**: frame blending, **accum**: accumulation mix, **accmax**: accumulation max (bright trails)

```
./spectre.py blur on|off|toggle|status
./spectre.py blur method velocity           # velocity | blend | accum | accmax
./spectre.py blur strength 1.0              # 0 to 2 (1 = recommended)
./spectre.py blur refresh 144               # your monitor's Hz, 0 = auto-detect
./spectre.py blur samples 4                 # frame blending only, 2-8, 0 = auto
./spectre.py blur-panel                     # small window with an on/off box and sliders
```
Changes apply live while the game runs. Not available in Steam mode (that would mean injecting code into the Steam client).
`SPECTRE_BLUR_DEBUG=1 ./spectre.py launch --mode xash` prints what the blur library detects.

## 6. Bhop mode

```
./spectre.py launch --mode bhop                   # main menu
./spectre.py launch --mode bhop --map de_dust2    # straight onto a map
```
Removes the 1.2x max-speed clamp that slows you on every jump (one byte patched in copies of the client and server DLLs; the
originals are untouched), binds the scroll wheel to jump, sets `sv_airaccelerate 100`, and plays a custom startup video made from
`theme/bhop_logo.webp`. Local game only.

## 7. Name tag

Your in-game name becomes `[Spectre] YourName` (31 characters max) in every mode.
```
./spectre.py tag status
./spectre.py tag name NewName      # your base name (read from the game's config.cfg if you never set one)
./spectre.py tag set SPECTRE       # the text inside the brackets
./spectre.py tag on | off
```
Changing your name with the in-game `name` command only lasts for that session; use `tag name` to make it stick.

## 8. Crosshair, HUD, video and window

Settings apply on the next launch. Xash3D modes use all of them; Steam mode gets the crosshair colour and size and any HUD
setting the stock game has.

```
./spectre.py crosshair preset spectre|classic|plus|tiny|dot|tshape
./spectre.py crosshair set size 8 | gap 3 | thick 1 | dot 1 | t 0 | additive 0 | dynamic 0 | color "#add8e6"
./spectre.py crosshair status | reset

./spectre.py hud                    # list options, then e.g.:
./spectre.py hud killfeed 8         # scoreboard-money, scoreboard-health, killfeed, chat, radar, fastswitch,
                                    # righthand, bob, corpses      (`hud reset` clears them)
./spectre.py video                  # list options, then e.g.:
./spectre.py video vsync 1          # vsync, fps, msaa, aniso, pixelated, overbright, interpfix, download
./spectre.py video fps 144          # (msaa needs a restart)

./spectre.py window mode borderless      # fullscreen | windowed | borderless (borderless is Xash3D only)
./spectre.py window res 1920x1200        # 16:10 works too
./spectre.py window display 1            # monitor number, best effort
```

## 9. Servers and quick play

```
./spectre.py servers --region europe --map dust2 --not-empty --not-full --no-secure --pick
./spectre.py quickplay --region europe [--map de_dust2] [--mode steam|xash]
./spectre.py launch --connect 1.2.3.4:27015
```
Asks Valve's master server for CS 1.6 servers and queries each one. `--pick` lets you choose from the list.
Filters: `--map --mod --region --limit --max-ping --name --not-empty --not-full --no-secure --master`.
Regions: us-east, us-west, south-america, europe, asia, australia, middle-east, africa, all.
Xash3D can't join VAC-secured servers, so `quickplay --mode xash` skips them; use `--mode steam` for those.

## 10. AMX Mod X plugins (your own local game, Steam client)

AMX Mod X plugins run on the server side, so they work in games *you host* (New Game from the menu), not on other people's servers.
Spectre installs the official 32-bit Metamod-R and AMX Mod X (1.9.0.5303) into your Steam `cstrike` folder and points the game at
Metamod only for local games. **Before you join any server it restores the stock game DLL automatically.**

```
./spectre.py amxx install
./spectre.py amxx add "~/Downloads/My Plugin/my_plugin.sma"   # compiles, adds and enables; a .amxx file works too
./spectre.py amxx add "~/Downloads/My Plugin"                 # a folder: one plugin, or a package with addons/amxmodx/...
./spectre.py amxx list | enable NAME | disable NAME | delete NAME
./spectre.py amxx modules                                     # `amxx module fakemeta on` turns a module on
./spectre.py amxx logs                                        # newest log; plugin load errors show up here
./spectre.py amxx status | on | off | uninstall
```
Then launch in Steam mode and use New Game. In the console: `amxmodmenu` (admin menu, you have full admin as the host),
`amx_plugins` (loaded plugins), `meta list`. To open the menu with a key: `bind F3 amxmodmenu`.
Put paths with spaces in quotes. Plugins don't load in the Xash3D modes (no 64-bit AMX Mod X exists).

## 11. Your own add-ons

Add-ons are folders of files copied into `cstrike` (models, sounds, sprites, maps, configs). They apply to every mode.
```
./spectre.py addon new my-knife        # creates ~/.config/spectre-client/addons/my-knife/
                                       # put files in my-knife/files/ laid out like the cstrike folder
./spectre.py addon enable my-knife     # restart the game; `addon disable my-knife` restores originals
./spectre.py addon list
```
To run a config at startup, add `"autoexec": ["cfg/my_binds.cfg"]` to the add-on's `addon.json`. An example, `hello-addon`, is installed
for you.

## 12. Troubleshooting

| Problem | Fix |
|---|---|
| `unrecognized arguments` / `invalid choice` | You're on an older version. Extract the newest zip over the folder, then `./spectre.py -h` |
| `Unknown command: ./spectre.py` | You're not in the folder: `cd ~/spectre-client` |
| `... not found` for a path | Put paths with spaces in quotes |
| Xash error / crash on start | Isolate it: `launch --mode bhop --no-blur`, then `-- -nointro`, then `--mode xash` |
| Plugin doesn't load | `./spectre.py amxx logs`; make sure you launched in Steam mode with a local game |
| Theme gone after a Steam update | `./spectre.py install` |
| Blur slider won't open | `sudo pacman -S tk` |

## 13. Files and folders

- Settings, state and backups: `~/.config/spectre-client/` (`state.json`, `blur.conf`, `tag.json`, `tweaks.json`, `addons/`, `backup/`)
- Xash3D, the blur library and downloads: `~/.local/share/spectre-client/`
- Game files Spectre changes are always backed up first and restored by `uninstall`.

## What it can't do

- Join VAC-secured servers while in Xash3D / bhop mode, or use motion blur / bhop in Steam mode
- Change the HUD colour or radar in the Steam client
- Run AMX Mod X plugins in Xash3D modes or on other people's servers
- Steam account sync, Discord status, an in-game matchmaking tab, or GoldClient's demo-viewer extras (they live inside its own engine)

## Not yet verified in the real game

These were built and tested against test programs and fake servers, but the author couldn't run the real game: the velocity
motion blur (it relies on the engine setting its camera with `glLoadMatrixf`), bots, the live server browser against Valve's real
master server, and Metamod-R + AMX Mod X loading in the Steam client. If one misbehaves, the troubleshooting steps above show
what to send back.
