# Architecture (with Mermaid diagrams)

## Blob-only (recommended for now)

### Key naming scheme (example)

```
responses/{env}/{service}/{testRunId}/{yyyy-mm-dd}/{timestamp}-{requestId}.json
```

Examples:
- `responses/dev/schoolendar/testRun-42/2026-02-15/1700Z-req-abc123.json`
- `responses/ci/payments/run-991/2026-02-15/1705Z-req-def456.json`

### Flow diagram

```mermaid
flowchart LR
  A[Express mock service] -->|PUT response JSON| B[(Azure Blob Storage)]
  A -->|GET by id| B
  A -->|LIST by prefix<br/>run/service/date| B
  T[Tester] -->|Open in Storage Explorer| B
```

### Lifecycle sequence

```mermaid
sequenceDiagram
  participant S as Mock Service
  participant B as Blob Storage
  participant U as Tester

  S->>B: Upload blob (responses/.../timestamp-requestId.json)
  Note over S,B: store JSON body as immutable file

  S->>B: Read blob by key (during test replay/debug)
  B-->>S: JSON content

  U->>B: List blobs by prefix (history browsing)
  B-->>U: Keys + metadata (time/size)
  U->>B: Download/open blob
```

## Optional: add a tiny index later

If you need filtering (status/userId tags) without scanning blobs.

```mermaid
flowchart LR
  A[Express mock service] -->|PUT JSON| B[(Blob Storage)]
  A -->|Upsert metadata| I[(Index Store: Table/SQL/Cosmos-small)]
  Q[UI / debug view] -->|Query metadata| I
  Q -->|Open JSON body| B
```

Index record example:
- id, createdAt, env, service, testRunId, statusCode, tags, blobKey
