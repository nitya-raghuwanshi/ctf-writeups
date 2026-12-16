# OverTheWire Bandit — Level 4 → Level 5

**Date:** 2026-12-16
**Time Spent:** 15 min
**Tools:** SSH / Terminal

## Goal

Find the password stored in the only human-readable file in the `inhere` directory.

## Commands Used

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
cd inhere
ls
file ./-file00
file ./*
cat ./-file07
exit
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

## Walkthrough

1. Logged in as `bandit4`:
   ```bash
   ssh bandit4@bandit.labs.overthewire.org -p 2220
   ```
2. Changed directory to `inhere` using `cd`.
3. Listed all files in the directory using `ls`.
4. Tried checking each file's content individually with `file ./-file00` and so on, but this was tedious with many files.
5. Used the wildcard `./*` to check every file's type in a single command:
   ```bash
   file ./*
   ```
   ![file output](https://github.com/user-attachments/assets/f7c3ccbe-e0c6-416c-ab4d-0e2b56854a9e)
6. Identified the one file labeled as **ASCII text** — the rest were binary/decoy files.
7. Read the file to find the password for `bandit5`:
   ```bash
   cat ./-file07
   ```

## Key Concept

The `file` command inspects a file's actual content (its "magic bytes"/signature) to identify its real type, rather than relying on the name. Combined with the wildcard `./*`, you can run `file` against every file in a directory in one command to quickly distinguish the single human-readable text file from a pile of decoy files with misleading or identical-looking names.

## Password Found

`[REDACTED]`
