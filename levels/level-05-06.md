# Level 5 → 6

**Task:** Find a file that is human-readable, 1033 bytes, and not executable.

## Command
```bash
find . -type f -size 1033c -readable
```

## What I Did
Used `find` with specific flags to match all three conditions at once.

## Learned
- `find` flags for this task:
  - `-type f` — regular file only
  - `-size 1033c` — `c` means bytes (not kilobytes)
  - `-readable` — human-readable
  - `-not -executable` — can also add this to exclude executables
