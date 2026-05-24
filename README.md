# OverTheWire: Bandit Cheatsheet

Personal notes and solutions for [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) — a wargame for learning Linux, bash, and security basics.

## Connect to any level
```bash
ssh bandit{N}@bandit.labs.overthewire.org -p 2220
```

## Levels Completed
| Level | Key Concept |
|-------|-------------|
| [0 → 1](levels/level-00-01.md) | `cat` a file |
| [1 → 2](levels/level-01-02.md) | Files named `-` |
| [2 → 3](levels/level-02-03.md) | Filenames with spaces |
| [3 → 4](levels/level-03-04.md) | Hidden files |
| [4 → 5](levels/level-04-05.md) | `file` command |
| [5 → 6](levels/level-05-06.md) | `find` with size/permissions |
| [6 → 7](levels/level-06-07.md) | `find` server-wide |
| [7 → 8](levels/level-07-08.md) | `grep` |
| [8 → 9](levels/level-08-09.md) | `sort` + `uniq` |
| [9 → 10](levels/level-09-10.md) | `strings` + `grep` on binary |
| [10 → 11](levels/level-10-11.md) | base64 decode |
| [11 → 12](levels/level-11-12.md) | ROT13 with `tr` |
| [12 → 13](levels/level-12-13.md) | Hexdump + multi-layer compression |
| [13 → 14](levels/level-13-14.md) | SSH private key login |
| [14 → 15](levels/level-14-15.md) | Netcat (`nc`) |
| [15 → 16](levels/level-15-16.md) | OpenSSL / SSL/TLS |
