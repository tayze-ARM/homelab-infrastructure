# Pi-hole

## Overview

Pi-hole is a self-hosted, network-wide DNS filtering service designed to block advertisements, trackers, and unwanted domains at the DNS level. It provides centralized DNS filtering without requiring individual devices to install ad-blocking software.

## Purpose

Pi-hole is deployed within my homelab to improve network privacy, reduce unwanted network traffic, and provide greater control over DNS resolution.

## Key Features

- Network-wide advertisement and tracker blocking
- Centralized DNS management
- DNS query monitoring and analytics
- Customizable domain allowlists and blocklists
- Web-based administration dashboard
- Persistent configuration storage

## Technologies Used

- Docker
- Docker Compose
- Portainer
- Pi-hole
- DNS
- Linux

## Deployment

Pi-hole is deployed as a Docker container and managed through Portainer. Docker Compose provides a structured and reproducible approach to container configuration and deployment.

## Security Considerations

- Administrative credentials are excluded from version control.
- DNS query logs and persistent application data are not published.
- Sensitive configuration values are replaced with placeholders.
- Administrative access should be restricted to authorized users.

## Skills Developed

- DNS configuration and troubleshooting
- Network-level filtering
- Docker container deployment
- Persistent volume management
- Network monitoring
- Secure service configuration
