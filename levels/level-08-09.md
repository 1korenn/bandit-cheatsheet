# Level 8 → 9

**Task:** Find the only line that occurs exactly once in `data.txt`.

## Command
```bash
sort data.txt | uniq -u
```

## What I Did
Sorted the file first so duplicate lines are adjacent, then used `uniq -u` to print only lines that appear once.

## Learned
- `uniq` only detects duplicates on **adjacent** lines — must `sort` first
- `uniq -u` prints only unique (non-repeated) lines
- `uniq -d` would print only the duplicates (opposite behavior)
