# Table of Contents

- [Adding Games to Xenia Manager](#adding-games-to-xenia-manager)
- [Adding a Folder Filled with Games](#adding-a-folder-filled-with-games)
- [Installing Game Patches](#installing-game-patches)
- [Enabling or Disabling Game Patches](#enabling-or-disabling-game-patches)
- [Uninstalling Game Patches](#uninstalling-game-patches)
- [Importing Save Files](#importing-save-files)
- [Exporting Save Files](#exporting-save-files)
- [Managing Xenia Versions](#managing-xenia-versions)
- [Configuring Xenia Settings](#configuring-xenia-settings)
- [Applying Optimized Settings](#applying-optimized-settings)
- [Creating and Managing Xbox Profiles](#creating-and-managing-xbox-profiles)
- [Installing DLC and Title Updates](#installing-dlc-and-title-updates)
- [Viewing Installed Game Content](#viewing-installed-game-content)
- [Creating Shortcuts](#creating-shortcuts)
- [Configuring Mousehook Controls](#configuring-mousehook-controls)
- [Editing Game Details](#editing-game-details)
- [Changing the Application Theme](#changing-the-application-theme)
- [Changing the Application Language](#changing-the-application-language)
- [Enabling or Disabling the Loading Screen](#enabling-or-disabling-the-loading-screen)
- [Understanding Compatibility Ratings](#understanding-compatibility-ratings)
- [Enabling or Disabling Automatic Update checks](#enabling-or-disabling-automatic-update-checks)
- [Enabling Unified Content Across Xenia Versions](#enabling-unified-content-across-xenia-versions)
- [Automatic Save Backup on Game Exit](#automatic-save-backup-on-game-exit)
- [Exporting Shortcuts for All Games](#exporting-shortcuts-for-all-games)
- [Updating Compatibility Ratings](#updating-compatibility-ratings)
- [Customizing the Library Grid View](#customizing-the-library-grid-view)
- [Troubleshooting](#troubleshooting)

---

# Adding Games to Xenia Manager

1. In **Xenia Manager**, go to the **Library** page and click the **":"** (More Vertical) button in the top-right corner.
2. Select **Add Game** from the menu.
3. This opens a file dialog where you can select one or more game files from the same directory. Supported formats include:
   - **.ISO**
   - **Extracted games** (select the `default.xex` file)
   - **ZAR Format** (only supported when "Parse Game Details with Xenia" is enabled in Settings)

   > **Tip:** Extracted games are recommended. Just add the `default.xex` file.

4. If you have multiple Xenia versions installed, Xenia Manager will ask which version to use for the new game(s).
5. Xenia Manager will attempt to parse the game ID and title, then fetch artwork (cover, icon, etc.).

---

# Adding a Folder Filled with Games

1. In **Xenia Manager**, click the **":"** button and then **Scan Directory**.
2. Select the folder containing your games and wait for Xenia Manager to scan it.
3. All detected games will appear in your Game Library.

---

# Installing Game Patches

1. Right-click the game in Xenia Manager and select **Patches**.
2. If no patches are installed, you will see:
   - **Download:** Browse and select a patch from the [Xenia Canary Game Patches repository](https://github.com/xenia-canary/game-patches/tree/main/patches) or [Xenia Netplay Game Patches repository](https://github.com/AdrianCassar/Xenia-WebServices/tree/main/patches) that matches your game version.
   - **Install Local:** If you have a patch file (`.patch.toml`), select it in the file dialog.

---

# Enabling or Disabling Game Patches

1. Right-click the game, select **Patches**, then **Configure**.

2. In the patch configuration window, you'll see all installed patches for the game.
   - Toggle patches on or off as needed.

3. Click the **Save** button to save your changes.

---

# Uninstalling Game Patches

1. Right-click the game, select **Patches**, then **Remove**.

---

# Importing Save Files

> **Note:** The save file must be a `.zip` or `.xsave` archive following this structure (used by [Xenia Canary's game saves repository](https://github.com/xenia-canary/game-saves)):

```
[TitleID]/
  ├─ 00000001/
  │    └─ [Save Content]
  └─ Headers (Optional)/
       └─ 00000001/
            └─ [Header files]
```

1. Right-click the game, select **Content** > **View Installed Content**.

2. In the Content Viewer window, ensure the first dropdown is set to **Saved Game**.

3. Select your Xenia profile by **XUID**.

4. Right-click in the file list and select **Import Saves**.

5. Select the save file and let Xenia Manager import it.

---

# Exporting Save Files

1. Right-click the game, select **Content** > **View Installed Content**.

2. In the Content Viewer window, ensure the first dropdown is set to **Saved Game**.

3. Select your Xenia profile by **XUID**.

4. Select the save entry you want to export and click **Export**. A dialog will open where you choose the destination and filename for the exported save.

---

# Managing Xenia Versions

## Installing a Xenia Version

1. Navigate to the **Manage** page from the navigation sidebar.
2. Under **Emulator Management**, find the Xenia version you want (Canary, Netplay, or Mousehook).
3. Click **Install** and wait for the download and setup to complete.

> **Note:** Netplay has a **Nightly Build** toggle switch in its header. Enable it to receive nightly builds instead of stable releases.

## Updating a Xenia Version

- If an update is available, the version card will show an **Update** button.
- If no update is pending, click **Check for Updates** to manually check.

## Uninstalling a Xenia Version

1. On the **Manage** page, find the installed Xenia version.
2. Click **Uninstall** to remove it. This will delete the emulator files, games that used that Xenia version and (if `Unified Content Folder` option is not enabled) content for that Xenia version.

## Redownload All Xenia Versions

If any Xenia versions are installed, a **Redownload Xenia** button appears on the Manage page. This re-downloads installed Xenia version from scratch.

## Exporting Logs

If any Xenia versions are installed, an **Export Logs** button appears on the Manage page for gathering logs for bug reports.

## Updating the SDL Database

The **Update SDL Database** button on the Manage page updates the SDL database used by Xenia for controller support.

## Redownloading Mousehook Bindings

When Xenia Mousehook is installed, a **Redownload Mousehook Bindings** button appears to refresh the default key bindings file.

## Assigning a Xenia Version to a Game

1. Right-click a game and select **Edit Game** > **Information**.
2. In the Game Details editor, find the **Xenia Version** dropdown.
3. Select the desired installed Xenia version (Canary, Mousehook, Netplay) or choose **Custom** to browse for a custom Xenia executable.
4. Save your changes.

---

# Configuring Xenia Settings

## Default Settings

1. Navigate to the **Xenia Settings** page from the main navigation sidebar.
2. At the top, select a configuration file from the dropdown (each installed Xenia version has its own config).
3. Adjust settings in the structured config editor.
4. Available buttons:
   - **Reset Settings** — Restore the config to default values.
   - **Optimize Settings** — Apply community-recommended settings (only for game-specific configs).
   - **Open In Editor** — Open the raw TOML file in your system's default text editor.
   - **Save** — Write changes to disk.

## Per-Game Configuration

There are two ways to edit a game's config:

**Method A:** Right-click a game > **Edit Game** > **Settings** — opens the config editor directly for that game's configuration file.

**Method B:** Go to the **Xenia Settings** page and select the game's config file from the dropdown at the top.

> **Tip:** Per-game configs override the global emulator config when launching that specific game.

---

# Applying Optimized Settings

Optimized settings are community-recommended configurations for specific games. These settings tend to fix bugs with games and possibly improve performance.

## For a Single Game

1. Go to the **Xenia Settings** page and select a **game-specific config** from the dropdown (not an emulator-level config).
2. Click the **Optimize Settings** button.
3. Review the recommended settings in the dialog and confirm to apply them.

## For All Games

1. On the **Library** page, click the **":"** button.
2. Select **Optimize Game Settings**.
3. This will iterate through all games in your library and apply optimized settings from the database where available.

> **Note:** Optimized settings are starting points. You may still need to tweak settings for your specific hardware.

---

# Creating and Managing Xbox Profiles

Xenia uses Xbox 360 profiles (accounts) to manage save data and game progress. Profiles are managed globally from the **Manage** page.

## Opening Profile Management

1. Navigate to the **Manage** page.
2. Under **Content Management**, click **Manage Profiles**.
3. If you have multiple Xenia versions installed, you will be prompted to choose which version's profiles to manage.

## Creating a New Profile

1. In the Manage Profiles dialog, click **Create Profile**.
2. Enter a **Gamertag** for your profile.
3. The profile will be created and assigned a unique **XUID** (Xbox User ID).

## Editing a Profile

1. In the Manage Profiles dialog, select the profile you want to edit.
2. Modify the gamertag or other profile information.
3. Click **Save**.

## Exporting a Profile

1. In the Manage Profiles dialog, select the profile.
2. Click **Export**.
3. Choose a location and filename for the exported profile `.xaccount`.
4. The export can optionally include save data for selected games.

## Importing a Profile

1. In the Manage Profiles dialog, click **Import**.
2. Select the profile `.xaccount` file.
3. The profile will be imported and become available for use.

## Deleting a Profile

1. In the Manage Profiles dialog, select the profile.
2. Click **Delete**.
3. Confirm the deletion. **Warning:** This will permanently remove the profile and its associated save data.

---

# Installing DLC and Title Updates

DLC and Title Updates are installed globally from the **Manage** page.

1. Navigate to the **Manage** page.
2. Under **Content Management**, click **Install Content**.
3. If you have multiple Xenia versions installed, you will be prompted to choose which version to install content for.
4. In the file dialog, select the STFS package file containing the DLC or Title Update.
5. Xenia Manager will parse the file metadata and install it to the correct content location.

> **Note:** DLC and Title Updates must be compatible with your game's region and version.

---

# Viewing Installed Game Content

1. Right-click a game and select **Content** > **View Installed Content**.
2. In the Content Viewer, use the dropdowns to filter by **Content Type** (Saved Game, Achievements, Title Updates and Marketplace Content) and **Profile (XUID)**.
3. The list will display all matching content entries.
4. From here you can also:
   - **Import Saves** — Right-click in the list and select **Import Saves**.
   - **Export Saves** — Select a save entry and click **Export**.

---

# Creating Shortcuts

Shortcuts are created via the per-game right-click menu.

1. Right-click a game and select **Create Shortcut**.
2. Choose one of the following:
   - **Desktop** — Creates a Windows `.lnk` shortcut on your desktop using the game's icon.
   - **Steam** — Adds the game as a non-Steam title in your Steam library, using box art as the cover image and background art as the hero image.

> **Tip:** After creating a Steam shortcut, (if running) **Steam** will be restarted for the shortcut and artwork to appear properly.

---

# Configuring Mousehook Controls

> **Note:** This option is only available for games assigned to the **Mousehook** version of Xenia.

1. Right-click a game and select **Edit Game** > **Mousehook Controls**.
2. The Mousehook Controls Editor will open, showing all current key bindings.
3. Use the section selector to switch between binding groups.
4. Click **Add Entry** to create a new binding.
5. Use the **Detect Input** button to automatically capture a key press or mouse click.
6. Click **Save** to write the bindings file.

---

# Editing Game Details

1. Right-click a game and select **Edit Game** > **Information**.
2. The Game Details editor will open where you can modify:
   - **Game Title**
   - **Artwork Images**
   - **Xenia Version** (assign which emulator version to use)
   - **Custom Xenia Path** (when "Custom" is selected as the Xenia version)
3. Save your changes when done.

---

# Changing the Application Theme

1. Navigate to the **Settings** page from the navigation sidebar.
2. Expand the **UI Settings** section.
3. Change the **Theme** dropdown between **Light** and **Dark**.
4. The theme applies immediately.

---

# Changing the Application Language

1. Navigate to the **Settings** page from the navigation sidebar.
2. Expand the **UI Settings** section.
3. Change the **Language** dropdown to your preferred language.
4. The interface will update to the selected language.

Currently supported languages:

- **English** (default)
- **Croatian**

> **Note:** Untranslated strings will fall back to English. If you'd like to help translate, see the [Translation Guide](https://github.com/xenia-manager/xenia-manager/blob/main/TRANSLATIONS.md).

---

# Enabling or Disabling the Loading Screen

1. Navigate to the **Settings** page from the navigation sidebar.
2. Expand the **UI Settings** section.
3. Toggle the **Loading Screen** option.
4. When enabled, a loading screen overlay with progress indication will appear when launching games.

---

# Understanding Compatibility Ratings

Xenia Manager displays compatibility ratings sourced from the Xenia compatibility database. These ratings indicate how well a game runs on the emulator:

| Rating         | Description                                                                       |
| -------------- | --------------------------------------------------------------------------------- |
| **Unknown**    | No compatibility data has been submitted for this game.                           |
| **Unplayable** | The game crashes, freezes, or otherwise cannot be played.                         |
| **Loads**      | The game reaches the main menu or intro but cannot progress to actual gameplay.   |
| **Gameplay**   | The game is playable but has significant graphical, audio, or performance issues. |
| **Playable**   | The game is fully playable with only minor or no issues.                          |

---

# Enabling or Disabling Automatic Update checks

## Xenia Manager Updates

1. Navigate to the **Settings** page.
2. Under **General Settings**, toggle **Check for Updates on Startup**.

## Xenia Emulator Updates

On the **Manage** page, each installed Xenia version has an **Update** button (when an update is available) or a **Check for Updates** button to manually check.

---

# Enabling Unified Content Across Xenia Versions

If you use multiple Xenia versions, you can unify their content folders so saves, profiles, and DLC are shared across all versions.

1. Navigate to the **Manage** page.
2. Under **Content Management**, find the **Unified Content Folder** toggle.
3. Enable it. You will be prompted to select a "main" Xenia version to unify content from.
4. Turn it off to reverse the operation and separate content folders again.

> **Warning:** This toggle requires **Administrator privileges** (runs as admin). Back up your content before enabling, especially if you have existing data in multiple Xenia content folders.

---

# Automatic Save Backup on Game Exit

Xenia Manager can automatically back up your save files every time you exit a game.

1. Navigate to the **Manage** page.
2. Under **Content Management**, find the **Automatic Save Backup** toggle.
3. Enable it.
4. Use the dropdown below to select which **profile (gamertag)** to use for backups.
5. Save backups will be stored in the `Backup/` folder.

> **Tip:** You can quickly open the backup folder from the game's right-click menu: **Content** > **Open Save Backup**.

---

# Exporting Shortcuts for All Games

1. On the **Library** page, click the **":"** button.
2. Select **Export Shortcuts**.
3. This will generate shortcuts for all games in your library at once.

> **Note:** This option is only available on Windows.

---

# Updating Compatibility Ratings

1. On the **Library** page, click the **":"** button.
2. Select **Update Compatibility Ratings**.
3. Xenia Manager will fetch the latest compatibility data from the compatibility database and update the ratings for all games in your library.

---

# Customizing the Library Grid View

1. On the **Library** page, click the **":"** button.
2. Select **Edit Grid View** to toggle the following display options:
   - **Game Title** — Show/hide game titles on cards.
   - **Compatibility Rating** — Show/hide compatibility badges.
   - **Double Click Launch** — Enable/disable double-clicking a game card to launch it.

---

# Troubleshooting

## Xenia Manager Won't Start

- Ensure you have the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) installed.
- Ensure you have the [Visual C++ Redistributable](https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/) installed.
- Check the `Logs/` folder for error logs that may indicate the cause.

## Game Won't Launch

- Verify that at least one Xenia version is installed on the **Manage** page.
- Try switching the game to a different Xenia version (right-click > **Edit Game** > **Information** > change Xenia Version).
- Check if the game file path is still valid (file may have been moved or renamed).
- Review Xenia's output log for specific error messages.

## No Artwork/Default Artwork Showing

- Check your internet connection. Artwork is fetched from online databases.
- If artwork still doesn't appear, the game may not be in the database. You can manually enter game details via right-click > **Edit Game** > **Information**.
- Clear the image cache (`Cache/Images/`) and re-add the game.

## Patches Not Applying

- Verify the patch matches your game's exact version and region.
- Check the patch hash verification status in the patch configuration window.
- Ensure the patch file is a valid `.patch.toml` format.
- If patches are not applying, try re-installing them

## Save File Not Loading

- Ensure the save file follows the correct directory structure (see [Importing Save Files](#importing-save-files)).
- Some games require same XUID for save files, so verify the XUID of the imported save matches your profile.
- Try importing the save into a different profile slot.

## Game Library Not Loading

- Check that `Config/games.json` exists and is not corrupted.
- If the file is corrupted, restore from `Config/games.json.backup` by renaming it to `games.json`.
- Re-scan your game directory if needed.

## Performance Issues

- Try applying **Optimized Settings** for the specific game (see [Applying Optimized Settings](#applying-optimized-settings)).
- Adjust settings in the Xenia Settings editor.
- Ensure your system meets Xenia's [recommended requirements](https://xenia.jp/).
- Try a different Xenia version — some games perform better on Canary vs. Netplay, for example.

## Xenia Config File Issues

- If your config file is corrupted, you can reset it from the **Xenia Settings** page using the **Reset Settings** button.
- You can also open the raw TOML file using **Open In Editor** to manually fix issues.

## Unified Content Folder Toggle Is Disabled

- The Unified Content Folder toggle requires **Administrator privileges**. Run Xenia Manager as Administrator to enable it.

## Automatic Save Backup Won't Enable

- You must have at least one Xbox profile created. Create a profile first on the **Manage** page > **Manage Profiles**, then enable the toggle and select the profile.

## Reporting Bugs

If you encounter an issue not covered here:

1. Use the **Export Logs** button on the **Manage** page to gather your Xenia logs.
2. Gather Xenia Manager logs located inside of **Logs** folder next to Xenia Manager `executable`.
3. Note the steps to reproduce the issue.
4. Open an issue on the [GitHub Issues page](https://github.com/xenia-manager/xenia-manager/issues) with your Xenia logs and reproduction steps.
