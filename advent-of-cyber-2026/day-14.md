# Advent of Cyber Day 14: The Pickpocket
**Date:** 2026-12-16
**Duration:** 30 mins
**Platform:** TryHackMe
**Category:** Malware

## Goal

A tiny program stole web credentials across Wareville. The program is *malware*. Understand what it does, how it works, and the handful of simple habits that stop it cold.

## Concepts

1. **Malware:** Malicious software designed to damage, disrupt, gain unauthorized access to, or steal data/control from a computer system, typically without the user's knowledge or consent. It was built to work against you rather than for you.

   Common types of malware:
   - Virus
   - Worm
   - Trojan
   - Spyware
   - Adware

2. **How a browser saves passwords:** Browsers scramble (encrypt) saved passwords, but the issue is that the scrambled password — and the key/mechanism needed to unscramble it — both live on the same machine. If malware runs with the same user's permissions, it can access both and decrypt the passwords just as the browser itself would.

3. **MFA (Multi-Factor Authentication):** A security process requiring users to provide two or more forms of identification before accessing an account or system — so even a stolen password alone isn't enough to break in.

## Investigation

1. **Start:** Ran a safe stand-in for the Bandits' tool on the VM.
2. Opened a terminal and moved into the folder where McSkidy had quarantined the recovered tool:
   ```bash
   cd ~/recovered-tool
   ```
3. **Lead 1:** Listed files inside and found two files — `peek-passwords.sh` and its helper `peek-passwords.py`. Ran the first file:
   ```bash
   ./peek-passwords.sh
   ```
4. **Lead 2:** Obtained a list of usernames and passwords accessed by the tool.
   *(Flag redacted)*

## Key Findings

1. One resident kept her bank login in a password manager instead of her browser. Tried to open her vault the same way the stealer would — nothing was stolen, since a password manager doesn't store credentials in the browser's accessible storage the way autofill does.

   ![No data stolen from password manager](https://github.com/user-attachments/assets/10ed54e4-8c09-4fd3-a104-f4f7f46e2fb9)

2. This demonstrates how a tiny program can silently extract saved browser data, and why isolating credentials from the browser (via a password manager) blocks that specific attack path.

## Defense

1. Store passwords inside a password manager instead of relying on browser autofill.
2. Turn on MFA / two-step verification, so a stolen password alone isn't sufficient to log in.
3. Be careful what you download and run — this is often how such tools get onto a machine in the first place.
