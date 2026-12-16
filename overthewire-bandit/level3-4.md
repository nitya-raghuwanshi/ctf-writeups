# OverTheWire Bandit — Level 3 → Level 4

**Date:** 2026-12-16
**Time Spent:** 20 mins
**Tools:** SSH / Terminal

## Goal

Find the password for level 4, stored in a hidden file in the `inhere` directory.

## Commands Used

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
cd inhere
ls
ls -a
cat "...Hiding-from-you"
exit
```

## Walkthrough

1. Logged in as `bandit3`:
   ```bash
   ssh bandit3@bandit.labs.overthewire.org -p 2220
   ```
2. Changed into the `inhere` directory using `cd`.
3. Ran `ls` to list files, but it showed nothing — hidden files aren't shown by default. Ran `ls -a` to reveal them.
4. Found a file named `...Hiding-from-you`.
5. Read its contents to find the password for `bandit4`:
   ```bash
   cat "...Hiding-from-you"
   ```

## Key Concept

In Linux, files whose names start with a dot (`.`) are treated as hidden files and aren't shown by a normal `ls` listing. Passing the `-a` (all) flag — `ls -a` — reveals hidden files, including the special entries `.` (current directory) and `..` (parent directory), alongside any actual hidden files.

This filename (`...Hiding-from-you`) starts with multiple dots followed by regular characters — not a leading dash — so quoting it is enough to handle it safely; no `--` separator was needed here (that trick is specifically for names starting with `-`).

## Password Found

`[REDACTED]`
