# homelab-proxmox-architecture
Documentación y arquitectura de mi homelab en Proxmox con servicios self-hosted, DNS filtering, VPN y LLM local.

# 🖥️ Proxmox Homelab Architecture & Documentation

![Proxmox](https://img.shields.io/badge/Proxmox_VE-E57000?style=for-the-badge&logo=proxmox&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_LXC-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Tailscale](https://img.shields.io/badge/Tailscale-242424?style=for-the-badge&logo=tailscale&logoColor=white)
![AdGuard](https://img.shields.io/badge/AdGuard_Home-68BC71?style=for-the-badge&logo=adguard&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama_Local_AI-000000?style=for-the-badge&logo=ollama&logoColor=white)

Documentación técnica, arquitectura y diario de resolución de problemas de mi homelab self-hosted sobre **Proxmox VE**. El objetivo es aprender administración de sistemas Linux, redes, privacidad y ciberseguridad **desplegando y rompiendo infraestructura real**.

> **Nota de seguridad:** Todas las direcciones IP, dominios, tokens y credenciales han sido anonimizados (`192.168.X.X`, `<API_KEY>`, `<BOT_TOKEN>`).

---

## 🗺️ Diagrama de Arquitectura

GitHub renderiza este bloque automáticamente como un diagrama visual:

```mermaid
flowchart TB
    subgraph Internet ["🌍 Acceso Externo"]
        Remote["Dispositivos Remotos\n(iPhone / MacBook / Tablet)"]
    end

    subgraph ISP ["🏠 Red Local (192.168.X.0/24)"]
        Router["Router ISP\n(DNS automático intacto)"]
        Client["Equipos locales\n(Wi-Fi / Ethernet)"]
    end

    subgraph Proxmox ["🖥️ Servidor Proxmox VE (RTX 3060 Ti 8GB)"]
        AdGuard["LXC: AdGuard Home\nDNS Local (192.168.X.123)"]
        TS["LXC: Tailscale\nSubnet Router VPN"]
        Immich["LXC: Immich\nBackup Fotos (192.168.X.120:2283)"]
        AI["LXC: Ollama + Open WebUI\nLLM Local (qwen2.5:7b)"]
        Kuma["LXC: Uptime Kuma\nMonitorización"]
    end

    Telegram["📲 Bot de Telegram\nAlertas de caída"]

    Remote -- "Túnel cifrado Zero Trust" --> TS
    TS -- "Subnet Routing" --> ISP
    Client -- "Consultas DNS" --> AdGuard
    Router --- Client
    Kuma -- "Healthchecks" --> AdGuard
    Kuma -- "Healthchecks" --> Immich
    Kuma -- "Healthchecks" --> AI
    Kuma -- "Webhook / Alerta" --> Telegram
```

---

## 🏗️ Hardware & Base del Sistema
- **Servidor:** PC reutilizado (componentes de escritorio)
- **GPU:** NVIDIA RTX 3060 Ti (8 GB VRAM) — *passthrough* hacia el contenedor LXC de IA
- **Hipervisor:** Proxmox VE
- **Backups:** Copias de seguridad automatizadas configuradas a nivel de Proxmox

---

## 🧩 Servicios Desplegados (Contenedores LXC)

| Servicio | Función | Red / IP (anonimizada) |
| :--- | :--- | :--- |
| **AdGuard Home** | Filtrado DNS local y bloqueo de publicidad/rastreadores | `192.168.X.123` |
| **Tailscale** | Subnet router y acceso remoto seguro sin abrir puertos | Red overlay VPN |
| **Ollama + Open WebUI** | Inferencia local de LLMs acelerada por GPU (`qwen2.5:7b`) | `192.168.X.X` |
| **Immich** | Backup y galería self-hosted de fotos y vídeos | `192.168.X.120:2283` |
| **Uptime Kuma** | Monitorización de estado y alertas en tiempo real | `192.168.X.X` |

---

## 🛠️ Problemas Reales Encontrados y Soluciones (Troubleshooting)

### 1. Dominios locales (`.casa`) redirigiendo a Internet por caché DNS
- **Problema:** Al intentar acceder a `immich.casa` desde el navegador, resolvía externamente hacia el registrador en lugar de la IP local configurada en AdGuard Home (`192.168.X.123`).
- **Diagnóstico:** Los navegadores modernos mantienen su propia caché DNS y en ocasiones usan *DNS over HTTPS (DoH)*, saltándose el DNS local de la red.
- **Solución:** Verificar el acceso directo por IP (`192.168.X.120:2283`), limpiar caché del navegador y confirmar el reenvío DNS en AdGuard Home sin modificar la configuración DNS crítica del router del ISP.

### 2. Migración masiva de +140 GB de fotos a Immich manteniendo estructura
- **Problema:** Subir cientos de carpetas desde una tarjeta SD mediante navegador es lento y propenso a fallos, y el uso básico de `immich-cli` mezcla todas las fotos en la galería general.
- **Solución:** 
  1. Instalación de **Node.js** y `@immich/cli` en macOS (resolviendo errores de permisos `EACCES` en `/usr/local/lib/node_modules`).
  2. Autenticación mediante **API Key** scoped por usuario (sin exponer contraseñas).
  3. Subida recursiva con generación automática de álbumes por carpeta y comprobación previa de duplicados por hash:
     ```bash
     immich upload --recursive --album "/ruta/a/las/carpetas"
     ```

### 3. Optimización de VRAM (8 GB) en Ollama para inferencia local
- **Problema:** Probar modelos de 8B (`dolphin-llama3:8b`) con contextos amplios consumía demasiado espacio y recursos en la RTX 3060 Ti.
- **Solución:** Migración a `qwen2.5:7b` ajustando parámetros de contexto (`num_ctx` 8192) y *keep-alive* de 15 minutos, liberando espacio en disco y manteniendo respuestas rápidas en Open WebUI.

---

## 🔒 Criterios de Diseño y Seguridad
- **Sin cambios destructivos en el router del ISP:** el DHCP/DNS del router principal se mantiene intacto para evitar dejar la casa sin conexión si el servidor está en mantenimiento.
- **Zero Port Forwarding:** todo el acceso externo se realiza a través de **Tailscale** en lugar de exponer servicios a Internet.
- **Anonimización de datos:** ninguna credencial, API Key o token de Telegram se almacena en este repositorio.

---

## 🚀 Roadmap
- [ ] Desplegar entorno aislado para laboratorio de **pentesting / Active Directory**.
- [ ] Incorporar almacenamiento **NAS** dedicado en rack cerrado.
- [ ] Segmentar la red mediante **VLANs** (servidores, invitados, dispositivos personales e impresoras).
- [ ] Añadir domótica (Home Assistant).
