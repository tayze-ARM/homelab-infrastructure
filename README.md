# Homelab Infrastructure

Documentation of my personal homelab, including its infrastructure, self-hosted services, and networking projects.

A personal homelab built to explore **Linux system administration, networking, Docker, and self-hosted services**. The environment consists of two systems running independently hosted services and applications.

## Infrastructure

### Jupiter
**Raspberry Pi 5 (4GB RAM) | Raspberry Pi OS Lite**

Jupiter serves as the primary infrastructure host, running Docker containers for network management, remote access, and self-hosted applications.

**Services:**
- **Pi-hole** - Network-wide DNS filtering and advertisement blocking.
- **Tailscale** - Secure remote access and subnet routing.
- **Homepage** - Dashboard for accessing and organizing services.
- **Portainer** - Web-based Docker container management.
- **Vaultwarden** - Self-hosted password manager.

### Juno
**Desktop Server | Ubuntu Server**

Juno is a separate physical machine primarily used for hosting game servers and experimenting with Linux server administration.

**Services:**
- **Minecraft Server** - Self-hosted multiplayer Minecraft server.
- **playit.gg** - Tunnel-based external connectivity for the Minecraft server.

## Networking

The homelab uses an AT&T Gateway connected to a TP-Link Deco BE63 mesh router. Both Jupiter and Juno connect to the local network through Ethernet.

- **DNS Management:** Pi-hole handles network-wide DNS filtering.
- **Remote Access:** Tailscale provides secure connectivity to the homelab and connected network resources.
- **Subnet Routing:** Allows remote devices to access local network resources.
- **Exit Node:** Jupiter provides an exit node for remote devices.
- **Container Networking:** Docker manages networking between services.

## Technologies

- **Operating Systems:** Raspberry Pi OS Lite, Ubuntu Server
- **Containerization:** Docker
- **Networking:** Pi-hole, Tailscale
- **Management:** Portainer, Homepage
- **Self-Hosting:** Vaultwarden, Minecraft Server
- **Hardware:** Raspberry Pi 5, Desktop Server

## Areas of Focus

- Linux system administration
- Docker and container management
- Network configuration and troubleshooting
- DNS management and remote connectivity
- Self-hosting and maintaining services
- Infrastructure security and documentation
