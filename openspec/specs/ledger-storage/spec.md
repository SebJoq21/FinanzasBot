# Spec: Ledger Storage (Google Sheets + Drive)

## Purpose
Persistir todos los movimientos financieros en Google Sheets como fuente de verdad, almacenar evidencias originales en Google Drive, prevenir duplicados sin perder compras legítimas y garantizar integridad mediante borrado lógico.

## Requirements

### Requirement: Spreadsheet Workbook Schema
The Google Sheets workbook (`GOOGLE_SHEETS_ID`), accessed via Service Account, MUST contain 5 tabs:
1. `Movimientos`: `id` (UUID v4), `fecha` (`YYYY-MM-DD`), `usuario`, `tipo`, `monto_original`, `moneda_original`, `tipo_cambio`, `monto_base` (PEN), `categoria`, `comercio`, `descripcion`, `confianza`, `hash`, `drive_url`, `estado` (`activo` | `anulado`), `created_at` (ISO-8601 `-05:00`).
2. `Categorías`: closed list (`categoria`, `tipo_aplicable`, `activa`).
3. `Usuarios`: mapping of `chat_id`, `nombre_corto`, `rol` (`admin` | `miembro`).
4. `Por revisar`: same schema as `Movimientos` plus `razon_baja_confianza`.
5. `Resumen`: formulas and pivot tables aggregating only rows in `Movimientos` where `estado = "activo"` and `tipo != "transferencia_interna"`.

#### Scenario: USD transaction recorded
- **WHEN** a transaction is extracted in `USD`
- **THEN** the system MUST store `monto_original` and `moneda_original = "USD"`, apply a reference `tipo_cambio`, and compute `monto_base` in `PEN`

### Requirement: Evidence Archival in Google Drive
Every processed photo or screenshot MUST be uploaded to `GOOGLE_DRIVE_EVIDENCE_FOLDER_ID` using a deterministic filename (`YYYY-MM-DD_<uuid_short>.<ext>`).

#### Scenario: Receipt image saved
- **WHEN** `02-ingesta-media` persists a transaction from an image
- **THEN** the Drive file URL MUST be stored in the `drive_url` column of the corresponding row

### Requirement: Non-Blocking Duplicate Detection
Before appending to `Movimientos`, the system MUST compute `hash = sha256(fecha + "|" + monto_original + "|" + normalize(comercio))` (lowercase, trimmed, stripped of punctuation/corporate suffixes like `S.A.C.`).

#### Scenario: Matching active hash found
- **WHEN** the computed hash matches an existing row in `Movimientos` with `estado = "activo"`
- **THEN** the system MUST NOT append the row automatically
- **AND** it MUST save the pending payload in PostgreSQL (`bot_pending_actions`) and prompt the user with inline buttons (`Guardar igual`, `Cancelar`)

#### Scenario: User overrides duplicate alert
- **WHEN** the user taps `Guardar igual` within the 15-minute TTL
- **THEN** the system MUST append the row to `Movimientos` and mark the pending action as resolved

### Requirement: Logical Deletion Only
The system MUST NEVER physically delete rows from `Movimientos` via bot actions.

#### Scenario: Transaction undone or deleted
- **WHEN** a user cancels a recorded transaction via `/deshacer` or the inline `🗑️ Borrar` button
- **THEN** the system MUST locate the row by `id` (UUID) and update `estado` from `activo` to `anulado`