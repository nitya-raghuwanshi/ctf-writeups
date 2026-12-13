# OverTheWire Bandit — Level 1 → Level 2

**Date:** 14-12-2026
**Time Spent:** 15 min
**Tools:** SSH / Terminal

## Goal

Retrieve the password stored in a file named `-` in the home directory.

## Commands Used

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
ls
cat ./-
exit
```

## Walkthrough

1. Logged in as `bandit1`:
   ```bash
   ssh bandit1@bandit.labs.overthewire.org -p 2220
   ```
2. Ran `ls` to list files in the home directory and confirmed a file named `-` was present.
3. A plain `cat -` doesn't work here, since `cat` interprets a bare `-` as "read from standard input" rather than as a filename.
4. Ran `cat ./-` instead, which revealed the password for `bandit2`.
5. Exited the session with `exit` to log in fresh as `bandit2` using the new password.

## Key Concept

Files whose names start with `-` are interpreted as command flags (or stdin, in `cat`'s case) unless explicitly pointed to as a path — e.g. with `./` prefixed, or using `--` to signal "end of options." This level teaches that filenames aren't always safe to pass directly to commands.

## Password Found

`[REDACTED]`

