# OverTheWire Bandit — Level 6 → Level 7

**Date:** 2026-12-18
**Time Spent:** 30 mins
**Tools:** SSH / Terminal

## Goal

Attain password for the next level that is stored somewhere on the server and has all of the following properties:
owned by user bandit7
owned by group bandit6
33 bytes in size

## Commands Used

```
ssh bandit6@bandit.labs.overthewire.org -p 2220
find / -user bandit7
find / -user bandit7 -group bandit6 -size 33c
cat <file_name>
exit
```

## Walkthrough

1. Logged in as `bandit6`:
   ```bash
   ssh bandit6@bandit.labs.overthewire.org -p 2220
   ```
2. Used `find /` command to look for files in the root of system.
3. Appplied filters as stated: `find / -user bandit7 -group bandit6 -size 33c` 
4. Showed a list of files but most of the files were not accessible due to " Permission denied".
5. To remove all those files from the list: added a filter `2>/dev/null`
6. Found the file.
7. Found the password for `bandit7` using:
   ```bash
   cat <file_name>
   ```

## Key Concept

Since the file could be anywhere on the server, find needs to search from the root (/) instead of a specific folder. This causes many "Permission denied" errors for folders we can't access — these are harmless and can be hidden using 2>/dev/null. Combining filters like -user, -group, and -size lets find pinpoint the exact file even without knowing its name or location.

## Password Found

`[REDACTED]`

