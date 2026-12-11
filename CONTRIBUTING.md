# Contributing to BrailleZephyr-NG

Thank you for considering a contribution!  This fork welcomes bug reports,
fixes, documentation, accessibility improvements, and new features.  All
contributors are expected to follow the
[Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Report bugs** — open a GitHub issue with the steps to reproduce, what
  you expected, and what happened.  Include your OS, desktop environment,
  and how you run the program (installer, AppImage, or jar) plus the Java
  version if you run from a jar.
- **Improve documentation** — the user guide, build reference, and this
  file are all markdown under `docs/`; PRs fixing or expanding them are as
  valuable as code.
- **Fix or extend code** — see the development setup below.
- **Suggest features** — open an issue describing the use case before
  writing large changes, so we can agree on the approach.

## Development setup

1. Install a **Java 25+ JDK** (Temurin is recommended — see
   [BUILDING.md](docs/BUILDING.md#prerequisites) for all options).
2. Clone your fork and build:

   ```sh
   git clone https://github.com/<you>/BrailleZephyr-NG.git
   cd BrailleZephyr-NG
   ./gradlew build       # Linux/macOS
   .\gradlew.bat build   # Windows
   ```

3. Run the app from source while developing:

   ```sh
   ./gradlew run
   ```

Gradle is not installed manually — the wrapper downloads it.  There is no
IDE requirement; the project is a plain Gradle build, so any editor or IDE
(IntelliJ, VS Code, Eclipse) that understands Gradle works.

## Making changes

1. Create a branch from `main`:

   ```sh
   git checkout -b fix/short-description
   ```

2. Follow the [Code Style Guide](docs/CODE_STYLE.md).  Notably: 4-space
   indentation, well-formed javadoc (doclint is enforced by CI), and a
   bullet in `changes.md` describing what changed.
3. Verify your change:

   ```sh
   ./gradlew build javadoc
   ./gradlew run        # if it is a UI change, exercise the affected views/menus
   ```

4. Commit with a short imperative message, e.g.
   `Fix rewrap offset when cursor is inside a word`, and push to your fork.
5. Open a pull request against `main` describing what changed and why.
   CI runs the Linux, Windows, and macOS builds plus javadoc on every PR —
   it must be green before merge.

## Pull request guidelines

- Keep PRs focused: one bug fix or one feature per PR.
- If the PR changes user-visible behaviour or build behaviour, update
  `docs/USER_GUIDE.md` / `docs/BUILDING.md` and `changes.md` in the same
  PR.
- New source files must carry the Apache 2.0 licence header (copy the one
  at the top of any existing file).
- Do not commit build outputs (`build/`), IDE files, or dependency jars.

## Reporting security issues

Please do **not** open public issues for security vulnerabilities.  Follow
the process in [SECURITY.md](SECURITY.md).

## Licensing

By contributing, you agree that your contributions are licensed under the
Apache License 2.0, matching the rest of the project.  BrailleZephyr-NG is
a fork of the American Printing House for the Blind's BrailleZephyr; we are
grateful for their original work.
