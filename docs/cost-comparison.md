# Cost comparison (directional)

## Inputs

- JSON size examples: 8 KB, 10 KB, 71 KB
- Use ~30 KB average for quick math

## Storage growth (monthly)

Scenario B (worst case):
- 1000 writes/day × 30 days × 30 KB ≈ 900,000 KB ≈ **0.9 GB/month**
If average is 50 KB: ≈ **1.5 GB/month**

That’s tiny.

## Operations per month

- Scenario A: (100+200)/day × 30 ≈ **9,000 ops/month**
- Scenario B: (1000+2000)/day × 30 ≈ **90,000 ops/month**

## What you pay for

### Blob
- GB stored
- transactions (per 10k operations)

At your scale, transaction cost is usually negligible; storage dominates.

### Cosmos
- Serverless: RU consumption per operation + storage
- Provisioned/autoscale: baseline RU/s even when idle + storage

## Practical takeaway
- Blob: typically “a few dollars/month” at this usage.
- Cosmos Serverless: could still be low, but depends on RU cost per read/write and indexing.
- Cosmos Provisioned: often the expensive one for low traffic due to baseline throughput.

If you want a precise estimate, measure Cosmos RU headers for a representative write/read and multiply by monthly ops.
