# Advent of Cyber Day 21: Top of the Stairs
**Date**: 2026-12-22
**Time spent**: 30 min
**Platform**: TryHackMe

## Goal
Break into the system Techo is running from, enumerate for weaknesses, and escalate from a low-privilege foothold to full administrative control.

## Concepts
- **Privilege Escalation**: moving from a low-permission account to a higher-permission one by abusing a flaw.
  - Vertical privilege escalation — gaining a higher permission level (e.g. user → root).
  - Horizontal privilege escalation — gaining access to another account at the same permission level.
- **Root**: the all-powerful Linux account, UID 0, with no read/write restrictions.
- **Enumeration**: gathering information about a machine without altering it.
  - Attackers use it to map exact entry points before exploiting anything.
  - Defenders use it in authorised audits, pentests, and CTFs.

## Investigation
1. Logged into the remote Linux machine with the given credentials.
2. Checked for SUID-bit binaries relevant to privilege escalation.
3. Confirmed current identity with `id`.
4. Found the sudo version with `sudo --version`.
   → The version falls inside the vulnerable range for **CVE-2025-32463**, a path-resolution-before-policy-check flaw in older sudo versions involving the `-R`/`--chroot` option.
5. Checked allowed commands with `sudo -l`.
6. Reviewed `library.c` and `exploit.sh` with `nano`.
   - `library.c` is deliberately short: its only job is a function marked as a constructor, so it runs automatically the instant the library loads, before any other code executes. That function calls `setreuid(0,0)` and `setregid(0,0)` to become root, then launches `/bin/bash`.
   - `exploit.sh` builds a fake root directory, plants a malicious `nsswitch.conf` inside it, compiles `library.c` into a shared library, and invokes `sudo -R <fake-root>` so sudo loads the attacker's `nsswitch.conf` and library as root before its policy checks finish.
7. Ran `cd ~` then `./exploit.sh` and watched the prompt change from `$` to `#`.
8. Confirmed with `id` → `uid=0`, root achieved.
9. Ran `cat /root/flag.txt` (flag redacted).

## Key Learnings
1. A system can be exploited by abusing an existing flaw in trusted software, not just misconfigurations.
2. A root shell was obtained via a sudo chroot exploit (CVE-2025-32463, now patched).
3. `chroot` tells a program to treat a named directory as the system's fake root — sudo's `-R` option does this for its own execution.
4. When the SUID bit is set, a program runs with the privileges of the file's owner, not the user running it.

## Where I got stuck
1. **How exactly `library.c` and `exploit.sh` worked together.** `library.c` contains a constructor function that calls `setreuid(0,0)` and `setregid(0,0)` to become root. `exploit.sh` creates a fake root directory, plants a malicious `nsswitch.conf` inside it, compiles `library.c` into a shared library, and runs `sudo -R <fake-root>` to trigger it.
2. **Why sudo resolves the file before finishing its checks.** The actual bug is an ordering issue — sudo reads and resolves paths inside the chroot too early, before it has fully validated that the operation should be allowed.
3. **Why compiling happens inside `exploit.sh` rather than using a prebuilt binary.** To match the target's exact architecture and glibc version.
4. **What a patched sudo would have stopped.** A patched sudo no longer trusts chroot-relative config files before completing its policy evaluation, so the planted `nsswitch.conf` and library would never be loaded, and this path to root would be closed.
