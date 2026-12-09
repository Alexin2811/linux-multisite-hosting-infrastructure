# Private cloud and PKI

## Nextcloud

Nextcloud was deployed as a self-hosted collaboration platform. The user confirmed successful HTTPS access and local multimedia device detection in Nextcloud Talk. A separate file-storage test was documented in the screenshot collection.

![Nextcloud dashboard](../assets/screenshots/nextcloud-dashboard.png)

*The Nextcloud dashboard loaded with recommended files, discussion, mail, and calendar widgets.*

## Private certificate authority

A private root CA was created to establish trust for HTTPS within the lab. The server certificate was issued for the Nextcloud hostname. Client systems must explicitly trust the appropriate CA certificate; private CA keys must remain protected and must never be committed.

## TLS verification

The recorded OpenSSL output for nextcloud.my-projekt.com confirmed:

- TLS 1.3
- TLS_AES_256_GCM_SHA384
- Verified peername: nextcloud.my-projekt.com
- Certificate verification: OK
- Verify return code: 0

These results refer to the recorded test, not continuous monitoring or public CA trust.

## Nextcloud Talk

The device-check interface detected a microphone and camera. This establishes local browser device discovery, not end-to-end media transmission. A call between separate clients, connectivity across NAT and any TURN requirements remain to be tested.

## Publication policy

No CA private key, server private key, passwords, or personal device identifiers should be published. Screenshots require review before inclusion.
