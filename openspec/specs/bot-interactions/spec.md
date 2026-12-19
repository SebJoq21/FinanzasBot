# Spec: Bot Interactions (Commands, Inline UX & Summaries)

## Purpose
Ofrecer una experiencia sin fricción para usuarios no técnicos en Telegram mediante confirmaciones con botones inline, comandos simples y resúmenes automáticos, respaldados por estado efímero en PostgreSQL.

## Requirements

### Requirement: Ephemeral State Store in PostgreSQL
Because Telegram restricts `callback_data` to 64 bytes, interactive button payloads MUST be stored in the dedicated `finanzas_bot` PostgreSQL database (isolated from n8n's internal database) in table `bot_pending_actions` (`action_id` short UUID/token, `chat_id`, `action_type`, `payload_json`, `status`, `expires_at` with 15-minute TTL).

#### Scenario: Expired inline button tapped
- **WHEN** a user taps an inline button whose `action_id` has expired (> 15 minutes) or is already resolved
- **THEN** the bot MUST answer the callback query with `"Esta opción ya expiró"`
- **AND** it MUST NOT mutate Google Sheets

### Requirement: Post-Ingestion Inline Confirmation
Every newly saved transaction MUST return a concise 2–3 line confirmation message in Spanish with inline buttons: `✅ OK`, `✏️ Cambiar categoría`, and `🗑️ Borrar`.

#### Scenario: User changes category inline
- **WHEN** the user taps `✏️ Cambiar categoría`
- **THEN** the bot MUST display the active categories from `Categorías` as inline buttons
- **AND** upon selection, it MUST update the row's `categoria` by `id` in Google Sheets and edit the confirmation message

#### Scenario: User taps OK
- **WHEN** the user taps `✅ OK`
- **THEN** the bot MUST remove the inline keyboard to keep the chat clean and mark the pending action as resolved

### Requirement: Slash Commands
The bot MUST implement 4 simple commands in Spanish:
- `/ayuda`: brief usage guide with 3 examples (text, photo, voice).
- `/categorias`: lists active categories from `Categorías`.
- `/resumen`: returns current month totals in `PEN` (`gastos`, `ingresos`, `balance`, top 3 categories) excluding `anulado` and `transferencia_interna`.
- `/deshacer`: logically annuls (`estado = "anulado"`) the most recent `activo` row belonging **exclusively to the requesting `chat_id`**.

#### Scenario: User runs `/deshacer` after another family member logged an expense
- **WHEN** User A logs an expense, then User B logs an expense, and User A runs `/deshacer`
- **THEN** the system MUST annul User A's last `activo` transaction
- **AND** it MUST leave User B's transaction untouched

### Requirement: Scheduled Summaries (`04-resumen-programado`)
The system MUST automatically send a family financial summary in Spanish to the 3 authorized `chat_id`s, aggregating only `Movimientos` rows where `estado = "activo"` and `tipo != "transferencia_interna"`:
- **Weekly summary** (Sundays 20:00 `America/Lima`, covering Mon–Sun): MUST include date range, total expenses, total income, net balance in `PEN`, top 3 expense categories, compact breakdown by member, and count of pending rows in `Por revisar` (if > 0).
- **Monthly summary** (1st day of month 09:00 `America/Lima`, covering the previous full calendar month): MUST include total expenses, total income, net balance in `PEN`, percentage variation in expenses vs. the prior month, top 5 expense categories (amount and `%` share), total per member, and count of pending rows in `Por revisar`.