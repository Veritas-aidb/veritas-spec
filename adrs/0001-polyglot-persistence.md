# ADR 0001: Polyglot Persistence over Single-Database Architecture

- **Status**: Accepted
- **Date**: 2026-02-11
- **Decision Makers**: Sage Khan

## Context

Industrial autonomous systems generate heterogeneous data: SCADA time-series, knowledge graphs, document embeddings, full-text content, real-time state, and audit trails. We need a storage strategy that handles all these workloads.

## Decision

Adopt polyglot persistence with 7 specialized databases, each optimized for its workload, coordinated via Kafka event bus and a provenance tracking layer.

| Database | Workload | Justification |
|----------|----------|---------------|
| PostgreSQL/TimescaleDB | Relational + time-series | Mature, extensible, hypertable support |
| Neo4j | Graph traversal | Cypher query language, mature ecosystem |
| Qdrant | Vector similarity | Purpose-built for embeddings, fast ANN |
| OpenSearch | Full-text search | Distributed, inverted index, log aggregation |
| Redis | In-memory cache | Sub-millisecond latency, pub/sub |
| Hyperledger Fabric | Immutable audit | Permissioned blockchain, enterprise-grade |
| MinIO/S3 | Object storage | S3-compatible, large binary handling |

## Alternatives Considered

### Single Relational Database (PostgreSQL only)
- **Pros**: Simplicity, ACID guarantees, mature tooling
- **Cons**: Poor at graph traversal, vector search, time-series at scale, full-text search
- **Rejected**: Cannot serve all workload patterns efficiently

### Data Lakehouse (Delta Lake / Iceberg)
- **Pros**: Unified storage, ACID on object storage, schema evolution
- **Cons**: Still single-engine query pattern, no native graph or vector support
- **Rejected**: Does not eliminate need for specialized engines

### Data Mesh
- **Pros**: Domain ownership, decentralized governance
- **Cons**: Organizational pattern not technical architecture, still needs storage decisions
- **Rejected**: Complementary, not alternative. VERITAS can serve as infrastructure under a data mesh

## Consequences

### Positive
- Each database used for its optimal workload
- Independent scaling per workload type
- Best-in-class performance for each data pattern

### Negative
- Operational complexity (7 databases to maintain)
- Cross-database consistency requires explicit coordination
- Higher infrastructure cost

### Mitigations
- Kafka event bus for eventual consistency without 2PC
- Global UUID provenance tracker for cross-database linkage
- Docker Compose / Kubernetes for operational management
- Trust-scored routing reduces unnecessary data duplication

## References

- Sadalage and Fowler (2012): NoSQL Distilled — polyglot persistence concept
- Zhang et al. (2019): GRIT — polyglot transactions
- Pereira et al. (2025): TPPFM — transparent polyglot persistence framework
