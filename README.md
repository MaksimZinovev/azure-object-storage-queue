# mock-storage-blob-adoption

[![Azure](https://img.shields.io/badge/Azure-Blob%20Storage-blue)](https://azure.microsoft.com/services/storage/blobs/) [![ADR](https://img.shields.io/badge/ADR-001-success)](#adr)

A small, beginner-friendly decision bundle: **store mock JSON responses in Azure Blob Storage** (object storage) instead of Cosmos DB, optimized for low traffic + manual debugging workflows.

## Table of contents
- [Executive summary](#executive-summary)
- [Context](#context)
- [Recommendation](#recommendation)
- [Architecture](#architecture)
- [Cost snapshot](#cost-snapshot)
- [Security snapshot](#security-snapshot)
- [ADR](#adr)
- [Local POC](#local-poc)
- [Artifacts](#artifacts)
- [References](#references)

## Executive summary

**Decision:** Use **Azure Blob Storage** to store mock JSON responses (8–71 KB), keyed by request/test-run, and list by prefix for history browsing.

**Why (top drivers):**
1) **Simpler infra**: no partition keys, RU modes, or index tuning.
2) **Cheaper at low usage**: storage is tiny (~0.9–1.5 GB/month in worst scenario), ops are low (≤90k/month).
3) **Easy for a mock**: “response = file”. Debugging becomes “open the blob”.

**When to reconsider Cosmos:** if you need frequent queries like “find all responses where `status=500` and `userId=X` over last 7 days” across a lot of data.

## Context

Traffic scenarios:
- **A:** 100 writes/day, 200 reads/day (~9k ops/month)
- **B:** 1000 writes/day, 2000 reads/day (~90k ops/month)

JSON sizes from real examples:
- 8 KB, 10 KB, 71 KB (call it **~30 KB avg** for napkin math)

Primary use:
- store big-ish structured JSON
- retrieve by ID
- manual history browsing for failed tests/errors

## Recommendation

Start **Blob-only** (storage + listing). Add a tiny index later only if you truly need filtering/search.

## Architecture

See [docs/architecture.md](docs/architecture.md) for mermaid diagrams and key naming conventions.

## Cost snapshot

With ~30 KB average payload:
- Scenario B monthly new data: **~0.9 GB/month** (1000/day × 30 days × 30 KB)
- Even at 50 KB avg: **~1.5 GB/month**

At this scale, Blob storage is typically **a few dollars/month**; Cosmos cost depends on RU consumption and/or provisioned throughput baseline.

Details: [docs/cost-comparison.md](docs/cost-comparison.md)

## Security snapshot

Both Blob and Cosmos can meet enterprise requirements (Entra ID auth, encryption, private endpoints).
Blob is usually **easier to secure correctly** for a “files in a vault” pattern.

Details: [docs/security-comparison.md](docs/security-comparison.md)

## ADR

- [ADR-001 Blob vs Cosmos](docs/ADR-001-blob-vs-cosmos.md)

## Local POC

You can build a local POC without infra help using **Azurite** (Azure Storage emulator) and a simple storage adapter interface.

Details: [docs/local-poc-azurite.md](docs/local-poc-azurite.md)

## Artifacts

- [Conversation transcript](docs/conversation-transcript.md)
- [Article explanation](docs/article-object-storage-queue-explained.md)

## References
- turbopuffer article: “How to build a distributed queue in a single JSON file on object storage” (Feb 12, 2026)
- Azure docs for Blob auth/security/SAS and Azurite (linked inside docs)
