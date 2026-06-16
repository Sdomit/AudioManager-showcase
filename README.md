<div align="center">

<img src="docs/assets/hero.svg" alt="AudioManager" width="100%">

<br>

![Platform](https://img.shields.io/badge/Windows-10%20%2F%2011-0E1116?style=flat-square&logo=windows11&logoColor=white)
![Tauri](https://img.shields.io/badge/Tauri-2-24C8DB?style=flat-square&logo=tauri&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-CPAL%20%2B%20WASAPI-CE422B?style=flat-square&logo=rust&logoColor=white)
![React](https://img.shields.io/badge/React-TypeScript-3178C6?style=flat-square&logo=react&logoColor=white)
![License](https://img.shields.io/badge/License-TBD-6B7280?style=flat-square)

<p>
  <b>Route any audio input to any output bus.</b> Per-input and per-send gain, real-time metering,<br>
  per-bus DSP, and preset snapshots. Built for streaming, podcasting, and complex routing.
</p>

<a href="#features">Features</a> ·
<a href="#coming-soon">Coming Soon</a> ·
<a href="#signal-flow">Signal Flow</a> ·
<a href="#architecture">Architecture</a> ·
<a href="#virtual-stream-output">Streaming</a>

</div>

---

> _Public showcase. AudioManager is a Windows pro-audio routing app built with Tauri, React, and Rust. The source lives in a private repository — this page is a feature and architecture overview._

## Features

| Capability | What it does |
| --- | --- |
| **4 fixed output buses** | `A1` `A2` `B1` (Stream) `B2`, each with volume, mute, enable, and live metering |
| **Routing matrix** | Send any input to any combination of buses, independently |
| **Per-input controls** | Master gain and mute for each capture device |
| **Per-send controls** | Volume, mute, and enable on every input to bus connection |
| **Per-bus DSP** | High-pass, noise gate, compressor, EQ, soft limiter, ducking |
| **Advanced metering** | Peak, RMS, LUFS, and clip detection |
| **Per-bus output routing** | Assign each bus to any playback device |
| **Preset snapshots** | Save and load full routing configs (V2 format, V1 migration) |
| **Wireless phone input** | Pair a phone over Wi-Fi and use it as a routable mixer input |
| **B1 stream output** | Built-in guidance for virtual cable routing to OBS, Discord, Zoom |

## Coming Soon

| Feature | Description |
| --- | --- |
| **Phone remote control** | Mute, adjust gain, and toggle effects on the desktop mixer directly from the paired phone's browser — no app install required |
| **Live sound gate — stream buses** | Per-input noise gate exposed as a one-click control on stream buses, pre-tuned for voice; threshold, attack, hold, and release adjustable without leaving the routing view |
| **Live sound gate — phone inputs** | Same gate applied per wireless phone input — silences the room between sentences so background noise never bleeds into the stream |
| **Multi-phone proximity gating** | When multiple phones are connected in the same room, each phone's gate listens for the loudest nearby voice and opens only for it. If two phones pick up the same person, the quieter input is suppressed automatically — eliminating echo, phasing, and duplicate audio on the mix. Each participant is captured by the phone closest to them; everyone else is gated out. |

## Signal Flow

Inputs pass through the routing matrix into four buses. Each bus runs its own DSP chain and metering, then drives an output device, a virtual cable, or a file.

<div align="center">
  <img src="docs/assets/signal-flow.svg" alt="AudioManager signal flow: inputs to routing matrix to buses to outputs" width="100%">
</div>

## Architecture

| Layer | Stack |
| --- | --- |
| **Frontend** | React + TypeScript + Vite |
| **Desktop shell** | Tauri 2 |
| **Audio backend** | Rust with CPAL and WASAPI for low-latency capture and playback |
| **Storage** | JSON presets stored locally |

## Virtual Stream Output

Use **B1** (Stream Output) with a virtual audio cable to send audio into OBS, Discord, Zoom, or any app.

1. Install a virtual audio cable ([VB-Cable](https://vb-audio.com/Cable/) or [Virtual Audio Cable](https://virtualaudiocable.org/))
2. Assign **B1** to the cable's playback device (usually **CABLE Input**)
3. In your streaming app, select the matching recording device (usually **CABLE Output**)
4. Route audio to B1 in the input matrix
5. Start streaming

> **Naming gotcha:** the AudioManager playback side (CABLE Input) is the recording side in OBS/Discord.

## Virtual Audio Driver

AudioManager has a sibling project — **AudioManagerVirtualCable** — that will replace the need for third-party virtual cables like VB-Cable.

When complete, it will expose AudioManager-owned endpoints directly to Windows so any app (OBS, Discord, Zoom, games, browsers) can select them as normal playback or recording devices — no extra software required.

**Planned devices:**

| Device | Type | Use |
| --- | --- | --- |
| AudioManager Cable 1 Playback / Recording | render + capture | general routing |
| AudioManager Cable 2 Playback / Recording | render + capture | second independent cable |
| AudioManager Stream Output | render | dedicated stream bus → OBS |
| AudioManager Voice Output | render | dedicated voice bus → Discord / Zoom |

**Current status:** the user-mode bridge (WASAPI loopback capture, PCM ring transport, JSON health status) and the helper (device detection, install-status, `pnputil` ops) are implemented in Rust and unit-tested. The **kernel driver** — the part that creates the branded Windows devices — is not yet built. It is blocked on toolchain setup (VS + WDK) and driver signing (EV cert + Microsoft Partner Center attestation).

AudioManager already detects third-party virtual cables by name and will detect these devices the same way once the driver ships. The integration is optional — AudioManager runs fully without it.

## Known Limitations

- Virtual audio driver in progress — see above; third-party cables (VB-Cable etc.) required in the meantime
- No ASIO support (uses WASAPI)
- No sample-rate conversion (device sample rates must match)
- Windows first (macOS / Linux untested)

## License

License to be determined.

<div align="center">
<sub>Built with Tauri · React · TypeScript · Rust · CPAL</sub>
</div>
