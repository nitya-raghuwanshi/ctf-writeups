# Advent of Cyber 2026: Day 9 - Next Door Neighbour

**Date:** 2026-12-10 | **Time spent:** 1/2 hr
**Platform:** TryHackMe (AttackBox + target VM)
**Category:** Web / Access Control

## Goal
McSkidy is most worried about the Gazette's subscriber portal, which holds
the names, addresses and payment details of thousands of residents. Instead of
waiting to learn what the bandits did, she logs in with her own subscriber
account and tries the first thing they would: changing the number in the URL.

## Concepts
- **IDOR (Insecure Direct Object Reference):** an access control flaw where an
  application uses a user-supplied value (like an ID) to fetch data and never
  checks that the data belongs to the person asking.
- **How it works:** a site stores records in numbered "slots." The number in
  the URL tells it which slot to fetch:
  `http://<MACHINE_IP>/account.php?user_id=<YOUR_ID>`
  - Before the `?`: which page to load (`account.php`)
  - After the `?`: the parameter telling that page what to show (`user_id`)
- It becomes IDOR when the server fetches whatever number it's given without
  checking that the slot is yours.

## Tools
- Web browser (just editing the URL)

## Investigation Steps
1. **Start:** signed in to the portal with McSkidy's own subscriber login and
   opened my account page.
2. **Lead 1, spot the parameter:** the URL contained `user_id=<my number>`,
   a value I'm able to edit.
3. **Lead 2, change it:** replaced it with a different number. Another
   subscriber's account page loaded, showing their name, address and private
   account notes. The site never checked that the account was mine.
4. **Result:** read another user's private data and reached the flag in the
   Head of Security's notes. *(Flag redacted.)*


## Impact
Anyone with a normal account could read every other subscriber's personal data
just by changing a number, which means a mass data leak.

## Key Takeaways
- IDOR needs no special tools, only noticing a number you can change.
- Making IDs harder to read doesn't fix it. If the server doesn't check
  ownership, any valid ID still works, and IDs can leak through links, logs,
  or guessing.

## Defense
- **Check authorization on every request:** confirm the logged-in user owns
  the requested record before returning anything. (Authorisation)
- **Don't trust user-supplied IDs.** Use the ID from the server-side session
  to decide whose data to load.
- **Monitor logs** for one account requesting many different IDs in a short time.
