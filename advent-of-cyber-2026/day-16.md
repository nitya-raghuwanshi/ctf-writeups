# Advent Of Cyber Day 16: Footprints in the snow
**Date**: 2026-12-17
**Time spent**: 45 min
**Platform**: TryHackMe

## Goal
The GET bandits have broke into a forgotten server, Our aim is to nvestigate the login attempts, understand how attackers break into systems, and recover the credentials they used.

## Concepts
**SSH**: It is a cryptographic network protocol used to operate network services securely in an unsecured network.
It encrypts data using cryptographic algorithms.
When someone connects through SSH, the server asks for proof of identity. This process is called authentication.
Connecting to a ssh server in linux: `ssh` command tells which account to use and which server to contact.
Authentication methods:
1. Password Authentication: By typing a password that you know, easier to crack.
2. Key Authentication: using a piar of keys (private and public) private key should match the public key stored in the server
   The `-i` option tells the SSH client which private key file to use.
**Brute-force attack**: It is a method where an attacker attempts many possible passwords or keys until they discover the correct one.

**SSH brute force attacks**: Require: Target server running the SSH service, Username of account, List of possible passwords. A tool named Hydra is used to automate these attacks.
```bash
hydra -l username -P passwords.txt ssh://server_ip
```

## Investigation 
1. **Start**: Connect to the compromised host using the given password.
2. Run `id` command to display user and group identity information for the current user. (UID obtained).
3. **Lead 1:** Read the authentication logs to investigate SSH activity:
   ```bash
   cat /var/log/auth.log.1
   ```.
4. **Lead2**: Using grep command find the userids and time when password was traced.

## Key Takeaways
1. SSH exploitation gives an attacker access to the real account of the system.
2. Brute force attacks are automated using a tool named HYDRA.
3. `grep` tools helps to find lines with matching keywords in a file.
4. Repetitive login attempts from a same source IP address is a sign of brute force attack.
