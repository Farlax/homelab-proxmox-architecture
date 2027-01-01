# homelab-proxmox-architecture
Documentación y arquitectura de mi homelab en Proxmox con servicios self-hosted, DNS filtering, VPN y LLM local.
# Proxmox Homelab Architecture

Documentación técnica y arquitectura de mi homelab self-hosted sobre **Proxmox VE**, enfocado en administración de sistemas Linux, redes, privacidad, monitorización e inferencia de IA local.

> **Nota de seguridad:** Todas las direcciones IP, dominios, tokens y credenciales de este repositorio han sido anonimizados.

## 🎯 Objetivos del laboratorio
- Desplegar y administrar servicios self-hosted mediante contenedores **LXC** para optimizar recursos.
- Centralizar el filtrado DNS y el bloqueo de anuncios a nivel de red.
- Acceder de forma segura desde el exterior mediante **VPN mesh (Tailscale)** sin exponer puertos innecesarios en el router del ISP.
- Ejecutar modelos de lenguaje (**LLM**) en local con aceleración por GPU para consultas y estudio offline.
- Monitorizar la disponibilidad de los servicios con alertas en tiempo real.

## 🏗️ Hardware base
- **Servidor:** PC reutilizado (componentes de escritorio)
- **GPU:** NVIDIA RTX 3060 Ti (8 GB VRAM)
- **Hipervisor:** Proxmox VE
- **Backups:** Copias de seguridad automatizadas configuradas a nivel de Proxmox.

## 🧩 Servicios desplegados (Contenedores LXC)

| Servicio | Función | Red / IP (anonimizada) |
| :--- | :--- | :--- |
| **AdGuard Home** | Servidor DNS local y bloqueo de publicidad/rastreadores | `192.168.X.123` |
| **Tailscale** | Subnet router y acceso remoto seguro (Zero Trust) | Red overlay VPN |
| **Ollama + Open WebUI** | Inferencia local de LLMs acelerada por GPU (`qwen2.5:7b`) | `192.168.X.X` |
| **Immich** | Gestión y copia de seguridad self-hosted de fotos y vídeos | `192.168.X.120:2283` |
| **Uptime Kuma** | Monitorización de estado y alertas automáticas vía bot de Telegram | `192.168.X.X` |

## 🔒 Enfoque de red y seguridad
- **Sin cambios destructivos en el router del ISP:** la configuración DNS automática del router principal se mantiene intacta para evitar cortes de conectividad en el hogar.
- **Acceso remoto seguro:** todo el acceso externo se gestiona a través de **Tailscale** en lugar de abrir puertos (port forwarding).
- **Gestión de secretos:** las alertas de Telegram, API keys y credenciales se gestionan mediante variables de entorno/configuración local fuera de este repositorio.

## 🗺️ Roadmap
- [ ] Desplegar entorno aislado para laboratorio de **pentesting / Active Directory**.
- [ ] Incorporar almacenamiento **NAS** dedicado en rack cerrado.
- [ ] Segmentar la red mediante **VLANs** (servidores, invitados, dispositivos móviles, PCs e impresoras).
- [ ] Añadir domótica (Home Assistant).

---
*Documentado como parte de mi formación práctica en redes, sistemas Linux y ciberseguridad.*
