# OverTheWire Bandit — Level 5 → Level 6

**Date:** 2026-12-17
**Time Spent:** 30 min
**Tools:** SSH / Terminal

## Goal

Find the password stored somewhere under the `inhere` directory. The file must be human-readable, exactly 1033 bytes in size, and not executable.

## Commands Used

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
cd inhere
ls
file ./*
find . -type f -size 1033c
find <path> -executable
cat <path>
```

## Walkthrough

1. Logged in as `bandit5`:
   ```bash
   ssh bandit5@bandit.labs.overthewire.org -p 2220
   ```
2. Changed directory to `inhere` and listed its contents with `ls`.
3. Found 20 subdirectories, named `maybehere00` through `maybehere19`.
4. Checked one subdirectory manually first: `cd maybehere00` → `file ./*`, which showed several files but none matching the required size.
5. Realized checking every subdirectory this way would be tedious, so used a recursive search instead:
   ```bash
   find . -type f -size 1033c
   ```
   - `.` — searches the current directory (`inhere`) and all nested subdirectories recursively (including hidden ones).
   - `-type f` — limits results to regular files (excludes directories).
   - `-size 1033c` — filters for files that are exactly 1033 bytes (`c` = bytes).

   This returned the exact path to the matching file.
6. Read the file to find the password for `bandit6`:
   ```bash
   cat <file_path_returned_by_find>
   ```

## Where I Got Stuck

**How to confirm the file isn't executable?**
Ran `find <path_to_file> -executable`. No output meant the file doesn't have execute permission — confirming it matched the "not executable" requirement.

**How to verify the file is human-readable?**
Used `file <path_to_file>` and confirmed the output reported it as "ASCII text" rather than binary/data — confirming it was genuinely readable.

## Key Concept

Recursive file searching and metadata filtering in Linux — combining `find` predicates (`-type`, exact byte `-size`, and a negated `-executable` check) with `file` to verify content type, without relying on filenames or extensions to guess what's inside.

## Password Found

`[REDACTED]`
