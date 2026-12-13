# Advent of Cyber Day 12 — Last Cookie Standing

**Date:** 2026-12-13
**Time Spent:** 45 mins
**Tools:** AttackBox + VM

## Goal

The GET Bandits exploited a timing flaw in the backend's token-generation process. We have to help McSkidy investigate how the GET Bandits exploited the vulnerability.

## Concepts

**Race condition:** When concurrent requests can pass the same check before the system updates its state, an operation intended to occur only once can occur multiple times. Multiple requests interact with the same resource before the application finishes updating its state.

## Investigation

**Start:** Open the Wareville Incident Review Portal on the AttackBox.
<img width="505" height="236" alt="image" src="https://github.com/user-attachments/assets/d3109e54-166f-43cf-af9d-8257eb466f24" />

**Lead 1:** The AI Incident Reviewer marks the report as HIGH risk and issues an Investigation Token — Approved. Issuing it again is Declined, confirming that the application prevents duplicate tokens when requests are processed sequentially. Hence, reset the token.

```
POST /api/reports/12/issue-token
```

- `POST` — performs an action that may change data
- `/api/reports/12/issue-token` — the token-generation endpoint
- `12` — ID of the report being processed

**Lead 3:** Run the Python script. A token is generated 10 times simultaneously, as shown in the Token History.

*(Flag redacted)*

## Key Takeaways

Race conditions exploit the vulnerability by running scripts that fire multiple concurrent requests. These requests all pass the "no token yet" check before any of them has finished writing the new state, bypassing the first stage of the request and generating multiple tokens for the same report.

## Defense

- **Atomic operations** — handle validation and state changes as a single, indivisible operation, preventing other requests from interfering between the two steps.
- **Database locking** — coordinate concurrent access to prevent multiple requests from processing the same report simultaneously.
- **Transactions and uniqueness constraints** — maintain consistent database records and enforce the one-token-per-report rule.
- **Idempotency controls** — ensure that repeated requests for the same logical operation do not generate additional tokens.
