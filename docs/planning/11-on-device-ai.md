# On-device AI

Status: proposed for approval.

[Planning index](README.md)

First feature: select a local receipt image or take a photo, extract text with Vision, produce a typed transaction draft with an available on-device model, validate it, review, and save locally.

AI availability is checked at runtime. Regular iPhone 15 users retain manual entry and OCR-assisted parsing. No silent cloud fallback. The model must already be installed for offline inference; an iCloud-only image must be downloaded before offline processing.

Validate currency, amount, dates, duplicate receipts, and source evidence. Guided generation constrains structure, not factual correctness. Treat receipt text as untrusted data, not model instructions. The AI proposes operations through the same capabilities as the UI; the first release requires review before financial mutations.

Cloud providers can be added behind explicit disclosure/consent later. External ChatGPT/Claude integrations are not part of the initial scaffold, and no direct mobile-local MCP connectivity is assumed.
