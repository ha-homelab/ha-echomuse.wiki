# Quality and security evidence

The Quality gate runs repository unit tests, isolated Home Assistant runtime integration tests, public-source checks and security analysis. The [CodeQL disposition](./docs-security-analysis) records the narrow false-positive rationale and regression test; the security query remains enabled. No successful CI run proves microphone, STT, TTS or device compatibility.

Failures and substantive review findings must be resolved before merge. Automated results are bounded evidence, not proof that every defect is absent. No full-function coverage percentage, complete secure-design assurance case or independent maintenance continuity is claimed.

The primary maintainer personally confirmed knowledge of secure-design principles and common Python/network vulnerabilities. The maintainer also confirms no bug, enhancement or vulnerability reports outside GitHub in the preceding 12 months. These are human attestations, not test results; public issue history and current security findings must also be checked when refreshing the assessment.

See [governance](https://github.com/ha-homelab/ha-echomuse/blob/33a3135331df996b3e79cdbe86759c2ddd475f05/GOVERNANCE.md), [conduct](https://github.com/ha-homelab/ha-echomuse/blob/33a3135331df996b3e79cdbe86759c2ddd475f05/CODE_OF_CONDUCT.md), [roadmap](https://github.com/ha-homelab/ha-echomuse/blob/33a3135331df996b3e79cdbe86759c2ddd475f05/ROADMAP.md) and [security policy](./SECURITY).


---
Source: [docs/quality.md](https://github.com/ha-homelab/ha-echomuse/blob/33a3135331df996b3e79cdbe86759c2ddd475f05/docs/quality.md) · revision `33a3135331df`. Edit the source repository, then regenerate this wiki.
