# OverTheWire Bandit — Level 8 → Level 9

**Date:** 2026-12-21
**Time Spent:** 10 min
**Tools:** SSH / Terminal

## Goal

Find the password in data.txt, password is the only line that occurs once in the file.

## Commands Used

```
ssh bandit8@bandit.labs.overthewire -p 2220
ls -la
sort data.txt | uniq -u
exit
```

## Walkthrough

1. Logged in as `bandit8`:
   ```bash
   ssh bandit8@bandit.labs.overthewire.org -p 2220
   ```
2. Listed files in home directory with `ls -la` -> found data.txt.
3. Used `sort` command to arrange the duplicate lines right next to each other.
4. `uniq -u`: filters duplicate files from stdin, -u Tells uniq to suppress all lines that had duplicates and output only lines that occurred once.
5. Found the password for `bandit9` using:
   ```bash
   sort data.txt | uniq -u
   ```

## Key Concept

1. Piping: (operator |): feed the output from the program on the left as input to the program on the right.
   Chaining sort data.txt | uniq -u passes the output of sort straight into uniq as input without writing any temporary files to disk.
2.Always sort before uniq: uniq only compares adjacent lines, so it won't detect duplicates scattered across a file unless sort groups identical lines next to each other first.
3.uniq -u filters for unique occurrences: Without flags, uniq collapses repeated neighbors into a single copy; adding -u suppresses all duplicated lines and prints only the line that appears once.


## Password Found

`[REDACTED]`

