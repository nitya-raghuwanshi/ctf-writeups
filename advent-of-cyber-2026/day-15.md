# Advent of Cyber 2026 Day 15: Who Turned Out the Lights
**Date**: 2026-12-17
**Time spent**: 45 min
**Platfrom**: TryHackMe

## Goal

Find where the GET Bandits are hiding by analysing their network traffic using a graphical tool called Wireshark.

## Concepts

1. **Packet:** Every time one computer sends data to another, the data is broken up into small packets. Each packet contains a source address, a destination address, and a protocol tag.
2. **Wireshark:** A graphical tool used to analyse network traffic. It shows each packet's tagged protocol directly in its listing.
3. **PCAP (Packet Capture):** A file that stores packets that crossed a network during a given time frame.

## Investigation

1. **Start:** Started the VM, opened the artefacts folder, and opened `blackout.pcapng` in Wireshark.
2. Wireshark opens with three sections: the Packet List, Packet Details, and Packet Bytes panes.
3. **Lead 1:** Too much traffic to inspect packet by packet, so applied a display filter to cut the noise: http
   (shows only web traffic)
4. **Lead 2:** Found a request flagged as "unauthorised" in the Info column. Right-clicked it → **Follow → HTTP Stream** to read its full contents, and found the User-Agent header:
   Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36
   This identifies the program/browser that sent the request.
5. Right-clicked the HTTP layer in the Packet Details pane → **Authorization** → found the credentials. The `Authorization` header is what carries login credentials in an HTTP request, often encoded in Base64.
6. Opened the recent /checkin file to find the flag.

*(Flag redacted)*

## Where I Got Stuck

1. **Confusion:** If PCAP captures packets, how do they still reach their destination? — Resolved: PCAP doesn't intercept the original packet; the capturing tool reads and saves a *copy* of each packet as it passes, while the original continues to its destination unaffected.
2. **Filtering through many HTTP packets:** Checked each packet's Info column, which flagged entries like "Blackout" and "Unauthorised" directly, making it easier to spot the relevant ones.
3. **Choosing which stream to follow for the flag:** Since packets are listed in chronological order, I checked the Info column for the final "check-in" request and followed that stream to find the flag.

## Learning

1. How packet filtering works in Wireshark (`http`, `http.request.uri == "..."`, etc.).
2. How credentials are often sent Base64-encoded in HTTP `Authorization` headers — not encrypted, just encoded, so they can be easily decoded if intercepted.
3. How to cut through irrelevant traffic and focus only on packets relevant to the investigation.

