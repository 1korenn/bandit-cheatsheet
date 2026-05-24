# Level 12 → 13

**Task:** Reverse a hexdump in `data.txt`, then decompress through multiple layers of compression.

## Full Command Chain
```bash
# 1. Work in a temp directory
cp data.txt /tmp/korenpogi/newdata.txt
cd /tmp/korenpogi

# 2. Reverse the hexdump
xxd -r newdata.txt > hack

# 3. Repeat this loop until you get ASCII text:
file hack                   # check what type it is
mv hack hack.gz             # rename to match the type
gzip -d hack.gz             # decompress → produces 'hack'

# Then bzip2:
mv hack hack.bz2
bzip2 -d hack.bz2

# Then gzip again:
mv hack hack.gz
gzip -d hack.gz

# Then tar:
mv hack hack.tar
tar -xf hack.tar            # extracts data5.bin

mv data5.bin data5.tar
tar -xf data5.tar           # extracts data6.bin

mv data6.bin data6.tar
tar -xf data6.tar           # extracts data8.bin

mv data8.bin data8.gz
gzip -d data8.gz            # extracts data8 (ASCII text)

cat data8                   # password!
```

## What Went Wrong (Lessons)
- `gzip -d hack` fails — gzip requires `.gz` extension; always `mv` to rename first
- Kept running `tar -xf` on already-extracted files — confused the archive name with the extracted filename
- `strings` doesn't decompress — it just reads readable bytes, not useful here

## Key Workflow
> **Always run `file` first** before doing anything — the extension lies, the magic bytes don't.
>
> Every step: `file` → rename → decompress → `ls` → repeat

## Learned
- `xxd -r` reverses a hexdump back to binary
- `file` reads magic bytes to identify true file type
- `gzip`, `bzip2`, `tar` all require correct file extensions before decompressing
- `tar -xf` extracts to the filename stored *inside* the archive, not the archive's own name
