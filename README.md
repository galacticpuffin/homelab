# Homelab

A compact ARM64 homelab node running Hermes Agent on Raspberry Pi hardware with external SSD boot storage.

This repo intentionally excludes personal identifiers, private network details, secrets, tokens, exact home paths, and device serial numbers.

## Current Node Snapshot

| Layer | Details |
|---|---|
| Platform | Raspberry Pi-class ARM64 node |
| OS | Debian GNU/Linux 13 (trixie) |
| Kernel | Linux 6.18.34+rpt-rpi-2712 |
| Architecture | aarch64 / ARM64 |
| CPU | 4-core ARM Cortex-A76 |
| Memory | 7.9 GiB RAM, 2.0 GiB swap |
| Primary storage | 1TB SanDisk Extreme USB SSD |
| Storage transport | USB with UAS driver |
| Root filesystem | ext4 on SSD |
| Boot firmware partition | vfat on SSD |
| Agent runtime | Hermes Agent v0.16.0 |
| Active model path | OpenAI Codex OAuth provider, gpt-5.5 model |

## Storage Layout

```text
/dev/sda                 1TB SanDisk Extreme USB SSD
├── /dev/sda1             firmware boot partition
└── /dev/sda2             root filesystem
```

Root is mounted from the SSD, so the node is not dependent on microSD for the main operating system.

## Agent Stack

Hermes Agent is configured as the main local AI operations layer.

Current high-level settings:

```yaml
model:
  provider: openai-codex
  default: gpt-5.5
agent:
  max_turns: 60
  reasoning_effort: minimal
```

The setup is tuned for lower overhead on simple calls while keeping full tool access for system automation, development, research, and local operations.

## Design Goals

- Small, always-on, low-power homelab node
- SSD-backed reliability instead of SD-card-first operation
- Local terminal/file automation through Hermes Agent
- GitHub-backed documentation and change tracking
- Public-safe documentation with private details removed
- Expandable into dashboards, monitoring, automation, and remote control

## Privacy Boundary

This repository does not publish:

- Real user names or contact info
- Private IP addresses or LAN topology
- Hardware serial numbers
- API keys, OAuth tokens, or secrets
- Exact private filesystem paths
- Gateway chat IDs or messaging identifiers

## Quick Verification Commands

Useful commands for reproducing the public, non-sensitive facts:

```bash
uname -srmo
lscpu | sed -n '1,25p'
free -h
lsblk -o NAME,MODEL,SIZE,TYPE,MOUNTPOINTS,TRAN,ROTA,VENDOR
findmnt -no SOURCE,TARGET,FSTYPE,OPTIONS /
hermes --version
```

## Roadmap

- Add sanitized service inventory
- Add backup and restore notes
- Add uptime and health monitoring
- Add dashboard architecture notes
- Add public-safe network diagram
- Add automation runbooks
