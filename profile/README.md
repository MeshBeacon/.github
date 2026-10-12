<div align="center">
  <img src="https://meshbeacon.org/images/logo.png" alt="MeshBeacon logo" width="120" />

  # MeshBeacon

  **Coordinate disaster response over a resilient mesh network.**

  [Website](https://meshbeacon.org) · [Deployment guide](https://github.com/MeshBeacon/meshbeacon/wiki) · [Discord](https://discord.gg/eW5UahvVdz)
</div>

---

MeshBeacon tracks SOS alerts and incidents relayed across a self-hosted LoRa/MQTT mesh — whether they come from a field device or a survivor's phone — gives operators a live ops-room dashboard, and keeps working even when the internet doesn't.

From the first SOS transmission to after-action reporting, MeshBeacon covers the full incident lifecycle:

- **Real-time SOS & incident tracking** — every distress transmission automatically opens an incident, with status, assignment, retransmission counts, and full audit history.
- **Resilient LoRa mesh relay** — field devices hop messages across a low-power mesh and sync to MQTT, no cellular signal or internet uplink required on-site.
- **Kiosk mode for the ops room** — a live, unattended wall-display view of active incidents, duck positions, and duck health.
- **Hybrid, offline-first deployment** — run a lightweight instance on field hardware (e.g. a Raspberry Pi) that queues and syncs back to a central server once connected.
- **Self-hosted & auditable** — host it on your own infrastructure, with no vendor lock-in.
- **Multi-language out of the box** — ships with English and Bahasa Melayu, with a simple JSON structure for adding your own locale.

## How it works

1. **Field devices relay** — trackers hop SOS and telemetry messages across the mesh, node to node, until they reach a gateway.
2. **MeshBeacon ingests via MQTT** — a queue worker parses each message, updates duck position/health, and opens or updates the relevant incident.
3. **Operators respond** — your team acknowledges, assigns, and resolves incidents from the dashboard or the kiosk display, with a full after-action report.

## The ecosystem

"MeshBeacon" is the umbrella project name for the whole suite, built on top of the independent, upstream [ClusterDuck Protocol](https://github.com/Emergent-Networks/ClusterDuck-Protocol) library.

| Project | Description |
| --- | --- |
| [meshbeacon](https://github.com/MeshBeacon/meshbeacon) | Ops dashboard — a Laravel & Livewire app that ingests MQTT, tracks incidents, and drives the kiosk display. |
| [meshbeacon-firmware](https://github.com/MeshBeacon/meshbeacon-firmware) | Field devices — sketches for the Heltec V3 and Wio Tracker L1 Pro, built on CDP, to relay SOS and telemetry data across the mesh. |
| [meshbeacon-uplink](https://github.com/MeshBeacon/meshbeacon-uplink) | LoRa gateway — our fork of Semtech's SX1302 concentrator HAL, stripped of LoRaWAN-specific code and integrated with CDP's packet processor to bridge the mesh straight to MQTT. |
| [ots-meshbeacon-plugin](https://github.com/MeshBeacon/ots-meshbeacon-plugin) | OpenTAKServer plugin — bridges Duck telemetry into OpenTAKServer as CoT events and relays operator GeoChat/commands back to the mesh over an encrypted MQTT link. |
| [openwrt-meshbeacon-package](https://github.com/MeshBeacon/openwrt-meshbeacon-package) | OpenWrt package feed — builds `clusterduckd` and its LuCI app for OpenWrt-based LoRa gateway hardware (mipsel, mips, and arm64 targets). |
| [meshbeacon-mobile](https://github.com/MeshBeacon/meshbeacon-mobile) | Survivor app — a mobile app for people affected by a disaster to send an SOS and share their status directly into the mesh. [Available now on Google Play](https://play.google.com/store/apps/details?id=org.meshbeacon.clusterduck). |

## Get started

```bash
curl -fsSL https://raw.githubusercontent.com/MeshBeacon/meshbeacon/main/install.sh | sh
```

The installer pulls the pre-built multi-arch Docker image from GHCR, generates your `.env` and admin credentials, and starts the container stack. See the [full deployment guide](https://github.com/MeshBeacon/meshbeacon/wiki) for configuration options or running on field hardware.

## Open source

MeshBeacon is 100% free and open source, released under the [Apache 2.0 License](https://github.com/MeshBeacon/meshbeacon/blob/main/LICENSE). No paid tier, no telemetry back to us, no lock-in — read the code, run it on your own hardware, and contribute back if you'd like.

## Links

[Website](https://meshbeacon.org) · [Facebook](https://facebook.com/MeshBeacon) · [X](https://x.com/meshbeacon) · [Instagram](https://instagram.com/meshbeacon) · [Discord](https://discord.gg/eW5UahvVdz) · [Reddit](https://reddit.com/MeshBeacon) · [YouTube](https://www.youtube.com/@MeshBeacon)
