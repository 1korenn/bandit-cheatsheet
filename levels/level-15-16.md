# Level 15 → 16

**Task:** Submit the current password to port 30001 on localhost over SSL/TLS.

## Command
```bash
openssl s_client -connect localhost:30001
# Then paste the password when connected
```

## What I Did
Used `openssl s_client` to establish an SSL/TLS connection to port 30001, then manually typed/pasted the password.

## Learned
- `nc` can't handle SSL/TLS encrypted connections
- `openssl s_client -connect host:port` is the tool for SSL/TLS port interaction
- Self-signed certificate warnings (`VERIFY ERROR`) are normal on Bandit — just ignore and continue
- Can also pipe directly: `echo "password" | openssl s_client -connect localhost:30001 -quiet`
