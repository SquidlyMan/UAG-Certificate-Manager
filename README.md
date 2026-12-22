# UAG Certificate Manager

`Get-UAGServerCertificate.ps1` is a single-file PowerShell 7 tool for Omnissa Unified Access Gateway (UAG)
appliances. Through the UAG admin REST API it reads, backs up, exports and replaces the TLS server certificates of
the Internet and Admin interfaces, and it manages the other public certificates an appliance holds: trusted
certificates on every edge service, the X.509 and RSA SecurID authentication certificates, the Secure Email
Gateway SSL certificate, and every SAML metadata document. One script, no modules, no installer.

| | |
|---|---|
| Current version | **1.09** (2026-12-21), tag `v1.09`, see [CHANGELOG.md](CHANGELOG.md) |
| Runs on | PowerShell 7.0 or later on Windows, macOS and Linux (refuses Windows PowerShell 5.1) |
| UAG releases exercised | 2503, 2606, 2609 and 2609.1 in a lab; version-aware advice for 2512, 2603 and 2606 behavior changes |
| Community thread | [Omnissa Community, UAG Certificate Manager](https://community.omnissa.com/forums/topic/72299-uag-certificate-manager-powershell-tool-community-script-updated/) |
| Status | community script, not an Omnissa product; provided as is with no support; test in a lab before touching production |

## What it never does

- It never exports or extracts the private key of the Internet or Admin interface certificate. Those come from
  the organization's certificate store; a backup written by this tool holds public material only.
- It never adds a password, private key, token or session cookie to a report or a log, and it leaves private keys out
  of the INI export. The JSON export holds the settings as the appliance returns them. UAG masks stored passwords as
  `*****`, but treat the file as sensitive.
- It never follows an HTTP redirect from the appliance (since v1.09), so a certificate upload, a password or a session
  cookie cannot be passed on to another address.
- It never changes an appliance unless a change was requested on the command line. Trust-store changes are one
  per run, written as a whole object exactly as the API returned it, and read back for verification.
- It never restarts a service silently. Before the credential prompt or the SSO browser it lists every service the
  requested change will or may restart and asks `Do you wish to continue? [y/N]`; `-ApproveRestart` answers in advance.

## Requirements

- PowerShell 7.0 or later. The script hard-fails on anything older and runs under `Set-StrictMode -Version 3.0`.
- Network access to the appliance's admin port (`-AdminPort`, default 9443).
- Authentication, one of two:
  - `-AdminCredential`: a UAG local admin account; the tool obtains a short-lived JWT and never sends the password
    on later calls.
  - `-SamlAuth`: admin SAML through a browser. Chrome and Edge are driven through the DevTools Protocol, Firefox
    is experimental, other Chromium browsers work, Safari is the macOS last resort through `safaridriver`.
    Pin a browser with `-Browser`.
- A PFX (`-PfxPath`) or a PEM chain plus key (`-CertChainPemPath`, `-PrivateKeyPemPath`) for an update.

## Quick start

```powershell
# Inspect the interface certificates, the certificate inventory and the live status
.\Get-UAGServerCertificate.ps1 -UagHost uag1-adm.example.com -SamlAuth

# Same with a local admin account
$cred = Get-Credential admin
.\Get-UAGServerCertificate.ps1 -UagHost uag1-adm.example.com -AdminCredential $cred

# Back up every certificate and SAML metadata document, and export the configuration
# (JSON plus a deployment INI for uagdeploy; the generated SP metadata needs the external host name)
.\Get-UAGServerCertificate.ps1 -UagHost uag1-adm.example.com -SamlAuth `
    -BackupPath ./Backups -ExportSettings -SamlSpHostName uag1.example.com

# Byte-exact copy of the Admin UI's own INI export, for comparison or as a baseline
.\Get-UAGServerCertificate.ps1 -UagHost uag1-adm.example.com -SamlAuth `
    -ExportSettings -ExportFormat INI -AdminUIINI

# Replace both interface certificates from a PFX (password prompted)
.\Get-UAGServerCertificate.ps1 -UagHost uag1-adm.example.com -SamlAuth -PfxPath ./uag.pfx

# Full rotation on UAG 2606 or later: read, back up, export, apply, verify, sessions preserved
.\Get-UAGServerCertificate.ps1 -UagHost uag1-adm.example.com -SamlAuth `
    -Pipeline -PfxPath ./uag.pfx -BackupPath ./Backups -ExportSettings -ApproveRestart

# Older releases: drain sessions first
.\Get-UAGServerCertificate.ps1 -UagHost uag1-adm.example.com -SamlAuth `
    -Pipeline -WithQuiesce -DrainTimeoutMinutes 30 -PfxPath ./uag.pfx -BackupPath ./Backups

# Add a trusted CA to a reverse proxy, later remove it by name
.\Get-UAGServerCertificate.ps1 -UagHost uag3-adm.example.com -SamlAuth `
    -AddTrustedCert ./corp-root-ca.pem -TrustedCertTarget ReverseProxy -ReverseProxyInstance vCenter
.\Get-UAGServerCertificate.ps1 -UagHost uag3-adm.example.com -SamlAuth `
    -RemoveTrustedCert corp-root-ca -TrustedCertTarget ReverseProxy -ReverseProxyInstance vCenter

# Quick reference, no connection
.\Get-UAGServerCertificate.ps1 -Help
```

The comment-based help carries 27 worked examples and every parameter: `Get-Help .\Get-UAGServerCertificate.ps1 -Full`.

## Modes

| Mode | Selected by | What happens |
|---|---|---|
| Get (default) | no certificate parameters | Reports both interface certificates (serial, issuer, subject, expiry, days left), the UAG version with version-aware notes, Blast and Tunnel proxy certificate state, SEG SSL certificate state, UEM configuration locks, and the Certificate Inventory. `-BackupPath` saves the chains, one PEM per inventory certificate and every SAML metadata document; `-ExportSettings` writes the configuration. |
| Update | `-PfxPath`, or `-CertChainPemPath` with `-PrivateKeyPemPath` | Replaces the certificate on the Internet interface, the Admin interface or both (`-Interface`); with `-Interface SEG` or `All` also the Secure Email Gateway SSL certificate (PFX only). Refuses `-BackupPath`: back up in a separate Get run or use the pipeline. |
| Pipeline | `-Pipeline` plus certificate parameters | Read, back up (chains, inventory PEMs, SAML metadata, optional export, one timestamp per run), optional quiesce and drain, update, unquiesce, verify, with a live elapsed timer. Rides out the management-service restart on port 9443 and re-authenticates when needed. |
| Quiesce | `-Quiesce` / `-Unquiesce` | Manual step-by-step rotation. |
| Configuration lock | `-LockConfig` / `-UnlockConfig -Service Tunnel\|SEG\|ContentGateway` | The Admin UI's Lock Configuration toggle for a UEM edge service; an unlock re-initializes the gateway unless `-NoReinitialize`. |
| Trust store | `-AddTrustedCert` / `-RemoveTrustedCert` with `-TrustedCertTarget`, `-X509CaCertPemPath` / `-RemoveX509CaCert`, `-SecurIdCertPemPath` | One public-certificate change per run on Horizon, a reverse proxy, Tunnel, SEG, Content Gateway, Appliance Updates or an outbound proxy, on the X.509 CA list or on the SecurID server certificate. |
| Help | `-Help` | Quick reference, no connection. |

## Output files

All files of one run share one timestamp. Nothing is ever overwritten.

| File | Content |
|---|---|
| `<host>-<Internet_Interface\|Admin_Interface>-<stamp>.pem` | The served certificate chain, public part only |
| `<host>-<Location>-<Name>-<stamp>.pem` | One PEM per Certificate Inventory entry (trusted certificates, proxy certificates, IdP signing and encryption certificates, syslog CAs, ...) |
| `<host>-SAML-<IdP\|SP\|UagIdP\|SPGenerated>-<name>-<stamp>.xml` | Every SAML metadata document: each uploaded IdP metadata as the exact bytes, each uploaded SP metadata, the appliance's own IdP metadata when it acts as an IdP, and with `-SamlSpHostName` the SP metadata it generates for Horizon, each SAML reverse proxy and admin SAML |
| `<host>-settings-<stamp>.json` | The full configuration as the API returns it |
| `<host>-settings-<stamp>.ini` | Default: a deployment INI for the PowerShell `uagdeploy` package, a superset of the Admin UI export with the OVF block and the deploy-only keys filled in. `-AdminUIINI`: a byte-exact copy of the Admin UI export |
| `<stem>-<Section>-<key>.pem\|.xml\|.pub` | Side files for every value `uagdeploy` reads from a file: proxy certificates, trusted certificates, IdP and SP metadata, SSH public keys; the INI line carries the absolute path |
| `UAGCertManager.log` | Append-only audit log in the script folder, or `-LogPath` |

## UAG release awareness

The tool reads the appliance version from `/rest/v1/monitor/stats` and prints advice for the release it finds.

| Release | Behavior the advice covers |
|---|---|
| 2512 | Up to ten TLS certificates on the Internet interface, selected by SNI, for Horizon and web reverse proxy traffic on 443 only; Blast on 8443 still serves one certificate |
| 2603 | Multi-certificate matching on SAN only; `X-XSS-Protection` dropped from the default response headers |
| 2606 | Session-preserving certificate replacement (a plain `-Pipeline` without `-WithQuiesce` is the recommendation), ECC and ECDSA certificates, AlmaLinux 9.6, a dedicated SAML signing certificate |

## Service restart notice

| Change | Restart |
|---|---|
| Admin interface certificate apply | will: management service on 9443, about a minute |
| UEM configuration lock change; a Tunnel, SEG or Content Gateway trusted-certificate write; an unlock with re-initialization | will: the gateway process, measured 10 to 51 s after the write, out of the statistics for 1 to 5 min |
| Internet interface apply before 2606, SEG SSL certificate, Horizon trusted certificate, X.509 and SecurID writes | may |
| Reverse proxy, Appliance Updates and outbound proxy trusted-certificate writes | none, measured |

## Repository layout

```
Get-UAGServerCertificate.ps1   the tool, v1.09 (6,878 lines, 45 parameters, 27 examples)
README.md                      this file
CHANGELOG.md                   every version, newest first
LICENSE                        terms of use
```

## Versions

This repository starts at v1.09. Earlier versions are described in [CHANGELOG.md](CHANGELOG.md) and are not offered for
download, because every version up to v1.08 has the redirect problem fixed in v1.09. Please replace any older copy.

The script reports its own version in the `-Help` header and in every audit-log session header. The SHA-256 of the
v1.09 file is `0acbed2e4bbb28f6cf6a350f08a157637de87553b992a3e3dfc8ed4db5a53ce5`:

```powershell
Get-FileHash ./Get-UAGServerCertificate.ps1 -Algorithm SHA256
```

## Known issues in v1.09

- A certificate upload and an `-AdminCredential` sign-in have only been tested offline with v1.09, not yet on a live
  appliance. Try a replacement on a test appliance first.
- `enabledAdvancedFeatures` is always written empty in the deployment INI. Check it by hand if you use it.
- The Certificate Inventory can miss the appliance's own identity provider certificate and certificates attached to
  custom executables.
- The 2512 multiple-certificate feature on the Internet interface is not reported or rotated.
- SEG SSL certificate rotation is unit-tested only. I have not run it against a live Secure Email Gateway.
- An unset UEM configuration ID in the SEG / Content Gateway sections is written as an empty pointer, unverified
  against an Admin UI export.

## Feedback

Questions, results and requests are welcome in the community thread linked at the top, or as an issue here. Please leave
host names, certificates and log files with private details out of anything you post.

## Disclaimer

The script prints its own notice on every run: it is provided as is, without warranty, and the operator accepts
responsibility for any damage or data loss. Run it against a lab appliance first.
