# Azur Promilia Multi-Language Patcher

A lightweight Windows patcher that adds **Indonesian** and **English** translations plus optional visual and camera enhancements for the **Azur Promilia (Japanese PC Client)**.

---

## Features

- **Multi-Language Support (`Game` Tab)**
  - Supports **Indonesian** and **English** translations (menus, story/gameplay text, skills, items, and UI).
  - Easily switch languages or restore the game back to original Japanese at any time.
- **Online Language Updates**
  - Downloads and updates language packs directly from inside the app — just download `AzurPromiliaPatcher.exe` once and click **Check Updates** whenever new translations are released.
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
- **Automatic Backup & Restore**
  - Safely backs up your original files before patching so you can return to clean Japanese anytime.

---

## How to Use

### 1. First-Time Setup & Applying a Translation
1. Make sure the game is completely up to date in the official launcher, then **close both the game and the launcher**.
2. Download **`AzurPromiliaPatcher.exe`** from [**Releases**](https://github.com/Alisa-Mikhailovna/Azur-Promilia-MultiPatch/releases/latest) and run it.
3. Make sure your **Game Folder** shows **Valid** (click **Browse...** if you need to locate the folder containing `AzurPromiliaJP.exe`).
4. In the **`Game`** tab:
   - Click **Check Updates** -> **Update / Download Packs** to download the latest **Indonesian** or **English** language pack.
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

### 3. Before Official Game Updates
Always open the **`Game`** tab and click **Restore Japanese** before updating the game through the official launcher. Once the official update completes, reopen the patcher and re-apply your language pack (run **Check Updates** first if a patch update is available).
