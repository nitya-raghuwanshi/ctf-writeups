# Advent of cyber DAY 12- Last Cookie Standing
**Date**- 2026-12-13 
**Time Spent:** 45 mins
**Tools:** AttackBox + VM

## Goal-
The GET Bandits exploited a timing flaw in the backend's token-generation process. We have to help mcSKidy
investigation How the GET bandits exploited the vulnerability.

## Concepts-
Race condition: When concurrent requests can pass the same state before the system updates.
this allows an operation intended to occur once to occur multiple times.
multiple requests interact with the same resource before the application finishes updating its state

## Investigation-
Start: Open Wareville Incident Review Portal on Attackbox.
<img width="505" height="236" alt="image" src="https://github.com/user-attachments/assets/d3109e54-166f-43cf-af9d-8257eb466f24" />
Lead1: Ai Incident Reviewer marks it has HIGH risk level, Issued an Investigation token: Approved, 
Issued it again: Declined ->confirms that the application prevents duplicate tokens when requests are processed
sequentially.
Hence, Reset the token.
POST /api/reports/12/issue-token
POST: Perform action that ma change data.
/api/reports/12/issue-token: Token generation endpoint.
12: ID of report being processed.
Lead3: Run the python script, a token a generated 10 times simultaneously in token history.
(Flag redacted)

## Key takeways:
Race conditions exploit the vulnerability by running scripts that fire multiple concurrent requests. 
These requests all pass the "no token yet" check before any of them has finished writing the new state,
bypassing the first stage of the request and generating multiple tokens for the same report.

## Defense:
Atomic operations: Handle validation and state changes as a single indivisible operation, preventing other requests from interfering between these steps.
Database locking: Coordinate concurrent access to prevent multiple requests from processing the same report simultaneously.
Transactions and uniqueness constraints: Maintain consistent database records and enforce the one-token-per-report rule.
Idempotency controls: Ensure that repeated requests for the same logical operation do not generate additional tokens.
