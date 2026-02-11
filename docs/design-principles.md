# VERITAS Design Principles

## 1. Ontology-First

Domain ontologies (OWL/RDF) are not documentation artifacts — they are active control components. Ontologies drive:
- Data validation at ingestion
- Routing decisions to polyglot stores
- Quality assessment criteria
- Query decomposition strategies

When ontology and code disagree, the ontology is the source of truth.

## 2. Trust-Scored Data

Every data entity in VERITAS carries a trust score with confidence bounds. Trust is not a boolean — it is a continuous measure with quantified uncertainty.

- **Parametric uncertainty**: Captures data source reliability and measurement quality
- **Approximation uncertainty**: Captures model confidence in quality assessment
- **Combined score**: Drives tier placement (Bronze/Silver/Gold/Platinum)

Trust scores enable autonomous routing decisions without human intervention.

## 3. Event-Driven Consistency

Cross-database consistency is achieved through Kafka event bus coordination, not distributed transactions (2PC). This design choice:
- Avoids 2PC scaling bottlenecks
- Enables independent database scaling
- Provides natural audit trail via event log
- Supports replay and recovery

Eventual consistency is acceptable when every event is tracked and provenance is maintained.

## 4. Security by Architecture

Cybersecurity is a dedicated architectural layer, not a feature bolted onto services. The cybersecurity layer:
- Sits between data sources and the data lake
- Implements RL-based FDI detection for SCADA data
- Uses Barrier Lyapunov functions to enforce safe operational bounds
- Applies game-theoretic resilience modeling

This aligns with IEC 62443 industrial cybersecurity standards.

## 5. Infrastructure Over Heroics

Reliable, boring infrastructure wins over flashy features. This means:
- Comprehensive observability from day one (OpenTelemetry, Prometheus, Grafana)
- Health checks and circuit breakers on every service
- Automated recovery before manual intervention
- Performance monitoring before optimization

## 6. Observe Everything

Agentic AI pipelines are non-deterministic — the same input can produce different quality scores across runs. Traditional logging is insufficient. VERITAS requires:
- Structured traces for every agent decision
- Confidence score evolution tracking
- Tool call recording with inputs/outputs
- Trace comparison tooling for debugging

## 7. Provenance is Non-Negotiable

Every data entity must be traceable from source to consumption across all polyglot stores. The provenance tracker maintains:
- Global UUID for each entity
- Cross-database location references
- Transformation history
- Quality score evolution
- Lineage graph

## 8. Domain-Extensible

While VERITAS focuses on wind energy, the architecture is domain-agnostic. Domain specificity lives in:
- Ontology definitions (pluggable)
- Quality rules (configurable)
- Routing policies (declarative)
- Processing pipelines (composable)

Switching domains requires new ontologies and rules, not new architecture.
