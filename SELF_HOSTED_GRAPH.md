# Self-Hosting the Knowledge Graph: Replacing Zep Cloud

MiroFish uses Zep Cloud for knowledge graph storage, semantic search, and real-time memory updates during simulation. This document evaluates self-hosted alternatives and provides a migration path.

## What MiroFish Uses From Zep

The codebase interacts with Zep through 7 files across 14 distinct API calls:

| Capability | API Calls | Used In |
|-----------|-----------|---------|
| **Graph CRUD** | `graph.create()`, `graph.delete()` | `graph_builder.py` |
| **Ontology definition** | `graph.set_ontology()` with dynamic Pydantic entity/edge models | `graph_builder.py` |
| **Episode ingestion** | `graph.add_batch()`, `graph.add()` | `graph_builder.py`, `zep_graph_memory_updater.py` |
| **Episode polling** | `graph.episode.get()` → `.processed` flag | `graph_builder.py` |
| **Semantic search** | `graph.search(scope, reranker)` | `zep_tools.py`, `oasis_profile_generator.py` |
| **Node retrieval** | `graph.node.get()`, `graph.node.get_by_graph_id()` | `zep_entity_reader.py`, `zep_tools.py` |
| **Edge retrieval** | `graph.edge.get_by_graph_id()`, `graph.node.get_entity_edges()` | `zep_paging.py`, `zep_entity_reader.py` |
| **Temporal metadata** | `valid_at`, `invalid_at`, `expired_at` on edges | `zep_tools.py` (Panorama tool) |
| **Auto extraction** | Zep backend extracts entities/relationships from ingested text | Implicit in all ingestion |

### Ontology Model

MiroFish defines exactly 10 entity types (PascalCase) and edge types (UPPER_SNAKE_CASE) via LLM extraction. Each entity type has custom attributes and descriptions. The ontology is set on the graph before ingesting data, so Zep's extraction follows the defined schema.

### Real-Time Simulation Memory

During simulation, agent actions are converted to natural-language descriptions and streamed to Zep in batches of 5:

```
Agent_Alice: 发布了一条帖子：「content」
Agent_Bob: 点赞了Alice的帖子：「content」
Agent_Carol: 关注了用户「target_user_name」
```

Zep automatically extracts entities and relationships from these descriptions and integrates them into the existing graph.

### High-Level Retrieval Tools

The `ZepToolsService` builds four retrieval tools on top of the raw API:

- **SearchResult** — direct semantic search (edges/nodes), with local keyword fallback
- **InsightForge** — LLM decomposes query into sub-questions, runs multiple searches, aggregates entity insights and relationship chains
- **Panorama** — breadth search including expired/historical facts using temporal metadata
- **Interview** — queries individual agent memories from simulation profiles

---

## Self-Hosted Alternatives

### 1. Graphiti + Neo4j (Recommended)

[Graphiti](https://github.com/getzep/graphiti) is the open-source core of Zep Cloud, released under Apache 2.0. It is the most direct replacement because MiroFish's data model was designed around Zep, and Zep runs Graphiti internally.

**What maps directly:**

| MiroFish/Zep Feature | Graphiti Equivalent |
|----------------------|-------------------|
| Temporal edges (`valid_at`/`invalid_at`/`expired_at`) | Built-in bi-temporal model (event time + ingestion time) |
| Episode ingestion (`graph.add_batch()`) | `graphiti.add_episode()` — incremental, no batch recomputation |
| Semantic search | Hybrid search: semantic embeddings + BM25 + graph traversal |
| Auto entity/relationship extraction | Built-in LLM-powered extraction |
| Conflict resolution | Automatic — uses temporal metadata to invalidate outdated facts |
| Ontology/schema definition | Entity and edge type definitions (different API surface) |

**Graph backend options:** Neo4j 5.26+, FalkorDB, Kuzu, Amazon Neptune

**What changes:**

1. Replace `from zep_cloud.client import Zep` with Graphiti's Python client
2. Replace dynamic Pydantic ontology models with Graphiti's schema definition format
3. Episode polling (`episode.get().processed`) becomes synchronous or callback-based — Graphiti processes inline rather than asynchronously
4. Pagination utilities (`zep_paging.py`) can be simplified since Graphiti exposes different query patterns via Cypher/native graph traversal
5. Search calls change from `client.graph.search(scope="edges", reranker="cross_encoder")` to Graphiti's `search()` method with its own parameters

**Infrastructure required:**

```yaml
# Add to docker-compose.yml
services:
  neo4j:
    image: neo4j:5.26-community
    container_name: mirofish-neo4j
    ports:
      - "7474:7474"   # Browser UI
      - "7687:7687"   # Bolt protocol
    volumes:
      - neo4j_data:/data
    environment:
      - NEO4J_AUTH=neo4j/${NEO4J_PASSWORD}
      - NEO4J_PLUGINS=["apoc"]
    restart: unless-stopped

volumes:
  neo4j_data:
```

**Environment variables to replace:**

```env
# Remove
ZEP_API_KEY=...

# Add
NEO4J_URI=bolt://neo4j:7687
NEO4J_USER=neo4j
NEO4J_PASSWORD=your-secure-password
OPENAI_API_KEY=...  # or LLM_API_KEY — Graphiti needs an LLM for extraction
```

**Migration effort: Low-Medium.** Data model is essentially identical. Main work is swapping SDK calls.

---

### 2. Neo4j + Custom Extraction Pipeline

Use [Neo4j](https://neo4j.com/blog/developer/llm-knowledge-graph-builder-release/) directly with its LLM Knowledge Graph Builder for entity extraction.

**Pros:**
- Most mature graph database with the largest ecosystem
- Cypher query language is expressive and well-documented
- Community Edition is free (GPLv3) and fully self-hostable
- Neo4j's LLM Knowledge Graph Builder handles document → entity extraction
- Native vector index support (since Neo4j 5.11) for semantic search
- APOC plugin provides extensive utility functions

**Cons:**
- No built-in temporal model — you must implement `valid_at`/`invalid_at`/`expired_at` as edge properties and query them manually
- No built-in episode processing pipeline — you'd write your own ingestion + extraction logic
- No automatic conflict resolution — need custom logic to detect and resolve contradicting facts
- The Panorama tool's historical fact tracking requires custom Cypher queries filtering on temporal properties
- Semantic search requires setting up vector indexes and embedding generation separately

**What you'd build yourself:**
- Episode ingestion queue with processing status tracking
- LLM-based entity/relationship extraction (could reuse MiroFish's `OntologyGenerator` logic)
- Temporal metadata management on edges
- Hybrid search combining vector similarity + full-text + graph traversal
- Conflict detection and resolution

**Migration effort: High.** You gain full control but reimplement most of what Graphiti provides.

---

### 3. FalkorDB

[FalkorDB](https://www.falkordb.com) is an ultra-fast open-source graph database with native GraphRAG support.

**Pros:**
- Sub-50ms query latency for graph operations
- Built-in vector similarity search
- OpenCypher query compatibility (similar to Neo4j)
- Can be used as a Graphiti backend (best of both worlds)
- Redis-compatible protocol
- Low memory footprint

**Cons:**
- Smaller community and ecosystem than Neo4j
- No built-in temporal model unless using Graphiti on top
- No built-in LLM extraction pipeline
- Less documentation and tooling available

**Best used as:** A Graphiti backend instead of Neo4j, when query latency is critical (e.g., large-scale simulations with thousands of agents querying the graph).

**Docker setup:**

```yaml
services:
  falkordb:
    image: falkordb/falkordb:latest
    container_name: mirofish-falkordb
    ports:
      - "6379:6379"   # Redis-compatible port
    volumes:
      - falkordb_data:/data
    restart: unless-stopped
```

**Migration effort: Low (with Graphiti) / High (standalone).**

---

### 4. Mem0

[Mem0](https://mem0.ai) provides a dual vector + graph architecture designed for AI agent memory.

**Pros:**
- Open-source self-hosted option available
- Built-in memory extraction pipeline from conversations
- Good SDK integrations (CrewAI, LangGraph, Flowise)
- Scoped memories (per-user, per-session, per-agent)
- 91% latency reduction vs naive approaches (p95: 200ms)

**Cons:**
- Graph memory features are Pro/paid tier only — open-source version is vector-only
- Less control over ontology definition — it's a memory layer, not a configurable knowledge graph
- Doesn't support MiroFish's explicit ontology system (10 custom entity types with attributes and edge constraints)
- No temporal edge model (`valid_at`/`invalid_at`)
- Not designed for the "ingest documents → build graph → query" pattern MiroFish uses

**Best for:** Simpler agent memory use cases where you don't need explicit ontology control or temporal reasoning.

**Migration effort: High + feature loss.** Significant redesign of the graph interaction layer, and some features (Panorama historical search, ontology constraints) can't be replicated.

---

### 5. Cognee

[Cognee](https://github.com/topoteretes/cognee) builds knowledge graphs from documents using LLM extraction with Memgraph as the backend.

**Pros:**
- Automatic ontology generation from documents (similar to MiroFish's `OntologyGenerator`)
- Supports manual ontology definitions that merge with LLM-generated structure
- Uses Memgraph (open-source, in-memory graph database)
- Designed for the document → graph pipeline

**Cons:**
- No temporal model — no `valid_at`/`invalid_at` tracking
- Less mature than Graphiti or Neo4j
- Real-time memory updates during simulation would need custom implementation
- Smaller community, fewer production deployments
- Would require significant adaptation for the simulation memory streaming pattern

**Migration effort: Medium-High.** Document ingestion maps well, but simulation-time features need custom work.

---

## Comparison Matrix

| Feature | Graphiti + Neo4j | Neo4j Standalone | FalkorDB | Mem0 | Cognee |
|---------|:---:|:---:|:---:|:---:|:---:|
| Temporal edges (valid_at/invalid_at) | Yes | Manual | Manual | No | No |
| Auto entity extraction from text | Yes | With LLM KG Builder | No | Yes (vector) | Yes |
| Ontology/schema definition | Yes | Yes (constraints) | Yes | No | Yes |
| Semantic search | Hybrid (semantic+BM25+graph) | Vector index | Vector index | Vector | Vector |
| Incremental ingestion (no recompute) | Yes | Manual | Manual | Yes | No |
| Conflict resolution | Automatic | Manual | Manual | Partial | No |
| Self-hosted | Yes | Yes | Yes | Partial* | Yes |
| Query latency | ~300ms p95 | ~10-50ms | <50ms | ~200ms p95 | Varies |
| License | Apache 2.0 | GPLv3 (Community) | Apache 2.0 | Apache 2.0 | Apache 2.0 |
| MiroFish migration effort | **Low-Medium** | High | Low (w/ Graphiti) | High | Medium-High |

*Mem0 open-source is vector-only; graph features require Pro tier.

---

## Recommended Migration Path: Graphiti + Neo4j

### Phase 1: Infrastructure Setup

Add Neo4j to your Docker Compose and install Graphiti:

```bash
pip install graphiti-core
# or add to pyproject.toml:
# graphiti-core >= 0.5
```

### Phase 2: Replace Graph Builder

Adapt `backend/app/services/graph_builder.py`:

```python
# Before (Zep Cloud)
from zep_cloud.client import Zep
client = Zep(api_key=api_key)
client.graph.create(graph_id=graph_id, name=name)
client.graph.set_ontology(graph_ids=[graph_id], entities=..., edges=...)
client.graph.add_batch(graph_id=graph_id, episodes=[...])

# After (Graphiti)
from graphiti_core import Graphiti
from graphiti_core.nodes import EntityNode
from graphiti_core.edges import EntityEdge

graphiti = Graphiti(
    neo4j_uri="bolt://localhost:7687",
    neo4j_user="neo4j",
    neo4j_password=password,
)
await graphiti.build_indices_and_constraints()

# Add episodes (synchronous extraction, no polling needed)
for chunk in text_chunks:
    await graphiti.add_episode(
        name=f"chunk_{i}",
        episode_body=chunk,
        source_description="document_upload",
    )
```

### Phase 3: Replace Search and Retrieval

Adapt `backend/app/services/zep_tools.py`:

```python
# Before (Zep Cloud)
results = client.graph.search(
    graph_id=graph_id, query=query, limit=10,
    scope="edges", reranker="cross_encoder"
)

# After (Graphiti)
results = await graphiti.search(
    query=query,
    num_results=10,
)
# Returns edges with .fact, .source_node, .target_node, .valid_at, .invalid_at
```

### Phase 4: Replace Entity Reader

Adapt `backend/app/services/zep_entity_reader.py` to query Neo4j directly via Graphiti's node retrieval or Cypher queries for filtered entity listing.

### Phase 5: Replace Memory Updater

Adapt `backend/app/services/zep_graph_memory_updater.py`:

```python
# Before (Zep Cloud)
client.graph.add(graph_id=graph_id, type="text", data=combined_text)

# After (Graphiti)
await graphiti.add_episode(
    name=f"simulation_round_{round_num}",
    episode_body=combined_text,
    source_description="simulation_activity",
)
```

### Phase 6: Remove Zep Dependencies

```bash
# Remove from pyproject.toml
# zep-cloud == 3.13.0

# Remove from .env
# ZEP_API_KEY=...

# Delete utility file
# backend/app/utils/zep_paging.py (pagination handled by Graphiti/Neo4j)
```

---

## References

- [Graphiti on GitHub](https://github.com/getzep/graphiti)
- [Graphiti Documentation](https://help.getzep.com/graphiti/graphiti/overview)
- [Zep Open-Source Strategy Announcement](https://blog.getzep.com/announcing-a-new-direction-for-zeps-open-source-strategy/)
- [Neo4j LLM Knowledge Graph Builder](https://neo4j.com/blog/developer/llm-knowledge-graph-builder-release/)
- [FalkorDB](https://www.falkordb.com)
- [Cognee + Memgraph](https://memgraph.com/blog/from-rag-to-graphs-cognee-ai-memory)
- [Mem0 Graph Memory](https://mem0.ai/blog/graph-memory-solutions-ai-agents)
- [AI Agent Memory Systems Comparison 2026](https://dev.to/anajuliabit/mem0-vs-zep-vs-langmem-vs-memoclaw-ai-agent-memory-comparison-2026-1l1k)
- [Best AI Agent Memory Systems 2026](https://vectorize.io/articles/best-ai-agent-memory-systems)
