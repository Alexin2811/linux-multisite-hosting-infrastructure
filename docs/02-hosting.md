# Hosting and application deployment

ISPConfig provides centralized management of independent server services, including Apache virtual hosts, database provisioning, PHP settings and DNS.

## Application layout

| Application | Purpose | Status |
|---|---|---|
| WordPress | Content management | Deployed |
| Nextcloud | Private file storage and collaboration | Deployed |
| Joomla | CMS | Planned |
| OpenCart | E-commerce | Planned |

## Deployment workflow

1. Create a website in ISPConfig and assign its domain.
2. Provision an application-specific database and database user.
3. Select a PHP runtime compatible with the application.
4. Deploy application files into the website document root.
5. Complete application setup and verify access.
6. Configure HTTPS and verify trust.

The workflow is a reusable operational approach; application-specific installation details and exact PHP versions will be added as the project is finalized.

## Network services

BIND9 provides DNS management and UFW provides host-level firewall controls. Local name resolution was also tested using the Windows hosts file during the initial build. Apache virtual host configuration and firewall rules should be checked against the final host inventory. Database and website isolation tests are pending.

The server is a single-host lab, not a redundant hosting cluster.
