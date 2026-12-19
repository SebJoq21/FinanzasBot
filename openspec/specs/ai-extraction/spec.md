# Spec: AI Extraction (`sub-llm-extractor`)

## Purpose
Extraer movimientos financieros estructurados desde texto libre, fotos de boletas físicas, capturas de billeteras digitales y notas de voz mediante Gemini Flash (API Key dedicada de Google AI Studio en **Prepay Billing** con proyecto en estado **Paid**), manteniendo al proveedor desacoplado del resto de los flujos.

## Requirements

### Requirement: Decoupled Sub-Workflow Interface
All LLM calls MUST be isolated inside the `sub-llm-extractor` n8n sub-workflow, reading `LLM_MODEL` and `LLM_API_KEY` from environment variables.

#### Scenario: Model version update
- **WHEN** `LLM_MODEL` is updated in `.env`
- **THEN** `01-ingesta-texto` and `02-ingesta-media` MUST use the new model without modifying their workflow JSONs

### Requirement: Strict Structured Output (`movimientos[]`)
The extractor MUST enforce a JSON Schema response that always returns a top-level `movimientos` array (supporting 1 or more transactions per message). Each item MUST include:
- `tipo`: enum (`gasto`, `ingreso`, `transferencia_interna`)
- `monto`: number (> 0)
- `moneda`: enum (`PEN`, `USD`)
- `categoria`: string constrained to the active list injected from the `Categorías` sheet
- `comercio`: string (normalized short name, or `"Sin especificar"`)
- `descripcion`: string (concise summary)
- `fecha`: string (`YYYY-MM-DD`, defaulting to current `America/Lima` date if omitted)
- `confianza`: number (`0.0` to `1.0`)
- `razon_baja_confianza`: string or null (required when `confianza < 0.75`)

#### Scenario: Multiple expenses in one text message
- **WHEN** a user sends `"15 en pan y 40 en taxi"`
- **THEN** `sub-llm-extractor` MUST return `movimientos` with 2 distinct items, each with its own `monto`, `categoria`, and `confianza`

### Requirement: Caption Priority Over Printed Receipt
When an image includes a user caption, instructions in the caption MUST override conflicting printed values on the receipt.

#### Scenario: Split bill specified in caption
- **WHEN** a user sends a receipt photo totaling `S/ 120.00` with caption `"solo pagué la mitad"`
- **THEN** the extracted `monto` MUST be `60`
- **AND** `descripcion` MUST reflect the partial payment note

### Requirement: Confidence Threshold & Review Routing
Transactions with `confianza < 0.75` or missing mandatory fields MUST be flagged for manual review.

#### Scenario: Blurry receipt or ambiguous transfer screenshot
- **WHEN** Gemini Flash cannot reliably read the total or merchant and outputs `confianza: 0.55`
- **THEN** the response MUST include a non-empty `razon_baja_confianza`
- **AND** downstream storage MUST route the entry to `Por revisar` instead of `Movimientos`

### Requirement: Privacy, Inline Media & Cost Controls
The system MUST use a dedicated Google AI Studio API Key under **Prepay Billing** (initial deposit + Google AI Pro monthly credits pooled in the same balance) and the owner MUST verify that the project status shows **Paid** in Google AI Studio before activating the API Key (no-training guarantees depend on *Paid Services* terms regardless of Prepay vs. card billing):
- **Layered cost controls:** The **Prepay balance** (hard stop when balance hits `$0`) is the primary hard cap; a monthly **Project Spend Cap** (e.g., `$5 USD`, noting ~10-minute reporting lag) acts as the second layer, backed by preventive low-balance/budget alerts to `TELEGRAM_ADMIN_CHAT_ID` (e.g., at 80% spend or `< $2 USD` remaining) and a bounded `max_output_tokens` in `sub-llm-extractor`.
- **Inline media transfer:** Images and voice notes MUST be sent inline as base64 in the API request (rather than persisting via Gemini's File API). Verified inline request payload limit: **100 MB** on standard Gemini API endpoints (**20 MB** on older/conservative endpoints), verified `2026-12-18`; gateway limits (10 MB image ≈ 13.3 MB base64; 5 MB audio ≈ 6.7 MB base64) fit comfortably within both.
- **Accepted residual privacy risk:** Prompts MUST NOT inject full personal names or bank account numbers. Paid tier terms guarantee no model training on inputs/outputs; however, Google retains data for a limited window for abuse monitoring (currently documented at ~55 days — confirm against current Gemini API terms at activation) and physical receipts/transfer screenshots may contain visible PII. This residual risk is explicitly accepted for everyday household receipts (users should avoid uploading full bank statements or ID documents).

#### Scenario: Prepaid balance at `$0` or monthly spend cap reached (`429`)
- **WHEN** Gemini API rejects requests (HTTP `429`) because the Prepay balance reached `$0` or the Project Spend Cap was hit
- **THEN** the bot MUST NOT tell the user to retry in a minute
- **AND** it MUST reply with a friendly Spanish notice (*"El asistente de IA está en pausa este mes"*) and send an immediate alert to `TELEGRAM_ADMIN_CHAT_ID`

### Requirement: Benchmark Acceptance Gate
Before deploying changes to `prompts/extraction.system.md`, `prompts/extraction.schema.json`, or `LLM_MODEL`, the configuration MUST be validated in Google AI Studio Playground against 20–30 real family samples (receipts, transfer screenshots, voice notes, text) meeting:
- `monto` and `fecha` accuracy >= 95%
- `categoria` accuracy >= 85%
- JSON parse failure rate = 0%