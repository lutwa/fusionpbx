# Development Guide

## Source and Environments

The `fusionpbx/` repository is the FusionPBX application source. The upstream README describes an external `fusionpbx-install.sh` repository for provisioning host dependencies, including NGINX, PHP-FPM, PostgreSQL, and FreeSWITCH. Use an isolated development environment; do not point local code at production databases, SIP credentials, recordings, or customer data.

The installer creates `/etc/fusionpbx/config.conf` on Linux. Keep this file and all database, SIP, SMTP, and API credentials out of Git. Use separate credentials per environment and a secret manager or local secret file excluded from source control. The config file contains database connection details and must remain readable only by the service account and its authorized administrators.

The upstream repository does not provide a complete hosted-service local development stack or an evident root-level Composer/PHPUnit workflow. Agree on and document the team's supported OS/PHP/PostgreSQL/FreeSWITCH versions, pinned installer revision, and repeatable setup process before onboarding developers. Prefer disposable VMs or isolated cloud development projects when local FreeSWITCH networking is not representative.

For day-to-day local work, run PHP syntax and diff checks on the workstation, then test the full application in a disposable local Debian/Ubuntu VM. The installer runs with root privileges and changes system services, so do not install the PBX stack directly on a daily-use workstation. The [testing guide](testing.md) covers VM setup, loading this exact Wanet working tree, and the tenant/call-flow test sequence.

## Change Workflow

1. Create a task branch from the Wanet-maintained base revision. Record the FusionPBX upstream commit and any installer/package revisions the change depends on.
2. Keep changes small and focused. Do not commit credentials, customer exports, call recordings, voicemail, or production configuration.
3. For tenant-aware changes, pass the tenant/domain context explicitly where the surrounding code does so. Review authorization and tenant filtering at every query, API, background task, file/object key, and FreeSWITCH action affected by the change.
4. Add or update tests for both allowed access and denied cross-tenant access. Use at least two synthetic tenants with distinct users, extensions, recordings, and provisioning data.
5. Run syntax checks on changed PHP files (`php -l path/to/file.php`), review `git diff --check`, and run the project's available automated checks. The upstream checkout does not advertise a single standard root test command, so record the actual commands and results for each change.
6. Deploy to a disposable environment, then staging. Exercise the affected UI/API and representative SIP call flows before production promotion.
7. Obtain review from both an application owner and a telephony/security owner for changes that affect tenant authorization, SIP routing, FreeSWITCH XML, storage, authentication, or data retention.

## Tenant Test Matrix

For every tenant-facing feature, test:

- Tenant A can access only its own records, configuration, calls, media, files, and users.
- Tenant B cannot read, change, enumerate, or infer Tenant A data by changing identifiers, hostnames, request parameters, or API inputs.
- Tenant-scoped administrators cannot invoke global administration functions.
- Missing, invalid, stale, and mismatched domain context fails closed.
- Background jobs and event handlers preserve tenant context and do not route data to another tenant.
- Tenant offboarding removes or retains data according to the approved contract and retention policy.

Passing ordinary UI tests is not enough to establish isolation. Include direct request and role-boundary tests for the components touched by the change. Any cross-tenant access is a release blocker.

## Wanet Branding Changes

The current branding is implemented as a small fork patch, not as a separate installable theme. Its main touchpoints are:

- SVG wordmarks and mark: `themes/default/images/wanet-logo-dark.svg`, `themes/default/images/wanet-logo-light.svg`, and `themes/default/images/wanet-mark.svg`.
- Theme palette and default sidebar asset settings: `themes/default/css.php` and `themes/default/app_config.php`.
- Menu and shared header fallbacks: `resources/classes/menu.php` and `resources/footer.php`.
- Login and secondary-authentication fallback logos: `core/authentication/resources/classes/plugins/`.
- Installer favicon: `core/install/resources/views/template.htm`.

Database-backed theme settings can take precedence over source defaults. Verify them in each installed environment after deployment. Before a substantial upstream merge, consider moving Wanet overrides into an isolated theme/configuration layer so upstream updates do not silently replace customer-facing branding.

## Upstream Updates

Keep the upstream base commit, Wanet patches, and deployment configuration identifiable. Review upstream release notes and diffs before merging; do not update a production branch directly from a moving upstream branch. Re-run tenant isolation tests, authentication tests, database/schema checks, provisioning tests, and call-flow tests for changes in their dependency areas. Promote the same reviewed artifact through staging and production, with a tested rollback path.