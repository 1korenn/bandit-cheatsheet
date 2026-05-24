# Level 2 → 3

**Task:** Read a file named `--spaces in this filename--`.

## Command
```bash
cat "./--spaces in this filename--"
```

## What I Did
Combined `./` prefix with quotes to handle both the `--` prefix and spaces in the filename.

## Learned
- Filenames with spaces must be quoted or escaped
- `--` at the start of a filename also needs `./` prefix to avoid being parsed as flags
- Combining both: `cat "./--spaces in this filename--"`
