# Level 6 → 7

**Task:** Find a file owned by user `bandit7`, group `bandit6`, exactly 33 bytes — anywhere on the server.

## Command
```bash
find / -user bandit7 -group bandit6 -size 33c
```

## What I Did
Searched from `/` (root) to cover the entire server. Got lots of `Permission denied` errors but the target file still appeared in the output.

## Learned
- Search from `/` to go server-wide (not just home directory)
- `Permission denied` errors are expected — the result still shows up among the errors
- Can suppress errors cleanly with: `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null`
