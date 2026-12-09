# Evidence and validation scope

This document distinguishes source screenshots, documented implementation and remaining validation. The December 9 report describes a local educational hosting platform. Earlier repository documentation records previous milestones.

| Claim | Source reference | Evidence status |
|---|---|---|
| Initial VMware VM settings | scr-1.jpg | [2 vCPUs, 4 GB RAM, 40 GB disk, NAT](../assets/screenshots/vm-settings.png) |
| Ubuntu 24.04.5 LTS; private IP 192.168.152.200 | scr-2.jpg, scr-4.jpg | Visible screenshot |
| SSH directives | scr-5.jpg | Visible configuration excerpt; effective settings not retested |
| ISPConfig dashboard | scr-11.jpg | Visible screenshot |
| UFW inactive then active | scr-15.jpg, scr-16.jpg | Historical screenshots; current rules not retested |
| DNS resolution for four sites | scr-28.jpg | Visible query output |
| Five sites and separate DB accounts | owncloud-1.jpg, owncloud-2.jpg, owncloud-3.jpg | Visible panel inventory; isolation not tested |
| WordPress frontend | wp-site.jpg | [Homepage rendered](../assets/screenshots/wordpress-frontend.png) |
| Nextcloud interface | scr-38.jpg | [Dashboard with widgets](../assets/screenshots/nextcloud-dashboard.png) |
| Nextcloud TLS | Existing docs/03-private-cloud.md | Earlier documented recorded test, not independently rerun |
| ownCloud runtime error | Report figure 1 | Reported PHP compatibility error |
| ownCloud admin warnings | Report figure 2 | Warnings recorded in the deployment report |
| ownCloud personal settings | owncloud-9.jpg | [Settings for an administrator account](../assets/screenshots/owncloud-settings.png) |
| Joomla installed | Report figure 3; joomla-1.jpg, joomla-2.jpg | [Joomla installer completion](../assets/screenshots/joomla-installation-complete.png) and archive overview |
| OpenCart installer and catalog | Report figures 4–5; opencart-4.jpg | Installer completion recorded in the report. [OpenCart storefront](../assets/screenshots/opencart-storefront.png) |
| OpenCart storage correction | Report section 06 | Documented; final config not supplied |
| MariaDB bound on IPv4 and IPv6 | Report section 01 | Documented; external reachability unknown |

Original archive filenames are provenance references, not repository links. The linked PNGs come from the deployment report and its accompanying screenshots. The WordPress, Nextcloud, and ownCloud screenshots were cropped to show the application interfaces. The ownCloud account identifiers and VMware host path were redacted. The archive is not included because it contains account identifiers, administrative screenshots and installer forms.

## Remaining checks

- Recheck effective SSH settings, UFW policy and MariaDB binding/access restrictions.
- Verify DNS and TLS separately for every site.
- Validate cross-site filesystem and database isolation.
- Address legacy PHP runtime and ownCloud warnings.
- Verify OpenCart storage paths and clean installer/backup files after review.
- Test Nextcloud Talk end-to-end, OpenCart transactions in a safe test environment, backups and restoration.

No live-server commands were run for this documentation review. The evidence supports deployment status, not comprehensive security or production readiness.
