# Troubleshooting

Find the symptom, then work down the list under it. The README has the full set-up steps; this page is for when they did not work.

- [The phone says "desktop not reachable"](#the-phone-says-desktop-not-reachable)
- [The phone connects but the dots do not move](#the-phone-connects-but-the-dots-do-not-move)
- [The dots move the wrong way or drift](#the-dots-move-the-wrong-way-or-drift)
- [The QR page will not open on the phone](#the-qr-page-will-not-open-on-the-phone)
- [The panel says "HTTPS off"](#the-panel-says-https-off)
- [A second phone cannot take over](#a-second-phone-cannot-take-over)
- [No dots on screen at all](#no-dots-on-screen-at-all)
- [The phone stops streaming by itself](#the-phone-stops-streaming-by-itself)
- [Build and test problems](#build-and-test-problems)
- [Check the receiver without a phone](#check-the-receiver-without-a-phone)
- [Where Steady keeps its files](#where-steady-keeps-its-files)

## The phone says "desktop not reachable"

The phone's probes on UDP `8766` get no answer.

1. **Is Steady running on the desktop?** Closing the control panel keeps it running; **Quit** does not.
2. **Same network?** Phone and desktop have to be on the same Wi-Fi or hotspot, or both on Tailscale. Guest networks and some public or office Wi-Fi block devices from talking to each other ("client isolation"); a phone hotspot or Tailscale avoids that.
3. **Firewall.** This is the usual cause. Steady never adds firewall rules. See the firewall note under *Pair Your Phone* in the [README](../README.md#3-pair-your-phone) for `ufw`, Windows and macOS.
4. **Right address?** Auto-discovery uses broadcast, which does not cross subnets or Tailscale. Over Tailscale, type the desktop's Tailscale address in the app.
5. **Custom port?** If the desktop was started with `--udp-port`, the phone needs the same port.

From any other computer on the network, `steady-cli discover` tells you whether the desktop answers at all.

## The phone connects but the dots do not move

- The desktop has to be in **Phone IMU** mode. It switches to it when the first sample arrives; check the control panel.
- With **auto-hide** on, the dots fade about three seconds after motion stops, and a phone lying still sends only a keepalive. Move the phone to see the dots.
- With the source lock on, samples from any address other than the locked one are ignored. The panel shows the locked address. See [A second phone cannot take over](#a-second-phone-cannot-take-over).
- Raise **sensitivity** and **opacity** in the panel if the dots are there but hard to see.

## The dots move the wrong way or drift

- Mount the phone the way the app describes, and tick the landscape option when it lies on its side: top of the phone to the left, charging port to the right.
- Tap **Calibrate** (in the app, its notification or the control panel) after you move or remount the phone.
- A source that sends acceleration including gravity (HyperIMU, Sensor Logger's `accelerometer`, the browser page on phones without linear acceleration) needs about a minute to settle after the phone is rotated, unless you calibrate. Steady Sender on a phone with a linear-acceleration sensor does not have this delay.

## The QR page will not open on the phone

- The page is served over HTTPS on TCP `8765` with a certificate the desktop made for itself. The browser shows a warning; choose *Advanced* → *Proceed*. This is expected.
- If the page does not load at all, the firewall is blocking TCP `8765`, or HTTPS is off (next section).
- You do not need the page: install the APK another way (`adb install build/steady-sender.apk`, LocalSend, a release download) and use auto-discovery in the app.

## The panel says "HTTPS off"

UDP streaming and discovery still work; only the QR page, the browser sender and the APK download are unavailable. The status line in the control panel (and `steady-cli run` on stderr) gives the reason:

| Message | Cause | Fix |
|---|---|---|
| `openssl executable unavailable` | No `openssl` on `PATH` | Install OpenSSL, or point `STEADY_OPENSSL` at the executable |
| `cannot bind :8765` | Another program uses the port, often a second Steady or `steady-cli` | Stop it, or start with `--https-port <port>` |
| `Qt TLS backend unavailable` | The Qt build has no TLS plugin | Install your distribution's Qt TLS backend, or build with a Qt kit that has one |
| `openssl certificate generation failed` | `openssl` ran and failed | Run `openssl version` to check it works; delete `tls.pem` from the cache directory and restart |

## A second phone cannot take over

The receiver locks to the first phone that sends a sample. Click **Release** in the panel or run `steady-cli release` (add `--port` if you changed the UDP port); the released phone is then ignored for about ten seconds so the other one can connect. To accept several phones, clear the source lock in the panel or start with `--no-source-lock`.

## No dots on screen at all

- **Linux, Wayland**: the overlay is placed with the layer-shell protocol, which Hyprland, Sway, KDE Plasma and other wlroots or KWin based compositors provide. GNOME's compositor does not implement that protocol, and Steady has not been tested there.
- **Linux, X11**: transparency needs a running compositor. A build made with `CONFIG+=no_layershell` works on X11 only.
- **All platforms**: the strips follow the primary screen. Check which screen your system calls primary.
- Start with `STEADY_OVERLAY_DIAGNOSTICS=1 ./build/steady` to print the platform, the geometry of each strip and, on Windows, the window styles. Include that output in a bug report.

## The phone stops streaming by itself

This is the battery saver doing its job:

- After five minutes without an answer from the desktop, the sender stops and says so in a notification.
- After twenty minutes without motion, it stops as well.
- Some phones stop background apps aggressively. Allow Steady Sender to ignore battery optimisation when the app asks, and keep its notification enabled.

## Build and test problems

- **`qmake: command not found`**: Qt 6's qmake is called `qmake6` on most Linux distributions; the scripts look for both. Install the Qt base development package.
- **Qt older than 6.10**: not supported. With Qt 6.4 the build stops with errors in `src/theme.cpp`. Use Qt 6.10 or later.
- **`cannot find -lLayerShellQtInterface`**: install LayerShellQt's development package, or build for X11 only with `./bin/build CONFIG+=no_layershell`.
- **`lrelease` not found**: the build compiles the English translation with Qt's `lrelease`; install Qt's translation tools (`qt6-l10n-tools` on Debian and Ubuntu, part of `qt6-tools` on Arch).
- **Tests fail in a container or over `sudo`**: see the notes on the test suite in [DEVELOPMENT.md](DEVELOPMENT.md#known-test-environment-effects).
- **Windows, `QMAKE_MSC_VER isn't set`**: run the scripts from the normal console code page; see the Windows section of the README.

## Check the receiver without a phone

```bash
./build/steady-cli run --no-https --no-qr --json --udp-port 28766   # terminal 1
./build/steady-cli send --host 127.0.0.1 --port 28766 --preset mountain --duration 3   # terminal 2
```

Terminal 1 prints telemetry lines whose values change while terminal 2 is sending. If this works and the phone does not, the problem is between the phone and the desktop (network or firewall), not in Steady.

## Where Steady keeps its files

| What | Linux | macOS | Windows |
|---|---|---|---|
| Settings (`settings.ini`) | `~/.config/steady/` | `~/Library/Preferences/steady/` | `%LOCALAPPDATA%\steady\` |
| TLS certificate (`tls.pem`) | `~/.cache/steady/` | `~/Library/Caches/steady/` | `%LOCALAPPDATA%\steady\cache\` |
| Optional `steady-sender.apk` | `~/.local/share/steady/` | `~/Library/Application Support/steady/` | `%LOCALAPPDATA%\steady\` |

These are Qt's standard per-user locations and can differ when `XDG_*` variables are set. Deleting the settings file resets Steady to its defaults.
