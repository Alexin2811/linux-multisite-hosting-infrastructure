# Linux Multi-Site Hosting Infrastructure

**Application deployment complete (5/5)** · Private-network homelab · Security and operational validation ongoing

A hands-on Linux system administration portfolio documenting a single-host, ISPConfig-managed hosting platform. The project demonstrates application deployment, per-site PHP runtime selection, database provisioning, private PKI and practical troubleshooting. It is not a production or high-availability deployment.

## Architecture

```mermaid
flowchart TD
    C[LAN clients] --> D[BIND9 DNS]
    C --> A[Apache name-based virtual hosts]
    I[ISPConfig 3] -. management .-> D
    I -. management .-> A
    I -. provisioning .-> M
    A --> F[Per-site PHP-FPM]
    F --> W[WordPress]
    F --> N[Nextcloud]
    F --> OC[ownCloud - PHP 7.4]
    F --> J[Joomla]
    F --> O[OpenCart]
    W --> M[(Local MariaDB)]
    N --> M
    OC --> M
    J --> M
    O --> M
    P[Private CA] -. client trust .-> C
    P -. verified Nextcloud certificate .-> A
```

All services shown are within the single-host lab, except the clients. The CA is a logical trust component, not an additional server. DNS and HTTPS validation have different scopes; see the validation notes.

## Environment

| Component | Configuration |
|---|---|
| OS | Ubuntu Server 24.04.5 LTS |
| Virtualization | VMware; AMD64; 2 vCPU / 4 GB RAM / 40 GB disk (initial lab configuration) |
| Hosting panel | ISPConfig 3 |
| Web server | Apache2; event MPM and proxy_fcgi |
| PHP | CLI 8.3.37 in the December 9 report; PHP-FPM 8.2–8.5 plus 7.4 |
| Database | Local MariaDB; application-specific databases and accounts |
| Network services | BIND9, SSH, UFW |
| Lab server | 192.168.152.200 (private IPv4 address) |
| TLS | Private CA; recorded Nextcloud certificate verification |

PHP 7.4 is a legacy compatibility workaround in an isolated lab, not a recommended public-hosting runtime. Nginx, distributed storage and redundant backends are not part of this deployment.

## Application status

| Application | Role | Observed or documented result |
|---|---|---|
| WordPress | CMS | Deployed; frontend screenshot |
| Nextcloud | File storage and collaboration | Deployed; recorded TLS verification; local Talk device discovery |
| ownCloud | File storage | Installed; administration interface reached; security warnings remain unverified |
| Joomla | CMS | Installer completion and frontend/admin screenshots |
| OpenCart | E-commerce | Installer completion, storefront and admin dashboard; checkout not tested |

## Engineering highlights

- Independent Apache virtual hosts managed through ISPConfig.
- Per-site PHP-FPM selection without globally downgrading PHP.
- MariaDB authentication troubleshooting, including ISPConfig client prefixes.
- Correcting OpenCart document-root layout and missing configuration templates.
- Relocating OpenCart storage into the site's private directory while retaining `open_basedir`; final cleanup remains pending.
- SSH hardening, private PKI and targeted TLS verification from earlier milestones.

## Technical evidence

The [evidence and validation index](docs/06-evidence-and-validation.md) records the source materials and scope of each claim. The table links to five screenshots recovered from the deployment report.

| Evidence | What it establishes |
|---|---|
| [ownCloud PHP compatibility error](assets/screenshots/owncloud-php-compatibility.png) | Installer rejected PHP 8.5.13 |
| [ownCloud administration warnings](assets/screenshots/owncloud-admin-warnings.png) | Administration interface reached; not evidence of hardening completion |
| [Joomla installer completion](assets/screenshots/joomla-installation-complete.png) | Installer reported success; output buffering warning visible |
| [OpenCart installer completion](assets/screenshots/opencart-installation-complete.png) | Installer reached step 4/4; cleanup reminder remains |
| [OpenCart storefront](assets/screenshots/opencart-storefront.png) | Demo catalog and categories rendered |

## Documentation

- [01 — Base server and deployment](docs/01-base-server.md)
- [02 — Hosting and application deployment](docs/02-hosting.md)
- [03 — Private PKI and Nextcloud](docs/03-private-cloud.md)
- [04 — Troubleshooting and verification](docs/04-troubleshooting.md)
- [05 — Application deployment completion](docs/05-application-deployment.md)
- [06 — Evidence and validation scope](docs/06-evidence-and-validation.md)

## Security and limitations

Application installation is complete. Full TLS coverage, effective firewall and database access controls, cross-site isolation, ownCloud warning remediation, OpenCart backup/installer cleanup, backup restoration and end-to-end functional tests are not established. The December 9 report records MariaDB listening on IPv4 and IPv6; socket binding alone does not establish network reachability. PHP 7.4 requires a supported upgrade path before any public deployment.

No private keys, live credentials, raw configuration backups or original archives are included in this update. Do not expose this lab to the public internet without a separate security review.
