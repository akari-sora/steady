# Notes for coding agents

Steady is a motion-sickness relief overlay: a Qt 6 desktop app (`steady`), a headless receiver (`steady-cli`) and a small native Android sender. Read [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md) for the layout and the build and test commands on each platform, and [docs/PROTOCOL.md](docs/PROTOCOL.md) before touching anything that parses or sends network data.

The canonical repository is <https://gitlab.com/aa22396584/steady>; GitHub is a read-only mirror.

## Checks before you call a change done

```bash
./bin/build               # GUI and CLI; must finish without compiler warnings
./bin/test                # core + CLI tests, then overlay tests (ASan + UBSan on Linux and macOS)
./bin/check-translations  # if any UI string changed; needs lupdate (same Qt package as lrelease)
./android/run-tests.sh    # if anything under android/ changed; needs only a JDK
bash -n bin/build bin/test bin/package bin/install bin/check-translations android/*.sh
```

- The build needs Qt 6.10 or later and `lrelease`. See the package lists in the development guide.
- `./bin/test` stops at the first failing suite. Two slow-peer APK download tests depend on kernel TCP behaviour and can time out in sandboxed machines; the development guide says how to recognise that.
- Building the APK (`./android/build-apk.sh`) needs the Android SDK and a signing key. Do not create, replace or commit a keystore, and do not accept SDK licences on the owner's behalf.
- Windows and macOS code paths cannot be checked from Linux. Say so in your report instead of assuming they pass.

## Rules that are easy to break

- **Source strings are Traditional Chinese.** Add the English text to `translations/steady_en.ts` (desktop) and keep `android/res/values/` and `android/res/values-en/` in step.
- **The wire format is a compatibility surface.** Third-party sender apps and older Steady Sender builds talk to newer desktops. Add fields; do not rename or repurpose them. Update `docs/PROTOCOL.md` in the same change.
- **Network input is hostile.** Every parser has a size limit, a rate limit or both, and a test. Keep the limits in `src/sensor_server.cpp` and add a test with any new path.
- **The source lock is not authentication.** Do not describe it as security in the UI or the docs.
- **Android decision logic stays free of `android.*` imports** so `android/tests/` can run it on a plain JVM. Put new logic in such a class and call it from `ImuService` or `MainActivity`.
- **Power use is a feature.** The desktop stops its timers when nothing moves, and the phone drops to one keepalive per second when stationary. Do not add polling.
- **No secrets or personal data in the repository:** no IP addresses of real machines, TLS keys, keystores or passwords. `.gitignore` covers the usual file names.
- **Version numbers** come from `version.txt` (desktop, packages) and `android/AndroidManifest.xml` (APK). Releases, tags and uploads are the owner's to make.

## Conventions

- C++17 and Java with four-space indentation. Shell scripts use `set -euo pipefail` and pass `shellcheck`.
- Commit messages follow Conventional Commits (`feat(i18n): …`, `fix(build): …`, `docs: …`, `test: …`).
- Report what you ran and what it showed. Anything not run is reported as not run.
