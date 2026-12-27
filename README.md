# hAIbeas — Legal Information Platform Architecture Brief

> A Guyana-focused legal-information product designed to help people find relevant legislation and understand when professional legal help is needed.

## Status

**Working web/PWA product and evolving prototype.** hAIbeas provides legal information, not legal advice, and is not a substitute for a qualified attorney.

## The problem

General-purpose AI tools often answer legal questions using the wrong jurisdiction or without reliable grounding. Guyanese legislation can also be difficult for non-specialists to discover and interpret.

## Product approach

hAIbeas combines a curated Guyanese legal corpus with retrieval-grounded assistance:

- Search and browse legislation.
- Ask questions in plain language.
- Retrieve relevant source material before generating an explanation.
- Show uncertainty and encourage professional review when the available material is insufficient.
- Support accessible, mobile-first interaction.

## High-level architecture

```mermaid
flowchart LR
    A[User question] --> B[Query understanding]
    B --> C[Legal corpus retrieval]
    C --> D{Relevant sources found?}
    D -->|Yes| E[Grounded explanation]
    D -->|No or uncertain| F[Transparent limitation]
    E --> G[Source references]
    F --> H[Professional-help guidance]
```

## My role

I led product definition, corpus preparation, retrieval workflow design, application development, quality checks, and the boundary between useful explanation and unsafe legal certainty.

## Key decisions and trade-offs

### Retrieval before generation

The system is designed to retrieve Guyanese source material before producing an answer. This improves jurisdictional relevance but does not eliminate the need for legal review.

### Make uncertainty visible

When sources are weak or absent, the product should say so. A refusal or qualified answer is more useful than a confident response grounded in the wrong law.

### Keep sources inspectable

Legal-information tools earn trust by letting users trace an explanation back to source material, not by asking them to trust the model.

### Treat corpus quality as product infrastructure

Document completeness, extraction quality, metadata, and updates matter as much as the chat interface. Corpus maintenance is therefore a first-class workflow.

## What failed and what changed

- Some source documents required re-extraction after completeness checks exposed truncation.
- Broad conversational answers were narrowed toward source-grounded explanations.
- Legal-safety language was made part of the experience rather than hidden in a footer.

## Outcomes

- A functioning Guyana-focused legal discovery and question-answering experience.
- A reusable ingestion and quality-control approach for a growing legal corpus.
- Clear escalation boundaries for questions that require professional legal advice.

## Technology categories

React/TypeScript, progressive web application patterns, managed PostgreSQL services, document extraction, semantic retrieval, and AI-assisted explanation.

## What this brief intentionally omits

This repository contains no source code, credentials, private user data, endpoints, database schema, model routing, internal prompts, corpus storage paths, or deployment details.

## About

Designed and built by **Jamal Gilbert** through **Schejoule**.

[Portfolio](https://jamal-gilbert-portfolio.lovable.app) · [LinkedIn](https://linkedin.com/in/jamalgilbertgy) · [jgilbert@schejoule.com](mailto:jgilbert@schejoule.com)
