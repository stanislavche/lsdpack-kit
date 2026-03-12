# LSDPACK-KIT Setup Guide — Building a ROM with Your Own Images

---

## 1. WHAT THIS PROJECT DOES

LSDPACK-KIT takes your songs made in LSDJ, combines them with images you provide (song covers, a menu screen, and a splash screen), and packages everything into a single Game Boy ROM file (`.gb`). When you run the ROM on real hardware or in an emulator, you first see the splash screen, then a menu showing the song covers, and you can select a song to play.

---

## 2. REQUIREMENTS

### 2.1 Required Tools

| Tool | Purpose | Where to get it |
|------|---------|-----------------|
| **WSL** (Windows Subsystem for Linux) or Linux/macOS | A unix-like environment is required; the Makefile does not work natively in cmd/PowerShell | https://learn.microsoft.com/en-us/windows/wsl/install |
| **RGBDS 0.5.1+** | Game Boy assembler/linker toolchain | https://rgbds.gbdev.io/install |
| **make** | Build system | `sudo apt install make` (WSL/Linux) |
| **Python 3** | Asset compression scripts (pb16, pb8) | `sudo apt install python3` |
| **CMake 3.18+** | Builds lsdpack on first run | `sudo apt install cmake` |
| **C++ compiler (g++)** | Builds lsdpack on first run | `sudo apt install g++` |
| **Git** | Cloning the repository with submodules | `sudo apt install git` |

### 2.2 Install Everything at Once (Debian/Ubuntu/WSL)

```bash
sudo apt update && sudo apt install -y make python3 cmake g++ git
```

Then install RGBDS. If it is available in your package manager:

```bash
sudo apt install rgbds
```

If not, install it manually from the latest GitHub release:

```bash
wget https://github.com/gbdev/rgbds/releases/latest/download/rgbds-linux-x86_64.tar.gz
tar -xzf rgbds-linux-x86_64.tar.gz
sudo mv rgbasm rgblink rgbfix rgbgfx /usr/local/bin/
```

---

## 3. GETTING THE SOURCE CODE

### 3.1 Cloning from Scratch

```bash
git clone --recursive https://github.com/<author>/lsdpack-kit.git
cd lsdpack-kit
```

The `--recursive` flag is required — it downloads the following submodules:
- `src/include/hardware.inc/`
- `src/include/rgbds-structs/`
- `src/tools/lsdpack/`

### 3.2 If You Already Cloned Without `--recursive`

```bash
git submodule update --init
```

### 3.3 Verify Submodules Are Not Empty

```bash
ls src/include/hardware.inc/
ls src/include/rgbds-structs/
ls src/tools/lsdpack/
```

If any of these directories are empty, run `git submodule update --init` again.

---

## 4. PREPARING YOUR FILES

All resources go into the **`src/res/`** folder.

### 4.1 LSDJ ROM and Save File

- Place your LSDJ ROM in `src/res/`, e.g. `src/res/lsdj.gb`
- Place your LSDJ save file (containing your songs) at `src/res/lsdj.sav`

> Songs are extracted automatically from the `.sav` file at build time using lsdpack.

### 4.2 Image Requirements

All images must be **PNG** files.

| Image | Size | Description |
|-------|------|-------------|
| **Song covers** (`song1.png`, `song2.png`, …) | 160×144 px | One file per song |
| **Menu** (`menu.png`) | 160×144 px | Song selection screen |
| **Splash screen** (`splash.png`) | 160×144 px | Shown at startup |
| **Cursor** (`cursor.png`) | 8 px wide, height a multiple of 16 px | Menu cursor sprite |

**Color requirements:**
- Best: **indexed color PNG** with at most 4 colors (Game Boy uses 2 bits per pixel — 4 shades)
- Also works: regular RGB PNG — RGBGFX will convert automatically; lighter colors map to lower indices
- Cursor: exactly **3 colors** + transparency (color index 0 is treated as transparent)

**Recommended workflow for preparing images:**
- Open the image in Aseprite, GIMP, or Photoshop
- Convert to **Indexed** mode with 4 colors (grayscale shades: white, light gray, dark gray, black)
- Export as PNG

### 4.3 Converting Images in GIMP (Step by Step)

1. Open your image in GIMP
2. `Image → Scale Image` → set to 160×144 pixels
3. `Image → Mode → Indexed` → 4 colors, no dithering
4. `File → Export As` → save as `.png`

---

## 5. CONFIGURATION

### 5.1 `kit_config.inc` — Assembler Settings

Open `kit_config.inc` in a text editor and adjust the following:

```asm
; Comma-separated list of cover image names (from src/res/, without .png extension)
; The number of entries also determines how many songs will be included
def SONG_COVER_LIST equs "song1, song2, song3, song4"

; Splash screen shown at startup
def SPLASH_IMAGE equs "splash"   ; → src/res/splash.png

; Menu background image
def MENU_IMAGE equs "menu"       ; → src/res/menu.png

; Cursor positions for each song on the menu screen (in pixels)
def MENU_SONG_X_POSITIONS equs "9, 9, 9,  96"
def MENU_SONG_Y_POSITIONS equs "57, 79, 102, 120"

; Cursor sprite image
def CURSOR_IMAGE equs "cursor"   ; → src/res/cursor.png
def CURSOR_IMAGE_WIDTH = 16
def CURSOR_IMAGE_HEIGHT = 16

; The cursor's "target point" — the part of the sprite that aligns to the song position
; Can be negative or outside the sprite bounds
def CURSOR_TARGET_X = 16
def CURSOR_TARGET_Y = 7

; Sprite palette: 0 = white, 3 = black
def SPRITE_PALETTE_INDEX_1 = 0
def SPRITE_PALETTE_INDEX_2 = 3
def SPRITE_PALETTE_INDEX_3 = 3
```

> **Important:** the number of entries in `SONG_COVER_LIST` must exactly match the number of songs in your `.sav` file.

### 5.2 `kit_config.mk` — Build Settings

```makefile
# ROM title shown in emulators (up to 11 ASCII characters)
TITLE := LSDPACK

# Output file name (result will be bin/lsdpack.gb)
ROMNAME := lsdpack
ROMEXT  := gb

# Path to your LSDJ ROM file
LSDJ_ROMS := src/res/lsdj.gb
```

---

## 6. BUILDING THE ROM

### 6.1 First Build

```bash
cd /path/to/lsdpack-kit
make
```

On the first run, CMake will compile `lsdpack` from source — this may take a minute or two.

### 6.2 Subsequent Builds

```bash
make
```

### 6.3 Clean Rebuild from Scratch

```bash
make rebuild
```

### 6.4 Clean Temporary Files

```bash
make clean
```

Removes `bin/`, `obj/`, `dep/`, and the generated `res/` folder. Your source assets in `src/res/` are **not** touched.

### 6.5 Full Clean (Including Compiled lsdpack)

```bash
make full-clean
```

---

## 7. BUILD OUTPUT

The finished ROM is located at:

```
bin/lsdpack.gb
```

Additional files are also generated:
- `bin/lsdpack.sym` — symbol table (useful for debugging)
- `bin/lsdpack.map` — memory map

---

## 8. TESTING

### 8.1 In an Emulator

Recommended emulators:
- **[bgb](https://bgb.bircd.org/)** (Windows) — highly accurate, great for development, includes a debugger
- **[Emulicious](https://emulicious.net/)** (Java, cross-platform)
- **[SameBoy](https://sameboy.github.io/)** (macOS / Windows / Linux)

Simply open `bin/lsdpack.gb` in any of them.

### 8.2 On Real Hardware

Flash the ROM to a cartridge using:
- **[GB Operator](https://www.epilogue.co/product/gb-operator)** by Epilogue
- **[GBxCart RW](https://www.gbxcart.com/)** — supports various flash cartridges
- **Flash cartridge** (EverDrive GB, EverDrive GB X5, BennVenn, etc.) — copy `lsdpack.gb` to the SD card

---

## 9. TROUBLESHOOTING

| Error / Symptom | Likely Cause | Fix |
|-----------------|-------------|-----|
| `hardware.inc/hardware.inc not found` | Submodules not initialized | Run `git submodule update --init` |
| `rgbasm: command not found` | RGBDS not installed or not in PATH | Install RGBDS; check `echo $PATH` |
| `cmake: command not found` | CMake not installed | `sudo apt install cmake` |
| `python3: command not found` | Python 3 not installed | `sudo apt install python3` |
| PNG conversion error | Wrong image format | Make sure it is a valid PNG; check dimensions and color mode |
| Wrong number of songs | `SONG_COVER_LIST` entry count doesn't match `.sav` | Sync the cover list with the number of songs in your LSDJ save |
| `make clean` doesn't help | Stale dependency files | Delete the `dep/` folder manually, then run `make` |
| Wrong colors on screen | PNG is not indexed or has more than 4 colors | Convert to 4-color indexed PNG in GIMP or Aseprite |

---

## 10. PROJECT STRUCTURE

```
lsdpack-kit/
├── Makefile              — build system (do not edit)
├── kit_config.mk         — ← EDIT: ROM title, LSDJ ROM path, output filename
├── kit_config.inc        — ← EDIT: covers, menu, cursor image names and positions
├── code_config.mk        — low-level compiler settings (usually no need to touch)
├── src/
│   ├── res/              — ← PUT YOUR FILES HERE
│   │   ├── lsdj.gb       — your LSDJ ROM (add this yourself)
│   │   ├── lsdj.sav      — your LSDJ save file with songs
│   │   ├── song1.png     — cover image for song 1
│   │   ├── song2.png     — cover image for song 2
│   │   ├── song3.png     — cover image for song 3
│   │   ├── song4.png     — cover image for song 4
│   │   ├── menu.png      — menu background image
│   │   ├── splash.png    — startup splash screen
│   │   └── cursor.png    — menu cursor sprite
│   ├── tools/
│   │   ├── pb16.py       — PackBits16 compression script
│   │   ├── pb8.py        — PackBits8 compression script
│   │   └── lsdpack/      — lsdpack source (git submodule)
│   └── include/
│       ├── hardware.inc/ — Game Boy hardware constants (git submodule)
│       └── rgbds-structs/— RGBDS struct library (git submodule)
└── bin/
    └── lsdpack.gb        — ← YOUR FINISHED ROM (created after running make)
```

---

## 11. QUICK-START CHECKLIST

- [ ] Installed: WSL/Linux, make, python3, cmake, g++, RGBDS
- [ ] Repository cloned with `--recursive` (or `git submodule update --init` run afterwards)
- [ ] LSDJ ROM placed at `src/res/lsdj.gb`
- [ ] LSDJ save file with songs placed at `src/res/lsdj.sav`
- [ ] Cover PNG images (160×144) placed as `src/res/song1.png`, `song2.png`, etc.
- [ ] Menu background PNG (160×144) placed at `src/res/menu.png`
- [ ] Splash screen PNG (160×144) placed at `src/res/splash.png`
- [ ] Cursor PNG (8 px wide, height a multiple of 16) placed at `src/res/cursor.png`
- [ ] `kit_config.inc` updated with cover filenames and cursor positions
- [ ] `kit_config.mk` updated with ROM title and LSDJ ROM path
- [ ] `make` run from the project root
- [ ] Finished ROM collected from `bin/lsdpack.gb`

