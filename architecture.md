
System Architecture

Infrastructure Overview

The home lab operates on a repurposed gaming laptop running Windows 11. WSL2 provides a Linux environment for running Docker containers through SparkBox.

Technology Stack

Technology| Purpose
Windows 11| Host operating system
WSL2| Linux environment
Docker| Containerized applications
SparkBox| Application deployment and management
Jellyfin| Media streaming
Immich| Photo storage and management
Seerr| Media request management
Radarr| Movie management
Sonarr| Television management
Prowlarr| Indexer management
qBittorrent| Download management
Gluetun| VPN integration
Surfshark| Encrypted download traffic
Tailscale| Secure remote access

Storage Architecture

The WSL2 distribution is hosted on a 5TB external NTFS hard drive. Its virtual disk has been expanded to a maximum capacity of 4TB.

Network Architecture

Tailscale provides encrypted remote access to hosted applications without requiring public port forwarding.

Surfshark uses the WireGuard protocol to protect configured download traffic independently of Tailscale.

Known Limitations

- External storage represents a single point of failure.
- Automated backups have not yet been implemented.
- Server availability depends on host power and network connectivity.

Planned Improvements

- Automated storage monitoring.
- Container health monitoring.
- Redundant backups.
- Custom Python management tools.