# Linux Multi-Site Hosting Infrastructure

**Phase 1 — Core Infrastructure & Private Cloud** | Homelab / portfolio project | In progress

A hands-on Linux infrastructure project documenting deployment, administration, troubleshooting and security of a self-hosted multi-site platform.

## Architecture

```mermaid
flowchart TD
 C[LAN clients] --> A[Apache virtual hosts]
 I[ISPConfig control panel] -. management .-> A
 I -. management .-> D[BIND9 DNS]
 C --> D
 A --> W[WordPress]
 A --> N[Nextcloud]
 A -. planned .-> J[Joomla]
 A -. planned .-> O[OpenCart]
 W --> M[(MariaDB)]
 N --> M
 P[Private CA] -. TLS trust .-> C
 P -. certificates .-> A
```

## Environment

| Component | Configuration |
|---|---|
| OS | Ubuntu Server 24.04.5 LTS |
| Hypervisor | VMware |
| Architecture | AMD64 |
| CPU / RAM / disk | 2 vCPU / 4 GB / 40 GB (lab configuration) |
| Hosting control panel | ISPConfig 3 |
| Web and database | Apache2, PHP-FPM, MariaDB |
| Network services | BIND9, SSH, UFW |
| Cloud | Nextcloud with Talk |
| Security | SSH public-key authentication, private CA, HTTPS |

## Implementation status

| Milestone | Status |
|---|---|
| Linux installation and LVM | Completed |
| Timezone and Chrony NTP | Completed during base setup |
| SSH key authentication and hardening | Completed during base setup |
| ISPConfig and virtual hosting | Deployed |
| DNS and firewall configuration | Configured |
| WordPress | Deployed |
| Nextcloud | Deployed |
| Private CA and Nextcloud TLS | Verified |
| Nextcloud Talk device detection | Verified locally; end-to-end call pending |
| Joomla and OpenCart | Planned |
| Isolation, resource and restore tests | Pending |

## Technical documentation

- [01 — Base server and deployment](docs/01-base-server.md)
- [02 — Hosting and application deployment](docs/02-hosting.md)
- [03 — Private PKI and Nextcloud](docs/03-private-cloud.md)
- [04 — Troubleshooting and verification](docs/04-troubleshooting.md)

## Scope and security

This is a private-network learning environment, not a production or high-availability service. The architecture uses a single host and therefore has single points of failure. Credentials, private keys and unredacted sensitive screenshots are excluded. Screenshots and additional validation results will be added after review.
