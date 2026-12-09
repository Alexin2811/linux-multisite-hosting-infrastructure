# Application deployment completion — 2026-12-09

Source: MULTISITE_Report_2026-12-09.docx and accompanying screenshots. Commands below are historical commands or reported diagnostics, not an unattended installation script. The report documents the installation of the remaining three applications without globally changing PHP.

## ownCloud

The installer reported incompatibility with PHP 8.0 and showed PHP 8.5.13 in use. The project installed PHP 7.4 FPM, registered it in ISPConfig Additional PHP Versions and selected it for ownCloud.

```bash
sudo apt install php7.4-fpm
sudo apt install php7.4-mysql php7.4-zip php7.4-xml \
  php7.4-intl php7.4-mbstring php7.4-gd php7.4-curl
sudo systemctl restart php7.4-fpm
```

`apt install` installs the requested runtime and modules; `sudo` is required for package management. The restart applies changes to that FPM service. MySQL, ZIP, XML, intl, mbstring, GD and cURL provide database access, archives, XML processing, internationalization, multibyte strings, image handling and HTTP access respectively. The FPM configuration directory is `/etc/php/7.4/fpm` and pools are in `pool.d`. The exact socket is not established.

PHP 7.4 is past upstream support. This is an isolated lab workaround; package availability and security support must be checked before reproduction.

![ownCloud PHP compatibility error](../assets/screenshots/owncloud-php-compatibility.png)

*The ownCloud installer rejected the active PHP 8.5.13 runtime.*

### Database authentication

The report records SQLSTATE 1045 and an initial username lookup returning no matching user. ISPConfig client C5 account prefixes were identified as relevant. The following diagnostic was proposed:

```bash
sudo mariadb -e "SELECT User, Host FROM mysql.user WHERE User LIKE '%owncloud%';"
```

`-e` executes the SQL statement and exits. This read-only query lists matching account names and allowed hosts, not passwords. The final credentials are deliberately omitted. The administration interface was reached, but warnings about HTTP, caching, cron, locking and integrity remain unverified.

![ownCloud administration warnings](../assets/screenshots/owncloud-admin-warnings.png)

*The ownCloud administration interface displayed warnings about HTTP, caching, cron, file locking, and integrity checks.*

## Joomla

An existing virtual host was used and the installation wizard confirmed success. Additional archive screenshots show the frontend and admin dashboard. The wizard displayed Output Buffering as On; setting `output_buffering = Off` per site in ISPConfig was proposed, not confirmed. No full functionality or HTTPS test is established.

![Joomla installer completion](../assets/screenshots/joomla-installation-complete.png)

*Joomla reported installation success and showed Output Buffering as On.*

## OpenCart

### HTTP 403 and document root

The report describes a full project archive extracted into the document root with no top-level `index.php`. The documented correction was:

```bash
sudo ls -la /var/www/opencart.my-projekt.com/web/
sudo -u web3 cp -a /var/www/opencart.my-projekt.com/web/upload/. \
  /var/www/opencart.my-projekt.com/web/
```

`ls -la` lists hidden entries and detailed metadata. `sudo -u web3` runs the copy as the site account. `cp -a` preserves attributes; `upload/.` selects the directory contents, including hidden entries. The installer opened afterward. Recheck paths and ownership before repeating.

### Configuration templates and database

The report documents renaming the root and admin `config-dist.php` templates:

```bash
sudo -u web3 mv /var/www/clients/client3/web3/web/config-dist.php \
  /var/www/clients/client3/web3/web/config.php
sudo -u web3 mv /var/www/clients/client3/web3/web/admin/config-dist.php \
  /var/www/clients/client3/web3/web/admin/config.php
```

`mv` renames the files. Do not repeat this on an already configured site. The report records MySQLi, localhost, TCP port 3306, table prefix `oc_` and a dedicated ISPConfig client C3 database account. Credentials are excluded.

### Storage and PHP restrictions

```bash
sudo -u web3 cp -a /var/www/clients/client3/web3/web/system/storage \
  /var/www/clients/client3/web3/private/
sudo grep -n 'DIR_STORAGE' /var/www/clients/client3/web3/web/{config.php,admin/config.php}
```

The copy preserves the original storage. `grep -n` prints matching lines with their line numbers; shell brace expansion selects both configuration files. The report records `/storage/` as the original invalid path and the following corrected target:

```php
define('DIR_STORAGE', '/var/www/clients/client3/web3/private/storage/');
```

The reported correction retained `open_basedir` and the storefront rendered. No final independent path/permission check is supplied. Moving backup configurations encountered Permission denied and cleanup was deferred. Before wider access, verify and remove sensitive backup copies from the document root, review installer and upload directories, and confirm the old storage is no longer needed. Do not delete files blindly.

The demo catalog rendered; payment, checkout, order processing and a comprehensive functional test were not performed.

![OpenCart installer completion](../assets/screenshots/opencart-installation-complete.png)

*OpenCart reached step 4 of 4 and still displayed the installer-directory cleanup reminder.*

![OpenCart storefront](../assets/screenshots/opencart-storefront.png)

*The OpenCart demo catalog rendered a category page with three products.*

See [evidence and validation scope](06-evidence-and-validation.md) for source references.
