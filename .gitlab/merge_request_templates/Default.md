## What changes

<!-- Before / after, in words a user would recognise. -->

## How it was checked

<!-- Tick what you ran and paste the last lines of output. Leave unticked what you did not run. -->

- [ ] `./bin/build` finishes without compiler warnings (platform and Qt version: )
- [ ] `./bin/test` (platform: )
- [ ] `bin\build.bat` and `bin\test.bat` on Windows
- [ ] `./android/run-tests.sh` (if `android/` changed)
- [ ] `./android/build-apk.sh` and a run on a phone (if `android/` changed; phone and Android version: )
- [ ] Tried on a real display or with a real phone (what was done: )

## Checklist

- [ ] New or changed UI strings have English text in `translations/steady_en.ts`, and Android strings exist in both `values/` and `values-en/`
- [ ] Wire-format changes are backwards compatible and `docs/PROTOCOL.md` is updated
- [ ] `CHANGELOG.md` has an entry under *Unreleased* for anything a user would notice
- [ ] No personal IP addresses, TLS keys or keystores in the diff
- [ ] I agree that this contribution is licensed under AGPL-3.0-or-later (see `CONTRIBUTING.md`)
