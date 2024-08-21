# Table of Contents

- [Adding games to Xenia Manager](#adding-games-to-xenia-manager)
- [Installing DLCs/Title Updates](#installing-dlcstitle-updates)
- [Installing Game Patches](#installing-game-patches)
- [Enabling/Disabling Game Patches](#enablingdisabling-game-patches)
- [Uninstalling Game Patches](#uninstalling-game-patches)
- [Importing Save Files](#importing-save-files)
- [Exporting Save Files](#exporting-save-files)

# Adding games to Xenia Manager

1. In Xenia Manager, press the "Add Game" button. This will open FileDialog where you select the game that you want to add. You can select multiple files if they are in the same directory. Depending on the game, the game can be in a GoD format, .ISO format or already extracted game where the user selects the .xex file (usually named "default.xex"). My recommendation is to have the game extracted and just add the .xex file.

2. After adding the game, Xenia Manager will launch the game through the selected version of Xenia and try to parse game ID and it's title. Afterwards it will open a new window where user will need to select it's game from multiple sources of games (Default being "Xbox Marketplace"). This is necessary to download the right box art for the game. If the game doesn't show up, select a different source. If the game title isn't found, it will say "Not Found". You can delete that text and type in your own game name.

3. Once you select the game from the "Select Game" window, after waiting for a bit, the game will be added to Xenia Manager.

<details><summary>Demonstration of adding a game to Xenia Manager (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/6ea3b1a9-29e3-4f66-b347-c67983c42aa6" alt="Demonstration of adding a game to Xenia Manager" /></div></details>

# Installing DLCs/Title Updates

1. Identify what the Game Title ID is. This can be done by hovering over the box art of the game

<details><summary>Example Image of looking up the Game Title ID (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/5c7797bc-b0c5-4d6d-8f2d-d8b4f8a0ebdb" alt="Game Title ID" /></div></details>

2. Locate your DLC/Title Update that you want to install.

<details><summary>Example Image of a DLC file (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/b63b1a34-5ff7-4327-bdc8-83b9795800bf" alt="Example Image of a DLC file"/></div></details>

<details><summary>Example Image of a Title Update file (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/cc5fb601-fe87-4f3f-bb3c-f787506bbee7" alt="Example Image of a Title Update file"/></div></details>

3. In Xenia Manager, right-click on the box art of the game for which you want to install DLC or a Title Update. Select "Install Content" from the context menu. This will open a new window. You can install your locally available DLCs or Title Updates or you can let Xenia Manager try to find Title Updates online (Thanks to [XboxUnity](http://xboxunity.net/)). 

- If you want to install DLCs/Title Updates that you have locally stored, click on the "Explorer" icon that is located next to the "Confirm" button. This will open file dialog where you can choose the DLC or Title Update files you wish to install. You can select multiple files if they are located in the same directory. After you selected all of the files you want to install, press "Open".

- If you want to let Xenia Manager look for Title Updates, click on the icon "Cloud" icon (Located next to the "Explorer" icon). This will check for Title Updates on [XboxUnity](http://xboxunity.net/) and if it finds any updates will open a window similar to the window for selecting game patches where you can select different versions that are supported by your game version. You can click on the update for Xenia Manager to download it and put it in the install queue.

4. As you start adding DLCs and Title Updates, they will show in the list in the "Install Content" window. If you want to remove any, just select them and press the "Remove" button. Once you are happy with everything, click on "Confirm" button and let Xenia Manager install content for you.

**NOTE**: It is **HIGHLY RECOMMENDED** that you install only 1 title update as multiple can have negative effects.

<details><summary>Example for installing DLCs (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/f5925b7d-33a1-4347-8947-78bbde665d6d" alt="Example for installing DLCs"/></div></details>

<details><summary>Example for installing a Title Update via online source (XboxUnity) (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/030d1957-1b5e-43ca-bd3a-b2294dfa1dc6" alt="Example for installing a Title Update"/></div></details>

# Installing Game Patches

1. In Xenia Manager, right-click on the box art of the game. Select "Add Game Patch" from the context menu.

2. A MessageBox will pop asking you if you have the patch locally downloaded. 

- If you have the patch file locally, press "Yes" and file dialog will appear, and this is where you need to select your patch file (".toml" file). 

- If you don't have the patch file locally, press "No" and a new window will appear with a list of all of the supported patch files from [Xenia Canary's Game Patches repository](https://github.com/xenia-canary/game-patches/tree/main/patches). Select the one that fits your game version.

<details><summary>Demonstration of installing a game patch file (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/64a0fe8c-ece9-4823-9071-bd6a8be9e53c" alt="Demonstration of installing a game patch"/></div></details>

# Enabling/Disabling Game Patches

1. In Xenia Manager, right-click on the box art of the game. Select "Patch Settings" from the context menu.

2. A new window will appear, showing all of the patches that are in the installed Game Patches .toml file. You can hover over the patch name to read it's description (if it has it) and you can enable or disable it.

3. Pressing the "Exit" button ("X" in the top right corner) will save all of the changes done to the patch file.

<details><summary>Demonstration of enabling/disabling game patches (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/77b1767b-1e2d-4fe1-9af1-095393353c46" alt="Demonstration of enabling/disabling game patches"/></div></details>

# Uninstalling Game Patches

1. In Xenia Manager, right-click on the box art of the game. Select "Remove Game Patch" from the context menu to delete the game patch file.

<details><summary>Demonstration of uninstalling game patches file (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/eeabbc37-946a-4e66-955d-e5d6511cd8ad" alt="Demonstration of uninstalling game patches file"/></div></details>

# Importing Save Files

**NOTE:** The save file must be in a .zip file and it must follow this structure `[TitleID]\00000001\[Save Content]` (This is the structure used by [Xenia Canary's game saves repository](https://github.com/xenia-canary/game-saves))

1. In Xenia Manager, right-click on the box art of the game. Select "Show Installed Content" from the context menu. This will open a new window.

2. Make sure that in the ComboBox left of the button "Open Folder" it says "Saved Game". It will show 2 more buttons on the bottom of the window.

3. Click on the "Import" button. This will open file dialog.

4. In the file dialog select the .zip file that contains the save file and press "Open".

<details><summary>Demonstration of importing save files (click to expand)</summary>
<div align="center"><img src="https://github.com/user-attachments/assets/78fda62e-7de3-45e2-8087-d470ea9cccb8" alt="Demonstration of uninstalling game patches file"/></div></details>

# Exporting Save Files

1. In Xenia Manager, right-click on the box art of the game. Select "Show Installed Content" from the context menu. This will open a new window.

2. Make sure that in the ComboBox left of the button "Open Folder" it says "Saved Game". It will show 2 more buttons on the bottom of the window.

3. If you wish to only export 1 file from the "Saved Game" folder, then just select it and then click on the "Export" button, otherwise just click the "Export" button.

**NOTE:** This will export the save file onto the Desktop with a name like this: `[DateTime] - [Game Title] Save File.zip`. Exporting follows the folder structure that was already defined in the importing section.