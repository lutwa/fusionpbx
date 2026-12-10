# Testing Guide

## Choose the Right Test Level

Use the workstation for fast, low-risk checks. Use a disposable Linux VM for FusionPBX integration tests because a working PBX needs the web server/PHP runtime, PostgreSQL, FreeSWITCH, and telephony network configuration. The upstream installation instructions run as root and install or configure system services; do not run them on a daily-use workstation or a production host.

The upstream checkout does not advertise a single root-level automated test command. Keep a record of the checks actually run and treat the manual integration checks below as required until a maintained automated suite covers them.

## Level 1: Workstation Checks

Run from the FusionPBX repository root after each change:

```sh
git diff --check
php -l path/to/changed-file.php
```

Run `php -l` for each changed PHP file. If PHP CLI is not installed on the workstation, run these checks inside the development VM rather than installing an unreviewed runtime version. For changed SVG or XML assets, parse the document with an XML parser. Review the diff for secrets, customer data, accidental upstream changes, and references to files that are not included in the branch.

## Level 2: Full Local Test Environment

### Create an Isolated VM

1. Create a disposable Debian or Ubuntu LTS VM using a version supported by the current FusionPBX installer documentation. Allocate enough CPU, memory, and disk for a small test PBX; this is a functional test system, not a capacity benchmark.
2. Use a private or host-only network for the first boot. Do not expose the administration UI, database, SSH, FreeSWITCH event socket, SIP, or RTP to the public internet. If host access is needed, use a private host-only address or a narrow local port forward.
3. Take a clean VM snapshot. Use synthetic tenant data, test credentials, and no production recordings, customer exports, or trunk credentials.
4. Review and pin a revision of the separate `fusionpbx-install.sh` repository and its package sources. Follow its current Debian/Ubuntu instructions inside this VM only; do not pipe an unreviewed remote script to a root shell.

### Load the Wanet Working Tree

The VM must run the same Wanet branch and uncommitted changes being tested, not a fresh clone of upstream `master`.

1. Complete the base installation in the VM and record the FusionPBX, installer, OS, PHP, PostgreSQL, and FreeSWITCH revisions.
2. Transfer the exact working tree from the developer machine to a staging directory in the VM using a controlled method such as a private shared folder or SSH file transfer. Exclude `.git` if it is not needed inside the VM.
3. Promote that source into the installed FusionPBX document root using the VM's deployment account and file-permission policy. Preserve the VM's `/etc/fusionpbx/config.conf`; it contains environment-specific database and path settings and must not be copied from Git or another machine. Do not make application files world-writable.
4. Reload or restart only the relevant web/PHP services as required by the VM setup. Confirm the browser is serving the Wanet branch and its Wanet SVG assets before functional testing.

On Linux, the installer creates `/etc/fusionpbx/config.conf` and defaults the Linux document root to `/var/www/fusionpbx`. Confirm the actual paths in the VM's configuration rather than assuming these values if the installer or OS differs. Keep the configuration file and all database, SIP, and email credentials private.

### Exercise the Application

1. Open the VM's private address or local test hostname in a browser. Confirm login, the Wanet login mark, favicon, navigation wordmark, and responsive layout.
2. Create two synthetic FusionPBX domains/tenants, with distinct tenant-admin users, extensions, and test data. Record each `domain_uuid` and domain name for repeatable test cases.
3. Verify tenant administrators can manage their own users, extensions, voicemail, recordings/CDRs, provisioning, and settings, but cannot access another tenant or global administration.
4. Test denied access directly as well as through the UI: change record identifiers, tenant/domain parameters, hostnames, and API inputs; try missing, stale, and mismatched domain context. A cross-tenant read or write is a release blocker.
5. Test internal extension-to-extension calls and media in both directions. Check registration, routing, DTMF, voicemail, recording policy, hangup, and CDR creation for the enabled features.
6. Only test external trunks, public SIP, or inbound numbers when the VM has an intentionally configured voice network and test provider. Determine SIP transports and RTP ports from the active FreeSWITCH profile; do not open a broad range or expose an unneeded service to make a test pass.
7. Test a backup and restore in a separate disposable VM. Confirm database records and required voicemail, recordings, prompts, and provisioning files are restored together.
8. Capture the branch/commit, environment versions, test tenant identifiers, test results, logs with secrets removed, and any known limitations.

## Branding Smoke Checks

- Confirm `wanet-logo-dark.svg`, `wanet-logo-light.svg`, and `wanet-mark.svg` load without 404s.
- Check the login, password reset/secondary authentication pages used by the selected login method, main navigation, sidebar expanded/contracted states, and install page favicon.
- Verify database-backed theme settings do not override the intended Wanet asset paths or colors.
- Check text and logos at desktop and narrow/mobile viewport widths; ensure no clipping or overlap.

## Release Gate

Do not promote a change until the relevant syntax checks and application flows pass in staging. Tenant-facing changes require the two-tenant negative-access tests. Authentication, database, provisioning, FreeSWITCH, or storage changes require tests for their affected service path. Record failures as defects; do not waive a tenant-isolation failure for a release.

## Reset and Cleanup

After testing, destroy or revert the VM snapshot. Revoke test credentials and trunk secrets, remove temporary host entries and port forwards, and confirm no customer data was used. Keep test evidence only for the approved retention period and scrub credentials, phone numbers, and call metadata from shared logs.