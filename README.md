# Azur Promilia Multi-Language Patcher

A lightweight Windows patcher that adds **Indonesian** and **English** translations plus optional visual and camera enhancements for the **Azur Promilia (Japanese PC Client)**.

---

## Features

- **Multi-Language Support (`Game` Tab)**
  - Supports **Indonesian** and **English** translations (menus, story/gameplay text, skills, items, and UI).
  - Easily switch languages or restore the game back to original Japanese at any time.
- **Automatic Update Notifications**
  - Checks automatically on startup for both new **Patcher (`AzurPromiliaPatcher.exe`)** releases and updated **Language Packs**, showing a one-click **Updates Available** popup.
  - You can also click **Check Updates** anytime to download or refresh packs inside the app.
- **Play Mode Options**
  - **Full Mode (Default):** Applies the complete translation and all selected mods. Start the game using the **Launch Game** button in the patcher.
  - **Launcher-Safe Mode:** Applies only safe files so you can launch the game directly from the official Yostar Launcher.
- **Optional Mods (`Mods` Tab)**
  - **English Graphic Replacement:** Replaces 89 Japanese Achievement, Event & UI banner images with English text.
  - **Motion-Sickness Mods:**
    - *Disable Motion Blur* *(Full Mode)*
    - *Disable Radial Blur* *(Full Mode)*
    - *Disable Shared Camera Shake* *(Full Mode)*
    - *Disable Camera Smoothing* *(Launcher-Safe)*
  - **Disable TAA:** Turns off temporal anti-aliasing for a sharper image *(Full Mode)*.
  - **Async Shaders (DX11):** Experimental shader loading tweak *(Full Mode; disable if crashes occur)*.
  - **No Camera Fade + Wider Pitch:** Keeps your character visible when zooming in closely and expands vertical camera tilt *(Launcher-Safe)*.
  - **Hide HUD UID:** Hides the bottom-right UID display *(Launcher-Safe)*.
  - **Camera & Depth of Field Extras:** *Unlock Camera Zoom (5.5m)*, *Wide Camera FOV (70°)*, and *Disable Depth of Field (Blur)*.
- **Safe Backup, Auto-Rollback & Self-Healing**
  - Automatically backs up your original files before patching and rolls back cleanly if an error occurs mid-patch.
  - Detects when the game has been updated or repaired so outdated backups are never restored over newer game files.
  - Uses self-healing multi-bundle patching and safely skips undownloaded on-demand assets, preventing the need for slow full-client repairs.

---

## How to Use

### 1. First-Time Setup & Applying a Translation
1. Make sure the game is completely up to date in the official launcher, then **close both the game and the launcher**.
2. Download **`AzurPromiliaPatcher.exe`** from [**Releases**](https://github.com/Alisa-Mikhailovna/Azur-Promilia-MultiPatch/releases/latest) and run it.
3. Make sure your **Game Folder** shows **Valid** (click **Game Path...** if you need to locate the folder containing `AzurPromiliaJP.exe`).
4. In the **`Game`** tab:
   - If the **Updates Available** popup appears on startup, click **Yes, Update Packs** (or click **Check Updates** -> **Update / Download Packs** manually) to download the latest **Indonesian** or **English** language pack.
   - Select your preferred language.
   - *(Optional)* Check **Launcher-Safe Mode** if you want to start the game via the official Yostar Launcher.
   - Click **Apply / Switch Language** and wait until it finishes.
5. Click **Launch Game** (or start via the official launcher if using Launcher-Safe Mode).

### 2. Installing or Removing Optional Mods
1. Close the game and launcher, then open the **`Mods`** tab.
2. Check the mods you want to change.
3. Choose one of the actions below:
   - **Install selected:** Adds the checked mods without affecting your active translation.
   - **Uninstall selected:** Removes only the checked mods.
   - **Remove all mods / Restore defaults:** Removes all optional mods while keeping your language translation.

> **Note:** Mods marked **Full** are skipped when **Launcher-Safe Mode** is enabled.

### 3. Updating the Patcher & Language Packs
- When a new version of `AzurPromiliaPatcher.exe` or a new language pack is released, an **Updates Available** popup will appear when you open the app:
  - **Yes, Update Patcher** opens the latest release page so you can download the new `.exe`.
  - **Yes, Update Packs** downloads and verifies the latest translation files directly inside the app.
- If you skipped the popup, you can always click **Check Updates** manually.

### 4. Official Game Updates
- **Recommended:** Open the **`Game`** tab and click **Restore Japanese** before updating the game through the official launcher. Once the official update completes, reopen the patcher and re-apply your language pack.
- **Forgot to restore before updating?** Don't worry — once the game update finishes, close the game, open the latest patcher (`v0.2.5+`), and click **Apply / Switch Language**. The patcher will automatically discard stale backups from the previous game version and self-heal supported bundle files without requiring a full Yostar Launcher Repair.

---

## Troubleshooting

- **`[WARN] Skipping ...` in the log:** Normal for optional UI/on-demand files that haven't been downloaded by the game client yet; your translation is still applied safely.
- **Game won't start or crashes after enabling mods:** Open the **`Mods`** tab and click **Remove all mods / Restore defaults** (especially if *Async Shaders (DX11)* was enabled).
- **Want a completely clean game:** Click **Restore Japanese** in the **`Game`** tab to return all patched files to original Japanese.
