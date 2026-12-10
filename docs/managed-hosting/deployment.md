# Deployment Guide

## Scope

This guide covers a production service operated by Wanet Telecom Limited. FusionPBX describes itself as supporting single- and domain-based multi-tenant PBX deployments. That capability is not, by itself, evidence that every application, API, file path, database query, or FreeSWITCH operation safely isolates hostile tenants. Complete a security review and cross-tenant test plan before placing unrelated customers in a shared cell.

No cloud provider or region has been selected. Choose the provider, deployment region, data residency, availability targets, and compliance obligations before translating this design into infrastructure-as-code.

## Recommended Service Topology

Start with cells: each cell is an independently deployable and recoverable FusionPBX service unit. Cells limit the effect of noisy-neighbor issues, upgrades, and incidents. Place a tenant in a shared cell only after its isolation requirements and the cell's tested capacity are understood. Offer a dedicated cell for customers whose contractual, regulatory, or risk requirements exceed the shared-cell assurance level.

Separate the following network roles, even when some roles initially share a host:

- **Public voice edge:** SIP signaling and RTP media. Prefer a supported SBC or controlled voice edge where the design requires topology hiding, rate limits, or source restrictions. Publish only the signaling and media ports actually configured in FreeSWITCH and the SBC; derive the RTP range from the deployed profile rather than assuming a default.
- **Web ingress:** TLS termination and routing for the FusionPBX administration and tenant-facing interfaces. Keep administrative access behind a VPN, identity-aware proxy, or explicit allowlist. Do not expose database, SSH, FreeSWITCH event socket, or internal management ports publicly.
- **Application/control plane:** NGINX, PHP-FPM, and FusionPBX. Scale only after validating session storage, local file dependencies, cache behavior, and FreeSWITCH connectivity across replicas.
- **Data services:** PostgreSQL on private networking, reachable only by the application and explicitly authorized service components. Keep the FreeSWITCH internal SQLite database and other node-local state in the storage design where they are used.
- **Telephony and customer data:** FreeSWITCH nodes plus protected storage for voicemail, recordings, fax, prompts, provisioning artifacts, and attachments. Separate these from ephemeral application disks and define tenant-aware access and retention.
- **Operations:** Centralized metrics, logs, alerting, secrets management, and encrypted backups in a separate administrative trust boundary.

Use a unique, verified customer domain or subdomain for each tenant. Provision a corresponding FusionPBX domain and record its `domain_uuid` in the service inventory. Treat the FusionPBX domain as an application-level tenant context, not as a substitute for network, process, or storage isolation. Prevent customer administrators from receiving global system-admin privileges. Test cross-domain access to users, extensions, registrations, CDRs, recordings, voicemail, provisioning files, call routing, APIs, and administrative actions. A failed isolation test blocks shared-cell launch.

## Prerequisites and Decisions

Before provisioning, record:

- Provider, region, DNS zones, customer hostname pattern, certificate ownership, and data residency.
- Shared-cell and dedicated-cell eligibility, maximum cell capacity, tenant migration approach, and noisy-neighbor controls.
- Supported OS, PHP, PostgreSQL, NGINX, and FreeSWITCH versions for the selected FusionPBX and installer revisions.
- Required SIP transports, public voice-edge addresses, configured RTP range, NAT behavior, and emergency calling obligations.
- Authentication policy, MFA requirements, admin access path, customer support access, and break-glass ownership.
- Availability objectives, maintenance windows, backup retention, encryption-key custody, and approved RPO/RTO values.

The repository README points to the separate `fusionpbx-install.sh` project, whose installer installs the web server, PHP-FPM, PostgreSQL, FreeSWITCH, and related host components. Review and pin an installer revision and its package sources before use. Do not run an unpinned remote shell script as root in a production account. Build and validate an image or host configuration in a disposable environment first.

## Provisioning Sequence

1. Create isolated production, staging, and development accounts/projects. Use least-privilege identities, private subnets, default-deny network rules, and separate production credentials.
2. Provision the web ingress, application/control plane, PostgreSQL, FreeSWITCH/voice edge, persistent customer-data storage, monitoring, secret store, and backup targets. Keep database and internal FreeSWITCH management endpoints private.
3. Configure DNS and TLS. Use HTTPS for web traffic and the selected secure signaling/media controls supported by the deployment. Automate certificate renewal and alert on impending expiry.
4. Install a pinned and reviewed OS/package baseline and FusionPBX revision using the official installation project as a reference. Record all revisions and configuration inputs. Do not copy production data into lower environments.
5. Complete FusionPBX setup, create a non-default administrative identity, enable MFA where supported by the chosen authentication flow, restrict administrator ingress, and disable or remove access to the web installer after setup.
6. Store database and service credentials in the secret manager. The installer writes `/etc/fusionpbx/config.conf` on Linux and sets mode `0640`; confirm ownership, access groups, backups, and rotation match the host design. The current installer template sets PostgreSQL `sslmode = prefer`; explicitly require and verify TLS for remote managed databases rather than relying on that default.
7. Configure the SIP profiles, external addresses, NAT, RTP range, firewall, SBC, and media routing together. Confirm actual FreeSWITCH bindings and only expose the exact ports required by the configured service.
8. Apply Wanet branding, supported application settings, and reviewed service defaults. The current branding assets and fallbacks are documented in the development guide; database-backed settings may override code defaults and must be checked on an installed system.
9. Create a canary tenant and a second test tenant. Verify onboarding, normal calls, inbound/outbound routes, voicemail, recordings, provisioning, tenant admin permissions, and negative cross-tenant cases.
10. Restore a backup into an isolated environment, verify customer data and call service, complete the launch checklist below, then onboard production tenants in controlled batches.

## Data Protection and Recovery

Back up PostgreSQL consistently and include the FusionPBX configuration file, reviewed FreeSWITCH configuration, custom prompts, voicemail, recordings, fax, attachments, provisioning artifacts, and any other persistent state used by the service. Document which data is database-backed and which is filesystem/object-storage-backed. Encrypt backups in transit and at rest; restrict restore privileges and protect encryption keys separately from the backup account.

Define tenant-level export, restore, retention, and deletion procedures. A database-wide restore can affect every tenant in a shared cell; test selective tenant recovery and document when recovery requires restoring the whole cell to an isolated environment. Do not claim a tenant-specific restore objective until it has been demonstrated.

## Launch Gate

- Tenant-isolation tests pass for each tenant-facing surface and role.
- Administrative UI is not anonymously or broadly internet accessible; MFA and break-glass access have been tested.
- Database, event socket, SSH, and internal management services are not exposed to the public internet.
- SIP/RTP firewall rules match deployed profiles; test calls pass in both directions with expected media quality.
- TLS, certificate renewal, secret rotation, audit logging, and alert routing are verified.
- Backups complete, a restore drill passes, and approved RPO/RTO and retention values are recorded.
- Staging and production run pinned, reviewed versions; rollback and customer communication steps are documented.
- Capacity, support ownership, incident escalation, and maintenance windows are approved.