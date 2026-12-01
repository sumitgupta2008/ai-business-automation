# Technical design

Input validation checks name, email shape, phone digit count, requested service and message length. Normalization trims whitespace, lowercases email and normalizes phone.

Gemini output must contain an integer score 0–100, consistent classification (HOT >=70, WARM >=40, otherwise COLD), and nonempty summary, reason and suggestedResponse. Invalid results and provider errors use deterministic scoring. This contract validation does not establish factual correctness or prompt-injection resistance.

Sheets matching compares normalized email OR phone, then marks possible_duplicate or unique. Lookup errors become check_failed; processing can continue. This is best-effort detection with no atomic uniqueness or send deduplication guarantee.

HOT/WARM leads receive a configured booking URL in a templated acknowledgement. COLD leads receive acknowledgement without a booking offer. The workflow has no Calendar event-creation node or availability lookup.

Gemini, Sheets and Gmail have recovery branches. Sheets save failure stops the downstream delivery branch. Gmail recovery records failure and can continue to classification/owner alert. There is no independently verified retry scheduler or dead-letter queue.

Planned improvements: atomic duplicate policy, delivery idempotency, integration tests with isolated providers, booking availability/event confirmation and durable retry monitoring. These are not claimed as completed.

No historical screenshots were available in the inspected project. No workflow screenshot is represented as proof of provider execution.
