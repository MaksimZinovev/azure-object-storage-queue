# Local POC without infra: Azurite

You can prototype Azure Blob Storage **locally** using **Azurite**, the official Azure Storage emulator.

## Why this is great for you
- No infra ticket
- Same SDK calls you’ll use in Azure later
- You can keep your existing `fs` JSON storage and add a Blob adapter

## Suggested approach
1) Define a tiny storage interface:
   - `put(id, json)`
   - `get(id)`
   - `list(prefix)`
   - `delete(id)`
2) Implement:
   - `FsStore` (current)
   - `BlobStore` (Azurite locally, real Blob later)
3) Switch backend via env var.

## Running Azurite
- easiest: run via Docker
- then point Azure SDK to the emulator connection string.

(Exact commands depend on whether you prefer Node SDK or CLI tooling.)
