<div align="center">

# TurboKart

**English** · [日本語](README.ja.md)

**Drift for mini-turbos. Throw items. Win.**

Turbo Kart: Overdrive Deluxe, a 3D arcade kart racer in a single HTML file. Race 8 karts across 3 circuits, drift for mini-turbos, throw items, and unlock drivers and parts in the garage.

A personal side project by he4dman. No account, no installation.
Open the file and play.

[![Version](https://img.shields.io/badge/version-v1.0--beta-blue)](https://github.com/he4dman/TurboKart/releases/tag/v1.0-beta)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/demo-GitHub%20Pages-orange)](https://he4dman.github.io/TurboKart/)

### [TRY IT ONLINE](https://he4dman.github.io/TurboKart/) &nbsp;·&nbsp; [DOWNLOAD THE RELEASE](https://github.com/he4dman/TurboKart/releases/latest)

![TurboKart](docs/screenshots/turbokart.png)

</div>

## Highlights

- **3 Circuits**: Sunshine Circuit, Starlight Rainbow Road, and Magma Fortress
- **Modes**: Grand Prix, VS Race, Battle Mode, Time Trials with ghost attack, and a peer-to-peer online lobby
- **Garage**: unlock drivers and parts as you race
- **Fully Offline Solo**: everything is embedded in the file, including Three.js and PeerJS

## What Is New

- **Renamed and moved:** this game retired from its old bundle and now lives
  in its own personal repository as TurboKart. The game itself is unchanged
  apart from the name and the update-check target, and saved data from the
  old version carries over in the same browser.

## Getting Started

### Option 1: Play Online

Open the [live demo](https://he4dman.github.io/TurboKart/) and play.

### Option 2: Download and Play Locally

Download `TurboKart.html` from the
[latest release](https://github.com/he4dman/TurboKart/releases/latest) and open
it in a modern browser. The file is self-contained and works offline for
solo and local play.

## How It Works and Privacy

Online rooms are peer to peer, using PeerJS signaling to connect browsers
directly. There is no game server and no account. Share the room code with
the people you want to play with.

- **Internet is required for online rooms**, for the signaling connection.
  Solo and local play work fully offline.
- **Your IP address is visible to the other players** in your room, as with
  any direct peer-to-peer connection. Share codes only with people you trust.
- **The host browser runs the room.** If the host leaves, the room ends.

Nothing is uploaded anywhere. Saved data stays in your browser on your device.

## Known Limitations

- The title screen still shows v1.0-beta
- Two-device online play has not been verified on real hardware yet
- Saved progress lives in the browser. Clearing site data deletes it

## License

MIT. See [LICENSE](LICENSE). Embedded libraries keep their own licenses.
