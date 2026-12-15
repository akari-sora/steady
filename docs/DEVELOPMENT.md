# Development

How the source is laid out, how to build and test it on each platform, and how a release is put together. User-facing instructions are in the [README](../README.md); the network format is in [PROTOCOL.md](PROTOCOL.md).

The canonical repository is <https://gitlab.com/aa22396584/steady>. The GitHub repository is a read-only mirror, so merge requests and issues go to GitLab.

## Layout

| Path | What |
|---|---|
| `src/core.pri` | Sources shared by the GUI, the CLI and the tests (Qt Core + Network only) |
| `src/sensor_server.cpp` | UDP ingest and discovery, HTTPS/WSS server, pairing page, APK download, source lock |
| `src/motion_engine.cpp` | Gravity estimate, filtering, spring model, simulator presets, disconnect watchdog |
| `src/local_control.cpp` | Per-user local socket used by `steady --quit` and by a second launch to reopen the panel |
| `src/app_paths.cpp` | Where settings, the TLS certificate and the APK are looked up |
| `src/overlay_window.cpp`, `overlay_window_mac.mm` | The two click-through edge strips (LayerShellQt on Wayland, native styles elsewhere) |
| `src/Main.qml`, `src/theme.cpp` | Control panel and its colours |
| `src/main.cpp` | GUI entry point; `src/cli.cpp` is the `steady-cli` entry point |
| `steady.pro`, `steady-cli.pro` | qmake projects for the GUI and the CLI |
| `translations/steady_en.ts` | English catalogue; Traditional Chinese is the source language |
| `tests/test_steady.cpp` | Core and CLI tests (no display needed) |
| `tests/test_overlay.cpp` | Overlay window tests, run on Qt's `offscreen` platform |
| `android/` | The phone sender: plain Java, built with the SDK tools directly, no Gradle |
| `android/tests/` | Plain-JVM tests of the sender's decision logic |
| `bin/` | `build`, `test`, `package`, `install` (and `.bat` versions of the first three for Windows), `check-translations` |
| `pkgbuild/` | Arch package recipe, desktop entry, icon, macOS `Info.plist` |
| `packaging/` | Third-party notices and licence texts copied into release archives |
| `third_party/qrcodegen/` | Vendored QR encoder (MIT) |
| `version.txt` | The single version number read by qmake, the packaging scripts and the PKGBUILD |

## Build and test

### Linux

Steady needs Qt 6.10 or later, a C++17 compiler, `make`, the `openssl` executable for HTTPS, and `lrelease` (the build compiles and embeds the English translation, and stops with `lrelease: No such file or directory` without it).

Arch Linux:

```bash
sudo pacman -S --needed gcc make qt6-base qt6-declarative qt6-tools qt6-wayland layer-shell-qt openssl
```

Debian and Ubuntu (Ubuntu 26.04 is the first Ubuntu release with Qt 6.10). `qt6-l10n-tools` provides `lrelease`, and `g++` brings the ASan and UBSan runtimes the test suite uses:

```bash
sudo apt install g++ make qt6-base-dev qt6-declarative-dev qt6-l10n-tools qt6-wayland \
  liblayershellqtinterface-dev qml6-module-qtquick qml6-module-qtquick-controls \
  qml6-module-qtquick-layouts qml6-module-qtquick-window qml6-module-qtquick-templates \
  qml6-module-qtqml-workerscript openssl
```

This list was checked by building in a fresh Ubuntu 26.04 root (Qt 6.10.2, GCC 15) that had nothing else installed.

Then:

```bash
./bin/build                        # build/steady and build/steady-cli
./bin/build CONFIG+=no_layershell  # X11-only build without LayerShellQt
./bin/test                         # core + CLI tests, then overlay tests, under ASan and UBSan
```

`./bin/test` builds `steady-cli` first because the CLI tests run the real executable. It stops at the first failing suite, so the overlay tests only run when the core tests pass. To run the overlay suite by itself after a build:

```bash
QT_QPA_PLATFORM=offscreen ASAN_OPTIONS=detect_leaks=0 ./build/test-overlay/test_overlay
```

### macOS

```bash
brew install qtbase qtdeclarative qttools
./bin/build
./bin/test
```

`qttools` provides `lrelease`. When both Xcode and the Command Line Tools are installed, `bin/test` picks the newer Apple Clang for the sanitizer build.

### Windows

From an **x64 Native Tools Command Prompt for VS 2022**, with Qt 6 for MSVC 2022 (including Qt Declarative):

```bat
set "QTDIR=C:\Qt\6.10.3\msvc2022_64"
bin\build.bat
bin\test.bat
```

The Windows tests run without sanitizers. The scripts switch away from code page 65001 while qmake runs; see the README for why.

### Android sender

```bash
./android/run-tests.sh   # needs only a JDK
./android/build-apk.sh   # needs JDK 21+ and the Android SDK (platform 35, build-tools 35.0.0 or newer)
```

Decision logic lives in classes without `android.*` imports (`StreamTiming`, `StationaryDetector`, `DeepLinkRequest`, `SampleJson` and so on) so `run-tests.sh` can compile and run it on a plain JVM. `ImuService` and `MainActivity` hold the Android glue.

`build-apk.sh` signs with the keystore named by `STEADY_KEYSTORE` and `STEADY_KS_PASS`. Without them it creates a local keystore under `~/.local/share/steady/` with a default password that is in the script, which is fine for a phone on your desk and wrong for anything you publish. An APK signed with a different key cannot update an installed one, so a published build has to use the same key as the previous release.

## Known test environment effects

These were seen when the suite was run in a minimal Linux container. They are properties of the environment, not of the code under test.

- **No `XDG_RUNTIME_DIR`** (containers, cron, `sudo`, some CI runners): Qt prints `QStandardPaths: XDG_RUNTIME_DIR not set` on stderr, and the CLI tests compare stderr exactly. `bin/test` now creates a private runtime directory for the run when the variable is unset and removes it afterwards. If you start `build/test/test_steady` by hand in such an environment, set `XDG_RUNTIME_DIR` to an owner-only directory first.
- **Two slow-peer APK download tests** (`APK response streams bounded chunks instead of caching the whole file` and `APK graceful shutdown drains queued bytes for a slow peer`): each shrinks the client's receive buffer to 4 KiB and later enlarges it, then expects the rest of a multi-megabyte download within the test's time limit. On one sandboxed virtual machine (Firecracker, kernel 6.18) the TCP window stayed small after the buffer was enlarged, the transfer ran at roughly 43 KB/s, and both tests timed out, while an ordinary TLS client downloaded the same file from the same server in a few hundredths of a second. If these two fail for you and everything else passes, compare with a run on a normal desktop kernel before looking for a server bug.

## Continuous integration

The project has no CI configured. [ci/gitlab-ci.example.yml](ci/gitlab-ci.example.yml) is a starting point for GitLab: shell checks, the desktop build and tests in an Ubuntu 26.04 image, and the Android logic tests. Its commands were run by hand as described in the file's header; the file itself has never run on a GitLab runner.

## Checking the receiver without a phone

```bash
./build/steady-cli run --no-https --no-qr --json --udp-port 28766 --duration 6 &
./build/steady-cli send --host 127.0.0.1 --port 28766 --preset mountain --duration 2
./build/steady-cli discover --port 28766 --timeout 800
./build/steady-cli release --port 28766
```

[TROUBLESHOOTING.md](TROUBLESHOOTING.md) has the same idea with plain `nc` and Python senders.

## Translations

Every `qsTr()` / `tr()` string in the source is Traditional Chinese. `translations/steady_en.ts` holds the English text and is maintained by hand. qmake runs `lrelease` on it and embeds the result as `:/i18n/steady_en.qm`.

After adding or changing a string, add or update its `<message>` in the catalogue, then run `./bin/check-translations`. It lists every source string that has no entry and every entry still marked unfinished, and exits 1 if there are any; a complete catalogue prints `Found 74 source text(s) (0 new and 74 already existing)` (the count grows with the UI). The script hands `lupdate` a temporary copy, because `lupdate` rewrites the catalogue it is given (it drops the header comment and adds `<location>` lines). Android strings are in `android/res/values/` (Traditional Chinese) and `android/res/values-en/`.

## Conventions

- C++17, four-space indentation, no tabs. The desktop code builds without warnings on Linux, macOS and Windows; keep it that way.
- Commit messages follow Conventional Commits: `feat(i18n): …`, `fix(build): …`, `docs: …`, `test: …`, `chore(release): …`.
- Wire-format changes are compatibility changes: third-party sender apps and older Steady Sender builds talk to newer desktops. Update [PROTOCOL.md](PROTOCOL.md) in the same change.
- Anything that parses network input has a size limit and a test. Look at the existing limits in `sensor_server.cpp` before adding a path.
- Never commit personal IP addresses, TLS keys (`*.pem`) or signing keystores (`*.jks`); `.gitignore` already excludes the usual file names.

## Releasing

1. Update `version.txt`. Bump `android:versionCode` and `android:versionName` in `android/AndroidManifest.xml` when the APK changes.
2. Add the release to [CHANGELOG.md](../CHANGELOG.md).
3. Run `./bin/test`, `./bin/check-translations` and `./android/run-tests.sh` on Linux, and the build and test scripts on macOS and Windows.
4. Build the archives: `./bin/package` on Linux x86_64 and macOS arm64, `bin\package.bat` on Windows. Each writes the archive and `SHA256SUMS.txt` to `dist/`.
5. Build the APK with the release keystore (`STEADY_KEYSTORE`, `STEADY_KS_PASS`) and check `apksigner verify --print-certs` shows the same certificate as the previous release.
6. Tag `vX.Y.Z` and create the release on GitLab with the archives, the APK and the checksums.
