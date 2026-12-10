# Homepage

## Overview

Homepage is a self-hosted, customizable application dashboard that provides a centralized interface for accessing and organizing homelab services.

## Purpose

Homepage serves as the central access point for my homelab, simplifying navigation between hosted applications, administrative interfaces, and network services.

## Key Features

- Centralized service dashboard
- Customizable layout and service organization
- Application and infrastructure integrations
- Service monitoring widgets
- YAML-based configuration
- Support for Docker integrations

## Technologies Used

- Docker
- Docker Compose
- Portainer
- Homepage
- YAML
- REST APIs
- Linux

## Deployment

Homepage is deployed as a Docker container and managed through Portainer. Its YAML-based configuration allows dashboard settings, service definitions, and widgets to be maintained independently of the container.

## Security Considerations

- API keys and authentication credentials are excluded from version control.
- Published configuration files use sanitized values and placeholders.
- Sensitive internal service addresses and personal information are removed.
- Docker API access should follow the principle of least privilege.

## Skills Developed

- YAML configuration
- Service integration
- API-based application monitoring
- Infrastructure organization
- Docker container management
- Configuration documentation
