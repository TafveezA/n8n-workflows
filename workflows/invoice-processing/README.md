# Use Case 3: AI-OCR Invoice Processing Pipeline

This production-grade workflow watches an inbound email inbox (IMAP/Gmail) for invoices, extracts incoming PDF and image attachments, analyzes them using OpenAI's Vision model (`gpt-4o`) to extract invoice structures, and logs the records to Airtable. 

If the invoice amount exceeds a predefined threshold ($1,000), it halts execution, dispatches an interactive approval request message to Slack, and waits for a callback approval before uploading the entry to the corporate accounting ERP (Xero).

## Architecture & Visual Mapping

```mermaid
graph TD
    A[IMAP Email Watcher] --> B[OpenAI Vision AI-OCR]
    B --> C[Format Parsed Invoice]
    C --> D[Airtable: Log Invoice]
    D --> E{Check Threshold: > $1000?}
    
    %% Above Threshold
    E -->|True| F[Send Slack Approval Request]
    F --> G[Wait for Approval Callback]
    G --> H{Approved?}
    H -->|Yes| I[Xero ERP API Ingestion]
    H -->|No| Stop[Stop Execution]
    
    %% Below Threshold
    E -->|False| I
    
    %% Error Handling
    Error[Error Trigger] --> SlackAlert[Slack Error Alert]
```

## Trigger Type
- **Email Read (IMAP) Node**: Polls the target email inbox for incoming unread emails matching the subject filter `"invoice"`.
- **Properties**: Configured to download attachments and pass binary data structures.

## Step-by-Step Node Execution
1. **Email Invoice Watcher**: Scans the email box and reads incoming attachments.
2. **OpenAI Vision AI-OCR**: Encodes binary PDF/Image pages to base64, embedding the byte array directly in OpenAI user completion message payloads. Instructs GPT-4o to return structured JSON mapping properties.
3. **Format Parsed Invoice**: Set node mapping GPT outputs to explicit local schema keys and casting float values.
4. **Airtable: Log Invoice**: Appends values to the master audit table.
5. **Check Threshold**: Evaluates if invoice amount exceeds `$1000.00`.
   - **Under $1000**: Directly schedules ERP posting.
   - **Over $1000 (Approval Flow)**:
     - Dispatches a Slack notification with dynamic action links using `{{ $execution.resumeUrl }}` callbacks.
     - Pauses the workflow instance inside the **Wait** node.
     - Resumes once webhook returns query status `approved` or `rejected`.
6. **Xero ERP Ingestion**: Sends structured accounts payable payloads to the Xero API endpoint.

## Output Contract

Upon completing accounting synchronization, the final node emits the following data schema:

| Field Name | Type | Description | Example Value |
| :--- | :--- | :--- | :--- |
| `vendor` | `string` | Extracted name of the invoicing vendor | `"Acme Corp Ltd"` |
| `invoice_number` | `string` | Extracted unique invoice ID number | `"INV-2026-889"` |
| `date` | `string` | Raw date printed on invoice | `"2026-06-01"` |
| `total` | `number` | Total invoice currency amount (float) | `1450.75` |
| `status` | `string` | Current approval stage status | `"APPROVED" \| "PENDING_APPROVAL" \| "REJECTED"` |
| `approved_by` | `string` | Identifier mapping who actioned approval callback | `"admin_slack_user"` |

```json
{
  "vendor": "Acme Corp Ltd",
  "invoice_number": "INV-2026-889",
  "date": "2026-06-01",
  "total": 1450.75,
  "status": "APPROVED",
  "approved_by": "admin_slack_user"
}
```

## Setup & Credentials Requirements
- Set up IMAP connection parameters and password / app password credentials.
- Set `OPENAI_API_KEY`, `SLACK_WEBHOOK_URL`, and `AIRTABLE_API_KEY` credentials in n8n.
- Configure Xero OAuth2 client applications inside the Xero Developer center, obtaining a Client ID and Client Secret referenced by n8n.
