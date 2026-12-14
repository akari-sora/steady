# Steady wire protocol

This page describes everything the desktop receiver accepts, so that another app, a script or a microcontroller can drive the motion cues. It was written against `src/sensor_server.cpp` and `src/motion_engine.cpp` at v1.3.0; those files are the reference when this page and the code disagree.

- [Transports](#transports)
- [Sample formats](#sample-formats)
- [Commands](#commands)
- [Discovery](#discovery)
- [HTTPS and WebSocket endpoints](#https-and-websocket-endpoints)
- [Pairing link](#pairing-link)
- [Axes, units and what the receiver does with them](#axes-units-and-what-the-receiver-does-with-them)
- [Source lock](#source-lock)
- [Limits](#limits)
- [Try it](#try-it)

## Transports

| Transport | Default port | Used by | Notes |
|---|---|---|---|
| UDP | `8766` | Steady Sender (Android), HyperIMU, Sensor Logger, `steady-cli send`, your own code | One sample or command per datagram. IPv4. Change with `--udp-port`. |
| WebSocket over TLS | `8765` (`/ws`) | The browser sender page | One sample per text or binary frame. |
| HTTPS | `8765` (`POST /imu`) | Scripts that cannot open a UDP socket | One sample per request body. |

The HTTPS port uses a certificate the desktop generates for itself, so clients have to accept an untrusted certificate. HTTPS is off when `openssl` is not available or `--no-https` is given; UDP keeps working.

All three transports feed the same parser, so every format below works on each of them.

## Sample formats

### Direct JSON

```json
{"ax":0.12,"ay":-0.45,"az":0.01,"gz":-0.08,"grav":false,"src":"Steady Android"}
```

| Key | Type | Required | Meaning |
|---|---|---|---|
| `ax`, `ay`, `az` | number | `ax` (or `x`) must be a number | Acceleration in m/s². `x`, `y`, `z` are accepted as aliases. A missing `ay` or `az` counts as 0. |
| `gz` | number | no | Yaw rate in rad/s. Default 0. |
| `gx`, `gy` | number | no | Accepted and ignored. |
| `grav` | boolean | no | `true` when the acceleration includes gravity, `false` for linear acceleration. **Default `true`.** |
| `idle` | boolean | no | `true` marks a stationary keepalive, see below. |
| `src` | string | no | Label shown in the control panel. Cut to 32 characters; control and formatting characters become spaces. When empty the panel shows the transport. |

A JSON object that is neither a sample, a command nor a Sensor Logger payload is ignored.

### Stationary keepalive

The same JSON with `"idle":true` and real readings. The receiver keeps the connection alive and lets the cue settle, without updating its gravity estimate. Steady Sender sends one per second while the vehicle is still. A source that stays silent for 3.5 seconds is shown as disconnected.

### Sensor Logger JSON

```json
{"payload":[
  {"name":"linearAcceleration","values":{"x":0.1,"y":-0.4,"z":0.0}},
  {"name":"gyroscope","values":{"x":0.0,"y":0.0,"z":-0.08}}
]}
```

Entries named `linearAcceleration` (treated as `grav:false`), `accelerometer` or `accelerometerUncalibrated` (treated as `grav:true`) provide the acceleration; any entry whose name starts with `gyroscope` provides the yaw rate from its `z`. Names are matched without regard to case. When several acceleration entries are present, the last one wins. A payload without an acceleration entry is ignored.

### CSV (HyperIMU)

Comma-separated numbers, one sample per datagram:

| Fields | Layout |
|---|---|
| 3 | `ax,ay,az` |
| 4 | `timestamp,ax,ay,az` |
| 6 | `ax,ay,az,gx,gy,gz` |
| 7 | `timestamp,ax,ay,az,gx,gy,gz` |

CSV is always treated as acceleration including gravity. Any other field count is ignored.

## Commands

| Command | Payload | Effect |
|---|---|---|
| Calibrate | `{"cmd":"calibrate"}` | Takes the latest reading as the new resting point (the gravity estimate for `grav:true` sources, a zero offset otherwise) and recentres the cue. Use it after the phone is moved or remounted. Ignored from an address the [source lock](#source-lock) rejects. |
| Discover | `{"cmd":"discover"}` or the bare text `STEADY_DISCOVER` | See below. UDP only. |

## Discovery

Send the discover command to UDP port `8766`, either to the desktop's address or to the LAN broadcast address. The desktop answers the sender with:

```json
{"steady":true,"lan":"192.0.2.10","ts":"","udp":8766}
```

`lan` is the desktop's LAN address, `ts` its Tailscale address (empty when there is none) and `udp` the port to stream to.

- Discovery is answered from every address, even while samples are locked to one phone.
- Each requesting address gets at most 32 answers per second; the connected source is always answered. Steady Sender repeats the request about every 10 seconds while streaming, to notice that the desktop is still there.

## HTTPS and WebSocket endpoints

| Request | Response |
|---|---|
| `GET /ws` with a WebSocket upgrade | A WebSocket. Each text or binary frame is parsed like a UDP datagram. Client frames must be masked, as the WebSocket standard requires. Pings are answered. |
| `POST /imu` | The body is parsed like a UDP datagram. Replies `ok`. |
| `POST /calibrate` | Calibrates, unless the source lock rejects the requesting address. |
| `GET /steady-sender.apk` | The Android sender, when the desktop has one (`404` otherwise). |
| anything else | The browser sender page. |

The browser sender page reads the phone's motion sensors with the DeviceMotion API and streams them over `/ws` at up to about 25 samples per second. A browser only delivers sensor events while the page is in the foreground, which is why the Android app exists.

## Pairing link

The Android app registers the link `steady://connect`. Query parameters: `host` (address to stream to), `port` (UDP port), `lan` and `ts` (the two addresses to remember for switching between Wi-Fi and Tailscale). Example:

```
steady://connect?host=192.0.2.10&port=8766&lan=192.0.2.10
```

The app shows every value the link would change and applies nothing until the user confirms. The browser sender page carries this link, filled in with the desktop's addresses, so a phone that has the app can switch to it with one tap.

## Axes, units and what the receiver does with them

- **Units**: acceleration in m/s², rotation in rad/s.
- **Axes**: Android's device axes with the phone standing upright in portrait: `x` to the right (lateral), `y` up the screen (longitudinal), `z` out of the screen. Steady Sender has a landscape switch that remaps the axes before sending; a third-party sender has to do the same itself.
- **Used values**: `ax` plus the yaw rate drive the sideways cue, `ay` drives the forward and backward cue. `az` is only used to track gravity.
- **Clamping**: values that are not finite are dropped. Acceleration is clamped to ±50 m/s², yaw rate to ±20 rad/s.
- **Gravity**: for `grav:true` sources the receiver subtracts a slowly moving gravity estimate (time constant about 20 seconds), so sustained braking and cornering stay visible. After the phone is rotated or remounted, cues can be wrong for about a minute unless the source calibrates. Sources that send linear acceleration (`grav:false`) are not affected.
- **Rate**: the display animates at 40 Hz and smooths its input, so 10 to 25 samples per second is plenty. Steady Sender sends 12.5 per second while driving.

## Source lock

With the source lock on (the default) the receiver accepts samples and calibration only from the address that sent the first sample. `steady-cli release`, the Release button in the control panel or a restart of the desktop releases it; the released address is ignored for 10 seconds so another phone can take over.

The lock prevents accidents and casual interference on a shared network. It is not authentication: nothing in this protocol is signed or encrypted on UDP, and a forged source address defeats it. See [SECURITY.md](../SECURITY.md).

## Limits

| What | Limit |
|---|---|
| UDP datagram | 4 KiB, larger ones are dropped |
| HTTP request header | 8 KiB |
| HTTP request body | 16 KiB |
| WebSocket frame payload | 16 KiB |
| Concurrent HTTPS and WebSocket clients | 16 |
| Idle HTTP connection | closed after 30 seconds |
| Idle WebSocket | closed after 60 seconds |
| Discovery answers | 32 per second per requesting address |

## Try it

Nothing below needs a phone. Start a receiver in one terminal:

```bash
./build/steady-cli run --mode phone --no-https --no-qr
```

Send synthetic samples from another terminal with the bundled sender:

```bash
./build/steady-cli send --host 127.0.0.1 --hz 20 --duration 5
```

Or a single hand-written sample and a discovery request, with netcat:

```bash
printf '%s' '{"ax":1.5,"ay":0,"az":0,"gz":0,"grav":false,"src":"netcat"}' | nc -u -w1 127.0.0.1 8766
printf '%s' 'STEADY_DISCOVER' | nc -u -w1 127.0.0.1 8766
```

A minimal sender in Python:

```python
import json, socket, time

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
for _ in range(100):
    sample = {"ax": 1.2, "ay": 0.0, "az": 0.0, "gz": 0.0, "grav": False, "src": "example"}
    sock.sendto(json.dumps(sample).encode(), ("127.0.0.1", 8766))
    time.sleep(0.08)
```
