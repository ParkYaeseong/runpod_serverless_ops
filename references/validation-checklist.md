# Validation checklist

## Minimal test
- Send a small, known-good payload
- Confirm handler returns `status: ok`
- Validate output artifacts

## Operational checks
- Cold start time acceptable
- PV cache reuse confirmed between jobs
- Execution timeout not exceeded
- GPU memory not exhausted

## Logging
- Ensure handler logs enough context for debugging
- Truncate large logs or store artifacts elsewhere

## Failure handling
- Pull RunPod status payload for the job and capture `output`, `error`, and `message` fields
- If available, open the job's runtime logs in RunPod UI
- Map error to handler/Docker change, rebuild image, redeploy endpoint, and re-run the minimal test
