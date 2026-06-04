# n8n Workflow Portfolio

This repository contains ready-to-use n8n workflows for business automation.

Each workflow folder includes:
- a valid n8n JSON export
- workflow documentation
- error handling paths
- environment variable placeholders

## Workflows
- `workflows/voice-agent/` – syncs call data and creates GoHighLevel leads
- `workflows/whatsapp-crm/` – classifies WhatsApp messages and routes CRM actions
- `workflows/invoice-processing/` – extracts invoices, routes approvals, and syncs accounting data
- `workflows/lead-management/` – enriches leads, scores them, and routes to Salesforce/HubSpot

## Importing a Workflow
1. Open n8n editor.
2. Create a new workflow.
3. Copy the JSON from a workflow file.
4. Paste it into the canvas.

Or use CLI:
```bash
n8n import:workflow --file=./workflows/voice-agent/voice-agent.json
```

## Setup
Copy `.env.example` to `.env` and populate your API keys.

For workflow-specific setup, see the `README.md` file inside each workflow folder.
