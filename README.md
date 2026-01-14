# NewsOps

Daily AI newsletter aggregator and summary dashboard with optional Q&A over embedded briefings.

## Problem
AI news is scattered across newsletters and feeds. The signal is valuable, but reading and synthesizing multiple sources every day is time‑consuming and repetitive.

## Solution
NewsOps automates ingestion of newsletters, summarizes the day’s key updates, and supports a chat layer over embedded briefings so you can quickly ask follow‑up questions.

## Tech Stack
- n8n
- OpenAI
- Postgres
- S3/MinIO

## Phases
**Phase 1**
- Trigger ingest from sources like TLDR and AlphaSignal
- Normalize content and summarize daily updates

**Phase 2**
- Embed daily digests
- Offer a chat layer for follow‑up questions and source drill‑downs

## Status
In progress.
