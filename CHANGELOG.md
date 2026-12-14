# Changelog

Notable changes to Steady, newest first. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/). Dates are the dates of the git tags. Downloads and the full notes for each release are at <https://gitlab.com/aa22396584/steady/-/releases>.

## [Unreleased]

### Added
- Documentation: wire protocol reference (`docs/PROTOCOL.md`), troubleshooting guide (`docs/TROUBLESHOOTING.md`), development guide (`docs/DEVELOPMENT.md`), security and privacy notes (`SECURITY.md`), this changelog, a Traditional Chinese README (`README.zh-TW.md`) and notes for coding agents (`AGENTS.md`).
- README: Debian and Ubuntu build dependencies, a privacy summary, and a note that Steady is a comfort aid and not a medical device.
- `bin/check-translations`: reports UI strings that are missing from the English catalogue or still unfinished, without modifying it.
- GitLab issue and merge request templates, an `.editorconfig`, and an example GitLab CI file (`docs/ci/gitlab-ci.example.yml`, not enabled).

### Fixed
- Build dependencies: `lrelease` is required since 1.3.0. The Arch package recipe now lists `qt6-tools` in `makedepends`, and the README lists `qt6-tools` (Arch) and `qttools` (Homebrew).
- `bin/test` gives the run a private `XDG_RUNTIME_DIR` when none is set, so the CLI tests no longer fail in containers, cron jobs and `sudo` shells because of a Qt warning on stderr.
- The Arch package recipe's `url` points at the canonical GitLab repository.

## [1.3.0] - 2026-11-27

### Added
- English translation of the desktop app. Traditional Chinese stays the source language; the English catalogue is compiled with Qt `lrelease` and embedded in the binary. The control panel has a language selector (follow system, Traditional Chinese, English), and the phone pairing page follows it.

### Fixed
- The HTTP header deadline is exact and survives a timer that fires early.
- Firewall guidance in the README, including the Windows steps.
- When the discovery reply table is full, finished rate-limit windows are dropped first, so live counters survive.

### Android
- `steady-sender-v1.3.0.apk` (versionCode 4), signed with the same key as 1.2.0, so it installs over it.

## [1.2.0] - 2026-11-26

### Added
- macOS and Windows support: transparent, click-through, always-on-top edge strips. Linux X11 uses the same generic path; the Wayland layer-shell overlay is unchanged.
- `steady-cli`, a program without GUI libraries for Linux, macOS and Windows: receive phone data or run the simulator, print pairing URLs and a terminal QR code, JSON telemetry, and the `discover`, `send` and `release` commands.
- QR codes are generated in-process; `qrencode` is no longer needed.
- Closing the control panel keeps the overlay running, and starting Steady again reopens the panel. New options `--no-panel` and `--quit`.
- Settings are saved between runs.

### Changed
- A fresh install starts in phone mode instead of the city simulation. Continuous simulation pauses after ten minutes without interaction.
- Motion input is locked to one phone while it is connected, with a manual release. This prevents accidents on a shared network; it is not authentication.
- For sources that send acceleration including gravity, sustained braking and cornering stay visible. After re-mounting such a phone, calibrate again.
- HTTPS is optional and starts in the background. Phone streaming over UDP works without `openssl`.

### Fixed
- The cue dots did not animate in 1.1.0: the overlay was painted once and never again. It now repaints while there is motion, only where the dots are, and stops completely when idle.
- A crash at exit while a phone or browser was still connected over TLS, and unbounded memory growth when a WebSocket peer flooded pings without reading.
- CSV input with a short timestamp was misread.
- An unknown simulator preset kept the timer running.
- A failed HTTPS or UDP start showed a dead URL and QR code with no message.

### Android
- versionCode 3, signed with the same key as 1.1.0.
- The sender stops sending when the desktop is gone: samples pause after three missed probes and the service stops after five minutes.
- While stationary it turns the gyroscope off and sends one keepalive per second; the first sample over the threshold is sent at once. It sends at 12.5 Hz while driving.
- Discovery and `steady://connect` links ask before changing the target; malformed links are rejected.

## [1.1.0] - 2026-11-25

First public release, for Linux Wayland (Hyprland).

- Click-through overlay with two edge strips on LayerShellQt, driven by a built-in driving simulator or by a phone.
- Android background sender (about 33 KB) with a foreground service, 25 Hz sampling while driving and a 1 Hz keepalive when stationary.
- Pairing over HTTPS/WSS on port 8765 with a QR code and an APK download, and a UDP receiver with LAN discovery on port 8766.

[Unreleased]: https://gitlab.com/aa22396584/steady/-/compare/v1.3.0...main
[1.3.0]: https://gitlab.com/aa22396584/steady/-/releases/v1.3.0
[1.2.0]: https://gitlab.com/aa22396584/steady/-/releases/v1.2.0
[1.1.0]: https://gitlab.com/aa22396584/steady/-/tags/v1.1.0
