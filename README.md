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

## AI Usage and Project Authenticity

All planning, architecture design, configuration, implementation, and deployment of this homelab were completed independently through hands-on experimentation, personal research, technical documentation, and educational resources.

Artificial intelligence (AI) was not used to design, build, or configure the homelab. Its use was limited to occasional troubleshooting assistance and helping organize, format, and refine the written documentation, including the README files throughout this repository.

The infrastructure and its implementation reflect my own technical decisions, practical experience, and understanding of the technologies involved.

## Learning Resources

Throughout the development of this homelab, I utilized various educational videos, tutorials, and technical documentation to expand my understanding of Linux, networking, Docker, and self-hosted services.

In the future, I plan to expand this section with links to the videos, tutorials, and other resources that I found particularly helpful while building and configuring my homelab. This will provide credit to the creators who contributed to my learning and serve as a reference for others interested in building similar infrastructure.
