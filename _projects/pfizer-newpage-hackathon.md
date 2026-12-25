---
layout: page
title: Pfizer NewPage Hackathon
description: Haystack is a local-first desktop notes assistant that finds notes by meaning and answers with cited sources.
importance: 4
category: Hackathon
img: assets/img/projects/haystack.png
img_alt: Haystack desktop app home screen.
github: https://github.com/lynngoh7/pfizer-newpage-hackathon
---

Haystack is a local-first desktop assistant for finding information in personal notes. It combines keyword search with semantic search, answers questions from retrieved passages with verifiable citations, and brings decisions, tasks, dates, and changed information into one interface.

{% include figure.liquid loading="eager" path=page.img alt=page.img_alt class="img-fluid rounded z-depth-1" %}

## Application architecture

The desktop window is built with Tauri and React. A Rust sidecar launcher starts the Python FastAPI backend on an available localhost port, creates a fresh session token, and gives the webview the connection details. The backend requires that token on requests and binds to the local machine; it uses local Ollama models for language-model and embedding work.

## Reading and searching notes

When a user grants access to folders, the ingestion code reads supported Markdown, text, PDF, and Word files. It splits notes into passages—using headings or blank lines for text formats and pages for PDFs—and merges small adjacent passages. The search index holds file paths and passage positions rather than a durable copy of note text; when a result is opened, the app rereads the passage from its source file.

Search combines two rankings. SQLite FTS5 supplies keyword matches, while `nomic-embed-text` creates vectors for semantic matches. The results are merged with reciprocal-rank fusion, so a passage can rank well by exact terms, meaning, or both. Embeddings also group related passages into topics.

## Answers with checked sources

For a question, the backend retrieves relevant passages and asks the local answer model for structured claims, each with a source passage ID and an exact quotation. The citation checker then verifies the quote against the passage that was supplied to the model. It tolerates formatting differences such as case and whitespace, but does not accept paraphrases as proof; unsupported claims are removed, and if none remain the app reports that the notes do not support an answer.

Other views extract Markdown checkboxes as tasks and recognize explicitly labelled or headed decision sections. The change finder compares passages from dated files and uses the local model to flag possible replacements or contradictions. These features are designed to help navigate the user's notes, not to treat an unverified model response as authoritative.

## Privacy model

The note index, embeddings, and topic groups are kept in memory. The folder list and preferences are saved, but readable note text is reread from the selected files when needed rather than stored as an app-owned copy. The app's privacy controls and audit view show file access and stored settings; the local-only design depends on the local Ollama service being used for inference.

[View the repository on GitHub](https://github.com/lynngoh7/pfizer-newpage-hackathon).
