# Advent of Cyber Day 5- Open House
**Date**: 2026-12-6
**Time Spent**: 1 Hr
**Platform**: TryHackMe

## Goal
Every personalised phishing email started with information somebody left out in the open. Learn to find it the way an attacker would.

## Concepts
1. OSINT (Open Source Intelligence): The act of gathering and analysing publicly available data for intelligence purposes.
2. robots.txt: A file at the root of a website.
   - It is a polite note to search engines like Google, listing pages the site owner would rather they didn't crawl.
   - It is public, and you can read it just by visiting it.
   - "Please don't crawl this" is not the same as "you can't go here".
3. Metadata: Information that files quietly store about themselves.
   - It can include details such as the author's name, creation date and software used.

## Investigation
1. Start: Opened Firefox on the AttackBox and went to ``http://MACHINE_IP``.
2. Added ``/robots.txt`` to the end of the URL and saw a page with a "Disallow" entry.
   - Typed that path onto the end of ``http://MACHINE_IP`` in the address bar.
3. Found a link to download a file on the hidden page.
   - Read the file's metadata using ``exiftool``.
   - Looked for the author's name, which matched the name in the previous URL and belonged to a real person.

## What I learnt
- Publicly available information can help an attacker write a convincing, personalised phishing email.
- ``robots.txt`` does not protect a page; sensitive pages need proper access control.
- Files can reveal details through their metadata, even when the visible content doesn't.
- Remove unnecessary metadata before sharing a file publicly.