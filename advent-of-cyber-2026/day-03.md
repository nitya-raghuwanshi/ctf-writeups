# Advent of Cyber Day 3- Gone Phishing
**Date**: 2026-12-3
**Time Spent**: 30 min
**Platform**: TryHackMe

## Goal
Everyone in Wareville got the same email, and it convinced them to leave the town. Figure out how a single email could convince an entire town, every last resident, to pack up and leave.

## Concepts
1. Phishing: Sending emails or messages that pose as a trusted source to scam and trick people.
   - It relies on persuasion rather than breaking into a system.
2. Social Engineering: Tricking people rather than machines into revealing credentials and sensitive information.
   - Phishing is one type of social engineering.
3. Signs of a phishing email:
   - Real sender versus display name: The display name can say anything, so check the actual email address.
   - Lookalike domain names: Small changes such as `rn` in place of `m`.
   - Masked links: The visible text differs from the real destination.
   - Urgency and pressure: Pushes you to act before you think.

## Investigation
1. Start: Opened the Wareville inbox.
2. Opened messages one by one and analysed them for signs of phishing.
3. Hovered over the links, analysed the urgency in each message, and determined whether the email was real or phishing.

(Flag Redacted)

## What I learnt
- Check the link before clicking:
  - On a computer, hover your mouse over the link and read the true destination in the bottom corner of the browser.
  - On a phone, press and hold (a long-press) to preview the address in a popup.
- Do not trust the message immediately; confirm it through a second channel.
  - Call a number you already trust rather than any contact detail inside the suspicious message.
- Report suspicious emails to the IT or security team so others can be warned.