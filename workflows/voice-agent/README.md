# Use Case 1: Voice Agent (VAPI & Retell AI Integration)

This production-ready workflow integrates conversational AI voice agents (VAPI, Retell AI, or Bland AI) with a CRM environment (GoHighLevel) and structured data logs (Airtable/Google Sheets). It consumes call data upon termination, routes leads intelligently based on customer disposition, updates Pipeline Opportunities, and logs the execution history.

## Architecture & Visual Mapping

```mermaid
graph TD
    A[VAPI Call Ended Webhook] --> B[Extract Call Metadata]
    B --> C{Check Call Outcome: disposition?}
    C -->|interested| D[GHL: Create Contact]
    D --> E[GHL: Add to Opportunity Pipeline]
    E --> F[Log Call to Airtable]
    C -->|not_interested| G[GHL: Set Contact to DND]
    G --> F
    
    %% Error Handling
    Error[Error Trigger] --> SlackAlert[Slack Error Alert]
```

## Trigger Type
- **Webhook Node**: Inbound POST webhook endpoint listening for `call-ended` payloads emitted by AI calling services.
- **Webhook Endpoint**: `/vapi-call-ended`

## Step-by-Step Node Execution
1. **VAPI Webhook Ingest**: Extracts the raw HTTP request body payload containing call timestamps, transcript text, durations, and AI-determined disposition tags.
2. **Extract Call Meta**: A set/data-transformation node that parses out essential caller identity and quality metadata, casting them into types conforming to database requirements:
   - `caller_number` (String)
   - `transcript_summary` (String)
   - `disposition` (String)
   - `call_duration` (Number/Float)
3. **Check Call Outcome (IF)**: Evaluates string equality on `disposition`.
   - **True (interested)**: Routes contact processing flow to active engagement nodes.
   - **False (not_interested)**: Routes to suppression/DND node.
4. **GHL: Create Contact**: Uses GoHighLevel API to create/update contact records based on the phone number.
5. **GHL: Add to Pipeline**: Creates an open Opportunity within GoHighLevel pipeline `ghl_pipeline_main_123` at stage `ghl_stage_new_lead_456`.
6. **GHL: Update Status (DND)**: Triggers GoHighLevel contact upsert payload setting DND to true and appending `Cold Call - Uninterested` tags.
7. **Log to Airtable**: Appends detailed transaction records (caller number, duration, call outcome, summary) in the Airtable base directory.
8. **Slack Error Alert**: An asynchronous global error handler branch that formats errors into interactive Slack markdown blocks detailing exactly where execution failed.

## Output Contract

The final payload emitted by the log node or returned at execution completion satisfies the following JSON contract:

| Field Name | Type | Description | Example Value |
| :--- | :--- | :--- | :--- |
| `caller_number` | `string` | International E.164 phone format of the customer | `"+15550199"` |
| `call_duration` | `number` | Total duration of the call in seconds | `142.5` |
| `disposition` | `string` | LLM outcome classification classification | `"interested"` |
| `transcript_summary` | `string` | Parsed high-level summary of transcript | `"Caller was interested in the pricing structure. Needs demo next week."` |
| `crm_status` | `string` | Status of contact creation inside CRM | `"Opportunity Created"` |
```json
{
  "caller_number": "+15550199",
  "call_duration": 142.5,
  "disposition": "interested",
  "transcript_summary": "Caller was interested in the pricing structure. Needs demo next week.",
  "crm_status": "Opportunity Created"
}
```

## Setup & Credentials Requirements
- Populate `VAPI_API_KEY` (or Retell AI webhook signatures) in `.env` to validate inbound webhooks.
- Reference GoHighLevel API credentials in n8n (`goHighLevelApi` or custom HTTP node header `Authorization: Bearer {{GHL_API_KEY}}`).
- Set up Airtable OAuth credentials configured with scopes `data.records:write`.
