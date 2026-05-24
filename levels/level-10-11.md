# Level 10 → 11

**Task:** Decode base64-encoded data in `data.txt`.

## Command
```bash
base64 -d data.txt
```

## What I Did
Ran `base64 -d` directly on the file to decode it and print the password.

## Learned
- `base64 -d` decodes base64 encoded content
- Base64 strings are recognizable: only `A-Z`, `a-z`, `0-9`, `+`, `/`, and trailing `=` padding
- Encoding ≠ encryption — base64 is reversible by anyone
