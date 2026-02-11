# Extended Medallion Architecture

## Overview

VERITAS extends the traditional medallion architecture (Bronze/Silver/Gold) with a **Platinum** tier for blockchain-anchored, high-trust data. Tier promotion is automated via trust scoring — not manual.

## Tier Definitions

### Bronze (Data Lake)

- **Storage**: MinIO/S3
- **State**: Raw, immutable, as-received
- **Trust Level**: Unvalidated
- **Retention**: Indefinite (source of truth for reprocessing)
- **Access**: Internal pipelines only

All incoming data lands in Bronze regardless of source or type. This ensures no data is lost and reprocessing is always possible.

### Silver (Validated)

- **Storage**: PostgreSQL, TimescaleDB, OpenSearch
- **State**: Schema-validated, cleaned, standardized, enriched
- **Trust Level**: Assessed (trust score computed, uncertainty quantified)
- **Retention**: Configurable per data type
- **Access**: Internal services, quality dashboards

Data promoted from Bronze after passing through the quality pipeline. Schema validation, anomaly detection, and standardization applied. Trust score assigned with confidence bounds.

### Gold (Analytics-Ready)

- **Storage**: Neo4j (knowledge graph), Qdrant (vectors), pre-computed views
- **State**: Optimized for consumption, cross-referenced, embedded
- **Trust Level**: Verified (trust score above threshold, provenance complete)
- **Retention**: Refreshed on schedule
- **Access**: APIs, agent queries, dashboards

Data promoted from Silver when trust score exceeds Gold threshold and provenance chain is complete. Includes knowledge graph relationships, vector embeddings, and pre-computed analytics.

### Platinum (Blockchain-Anchored)

- **Storage**: Hyperledger Fabric (hashes + metadata), off-chain (full data)
- **State**: Immutable, cryptographically verified, consensus-validated
- **Trust Level**: Trusted (highest tier, tamper-evident)
- **Retention**: Permanent (blockchain immutability)
- **Access**: Audit queries, compliance reporting, cross-organization verification

Data promoted from Gold when:
- Regulatory compliance requires immutability
- Multi-party verification is needed
- Audit trail must be tamper-evident
- Trust score exceeds Platinum threshold

On-chain: SHA-256 hash + metadata + timestamp + trust score.
Off-chain: Full data in appropriate polyglot store with blockchain reference.

## Tier Promotion

Promotion is automated via quality gates:

```
Bronze -> Silver: Quality pipeline pass + trust score computed
Silver -> Gold:   Trust score > Gold threshold + provenance complete
Gold -> Platinum: Compliance requirement OR trust score > Platinum threshold
```

Demotion is also possible:
- Data quality degradation triggers re-assessment
- Trust score drops below tier threshold
- Provenance chain broken

## Trust Score Thresholds

Thresholds are domain-configurable. Default wind energy thresholds:

| Tier | Trust Score Range | Confidence Requirement |
|------|-------------------|----------------------|
| Bronze | 0.0 - 1.0 (any) | None |
| Silver | 0.3 - 1.0 | Uncertainty < 0.5 |
| Gold | 0.7 - 1.0 | Uncertainty < 0.3 |
| Platinum | 0.9 - 1.0 | Uncertainty < 0.1 |
