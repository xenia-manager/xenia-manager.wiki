# Table of Contents

- [Migrating Xenia Content from Xenia Manager v2 to v3](#migrating-xenia-content-from-xenia-manager-v2-to-v3)
- [Adding Games to Xenia Manager](#adding-games-to-xenia-manager)
- [Adding Folder filled with games](#adding-folder-filled-with-games)
- [Installing Game Patches](#installing-game-patches)
- [Enabling or Disabling Game Patches](#enabling-or-disabling-game-patches)
- [Uninstalling Game Patches](#uninstalling-game-patches)
- [Importing Save Files](#importing-save-files)
- [Exporting Save Files](#exporting-save-files)

---

# Migrating Xenia Content from Xenia Manager v2 to v3

Before migrating, ensure all your Xenia Emulator versions are already installed in Xenia Manager v3.  
If the `Unified Content Folder` option is enabled, any duplicate Downloadable Content or Title Updates will be overwritten during migration.  
This can sometimes lead to corrupted Title Updates or Downloadable Content.  
If you encounter issues, try disabling this option and migrating again.

### Automated Migration

1. Download the [Migration Tool](https://nightly.link/xenia-manager/Tools/workflows/migrationtool-builder/main/MigrationTool.zip) and run it.  
   **Note:** This tool requires the [.NET 9 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) to be installed.

2. When launched, the `Migration Tool` will prompt you to select:
   - The Xenia Manager v2 executable (`XeniaManager.DesktopApp.exe`)
   - The Xenia Manager v3 executable (`XeniaManager.exe`)

   Once selected, the tool will display a list of available migration options.

3. Choose from the following:
   - **1-3**: Migrate content for individual emulator versions
   - **4**: Migrate all emulator version content folders from v2 to v3 in one go

This process helps ensure your existing content is smoothly transferred to Xenia Manager v3.

### Manual Migration

If you prefer to migrate manually without using the tool or you had issues with the `Migration Tool`, follow these steps:

1. Open the Xenia Manager v2 installation folder and navigate to `Emulators`.

2. Inside, choose the specific emulator version folder containing the content you want to migrate.

3. Within the selected version folder, locate the `content` folder.

4. Copy the entire `content` folder to the corresponding path in Xenia Manager v3:
   ```
   Xenia Manager v3 folder/Emulators/(same emulator version)/
   ```
   NOTE: If you have `Unified Content Folder` option enabled, you need to transfer all of the files in the `content` folder to:
   ```
   Xenia Manager v3 folder/Emulators/Content
   ```

5. If prompted to overwrite files, proceed carefully—especially if the `Unified Content Folder` option is enabled in v3.

Manual migration gives you more control and may help avoid content duplication or corruption issues.

---

# Adding Games to Xenia Manager

1. In **Xenia Manager**, click the **"+"** button.  
   This opens a file dialog where you can select one or more game files from the same directory. Supported formats include:
   - **GoD** (Games on Demand)
   - **.ISO**
   - **Extracted games** (select the `default.xex` file)

   > **Tip:** Extracted games are recommended. Just add the `default.xex` file.

2. Xenia Manager will attempt to parse the game ID and title, then fetch artwork (cover, icon, etc.).  
   - If the game is not found in the [database](https://github.com/xenia-manager/Database), you can search manually or use a default artwork (which can be changed later).
   - The game will then appear in your Game Library.

<details>
<summary>Demonstration: Adding a Game (click to expand)</summary>
<div align="center"><img src="./Screenshots/1. Adding games to Xenia Manager.gif" alt="Adding a game to Xenia Manager" /></div>
</details>

---

# Adding Folder filled with games

1. **Folder Structure:**  
   Ensure your game folders follow one of these supported structures:

   ```
   games folder/
     ├─ Game 1 (Extracted)/
     │    └─ default.xex
     ├─ Game 2 (ISO)/
     │    └─ game2.iso
     ├─ Game 3 (STFS)/
     │    └─ game3 (File)
     └─ Game 4 (GoD)/
          ├─ game4.data/
          └─ game4 (File)
   ```

<details>
<summary>Examples of Supported Game Folders (click to expand)</summary>

- **Extracted Game:**  
  <img src="./Screenshots/2. Demonstration of extracted game.png" alt="Extracted game" />

- **ISO Format:**  
  <img src="./Screenshots/3. Demonstration of game folder (ISO Format).png" alt="ISO format" />

- **STFS Format:**  
  <img src="./Screenshots/4. Demonstration of downloadable game folder (STFS Format).png" alt="STFS format" />

- **GoD Format:**  
  <img src="./Screenshots/5. Demonstration of game folder (GoD Format).png" alt="GoD format" />

</details>

2. In **Xenia Manager**, click the **"Folder"** button.  
   Select the folder containing your games and wait for Xenia Manager to scan it.  
   All detected games will appear in your Game Library.

---

# Installing Game Patches

1. Right-click the game in Xenia Manager and select **Patches**.

2. Choose one of the following:
   - **Install Patches:**  
     If you have a patch file (`.toml`), select it in the file dialog.
   - **Download Patches:**  
     Browse and select a patch from the [Xenia Canary Game Patches repository](https://github.com/xenia-canary/game-patches/tree/main/patches) that matches your game version.

<details>
<summary>Demonstration: Installing a Game Patch (click to expand)</summary>
<div align="center"><img src="./Screenshots/6. Installing game patches.gif" alt="Installing a game patch"/></div>
</details>

---

# Enabling or Disabling Game Patches

1. Right-click the game’s box art, select **Patches**, then **Configure Patches**.

2. In the new window, you’ll see all installed patches for the game.  
   - Hover over a patch name to see its description (if available).
   - Enable or disable patches as needed.

3. Click the **Exit** button (top right) to save your changes.

<details>
<summary>Demonstration: Enabling/Disabling Patches (click to expand)</summary>
<div align="center"><img src="./Screenshots/7. Managing game patches.gif" alt="Enabling/disabling game patches"/></div>
</details>

---

# Uninstalling Game Patches

1. Right-click the game’s box art, select **Patches**, then **Remove Patches**.

---

# Importing Save Files

> **Note:** The save file must be a `.zip` archive following this structure (used by [Xenia Canary's game saves repository](https://github.com/xenia-canary/game-saves)):

```
[TitleID]/
  ├─ 00000001/
  │    └─ [Save Content]
  └─ Headers (Optional)/
       └─ 00000001/
            └─ [Header files]
```

1. Right-click the game’s box art, select **Content** > **View Installed Content**.

2. In the new window, ensure the left ComboBox is set to **Saved Game**.

3. Select your Xenia profile by **XUID**.

4. Click **Import** and select your `.zip` save file.

<details>
<summary>Demonstration: Importing Save Files (click to expand)</summary>
<div align="center"><img src="./Screenshots/8. Importing save files.gif" alt="Importing save files"/></div>
</details>

# Exporting Save Files

1. Right-click the game’s box art, select **Content** > **View Installed Content**.

2. Ensure the left ComboBox is set to **Saved Game**.

3. Select the profile to export from and click **Export**.

> **Note:** The exported save will be placed on your Desktop, named:  
> `[DateTime] - [Game Title] Save File.zip`  
> The exported structure matches the import format.

---