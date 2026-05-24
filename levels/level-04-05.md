# Level 4 → 5

**Task:** Find the only human-readable file among 10 files in `inhere/`.

## Commands
```bash
file ./-file00
# ... repeat or use wildcard:
file ./*
cat ./-file07
```

## What I Did
Used `file` on each file to check its type. Only `-file07` was ASCII text — the rest were binary data.

## Learned
- `file` checks actual file content type (ignores extension)
- `file ./*` checks all files at once — much faster than one by one
- Only ASCII/text files are human-readable; binary files show types like `data`, `ELF`, etc.
