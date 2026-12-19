# Spec: Operations & Infrastructure

## Purpose
Asegurar la disponibilidad, seguridad, respaldos recuperables y observabilidad del servicio autoalojado en el VPS Hostinger KVM 2 a largo plazo.

## Requirements

### Requirement: Containerized Deployment with Pinned Versions
The stack (`n8n`, `postgres`, and reverse proxy/tunnel) MUST run via `infrastructure/docker-compose.yml` on Ubuntu 24.04 LTS using pinned image tags (e.g., `n8nio/n8n:1.x.y`, `postgres:16.x-alpine`). Using `:latest` or auto-update tools (e.g., Watchtower) is strictly prohibited.

### Requirement: Network Isolation & Editor Protection
Only the `/webhook/*` path of n8n MAY be publicly reachable from the internet. The n8n editor UI (`/`) MUST be protected behind strong access control (Cloudflare Tunnel + Cloudflare Access preferred, or Caddy with TLS + IP/auth restriction).

#### Scenario: External request to n8n editor
- **WHEN** an unauthenticated external client accesses the n8n root URL
- **THEN** access MUST be blocked at the tunnel/proxy layer before reaching n8n

### Requirement: VPS Hardening
The host server MUST enforce:
- SSH key-only authentication (`PasswordAuthentication no`, root password login disabled)
- Active firewall (UFW or Hostinger firewall) exposing only required ports (zero open web ports if using Cloudflare Tunnel)
- `fail2ban` active for SSH
- `unattended-upgrades` enabled exclusively for OS security patches

### Requirement: Graceful Error Handling (`05-manejo-errores`)
All workflows MUST attach to the global error workflow `05-manejo-errores`.

#### Scenario: External API failure (Gemini or Google Sheets)
- **WHEN** a workflow fails due to timeout, rate limit, or API error
- **THEN** the user who sent the message MUST receive a friendly Spanish message (*"No pude guardarlo ahora, intenta en un minuto"*)
- **AND** `TELEGRAM_ADMIN_CHAT_ID` MUST receive a technical alert (workflow name, failed node, error message, sanitized payload with tokens/secrets redacted)

### Requirement: Automated Backups & Key Custody
A scheduled cron job MUST run daily/weekly to execute `pg_dump` on PostgreSQL and export n8n workflows, uploading compressed archives via `rclone` to `GOOGLE_DRIVE_BACKUP_FOLDER_ID` (complementing Hostinger weekly backups).

#### Scenario: Credential restoration dependency
- **WHEN** the service is provisioned or restored on a new VPS
- **THEN** `N8N_ENCRYPTION_KEY` MUST be retrieved from an external password manager (never stored only on the VPS or in Git) to decrypt n8n credentials

### Requirement: External Monitoring & Runbook
The service MUST be monitored externally (UptimeRobot or Uptime Kuma) with alerts to the admin, and `docs/runbook.md` MUST document step-by-step procedures for service restart, full backup restore test, secret rotation, and manual Docker image upgrades.