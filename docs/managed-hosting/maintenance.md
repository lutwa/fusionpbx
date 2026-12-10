# Maintenance Guide

## Operating Principles

Operate each cell as a versioned service with an owner, support path, tenant inventory, dependency inventory, change history, and recovery plan. Keep production, staging, and development credentials and data separate. Record the service tier and approved availability, RPO, RTO, retention, and maintenance-window values; those values are business decisions and must not be inferred from this guide.

## Routine Operations

### Daily

- Review availability and error alerts for web ingress, PHP-FPM, PostgreSQL, FreeSWITCH, SIP registration, and call completion.
- Check backup completion and failures, certificate expiry alerts, storage capacity, database health, and FreeSWITCH resource pressure.
- Triage suspected tenant-isolation failures or unusual authentication, provisioning, or call-routing activity as security incidents.

### Weekly

- Review capacity trends for CPU, memory, database connections/size, concurrent calls, call setup failures, RTP loss/jitter, and recording/voicemail storage.
- Review failed jobs, service restarts, SIP abuse/rate-limit events, audit events, and unresolved customer-impacting issues.
- Confirm new tenants have owners, correct domains, approved service settings, and support contacts.

### Monthly and Quarterly

- Apply routine OS and dependency security updates through staging and an approved maintenance window.
- Perform a restore drill at the cadence required by the service tier; a quarterly full recovery exercise is a reasonable starting point until a stricter policy is agreed.
- Review privileged accounts, MFA, service identities, firewall rules, secret age, expiring certificates, and customer access.
- Exercise cell failover and disaster recovery at the approved cadence. Include DNS, database recovery, persistent media, and customer communications.
- Review tenant retention and deletion queues, vendor dependencies, capacity headroom, and actual service objectives against customer commitments.

## Backups and Restore

Maintain encrypted, access-controlled backups for PostgreSQL and all persistent FusionPBX/FreeSWITCH state, including `/etc/fusionpbx/config.conf`, required FreeSWITCH configuration, voicemail, recordings, fax, prompts, attachments, provisioning artifacts, and storage/object metadata. Confirm the backup scope against the actual deployment; state may be in a managed database, host volumes, object storage, or more than one of these.

Use database-consistent backups and, where selected, point-in-time recovery. Keep independent backup credentials and encryption keys. Alert on missed backups, age beyond the service objective, and restore failures. Test both a full-cell restore and tenant-level export/restore; document cross-tenant impact when selective recovery is not available. Never test restore procedures against production data paths.

## Release and Patch Management

Track FusionPBX upstream revisions, Wanet patch revisions, OS packages, PHP, PostgreSQL, NGINX, FreeSWITCH, and the separate installer revision. Subscribe to upstream security notices and relevant vendor advisories. Prioritize security fixes according to severity and exposure, but test compatibility before production rollout.

For each change, capture the change request, affected cells/tenants, backup status, staging evidence, expected customer impact, maintenance window, deployment owner, health checks, rollback steps, and customer notice. Deploy the same immutable artifact through environments. Do not run unreviewed update scripts or pull a moving branch directly onto production hosts.

After upgrades, verify login and MFA, tenant switching and permissions, inbound/outbound calls, registrations, media in both directions, voicemail, recordings/CDRs, provisioning, scheduled jobs, backup jobs, and monitoring. Watch error and call-completion rates during the agreed observation period.

## Tenant Lifecycle

### Onboarding

- Verify customer identity, service tier, data region, domain name ownership, support contacts, retention terms, and any dedicated-cell requirement.
- Allocate a unique FusionPBX domain and `domain_uuid`; reserve the customer's hostnames and telephony identifiers; check for collisions.
- Apply least-privilege tenant roles, MFA policy, routing restrictions, emergency-calling configuration, and approved number/provider assignments.
- Test customer login, inbound/outbound calling, voicemail, provisioning, usage reporting, and tenant isolation before handover.
- Record the owner, cell, domain UUID, configuration, service tier, and acceptance evidence in the service inventory.

### Offboarding

- Verify an authorized request and contractual retention/deletion obligations.
- Disable customer access and credentials, revoke API tokens and SIP credentials, stop routing, and preserve evidence if required by an incident or legal hold.
- Export customer data when authorized, then delete or retain database rows, recordings, voicemail, prompts, provisioning artifacts, object versions, and backups according to the approved schedule.
- Confirm deletion/retention evidence, remove DNS and certificates when safe, update inventory and billing, and notify the customer.

## Incident Runbooks

Maintain owner-specific runbooks for at least:

- **Call outage or degraded media:** identify affected cell/tenants and call direction; inspect SIP registration, FreeSWITCH health, trunk reachability, RTP reachability/quality, recent releases, and provider status; use the approved failover path and update customers.
- **Suspected tenant data exposure:** treat as a security incident; contain affected accounts/cells, preserve audit and access logs, revoke exposed credentials, determine affected tenants/data, involve security/legal owners, and follow contractual/regulatory notification rules. Do not attempt ad-hoc selective deletion before evidence is preserved.
- **Database or cell failure:** stop unsafe writes where needed, assess backup/PITR state, recover into the approved target, validate tenant mapping and call service, reconcile writes/call records, and communicate recovery status.
- **Credential or certificate compromise:** revoke and rotate through the secret manager, check for reuse and unauthorized access, renew certificates, verify service recovery, and record the root cause and follow-up controls.
- **Storage exhaustion:** identify the tenant and data class driving growth, protect call service and database health, apply the approved retention policy, and do not delete recordings or voicemail outside customer terms.

Each incident record should capture timeline, scope, customer impact, response actions, recovery evidence, notifications, root cause, and tracked corrective actions. Review high-impact incidents and update the runbooks afterward.

## Service Review

At least quarterly, review tenant-isolation evidence, restore results, patch status, privileged access, service objectives, call quality, capacity forecasts, support trends, and exceptions. Track unresolved risks with an owner and due date. Reassess the shared-cell model whenever a tenant's risk profile, data location, traffic, or contractual requirements change.