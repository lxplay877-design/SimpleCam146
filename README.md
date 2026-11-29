Credits to gemini for help. Dont forget to extract. # SimpleCam146

A lightweight, standalone desktop smooth camera mod for **Beat Saber 1.46.0+** (Unity 6 URP) with **zero external mod dependencies** (no BSML, SiraUtil, or Camera2 required).

## Features
- **First-Person Smooth Camera:** Smooths VR head movement (`PosSmooth` / `RotSmooth`), locks the horizon (`ForceUpright`), and lets you customize `FOV`.
- **Third-Person Camera Mode:** Lock the camera to any custom X/Y/Z world position and rotation angle.
- **Beat & NPS Dynamic Cinematic Mode (`CinematicMode`):** Automatically syncs camera cuts to the song's BPM and live Notes Per Second (NPS)—sweeping from high crane shots during calm intros to low upward angles, diagonal dives, and occasional wide stage-front hero angles during intense drops and high-NPS streams, complete with bass-reactive zoom pulses.
- **Solo Vanilla Avatar Support (`ShowAvatar`):** Clones your customized vanilla Beat Saber avatar into Solo mode (hidden in your VR headset, visible on your desktop third-person/cinematic camera).
- **Desktop Wall & UI Hiding:** Hide walls (`HideWalls`) or HUD (`HideUI`) on your desktop recording while keeping them visible in VR.
- **Full Blue Fog & Bloom:** Automatically syncs Beat Saber's native `MainEffectController` and `BloomPrePass` so menu fog and level lighting render properly.
- **Live Config Reload:** Edit `UserData/SimpleCam146.json` while the game is running—changes apply automatically every 1 second on save (`Ctrl + S`).

---

## Requirements
- **Beat Saber 1.46.0+** (Steam, Oculus, or [BSManager](https://github.com))
- **BSIPA-Reloaded** (`BSIPA-x64-Net4.zip` from [nike4613/BeatSaber-IPA-Reloaded](https://github.com))

---

## Installation

### 1. Patch Beat Saber with BSIPA
*(Skip this step if your Beat Saber folder already has a `Plugins` folder.)*
1. Open your Beat Saber installation folder (in BSManager, click the **gear icon** next to your version → **Open Folder**).
2. Download **`BSIPA-x64-Net4.zip`** from the [BSIPA-Reloaded Releases](https://github.com) page and extract `IPA.exe`, `winhttp.dll`, and the `IPA` folder directly into your Beat Saber folder (next to `Beat Saber.exe`).
3. Double-click **`IPA.exe`** to patch the game.
4. Launch Beat Saber once to the main menu, then close it so it generates the `UserData` folder.

### 2. Allow Mods on New Game Versions (`YeetMods`)
*(BSManager handles this automatically, or you can set it manually:)*
1. Open `Beat Saber/UserData/Beat Saber IPA.json` in Notepad.
2. Change `"YeetMods": true` to:
   ```json
   "YeetMods": false
   ```
3. Save and close the file.

### 3. Install `SimpleCam146`
1. Download **both** **`SimpleCam146.dll`** and **`SimpleCam146.json`** from the [Releases](../../releases) page.
2. Place **`SimpleCam146.dll`** inside `Beat Saber/Plugins/`.
3. Place **`SimpleCam146.json`** inside `Beat Saber/UserData/`.
4. **Important:** In Beat Saber's in-game **Settings → Graphics**, make sure **Smooth Camera** is turned **OFF** so it does not conflict with `SimpleCam146`.
5. **To show your avatar in Solo / Cinematic Mode:** Click **Avatar** (Edit Avatar) on the main menu once after launching so Beat Saber loads your customized avatar meshes and colors into memory.

---

## Configuration (`UserData/SimpleCam146.json`)

Open `Beat Saber/UserData/SimpleCam146.json` in Notepad or VS Code and press **Ctrl + S** to apply changes live in-game:

| Setting | Description |
| :--- | :--- |
| **`FOV`** | Base camera field of view in degrees (e.g., `92.0`, `95.0`, `105.0`). |
| **`PosSmooth`** | First-person position smoothing speed (lower = smoother, higher = snappier). |
| **`RotSmooth`** | First-person rotation smoothing speed. |
| **`ForceUpright`** | `true` keeps the first-person horizon level (`Z` roll locked at `0`). |
| **`ThirdPerson`** | `true` uses a fixed third-person camera (`PosX/Y/Z` & `RotX/Y/Z`). Ignored in first-person (`false`). |
| **`CinematicMode`** | `true` enables BPM- & NPS-synced dynamic camera angles and bass zoom pulses during songs. |
| **`CinematicSwitchSeconds`** | Base phrase duration tuning for cinematic camera sweeps (default `6.0`). |
| **`CinematicMoveSpeed`** | How smoothly the camera glides into each cinematic angle and zoom level (default `1.6`). |
| **`ShowAvatar`** | `true` displays your vanilla avatar on the desktop camera (click **Avatar** in the menu once for Solo mode). |
| **`PosX` / `PosY` / `PosZ`** | Camera world coordinates when `ThirdPerson` is `true` (ignored in first-person). |
| **`RotX` / `RotY` / `RotZ`** | Camera pitch, yaw, and roll angles when `ThirdPerson` is `true` (ignored in first-person). |
| **`HideWalls`** | `true` hides walls on the desktop window while keeping them visible in VR. |
| **`HideUI`** | `true` hides the in-game HUD on the desktop window. |

---

## Ready-to-Use JSON Presets

### Default First-Person Mode
```json
{
  "FOV": 95.0,
  "PosSmooth": 10.0,
  "RotSmooth": 5.0,
  "ForceUpright": true,
  "ThirdPerson": false,
  "CinematicMode": false,
  "CinematicSwitchSeconds": 6.0,
  "CinematicMoveSpeed": 1.6,
  "ShowAvatar": false,
  "PosX": 0.0,
  "PosY": 1.85,
  "PosZ": -2.4,
  "RotX": 12.0,
  "RotY": 0.0,
  "RotZ": 0.0,
  "HideWalls": false,
  "HideUI": false
}
```

### Classic Centered Third-Person (With Avatar)
```json
{
  "FOV": 92.0,
  "PosSmooth": 10.0,
  "RotSmooth": 5.0,
  "ForceUpright": true,
  "ThirdPerson": true,
  "CinematicMode": false,
  "CinematicSwitchSeconds": 6.0,
  "CinematicMoveSpeed": 1.6,
  "ShowAvatar": true,
  "PosX": 0.0,
  "PosY": 1.85,
  "PosZ": -2.4,
  "RotX": 12.0,
  "RotY": 0.0,
  "RotZ": 0.0,
  "HideWalls": false,
  "HideUI": false
}
```

### Over-the-Right-Shoulder Third-Person
```json
{
  "FOV": 88.0,
  "PosSmooth": 10.0,
  "RotSmooth": 5.0,
  "ForceUpright": true,
  "ThirdPerson": true,
  "CinematicMode": false,
  "CinematicSwitchSeconds": 6.0,
  "CinematicMoveSpeed": 1.6,
  "ShowAvatar": true,
  "PosX": 1.15,
  "PosY": 1.75,
  "PosZ": -2.1,
  "RotX": 10.0,
  "RotY": -22.0,
  "RotZ": 0.0,
  "HideWalls": false,
  "HideUI": false
}
```

### Beat & NPS Dynamic Cinematic Mode
```json
{
  "FOV": 92.0,
  "PosSmooth": 10.0,
  "RotSmooth": 5.0,
  "ForceUpright": true,
  "ThirdPerson": true,
  "CinematicMode": true,
  "CinematicSwitchSeconds": 6.0,
  "CinematicMoveSpeed": 1.6,
  "ShowAvatar": true,
  "PosX": 0.0,
  "PosY": 1.85,
  "PosZ": -2.4,
  "RotX": 12.0,
  "RotY": 0.0,
  "RotZ": 0.0,
  "HideWalls": false,
  "HideUI": false
}
```
