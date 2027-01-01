# Advent of Cyber Day 2- Key Under The Mat
**Date**: 2026-12-3
**Time Spent**: 30 min
**Platform**: TryHackMe

## Goal
Unauthorised access has been confirmed on SleighTrack. Understand why those passwords failed and what makes a password truly strong.

## Concepts
1. A weak password is one that an attacker can guess, crack, or find with minimal effort.
   - Weak passwords tend to share a handful of predictable traits, such as being short, common or reused.
   - Recognising these traits is the first step towards building better ones.
2. Attacks:
   - Brute force: Tries every possible combination sequentially. Longer passwords make this take far more time.
   - Dictionary attack: Tests a pre-built list of common words, phrases, and leaked passwords.
   - Credential stuffing: Reuses stolen username/password pairs across multiple services. It works because people reuse passwords.

## What I learnt
1. Characteristics of a strong password:
   - Length: Minimum 16 characters
   - Complexity: Mix of uppercase and lowercase letters, numbers and symbols
   - Uniqueness: 1 Account = 1 Password
2. A password manager is a secure vault.
   - It generates a unique, random password for every account and stores them all.
   - You remember just one, your master password.
3. MFA (Multi-Factor Authentication): It asks you to prove who you are with two or more factors from different categories.
   - Something you know: password or PIN
   - Something you have: phone or security key
   - Something you are: fingerprint or face
   - It helps protect the account even if the password is stolen.