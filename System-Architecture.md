# System architecture

This page captures the proposed end-to-end architecture for our RFP sourcing and matching platform: ingestion (API and scrapers), classification, document extraction, normalization, storage with vectors and RAG, LLM features, and the Next.js interface.

## End-to-end architecture

```mermaid
flowchart TB
  subgraph dataSources [External sources]
    SAMgov["SAM.gov API"]
    CalE["Cal eProcure"]
    PB["PlanetBids"]
    OtherSites["Other state or local portals"]
  end

  subgraph ingestion [Ingestion layer]
    SAMgov --> Normalizer
    CalE --> LocalScrapers
    PB --> LocalScrapers
    OtherSites --> LocalScrapers
    LocalScrapers["Web scrapers for non-API sources"] --> Classifier
    Classifier["Classifier: IT / cyber / tech opportunities"]
    Classifier -->|"drops non-target"| Discard["Ignored non-matches"]
    Classifier --> Normalizer
  end

  subgraph docPipeline [Document and text extraction]
    Normalizer["Normalize and standardize before DB"]
    PDFs["RFP PDFs and attachments"]
    PDFs --> OCR["PDF OCR and parsing"]
    OCR --> OCRTools["Dolphin / LLMWhisperer / Docling / Textract / unstructured.io"]
    OCRTools --> Chunker["Chunk text for vectors"]
    Normalizer --> Postgres
    Chunker --> Postgres
    Chunker --> VectorDB["Vector DB: Pinecone or Weaviate"]
  end

  subgraph storage [Storage and RAG]
    Postgres[("PostgreSQL on AWS / Azure / GCC / Supabase")]
    Postgres --> RAG["RAG over hosted PG vector or external vector store"]
    VectorDB --> RAG
    Postgres --> ContractorTable["Contractor profile and past performance"]
    Postgres --> RFPTable["RFP metadata and chunks ref"]
    Postgres --> ScoreCache["Score table: cache ~100 most recent scores"]
  end

  subgraph intelligence [LLM layer]
    RAG --> LLM["LLM model TBD"]
    LLM --> Summaries["Summaries"]
    LLM --> PromptLab["Prompt testing and best prompts"]
    LLM --> Amendments["Update and amendment detection"]
    Summaries --> NextApp
    Amendments --> Postgres
  end

  subgraph ui [Next.js front end]
    NextApp["Next.js app"]
    NextApp --> Sidebar["Left: scrollable RFP cards"]
    NextApp --> Detail["Right: RFP detail pane"]
    NextApp --> Profile["Top right: profile"]
    Sidebar --> Filters["Sort and filter: geo, tags, due date, amount"]
    Detail --> Actions["Save RFP / generate summary / stretch example proposal"]
    Profile --> Saved["Saved RFPs and contractor goals"]
    Profile --> StretchIngest["Stretch: LinkedIn or company site ingestion"]
    StretchIngest --> ContractorTable
  end
```

**Flow in words:** external sources → API or scrapers → classifier (drop non-target) → **examine real data**, then normalize (e.g. map “Dept. of Technology”, “CA DoT”, “California Department of Technology” to one canonical full name) → OCR and chunking → PostgreSQL plus vector store → RAG → LLM for summaries, prompt tuning, and amendment detection → Next.js UI.

## Core data model (conceptual)

```mermaid
erDiagram
  CONTRACTOR ||--o{ SAVED_PROJECT : saves
  CONTRACTOR ||--o{ PAST_PERFORMANCE : has
  RFP ||--o{ SAVED_PROJECT : referenced_by
  RFP ||--o{ RFP_CHUNK : contains
  RFP ||--o{ SCORE_CACHE : scored
  CONTRACTOR ||--o{ SCORE_CACHE : receives

  CONTRACTOR {
    uuid id PK
    text industries
    text sub_industries
    text goals
    text preferences
    text profile_source_note
  }

  RFP {
    uuid id PK
    text title
    text location
    date due_date
    text brief_description
    text tags
    text department_canonical
    text external_id
    text contact_info
    numeric contract_amount
  }

  RFP_CHUNK {
    uuid id PK
    uuid rfp_id FK
    int chunk_index
    text content
    vector embedding_ref
  }

  PAST_PERFORMANCE {
    uuid id PK
    uuid contractor_id FK
    text narrative
    text structured_fields
  }

  SAVED_PROJECT {
    uuid id PK
    uuid contractor_id FK
    uuid rfp_id FK
    timestamp saved_at
  }

  SCORE_CACHE {
    uuid id PK
    uuid contractor_id FK
    uuid rfp_id FK
    float score
    timestamp computed_at
  }
```

`embedding_ref` can point at pgvector rows, Pinecone/Weaviate IDs, or another pointer, depending on whether embeddings live in Postgres or an external vector service.

## Amendment and summary flow (sequence)

```mermaid
sequenceDiagram
  participant Ingest as Ingestion
  participant DB as PostgreSQL
  participant Vec as VectorStore
  participant LLM as LLM
  participant UI as Next.js

  Ingest->>DB: Upsert RFP and normalized fields
  Ingest->>LLM: Compare snapshot to prior version
  LLM->>DB: Flag amendments or updates
  DB->>Vec: Re-chunk or re-embed changed sections
  UI->>DB: Load RFP list with filters
  UI->>LLM: Generate summary on demand via RAG
  LLM->>UI: Summary and optional proposal draft stretch
```

## Design notes

- **Classifier** runs after fetch and before heavy OCR and database writes, to avoid storing irrelevant opportunities.
- **Normalization** is gated on profiling real field values first, then dictionaries and rules for agencies and departments; prefer full titles and canonical names over abbreviations.
- **RAG** may be all-in-Postgres (Supabase or pgvector) or Postgres for metadata plus Pinecone/Weaviate for chunks; the architecture diagram shows both vector paths into RAG.
- **Score cache** (~100 most recent scores) supports fast refresh of the recommended sidebar.
- **UI:** left sidebar (cards, sort/filter by geography, classifier tags, due date, contract amount), right detail (save, summary, stretch example proposal), profile (saved RFPs, industries, sub-industries, past experience, goals; stretch ingestion from company site or LinkedIn).
