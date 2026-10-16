# Security and private data

This repository contains deployment tooling and an optional Home Assistant
integration. Upstream EchoMuse, emOS, Home Assistant and speech providers have
separate release and security policies. Follow their advisories as well.

## Report privately

For a vulnerability, use the repository's **Security → Report a vulnerability**
option when available. If private reporting is unavailable, ask a maintainer for
a private channel without describing the exploit or including secrets in a
public issue. Do not post credentials, device dumps or household data.

Include the affected commit, component, a minimal sanitized reproduction and
impact. Use documentation addresses and placeholders, not live network details.
Do not upload Amazon firmware or personal voice recordings.

## Operational boundaries

- Keep device credentials, controller state, recovery backups and recordings
  outside the public repository; examples contain placeholders only.
- Use the documented TLS and authentication paths. Treat root Console access as
  administrative access to the device; avoid exposing management services publicly.
- Home tools are restricted to the local Ollama agent. Keep household facts and
  controls out of optional public general-question providers.
- A local model does not make cloud STT local. Review each speech stage and
  provider before selecting a pipeline.
- Controls require an explicit allowlist and HA permissions. Do not expand it to
  unrelated entities to work around a failed command.

[Access](./docs-device-access), [home tools](./docs-home-control),
[operations](./docs-operations) and [public-source checks](./CONTRIBUTING)
explain the corresponding setup and validation.


---
Source: [SECURITY.md](https://github.com/ha-homelab/ha-echomuse/blob/4ed41ebfb5c42b939543fe905d981a2e2f27107d/SECURITY.md) · revision `4ed41ebfb5c4`. Edit the source repository, then regenerate this wiki.
