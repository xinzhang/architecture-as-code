# RAG Architecture Design

> **Owner:** AI Architect · **Reviewer:** AI Tech Lead · **Status:** Draft · **Last updated:** YYYY-MM-DD

How enterprise content is ingested, indexed and retrieved to ground model answers.

## Data Sources

- Systems, formats, volume, refresh frequency, access controls.

## Ingestion & Chunking

- Parsing, chunk size/overlap, metadata.

## Embedding

- Model choice and dimensions.

## Retrieval

- Hybrid search, filters, top-k, reranking; store per [ADR-003](../03-decisions/ADR-003-vector-database.md).

## Permissions

- Document-level security trimming.
