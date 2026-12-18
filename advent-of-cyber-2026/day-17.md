# Advent Of Cyber Day 17: Unwrap The Evidence
**Date:** 2026-12-18
**Time Spent:** 1 hr
**Platform:** TryHackMe
**Category:** Digital Forensics

## Goal

The GET Bandits have left behind a damaged file. We have to discover the secrets the file has been hiding.

## Concepts

**What determines a file's type?**
A file's type is determined by its "Magic Bytes" (File Signature) — the first few bytes of a file that identify what kind of file it is, regardless of its name or extension.

| File Type | Magic Bytes |
|---|---|
| JPEG image | `FF D8 FF` |
| PNG image | `89 50 4E 47` |
| PDF document | `25 50 44 46` |
| ZIP archive | `50 4B 03 04` |

Attackers can deliberately corrupt these bytes so the system no longer recognises the file type and refuses to open it — making the file appear corrupted even though the actual content is intact.

**Tools:**
1. **`file`:** Inspects a file's actual contents to determine its real type (based on magic bytes), rather than trusting its name/extension.
2. **`xxd`:** Displays a file as raw hexadecimal on the left and any readable text (ASCII) on the right — useful for inspecting and comparing magic bytes directly.

## Investigation

1. **Start:** Opened a terminal in the VM, inspected `grid_dump` using `file` and `xxd`, then restored its magic bytes/signature using `hexedit`.
2. **Lead 1:** The right side of the `xxd` output revealed a "Vault key" hint. Used `hexedit` to repair the corrupted signature bytes and saved the file so it could open normally again.
3. **Lead 2:** Read embedded metadata using `exiftool`, then formatted the GPS coordinates into a map-ready format using `-c "%.6f"`:
   ```bash
   exiftool -c "%.6f" -DateTimeOriginal -GPSPosition grid_dump
   ```
4. Used `strings` to print any readable text embedded in the raw file, then used `binwalk` to detect and extract a file hidden inside it.
   *(Hidden file found)*

*(Flag redacted)*

## Key Learnings

1. Tampering with magic bytes corrupts a file's recognisability — the OS/application refuses to open it, even if the underlying data is intact.
2. Metadata is extra information a file stores about itself (timestamps, GPS location, camera/device info, etc.), and it can be accessed using `exiftool`.
3. The `strings` command scans a file's raw bytes and prints out anything that forms readable text, ignoring non-printable/binary data.
4. `binwalk` can detect and extract files hidden inside other files (e.g., a hidden archive or document embedded in an image).

## Where I Got Stuck

1. **Even after using `hexedit`, the file still wouldn't open.**
   → Fix: I hadn't actually saved the file after restoring its header. Saved it properly using `Ctrl+X`, then `Y` to confirm.
2. **Finding the GET Bandits' control room IP address.**
   → Fix: Used `cat` to read the contents of the hidden file extracted via `binwalk`, which revealed the IP address.

