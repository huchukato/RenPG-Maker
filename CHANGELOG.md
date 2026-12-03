# Changelog

## [0.2.1]

### Added

- Native packages for macOS (DMG), Windows (ZIP) and Linux (TAR.GZ) — no Python installation required.
- Automated releases via GitHub Actions.

## [0.2.0]

**Date:** July 18, 2026  
**Version:** 0.2.0

---

## Main New Features

- **Resolution-aware Ren'Py templates**: automatically selects the 720p or 1080p template based on the RPG Maker project resolution.
- **RPG Maker menu integration**: `title1Name`/`title2Name` from `System.json` are used for `gui/main_menu.png` and `gui/game_menu.png`; `titleBgm` becomes `config.main_menu_music`.
- **Cleaner generated scripts**: the transpiler no longer emits redundant `with fade` transitions.
- **Flattened single-option menus**: "Continue?" prompts with a single choice are removed.
- **Corrected audio paths**: sound effects and music references now match the Ren'Py channel layout.
- **Window icon**: the RenPG logo is used as the generated game's window icon.

## Fixes

- Improved Ren'Py script output reliability for picture and transition commands.

---

## [0.1.0]

**Date:** July 17, 2026  
**Version:** 0.1.0

---

## Main New Features

- **Ren'Py splash screen**: the generated game shows `img/splash.png` before the main menu, only once per session, with a dissolve transition and a 2.5 second pause.
- **Revamped GUI**: colors from the logo palette, enlarged 64×64 logo in the top-left, and a high-resolution window icon.
- **Highlighted Convert button**: the main "Convert and Build" button is visually highlighted with the logo's orange color.
- **Source release builder**: `build/build.sh` packages the project source files into `dist/RenPGMaker-v0.1.0.zip`.
- **Cross-platform self-contained bundles**:
  - macOS: `build/build_mac_app.sh` creates `dist/RenPGMaker.app`
  - Linux: `build/build_linux.sh` creates `dist/RenPGMaker-linux/`
  - Windows: `build\build_windows.bat` creates `dist\RenPGMaker-windows\`
  All bundles include `.venv`, sources and resources, ready to run or distribute.
- **Native Apple Silicon support**: the app and bundled Ren'Py SDK run natively on M1/M2/M3 (`arm64`) and on Intel.

## Fixes

- Fixed macOS `.app` bundle opening issue: the wrapper now uses the internal virtual environment instead of looking for external files, avoiding `Operation not permitted` errors related to TCC and removable volumes.

## Installation and Usage

```bash
./start.sh                # launch GUI from terminal
./build/build.sh          # create source release zip
./build/build_mac_app.sh  # create RenPGMaker.app on macOS
./build/build_linux.sh    # create RenPGMaker-linux bundle
```

```bat
build\build_windows.bat   # create RenPGMaker-windows bundle
```

For more details see `README.md` / `README_IT.md`.

## Credits

- Based on [rpgm2renpy](https://github.com/selectivepaperclip/rpgm2renpy) by **selectivepaperclip**.
