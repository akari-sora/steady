# Security

## What Steady exposes

Steady is built for a phone and a computer on the same trusted network: a phone hotspot in a car, home Wi-Fi or a Tailscale network. While it runs, the desktop listens on:

| Port | Protocol | Purpose |
|---|---|---|
| `8766` | UDP | Motion samples, calibration and discovery |
| `8765` | HTTPS and WebSocket | Browser sender page, pairing, APK download. Off with `--no-https` or when `openssl` is missing. |

Both listen on every IPv4 interface. Steady never opens a firewall port itself, and it makes no outbound connections of its own.

## What it protects against, and what it does not

- **Source lock is not authentication.** It accepts samples only from the address that connected first, which stops accidents and casual interference on a shared network. UDP packets carry no signature, so someone on the same network who forges that address can still move the cues.
- **The worst a network attacker can do is move or hide the dots.** Samples are numbers that are range-checked and clamped; they are never executed, stored or forwarded. Every input has a size limit (see [docs/PROTOCOL.md](docs/PROTOCOL.md#limits)) and discovery answers are rate limited per address.
- **The HTTPS certificate is self-signed.** The desktop creates an RSA 2048 certificate for its own LAN and Tailscale addresses and keeps it, readable by your user only, in its cache directory. Browsers show a warning because no authority vouches for it. It keeps a passive listener from reading the stream; it does not prove to the phone which computer it is talking to.
- **UDP samples are not encrypted.** Anyone who can capture traffic on the network can read the acceleration values. Use Tailscale if that matters to you.
- **Pairing links change nothing silently.** The Android app shows every value a `steady://connect` link would change and waits for confirmation.
- **Local control is per user.** `steady-cli release` reaches the running receiver through a local socket in a directory only your user can open.

## Privacy

The phone sends acceleration and rotation readings to the address you chose and nowhere else. No location, no identifiers, no analytics. The desktop keeps your settings in a local file and stores no motion data.

## Good practice

- Run Steady on networks you trust. On public Wi-Fi, connect the phone and the computer through Tailscale or the phone's own hotspot.
- Open UDP `8766` in your firewall only for the network you use it on, not for every network.
- Quit Steady when you are done; the ports close with it.
- Never commit TLS keys (`*.pem`) or Android signing keystores (`*.jks`). `.gitignore` already excludes them.

## Reporting a vulnerability

Please report security problems privately: open an issue at <https://gitlab.com/aa22396584/steady/-/issues> and tick **"This issue is confidential"** before submitting, so only the maintainer can read it. Include the Steady version, the platform, and the steps to reproduce.

Fixes are made on the latest release. Please give the maintainer a reasonable time to ship a fix before publishing details.
