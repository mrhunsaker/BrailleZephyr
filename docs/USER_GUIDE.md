# BrailleZephyr User Guide

BrailleZephyr is a braille editor developed by the American Printing House
for the Blind.  It shows a braille view and an ASCII view of your document
side by side and keeps them in sync as you type.

- Installing: see [Getting the program](#getting-the-program) below
- Building from source: see [BUILDING.md](BUILDING.md) for the full reference

## Getting the program

Pre-built distributions are produced by the CI workflow for every run and
are attached to the workflow run as artifacts (download them from the
*Actions* tab of the repository, or see
[BUILDING.md → CI artifacts](BUILDING.md#continuous-integration-and-artifacts)):

| Distribution | Where | Launch with |
|---|---|---|
| Linux installer (deb/rpm) | `BrailleZephyr-linux` artifact or `./gradlew jpackage` | `braillezephyr`, or the GNOME application menu |
| Linux AppImage | `BrailleZephyr-appimage` artifact or `./gradlew appImage` | `./BrailleZephyr-x86_64.AppImage` |
| Windows installer | `BrailleZephyr-windows` artifact or `./gradlew jpackage` | Start menu shortcut |
| macOS app image | `BrailleZephyr-macosx` artifact or `./gradlew jpackage` | `BrailleZephyr.app` |
| Self-contained jars (all platforms) | `BrailleZephyr-jars` artifact or `./gradlew allJars` | `java -jar BrailleZephyr-1.0-<platform>.jar` |

The installers and the AppImage bundle their own Java runtime — no Java
installation is needed.  Running from a jar requires a Java 25 (or newer)
runtime on your machine.

### Installing on Linux

**RPM-based (Fedora, RHEL, Rocky, Alma):**

```sh
sudo dnf install ./build/dist/braillezephyr-1.0-1.x86_64.rpm
```

**Deb-based (Debian, Ubuntu, Mint):**

```sh
sudo apt install ./build/dist/braillezephyr_1.0-1_amd64.deb
```

The program installs under `/opt/braillezephyr/`.  It is **not** added to
your `PATH` automatically; launch it with the full command, add a symlink,
or use the application menu:

```sh
/opt/braillezephyr/bin/braillezephyr
sudo ln -s /opt/braillezephyr/bin/braillezephyr /usr/local/bin/braillezephyr
```

To remove: `sudo dnf remove braillezephyr` or
`sudo apt remove braillezephyr`.

### Installing the Linux AppImage

No installation is needed.  Download `BrailleZephyr-x86_64.AppImage`, mark
it executable, and run it:

```sh
chmod +x BrailleZephyr-x86_64.AppImage
./BrailleZephyr-x86_64.AppImage
```

If your system reports `dlopen(): error loading libfuse.so.2`, either
install libfuse2 or run the extracted copy:

```sh
./BrailleZephyr-x86_64.AppImage --appimage-extract
./squashfs-root/AppRun
```

To integrate it into your application menu, move it somewhere stable and
create a `.desktop` entry pointing at it.

### Installing on Windows

Run `BrailleZephyr-1.0.exe` / `.msi` from the artifact.  The installer
offers a directory chooser, a Start menu entry, and desktop/Start menu
shortcuts (you are asked whether you want them).  No Java installation is
required.

### Installing on macOS

Copy `BrailleZephyr.app` from the artifact anywhere (traditionally
`/Applications`) and double-click it.  The app is unsigned: on first launch
macOS may require a right-click → *Open*, or *System Settings → Privacy &
Security → Open Anyway*.

### Running from a jar

Build or download the jar for your platform and architecture:

```sh
java -jar BrailleZephyr-1.0-linux-x86_64.jar        # Linux x86_64
java -jar BrailleZephyr-1.0-macosx-aarch64.jar      # Apple Silicon
java -jar BrailleZephyr-1.0-win-x86_64.jar          # Windows x86_64
```

You can also pass a document to open on the command line:
`java -jar BrailleZephyr-1.0-linux-x86_64.jar mybook.brf`.

## Getting started

1. Launch BrailleZephyr (any method above).
2. Two views appear side by side: the **braille view** (left) and the
   **ASCII view** (right).  Typing in either updates the other.
3. Start typing, or open an existing file with *File → Open* (`Ctrl+O`).
4. Save with *File → Save* (`Ctrl+S`).  The first save asks for a file
   name; the extension chooses the format.

## Files

- **Braille Ready Format (`.brf`)** — plain braille text, opens and saves
- **BrailleZephyr (`.bzy`)** — the native format, preserves editor settings

Open with *File → Open* (or pass a file on the command line), save with
*File → Save*, and *File → Save As* to change the name or format.
Recently opened files are listed under *File → Open Recent*.

## Menus and shortcuts

On macOS the modifier key is ⌘ (Command) instead of Ctrl.

### File
- **New**
- **Open** — `Ctrl+O`
- **Open Recent**
- **Save** — `Ctrl+S`
- **Save As** — `Ctrl+Shift+O`
- **Quit** — `Ctrl+Q`
- **Load Line Margin Bell / Load Page Margin Bell / Load Line End Bell** —
  load custom bell sounds

### Edit
- **Cut** — `Ctrl+X`, **Copy** — `Ctrl+C`, **Paste** — `Ctrl+V`
- **Undo** — `Ctrl+Z`, **Redo** — `Ctrl+Shift+Z`

### View
- **Show/Hide Braille** — toggle the braille view
- **Show/Hide ASCII** — toggle the ASCII view
- **Braille Font / ASCII Font** — choose the font used for each view

### Format
- **Lines Per Page** — number of braille lines per page
- **Chars Per Line** — characters per braille line
- **Line Margin Bell / Page Margin Bell** — audible bell when the cursor
  crosses the line or page margin
- **Rewrap From Cursor** — `Ctrl+F` — rewrap the text from the cursor
  position

### Help
- **About** — version information
- **View Log** — open the application log

## Page layout and margin bells

The *Format* menu controls the braille page geometry:

- **Chars Per Line** sets the width of a braille line (default 40, the
  standard embosser width)
- **Lines Per Page** sets the page height (default 25)
- The **line margin bell** sounds when the cursor approaches the end of a
  line; the **page margin bell** when it approaches the bottom of a page;
  the **line end bell** at the exact end of line.  Each can be customised
  with *File → Load … Bell* (WAV files); the bundled defaults are from
  freesound.org (credits in the README)

## Building from source

See [BUILDING.md](BUILDING.md) for the complete build and packaging
reference — prerequisites, every Gradle task, jpackage and AppImage
packaging, CI artifacts, advanced options, and troubleshooting.
