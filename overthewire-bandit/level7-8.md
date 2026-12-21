# OverTheWire Bandit — Level 7 → Level 8

**Date:** 2026-12-21
**Time Spent:** 20 min
**Tools:** SSH / Terminal

## Goal

Retrieve the password stored in a file data.txt next to the word "millionth".

## Commands Used

```
ssh bandit7@bandit.labs.overthewire.org ip 2220
ls -la
grep "millionth" data.txt
```

## Walkthrough

1. Logged in as `bandit7`:
   ```bash
   ssh bandit7@bandit.labs.overthewire.org -p 2220
   ```
2. Listed files in home directory using `ls -la`.
3. To find the word in the string used `grep` command.
4. Found the password for `bandit8` using:
   ```bash
   grep "millionth" data.txt
   ```

## Key Concept

``grep`` command reads the data line by line and gives the entire string containing the word as output.

## Password Found

`[REDACTED]`

