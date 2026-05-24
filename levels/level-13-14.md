# Level 13 → 14

**Task:** Use a private SSH key (`sshkey.private`) to log in as `bandit14`.

## Commands
```bash
# On local machine — connect to bandit13 first, then copy the key:
# (sshkey.private is in bandit13's home directory)

# Use the key to log in as bandit14 from your local machine:
ssh -i "C:\Users\Acer\Downloads\sshkey.private.pem" bandit14@bandit.labs.overthewire.org -p 2220
```

## What I Did
Downloaded `sshkey.private` from bandit13's home directory to my local machine (saved as `.pem`), then used `ssh -i` to authenticate as bandit14 using the key instead of a password.

## Learned
- `ssh -i <keyfile>` uses a private key for authentication instead of a password
- SSH localhost from within Bandit is blocked — you must copy the key to your local machine
- Private key files should have `chmod 600` permissions on Linux to be accepted by SSH
