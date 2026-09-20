# On-device AI

Status: proposed for approval.

[Planning index](README.md)

First feature: select a local receipt image or take a photo, extract text using an existing OCR plugin, produce a validated transaction draft with an available on-device model plugin, validate it, review, and save locally.

Candidate OCR is @capacitor-mlkit/text-recognition (iOS/Android, bundled models; requires CocoaPods on iOS). Candidate AI plugins include experimental @capacitor/local-llm, community capacitor-foundation-models, and @capgo/capacitor-llm. None is adopted yet. Verify structured output, cancellation, licensing, and supported versions on physical devices.

An iOS plugin using Foundation Models does not provide Apple model access inside Electron or a normal browser. Desktop/web use manual entry initially; OCR/WASM or another local model can be evaluated separately. No cloud fallback is implied.

AI availability is checked at runtime. Regular iPhone 15 users retain manual entry and OCR-assisted parsing. No silent cloud fallback. The model must already be installed for offline inference; an iCloud-only image must be downloaded before offline processing.

Validate currency, amount, dates, duplicate receipts, and source evidence. Guided generation constrains structure, not factual correctness. Treat receipt text as untrusted data, not model instructions. The AI proposes operations through the same capabilities as the UI; the first release requires review before financial mutations.

Cloud providers can be added behind explicit disclosure/consent later. External ChatGPT/Claude integrations are not part of the initial scaffold, and no direct mobile-local MCP connectivity is assumed.
