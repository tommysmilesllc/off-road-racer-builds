# Off Road Racer: test builds

**Off Road Racer** is an arcade off-road truck racer: short laps on compact dirt arenas, slidey handling,
jumps, hills, turbo boost and cash pickups. Race, earn money, upgrade loop and couch multiplayer for up to
4 players on one screen. It's an early test build, and your feedback shapes what comes next.

This repo holds the playable builds and this guide only. **Download the latest build from
[Releases](../../releases/latest).**

## What's in the game

- **Tour:** the career. Pick a truck and race through three tours (Rookie, Pro, Champion). Earn cash from
  places, pickups, fastest laps, clean races and overtakes, then spend it on Engine, Gearbox, Tires, Turbo
  and Chassis upgrades. Finish top 3 to move on. Up to 4 players.
- **Arcade:** free play. Any truck, any track, alone against the computer or with up to 4 players on one shared
  screen (AI rivals can fill the grid).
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

**Local multiplayer:** choose Arcade, then multiplayer. Each player joins on their own device (Cross / A
on a controller, Space for keyboard 1, Enter for keyboard 2), picks a truck, and presses join again to
ready up. Two people can share one keyboard.

**Tips:** boosts are limited (3 per race to start), so save one for a straight. Laps count along the
track, so cutting across the infield doesn't help. Hitting walls costs you the clean-race bonus.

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
