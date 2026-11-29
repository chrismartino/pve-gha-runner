# Changelog

All notable changes are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## Upgrade notes

Each release lists what, if anything, you must do on an existing installation
under an **Upgrade** line, and marks incompatible changes **Breaking**. The
general procedure is in the README's
[Upgrading](README.md#upgrading) section.

## [Unreleased]

## [1.3.1] - 2026-11-29

**Upgrade:** update both scripts as described in the README. Running
containers need no changes.

### Fixed

- Runners recreated at the same moment could end up running but never
  registered. `pct start` sometimes failed with "unable to get PID for CT
  <id>" while the container came up anyway, and the create script aborted
  before installing the runner. The script now retries the start and waits
  until the container accepts commands and has an IPv4 address, replacing the
  fixed 10-second sleep. The idle container still counted toward
  `MAX_RUNNERS`; destroy any such leftovers with `pct destroy <id> --purge`.
- A transient GitHub error (such as a 504) while looking up the latest runner
  release ended the create script, leaving the pool a runner short. The
  lookup is now retried.

## [1.3.0] - 2026-11-10

**Upgrade:** update both scripts as described in the README. Running
containers need no changes; only containers created afterwards get the
deterministic MAC.

### Changed

- New runner containers get a deterministic MAC (`02:67` plus the container ID
  in hex) and their DHCP client uses it as the client identifier, so a
  recreated runner reuses its DHCP lease instead of leaving a new one behind
  for every job (#24). Running containers are unchanged. Set
  `PCT_STATIC_MAC=false` to keep random MACs.

### Fixed

- Concurrent runs of the create script could race (#19). Two runners
  recreated at the same time (for example two repos' pools) could pick the
  same container ID, and one `pct create` then failed with "CT <id> already
  exists", leaving that pool a runner short. Several runs for the same repo
  could also all pass the `MAX_RUNNERS` check and go over the cap. The create
  script now checks the cap, chooses the ID and creates the container under a
  host-wide lock (`/run/lock/gha-runner-create.lock`).

## [1.2.1] - 2026-10-19

**Upgrade:** update both scripts as described in the README. If a target's
`/etc/gha-runner/<slug>.conf` sets `MAX_RUNNERS` or `EXTRA_INSTALL_SCRIPT`,
manual runs of the create script now use those values too, so make sure the
`EXTRA_INSTALL_SCRIPT` path exists. Running containers need no changes.

### Fixed

- `create-pve-lxc-gha-runner.sh` now reads `MAX_RUNNERS` from the target's
  `/etc/gha-runner/<slug>.conf` (an exported `MAX_RUNNERS` still wins), so
  manual runs enforce the same per-repo cap as hookscript recreations
  (#14).
- `create-pve-lxc-gha-runner.sh` also reads `EXTRA_INSTALL_SCRIPT` from that
  config (an exported value still wins), so a container created by hand gets
  the same extra install script as the ones the hookscript recreates (#17).
- The release workflow attaches its assets to a release that already exists
  (for example one created from GitHub's "Draft a new release" page) instead
  of failing.

## [1.2.0] - 2026-10-11

**Upgrade:** no action needed for existing repo-level pools. Update both
scripts as described in the README. Org-level pools (`GITHUB_SCOPE=org`) are
opt-in.

### Added

- `GITHUB_SCOPE=org` / `GITHUB_ORG` for org-level runner pools (previously a
  manual edit of the script).
- GitHub Pages site, CI (shellcheck, shfmt, actionlint, zizmor, links),
  release workflow, and community files.
- A `VERSION` in the creation script and the hookscript. The creation script
  logs it and supports `--version`; the hookscript logs it on every post-stop
  and warns if the two scripts are on different versions.
- `.gitignore` for private keys (`*.pem`, `*.key`), `.env` files, and local configs.

### Changed

- The default location of the creation script is `/root/scripts/` rather than
  `/root/`; set `MAIN_SCRIPT_PATH` in the hookscript if yours is elsewhere.
- `OWNERREPO` and `GITHUB_ORG` are validated before use.
- The hookscript validates the repo slug from the container tag before
  sourcing its config.
- shellcheck findings fixed; scripts are executable in git.

## Earlier history

Versions 1.0.0 (the original scripts and hookscript fixes) and 1.1.0
(multi-repo ephemeral pools) predate this changelog; see their
[GitHub releases](https://github.com/chrismartino/pve-gha-runner/releases).
