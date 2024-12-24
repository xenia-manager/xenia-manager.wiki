# Table of Contents

- [Adding games to Xenia Manager](#adding-games-to-xenia-manager)
- [Installing DLCs/Title Updates](#installing-dlcstitle-updates)
- [Installing Game Patches](#installing-game-patches)
- [Enabling/Disabling Game Patches](#enablingdisabling-game-patches)
- [Uninstalling Game Patches](#uninstalling-game-patches)
- [Importing Save Files](#importing-save-files)
- [Exporting Save Files](#exporting-save-files)

# Adding games to Xenia Manager

1. In Xenia Manager, press the "+" button. This will open FileDialog where you select the game that you want to add. You can select multiple files if they are in the same directory. Depending on the game, the game can be in a GoD format, .ISO format or already extracted game where the user selects the .xex file (usually named "default.xex"). My recommendation is to have the game extracted and just add the .xex file.

2. After adding the game, Xenia Manager will launch the game through the selected version of Xenia and try to parse game ID and it's title. Afterwards it will open a new window where user will need to select it's game from multiple sources of games (Default being "Xbox Marketplace"). This is necessary to download the right box art for the game. If the game doesn't show up, select a different source. If the game title isn't found, Xenia Manager will ask you if you want to search for the game yourself or add the game using "default" artwork which you can later change.

3. Once you select the game from the "Select Game" window, after waiting for a bit, the game will be added to Xenia Manager. This step is optional and can be skipped by having the option `Automatic Game Detection and Selection` option enabled (Can be found in Xenia Manager Settings).

<details><summary>Demonstration of adding a game to Xenia Manager (click to expand)</summary>
<div align="center"><img src="./Screenshots/1 - Adding games to Xenia Manager.gif" alt="Demonstration of adding a game to Xenia Manager" /></div></details>

# Installing DLCs/Title Updates

1. Identify what the Game `titleid` is. This can be done by Right Clicking on game's box art and clicking on the option `Game Details`. This will open new window showing game's `titleid` and `mediaid`. 

<details><summary>Example Image of looking up the Game Title ID (click to expand)</summary>
<div align="center"><img src="./Screenshots/2 - Looking up game&apos;s TitleId and MediaId.gif" alt="Game Title ID" /></div></details>

2. Locate your DLC/Title Update that you want to install.

<details><summary>Example Image of a DLC file (click to expand)</summary>
<div align="center"><img src="./Screenshots/2 - Example of downloadable content.png" alt="Example Image of a DLC file"/></div></details>

<details><summary>Example Image of a Title Update file (click to expand)</summary>
<div align="center"><img src="./Screenshots/2 - Example of title update.png" alt="Example Image of a Title Update file"/></div></details>

3. In Xenia Manager, right-click on the box art of the game for which you want to install DLC or a Title Update. Select `Content` from the context menu and then in the submenu click on `Install DLC/Updates`. This will open a new window. To install locally stored `DLCs/Title Updates`, click on the "Explorer" icon that is located next to the "Confirm" button. This will open file dialog where you can choose the DLC or Title Update files you wish to install. You can select multiple files if they are located in the same directory. After you selected all of the files you want to install, press "Open".

4. As you start adding DLCs and Title Updates, they will show in the list in the `Install Content` window. If you want to remove any, just select them and press the "Remove" button. Once you are happy with everything, click on `Confirm` button and let Xenia Manager install content for you.

**NOTE**: It is **HIGHLY RECOMMENDED** that you install only 1 title update as multiple can have negative effects.

<details><summary>Example for installing DLCs (click to expand)</summary>
<div align="center"><img src="./Screenshots/3 - Example of installing Title Update.gif" alt="Example for installing DLCs"/></div></details>

# Installing Game Patches

1. In Xenia Manager, right-click on the box art of the game. Select `Patches` from the context menu.

2. A sub context menu will show and you have 2 options:

    - If you have the patch file locally, press `Install Patches` and file dialog will appear, and this is where you need to select your patch file (".toml" file). 

    - If you don't have the patch file locally, press `Download Patches` and a new window will appear with a list of all of the supported patch files from [Xenia Canary's Game Patches repository](https://github.com/xenia-canary/game-patches/tree/main/patches). Select the one that fits your game version.

<details><summary>Demonstration of installing a game patch file (click to expand)</summary>
<div align="center"><img src="./Screenshots/4 - Installing game patches.gif" alt="Demonstration of installing a game patch"/></div></details>

# Enabling/Disabling Game Patches

1. In Xenia Manager, right-click on the box art of the game. Select `Patches` from the context menu and then click on `Manage Patches`.

2. A new window will appear, showing all of the patches that are in the installed Game Patches .toml file. You can hover over the patch name to read it's description (if it has it) and you can enable or disable it.

3. Pressing the "Exit" button ("X" in the top right corner) will save all of the changes done to the patch file.

<details><summary>Demonstration of enabling/disabling game patches (click to expand)</summary>
<div align="center"><img src="./Screenshots/5 - Managing game patches.gif" alt="Demonstration of enabling/disabling game patches"/></div></details>

# Uninstalling Game Patches

1. In Xenia Manager, right-click on the box art of the game. Select `Patches` from the context menu and then click on the `Remove Patches` option in the sub context menu.

# Importing Save Files

**NOTE:** The save file must be in a .zip file and it must follow this structure  (This is the structure used by [Xenia Canary's game saves repository](https://github.com/xenia-canary/game-saves))

- `[TitleID]`
    - `00000001`
        - `[Save Content]`
    - `Headers (Optional)`
        - `00000001`
            - `[Header files]`

1. In Xenia Manager, right-click on the box art of the game. Select `Content` from the context menu and then `View Installed Content`. This will open a new window.

2. Make sure that in the ComboBox left of the button `Open Folder` it says `Saved Game`. It will show 2 more buttons on the bottom of the window.

3. Choose your Xenia profile based on it's `XUID`.

4. Click on the `Import` button. This will open file dialog.

5. In the file dialog select the .zip file that contains the save file and press "Open".

<details><summary>Demonstration of importing save files (click to expand)</summary>
<div align="center"><img src="./Screenshots/6 - Importing save files.gif" alt="Demonstration of uninstalling game patches file"/></div></details>

# Exporting Save Files

1. In Xenia Manager, right-click on the box art of the game. Select `Content` from the context menu and then `View Installed Content`. This will open a new window.

2. Make sure that in the ComboBox left of the button `Open Folder` it says `Saved Game`. It will show 2 more buttons on the bottom of the window.

3. Choose what profile you want to export the save from and press on the `Export` button.

**NOTE:** This will export the save file onto the Desktop with a name like this: `[DateTime] - [Game Title] Save File.zip`. Exporting follows the folder structure that was already defined in the importing section.