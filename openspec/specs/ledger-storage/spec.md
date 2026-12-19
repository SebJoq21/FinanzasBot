# Spec: Ledger Storage (Google Sheets + Drive)

## Purpose
Persistir todos los movimientos financieros en Google Sheets como fuente de verdad, almacenar evidencias originales en Google Drive, prevenir duplicados sin perder compras legítimas y garantizar integridad mediante borrado lógico.

## Requirements

### Requirement: Spreadsheet Workbook Schema
The Google Sheets workbook (`GOOGLE_SHEETS_ID`), accessed via **Service Account**, MUST contain 6 tabs:
1. `Movimientos`: `id` (UUID v4), `fecha` (`YYYY-MM-DD`), `usuario`, `tipo`, `monto_original`, `moneda_original`, `tipo_cambio`, `monto_base` (PEN), `categoria`, `comercio`, `descripcion`, `confianza`, `hash`, `file_unique_id` (nullable, Telegram's file ID for forwarded/reprocessed media), `file_sha256` (nullable, SHA-256 of downloaded binary for exact gallery re-uploads), `drive_url`, `estado` (`activo` | `anulado`), `created_at` (ISO-8601 `-05:00`).
2. `Categorías`: closed list (`categoria`, `tipo_aplicable`, `activa`).
3. `Usuarios`: metadata-only mapping of `chat_id`, `nombre_corto`, `rol` (`admin` | `miembro`). Authorization is enforced exclusively by `TELEGRAM_ALLOWED_CHAT_IDS` in `.env`, not by this tab.
4. `Por revisar`: same schema as `Movimientos` plus `razon_baja_confianza`.
5. `Resumen`: formulas and pivot tables aggregating only rows in `Movimientos` where `estado = "activo"` and `tipo != "transferencia_interna"`.
6. `Config`: key-value settings (`clave`, `valor`, `updated_at`), including `tipo_cambio_usd_pen` as the deterministic reference/fallback exchange rate.

#### Scenario: USD transaction recorded
- **WHEN** a transaction is extracted in `USD`
- **THEN** the system MUST fetch the reference `USD → PEN` exchange rate from a configured public exchange-rate API, automatically falling back to `tipo_cambio_usd_pen` in the `Config` tab if the API fails or times out
- **AND** it MUST persist `monto_original`, `moneda_original = "USD"`, the frozen `tipo_cambio` used, and the computed `monto_base` in `PEN`

### Requirement: Evidence Archival in Google Drive
Every processed photo or screenshot MUST be uploaded to `GOOGLE_DRIVE_EVIDENCE_FOLDER_ID` using an **OAuth2 credential** of the owner's Google account (not a Service Account, which has zero storage quota on personal Google Drive) and a deterministic filename (`YYYY-MM-DD_<uuid_short>.<ext>`).

#### Scenario: Receipt image saved
- **WHEN** `02-ingesta-media` persists a transaction from an image
- **THEN** the Drive file URL MUST be stored in the `drive_url` column of the corresponding row

### Requirement: Non-Blocking Duplicate Detection
Before appending to `Movimientos`, the system MUST run layered non-blocking duplicate checks:
1. **Exact media duplicate check:** For photo/document/audio inputs, check if either `file_unique_id` (catches forwarded/reprocessed Telegram files) or `file_sha256` of the downloaded binary (catches exact re-uploads from the phone gallery, where Telegram assigns a new `file_unique_id`) already exists in an `activo` row of `Movimientos`.
2. **Canonical transaction hash (primary defense):** Compute `hash = sha256(fecha_iso + "|" + monto_2dec + "|" + normalize(comercio))` using strict canonical formatting:
   - `fecha_iso`: `YYYY-MM-DD` in `America/Lima`.
   - `monto_2dec`: `monto_original` formatted with a dot decimal separator and exactly 2 decimal places (e.g., `25.00`, never `25` or `25,00`).
   - `normalize(comercio)`: lowercase, trimmed, stripped of punctuation/corporate suffixes like `S.A.C.`.
   - `categoria` is intentionally excluded so LLM reclassification does not bypass detection, and `usuario` is excluded so duplicate family expenses logged by two different members still trigger an alert.

#### Scenario: Exact same receipt file sent or re-uploaded twice
- **WHEN** an incoming media file's `file_unique_id` OR `file_sha256` matches an existing `activo` row in `Movimientos`
- **THEN** the system MUST NOT append automatically
- **AND** it MUST save the pending payload in `finanzas_bot.bot_pending_actions` and prompt the user with inline buttons (`Guardar igual`, `Cancelar`)

#### Scenario: Matching active hash found
- **WHEN** the computed hash matches an existing row in `Movimientos` with `estado = "activo"` and `comercio != "Sin especificar"`
- **THEN** the system MUST NOT append the row automatically
- **AND** it MUST save the pending payload in `finanzas_bot.bot_pending_actions` and prompt the user with inline buttons (`Guardar igual`, `Cancelar`)

#### Scenario: Unspecified merchant duplicate window (same user only)
- **WHEN** `comercio` is `"Sin especificar"` (e.g., small cash expenses via text)
- **THEN** because `hash` does not include `usuario`, the duplicate query MUST explicitly filter by `hash = <computed>`, `estado = "activo"`, `usuario = <requesting user>`, AND `created_at` within the last 15 minutes
- **AND** identical-amount cash expenses logged by different family members or more than 15 minutes apart MUST be saved directly without false alerts

#### Scenario: User overrides duplicate alert
- **WHEN** the user taps `Guardar igual` within the 15-minute TTL
- **THEN** the system MUST append the row to `Movimientos` and mark the pending action as resolved

### Requirement: Logical Deletion Only
The system MUST NEVER physically delete rows from `Movimientos` via bot actions.

#### Scenario: Transaction undone or deleted
- **WHEN** a user cancels a recorded transaction via `/deshacer` or the inline `🗑️ Borrar` button
- **THEN** the system MUST locate the row by `id` (UUID) and update `estado` from `activo` to `anulado`