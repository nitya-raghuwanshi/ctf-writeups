# Advent of Cyber day 19: Battle Plan
**Date**: 2026-12-20
**Time spent**: 20 min
**Platform**: TryHackMe

## Goal: 
Determine whether the get bandit's intrusion in wareville's system is a security test or a crime.

## Concept
What seperates a security test from a crime? -> A PERMISSION
Goal:	What the owner wants the assessment to establish.
Scope:	Which systems, accounts, devices, destinations, and actions are authorised, along with what is forbidden.
Stop condition:	The event or state that requires the tester to stop.
Safe Proof:
Reversible:	The tester can return the system to its previous state using an action they control.
Proportionate:	The effect is no larger or longer than necessary to answer the assessment question.

## Steps
1.Confirm permission. Establish who authorised the work, which systems are in scope and which actions are forbidden. Where permission is missing or unclear, do not begin.
2.Define the goal. Turn the brief into one precise question. Here that question is whether the approved account can interrupt the training controller.
3.Gather information. Carry out reconnaissance by reviewing what the assessment supplied before testing anything.
4.Build and test a path. Choose the smallest safe action that answers the current question, then read the evidence before deciding what follows.
5.Prove impact safely. Demonstrate the risk using the least harmful and most reversible action the brief allows.
6.Restore, stop and report. Return the system to its original state, stop once the agreed proof exists, and tell the owner what the evidence supports.

## Investigation
| Stage | What We Know | What We Need to Learn |
| :--- | :--- | :--- |
| **1. Access Path** | `GRID-TRAIN-01` is in scope, with no documented route yet. | Which authorised route reaches the training controller? |
| **2. Auth & Reachability** | Portal exposes a grid-operator sign-in; brief supplies `test-grid-operator` and `TBFC-LAPTOP-07`. | Can the approved account reach the controller? |
| **3. Egress / Callback** | The approved account reaches the training controller. | Can the controller communicate with approved listener `10.10.24.19`? |
 Observed Path
Path so far:
TBFC-LAPTOP-07
    -> approved test-grid-operator account
    -> GRID-TRAIN-01
    -> approved listener 10.10.24.19

## Key learnings
1.Testing only becomes useful when the owner can see what was demonstrated and what to do about it. A concise security finding usually carries five parts:

Finding: the weakness or behaviour that was demonstrated.
Evidence: the observation that supports it.
Impact: what could happen if the weakness were misused.
Recommendation: a practical action that would reduce the risk.
Limitation: what the assessment did not test or prove.
2.Technical capability is not permission; written authorisation is required.
3.The goal, scope, exclusions, and stop condition must be understood before testing.
4.Reconnaissance is the information-gathering step before active testing.
5.Evidence should determine the next question and the next action.
6.Never add an out-of-scope production target without explicit written approval.

