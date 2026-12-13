# OverTheWire Bandit — Level 0 → Level 1

**Date:** 14-12-2026
**Time Spent:** 15 min
**Tools:** SSH / Terminal

## Goal

Find the password stored in the `readme` file and use it to log in as `bandit1`.

## Concept
SSH: Cryptographic network protocol for operating network services securely over an unsecured network.
purposes:
1.Remote Login.
2. Command line execution.

## Commands Used

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
ls
cat readme
exit
```

## Walkthrough

1. Logged in as `bandit0`:
   ```bash
   ssh bandit0@bandit.labs.overthewire.org -p 2220
   ```
2. Ran `ls` to list files in the home directory and confirmed `readme` was present.
3. Ran `cat readme` to print its contents, revealing the password for `bandit1`.
4. Exited the session with `exit` to log in fresh as `bandit1` using the new password.

## Key Concept

Basic file enumeration and reading — `ls` to discover files in the home directory, `cat` to print a file's contents directly to the terminal. No obfuscation at this level; it establishes the core "find it, read it" workflow used in later, trickier levels.

## Password Found

`[REDACTED]`
