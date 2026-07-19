# CoreMPCT On-Prem Agent — Releases

Binary releases of `corempct-agent`, the on-prem collector for [CoreMPCT](https://corempct.com): sync private git repos, dbt projects, and live databases into your CoreMPCT catalog from inside your network. In **parsed mode** the agent extracts lineage locally — your SQL never leaves your infrastructure.

Download the binary for your platform from the [Releases](../../releases) page and verify it against `SHA256SUMS`.

Quick start:

```bash
corempct-agent validate --config config.yaml
corempct-agent run --config config.yaml     # daemon; or `sync --source <name>` one-shot
```

Configuration reference and mode comparison (relay vs parsed): see the in-app documentation at Resources → Documentation, or `example.config.yaml` shipped with each release.
