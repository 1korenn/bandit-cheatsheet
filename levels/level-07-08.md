# Level 7 → 8

**Task:** Find the password in `data.txt` next to the word "millionth".

## Command
```bash
grep "millionth" data.txt
```

## What I Did
Used `grep` to search for the line containing the word "millionth" — the password was on that line.

## Learned
- `grep "word" file` prints every line in the file that contains that word
- Fast way to find a needle in a large text file
