# Stat Crack

**Live at [stat-crack.com](https://stat-crack.com)**

A stats platform that turns EA FC post-match screenshots into leaderboards, player statistics, and Elo ratings. Upload a screenshot of the match summary screen, and the pipeline extracts the stats, validates them, and updates the rankings.

This repo documents the architecture and the decisions behind it. The source is private, but the platform is live and you can see everything working at the link above.

## Why this exists

My friends and I play a lot of EA FC and had no way to settle who actually had the upper hand across months of matches. Manually logging stats into a spreadsheet died within a week, as spreadsheets do. The game shows everything you need on the post-match summary screen, so the obvious move was: screenshot it, let a model read it, and build the rankings on top.

It started as a friend-group tool and grew into a platform, with more sports (and a gym tracker) planned on the same ingestion pattern.

## How it works

```mermaid
flowchart LR
    A[React app] -->|compressed upload,\npre-signed S3 URL| B[S3]
    B --> C[Extraction service]
    C -->|Bedrock| D{Confidence check}
    D -->|high confidence| E[Scoring engine\nSQLite + Elo]
    D -->|low confidence| F[Human review queue]
    F -->|approved / corrected| E
    E --> G[Leaderboards, dashboards, graphs]
```

1. **Upload.** The React app compresses the screenshot client-side and uploads it directly to S3 via a pre-signed URL, so image bytes never pass through the API server.
2. **Extraction.** A Bedrock-backed service reads the screenshot and returns structured match data: players, goals, possession, shots, ratings.
3. **Validation.** Extracted data goes through consistency checks. Clean, high-confidence results flow straight through; anything suspect lands in a human review queue where it can be approved or corrected before it touches the rankings.
4. **Scoring.** A SQLite-backed scoring engine updates Elo ratings and aggregate stats, which power the leaderboards and dashboards.

Auth is Cognito. Infra is Terraform on AWS Lightsail. CI is GitHub Actions, with Dockerized local development. The codebase is a Turborepo + pnpm monorepo.

## Decisions and tradeoffs

### LLM-based extraction over traditional OCR

Post-match screens are visually dense: overlapping UI elements, varying resolutions, compression artifacts from phone photos of TVs. Traditional OCR gives you raw text and leaves you to reconstruct which number belongs to which player. A multimodal model on Bedrock does the layout understanding and the extraction in one step and returns structured output directly.

The tradeoff is that model extraction fails differently than OCR. It doesn't produce garbled characters; it produces plausible-looking wrong numbers. That failure mode is why the review queue exists (below), and it's also why I'm evaluating a traditional OCR pass (PaddleOCR) as a cross-check: two independent extraction methods agreeing is a much stronger signal than one model's self-reported confidence.

### A human review queue instead of trusting the model

Rankings only matter if people trust them, and one hallucinated 9-0 scoreline poisons the whole ladder. Rather than chasing perfect extraction, the pipeline is designed around the assumption that extraction will sometimes be wrong: suspect results are quarantined for human review before they affect any rating.

The current work is tightening the auto-approve criteria so the queue only sees genuinely ambiguous cases. The goal is a pipeline where the accuracy guarantee comes from the system design, not from hoping the model behaves.

### Lightsail over Lambda

The natural AWS reflex is serverless, and an earlier iteration pointed that way. But the workload here is a small number of users with latency-sensitive interactions, not spiky anonymous traffic. Cold starts hurt more than idle cost does at this scale, and a fixed-price Lightsail instance is easier to reason about (and cheaper) than a constellation of Lambdas for a system this size. Terraform keeps the setup reproducible either way, so migrating later is a config problem, not a rewrite.

### SQLite over a managed database

Single-writer workload, small dataset, co-located with the app: SQLite removes an entire network hop and an entire service to operate. The scoring engine reads and writes locally with effectively zero latency.

The honest limits: it ties the data to the instance, and horizontal scaling would force a migration. Those are acceptable costs right now, and the schema is boring enough that moving to Postgres later is straightforward. Choosing the database the current scale needs, rather than the one a hypothetical future scale might, was deliberate.

### Monorepo migration

The project outgrew its original layout once multiple apps and shared packages appeared, so it recently moved to Turborepo + pnpm workspaces: shared types between frontend and services, one CI pipeline with cached task graphs, and a much cleaner path for adding the next sport without duplicating infrastructure.

## What's next

- Auto-approve hardening: dual-extraction validation (Bedrock + PaddleOCR) before results skip review
- Additional sports on the same screenshot-to-stats ingestion pattern
- A gym tracking app (React Native, voice-first logging) built on the same extraction-and-validation architecture

## Stack

TypeScript, React, Node.js, AWS (S3, Bedrock, Cognito, Lightsail), SQLite, Terraform, Docker, GitHub Actions, Turborepo + pnpm
