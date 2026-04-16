# Burton Pipeline (Monorepo)

Burton Pipeline is an automated **content-to-commerce engine** orchestrated by **n8n**:

**Public domain text** → LLM creative planning → **voice + images** → **assembled video (Reels) + PDFs + POD pages** → published URLs + unit economics tracked in **PostgreSQL**.

## Repository layout

```
services/
  api-gateway/         # FastAPI entrypoints for n8n webhooks + status/admin APIs
  script-engine/       # text chunking + creative plan + voiceover + visual prompt JSON
  media-synthesizer/   # ElevenLabs + image providers; normalizes outputs as assets
  video-assembler/     # ffmpeg/Shotstack assembly into mp4 + captions
  shared/              # shared python package: types, storage adapters, cost helpers
workflows/
  n8n/                 # exported n8n JSON workflows (versioned)
  docs/                # n8n setup notes + credentials conventions
db/
  migrations/          # Alembic migrations
  models/              # SQLAlchemy models
  seed/                # optional seed scripts
infrastructure/
  docker/              # local dev stack (postgres + n8n + optional object storage)
  terraform/           # cloud infra (S3/IAM/compute placeholders)
docs/
  architecture/        # diagrams + ADRs + contracts
```

## System architecture

### High-level flow

```mermaid
flowchart LR
  n8n[n8n_Workflow] -->|Webhook_jobRequest| api[apiGateway]
  api -->|Create_job| db[(Postgres)]
  api -->|Dispatch_task| se[scriptEngine]
  se -->|ScriptJSON| db
  se --> ms[mediaSynthesizer]
  ms -->|Assets_audio_images| st[ObjectStorage]
  ms --> va[videoAssembler]
  va -->|MP4_captions| st
  va -->|Update_job_costs_metadata| db
  n8n -->|Poll_or_Callback| api
  api -->|JobStatus_and_URLs| n8n
```

### Service responsibilities
- **`services/api-gateway/`**: Webhook intake, job creation, auth/rate limiting, status queries, and (later) queue dispatch.
  - Owns the public contract used by n8n.
- **`services/script-engine/`**: Takes source text and outputs a deterministic **script plan** (JSON) including chunk boundaries, narration segments, shot list, visual prompts, caption plan, and timing hints.
- **`services/media-synthesizer/`**: Generates media assets (audio + images) via an LLM (OpenAI/Anthropic), ElevenLabs for voice, and an image provider (Flux/Midjourney API). Uploads outputs to object storage and records asset metadata.
- **`services/video-assembler/`**: Combines assets into final deliverables via FFmpeg (default) or a Shotstack adapter (optional), outputting `.mp4` + caption sidecars.
- **`services/shared/`**: Shared types/schemas, storage interface (S3 or Supabase Storage), cost ledger helpers, provider clients.

## n8n integration (contract + conventions)

### Workflow export structure
- Export each workflow as JSON into `workflows/n8n/`.
- Naming convention: `burton_pipeline_v1_webhook_to_reel.json`.
- Keep `workflows/docs/` updated with:
  - required n8n credentials (OpenAI/Anthropic, ElevenLabs, storage)
  - webhook URLs per environment (local/staging/prod)
  - expected request/response payloads

### Recommended orchestration pattern (Webhook → Generate → Assemble → Post)
1. **Webhook** node receives a `jobRequest` payload.
2. n8n calls **`api-gateway`** to create a `Job` (idempotency key supported).
3. n8n calls **`script-engine`** to produce the Script JSON.
4. n8n calls **`media-synthesizer`** to generate voice + images.
5. n8n calls **`video-assembler`** to render the reel.
6. n8n polls `api-gateway` (or receives a callback) for completion and final URLs.

### Job request (example shape)
This is a suggested contract for the initial webhook.

```json
{
  "idempotencyKey": "source:book:chapter-12:scene-03",
  "source": {
    "type": "public_domain_text",
    "title": "Example Book",
    "author": "Unknown",
    "url": "https://example.org/book",
    "text": "..."
  },
  "targets": {
    "reel": true,
    "pdf": false,
    "pod": false
  },
  "brand": {
    "voice": "elevenlabs_voice_id",
    "style": "cinematic, high contrast, 35mm grain"
  }
}
```

## Local development (recommended)
This repo is scaffolded to run locally with Docker Compose for core dependencies (Postgres + n8n). The intended local stack will live in `infrastructure/docker/`.

Typical approach:
- Run dependencies via Compose (Postgres + n8n).
- Run services (`api-gateway`, `script-engine`, etc.) on your host for faster iteration.

## Deployment strategy (recommended)
- **Compute**: container-first deployment for CPU-heavy steps (FFmpeg assembly), e.g. ECS/Fargate or Kubernetes.
- **Storage**: S3 (preferred) or Supabase Storage via a shared storage interface.
- **Reliability**:
  - Idempotency keys for webhook requests
  - Retries with backoff for provider calls
  - Deterministic job IDs + step-level state transitions
- **Observability**:
  - Persist provider request IDs, timings, and cost line-items per step into Postgres
  - Emit structured logs per job/step for tracing

## Next steps (not in this iteration)
- Implement DB schema (`Job`, `ContentUnit`, `GenerationStep`, `Asset`, `CostLedger`) + Alembic migrations.
- Add Docker Compose (`infrastructure/docker/docker-compose.yml`).
- Add initial FastAPI service scaffolds and health endpoints.
