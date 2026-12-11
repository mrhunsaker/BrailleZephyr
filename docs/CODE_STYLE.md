# Code Style Guide

This guide describes the conventions used in BrailleZephyr-NG.  Following
it keeps reviews focused on behaviour instead of formatting, and keeps the
javadoc build (doclint is enabled in CI) green.

## Java

### Formatting

- **Indentation**: 4 spaces.  Never tabs.
- **Braces**: opening brace at the end of the line, closing brace on its own
  line (K&R).  Always use braces for `if`/`else`/`for`/`while` bodies,
  except for single short statements where the existing file uses the
  brace-less style.
- **Line length**: aim for 100 columns; hard-wrap long method signatures the
  way existing code does (continuation lines indented 4 spaces).
- **One statement per line.**
- **Blank lines**: one blank line between methods; use them sparingly inside
  method bodies to separate logical blocks.

### Naming

| Element | Convention | Example |
|---|---|---|
| Classes | PascalCase | `BZStyledText` |
| Methods / fields | lowerCamelCase | `getCharsPerLine`, `lineMarginFileName` |
| Constants | UPPER_SNAKE_CASE | `MAX_PAGE_LINES` |
| Packages | all lowercase | `org.aph.braillezephyr` |
| SWT widget fields | named after the widget type | `shell`, `bzStyledText` |

### Language level and APIs

- Target **Java 25** (`options.release = 25`); do not use APIs newer than
  that and do not add compiler flags beyond the build's defaults.
- Prefer modern APIs: `Files.newInputStream` over `new FileInputStream`,
  enhanced `switch`, text blocks where readable.
- Do not introduce new third-party dependencies without discussing it in an
  issue first — the only runtime dependency is SWT, deliberately, because it
  must bundle into the fat jars.

### Javadoc (enforced)

Doclint is enabled: **the build fails on malformed doc comments**.  The
comment style in this codebase is:

```java
/**
 * Returns the file name of the sound file used for the line margin bell.
 *
 * @return the current file name or <code>null</code> if none
 * @see #loadLineMarginFileName(String)
 */
```

- One-paragraph summaries do not need `<p>` wrappers.  If you do use
  `<p>...</p>`, it must not enclose `@param`, `@return`, `@throws`, or
  `@see` tags — doclint rejects `</p>` after block tags.
- Close every tag you open; `<code>null</code>` style is preferred over
  `{@code}` in existing comments, but either is acceptable as long as it is
  well formed.
- Every public method that throws a checked exception should document it.

### Comments in code

Explain *why*, not *what*.  If a comment restates the code, delete it.
Licence headers (Apache 2.0, as at the top of every source file) are
required on new files.

## Gradle build

- Keep `build.gradle` in the Groovy DSL — do not migrate to Kotlin DSL.
- Platform-specific jar tasks are generated from the single
  `[...].each { platform -> ... }` table; add new platforms there, not as
  hand-written task blocks.
- Versions live at the top of their usage site: `swtVersion`,
  plugin version in the `plugins` block, JNA in the `buildscript` block.
  Update all of them together when bumping SWT.
- Any task that shells out (like `appImage`) must check for its external
  tool and fail with an actionable message, and must be skipped
  (`onlyIf`) on platforms where it cannot run.

## Documentation

- User-facing behaviour changes belong in `docs/USER_GUIDE.md`; build and
  packaging changes in `docs/BUILDING.md`.
- Every change that alters behaviour, the build, or CI gets a bullet under
  a dated section in `changes.md`.
- Screenshots are welcome in the user guide; keep them under `docs/images/`.

## Git

- **Commit messages**: short imperative summary line ("Add SWT-OS manifest
  attributes to platform jars"), no trailing period, wrapped at ~72
  characters in the body.
- **Commits**: one logical change per commit; do not mix reformatting with
  behaviour changes.
- **Branches**: work on feature branches; PRs target `main`.
