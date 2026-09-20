# API contracts and compatibility

Status: proposed for approval.

[Planning index](README.md)

Keep one canonical OpenAPI document. Generate the Swift client and TypeScript transport types, and wire runtime request validation from the contract. Avoid a second independently handwritten set of route schemas. Validate actual responses in contract tests.

Database rows, transport DTOs, and financial domain models are separate types with explicit mappings. Serialize exact decimal values as defined strings; define identifiers, dates, binary encodings, error codes, and pagination semantics precisely.

CI checks generated-output consistency and breaking API changes. Maintain fixtures for encrypted payload versions independently of the public API. An API deployment must support the declared window of installed client versions; incompatible clients receive a clear update requirement without losing local data.
