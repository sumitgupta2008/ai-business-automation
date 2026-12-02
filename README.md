# AI Business Automation & Lead Management

An n8n workflow for qualifying service-business enquiries and coordinating follow-up. It combines Gemini-assisted classification with structured validation, a rules-based fallback, Google Sheets and Gmail.

## How it works

1. Collect, validate and normalise the enquiry.
2. Ask Gemini to qualify the lead; validate the structured response and fall back to deterministic rules when needed.
3. Classify the lead and flag possible duplicate matches in Google Sheets.
4. Store the enquiry, send an acknowledgement and notify the owner about high-priority leads.
5. Offer a booking link to eligible leads.

```mermaid
flowchart LR
  A[Enquiry] --> B[Validate and normalize]
  B --> C[Gemini qualification]
  C --> D{Valid response?}
  D -->|Yes| F[Classify lead]
  D -->|No or unavailable| E[Rule-based fallback]
  E --> F
  F --> G[Duplicate lookup and Sheets record]
  G --> H[Customer acknowledgement]
  F --> I[Priority alert and booking link]
```

## Setup and limitations

The sanitised workflow is in `workflows/lead-agent.sanitized.json`. See [setup](docs/setup.md) for import and configuration and [technical notes](docs/technical.md) for the integration boundaries. Configure your own credentials and use fictional data when exploring it. A booking link is offered; calendar events are not created directly. Duplicate matches are flagged rather than guaranteed to be prevented. Integration nodes and error paths are implemented, but this description does not claim a fresh end-to-end provider run.
