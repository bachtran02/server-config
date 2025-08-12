# Homelab Configuration

This repository contains the configuration files for my personal homelab setup. I use Docker to containerize my services and HAProxy, Traefik as reverse proxies.

## Hosts

### Virtual Private Server (`vps`)

This server acts as a public gateway to my homelab, providing secure access from anywhere in the world.

- **WireGuard (`Server`):** A fast, modern, and secure VPN tunnel used to connect to my homelab remotely. It's configured with HAProxy to proxy traffic to my services via my domain bachtran.dev.

- **WireGuard (`VPN`):** Another WireGuard instance for a different set of peers, using Pi-hole as DNS for ad-blocking over the VPN. This tunnel for secure internet access in cafe, airport, etc, isolated from `Server` which allows access to homelab.

### Raspberry Pi 5 (`pi5`)

This is the heart of my homelab, running various services. I access this remotely via Wireguard VPN after connecting to tunnel `Server`.

- **Pi-hole:** A network-wide ad-blocker.
- **Portainer:** A lightweight management UI that allows me to easily manage my Docker containers.
- **PostgreSQL:** An open-source object-relational database system.
- **Traefik:** A modern reverse proxy and load balancer that makes deploying microservices easy. I use it with Let's Encrypt to automatically provision SSL certificates for my services, aka my website and websocket server which serves my real-time music streaming activity.