lazy to write. Credits to gemini for help. # SimpleCam146

A lightweight, standalone desktop smooth camera mod for **Beat Saber 1.46.0+** (Unity 6 URP) with **zero external mod dependencies** (no BSML, SiraUtil, or Camera2 required).

## Features
- **Custom FOV & Smoothing:** Smooths first-person head movement (`PosSmooth` / `RotSmooth`) and lets you set any field of view (`FOV`).
- **Horizon Lock (`ForceUpright`):** Keeps the camera horizon level when tilting your head.
- **Third-Person Camera Mode:** Switch to a fixed third-person camera with customizable X/Y/Z position and rotation.
- **Desktop Wall & UI Hiding:** Hide walls (`HideWalls`) or HUD (`HideUI`) on your desktop recording while keeping them visible in your VR headset.
- **Full Blue Fog & Bloom:** Automatically syncs Beat Saber's native `MainEffectController` and `BloomPrePass` so menu fog and level lighting render properly.
- **Live Config Reload:** Edit `UserData/SimpleCam146.json` while the game is running—changes apply automatically every 1 second on save.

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
1. Download both **`SimpleCam146.dll`** and **`SimpleCam146.json`** from the [Releases](../../releases) page.
2. Place **`SimpleCam146.dll`** inside `Beat Saber/Plugins/`.
3. Place **`SimpleCam146.json`** inside `Beat Saber/UserData/`.
4. **Important:** In Beat Saber's in-game **Settings → Graphics**, make sure **Smooth Camera** is turned **OFF** so it does not conflict with `SimpleCam146`.

---

## Configuration (`UserData/SimpleCam146.json`)

Open `Beat Saber/UserData/SimpleCam146.json` in Notepad or VS Code and press **Ctrl + S** to apply changes live in-game:

```json
{
  "FOV": 95.0,
  "PosSmooth": 10.0,
  "RotSmooth": 5.0,
  "ForceUpright": true,
  "ThirdPerson": false,
  "PosX": 0.0,
  "PosY": 1.6,
  "PosZ": -2.2,
  "RotX": 10.0,
  "RotY": 0.0,
  "RotZ": 0.0,
  "HideWalls": false,
  "HideUI": false
}
```

| Setting | Description |
| :--- | :--- |
| **`FOV`** | Desktop camera field of view in degrees (e.g., `90.0`, `95.0`, `105.0`). |
| **`PosSmooth`** | First-person position smoothing speed (lower = smoother, higher = snappier). |
| **`RotSmooth`** | First-person rotation smoothing speed. |
| **`ForceUpright`** | `true` keeps the camera roll (`Z` rotation) locked at `0` for a level horizon. |
| **`ThirdPerson`** | `true` switches from first-person to a fixed third-person camera. |
| **`PosX` / `PosY` / `PosZ`** | Camera world coordinates when `ThirdPerson` is `true`. |
| **`RotX` / `RotY` / `RotZ`** | Camera pitch, yaw, and roll angles when `ThirdPerson` is `true`. |
| **`HideWalls`** | `true` hides walls on the desktop window while keeping them visible in VR. |
| **`HideUI`** | `true` hides the in-game HUD on the desktop window. |
