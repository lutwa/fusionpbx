# Wanet Managed FusionPBX Guides

These guides describe how to develop, deploy, and operate the Wanet-branded FusionPBX source as a hosted, managed, multi-tenant service.

- [Deployment guide](deployment.md): service architecture, tenant isolation, launch steps, and production readiness.
- [Development guide](development.md): local setup, change workflow, tenant-aware testing, and upstream maintenance.
- [Testing guide](testing.md): workstation checks and full local VM testing for tenant isolation, calls, and branding.
- [Maintenance guide](maintenance.md): backups, upgrades, monitoring, tenant lifecycle, and incident response.

The cloud provider, region, service objectives, and compliance scope have not been selected here. Treat provider-specific networking, infrastructure-as-code, service sizing, RPO/RTO, and retention values as deployment decisions to record before launch. These guides do not certify FusionPBX domain separation as a security boundary; validate it against the service's threat model before hosting unrelated customers in one cell.