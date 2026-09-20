# Households and vaults

Status: proposed for approval.

[Planning index](README.md)

Keep users, devices, households, and vaults distinct:

- A user has independently authorized devices.
- A household organizes members and administrative responsibilities.
- A vault is a separate encrypted sharing boundary with explicit members.
- A personal vault remains private even if its owner belongs to a household.
- A shared vault supports owner/admin, editor, and viewer roles with a documented permission matrix.

Household administration does not automatically grant access to private vault keys. Start with invitations and approval by an authorized member; do not silently grant all household members access to every vault.

The server enforces membership and write permissions for requests. Clients also authenticate change authors and validate relevant membership/key epochs. A shared encryption key alone is insufficient to prove which member authored a write.

Revocation stops future server access and rotates keys for future changes. It cannot erase copies of information that a former member already decrypted. Define how queued offline edits from revoked devices are rejected or presented for authorized recovery, without silently losing those devices’ local work.
