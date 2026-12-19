# Off Road Racer: test builds

**Off Road Racer** is an arcade off-road truck racer: short laps on compact dirt arenas, slidey handling,
jumps, hills, turbo boost and cash pickups. Race, earn money, upgrade loop, couch multiplayer for up to
4 players on one screen, and online races with friends. It's an early test build, and your feedback shapes what comes next.

This repo holds the playable builds and this guide only. **Download the latest build from
[Releases](../../releases/latest).**

## What's in the game

- **Tour:** the career. Pick a truck and race through three tours (Rookie, Pro, Champion). Earn cash from
  places, pickups, fastest laps, clean races and overtakes, then spend it on Engine, Gearbox, Tires, Turbo
  and Chassis upgrades. Finish top 3 to move on. Up to 4 players. Choose **Standard Tour** (the game's
  own tracks) or **Random Tour** (a new randomly generated track every race).
- **Quick Play:** free play. Any truck, any track, alone against the computer (Single Player) or with up to
  4 players on one shared screen (Local Multiplayer). AI rivals can fill the grid.
- **Multiplayer:** online races. Host a game or join a friend's, up to 4 players across PCs (several
  can share one PC). See [Playing online with friends](#playing-online-with-friends).
- **Track Builder:** roll a random track, save it, and share it with a code that friends paste in.
  Early version: a hand-editing tool comes later.
- **Leaderboard:** best Tour scores.
- **3 tracks, each raceable in both directions:** Stadium, Sunstone Mesa (desert) and Ridgeback Quarry.
- **5 trucks:** Ranger (all-rounder), Bullet (top speed), Hopper (acceleration), Grizzly (heavy, grippy)
  and Slider (loose tail, sharp turning).
- **Options:** graphics presets (Low to Ultra), audio, gameplay and fully rebindable controls.

## System requirements

- **Windows:** 64-bit Windows 10 or 11 and a graphics card with Vulkan support (most cards from 2016 on).
- **Mac:** macOS 11 or later. **Apple Silicon (M1 or newer) recommended;** older Intel Macs may run it poorly.
- About 300 MB of disk space. A controller is optional (PlayStation, Xbox and Switch pads work).

## Install and run

### Windows

1. Download `OffRoadRacer-vX.Y.Z-Windows.zip` from [Releases](../../releases/latest).
2. Right-click the zip, choose **Extract All**, and open the extracted folder.
3. Double-click `OffRoadRacer.exe`.
4. The build isn't code-signed, so Windows may show **"Windows protected your PC"**. Click
   **More info**, then **Run anyway**. You only need to do this once.

The game starts fullscreen. Press **F11** to switch to a window.

### Mac

1. Download `OffRoadRacer-vX.Y.Z-macOS.zip` from [Releases](../../releases/latest). Safari usually unzips it
   for you; otherwise double-click the zip.
2. Drag **Off Road Racer** into your Applications folder (optional, but tidier).
3. The app isn't notarized by Apple, so the first launch is blocked:
   - **macOS 15 (Sequoia) or later:** double-click the app and click **Done** on the warning. Open
     **System Settings > Privacy & Security**, scroll down, click **Open Anyway** next to "Off Road Racer",
     and confirm.
   - **macOS 14 or earlier:** right-click (or Control-click) the app, choose **Open**, then **Open** again.
4. After that it opens normally.

If macOS says the app **"is damaged and can't be opened"**, open Terminal and run this, then try again:

```
xattr -dr com.apple.quarantine "/Applications/Off Road Racer.app"
```

(Change the path if you kept the app somewhere else.)

## Controls

Every key is rebindable in **Options > Controls**. In single player, every keyboard key and controller
drives your truck. On-screen button names follow your controller.

| Action | Keyboard 1 | Keyboard 2 | PlayStation | Xbox |
| --- | --- | --- | --- | --- |
| Throttle | W | Up | R2 | RT |
| Brake, then reverse | S | Down | L2 | LT |
| Steer | A / D | Left / Right | Left stick or D-pad | Left stick or D-pad |
| Drift (slide through tight turns) | Space | Right Ctrl | Square or R1 | X or RB |
| Boost | Left Shift | Right Shift | Circle or L1 | B or LB |
| Flip back onto the wheels | F | Enter | Cross (X) | A |
| Reset onto the track | T | Backspace | D-pad up | D-pad up |
| Camera height (single player) | R | End | Triangle | Y |
| Switch camera (follow / whole track) | C | | R3 (right stick click) | Right stick click |
| Pause | Esc | Esc | Options | Start |
| Menus: move / select / back | Arrows, Enter, Esc, mouse | | D-pad, Cross, Circle | D-pad, A, B |
| Fullscreen on / off | F11 | | | |

**Local multiplayer:** choose Quick Play, then Local Multiplayer. Each player joins on their own device (Cross / A
on a controller, Space for keyboard 1, Enter for keyboard 2), picks a truck, and presses join again to
ready up. Two people can share one keyboard.

**Tips:** boosts are limited (3 per race to start), so save one for a straight. Laps count along the
track, so cutting across the infield doesn't help. Hitting walls costs you the clean-race bonus.

## Playing online with friends

One person hosts and everyone else joins. Up to 4 players, and AI trucks fill the rest of the grid.

**Host**
1. Main menu > **Multiplayer** > type your name > **Host Game**.
2. The lobby shows **Share with friends: <your address>**. Press **Copy** and send it to your friends.
3. Check the line under it:
   - ✓ *Port 24680 opened on your router automatically*: you're set.
   - ✗ *Your router didn't open port 24680*: friends on other networks can't reach you yet. Either forward **UDP port 24680** to your PC in your router's settings, or use the no-port-forwarding option below.
4. The first time you host, Windows may ask whether to let the game through the firewall. Allow it.
5. When everyone shows **READY**, press **Start Race**. You pick the track, direction, laps and AI.

**Join**
1. Main menu > **Multiplayer** > type your name.
2. Type the host's address under **Host's address**, then press **Join Game**.
3. Pick your truck and skin, then press **Ready**.

**Same Wi-Fi?** Use the host's *Same Wi-Fi* address instead (it looks like 192.168.x.x). No port forwarding is needed.

**No port forwarding (Tailscale or ZeroTier)**
If the host can't open the port, everyone installs the same free app and joins one private network:
- [Tailscale](https://tailscale.com/download): the host invites everyone to their tailnet (or shares their PC with them). The host's Tailscale address starts with 100. and appears in the lobby as *(Tailscale)*.
- [ZeroTier](https://www.zerotier.com/download/): the host creates a network and everyone joins it by its network ID. Use the host's ZeroTier address from the lobby's *Same Wi-Fi, Tailscale or ZeroTier* line.

Then join with that address the same way as above.

**Everyone needs the same version** of the game (shown bottom-right on the main menu). Builds that don't match may refuse to connect.

Online play is new and basic: there's no reconnect if someone drops, and bumping into other trucks can look a little off with a slow connection. Please report what you see.

## Reporting bugs and feedback

Please use **[Issues](../../issues/new/choose)** on this repo (a free GitHub account is needed). Include:

- The **version** (shown bottom-right on the main menu, e.g. `v0.1.0`) and Windows or Mac.
- What happened, what you expected, and the track, truck and mode if it was in a race.
- A screenshot or short video if you can.
- For crashes or odd behavior, the log file:
  - Windows: `%APPDATA%\Godot\app_userdata\Off Road Racer\logs\godot.log` (paste that path into the
    File Explorer address bar)
  - Mac: `~/Library/Application Support/Godot/app_userdata/Off Road Racer/logs/godot.log`
    (in Finder, **Go > Go to Folder** and paste the path)

General feedback (what felt good, what felt off, too hard or too easy) is just as welcome. Open an issue
with the **Feedback** template.

Your saves and settings live in the same `Off Road Racer` folder as the logs, so updating to a new build
keeps your progress.

## Updates

New builds appear under [Releases](../../releases). Download the new zip and replace the old app or exe.
