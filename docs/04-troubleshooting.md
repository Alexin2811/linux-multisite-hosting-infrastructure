# Troubleshooting and verification

## ISPConfig operating-system compatibility

Initial deployment targeted Ubuntu 26.10. The earlier repository documents standard and development-channel autoinstaller attempts returning:

```text
ISPConfigOSException -> Version 26.10 is not supported for ubuntu
```

Changing the ISPConfig channel did not resolve the installer OS check. The project was rebuilt using Ubuntu Server 24.04.5 LTS rather than spoofing OS metadata or forcing incompatible repositories.

## SSH diagnostic issue

The initial grep filter was case-sensitive, while the installed sshd output used capitalized directive names. A case-insensitive filter resolved the diagnostic issue (earlier repository documentation).

## Application troubleshooting

| Issue | Resolution or observed result |
|---|---|
| ownCloud PHP 8.5.13 rejection | PHP 7.4 FPM selected per site; modules installed |
| ownCloud SQLSTATE 1045 | ISPConfig database account prefix diagnosed; correct credentials enabled access |
| OpenCart HTTP 403 | Copied contents of upload into document root as site owner |
| OpenCart missing config.php | Renamed standard config-dist.php templates |
| OpenCart open_basedir warning | Private storage copy and DIR_STORAGE correction documented; storefront rendered |
| OpenCart backup move Permission denied | Cleanup deferred; not a resolved issue |

![ownCloud PHP compatibility error](../assets/screenshots/owncloud-php-compatibility.png)

*The ownCloud installer rejected the active PHP 8.5.13 runtime.*

For commands, evidence and outstanding work, see [application deployment](05-application-deployment.md).

## Evidence and remaining validation

| Check | Result |
|---|---|
| Initial SSH key login and local hostname resolution | Successful according to earlier documentation |
| ISPConfig deployment | Dashboard visible |
| WordPress access | Frontend screenshot |
| Nextcloud TLS verification | Successful in earlier recorded test |
| Talk local device discovery | Earlier documented; end-to-end call pending |
| ownCloud | Admin interface reached; warning remediation pending |
| Joomla | Installer completion; frontend and admin screenshot |
| OpenCart | Installer completion; storefront and admin screenshot |
| Database/site isolation | Pending |
| Backup restoration | Pending |
| Final service and resource inventory | Partial |
| HTTPS across all applications | Pending |

No claim of production readiness, high availability or comprehensive security certification is made.
