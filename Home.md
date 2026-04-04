# Welcome to the Xenia Manager Wiki

[Xenia Manager](https://github.com/xenia-manager/xenia-manager) is a tool designed to make using the Xenia Emulator easier. It streamlines playing games, managing game patches, and adjusting Xenia settings through an intuitive interface.

_This project is not affiliated with the Xenia Team in any way._

---

## Features

### Game Library Management

- **Add Games** — Import individual games or scan entire directories for your Xbox 360 game collection.
- **Multiple Formats** — Supports `.iso` disc images,`.zar` compressed packages, extracted games (`default.xex`), and STFS packages.
- **Artwork** — Automatically fetches box art, icons, and background images for your games.
- **Organize** — Search, sort (by title, playtime, compatibility, Game ID, Media ID, or Xenia version), and switch between grid and list views.
- **Customize Grid View** — Toggle game titles, compatibility ratings and double-click launch via the **":"** menu > **Edit Grid View**.
- **Per-Game Xenia Versions** — Assign a specific Xenia build (Canary, Mousehook, Netplay, or Custom) to each game.
- **Playtime Tracking** — Track how long you've played each game.

### Xenia Emulator Management

- **One-Click Install** — Install Xenia Canary, Mousehook, and/or Netplay builds directly from the **Manage** page.
- **Auto-Updates** — Check for and download Xenia updates. Netplay supports a **Nightly Build** toggle for nightly releases.
- **Custom Xenia** — Point Xenia Manager to a custom Xenia installation via the Game Details editor.
- **Unified Content Folder** — Optionally share content (saves, profiles, DLC) across all Xenia versions using symbolic links (requires Administrator privileges).
- **Export Logs** — Gather logs from all installed Xenia versions for bug reporting.
- **Update SDL Database** — Keep the controller database current.

### Game Patches

- **Patch Database** — Browse and download patches from the [Xenia Canary Game Patches](https://github.com/xenia-canary/game-patches/tree/main/patches) and [Xenia Netplay Game Patches](https://github.com/AdrianCassar/Xenia-WebServices/tree/main/patches) repositories.
- **Local Installation** — Install your own `.patch.toml` files.
- **Configure Patches** — Enable or disable individual patches within a patch file.
- **Hash Verification** — Patches are verified against game file hashes for compatibility.
- **Export Patches** — Export configured patches as `.patch.toml` files.

### Xenia Configuration

- **Dynamic Settings Editor** — A visual structured editor that adapts to Xenia's config TOML.
- **Per-Game Configs** — Create and manage separate configuration files for individual games.
- **Optimized Settings** — Apply community-recommended settings per-game, or optimize all games at once from the **":"** menu.
- **Open In Editor** — Open raw TOML files in your system's default text editor.

### Xbox Profiles & Save Management

- **Profile Creation** — Create Xbox 360 profiles with custom gamertags from the **Manage** page.
- **Save Export/Import** — Export and import save files as `.zip` or `.xsave` archives via the Content Viewer.
- **Automatic Backups** — Optionally back up save files automatically when you exit a game (configured on the **Manage** page).
- **Content Viewer** — Browse installed content (saves, achievements, screenshots) per game and profile.
- **Quick Access** — Right-click a game to quickly open its **Screenshots** folder or **Save Backup** folder.

### Content Installation

- **DLC & Title Updates** — Install DLC and Title Updates content packages from the **Manage** page.

### Shortcut Creation

- **Desktop Shortcuts** — Create Windows shortcuts (`.lnk`) with game-specific icons.
- **Steam Integration** — Add games to your Steam library with box art as cover images and backgrounds as hero images.
- **Batch Export** — Export shortcuts for all games at once via the **":"** menu > **Export Shortcuts**.

### Mousehook Controls

- **Keyboard & Mouse Bindings** — Configure keyboard and mouse controls for the Mousehook fork via a dedicated bindings editor with input detection.

### Application Features

- **Themes** — Light and Dark mode (Settings > UI Settings).
- **Localization** — Multi-language support (English, Croatian) with automatic fallback.
- **Window Persistence** — Remembers your window size, position, and library view settings.
- **Loading Screen** — Dedicated loading screen with progress indication when launching games (can be toggled via **":"** > **Edit Grid View**).
- **Update Checks** — Automatic update checks for Xenia Manager on startup (configurable in Settings).
- **Compatibility Ratings** — Update ratings for your entire library via the **":"** menu > **Update Compatibility Ratings**.

---

## Supported Xenia Versions

| Version       | Description                                                                 |
| ------------- | --------------------------------------------------------------------------- |
| **Canary**    | Main development branch with the latest features and fixes.                 |
| **Mousehook** | Build with keyboard and mouse input support.                                |
| **Netplay**   | Build with multiplayer/netplay support. Supports nightly builds via toggle. |
| **Custom**    | Link your own Xenia executable location.                                    |

---

## Supported File Formats

| Format        | Extensions       | Purpose                                                          |
| ------------- | ---------------- | ---------------------------------------------------------------- |
| STFS Packages | `none`           | Xbox 360 content packages (DLC, TUs, saves)                      |
| XEX           | `.xex`           | Xbox 360 executable (for extracted games)                        |
| ISO           | `.iso`           | Disc image files                                                 |
| ZAR           | `.zar`           | Xenia archive (requires "Parse Game Details with Xenia" enabled) |
| Game Patches  | `.patch.toml`    | Game patch files                                                 |
| Save Export   | `.xsave`, `.zip` | Save game backup archives                                        |
| Profiles Export | `.xaccount`, `.zip` | Profile backup archives                                        |
| GPD           | `none`/`.gpd`    | Game Progress Data files                                         |
| Bindings      | `.ini`           | Mousehook keyboard/mouse bindings                                |
| Config        | `.config.toml`   | Xenia configuration files                                        |

---

## Compatibility Rating System

Xenia Manager displays compatibility ratings from the Xenia compatibility database:

| Rating         | Meaning                                           |
| -------------- | ------------------------------------------------- |
| **Unknown**    | No compatibility data available.                  |
| **Unplayable** | Game does not work at all.                        |
| **Loads**      | Game loads but does not reach gameplay.           |
| **Gameplay**   | Game reaches gameplay but has significant issues. |
| **Playable**   | Fully playable with minor issues.                 |

---

## Navigation Overview

Xenia Manager uses a main sidebar navigation with these pages:

| Page               | Purpose                                                                                                                                        |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Library**        | Your game library — add games, launch, manage patches, shortcuts, and content.                                                                 |
| **Manage**         | Emulator management — install/update/uninstall Xenia versions, manage profiles, install content, unified content folder, save backup settings. |
| **Xenia Settings** | Config editor for each installed Xenia version and per-game configs.                                                                           |
| **Settings**       | Application settings — language, theme, update checks, log level.                                                                              |

### Right-Click Context Menu (Library)

Right-clicking a game card reveals these submenus:

- **Content** — View Installed Content, Screenshots, Open Save Backup
- **Patches** — Download / Install Local / Add Additional / Configure / Export Patch / Remove
- **Create Shortcut** — Desktop / Steam
- **Edit Game** — Information / Settings / Mousehook Controls (Mousehook only)
- **Settings** — Opens the per-game config editor

### ":" Menu (Library)

The **":"** (More Vertical) button in the top-right of the Library page provides:

- **Edit Grid View** — Toggle Game Title, Compatibility Rating, Double Click Launch, Loading Screen
- **Export Shortcuts** — Batch-create shortcuts for all games
- **Update Compatibility Ratings** — Refresh ratings from the database
- **Optimize Game Settings** — Apply optimized settings to all games
- **Scan Directory** — Bulk-add games from a folder
- **Add Game** — Add individual game files

---

## System Requirements

- **OS:** Windows 10 or higher
- **Runtime:** [Microsoft .NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
- **Visual C++:** [Visual C++ Redistributable](https://www.techpowerup.com/download/visual-c-redistributable-runtime-package-all-in-one/)
- **Xenia:** System should meet [Xenia's recommended requirements](https://xenia.jp/) (good performance is not guaranteed)

---

## Quick Links

- [Quickstart Guide](https://github.com/xenia-manager/xenia-manager/wiki/Quickstart) — Get up and running in minutes.
- [FAQ](https://github.com/xenia-manager/xenia-manager/wiki/FAQ) — Common tasks and troubleshooting.
- [GitHub Repository](https://github.com/xenia-manager/xenia-manager) — Source code, releases, and issue tracker.
- [Contributing Guide](https://github.com/xenia-manager/xenia-manager/blob/main/CONTRIBUTING.md) — How to contribute to the project.
- [Translation Guide](https://github.com/xenia-manager/xenia-manager/blob/main/TRANSLATIONS.md) — How to help translate Xenia Manager.

---

## License

Xenia Manager is released under the [BSD 3-Clause License](https://github.com/xenia-manager/xenia-manager/blob/main/LICENSE).
