# About this wiki

The source of truth is the [ha-echomuse repository](https://github.com/ha-homelab/ha-echomuse). Generated pages carry their source revision and are updated together from reviewed documentation.

See the [publishing guide](https://github.com/ha-homelab/ha-echomuse/blob/main/docs/wiki.md) for reproducible export, managed-page synchronization and rollback.

This publication note is maintained separately from the generated guides. No credentials, device inventory, recordings or recovery images belong in this wiki.

## October 17, 2026 publication

The wake-word documentation comes from [merged PR #10](https://github.com/ha-homelab/ha-echomuse/pull/10). It retains the previously published voice settings from [PR #8](https://github.com/ha-homelab/ha-echomuse/pull/8), whose implementation remains on its own branch. Pages cite the applicable source revisions. The local voice-request SVG combines the wake-word labels from PR #10 with the Silero labels from PR #8.

Until PR #8 is merged, a plain export from `main` would remove those separately published voice settings. Preserve both source revisions when updating the wiki, including the combined `assets/voice-request.svg`; do not overwrite them with an older speech baseline.

[PR #11](https://github.com/ha-homelab/ha-echomuse/pull/11) keeps the diagram generator aligned with its checked-in Russian wake phrase and distinguishes the earlier Irina streaming setup from current Silero voice settings.
