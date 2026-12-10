# Advent of Cyber 2026: Day 8 - Behind Every Door

**Date:** 2026-12-08 | **Time spent:** 30 min
**Platform:** TryHackMe (AttackBox + target VM)
**Category:** Web / Enumeration

## Goal
McSkidy suspects the GET Bandits target websites, so she wants to check the
Gazette's site for hidden pages before they do. The homepage had no link to
an admin or login page, so I had to discover it myself.

## Concepts
- **Hidden page/folder:** a page that exists on the server but isn't linked
  from anywhere public. It's hidden only because nobody links to it, not
  because it's protected.
- **Directory brute-forcing:** automatically requesting many likely paths
  from a wordlist and noting which ones the server answers.
- **Status codes:** `200` = found and served, `301` = redirect (the
  directory exists), `404` = doesn't exist.

## Tools
- **Gobuster (dir mode):** brute-forces directories and files on a web server.
  It needs a target URL and a wordlist.

## Investigation Steps
1. **Start:** opened `http://<MACHINE_IP>/` on the AttackBox. Saw the Gazette
   homepage but no link to an admin panel.
2. **Lead 1, find the hidden directory:**
   `gobuster dir -u http://<MACHINE_IP> -w /usr/share/wordlists/dirb/common.txt`
   - `dir`: directory/file discovery mode
   - `-u`: target website
   - `-w`: wordlist of paths to try
   - **Found:** `/admin` (Status 301, Size 312), the hidden admin door.
3. **Lead 2, look for exposed files:** re-ran Gobuster with `-x env` so it
   also tried the `.env` extension, because config files like this often
   hold secrets.
   - **Found:** `/config.env` (Status 200, Size 76), served to anyone.
4. **Lead 3, access:** the exposed config file contained admin credentials
   (not shown here). I used them to log in at `/admin` and reached the final
   flag. *(Flag redacted.)*

## Where I Got Stuck
- When Gobuster alone could not Reveal the exposed files.

## Key Takeaways
- Brute-forcing with Gobuster reveals pages that are unlinked but still reachable.
- `-x` extends the search to specific file types and can expose forgotten files.
- One exposed file can undo all other protections. Here it handed over the credentials.

## Defense
- **Don't rely on obscurity.** A hidden URL is not access control. Protect
  sensitive pages with real authentication and, where possible, IP restrictions.
- **Remove or block leftover files** (`.env`, backups, configs) from the web
  root.
- **Detect scanning:** a burst of requests to many non-existent paths from one
  IP (lots of 404s) in the access logs is a typical sign.

