# Base server and deployment

The project started on Ubuntu 26.10 and was rebuilt on Ubuntu Server 24.04.5 LTS following installer compatibility failures. The initial lab used VMware, 2 vCPU, 4 GB RAM and a 40 GB virtual disk. The original installation used LVM and ext4.

## Initial configuration

- Set the time zone to Europe/Berlin.
- Verified Chrony synchronization and NTP sources on the initial system.
- Installed an existing public SSH key in the administrator's authorized_keys file and verified access using PuTTY.
- Used sudo to obtain administrative privileges rather than directly logging in as root.
- Configured local hostname resolution; the final environment uses the my-projekt.com lab namespace.
- Preserved the Windows hosts configuration as a local name-resolution technique, with entries adjusted for the final environment.

![VMware virtual machine settings](../assets/screenshots/vm-settings.png)

*The initial VM settings show 2 virtual CPUs, 4 GB of RAM, a 40 GB disk, and NAT networking.*

## SSH hardening

The following configuration was applied and tested during the initial build. Revalidate effective settings on the final host before treating this as a current security audit.

```text
# /etc/ssh/sshd_config.d/00-security-hardening.conf
PubkeyAuthentication yes
PasswordAuthentication no
KbdInteractiveAuthentication no
PermitRootLogin no
PermitEmptyPasswords no
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowAgentForwarding no
```

Validate with `sshd -t`, inspect effective settings with `sshd -T` and reload with `systemctl reload ssh`. Keep an existing SSH session open and test a second session before disconnecting. Never publish private SSH keys.

## Deployment approach

The ISPConfig autoinstaller was used for automated service deployment. The requested stack included Apache, MariaDB, multiple PHP versions (8.2 through 8.5), passive FTP ports 40110–40210, Monit and unattended upgrades; full mail hosting was excluded. Exact installed versions and active services should be recorded in the final inventory.
