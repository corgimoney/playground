# Financial model

Status: proposed for approval.

[Planning index](README.md)

Use a double-entry internal ledger with a simple user-facing transaction model. A transaction groups postings atomically. Transfers, refunds, splits, and corrections have explicit representations. Historical edits retain a revision trail.

Represent currency amounts with exact scaled integers or decimal values and explicit currency/rounding rules. Securities quantities and prices use separately defined decimal precision. Never use binary floating point for authoritative money calculations. Define how multi-currency transactions balance; do not sum unlike currencies as if they were equivalent.

Balances and reports are derived from ledger records, optionally through rebuildable local projections. Reference prices and FX rates have source, timestamp, and freshness metadata. Changing a market quote does not rewrite the historical amount of a transaction.

The first vertical slice includes accounts, categories, transactions, transfers, and balances. Investment lots, advanced corporate actions, budgeting, bank connections, and elaborate reporting remain later product work; the scaffold should not claim to implement them.
