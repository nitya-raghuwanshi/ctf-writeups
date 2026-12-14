# Advent of cyber Day 13: Neighbourhood Watch
**Date**: 2026-12-14 | **Time**: 30 mins | **Platform**: TryHackMe

## Goal
Understand What SOC is? And analyse how firewall checks the connection against its rules and Allows or Blocks a network.

## Concepts
1. SOC: Security Operations Centre is a team of IT professionals responsible for monitoring,
   preventing , detecting , investigating, and responding to threats within a company’s network and systems.
2. A network connects devices so they can exchange information. Every time one device talks to another,
    the record has two ends we care about: the source is where the activity started, and the destination is where it was going.
3. Event: A single thing happend.
   Log: Stored record of one or more events.
4. Where do logs come from?
   i) *Host Sources*: Devices Themselves (What Happened)
   ii) *Network Sources*: Sit between devices watch over traffic (What travelled)
5. A agent in each device -> Central Platform (SIEM)  Every device sends its records inward to the SIEM in the middle,
    and the SIEM lines them up in one common format and stores them together so they can be compared.
   This gathering step is called log collection, or ingestion.
6. Once the logs sit in one place, the SIEM correlates them and runs detection rules across them.
    A rule describes activity worth a person's attention, When a rule matches, the SIEM raises an alert.

## Investigation
1. Start: McSkidy's note records three things:
The affected asset: GRID-TRAIN-01
The useful observation: it contacted an unapproved destination three times before its heartbeat stopped
The next action: escalate for further investigation

2. Complete the steps of investigation and make correct decisions regarding the scenario.
   when to raise an alert, when to escalate for investigation
    (Flag Redacted)


## Key Takwaways
1. A firewall checks each connection attempt against an ordered list of rules. For every connection, it typically looks at:

- **Source** (where the traffic came from)
- **Destination** (where it's going)
- **Port/protocol** (what kind of traffic it is)
2. How SIEM works on principle of connect and correlate.
3. Not every alert is an incident hence analysis is very important.

