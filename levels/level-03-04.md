# Level 3 → 4

**Task:** Find a hidden file inside the `inhere` directory.

## Commands
```bash
cd inhere
find .
cat ./...Hiding-From-You
```

## What I Did
Used `find .` to reveal all files including hidden ones, then `cat` to read the hidden file.

## Learned
- Hidden files start with `.` — `ls` skips them by default
- `ls -a` shows hidden files
- `find .` reveals everything in the directory tree regardless of hidden status
