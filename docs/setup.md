# Local demo setup

1. Use a local n8n instance. Historical project notes record n8n 2.42.5 and Node.js 24; compatibility was not freshly tested.
2. Import ../workflows/lead-agent.sanitized.json through the n8n workflow import UI. Leave it inactive.
3. Create credentials in n8n for Gemini, Google Sheets and Gmail; assign them to their nodes. No credentials ship in the export.
4. Replace REPLACE_WITH_DEMO_SHEET_ID in both Sheets nodes. Select a demo sheet named Leads and map the append columns to the incoming normalized/structured fields shown in the node. Recheck mappings in your installed n8n version.
5. Replace the placeholder booking URL in Build V2 Structured Output, and the owner recipient in Send HOT Lead Owner Alert. Review form, Gemini model and all Google node selections.
6. Use only the fictional test-data fixtures with the form's test mode. Confirm HOT/WARM/COLD, invalid input, repeated contact, AI failure, malformed AI output, Sheets failure and email failure paths.
7. Review the demo sheet and mailbox manually. Do not activate an external endpoint or run production traffic as part of portfolio setup.

The sanitized workflow is configuration-required, not plug-and-play. The JSON test report covers offline code logic, not credential setup or provider delivery.
