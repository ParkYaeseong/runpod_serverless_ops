# Generic payload contract template

## Input (event.input)

```json
{
  "task": "<string>",
  "inputs": {"...": "..."},
  "files": {"input.dat": "<content or base64>"},
  "args": "--extra --flags",
  "env": {"KEY": "VALUE"}
}
```

## Output (example)

```json
{
  "status": "ok",
  "result": {
    "artifact": "<small text or base64>"
  },
  "metrics": {"runtime_s": 123}
}
```

## Handler expectations
- Validate required fields and return useful error messages.
- Keep output payloads small; store large artifacts in object storage or PV if possible.
- Use a PV-backed temp dir when available.
