# Documentation map

[English overview](./Home) · [Русский](./Home-ru) · [Deutsch](./Home-de) · [Español](./Home-es) · [Français](./Home-fr)

Start with the task you need to complete. Detailed runbooks are maintained in
English. The localized project READMEs cover the same scope, prerequisites,
installation sequence, boundaries and support links.

Start with the **[illustrated process and result guide](./docs-visual-guide)** for
the conversion journey, request flow, measured response timeline and observable
acceptance targets. Its color diagrams link back to the detailed runbooks below.

## Choose and migrate hardware

- [Compatibility and decision points](./docs-compatibility): supported evidence,
  model identification and stop conditions.
- [Migration](./docs-migration): preparation, per-device escrow, installation,
  recovery and a second-unit migration.
- [Controller deployment](./docs-controller): Compose or Kubernetes, private state,
  TLS and device enrollment.
- [Device access](./docs-device-access): administrator credentials, Console,
  normal operation versus USB recovery.

## Configure Home Assistant

- [Operations](./docs-operations): ordered setup, acceptance and maintenance.
- [Architecture and measured latency](./docs-architecture): voice, music, BLE and
  data boundaries, with accessible SVG diagrams.
- [Home control and statistics](./docs-home-control): local tools, permissions,
  aliases, Ollama and Recorder.
- [Languages and i18n](./docs-i18n): what is localized, language selection, fallback
  and the limits of speech support.
- [Energy reports](./docs-energy-assist): bounded read-only reports.
- [Dashboard](./docs-dashboard): current voice and music entities in Lovelace.
- [Voice settings and catalog](./docs-speech-settings): live Silero controls and all installed speakers.
- [Voice features](./docs-voice-features): streaming speech, interruption, cues,
  announcements and timers.
- [Bluetooth proxy](./docs-bluetooth-proxy): separate enrollment, connection slots,
  obsolete records and the role of iBeacon Tracker.

## Diagnose and verify

- [Troubleshooting](./docs-troubleshooting): symptom-to-layer diagnosis.
- [Music troubleshooting](./docs-music-troubleshooting): missing files, queues,
  buffering and native stop routing.
- [Russian voice operations](./docs-russian-voice-operations): service order and rollback.
- [Russian voice validation](./docs-russian-voice-validation): what was tested and what was not.
- [Deployment record](./docs-deployment-record): dated migration evidence.
- [Russian voice roadmap](./docs-russian-voice-roadmap): historical experiments and decisions.

## Maintain this project

- [CI and review](./docs-ci), [contribution guide](./CONTRIBUTING) and
  [security reporting](./SECURITY).
- [Wiki publishing](./docs-wiki): render a reproducible snapshot from these sources.
- [Diagram sources and measurements](./docs-assets-README).
- [Language inventory](https://github.com/ha-homelab/ha-echomuse/blob/630b8e92b6f9893cada1f266c78bfcc9fc5f9739/docs/languages.json): machine-readable README coverage.

A recorded test result is evidence for that version and scenario. It is not a
live status report or a guarantee for a different device, language or provider.


---
Source: [docs/README.md](https://github.com/ha-homelab/ha-echomuse/blob/630b8e92b6f9893cada1f266c78bfcc9fc5f9739/docs/README.md) · revision `630b8e92b6f9`. Edit the source repository, then regenerate this wiki.
