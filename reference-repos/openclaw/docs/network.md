---
summary: "Network hub: gateway surfaces, pairing, discovery, and security"
read_when:
  - You need the network architecture + security overview
  - You are debugging local vs tailnet access or pairing
  - You want the canonical list of networking docs
title: "Network"
---

# Network hub

This hub links the core docs for how OpenClaw connects, pairs, and secures
devices across localhost, LAN, and tailnet.

## Core model

- [Gateway architecture](/)
- [Gateway protocol](/)
- [Gateway runbook](/)
- [Web surfaces + bind modes](/)

## Pairing + identity

- [Pairing overview (DM + nodes)](/)
- [Gateway-owned node pairing](//pairing)
- [Devices CLI (pairing + token rotation)](/)
- [Pairing CLI (DM approvals)](/)

Local trust:

- Local connections (loopback or the gateway host’s own tailnet address) can be
  auto‑approved for pairing to keep same‑host UX smooth.
- Non‑local tailnet/LAN clients still require explicit pairing approval.

## Discovery + transports

- [Discovery & transports](//discovery)
- [Bonjour / mDNS](//bonjour)
- [Remote access (SSH)](//remote)
- [Tailscale](//tailscale)

## Nodes + transports

- [Nodes overview](/)
- [Bridge protocol (legacy nodes)](//bridge-protocol)
- [Node runbook: iOS](/)
- [Node runbook: Android](/)

## Security

- [Security overview](//security)
- [Gateway config reference](//configuration)
- [Troubleshooting](//troubleshooting)
- [Doctor](//doctor)
