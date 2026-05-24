# Level 11 → 12

**Task:** Decode ROT13-encoded data in `data.txt`.

## Command
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## What I Did
Used `tr` to map each letter to the one 13 positions ahead (wrapping around), which is the ROT13 cipher.

## Learned
- `tr` translates characters position-by-position
- ROT13 maps `A→N`, `B→O`, ..., `Z→M` (same for lowercase)
- The `tr` pattern `'A-Za-z' 'N-ZA-Mn-za-m'` is the standard ROT13 one-liner
- ROT13 is its own inverse — running it twice gives you the original text
