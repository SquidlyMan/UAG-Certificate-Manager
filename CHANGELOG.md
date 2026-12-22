# Changelog

All notable changes to `Get-UAGServerCertificate.ps1`. Dates are the script's own `Last Changed` header. Only
v1.09 is offered for download here, because every earlier version has the redirect problem it fixes.

## v1.09 (2026-12-21)

6,878 lines, 45 parameters, 27 examples. Security fix: **replace every earlier version with this one.** Tested offline,
and live on UAG 2609.1 with SAML sign-in: report, inventory, backups, settings export, quiesce and
un-quiesce.

### Security
- The tool never follows an HTTP redirect from the appliance address. PowerShell follows a redirect on a `PUT` and, for
  every code but 303, sends the body again, so up to v1.08 a redirected certificate upload handed the PFX and its password, or the private key and
  chain, to the redirect target. The SAML session cookie went along, and on a 307 or 308 the sign-in body with the admin
  password did too. Every appliance call now carries `MaximumRedirection = 0`, and a redirect is reported as a failure.
- A redirect is most often an expired SAML session. The error message says so and asks for a new sign-in.
- An upload which was redirected used to end without an error. It now fails, so a run cannot report a certificate change
  the appliance never made.

### Fixed
- Deployment INI: `dsComplianceOS` carries the appliance's own value from `/v1/config/system`. It was always `false`.
- Deployment INI: `ipMode2` is written as the allocation mode, as `ipMode0` and `ipMode1` already were.
- Deployment INI: a static IPv6 prefix is written as `v6ipprefixN`, the name uagdeploy reads, not as the API's
  `ipv6prefixN`. `-AdminUIINI` keeps the API name.

### Changed
- Help, comments and example host names are generic. No parameter or function was added, removed or renamed.

### Not verified live
- A certificate upload with v1.09, `-AdminCredential` with v1.09, a real redirect from an appliance, `ipMode2`, a static
  IPv6 prefix, and `dsComplianceOS=true`. All of them are covered offline only.

### Known
- `enabledAdvancedFeatures` is still written empty: it has the gap `dsComplianceOS` had.

## v1.08 (2026-11-01)

6,863 lines, 45 parameters, 27 examples. Tested offline and live on UAG 2609: the
`-AdminUIINI` export is byte-identical to the Admin UI export.

### Changed
- SEG and Content Gateway sections are written as the 2609 Admin UI writes them, in both export modes:
  `[AirwatchSecureEmailGateway]` opens with `memConfigurationId=<id>`, `[AirWatchContentGateway]` (capital W) opens with
  `cgConfigId=<id>` (the REST `cgConfigurationId`, renamed to the only key uagdeploy reads), neither carries a
  `secureEmailGatewayEnabled` / `contentGatewayEnabled` line (the module reads the two sections whenever
  `apiServerUsername` is set, never off a flag), and the UI mode drops `healthCheckUrl` from the Content Gateway section
  as the UI does. A deployment export from v1.04 to v1.07 wrote `cgConfigurationId`, which the module ignores, so the
  Content Gateway configuration ID was lost on deploy.
- `-Quiesce` and `-Unquiesce` poll the statistics every 10 seconds for up to 5 minutes until the quiesce flag reads back
  as requested and the overall status shows it (`QUIESCE` after a quiesce, `RUNNING` after an un-quiesce), then print the
  settled status. They used to print the pre-change status and exit.
- Certificate Inventory: one `OutboundProxy:<name>` heading per outbound proxy.

## v1.07 (2026-11-01)

6,775 lines, 45 parameters, 27 examples. Tested offline and live on UAG 2609.

### Changed
- `-AdminUIINI` writes `[SAMLServiceProviderMetadata]` the way the 2609 Admin UI does: between `[SSLCertAdmin]` and
  `[IDPExternalMetadata1]`, with `spNameN`, an empty `metadataXmlN=` pointer and `encryptAssertionN`; the side file is
  still written. The default export emits the section at the same position (it used to follow the IdP sections).
- `-AdminUIINI` writes no BOM when the appliance is 2609 or later; the 2609 Admin UI export has none. 2503 and 2606
  keep the BOM, as do the deployment exports.

## v1.06 (2026-10-31)

6,763 lines, 45 parameters, 27 examples. Tested live on UAG 2609 in Get mode.

### Added
- SAML metadata backup. With `-BackupPath` (Get mode and the pipeline backup step) every SAML metadata document
  the appliance holds is written as `<host>-SAML-<Kind>-<name>-<stamp>.xml`: `IdP` (each uploaded identity
  provider metadata, the exact decoded bytes), `SP` (each uploaded service provider metadata, completed from
  `GET /rest/v1/config/sp-metadata/{name}` when the aggregate lacks the XML), `UagIdP` (the appliance's own IdP
  metadata when it acts as an identity provider) and, with the new `-SamlSpHostName <host>` parameter,
  `SPGenerated`: the SP metadata the appliance generates for Horizon, each SAML-authenticated reverse proxy and
  admin SAML. `-SamlSpHostName` requires `-BackupPath` and accepts a host name or an IPv4 address.
- `[SAMLServiceProviderMetadata]` in the default (deployment) INI export, with `spNameN`, `metadataXmlN=<side
  file>` and `encryptAssertionN`, placed after `[IDPExternalMetadataN]`; the `-AdminUIINI` mode omits it because
  the Admin UI export never writes one.
- `Export-UagSettings` fills an empty `serviceProviderMetadataList` in the aggregate from the dedicated endpoint
  before writing JSON and INI.
- New functions `Invoke-UagXmlGet` (redirects off, the body must be SAML 2.0 metadata, a login page is `$null`),
  `Get-UagSpMetadataItems`, `Get-UagSamlMetadataSet`, `Save-UagSamlMetadata`.

## v1.05 (2026-10-30)

6,403 lines, 44 parameters, 26 examples. Tested live on UAG 2606 and 2609.

### Added
- Certificate Inventory in Get mode (`-NoInventory` skips it): every certificate the configuration holds, by
  location (trusted certificates per edge service, Appliance Updates, outbound proxies, Workspace ONE
  Intelligence, syslog TLS, IdP signing and encryption certificates, admin SAML, JWT, OIDC, OCSP, custom
  executables, proxy certificates, SEG SSL, the X.509 CA list, the SecurID server certificate, the two interface
  certificates). Private keys are noted as present and never read. With `-BackupPath` one PEM per public
  certificate is written.
- Trust-store writes, one change per run, whole-object PUT as returned, read back and compared:
  `-AddTrustedCert <file>` / `-RemoveTrustedCert <name>` with `-TrustedCertTarget Horizon | ReverseProxy
  (-ReverseProxyInstance) | Tunnel | SEG | ContentGateway | ApplianceUpdates | OutboundProxy (-OutboundProxyName)`
  and `-TrustedCertName`; `-X509CaCertPemPath` / `-RemoveX509CaCert` on the X.509 authentication method (one PUT,
  never creates the method, never removes the last CA); `-SecurIdCertPemPath` on the SecurID method.
- Service restart notice before any credential prompt or SSO browser, with `-ApproveRestart` (every parameter
  set) to answer it in advance; a run without a console stops and asks for the switch instead of hanging.
- Blob side files in the default INI export for every value `uagdeploy` reads from a file: `trustedCertN`,
  `metadataXmlFile` (the decoded IdP metadata bytes), `sshPublicKeyN`.
- UEM safety around writes: no write unless the service is RUNNING, a settle window after the write (a seen
  restart followed by RUNNING twice, or RUNNING for 90 s), a third read after settling.

### Changed
- Backup chains are written as real PEM (the API returns a bare string; v1.04 wrote one quoted JSON line).
- One timestamp per run on every backup file; the pipeline backup step writes chains, export and inventory
  PEMs flat in `-BackupPath`.
- Export console lines share one label column and show side files under `-BackupPath` as typed.
- SEG and Content Gateway are written as `[AirwatchSecureEmailGateway]` and `[AirwatchContentGateway]` in both
  export modes, the sections the deploy module reads; a combined `[Airwatch]` section cannot carry them.
- A trust-store run with no change ends with "No change was made; nothing was written to the appliance."
- `Get-UagAwLockReport` returns a plain array (the comma form nested on PowerShell 7.6).
- Restart timings in the notice and the wait messages: 10 to 51 s after the write, 1 to 5 minutes out of the
  statistics; Reverse Proxy, Appliance Updates and Outbound Proxy writes measured restart-free.

## v1.04 (2026-10-25)

4,091 lines, 33 parameters, 20 examples. Built and tested against UAG 2606.

### Added
- Admin UI export parity on 2606 for `-AdminUIINI`: the five SSH keys read from `/rest/v1/config/system` and
  merged into both exports, `supportedBindingsN`, `tunnelConfigurationId=`, the SNMP placeholders,
  `originHeaderDetailsList` last in its section, the UI's quoting of values holding `"` or `#`, `idpBindingType`
  mapped to `POST` / `ARTIFACT`, `[SyslogServerSettingsN]` read by name. Byte-exact against 2606 exports.
- Secure Email Gateway SSL certificate: report (thumbprint and alias) and rotation with `-Interface SEG` or
  `All`, `-SegPfxPath` and `-SegPfxAlias`; a missing SEG is a notice, not a failure.
- UEM configuration lock: `-LockConfig` / `-UnlockConfig -Service Tunnel | SEG | ContentGateway`,
  `-NoReinitialize`, `-RestartWaitMinutes`; Get mode prints a Configuration Lock block.
- Multi-line values in the INI export become side files (`<stem>-<Section>-<key>.pem`) with the absolute path on
  the INI line, as `uagdeploy` expects.
- `Wait-UagApiRecovery` before the verify step of a pipeline without quiesce (the 9443 restart after an apply
  used to break it); the recovery probe and the verify step accept only a real details object, never a followed
  redirect to the SAML login page.

## v1.03 (2026-08-31)

2,937 lines, 26 parameters, 10 examples.

### Added
- UAG version detection from `/rest/v1/monitor/stats` (`Get-UagVersion`, dotted `YY.MM[.patch]` and bare forms)
  and a Version-Aware Certificate Notes block in Get mode covering the 2512, 2603 and 2606 behavior changes.
- Blast and Tunnel Proxy Certificate report from the Horizon edge service (subject, expiry, SHA-256, or "Not
  configured").
- Deployment readiness of the default INI export: the `[General]` OVF block in Admin UI order, `ipMode`
  normalization to allocation modes, derived UEM enable flags, `dsComplianceOS` and `enabledAdvancedFeatures`
  defaults, `isSyslogSettingChanged`, TLS keys kept in `[General]`.

## v1.02 (2026-06-23)

2,679 lines, 26 parameters, 10 examples.

### Added
- Pipeline mode (`-Pipeline`): read, back up, optional quiesce and drain (`-WithQuiesce`, `-DrainTimeoutMinutes`,
  `-ForceUpdate`, `-OverallTimeoutMinutes`), update, unquiesce with the API recovery window
  (`-UnquiesceWaitMinutes`), verify; live elapsed timer; the PFX password is taken before quiesce so the run is
  unattended; SAML re-authentication when the management service restarts.
- `-AdminUIINI`: a byte-exact reproduction of the Admin UI's INI export (verified against a 2503 export).

## v1.00 and v1.01

Not archived.

## v0.98 (2026-05-05)

1,720 lines, 19 parameters, 8 examples. First community alpha.

### Added
- Get mode: serial, issuer, subject, expiry and days remaining for the Internet and Admin interface
  certificates, with `-ExpiryWarningDays`; optional PEM chain backup (`-BackupPath`); settings export
  (`-ExportSettings`, `-ExportFormat JSON | INI | Both`).
- Update mode from PEM (`-CertChainPemPath`, `-PrivateKeyPemPath`) or PFX (`-PfxPath`, `-PfxAlias`, password
  prompted), on one or both interfaces (`-Interface`).
- `-Quiesce` / `-Unquiesce`.
- Authentication with `-AdminCredential` (JWT) or `-SamlAuth` (browser SSO; Chrome and Edge through the DevTools
  Protocol, Firefox, Chromium-family browsers, Safari through `safaridriver`; `-Browser` to pin one).
- `-SkipCertificateCheck`, `-AdminPort`, `-LogPath` and the append-only audit log `UAGCertManager.log`.
