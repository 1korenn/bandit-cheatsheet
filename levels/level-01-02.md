# Level 1 → 2

**Task:** Read a file named `-` in the home directory.

## Command
```bash
cat ./-
```

## What I Did
Used `./` prefix to tell bash to treat `-` as a filename, not a flag.

## Learned
- `cat -` means "read from keyboard" (stdin) in bash — it's a special flag
- Prefix with `./` to reference a file literally: `cat ./-`
