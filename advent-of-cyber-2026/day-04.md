# Advent of Cyber Day 4- Home Alone
**Date**: 2026-12-5
**Time Spent**: 40 min
**Platform**: TryHackMe

## Goal
Investigate the old machine by learning Linux CLI basics.

## Concepts
1. ``pwd``: Tells you exactly where you currently are in the file system.
2. ``ls``: Shows the contents of a directory.
3. ``ls -a``: Shows hidden files too.
4. ``whoami``: Tells you which user you are logged in as.
5. ``uptime``: Tells you how long the system has been running since it last booted.
6. ``cat``: Prints the contents of a file in the terminal.
7. ``lsb_release -a``: Prints details about the specific Linux distribution installed.
8. System resources:
   - ``free``: Shows memory (RAM) usage.
   - ``df``: Shows disk usage.
9. ``cd``: Moves you into a different directory.
10. ``systemctl status <service>``: Shows whether a service is running.
11. ``less``: Lets you scroll through output one screen at a time.
12. Pipe ``|``: Combines two or more commands.
    - The output of one command becomes the input to the next.

## Investigation
1. Started the VM and opened the terminal.
2. Listed the files in the ``/home/mcskidy`` directory using ``ls``.
3. Ran ``uptime``, which showed that the system had been running for 367 days.
4. Printed the contents of ``notes.txt`` using ``cat``.
5. Ran ``systemctl status <service>``, which showed that the web server had been running.
6. Changed directory to ``/var/www`` and found the ``call-ecto1.sh`` file, which is a script.
7. Used ``|`` to combine ``cat`` and ``less``, and the flag was revealed.

(Flag Redacted)

## What I learnt
- The Linux terminal can be used to navigate the file system and read files.
- Commands like ``whoami``, ``uptime``, ``free`` and ``df`` give information about the user and the system.
- ``ls -a`` is useful during an investigation because it also shows hidden files.
- The pipe lets you chain simple commands to do more.