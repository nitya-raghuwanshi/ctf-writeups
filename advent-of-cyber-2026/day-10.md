 # Advent of Cyber 2026: Day 10 - Let Myself in

**Date:** 2026-12-11 | **Time spent:** 1/2 hr
**Platform:** TryHackMe 
**Category:** SQL injection 

## Goal: 
Now the bandits are upto accessing the bank of wareville, they bypass by the login and password simply
by SQL injection and McSkidy follows how they got in from the back door.

## Concepts:
SQL: Structured query language (SQL) is a programming language for storing and processing information in a relational database.
A relational database stores information in tabular form, with rows and columns representing different data attributes and
the various relationships between the data values.
SQL Injection: Manipulating Sql queries when it does not check what you typed and treats it as executable code.
BEFORE INJECTION-
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
If the database finds a matching row, you're in. Simple enough.
' OR 1=1 -- in the username is SQL injection-
' -> Closes off username early.
OR 1=1 -> Always true Tautology.
-- -> Starts Sql comment, so database throws everything after that.
AFTER INJECTION-
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = 'anything';

## Investigation:
Start: Logged in using normal credentials, then login using ' OR 1=1 --
Lead1: entered `' OR 1=1 -- ` as the username with any password.
   The login succeeded without valid credentials, and I reached the flag.
   *(Flag redacted.)*

## Where i got stuck:
Understanding how the bypassing works.It made sense once I wrote out the full
query after injection and saw that the password check ends up inside a comment.

## Key Takeaways
- The bug comes from joining user input straight into the query string.
- A quote and a comment marker were enough to change the query's logic.

## Defense-
**Use of parametrised queries**: when every use input is treated as DATA and no executable SQL code.
this prevents such breaches.
**Least privilege:** the app's database account should only have the
  permissions it needs.
- **Input validation** as an extra layer, not the only one.
- **Store hashed passwords** (bcrypt or Argon2), never plain text.
- **Hide raw database errors** from users.
