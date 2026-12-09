# Hosting and application deployment

ISPConfig provides centralized management of Apache virtual hosts, database provisioning, per-site PHP settings and DNS. This is a single-host lab, not a redundant hosting cluster.

| Application | Purpose | Status |
|---|---|---|
| WordPress | Content management | Deployed |
| Nextcloud | Private file storage and collaboration | Deployed |
| ownCloud | File storage | Deployed; warnings pending |
| Joomla | CMS | Deployed |
| OpenCart | E-commerce | Deployed; cleanup and transactions pending |

## Deployment workflow

1. Create a website in ISPConfig and assign its domain.
2. Provision an application-specific database and database user.
3. Select a compatible PHP runtime for the website.
4. Deploy application files into the website document root.
5. Complete application setup and verify access.
6. Configure HTTPS and verify trust separately.

This is a reusable operational approach, not a claim that every step has been validated for every application.

![WordPress frontend](../assets/screenshots/wordpress-frontend.png)

*The deployed WordPress homepage rendered in the browser.*

## PHP execution and storage

Apache uses event MPM and proxy_fcgi according to the December 9 report. PHP CLI 8.3.37 does not establish any individual website's runtime. PHP-FPM services 8.2, 8.3, 8.4 and 8.5 were documented, with 7.4 added for ownCloud. Exact PHP selections for the other applications are not established by the report.

Local ISPConfig client directories contain web and private areas. Database and website isolation tests remain pending.

## Network services

BIND9 provides DNS and UFW provides host-level firewall controls. The original screenshots show DNS queries for four initial application names returning the same private server IP. The ownCloud site appears in the later ISPConfig inventory; a separate DNS query for ownCloud is not supplied. Local name resolution was also tested using the Windows hosts file during the initial build.

See [application deployment completion](05-application-deployment.md) and [validation scope](06-evidence-and-validation.md).
