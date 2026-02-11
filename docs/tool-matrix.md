# Tool Integration Matrix

Complete mapping of open-source tools to VERITAS architecture components. Based on evaluation of 50+ tools.

## Document Processing

| Tool | Provider | Purpose | Architecture Component | Priority |
|------|----------|---------|------------------------|----------|
| Docling | IBM / LF AI | Layout-aware PDF parsing, hierarchical structure | OCR Pipeline Steps 1-4 | HIGH |
| Dolphin | ByteDance | Document VLM (258M params), multi-modal parsing | OCR Pipeline Steps 5-7 | HIGH |
| dots.ocr | Rednote | High-quality multi-language OCR | OCR Pipeline Step 5 | HIGH |
| open-parse | Filimoa | Semantic chunking for embeddings | Chunking Layer | HIGH |
| PaddleOCR | Baidu | Chinese/Asian script OCR | OCR Pipeline (fallback) | MEDIUM |
| Firecrawl | Firecrawl | Web to LLM-ready markdown | Data Ingestion | HIGH |

## RAG and Retrieval

| Tool | Provider | Purpose | Architecture Component | Priority |
|------|----------|---------|------------------------|----------|
| LightRAG | HKUDS | Graph-enhanced dual-level retrieval | GraphRAG Orchestrator | HIGH |
| Microsoft GraphRAG | Microsoft | Enterprise GraphRAG with community detection | GraphRAG Orchestrator | HIGH |
| RAGFlow | Infiniflow | All-in-one RAG platform | RAG Pipeline | MEDIUM |
| FalkorDB | FalkorDB | Fast graph DB (RedisGraph successor) | GraphRAG Alternative | MEDIUM |

## Memory Management

| Tool | Provider | Purpose | Architecture Component | Priority |
|------|----------|---------|------------------------|----------|
| SimpleMem | Aiming Lab | Efficient lifelong memory with semantic compression | Memory Management | HIGH |
| memobase | MemoDB | Agent memory database | Long-Term Memory | HIGH |
| Acontext | MemoDB | Infinite context management | Context Window Manager | HIGH |
| Mem0 | Mem0 Labs | Persistent memory layer | Long-Term Memory | MEDIUM |
| Redis | Redis Labs | Working memory, real-time state | Working Memory | HIGH |

## Agentic Systems

| Tool | Provider | Purpose | Architecture Component | Priority |
|------|----------|---------|------------------------|----------|
| AgentScope | Alibaba | Multi-agent framework with MCP support | Multi-Agent Interface | HIGH |
| LangGraph | LangChain | State machine workflows | Agent Workflows | HIGH |
| DSPy | Stanford NLP | Prompt optimization, self-improving | Context Engineering | HIGH |
| ART | OpenPipe | RL training for multi-step agents (GRPO) | Agent RL Training | HIGH |
| agent-lightning | Microsoft | RL-based agent optimization | Agent Training | HIGH |

## Inference and Embeddings

| Tool | Provider | Purpose | Architecture Component | Priority |
|------|----------|---------|------------------------|----------|
| vLLM | vLLM Team | High-throughput LLM serving | LLM Serving | HIGH |
| mini-sglang | SGLang | Efficient inference | LLM Serving | HIGH |
| EmbedAnything | Starlight | Universal embeddings (text, image, audio) | Embedding Layer | HIGH |
| Celeste AI | withceleste | Unified multi-modal AI SDK, 15+ providers | LLM Abstraction | HIGH |

## Data Quality

| Tool | Provider | Purpose | Architecture Component | Priority |
|------|----------|---------|------------------------|----------|
| Great Expectations | GX | Data validation | Quality Assessment | HIGH |
| dbt | dbt Labs | Data transformation | Data Curation | HIGH |
| Apache Kafka | Apache | Event streaming | Event Bus | HIGH |

## Observability

| Tool | Provider | Purpose | Architecture Component | Priority |
|------|----------|---------|------------------------|----------|
| Phoenix | Arize | LLM observability | Quality Assessment | HIGH |
| OpenTelemetry | CNCF | Distributed tracing | Observability Layer | HIGH |
| Prometheus | CNCF | Metrics collection | Monitoring | HIGH |
| Grafana | Grafana Labs | Visualization | Dashboards | HIGH |
| Loki | Grafana Labs | Log aggregation | Logging | HIGH |
| Tempo | Grafana Labs | Trace storage | Tracing | HIGH |

## Security and Governance

| Tool | Provider | Purpose | Architecture Component | Priority |
|------|----------|---------|------------------------|----------|
| AgenShield | agen-co | 6-layer defense-in-depth for AI agents | MCP Security | HIGH |

## Databases

| Database | Purpose | Priority |
|----------|---------|----------|
| PostgreSQL/TimescaleDB | Relational metadata + time-series | Core |
| Neo4j | Knowledge graph | Core |
| Qdrant | Vector embeddings | Core |
| OpenSearch | Full-text search | Core |
| Redis | In-memory cache | Core |
| Hyperledger Fabric | Blockchain trust anchoring | Phase 2 |
| MinIO/S3 | Object storage (data lake) | Core |

## Domain-Specific (Wind Energy)

| Tool | Purpose | Architecture Component | Priority |
|------|---------|------------------------|----------|
| Speckle2Graph | BIM/IFC to graph conversion | BIM Processing | MEDIUM |
| Custom SCADA parsers | Time-series wind data | TimescaleDB Ingestion | HIGH |
| IFC-Graph patterns | Wind turbine relationships | Knowledge Graph | HIGH |
