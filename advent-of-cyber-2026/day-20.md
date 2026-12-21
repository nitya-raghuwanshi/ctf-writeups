# Advent of Cyber Day 20: Casing the Joint
**Date**:2026-12-21
**Time Spent**: 30 min
**Platform**: TryHackMe

## Goal
Find the Channel that the bandits are using to maintain the access to the grid.

## Concepts
Port scanning: To check which ports are open and what network goes through them.
Nmap (Network mapper) : It is a port scanning tool which sends packet to each port and their responses to determine which port is open/closed.
By default, Nmap scans the 1000 most commonly used TCP ports.

## Investigation
1. Start: Began with a basic nmap scan against the grid server. -> Four open TCP ports.
2. Added -p- to the command to cover every possible TCP port
   `nmap -p- ip_address`
3. Lead1: Opened http://10.48.143.162 and inspected the page source and found a notice that says: "grid relay still broadcasting on UDP 40311, kill it later"
4. Added `-sv` to obtain a real service name and version string.
5. Lead2: The GridManager, the grid's own management software, still running on an old version.
6. Used netcat `nc` to connect to port 3000. (flag redacted).
7. Did a UDP scan on grid relay beacon and found 3 ports, knocked on each one in the specific order.
   `nmap -Pn -n -p 24 10.48.143.162 && nmap -Pn -n -p 12 10.48.143.162 && nmap -Pn -n -p 2026 10.48.143.162`
   -pn: skips the host dicovery
   -n: skips DNS resolution
   This is Port Knocking and after successful knocking port 1225 opens. (flag redacted)

## Key Takeaways
1. Nmap does not tell what is running hence we use `-sv`.
2. UDP is connectionless hence it is slower and less definitive than TCP.
3. Port scanning is a firewall to attempting a specific of tries to a closed port so a new port opens.
