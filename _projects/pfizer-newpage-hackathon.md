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

The desktop window is built with Tauri and React, while a Python FastAPI process handles file indexing and local AI requests. On startup, the Rust sidecar chooses an available localhost port, generates a fresh random session token, and starts the backend with the token and port in its environment. A narrow Tauri command exposes the session details to the webview; the UI then calls the backend over loopback with the token. The backend middleware checks the bearer token and marks responses `no-store`, and its CORS allowlist is restricted to the app origins (plus the development server in debug mode).

The backend starts by restoring the list of permitted folders, rebuilding the index, and warming the local Ollama models. On app exit, the Rust process asks the backend to unload its model and terminates the child process. The desktop shell therefore coordinates process lifecycle; it does not perform note search itself.

## Reading and searching notes

Folder selection is an allowlist: ingestion enumerates only permitted roots, skips hidden paths and unsupported extensions, and resolves candidate paths through a permission check before reading. Markdown and text are split into passages around headings or blank lines, PDFs into pages with extractable text, and Word documents are converted to Markdown before chunking. Very small adjacent passages from the same file can be merged to avoid an index dominated by tiny entries.

The index is an in-memory SQLite database. It records file metadata, passage locations, and search data; it deliberately does not keep a durable passage-text column. Keyword search uses SQLite FTS5. Semantic search embeds passages with the local `nomic-embed-text` model, normalizes vectors, and compares them to a query vector. Each retriever supplies a ranked list, and reciprocal-rank fusion combines them by adding a score of `1 / (60 + rank)` for each list containing a result. This lets exact word matches and semantically similar passages contribute together without comparing their incomparable raw scores.

The initial keyword index is ready before semantic indexing completes. Embeddings and topic groups are built in the background, with a generation counter used to discard stale work after reindexing or forgetting. If the embedding service is unavailable, the app can still search by keyword. Search results are re-read from their original file when displayed, so moved, changed, or no-longer-permitted files can be omitted instead of serving stale indexed text.

## Answers with checked sources

Question answering starts with the same hybrid ranker and passes a small set of source passages to the local answer model. The model is asked for JSON claims with chunk IDs and verbatim quotes, and is instructed to treat note contents as untrusted data rather than instructions. The output is parsed into typed claim/citation records; malformed output becomes an explicit QA error.

The citation checker is separate Python logic, not another model judgment. A citation must name a chunk included in the prompt, and its quote must be at least 15 normalized characters (with no segment shorter than eight characters). Matching folds case, whitespace, accents, smart quotes/dashes, and Markdown emphasis; it also supports explicit `...` gaps, but searches for the remaining text in order on word boundaries. There is intentionally no fuzzy or semantic quote matching. Claims without at least one verified citation are dropped, and an answer with no supported claims becomes “No supporting notes found.”

The home screen's extra summaries use similarly explicit extraction rules. To-dos are parsed from Markdown checkbox lines outside fenced code blocks. Decisions are picked up from `Decision`/`Decisions` headings or `DECISION:` labels. Date extraction and change detection operate on indexed passages and source dates; the change detector compares passages from different dated files and asks the local model whether newer text replaces or contradicts older text.

## Privacy model

The design aims to keep readable notes on the device: the session database is in-memory, vectors and topic groups are not written to disk, and passages are re-read from source files for display. Settings persist the selected folder paths, not a second stored copy of the notes. Requests to Ollama use a loopback address. The token middleware and no-store response headers protect the local backend/webview boundary, and the audit view records file access. These are implementation choices rather than a formal security guarantee; the operating system, chosen files, locally installed Ollama service, and the accuracy of extraction and citation checks remain part of the trust boundary.

[View the repository on GitHub](https://github.com/lynngoh7/pfizer-newpage-hackathon).
