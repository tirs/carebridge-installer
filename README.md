# CareBridge Installer

This repository hosts the public **install bundles** for [CareBridge](https://carebridge.io) — a self-hosted Healthcare Interoperability Platform (FHIR R4, HL7 v2.x, X12, SMART on FHIR).

The CareBridge source code is private. This repo only hosts release artifacts so customers can install the platform without a GitHub account.

## Install (60 seconds)

```bash
# 1. Download the latest bundle
curl -fsSLO https://github.com/tirs/carebridge-installer/releases/latest/download/carebridge.tar.gz
curl -fsSLO https://github.com/tirs/carebridge-installer/releases/latest/download/carebridge.tar.gz.sha256
sha256sum -c carebridge.tar.gz.sha256

# 2. Unpack and run the installer
tar xzf carebridge.tar.gz
cd carebridge-*/
sudo ./install.sh
```

The installer will:

- Run preflight checks (Docker, ports, disk)
- Auto-generate all secrets (database password, encryption keys, admin password)
- Pull the official Docker images from `ghcr.io/tirs/carebridge-*`
- Bring up the full stack
- Print your login URL and credentials

## Day-2 operations

After install, use the bundled `cb` CLI:

```bash
cb status
cb logs backend
cb backup
cb upgrade
cb license install license.jwt
cb reset-admin-password
```

## Requirements

- Linux host (Ubuntu 22.04 / Debian 12 / RHEL 9 recommended)
- Docker 24+ and Docker Compose v2
- 4 vCPU, 8 GB RAM, 50 GB disk (minimum)
- Outbound HTTPS to `ghcr.io` (only during install / upgrade)

## Support

- Documentation: included in the bundle (`docs/`)
- Commercial support and licenses: hello@carebridge.io
