# ha-echomuse

[![OpenSSF Best Practices](https://www.bestpractices.dev/projects/15578/badge)](https://www.bestpractices.dev/projects/15578)

[English](./Home) · [Русский](./Home-ru) · [Deutsch](./Home-de) · [Español](./Home-es) · [Français](./Home-fr)

Turn an existing **Echo Dot 2** into a Home Assistant voice satellite with
EchoMuse and emOS. This independent project provides reproducible deployment,
recovery procedures, local home tools, and operational documentation. It is not
an official EchoMuse distribution or a replacement firmware for every Echo.

[Documentation](./Documentation) · [Operations](./docs-operations) · [Compatibility](./docs-compatibility) · [Troubleshooting](./docs-troubleshooting) · [Wiki](https://github.com/ha-homelab/ha-echomuse/wiki)

![Six stages from identifying the Echo Dot to an attended Home Assistant voice test](https://raw.githubusercontent.com/ha-homelab/ha-echomuse/33a3135331df996b3e79cdbe86759c2ddd475f05/docs/assets/conversion-journey.svg)

**[Visual walkthrough: process and result](./docs-visual-guide)** — conversion stages, voice request flow, measured timing, Bluetooth roles and acceptance checks. [Service architecture](./docs-architecture) explains the connections.

## What you get

- Reproducible, pinned controller and emOS preparation; **the builder does not flash devices**.
- Home Assistant Assist through ESPHome, native music routing, announcements,
  timers, early speech and wake-word interruption where supported.
- A local Ollama tool API for current states, explicitly allowed device controls,
  and Recorder statistics; bounded, read-only energy reports.
- A separate encrypted Bluetooth proxy endpoint for BLE devices.
- English, Russian, German, Spanish and French README guides and bounded
  assistant-language selection. English and Russian native state-query examples
  are included; see [language coverage](./docs-i18n).

## Before you start

The documented conversion target is **Echo Dot 2 / RS03QR (biscuit)**. Verify the
exact model, installed OS, partition map and device-specific recovery copy before
changing boot software. Other Echo generations and full-size Echo models are not
validated by this runbook. Use a reliable power supply and a data-capable USB
cable with a supported recovery host; Wi-Fi alone is not a recovery path.

You also need Home Assistant, an Assist speech pipeline and an EchoMuse
Controller. Music Assistant, Plex, Ollama and the energy service are optional
components for their respective features. **Do not apply placeholder deployment
manifests unchanged.**

## Installation order

1. Check [compatibility](./docs-compatibility), then read the entire
   [migration runbook](./docs-migration), including rollback.
2. Deploy the [controller](./docs-controller) with private persistent state,
   TLS and separate credentials per device.
3. Verify the pinned [upstream artifacts](https://github.com/ha-homelab/ha-echomuse/blob/33a3135331df996b3e79cdbe86759c2ddd475f05/upstream-lock.json), preserve each
   device's recovery backup, and prepare its image with
   [build_emos.py](https://github.com/ha-homelab/ha-echomuse/blob/33a3135331df996b3e79cdbe86759c2ddd475f05/scripts/build_emos.py). Never reuse another device's backup.
4. Follow the USB installation procedure, approve the device in the controller,
   and enroll its voice endpoint in Home Assistant's **ESPHome** integration.
5. Assign the Assist pipeline, STT and TTS language/voice. Add optional
   [home tools](./docs-home-control) and [energy reports](./docs-energy-assist).
6. Add the current entities to [Lovelace](./docs-dashboard). Enroll the
   [BLE proxy](./docs-bluetooth-proxy) separately if needed.
7. Complete the [acceptance checklist](./docs-operations) on each device before
   repeating the migration. A connected controller does not prove audible speech.

## Everyday use

Use the controller's authenticated web interface and root Console for device
administration; see [access and credentials](./docs-device-access). This project
does not provision a universal SSH/Telnet login. Recovery access is documented
separately from normal operation.

Both pilot Dots now use the privately trained **«Привет, Мышка»** model, replacing
Hey Jarvis. See [training, deployment and acceptance limits](./docs-russian-wake-word).
The firmware exposes one active wake model; personal weights are not included
in this repository, and translating a README does not install a wake word.
[Voice features](./docs-voice-features) explains interruption and streaming.
[Music troubleshooting](./docs-music-troubleshooting) covers missing sources,
buffering and the difference between stopping and pausing the originating player.
**iBeacon Tracker** consumes BLE advertisements; it is not another proxy.

## Verification and limits

The recorded deployment used emOS **0.10**, EchoMuse **2.18.0**, Controller
**2.26.0** and Home Assistant **2026.10.0**. These are a dated tested baseline,
not a claim to be the latest releases or a live device-status display. Both Dot
migrations and nearby Russian voice checks were recorded; distant speech and
long-term reliability have limits. See [deployment evidence](./docs-deployment-record),
[voice validation](./docs-russian-voice-validation) and the
[measured latency chart](./docs-architecture).

The current recorded Russian voice is **Silero Baya**. Local home tools use
Ollama, but the recorded STT provider is FCC cloud speech: **the full recorded
pipeline is not offline**. A different language needs compatible STT, model and
TTS selections and its own listening test. Never send household data to the
optional general-question cloud route; see [privacy boundaries](./docs-home-control).

## Contributing and documentation

Read [CONTRIBUTING.md](./CONTRIBUTING) for checks and translations,
[SECURITY.md](./SECURITY) for private reporting, and [shared CI](./docs-ci) for
review requirements. The [wiki source and publishing guide](./docs-wiki)
keeps the public wiki reproducible from reviewed documentation. Private recordings,
models, device identities, keys, tokens and backups do not belong in commits.

## Upstream and related projects

- [EchoMuse](https://github.com/wilbowes/EchoMuse): upstream device software, controller and emOS workflow.
- [ha-echo-dot](https://github.com/ha-homelab/ha-echo-dot): EchoLocal conversion and wake-word training.
- [ha-echo-show-5](https://github.com/ha-homelab/ha-echo-show-5): the separate Echo Show path.
- [Repository infrastructure](https://github.com/4alvit/terraform-github-ha-homelab): Terraform-managed settings.

See [LICENSE](https://github.com/ha-homelab/ha-echomuse/blob/33a3135331df996b3e79cdbe86759c2ddd475f05/LICENSE). Upstream components retain their own licenses; no Amazon
firmware, release binaries or personal voice models are redistributed here.


For certificate-chain and key-strength enforcement while fetching pinned public artifacts, use the optional [strict TLS download profile](./docs-strict-tls).


[Local Russian voice settings and the voice catalog](./docs-speech-settings) expose five Silero speakers, speech rate, pitch, pauses and pronunciation controls in HA.


---
Sources: [README.md @ 33a3135331df](https://github.com/ha-homelab/ha-echomuse/blob/33a3135331df996b3e79cdbe86759c2ddd475f05/README.md) · [README.md @ 630b8e92b6f9](https://github.com/ha-homelab/ha-echomuse/blob/630b8e92b6f9893cada1f266c78bfcc9fc5f9739/README.md). Edit the source repository, then regenerate this wiki.
