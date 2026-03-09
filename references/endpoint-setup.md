# Endpoint setup (generic RunPod Serverless)

## Persistent Volume (PV)
- Use PV when models/checkpoints/DBs are large or reused.
- Start with 100GB for a single model family; 200GB+ if multiple models/DBs.
- PV is mounted at `/runpod-volume` (or `$RUNPOD_VOLUME_PATH`).
- Set cache/checkpoint paths under PV, e.g.:
  - `/runpod-volume/<model>/checkpoints`
  - `/runpod-volume/<model>/cache`
- Prefer pre-installing checkpoints once on the PV (via a pod or setup job).
- Optional: allow the handler to auto-install on first run if supported.

## Docker image build/push
```bash
cd <serverless-folder>
docker build -t <your-registry>/<image>:latest .
docker push <your-registry>/<image>:latest
```

## Endpoint settings
- **GPU**: choose based on VRAM needs of the model and batch size.
- **Execution timeout**: set high enough for worst-case jobs (2-4h is common for heavy models).
- **Idle timeout**: keep low for batch workloads to reduce cost.
- **Env vars**: include cache paths, credentials, and model flags.
  - If auto-install is supported, add `AUTO_INSTALL_CHECKPOINTS=1` or model-specific flag.

## Common environment variables
- `RUNPOD_VOLUME_PATH=/runpod-volume`
- `MODEL_CHECKPOINT_DIR=/runpod-volume/<model>/checkpoints`
- `MODEL_CACHE_DIR=/runpod-volume/<model>/cache`
- Any API keys required by the handler

## Validation checklist
- PV visible at `/runpod-volume` and writable
- Checkpoints present and readable
- Endpoint returns expected output for a minimal payload
