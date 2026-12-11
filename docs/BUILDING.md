# Building and Packaging BrailleZephyr-NG

This is the complete reference for building, packaging, and troubleshooting
BrailleZephyr-NG.  For installing and *using* the program, see the
[User Guide](USER_GUIDE.md).  Quick instructions are also in the
[README](../README.md).

## Table of contents

1. [Prerequisites](#prerequisites)
2. [Getting the source](#getting-the-source)
3. [Your first build](#your-first-build)
4. [Task reference](#task-reference)
5. [Where the outputs go](#where-the-outputs-go)
6. [Running the program](#running-the-program)
7. [Packaging with jpackage](#packaging-with-jpackage)
8. [Building the Linux AppImage](#building-the-linux-appimage)
9. [Continuous integration and artifacts](#continuous-integration-and-artifacts)
10. [Advanced Gradle usage](#advanced-gradle-usage)
11. [Troubleshooting](#troubleshooting)

## Prerequisites

### Java (required, all platforms)

A **Java 25 or newer JDK** is required to compile and to package.  Any of
these distributions work:

- [Eclipse Temurin](https://adoptium.net/) (recommended, used by CI)
- [Microsoft Build of OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/) (Windows)
- Any OpenJDK 25+ build from your distribution (`dnf install java-latest-openjdk-devel` on Fedora/RHEL)

Verify the compiler (not just the runtime) is 25 or newer:

```sh
javac --version     # must print javac 25.x.x or newer
```

Gradle itself does not need to be installed: the wrapper (`gradlew` /
`gradlew.bat`) downloads Gradle 9.9.4 automatically on first use.

### Platform extras

| Platform | Requirement |
|---|---|
| Linux | GTK 3 runtime libraries (already present on any desktop distribution) |
| Windows (installer only) | [WiX Toolset](https://wixtoolset.org/) — see the [WiX section](#windows-and-wix) |
| Linux (AppImage only) | [appimagetool](#installing-appimagetool) |
| macOS | Xcode command line tools are *not* required; unsigned app images build out of the box |

## Getting the source

```sh
git clone https://github.com/mrhunsaker/BrailleZephyr-NG.git
cd BrailleZephyr-NG
```

## Your first build

```sh
./gradlew build          # Linux/macOS
.\gradlew.bat build      # Windows
```

The first run downloads Gradle 9.9.4, the SWT 3.130.0 library for your
platform, and compiles the sources.  A successful build prints `BUILD
SUCCESSFUL`.  On a typical machine the first build takes 1–3 minutes;
subsequent builds are incremental and take seconds (the Gradle daemon stays
warm).

## Task reference

All commands use the wrapper: `./gradlew <task>` on Linux/macOS or
`.\gradlew.bat <task>` on Windows.  List every available task with
`./gradlew tasks --all`.

### Everyday tasks

| Task | What it does |
|---|---|
| `build` | Compiles, processes resources, and assembles everything, including the plain jar.  Runs any tests (the project currently has none). |
| `clean` | Deletes the entire `build/` directory. |
| `run` | Builds and launches BrailleZephyr from compiled classes — the fastest way to test a code change. |
| `javadoc` | Generates the API documentation into `build/docs/javadoc`.  Doclint is on, so malformed doc comments fail the build (this is deliberate; CI runs this task). |
| `check` | Alias for running all verification (currently just `build`'s checks). |

### Self-contained jars

Each task produces a **fat jar**: application classes plus the SWT library
for exactly one platform, with SWT's signature files stripped and the
`SWT-OS`/`SWT-Arch` manifest attributes set so SWT accepts the bundled
natives.  Run with `java -jar <file>` — no other dependencies needed.

| Task | Output jar |
|---|---|
| `linux64Jar` | `BrailleZephyr-1.0-linux-x86_64.jar` |
| `linuxArm64Jar` | `BrailleZephyr-1.0-linux-aarch64.jar` |
| `win64Jar` | `BrailleZephyr-1.0-win-x86_64.jar` |
| `winArm64Jar` | `BrailleZephyr-1.0-win-aarch64.jar` |
| `macxJar` | `BrailleZephyr-1.0-macosx-x86_64.jar` |
| `macArmJar` | `BrailleZephyr-1.0-macosx-aarch64.jar` |
| `allJars` | All six of the above at once |

The 32-bit x86 targets (`linux32Jar`, `win32Jar`) no longer exist because
Eclipse SWT dropped 32-bit artifacts from version 3.129 onward.

### Packaging intermediates

| Task | What it does |
|---|---|
| `copyDependencies` | Copies all runtime dependencies into `build/jpackage-app/` — the input directory jpackage packages. |
| `copyJar` | Copies the plain application jar into `build/jpackage-app/`. |
| `appImageJpackage` | Runs jpackage with `--type app-image`, producing the *unpacked* application directory `build/appimage/BrailleZephyr/` used as AppImage input.  Runs on any OS but is only useful on Linux. |

Both `jpackage` and `appImageJpackage` depend on `build`,
`copyDependencies`, and `copyJar`, so you never need to run the
intermediates by hand.

## Where the outputs go

| Path | Contents |
|---|---|
| `build/libs/` | The plain jar and all platform fat jars |
| `build/dist/` | Installers (`build/dist/BrailleZephyr-1.0.deb`, `.rpm`, `.msi`) and the AppImage (`build/dist/BrailleZephyr-x86_64.AppImage`) |
| `build/appimage/BrailleZephyr/` | Unpacked jpackage application image (AppImage input; includes its own bundled JRE under `lib/runtime`) |
| `build/docs/javadoc/` | Javadoc HTML |
| `build/jpackage-app/` | Staged jar + dependencies for jpackage |

## Running the program

```sh
./gradlew run
```

This compiles and launches straight from source — no jar or installer
involved.  It picks the correct SWT variant for your OS and architecture
automatically (via JNA platform detection in `build.gradle`).  On macOS the
required `-XstartOnFirstThread` JVM argument is added for you.

To pass the program a file or JVM arguments:

```sh
./gradlew run --args="document.brf"
./gradlew run --args='-Dbraillezephyr.version=test'
```

## Packaging with jpackage

```sh
./gradlew jpackage
```

[jpackage](https://docs.oracle.com/en/java/javase/25/docs/specs/man/jpackage.html)
bundles the application **with its own trimmed JRE** (only the
`java.desktop` module), so end users need no Java installed.  It cannot
cross-compile: on each OS it produces the native format for that OS only.

| Running on | Output |
|---|---|
| Linux | `build/dist/braillezephyr-1.0-1.x86_64.rpm` and/or `braillezephyr_1.0-1_amd64.deb` (whatever the OS supports) |
| Windows | `build/dist/BrailleZephyr-1.0.exe` / `.msi` (via WiX) |
| macOS | `build/dist/BrailleZephyr.app` — an unsigned app image, not a signed pkg |

Options already configured in `build.gradle` (in the `jpackage` task block):

- `--add-modules java.desktop` — minimal runtime, ~40–60 MB instead of ~300 MB
- `--main-class org.aph.braillezephyr.Main`, `--main-jar BrailleZephyr-1.0.jar`
- `--app-version 1.0`, `--vendor "American Printing House for the Blind"`
- `--verbose` — full jpackage output in the Gradle log (remove the line for quieter builds)
- Windows: `winDirChooser`, `winMenu`, `winShortcut`, `winShortcutPrompt` (directory picker, Start menu entry, shortcuts), `winConsole = false`
- macOS: `type = APP_IMAGE` (an unsigned `.app` bundle), `macPackageIdentifier = org.aph.BrailleZephyr`, `macSign = false`

### Customizing the package

To change installer behaviour, edit the `windows { ... }` / `mac { ... }`
blocks in `build.gradle`.  The plugin
([org.panteleyev.jpackageplugin](https://github.com/panteleyev/gradle-jpackage-plugin))
exposes every jpackage option as a property, e.g.:

```groovy
windows {
    winPerUserInstallation = true   // allow install without admin rights
    winUpgradeUuid = "..."          // stable upgrade code across releases
}
```

To customize resources jpackage would otherwise generate (icon, WiX project
files, license page), create a resource directory and point the task at it:

```groovy
resourceDir = "${projectDir}/jpackage-resources"
```

Files inside are used by name: `BrailleZephyr.ico` (Windows icon),
`main.wxs`, `LICENSE.txt`, and so on — see the jpackage manual for the full
list per bundler.

### Windows and WiX

`jpackage` on Windows drives **WiX** to build the MSI/EXE installer.  WiX 7
(and v6) refuses to run until its Open Source Maintenance Fee (OSMF) EULA is
accepted, which otherwise fails with `error WIX7015`.  Accept it once per
user (free for individuals and organizations under US$10,000 annual
revenue):

```powershell
wix.exe eula accept wix7
.\gradlew.bat jpackage
```

Alternatively install [WiX 3.14](https://github.com/wixtoolset/wix3/releases),
which has no EULA gate.  GitHub's Windows CI runners ship WiX 3.x, so CI is
unaffected either way.

## Building the Linux AppImage

```sh
./gradlew appImage
```

produces `build/dist/BrailleZephyr-x86_64.AppImage`.  The task stages an
`AppRun` launcher (0755), a `braillezephyr.desktop` file, and the 256×256
icon into the jpackage application image, then runs `appimagetool`.  It is
skipped (up-to-date, not an error) on non-Linux systems.

### Installing appimagetool

- **Debian/Ubuntu**: `sudo apt install appimagetool`
- **Fedora**: `sudo dnf install appimagetool`
- **RHEL/Rocky/Alma**: from EPEL, or use the AppImageKit release directly —
  this also works on systems without libfuse:

  ```sh
  curl -LO https://github.com/AppImage/AppImageKit/releases/download/continuous/appimagetool-x86_64.AppImage
  chmod +x appimagetool-x86_64.AppImage
  ./appimagetool-x86_64.AppImage --appimage-extract
  sudo mv squashfs-root /opt/appimagetool
  sudo ln -s /opt/appimagetool/AppRun /usr/local/bin/appimagetool
  ```

### Advanced options

- **Alternate appimagetool location** — if appimagetool is not on `PATH`
  (for example an extracted AppImage), pass its location:

  ```sh
  ./gradlew appImage -Dappimagetool=/path/to/appimagetool.AppImage
  ```

  Any executable that behaves like `appimagetool` (including an extracted
  `AppRun`) works.

- **Architecture** — the task fixes `ARCH=x86_64` and the output name
  accordingly; edit the `appImage` task in `build.gradle` for an aarch64
  build.

## Continuous integration and artifacts

Two workflows run on GitHub Actions:

- **Java CI with Gradle** (`.github/workflows/gradle.yml`) — on every PR and
  push to `main`: Linux (`jpackage allJars javadoc`, plus `appImage`),
  Windows (`jpackage`), macOS (`jpackage`).
- **Publish Docs to GitHub Pages** (`.github/workflows/docs.yml`) — rebuilds
  https://mrhunsaker.github.io/BrailleZephyr-NG/ on pushes to `main` that
  touch docs or Java sources.

Every CI run publishes downloadable artifacts (open the run on the *Actions*
tab, or with the `gh` CLI):

```sh
gh run download <run-id> -n BrailleZephyr-jars      # all platform fat jars
gh run download <run-id> -n BrailleZephyr-appimage  # Linux AppImage
gh run download <run-id> -n BrailleZephyr-linux     # deb/rpm
gh run download <run-id> -n BrailleZephyr-windows
gh run download <run-id> -n BrailleZephyr-macosx
```

## Advanced Gradle usage

- **See why a task failed**: `./gradlew jpackage --info` (most useful), or
  `--debug` / `--scan` for deeper output.  jpackage's own verbose log is
  always printed because the task sets `verbose = true`.
- **Fresh state**: `./gradlew clean jpackage` — jpackage and appImage delete
  their own destinations first, but `clean` clears everything including
  compiled classes.
- **Skip the daemon**: `./gradlew --no-daemon build` (CI does this
  implicitly; locally the daemon is faster).
- **Offline builds**: `./gradlew build --offline` once dependencies are
  cached.
- **Inspect dependencies**: `./gradlew dependencies` and
  `./gradlew dependencyInsight --dependency org.eclipse.swt`.
- **Refresh the wrapper**: `./gradlew wrapper --gradle-version 9.9.4`
  regenerates `gradlew`, `gradlew.bat`, and the wrapper jar after changing
  the version in `build.gradle`.
- **Publishing**: `./gradlew publishToMavenLocal` installs the plain jar to
  `~/.m2/repository` (`maven-publish` plugin is configured).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `error WIX7015: You must accept the Open Source Maintenance Fee (OSMF) EULA` on Windows | WiX 7 EULA gate.  Run `wix.exe eula accept wix7` once, then rebuild.  See [Windows and WiX](#windows-and-wix). |
| `appimagetool not found` when running `appImage` | Install appimagetool or pass `-Dappimagetool=/path/to/AppRun` — see [Installing appimagetool](#installing-appimagetool). |
| `AppRun should be packaged ... has mode 0744` from appimagetool | Newer appimagetool builds require 0755.  Fixed in the build (`Files.setPosixFilePermissions`); make sure you are on a recent `main`. |
| `dlopen(): error loading libfuse.so.2` when running an AppImage | Your system lacks libfuse2.  Either install it (`sudo apt install libfuse2`) or run with extraction: `./BrailleZephyr-x86_64.AppImage --appimage-extract && ./squashfs-root/AppRun`. |
| `java -jar` fails with `SecurityException: Invalid signature file digest` | You are running an old fat jar that kept SWT's signature files.  Rebuild — the jar tasks strip `META-INF/*.SF/DSA/RSA/EC`. |
| Fat jar fails with `Libraries for platform gtk cannot be loaded because of incompatible environment` | The jar's manifest must carry matching `SWT-OS`/`SWT-Arch` attributes (`linux`/`win32`/`macosx` × `x86_64`/`aarch64`).  Rebuild — current jar tasks set them. |
| Gradle warns `A restricted method in java.lang.System has been called` | Harmless JDK 25 native-access warning from Gradle's own native library.  Ignore, or silence with `GRADLE_OPTS="--enable-native-access=ALL-UNNAMED"`. |
| javadoc fails with `unexpected end tag` or similar | Doclint is enabled deliberately.  Fix the doc comment (or see [Code Style](CODE_STYLE.md) for the expected comment style). |
| `Unsupported OS` / `Unsupported architecture` from the build | Your platform is outside the six supported targets (linux/win32/macosx × x86_64/aarch64). |
| Windows Defender slows or blocks jpackage | jpackage builds in a temp directory; add an exclusion for `%TEMP%\jdk.jpackage*` or disable real-time scanning during the build. |
