# Use Case 2: WhatsApp CRM Automation (HubSpot & OpenAI Integration)

This production-ready workflow receives inbound WhatsApp Business messages, performs zero-temperature classification on the customer's intent using OpenAI, and branches execution path to create Deals, Tickets, or Opt-Out subscriptions in HubSpot. 

To support SaaS and multi-tenant architectures, it validates a `client_id` parameter on the payload, ensuring data isolation throughout.

## Architecture & Visual Mapping

```mermaid
graph TD
    A[WhatsApp Inbound Webhook] --> B[Isolate Tenant & Payload]
    B --> C[OpenAI Intent Classifier]
    C --> D{Intent Switch Router}
    
    D -->|interested| E[HubSpot: Create Deal]
    E --> F[WhatsApp: Send Offer Template]
    
    D -->|support| G[HubSpot: Create Ticket]
    G --> H[WhatsApp: Send Ticket Template]
    
    D -->|unsubscribe| I[HubSpot: Tag Unsubscribed]
    I --> J[WhatsApp: Send Opt-Out Template]
    
    %% Error Handling
    Error[Error Trigger] --> SlackAlert[Slack Error Alert]
```

## Trigger Type
- **Webhook Node**: Inbound POST listener receiving raw Webhook events from Meta's WhatsApp Cloud API.
- **Webhook Endpoint**: `/whatsapp-inbound`

## Multi-Tenant Safety
All incoming webhook requests must supply a `client_id` parameter in the request payload. This value is mapped directly to HubSpot custom properties (`properties.tenant_client_id`) on all generated CRM Objects (Deals, Tickets, Contacts). This prevents data leakage and ensures multi-tenant integrity across databases.

## Step-by-Step Node Execution
1. **WhatsApp Inbound Webhook**: Receives the raw inbound messaging payload containing the sender phone number and message body content.
2. **Isolate Tenant & Payload**: Set node that isolates key parameters: `client_id` (identifying the tenant client), `sender_phone`, and `message_text`.
3. **OpenAI Intent Classifier**: Sends message text to `gpt-4o-mini` with a system prompt instructions to categorize intent into exact matches: `interested`, `support`, or `unsubscribe`.
4. **Intent Switch Router**: Routes execution based on the exact string returned by OpenAI:
   - **Branch 1 (interested)**: Triggers Deal creation in HubSpot, placing it in the `appointmentscheduled` deal stage, with the tenant ID tagged.
   - **Branch 2 (support)**: Triggers Ticket creation in HubSpot with the WhatsApp message text mapped to the ticket contents.
   - **Branch 3 (unsubscribe)**: Automatically flags the contact for opt-out in HubSpot to avoid future communications.
5. **WhatsApp Respond Templates**: Dispatches context-appropriate template notifications back to the customer via Meta WhatsApp Cloud API (Templates: `interested_followup`, `support_received`, `unsubscribe_confirm`).

## Output Contract

Depending on the classified branch, the workflow emits one of the following output contracts upon completing its operations:

| Field Name | Type | Description | Example Value |
| :--- | :--- | :--- | :--- |
| `client_id` | `string` | Isolated tenant client identifier | `"client_uuid_9982"` |
| `sender_phone` | `string` | WhatsApp sender telephone number | `"447911123456"` |
| `classified_intent` | `string` | Output category from OpenAI Classifier | `"interested" \| "support" \| "unsubscribe"` |
| `crm_object_id` | `string` | Generated ID of HubSpot Deal / Ticket / Contact | `"928172938"` |
| `whatsapp_message_status` | `string` | Message dispatch status | `"sent"` |

```json
{
  "client_id": "client_uuid_9982",
  "sender_phone": "447911123456",
  "classified_intent": "interested",
  "crm_object_id": "928172938",
  "whatsapp_message_status": "sent"
}
```

## Setup & Credentials Requirements
- Set `WHATSAPP_BUSINESS_API_TOKEN` (Meta system user access token) and `OPENAI_API_KEY` (for classification API calls) in your `.env` configuration.
- Connect HubSpot Developer / Private App credentials via the Private App Access Token placeholder (`{{HUBSPOT_API_KEY}}`).
