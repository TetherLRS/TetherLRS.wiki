# Release Checklist

For maintainers. Work goes to the `dev` branch, whose pushes run the same tests and builds as `main`; a release is
a `v*` tag on `main`.

## Version

- Firmware: `VERSION` and `VERSIONONLYSTR` in `firmware/src/common/common_conf.h`. `VERSION` is
  major * 10000 + minor * 100 + patch; a patch of 51 to 63 is release candidate 1 to 13 (10051 is v1.0-RC1). On
  `dev` the string carries `-dev` (`v2.0-dev`), which the tool accepts. `SETUPLAYOUT` changes only with the stored
  settings' layout: 2.0 is 20001, and a mismatch starts the radio from its defaults.
- Tool: the version in `tool/package.json`, `tool/src-tauri/tauri.conf.json` and `tool/src-tauri/Cargo.toml` (and
  their lock files), as semver (`1.0.0-rc.1`).

## Documentation, every time

Before every release, a patch included, all of it is read again against what changed since the last one. A version is not
ready until the documentation matches the code it ships:

- `README.md`: hardware counts, tested boards, features, status line. The one people see is on `main`: a release from
  another branch, as v1.0.x, is merged into `main` too.
- This wiki: every page, the [[Parameters]] and [[Supported Hardware]] above all, and the version on [[Home]].
- `SECURITY.md`: which versions get corrections.
- `firmware/README.md` and `tool/README.md`.
- The release notes.

## Before the tag

1. `python firmware/tools/upstream.py` (what is new at mLRS and ExpressLRS) and the alerts of the Security tab: looked at.
2. `dev` CI green: tests, every ESP build, every STM32 image, the generated files up to date.
3. Hardware tried on the bench where the change touches it, and listed in [[Supported Hardware]].
4. `main` brought to `dev` and pushed; its CI green.

## The tag

`git tag -a vX.Y[-RCn]` on `main` and push it. The tag's run builds everything again, then makes the GitHub release
(ESP `.bin` and `-full.bin`, STM32 `.hex` and `.elrs`, `manifest.json`), the site with the web app and the release's
firmware (which the tool reads), and the desktop apps for Windows, macOS and Linux.

A release candidate is tagged on `dev`, and becomes a pre-release: the latest release stays the one the repository shows,
and the web app at its usual address stays on it. The candidate has a web app of its own under `rc/`, and its desktop app
takes the firmware from there. When its release is out, `rc/` goes. A tag on another branch, as v1.0.x from
`release-1.0`, builds the site without `rc/`; to put it back:
`gh workflow run tetherlrs-release-extras.yml --ref dev -f tag=v2.0-RC1 -f systems='[]'`.
