# Tailscale

## Overview

Tailscale is a WireGuard-based mesh VPN solution that enables encrypted connectivity between authorized devices across different networks.

## Purpose

Tailscale provides secure remote access to my homelab infrastructure without requiring traditional inbound port forwarding. Subnet routing allows authorized remote devices to access resources on the local network, including devices that do not run Tailscale directly.

## Key Features

- Encrypted device-to-device connectivity
- WireGuard-based networking
- Secure remote access
- Subnet routing
- Identity-based authentication
- Support for granular network access policies
- Reduced reliance on public-facing services

## Technologies Used

- Docker
- Docker Compose
- Portainer
- Tailscale
- WireGuard
- Linux
- TCP/IP
- Subnet routing

## Deployment

Tailscale is deployed as a Docker container and managed through Portainer. Its subnet routing functionality extends remote connectivity to resources within the local network.

The remote access architecture is documented in the repository's diagrams directory.

## Security Considerations

- Authentication keys are excluded from version control.
- Tailscale state files and device identity information are never published.
- Sensitive network identifiers and private configuration values are removed.
- Access should be restricted to authorized devices and users.
- Network access policies should follow the principle of least privilege.

## Skills Developed

- VPN configuration
- Subnet routing
- TCP/IP networking
- Secure remote access
- Network architecture design
- Identity-based network security
- Network troubleshooting
