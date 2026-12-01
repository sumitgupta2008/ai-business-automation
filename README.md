# AI Business Automation & Appointment Agent

**Zerex · n8n · Gemini · Google Sheets · Gmail**

- My best-selling freelance project, sold to multiple businesses.
- Qualifies service-business enquiries, validates AI responses and prepares customer follow-up.
- Includes a sanitized export, fictional fixtures and technical documentation.
- Sales history is owner-reported; technical test evidence is listed separately.

## Architecture

```mermaid
flowchart LR
 A[Lead form] --> B[Validate and normalize]
 B --> C[Gemini qualification]
 C --> D{AI result valid?}
 C -->|Provider failure| E[Rule-based fallback]
 D -->|No| E
 D -->|Yes| F[Validated AI score]
 E --> G[Build structured result]
 F --> G
 G --> H[Sheets duplicate lookup]
 H --> I[Append lead to Sheets]
 I --> J[Customer Gmail confirmation]
 J --> K{HOT lead?}
 K -->|Yes| L[Owner Gmail alert]
 G --> M[HOT/WARM booking link]
 B -->|Invalid| N[Reject with validation errors]
```

## Implementation and evidence

| Capability | Verified status |
|---|---|
| Form validation, normalization, HOT/WARM/COLD scoring | Implemented; offline fixture checks passed |
| Gemini node and structured response validation | Implemented; validator tested offline; provider not rerun |
| Missing/malformed AI fallback | Implemented; local logic checked |
| Sheets lookup, duplicate flags and append | Implemented; no fresh provider execution |
| Customer acknowledgement and HOT owner Gmail alert | Implemented; no fresh sends |
| Appointment booking | Booking-link offer for HOT/WARM; no direct event creation |
| Recovery branches | Present for Gemini, duplicate lookup, Sheets and Gmail failures |

Historical local notes describe browser-tested integrations. This review independently checked the export and ran the offline harness; it did not repeat those external tests. See [setup](docs/setup.md), [design and limitations](docs/technical.md) and [test evidence](docs/test-results.json).

## Read the results honestly

The latest export contains connected integration nodes; older V1/V2 scaffold notes are superseded for architecture, but do not establish fresh end-to-end success. Duplicate detection flags possible matches and still appends the enquiry. It does not guarantee exactly-once processing or suppress duplicate messages. Sheets append failure terminates that branch before customer email. The Gemini suggested response is validated, while customer acknowledgement uses a deterministic template.

## Safety

Import inactive and use fictional leads only. Credentials, original sheet/calendar identifiers, owner address, runtime metadata and execution data were removed. External services require your own credentials and may have usage limits; this preparation incurred no provider usage or paid services.
