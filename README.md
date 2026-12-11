# BrailleZephyr-NG

BrailleZephyr-NG is a braille editor: a braille view and an ASCII view sit
side by side and stay in sync as you type.  It is a fork of the American
Printing House for the Blind's
[BrailleZephyr](https://github.com/aphtech/BrailleZephyr), modernised to
Gradle 9.9.4 and Java 25 with cross-platform packaging.

## Documentation

The documentation is published online at
[https://mrhunsaker.github.io/BrailleZephyr-NG/](https://mrhunsaker.github.io/BrailleZephyr-NG/)
and rebuilt automatically on every push to the main branch.

| Document | Contents |
|---|---|
| [User Guide](docs/USER_GUIDE.md) | Installing and using the program: every distribution type, file formats, menus, shortcuts |
| [Building and Packaging](docs/BUILDING.md) | Complete build reference: prerequisites, every Gradle task, jpackage and AppImage packaging, CI artifacts, advanced options, troubleshooting |
| [Code Style](docs/CODE_STYLE.md) | Formatting, naming, javadoc rules (doclint-enforced), Gradle and commit conventions |
| [Contributing](CONTRIBUTING.md) | How to report bugs and contribute code or documentation |
| [Security Policy](SECURITY.md) | Supported versions and how to report vulnerabilities privately |
| [Code of Conduct](CODE_OF_CONDUCT.md) | Community standards and enforcement |
| [Change log](changes.md) | What changed in this fork, in order |

## Licence

BrailleZephyr is licenced under the Apache 2.0 licence.  A copy of the licence is included with the software.  For details see the file LICENCE-2.0.txt.

The BrailleZephyr fonts are licenced under the SIL Open Font License 1.1.  A copy of the licence is included with the software.  For details see the file OFL.txt.


## Building (quick start)

Gradle does not need to be installed — the included wrapper downloads
Gradle 9.9.4 automatically.  You need a Java 25 (or newer) JDK.

To build and run from source:
```
./gradlew run
```

To build a jar file for a specific platform:
```
./gradlew linux64Jar
./gradlew linuxArm64Jar
./gradlew win64Jar
./gradlew winArm64Jar
./gradlew macxJar
./gradlew macArmJar
```

To build all jars for all supported platforms:
```
./gradlew allJars
```

To build a native installer for the platform you are running on using jpackage:
```
./gradlew jpackage
```
The resulting installer or application image is written to build/dist.  jpackage cannot cross-compile, so this only produces a distribution for the current operating system and architecture.  On Windows, WiX 7 (and v6) requires accepting its OSMF EULA first (`wix.exe eula accept wix7`).  The CI workflow builds the Linux, Windows, and macOS installers, the Linux AppImage, and all platform jars automatically.

On Linux you can also build an AppImage (requires appimagetool to be installed):
```
./gradlew appImage
```
The result is written to build/dist/BrailleZephyr-x86_64.AppImage.  This task is only performed on Linux.

The 32-bit x86 jar targets (linux32Jar and win32Jar) are no longer provided because Eclipse SWT dropped 32-bit support in recent releases.

**Full details** — prerequisites for each OS, what every task produces,
jpackage and AppImage options, CI artifacts, advanced Gradle usage, and a
troubleshooting table — are in [docs/BUILDING.md](docs/BUILDING.md).

Other tasks include:

To build BrailleZephyr:
```
./gradlew build
```

To clean the distribution:
```
./gradlew clean
```

To obtain a complete list of tasks available:
```
./gradlew tasks --all
```

## Miscellaneous

Margin bell:
http://www.freesound.org/people/ramsamba/sounds/318687/

End of Line bell:
https://www.freesound.org/people/Neotone/sounds/75338/

Page bell:
https://www.freesound.org/people/anbo/sounds/34456/
