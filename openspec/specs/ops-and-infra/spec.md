# Spec: Operations & Infrastructure

## Purpose
Asegurar la disponibilidad, seguridad, respaldos recuperables y observabilidad del servicio autoalojado en el VPS Hostinger KVM 2 a largo plazo.

## Requirements

### Requirement: Containerized Deployment with Pinned Versions
The stack (`n8n`, `postgres`, and reverse proxy/tunnel) MUST run via `infrastructure/docker-compose.yml` on Ubuntu 24.04 LTS using pinned image tags (e.g., `n8nio/n8n:1.x.y`, `postgres:16.x-alpine`). Using `:latest` or auto-update tools (e.g., Watchtower) is strictly prohibited.

### Requirement: Database Isolation for Bot Tables
`infrastructure/db/init.sql` MUST provision a dedicated PostgreSQL database (`BOT_POSTGRES_DB=finanzas_bot`) separate from n8n's internal database (`POSTGRES_DB`) to host `bot_pending_actions` and `bot_processed_updates`, ensuring n8n schema migrations cannot collide with bot tables.

### Requirement: Google Drive OAuth2 Production Mode
Because personal Google Drive does not grant storage quota to Service Accounts, the Google Cloud OAuth2 app used by n8n for uploading receipt evidence MUST be published in **Production** mode (preventing 7-day refresh token expiration) using least-privilege scopes (`drive.file` preferred). Because the app is unverified by Google, the owner will accept the Google consent warning screen during initial setup as the sole authorized account. Server backups via `rclone` MUST likewise authenticate to Google Drive via personal OAuth2 using `RCLONE_REMOTE_NAME`.

### Requirement: Network Isolation & Editor Protection
Only the `/webhook/*` path of n8n MAY be publicly reachable from the internet. The n8n editor UI (`/`) MUST be protected behind strong access control (Cloudflare Tunnel + Cloudflare Access preferred, or Caddy with TLS + IP/auth restriction). When using Cloudflare Access, `/webhook/*` MUST have an explicit **Bypass** policy configured so Telegram webhook deliveries are not blocked by authentication.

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

#### Scenario: Transient external API failure (Gemini or Google Sheets)
- **WHEN** a workflow fails due to timeout, transient rate limit, or API error
- **THEN** the user who sent the message MUST receive a friendly Spanish message (*"No pude guardarlo ahora, intenta en un minuto"*)
- **AND** `TELEGRAM_ADMIN_CHAT_ID` MUST receive a technical alert (workflow name, failed node, error message, sanitized payload with tokens/secrets redacted)

#### Scenario: Gemini API paused by Prepay balance `$0` or Project Spend Cap (`429`)
- **WHEN** `sub-llm-extractor` fails with HTTP `429` caused by Prepay balance reaching `$0` or hitting the Project Spend Cap
- **THEN** the user MUST receive *"El asistente de IA está en pausa este mes"* (rather than asking them to retry in a minute)
- **AND** `TELEGRAM_ADMIN_CHAT_ID` MUST receive an immediate billing/balance alert (in addition to preventive low-balance alerts configured in Cloud Billing / AI Studio before reaching `$0`)

### Requirement: Automated Backups, Retention & Restore Drills
A scheduled cron job MUST run daily at `03:00 America/Lima` to execute `pg_dump` on both PostgreSQL databases (`POSTGRES_DB` and `finanzas_bot`) and export n8n workflows, uploading compressed archives via `rclone` (OAuth2) to `GOOGLE_DRIVE_BACKUP_FOLDER_ID` (complementing Hostinger weekly backups).
- **Retention policy:** Keep the last **14 daily** backups, **4 weekly** backups (Sundays), and **6 monthly** backups (1st of month).
- **Restore verification:** Execute a quarterly (every 3 months) full restore drill into a temporary container verifying SQL restore, workflow import, and credential decryption with `N8N_ENCRYPTION_KEY`, logging the result in `docs/runbook.md`.

#### Scenario: Credential restoration dependency
- **WHEN** the service is provisioned or restored on a new VPS
- **THEN** `N8N_ENCRYPTION_KEY` MUST be retrieved from an external password manager (never stored only on the VPS or in Git) to decrypt n8n credentials

### Requirement: External Monitoring & Runbook
The service MUST be monitored externally (UptimeRobot or Uptime Kuma) with alerts to the admin, and `docs/runbook.md` MUST document step-by-step procedures for service restart, verifying the AI Studio project shows **Paid** status under Prepay Billing with low-balance alerts configured, Cloudflare Access **Bypass** rule for `/webhook/*`, Telegram `setWebhook` registration with `secret_token`, quarterly backup restore drills, secret/OAuth rotation (including accepting the unverified app consent screen), manual Docker image upgrades, and safe n8n exports (explicitly prohibiting `n8n export:credentials --decrypted` and storing any credential export inside Git — only workflow JSONs are versioned).