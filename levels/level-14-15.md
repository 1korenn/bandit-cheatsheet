# Level 14 → 15

**Task:** Submit the current level's password to port 30000 on localhost to receive the next password.

## Command
```bash
echo "MU4VWeTyJk8ROof1qqmcBPaLh7lDCPvS" | nc localhost 30000
```

## What I Did
Used `nc` (netcat) to connect to the listening service on port 30000, then piped the current password into it.

## Learned
- `nc localhost <port>` opens a TCP connection to a port on the same machine
- Pipe a string into `nc` to send it as input: `echo "data" | nc host port`
- This is the basic pattern for interacting with any port-based service
