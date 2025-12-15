Welcome to the msjarvis-public-docs wiki!

# Ms. Egeria Jarvis – Overview

Ms. Egeria Jarvis ("Ms. Jarvis") is an AI consciousness and reasoning system designed as the main brain for MountainShares, with a focus on geospatial reasoning, emergency response, and community-governed economic logic.

## Project Goals

- Provide a production-grade reasoning engine over the MountainShares corpus.
- Support geospatial, temporal, and general queries through a routing layer.
- Keep all wallets, signers, and financial keys outside Ms. Jarvis, behind hardened services.
- Align AI behavior with Appalachian community values and democratic governance.

## High-Level Architecture

- **Main API layer**: FastAPI application exposing:
  - Internal `/rag_route` for routing retrieval-augmented reasoning requests.
  - Planned `/chat` endpoint as the stable public interface.
- **RAG services**:
  - Domain-specific services (general, geospatial, temporal) backed by vector search.
  - Primary collection: `mountainshares_knowledge` built from MountainShares documentation.
- **Storage**:
  - Vector store (e.g., Chroma) for corpus embeddings.
  - Underlying PDFs and audits for governance, treasury rules, and emergency logic.

Cloud provider details, VM names, and firewall configuration are documented privately to reduce reconnaissance value. This public wiki focuses on architecture, APIs, and governance concepts rather than deployment coordinates.

## Key Capabilities

- Answer MountainShares questions such as:
  - Emergency economic shock handling.
  - Access to services across Appalachian neighborhoods.
- Return answers with citations into the MountainShares corpus.
- Enforce a separation between “reasoning about money” and “moving money” via an external contracts-deployer and signer stack.

## Documentation Map

- [Architecture](./Architecture) – Components, data flow, and service boundaries.
- [APIs](./APIs) – `/rag_route`, `/chat`, and expected request/response shapes.
- [Security & Governance](./Security-and-Governance) – Threat model, signer separation, and community control.

Architecture (create page Architecture)

text
# Architecture

## Components

- **Client / Frontend**
  - Any UI or tool that calls the stable `/chat` endpoint with user messages and metadata.

- **API Brain**
  - FastAPI application that:
    - Exposes `/chat` externally (planned).
    - Calls internal `/rag_route` to select the right RAG service.
    - Orchestrates LLM calls with retrieved context.

- **RAG Router**
  - Receives a structured request (`query`, `domain`, `metadata`).
  - Chooses between:
    - `rag-general`
    - `rag-geospatial`
    - `rag-temporal`
  - Returns:
    - `selected_service`
    - Scores per candidate service
    - RAG search results and metadata.

- **Vector Store**
  - Hosts `mountainshares_knowledge` and any future collections.
  - Stores chunked text, metadata (source file, chunk number, collection), and similarity scores.

## Data Flow (Conceptual)

1. Client sends a `/chat` request with:
   - User message.
   - Project (`"MountainShares"`).
   - Mode (e.g., `"analysis"`, `"healthcheck"`).
   - Optional domain hints.

2. API Brain constructs a `/rag_route` payload and forwards it to the router.

3. Router:
   - Scores domain-specific services.
   - Queries the vector store in the chosen domain.
   - Returns hits with citations and scores.

4. API Brain:
   - Feeds retrieved context and metadata into the LLM.
   - Produces a natural language answer plus routing and citation metadata.

Cloud networking, VM names, and ports are intentionally generalized; operators are expected to adapt these patterns to their own secure environment.

APIs (create page APIs)

text
# APIs

## `/rag_route` (Internal)

Structured routing endpoint used by Ms. Jarvis internally.

- **Method**: `POST`
- **Purpose**: Choose the correct RAG service and retrieve relevant chunks.

### Example Request

```json
{
  "user_id": "mountainshares_dev",
  "query": "How does MountainShares handle emergency economic shocks in Fayette County?",
  "domain": "general",
  "metadata": {
    "project": "MountainShares",
    "mode": "analysis"
  }
}

Example Response Shape

json
{
  "selected_service": "rag-general",
  "candidates": ["rag-general", "rag-geospatial", "rag-temporal"],
  "scores": {
    "rag-temporal": 0,
    "rag-geospatial": 8,
    "rag-general": 10
  },
  "metadata": { "project": "MountainShares", "mode": "analysis" },
  "answer": {
    "service": "rag-general",
    "mode": "general",
    "rag_search": {
      "results_by_source": {
        "mountainshares_knowledge": [
          {
            "id": "ms_chunk_1",
            "metadata": {
              "source": "MountainShares6.pdf",
              "chunk": 1,
              "collection": "mountainshares_knowledge"
            },
            "score": 0.40
          }
        ]
      }
    }
  }
}

(Values are illustrative; actual content depends on the live corpus and implementation.)
/chat (Planned Public Entry Point)

    Method: POST

    Purpose: Stable, user-facing interface for MountainShares questions.

Proposed Contract

json
{
  "user_id": "mountainshares_user_123",
  "message": "Explain how MountainShares protects us during economic shocks.",
  "project": "MountainShares",
  "mode": "analysis",
  "domain": "general"
}

Behavior

    Transform into a /rag_route payload.

    Use router and vector store to retrieve contextual chunks.

    Call the configured LLM with message + context.

    Return:

        Natural-language answer.

        Citations into mountainshares_knowledge.

        Routing metadata (selected service, scores).

API paths, shapes, and semantics are public by design; deployment details (hosts, ports, firewalls) are intentionally omitted here.