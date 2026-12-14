# OverTheWire Bandit — Level 2 → Level 3

**Date:** 14-12-2026
**Time Spent:** 15 min
**Tools:** SSH / Terminal

## Goal

Read the password for the next level from the file --spaces in this filename-- in the home directory,
handling both the spaces and the leading dashes in its name.

## Commands Used

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
ls
cat -- "--spaces in this filename--"
exit
```

## Walkthrough

1. Logged in as `bandit2`:
   ```bash
   ssh bandit2@bandit.labs.overthewire.org -p 2220
   ```
2. Ran `ls` to list files in the home directory and confirmed a file named `--spaces in this filename-- ` was present.
3. A plain `cat ` doesn't work here, since `cat` interprets a bare 'cat --' cat tries to interpret --spaces as a flag it doesn't recognize, rather than as part of a filename.
4. Ran `"cat -- "--spaces in this filename--"` instead, which revealed the password for `bandit3`.
   cat — the command
-- — "stop treating following text as flags"
"--spaces in this filename--" — the single, space-preserved filename, now safely treated as just a filename, not an option
6. Exited the session with `exit` to log in fresh as `bandit3` using the new password.

## Key Concept
Quoting a filename ("...") only preserves spaces within it as a single argument; it does not stop the leading
dashes from being parsed as flags. The -- separator is what explicitly tells the command "stop parsing options, 
treat everything after this as positional arguments.
## Password Found

`[REDACTED]`
