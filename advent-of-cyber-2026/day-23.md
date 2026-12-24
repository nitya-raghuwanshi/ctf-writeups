# Advent Of Cyber Day 23: IAM Home Alone
**Date**: 2026-12-24
**Time Spent**: 30 min
**Platform**: TryHackMe

## Goal
Learn basic AWS enumeration and privilege escalation to regain access to your cloud.

## Concepts
1. IAM (Identity and Access Management): It is a framework for controlling and securing digital identities and user access in an organisation.
2. A role is an identity with its own permissions, but no password or long-term access keys of its own. Instead, its trust policy lists who is allowed to "become" it: a user, another role, an AWS service, an account or a federated identity. That's the key difference from a user: a role has to be assumed by something it trusts, which then gets temporary credentials.
3. Switch Role (the console version of sts:AssumeRole) temporarily swaps your active permissions for a role's, without logging out. Everything you do next happens as the role instead, until you switch back or the session expires.

## Investigation
1. Start: Logged in to AWS console account.
2. Navigated through the AWS website -> IAM user -> found the role and role name.
3. Switched role to become auditor.
4. Opened the S3 service, opened the bucket and found the password in password.txt.
5. Found the ops role for powerplant systems in ops-access.txt.
6. Switched role again, this time using the new role name from the S3 file.
7. Opened the Lambda service -> Unlocked the powerplant function using the redacted password.
8. Access granted -> Flag redacted.

## Takeaways

**Attack path:** IAM user → auditor role → S3 (plaintext password and ops role name) → ops role → Lambda

**What went wrong:** The auditor role could read files containing a password and directions to a more powerful role.

**How to fix it:**

- Keep passwords in AWS Secrets Manager, not in S3 text files.
- Apply least privilege to S3 access and role assumption.
- Restrict each role's trust policy to the principals that need it.
- Monitor `AssumeRole` events in CloudTrail.
