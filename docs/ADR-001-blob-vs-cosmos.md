# ADR-001: Store mock JSON responses in Azure Blob Storage

Date: 2026-02-15
Status: Accepted

## Decision

Store mock JSON responses as blobs in **Azure Blob Storage** using a deterministic key structure.
Optionally maintain a lightweight index later if advanced querying is needed.

## Context

- JSON size (real examples): 8 KB, 10 KB, 71 KB
- Usage scenarios:
  - A) 100 writes/day, 200 reads/day (~9k ops/month)
  - B) 1000 writes/day, 2000 reads/day (~90k ops/month)
- History browsing is **manual + low frequency** (tester opens stored JSON while investigating failures)
- Drivers (most important first):
  1) Simplicity of setup/infra
  2) Cost
  3) Ease of use in the mock service

## Options considered

### Option 1 — Azure Blob Storage (object storage)
Store each response as an object (file) and browse history by listing objects under a prefix.

### Option 2 — Azure Cosmos DB
Store each response as a document and use query/indexing features for browsing and filtering.

## Why Blob Storage

### 1) Simplicity
Blob requires:
- Storage account + container
- Put/Get/List/Delete

Cosmos adds:
- account + db + container
- partition key decisions
- RU mode (serverless/provisioned/autoscale)
- index behavior considerations

For a mock storage system, those Cosmos concerns are “extra surface area” for little benefit.

### 2) Cost (directional)
Blob cost tracks:
- GB stored
- number of transactions (per 10k operations)

Cosmos cost tracks:
- RU consumption (serverless), or baseline RU/s (provisioned/autoscale) + storage

At low and mostly-idle workloads, Blob tends to be cheaper and more predictable.

### 3) Fit for the workload
Your usage is:
- write once
- read occasionally
- open in UI sometimes

Blob naturally matches “response = file” and keeps debugging dead simple.

## Consequences

### Positive
- Minimal infra, minimal operational overhead
- Low cost at your traffic levels
- Easy manual history browsing
- Straightforward security posture

### Negative / tradeoffs
- No built-in JSON querying across blob contents
- If you want “search by field”, you’ll need an index (tiny DB/table) or build scan tooling

## Security comparison (summary)

Both can be secured well. Blob is usually easier to secure correctly for this use case.

Recommended Blob posture:
- Disable public access
- Prefer Entra ID + Managed Identity for the service
- Use short-lived user-delegation SAS only when human sharing is needed
- Use private endpoints/firewall rules where required
- Enable soft delete + versioning for investigation and accidental-delete protection

See: docs/security-comparison.md for details.

## Notes / future
If advanced filtering becomes a real need:
- Keep blobs as the “body” (source of truth for the full JSON)
- Add a small index store with minimal fields (id, run, timestamp, tags, status, blobKey)
