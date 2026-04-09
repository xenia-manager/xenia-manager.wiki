# Xenia Manager – Quickstart Guide

## Requirements

**Xenia Manager**

- Windows 10 or higher
  - **Windows 10 Users:** If you experience issues running Xenia Manager, see [this fix](https://github.com/xenia-manager/xenia-manager/issues/331#issuecomment-3707009401). If that fix doesn't work, there is currently no known workaround. Note that Windows 10 is deprecated, so it's highly recommended to move to Windows 11 or Linux with WINE/Proton.
- [Microsoft .NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- [Visual C++ Redistributable](https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/)

**Xenia**

- System should meet [Xenia's recommended requirements](https://xenia.jp/) (good performance is not guaranteed).

---

## 1. Download & Install Xenia Manager

1. Create a new folder where you want Xenia Manager to live (e.g. `C:\Games\Xenia` or `E:\Xenia Manager`).
2. Go to the [latest release on GitHub](https://github.com/xenia-manager/xenia-manager/releases) and download the ZIP file.
3. Extract **all contents** of the ZIP into your folder.
4. Run `XeniaManager.exe`.

---

## 2. Install Xenia

Once Xenia Manager is open:

1. Navigate to the **Manage** page from the sidebar.
2. Under **Emulator Management**, click **Install** next to the version(s) you want:
   - **Xenia Canary** — The latest development build with newest features.
   - **Xenia Netplay** — A build with multiplayer/netplay functionality. Has a **Nightly Build** toggle in its header for receiving nightly releases.
   - **Xenia Mousehook** — A build with keyboard and mouse input support.
3. Wait for the download and extraction to complete.

> **Tip:** Additional buttons appear on the Manage page once Xenia is installed: **Redownload Xenia**, **Export Logs**, **Update SDL Database**, and **Redownload Mousehook Bindings** (when Mousehook is installed).

---

## 3. Set Up Your Game Library

### Prepare Your Games

1. Create a dedicated `Games` folder (e.g. `E:\Xenia Games`).
2. Place your game files inside. Xenia Manager supports:
   - **ISO files** — Disc images (`.iso`).
   - **Extracted games** — Folder containing a `default.xex` file (recommended).
   - **ZAR archives** — Only supported when "Parse Game Details with Xenia" is enabled in Settings.

   > **Recommendation:** Use extracted games whenever possible.

### Add Games to Xenia Manager

There are two ways to add games:

#### Method A: Add Individual Games

1. On the **Library** page, click the **":"** (More Vertical) button in the top-right corner.
2. Select **Add Game**.
3. In the file dialog, navigate to your game file(s). You can select multiple files at once.
4. If you have multiple Xenia versions installed, you'll be asked which version to use.
5. Xenia Manager will parse the game ID, title, and download artwork automatically.

#### Method B: Scan a Directory

1. On the **Library** page, click the **":"** button.
2. Select **Scan Directory**.
3. Choose the folder containing your games.
4. Wait for the scan to complete. All detected games will appear in your library.

---

## 4. Play Your First Game

1. Find your game in the Library.
2. **Double-click** the game card (if double-click launch is enabled) or **single-click** and select **Play**.
3. The loading screen will appear while Xenia launches.
4. Enjoy!

> **Tip:** You can assign a specific Xenia version to each game by right-clicking > **Edit Game** > **Information** and changing the Xenia Version dropdown. This is useful if a game runs better on a specific build.

---

## 5. Next Steps

Now that you're up and running, explore these features:

| Feature                          | How To Access                                                              |
| -------------------------------- | -------------------------------------------------------------------------- |
| **Install Game Patches**         | Right-click game → **Patches** → **Download** or **Install Local**         |
| **Configure Patches**            | Right-click game → **Patches** → **Configure**                             |
| **Edit Xenia Settings**          | **Xenia Settings** in the main sidebar navigation                          |
| **Per-Game Settings**            | Right-click game → **Edit Game** → **Settings**                            |
| **Create Xbox Profile**          | **Manage** page → **Manage Profiles**                                      |
| **Export/Import Saves**          | Right-click game → **Content** → **View Installed Content**                |
| **Install DLC / TUs**            | **Manage** page → **Install Content**                                      |
| **Create Desktop Shortcut**      | Right-click game → **Create Shortcut** → **Desktop**                       |
| **Create Steam Shortcut**        | Right-click game → **Create Shortcut** → **Steam**                         |
| **Apply Optimized Settings**     | **Xenia Settings** page → select game config → **Optimize Settings**       |
| **Configure Mousehook Controls** | Right-click game (Mousehook only) → **Edit Game** → **Mousehook Controls** |
| **Edit Game Details**            | Right-click game → **Edit Game** → **Information**                         |
| **View Screenshots**             | Right-click game → **Content** → **Screenshots**                           |
| **Open Save Backup Folder**      | Right-click game → **Content** → **Open Save Backup**                      |
| **Customize Grid View**          | **":"** menu → **Edit Grid View**                                          |
| **Update Compatibility Ratings** | **":"** menu → **Update Compatibility Ratings**                            |
| **Optimize All Game Settings**   | **":"** menu → **Optimize Game Settings**                                  |

For detailed instructions on each feature, visit the [FAQ](https://github.com/xenia-manager/xenia-manager/wiki/FAQ).

---

## Troubleshooting Quick Reference

| Issue                           | Quick Fix                                                                                                                                             |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| Xenia Manager won't start       | Ensure .NET 10 Desktop Runtime is installed.                                                                                                          |
| Game won't launch               | Verify Xenia is installed on the Manage page. Try a different Xenia version.                                                                          |
| No artwork showing              | Check your internet connection. Artwork is fetched from online databases.                                                                             |
| Patches not applying            | Ensure the patch matches your game version. Check patch hash verification.                                                                            |
| Save not loading                | Verify the save file structure matches the expected format (see [FAQ](https://github.com/xenia-manager/xenia-manager/wiki/FAQ#importing-save-files)). |
| Unified Content toggle disabled | Run Xenia Manager as Administrator.                                                                                                                   |
| Auto save backup won't enable   | Create at least one Xbox profile first on the Manage page.                                                                                            |

For more help, check the [FAQ](https://github.com/xenia-manager/xenia-manager/wiki/FAQ) or open an issue on [GitHub](https://github.com/xenia-manager/xenia-manager/issues).
