# Security Policy

## Supported versions

Only the latest code on the `main` branch (and releases built from it) is
supported with security fixes.  Older forks, branches, and the original
upstream `aphtech/BrailleZephyr` are not covered by this policy.

## Reporting a vulnerability

**Do not open a public GitHub issue for security problems.**

Instead, use GitHub's private vulnerability reporting:

1. Go to the repository's **Security** tab.
2. Click **Report a vulnerability** (private advisory).
3. Describe the issue, how to reproduce it, and the impact.

If private reporting is unavailable for some reason, contact the
maintainer through a GitHub issue asking for a private channel — without
including the details publicly.

You can expect:

- **Acknowledgement** within 7 days.
- **An assessment** and, for accepted issues, a fix or mitigation timeline
  within 30 days.
- **Credit** in the release notes if you wish (say so in your report).

## Scope

In scope:

- The BrailleZephyr-NG application code (`src/main/java/org/aph/braillezephyr/`)
- The build and packaging pipeline (`build.gradle`, GitHub Actions
  workflows) where a flaw could inject or leak something into distributed
  artifacts
- The published GitHub Pages site content pipeline

Out of scope:

- Vulnerabilities in dependencies that are already tracked upstream (SWT,
  JDK) — though reports on how *this project's use* of them is unsafe are
  welcome
- Social engineering of users, or issues requiring physical access

## Handling of distributed artifacts

Installers, jars, and AppImages are produced by the repository's GitHub
Actions workflows from the code on `main`.  Only download artifacts from
the official repository's Actions tab or Releases; artifacts from forks or
third parties are unsigned.
