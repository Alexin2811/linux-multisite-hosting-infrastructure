# Troubleshooting and verification

## ISPConfig operating-system compatibility

Initial deployment targeted Ubuntu 26.10. Both standard and development-channel autoinstaller attempts returned:

```text
ISPConfigOSException -> Version 26.10 is not supported for ubuntu
```

Changing the ISPConfig channel did not resolve the installer OS check. The project was rebuilt using Ubuntu Server 24.04.5 LTS rather than spoofing OS metadata or forcing incompatible repositories.

## SSH diagnostic issue

The initial grep filter was case-sensitive, while the installed sshd output used capitalized directive names. A case-insensitive filter resolved the diagnostic issue.

## Evidence and remaining validation

| Check | Result |
|---|---|
| Initial SSH key login | Successful |
| Initial local hostname resolution | Successful |
| ISPConfig deployment on rebuilt host | Successful according to project results |
| WordPress access | Successful |
| Nextcloud HTTPS certificate verification | Successful in recorded test |
| Talk local device discovery | Successful |
| Joomla and OpenCart | Pending |
| End-to-end Talk call | Pending |
| Database/site isolation | Pending |
| Backup restoration | Pending |
| Final service and resource inventory | Pending |

Screenshots will be added following review and redaction. No claim of production readiness, high availability or comprehensive security certification is made.
