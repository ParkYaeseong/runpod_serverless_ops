---
name: runpod-serverless-ops
description: General RunPod Serverless setup and operations skill for any model/handler. Use when you need step-by-step guidance to build/push Docker images, configure endpoints, choose GPUs, set timeouts, attach persistent volumes for cache/model DBs, define handler input/output contracts, and validate runs.
---

# RunPod Serverless Ops

## Use this skill to
- Create or update RunPod Serverless endpoints for any model.
- Standardize Docker build/push, endpoint config, PV caching, and validation steps.
- Produce repeatable prompts/runbooks without rewriting every time.

## Workflow (do in order)
1) Identify scope: model name, typical input size, expected runtime, GPU needs, and whether model/data should be cached.
2) Confirm repository location for Dockerfile + handler.py (reuse if present).
3) Configure persistent volume (PV) for caches/checkpoints/DBs if needed (see references).
4) Build and push Docker image (see references).
5) Create/Update RunPod Serverless endpoint with:
   - GPU type
   - execution timeout
   - idle timeout
   - env vars for cache paths and credentials
6) Provide a minimal validation payload and expected output contract (see references).
7) If checkpoints are missing, either pre-install on PV or enable handler auto-install (see references).
8) If validation fails, pull error logs/status payloads, diagnose, patch handler/Docker, rebuild, and retest (see validation checklist).
9) Capture operational cautions (cold-start, cache warm-up, DB download time).

## Handler guidance (generic)
- Accept JSON input via `event.input`.
- Validate required fields and return structured errors.
- Return a compact output payload (no huge blobs unless necessary).
- Write intermediate files under a PV-backed temp dir when available.

## Git hygiene
- If serverless folders are intentionally gitignored, do not commit unless explicitly requested.

## References
- `references/endpoint-setup.md` for PV sizing, GPU/timeout guidance, and env var patterns.
- `references/payload-contract.md` for a generic input/output contract template.
- `references/validation-checklist.md` for test payloads and rollout checks.
