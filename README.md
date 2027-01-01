# homelab-proxmox-architecture
Documentación y arquitectura de mi homelab en Proxmox con servicios self-hosted, DNS filtering, VPN y LLM local.

# Proxmox VE Homelab Architecture

Documentation, service architecture, and troubleshooting notes for my self-hosted homelab running on **Proxmox VE**. Built on repurposed PC hardware with a dedicated GPU to serve as a platform for systems administration, self-hosted services, and offensive cybersecurity labs.

---

## 🏗️ Overview

- **Hypervisor:** Proxmox VE
- **Compute:** Repurposed desktop PC hardware
- **GPU:** NVIDIA RTX 3060 Ti (8 GB VRAM) for local LLM inference
- **Storage:**
  - OS / Root (`pve-root`): ~94 GB NVMe partition
  - Data & Backups (`/mnt/datos-2tb`): 1.8 TB secondary drive dedicated to media and VZDump backups
- **Networking:** Internal LAN with remote access via Tailscale subnet routing (no direct ISP router DNS modifications)

---

## 📦 Deployed Services (LXC Containers)

| Container | Service | Purpose |
| :--- | :--- | :--- |
| **Immich** | Photo Management | Self-hosted photo and video backup server for mobile devices |
| **Open WebUI** | AI Interface | Web frontend for interacting with local LLMs and RAG-indexed notes |
| **Ollama** | Local LLM Inference | GPU-accelerated inference backend (`qwen2.5:7b`, 8192 context window) |
| **AdGuard Home** | Network DNS | Network-wide ad and tracker blocking |
| **Uptime Kuma** | Monitoring | Service uptime monitoring integrated with a Telegram alert bot |

---

## 🔐 Remote Access & Backups

- **Remote Access:** Tailscale configured as a subnet router to reach internal homelab services securely from outside the local network without exposing ports to the public internet.
- **Backup Strategy:** Automated `vzdump` snapshots (`zstd` compression) stored on the secondary 1.8 TB drive (`backups-2tb` directory storage) with a daily schedule and retention limits to prevent root partition exhaustion.

---

## 🛠️ Troubleshooting Log

### Root Partition Full (100%) & Locked LXC Containers
- **Symptom:** Scheduled `vzdump` backup jobs failed with `ERROR: job errors` and `CT is locked (snapshot-delete)`, leaving containers 100–104 locked.
- **Root Cause:** Backup jobs were running hourly without retention limits and targeting the default `local` storage (`/var/lib/vz/dump`), exhausting the 94 GB `pve-root` partition and leaving stale LVM snapshot references behind.
- **Resolution:**
  1. Cleaned up redundant `.tar.zst` archives from `/var/lib/vz/dump/` to recover root disk space.
  2. Unlocked affected containers (`pct unlock <ID>`) and cleared orphaned snapshots (`pct delsnapshot <ID> vzdump --force`).
  3. Configured a dedicated directory storage (`backups-2tb` at `/mnt/datos-2tb/backups`) for VZDump backups, updated the schedule to `daily`, and enforced retention limits.

---

## 🚀 Roadmap

- [ ] Deploy an isolated **Active Directory / Pentesting lab** inside Proxmox
- [ ] Add a dedicated **NAS** and managed switch for **VLAN segmentation** (guests, workstations, IoT, printers)
- [ ] Integrate **Home Assistant** for home automation
