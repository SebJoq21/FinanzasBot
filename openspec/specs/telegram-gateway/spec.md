# Spec: Telegram Gateway

## Purpose
Gestionar la entrada segura de eventos desde la Telegram Bot API hacia n8n, garantizando autenticación de webhook, control de acceso por lista blanca, feedback inmediato al usuario y normalización de entradas de texto, imagen y audio.

## Requirements

### Requirement: Webhook Secret Validation
The system MUST validate the `X-Telegram-Bot-Api-Secret-Token` HTTP header against `TELEGRAM_WEBHOOK_SECRET` before executing any workflow logic.

#### Scenario: Invalid or missing secret token
- **WHEN** an incoming webhook request lacks the header or does not match `TELEGRAM_WEBHOOK_SECRET`
- **THEN** the system MUST reject the request with HTTP `401` or `403`
- **AND** it MUST NOT trigger downstream LLM or storage operations

### Requirement: Strict User Whitelist
The system MUST only process updates whose `chat_id` is listed in `TELEGRAM_ALLOWED_CHAT_IDS` (exactly 3 authorized family accounts).

#### Scenario: Unauthorized user sends a message
- **WHEN** a message or callback arrives from a `chat_id` not in `TELEGRAM_ALLOWED_CHAT_IDS`
- **THEN** the system MUST discard the update silently without replying
- **AND** it MUST NOT store the payload or invoke the LLM

### Requirement: Immediate Typing Feedback
The system MUST acknowledge authorized ingestion requests by sending `sendChatAction(action="typing")` before invoking `sub-llm-extractor` or uploading media.

#### Scenario: Authorized user sends a receipt photo or voice note
- **WHEN** an authorized user sends text, photo, or audio for transaction extraction
- **THEN** the system MUST send the `typing` chat action within 1 second of receiving the webhook

### Requirement: Multimodal Input Routing & Size Limits
The system MUST route incoming updates to the appropriate workflow (`01-ingesta-texto`, `02-ingesta-media`, or `03-comandos-y-callbacks`) and enforce a maximum file size limit (10 MB for photos/documents, 5 MB for voice notes) before downloading or forwarding to the LLM.

#### Scenario: Photo with caption
- **WHEN** an authorized user sends a photo or screenshot accompanied by a text caption
- **THEN** the gateway MUST download the highest-resolution image within the size limit
- **AND** it MUST pass both the image binary and the `caption` text together to `02-ingesta-media`

#### Scenario: Album (`media_group_id`) submission
- **WHEN** an authorized user sends multiple photos in a single album
- **THEN** each photo update MUST be processed independently so no receipt is silently dropped

#### Scenario: File exceeds size limit
- **WHEN** an uploaded file exceeds the configured size threshold
- **THEN** the system MUST reply with a short Spanish message asking for a smaller photo/audio
- **AND** it MUST NOT invoke `sub-llm-extractor` or upload to Google Drive