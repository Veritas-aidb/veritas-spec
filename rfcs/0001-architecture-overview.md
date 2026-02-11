# RFC 0001: VERITAS Architecture Overview

- **Status**: Draft
- **Author**: Sage Khan (MSCA Scholar, Universidad de Granada)
- **Created**: 2026-02-11
- **Updated**: 2026-02-11

## Summary

This RFC defines the high-level architecture of VERITAS, an ontology-aware, agentic AI-powered polyglot DataOps ecosystem designed to serve as a single source of truth for autonomous industrial systems and linked agentic AI.

## Motivation

Industrial autonomous systems (wind farms, smart buildings, manufacturing plants) face a fundamental data challenge: heterogeneous data types — SCADA time-series, BIM/IFC models, contracts, maintenance logs, GIS data — each require different storage engines for optimal performance. Current approaches either:

1. Force all data into a single database (losing semantic richness)
2. Use ad-hoc polyglot setups without governance (losing trust and provenance)
3. Rely on manual data curation (consuming 60-80% of engineering effort)

VERITAS addresses these gaps with an architecture that combines ontology-driven validation, trust-based routing, and agentic AI orchestration.

## Architecture Layers

### Layer 1: Data Sources
Heterogeneous industrial data sources including SCADA sensors, GIS systems, documents (PDF, Word, spreadsheets), financial records, BIM/IFC models, weather stations, and contractual documents.

### Layer 2: Cybersecurity
RL-based False Data Injection (FDI) detection, Barrier Lyapunov functions for safe operational bounds, and game-theoretic resilience modeling. Security is architectural, not add-on.

### Layer 3: Data Lake (Bronze)
MinIO/S3-based raw data storage. All incoming data lands here first in immutable form. This is the extended medallion architecture's Bronze tier.

### Layer 4: Agentic SLM Data Quality and Curation Pipeline
Small Language Model (SLM)-powered quality assessment with:
- Schema validation via Great Expectations
- Anomaly detection
- Dual-uncertainty scoring (parametric uncertainty for data quality + approximation uncertainty for model confidence)
- Quality gate for tier routing decisions

### Layer 5: Document Processing Pipeline
13-step pipeline for industrial document processing:
1. Landing and registration
2. Type detection
3. Processor registry lookup
4. Format-specific ingestion
5. Layout analysis
6. Multi-engine OCR (Docling, Dolphin, dots.ocr)
7. Table extraction
8. Image extraction
9. Cross-page entity detection
10. Relationship extraction
11. Semantic chunking
12. Embedding generation
13. Dual format output (structured + vector)

### Layer 6: Event Bus
Apache Kafka for event-driven polyglot orchestration, ensuring consistency across heterogeneous stores without two-phase commit overhead.

### Layer 7: Polyglot Persistence
Seven specialized databases, each serving distinct workload patterns:

| Database | Purpose | Data Types |
|----------|---------|------------|
| PostgreSQL/TimescaleDB | Relational metadata + time-series | Structured data, SCADA readings |
| Neo4j | Knowledge graph | Relationships, ontology, dependencies |
| Qdrant | Vector embeddings | Semantic search, RAG retrieval |
| OpenSearch | Full-text search | Document content, logs |
| Redis | In-memory cache | Working memory, real-time state |
| Hyperledger Fabric | Blockchain trust anchoring | Audit trails, high-trust records |
| MinIO/S3 | Object storage | Raw files, large binaries |

### Layer 8: Provenance Tracker
Global UUID system providing bidirectional cross-database linkage. Every data entity receives a UUID tracked in PostgreSQL with references to its locations across all polyglot stores.

### Layer 9: GraphRAG Orchestrator
Combines knowledge graph traversal (Neo4j), vector similarity (Qdrant), and full-text search (OpenSearch) for grounded AI retrieval with domain ontology guidance.

### Layer 10: Memory Management
Working memory (Redis), long-term memory (memobase/SimpleMem), and context management (Acontext) for agentic systems requiring persistent state across interactions.

### Layer 11: Multi-Agent Interface
AgentScope + LangGraph + DSPy orchestration layer providing tool calling, context engineering, and multi-agent coordination for downstream agentic systems.

## Design Principles

1. **Ontology-First**: Domain ontologies control pipeline behavior, not just documentation
2. **Trust-Scored**: Every data entity carries a trust score with confidence bounds
3. **Event-Driven**: Kafka-mediated consistency without distributed transactions
4. **Security-by-Architecture**: Cybersecurity is a layer, not a feature
5. **Infrastructure > Heroics**: Reliable boring systems over flashy features
6. **Observe Everything**: Full trace observability for non-deterministic agentic pipelines

## Open Questions

- Optimal balance between on-chain and off-chain storage for different trust tiers
- Performance benchmarks for cross-database query federation at scale
- Memory management strategies for long-horizon quality assessment chains

## References

- Zhang et al. (2019): GRIT Polyglot Transactions
- Mazare and Ramezani (2024): RL-based FDI Mitigation
- Al Abdulwahid (2024): HATDRS Threat Detection
- Pereira et al. (2025): TPPFM Polyglot Persistence Framework
- de Curto et al. (2025): Polyglot Persistence + LLMs
- Reganti and Badam (2025): State of Applied AI 2025
