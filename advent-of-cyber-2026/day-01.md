# Advent of Cyber Day 1- Who's Home
**Date**: 2026-12-2
**Time Spent**: 20 min
**Platform**: TryHackMe

## Goal
Although the town is empty, McSkidy is not home alone. Help her figure out who's active by assessing User Accounts.

## Concepts
1. OS (Operating System): It is the software sitting between you and the hardware.
   - It performs process management, memory management and device management, and provides an interface.
   - Example: Windows, Linux, MacOS.
2. There are two types of user accounts on Windows covered here:
   - Standard users get an account which can use apps and manage their own files, but can't change how the machine is set up.
   - Administrators get the master key. They can install software, change settings, and create, change or disable other accounts.

## Investigation
1. Start: Logged in as administrator, double-clicked ``Local Users and Groups``.
2. Double-clicked "Event Viewer"; the security logs open by default.
   - Typed 4720 in the filter box and clicked OK.
   - Event ID 4720 means a user account was created.
   - Noted down each new account name.
3. Typed 4624 and clicked OK.
   - Event ID 4624 means a successful logon.
   - Analysed logins between 6 pm, 30 November and 8 pm, 1 December.
4. The one who was there with no reason is the "unwanted guest".
5. Back in Local Users and Groups, double-clicked the suspicious account.
   - On the General tab, ticked Account is disabled and clicked Apply.
   - Disabling blocks new logons but keeps the account for further investigation.

(Flag Redacted)

## What I learnt
- The ``Event Viewer`` tool shows us records of events on a Windows machine. It is used to investigate activity like logins and account changes.
- Comparing account creation with logon activity helps spot an unwanted user.
- An administrator has the rights to disable any suspicious account.