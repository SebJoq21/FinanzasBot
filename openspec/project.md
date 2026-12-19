# Project: Finanzas Familia Bot

## Purpose
Chatbot/agente de finanzas personales y familiares sobre Telegram que permite a 3 usuarios autorizados (el administrador y sus padres) registrar gastos, ingresos y transferencias mediante texto, fotos de boletas, capturas de billeteras digitales y notas de voz, consolidando todo en Google Sheets como fuente de verdad sin necesidad de una interfaz web en Fase 1.

## Tech Stack
- **Canal de entrada:** Telegram Bot API (Webhook + BotFather + Inline Keyboards).
- **Orquestación:** n8n Community Edition (autoalojado en Docker).
- **Base de datos interna y estado:** PostgreSQL con dos bases de datos separadas dentro del mismo contenedor: la DB interna de n8n (`POSTGRES_DB`) y una DB dedicada para el bot (`BOT_POSTGRES_DB=finanzas_bot`, creada vía `infrastructure/db/init.sql`) con `bot_pending_actions` (estado efímero de interacciones) y `bot_processed_updates` (idempotencia de webhooks), evitando colisiones con migraciones de n8n.
- **IA / Extracción:** **Gemini Flash** vía **API Key dedicada de Google AI Studio** en **Prepay Billing** (depósito inicial + créditos mensuales de Google AI Pro en la misma bolsa de saldo, verificando que el proyecto figure como **Paid** en AI Studio antes de usar la API Key). Procesamiento multimodal nativo (texto, fotos de boletas, capturas de transferencias y notas de voz enviadas *inline* en base64) con *Structured Outputs* (JSON Schema). Aislado en un sub-workflow intercambiable; Ollama local queda únicamente como respaldo secundario para texto (descartado para visión en este servidor).
- **Almacenamiento (Fuente de verdad):** Google Sheets (vía Google Sheets API con **Service Account**) + Google Drive (respaldo de imágenes originales vía **OAuth2** de cuenta personal en n8n —ya que las Service Accounts no tienen cuota en Drive personal— y backups del VPS vía `rclone` con **OAuth2**).
- **Infraestructura:** VPS Hostinger KVM 2 (2 vCPU, 8 GB RAM, sin GPU), Ubuntu 24.04 LTS, Docker & Docker Compose.
- **Red y TLS:** Cloudflare Tunnel + Cloudflare Access (opción preferida para no exponer puertos 80/443 y aislar el editor de n8n) o Caddy con HTTPS automático (Let's Encrypt) restringiendo el acceso al editor.
- **Respaldo y monitoreo:** `pg_dump` + exportación de flujos n8n vía cron + `rclone` hacia Google Drive; backups semanales de Hostinger; UptimeRobot o Uptime Kuma.

## Domain Standards & Data Conventions
- **Usuarios autorizados:** Exactamente 3 `chat_id` en lista blanca. `TELEGRAM_ALLOWED_CHAT_IDS` en `.env` es la **única fuente de verdad para autorización** (cualquier otro `chat_id` se descarta silenciosamente); la pestaña `Usuarios` en Google Sheets solo mapea metadatos (`nombre_corto`, `rol`).
- **Zona horaria:** `America/Lima` (`UTC-5`) obligatoria en contenedores, n8n, cron y prompts del LLM.
- **Moneda base:** `PEN`. Soporte multimoneda (ej. `USD`) guardando `moneda_original`, `tipo_cambio` referencial y `monto_base` en `PEN`.
- **Formato de fechas:** ISO-8601 (`YYYY-MM-DD` para fechas de movimiento; `YYYY-MM-DDTHH:mm:ss-05:00` para timestamps).
- **Identificadores:** `UUID v4` generado por el sistema en cada movimiento (no depender del número de fila de Google Sheets).
- **Tipos de movimiento:** `gasto`, `ingreso`, `transferencia_interna` (excluida de totales netos en `Resumen`).
- **Borrado lógico:** Nunca eliminar filas físicamente desde el bot; usar columna `estado` (`activo` | `anulado`).
- **Umbral de confianza:** Registros con `confianza < 0.75` o campos obligatorios faltantes se envían a la pestaña `Por revisar` con `razon_baja_confianza` y alerta al usuario.

## Architecture Patterns
- **Separación de flujos en n8n:**
  1. `01-ingesta-texto`: procesamiento de mensajes de texto (incluye múltiples gastos por mensaje).
  2. `02-ingesta-media`: procesamiento de fotos de boletas, capturas de transferencias y notas de voz (con soporte para *caption* prioritario y `media_group_id`).
  3. `03-comandos-y-callbacks`: comandos (`/resumen`, `/deshacer`, `/categorias`, `/ayuda`) y callbacks de botones inline.
  4. `04-resumen-programado`: reportes automáticos semanal y mensual.
  5. `05-manejo-errores`: captura global de fallos con degradación elegante (mensaje simple al usuario, detalle técnico sanitizado solo al `admin`).
  6. `sub-llm-extractor` (sub-workflow interno): único punto de llamada a la API de Gemini (`LLM_MODEL` parametrizado por `.env`). Recibe `{tipo_entrada, contenido, caption, categorias}` y devuelve el contrato estándar `movimientos[]`, permitiendo cambiar de modelo o proveedor sin tocar los flujos principales.
- **Estado de interacciones e idempotencia:** Debido al límite de 64 bytes de `callback_data` en Telegram, toda acción pendiente (confirmación de duplicados, cambio de categoría, borrado rápido) persiste su payload en la DB dedicada `finanzas_bot` (`bot_pending_actions`, TTL 15 minutos). La misma DB almacena `bot_processed_updates` para deduplicar reintentos de webhook por `update_id`.
- **Anti-duplicados no bloqueante:** Para archivos multimedia, se verifica primero `file_unique_id` (reenvíos en Telegram) y `file_sha256` del binario descargado (resubidas exactas desde galería). Como defensa principal, se calcula un hash canónico `(YYYY-MM-DD + monto con 2 decimales ej. 25.00 + comercio_normalizado)` —sin `categoria` ni `usuario`— que actúa como alerta interactiva (`Guardar igual` / `Cancelar`), detectando incluso gastos familiares registrados por dos miembros distintos. Cuando `comercio` es `"Sin especificar"`, la consulta filtra explícitamente por `usuario = <quien escribe>` y `created_at` dentro de los últimos 15 minutos para evitar falsas alertas en gastos pequeños en efectivo.
- **Inyección de catálogo cerrado:** Las categorías válidas viven en la pestaña `Categorías` de Google Sheets y se inyectan dinámicamente en el esquema del LLM.

## Security & Privacy Rules
- **Privacidad financiera en IA (riesgo residual aceptado):** Confirmar explícitamente que el proyecto figura en estado **Paid** en Google AI Studio antes de usar la API Key (la garantía contractual de no entrenamiento depende de los términos de *Paid Services*, independientemente de que el pago sea vía saldo Prepay o tarjeta). Prohibido inyectar nombres completos o números de cuenta en el prompt; las imágenes/audios se envían *inline* en base64 sin File API (límite inline verificado: `100 MB` por petición en Gemini API estándar / `20 MB` en endpoints conservadores, verificado el `2026-12-18`). Se documenta como **riesgo residual aceptado** que Google mantiene retención limitada para monitoreo de abuso (documentada hoy en unos 55 días; confirmar en términos vigentes) y que las boletas/capturas cotidianas pueden mostrar PII impresa (evitar subir estados de cuenta completos o documentos de identidad).
- **Control de costos (*Prepay* como tope duro + *Spend Cap*):** El **saldo Prepay** (depósito inicial + créditos mensuales de Google AI Pro en la misma bolsa, que corta el servicio al llegar a `$0`) actúa como **tope duro primario**. El **Project Spend Cap** mensual (ej. `$5 USD`, considerando ~10 min de latencia de reporte) actúa como **segunda capa de protección**, complementado con alertas preventivas de saldo bajo al `admin` (ej. `< $2 USD` o 80% consumido) y `max_output_tokens` acotado en `sub-llm-extractor`.
- **Aislamiento de credenciales de IA:** Generar una API Key dedicada exclusivamente a este bot, sin reutilizarla en otros proyectos.
- **Autenticación de Webhook:** Validar obligatoriamente el header `X-Telegram-Bot-Api-Secret-Token` antes de ejecutar lógica de negocio.
- **Aislamiento de superficie:** Solo la ruta `/webhook/*` de n8n puede ser pública. El editor de n8n debe permanecer detrás de autenticación reforzada (Cloudflare Access / VPN / lista IP).
- **Hardening del VPS:** SSH únicamente por llave, UFW/firewall activo, `fail2ban` y actualizaciones automáticas de seguridad del sistema operativo.
- **Gestión de secretos:**
  - `.env` y credenciales JSON de Google Service Account estrictamente excluidos en `.gitignore`.
  - `N8N_ENCRYPTION_KEY` custodiada en gestor de contraseñas externo al VPS (indispensable para restaurar credenciales).
  - Payloads en alertas de error a Telegram deben sanitizarse para no filtrar tokens ni datos bancarios.

## Engineering & Testing Conventions
- **Versionado de infraestructura:** Todas las imágenes en `docker-compose.yml` deben usar tags fijos (prohibido `:latest` y actualizaciones automáticas).
- **Control de versiones:** Repositorio privado en GitHub con `infrastructure/`, `workflows/` (JSON exportados), `prompts/`, `openspec/` y `docs/runbook.md`.
- **Laboratorio de prompts:** Google AI Studio Playground se utiliza exclusivamente como entorno de pruebas para validar `prompts/extraction.system.md` y `prompts/extraction.schema.json` antes de desplegar cambios en `sub-llm-extractor`.
- **Higiene de datos de prueba:** Las boletas y capturas reales de la familia viven únicamente en local dentro de `evals/raw/` (listado en `.gitignore`). En Git solo se suben casos anonimizados (`evals/cases.sample.json`).
- **Benchmark obligatorio:** Cualquier cambio de modelo o prompt debe evaluarse contra 20–30 muestras reales (boletas físicas, capturas de transferencias, audios y mensajes de texto) cumpliendo:
  - Exactitud en `monto` y `fecha` >= 95%
  - Exactitud en `categoria` >= 85%
  - Fallos de parseo JSON = 0%

## Environment Contract (`.env.example`)
Variables mínimas requeridas por la infraestructura:
- `TZ=America/Lima`
- `N8N_ENCRYPTION_KEY`, `N8N_HOST`, `WEBHOOK_URL`
- `POSTGRES_DB`, `BOT_POSTGRES_DB=finanzas_bot`, `POSTGRES_USER`, `POSTGRES_PASSWORD`
- `TELEGRAM_BOT_TOKEN`, `TELEGRAM_WEBHOOK_SECRET` (solo `[A-Za-z0-9_-]`, máximo 256 caracteres), `TELEGRAM_ALLOWED_CHAT_IDS`, `TELEGRAM_ADMIN_CHAT_ID`
- `LLM_PROVIDER=gemini`, `LLM_API_KEY`, `LLM_MODEL` (alias estable de Gemini Flash)
- `EXCHANGE_RATE_API_URL` (endpoint de tipo de cambio `USD → PEN`, con fallback a la pestaña `Config`)
- `RCLONE_REMOTE_NAME` (nombre del remoto configurado en `rclone` para backups en Drive)
- `GOOGLE_SHEETS_ID`, `GOOGLE_DRIVE_EVIDENCE_FOLDER_ID`, `GOOGLE_DRIVE_BACKUP_FOLDER_ID`, `GOOGLE_SERVICE_ACCOUNT_JSON_PATH` (solo Sheets; credenciales OAuth2 de Drive viven cifradas en n8n y `rclone.conf`)

## Scope & Non-Goals (Phase 1)
- **In Scope:** Ingesta por Telegram (texto, foto, audio), extracción con Gemini Flash vía `sub-llm-extractor`, persistencia en Google Sheets + Drive, comandos básicos, botones inline, detección de duplicados, resúmenes programados, backups automatizados y runbook operativo.
- **Out of Scope (Phase 2):** Tablero en Looker Studio conectado a Google Sheets y eventual interfaz web propia (Next.js) solo si los flujos de Telegram + Sheets dejan de ser suficientes.