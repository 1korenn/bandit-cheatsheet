# Level 9 → 10

**Task:** Find human-readable strings in `data.txt` (a binary file) that contain `=` signs.

## Command
```bash
strings data.txt | grep =
```

## What I Did
Used `strings` to extract readable text from the binary file, then piped to `grep` to filter for lines with `=`.

## Learned
- `grep` fails or returns garbage on binary files
- `strings` extracts all human-readable text sequences from any file (binary or not)
- Combine them: `strings file | grep pattern`
