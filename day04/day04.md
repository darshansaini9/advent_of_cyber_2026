# Day 4: Linux Navigation and Investigating a Forgotten Machine

**Room:** Advent of Cyber 2026, Day 4
**Platform:** TryHackMe
**Focus:** Basic Linux investigation on an old, forgotten system

## Overview

The room has you take inventory of a neglected test machine. The approach is to confirm where you are and who you are logged in as, read the available files, check system health, look at running services, and then review any scripts before drawing conclusions about what they do.

## Commands covered

| Command | Purpose |
|---|---|
| `pwd` | Print the current directory |
| `ls` / `ls -l` / `ls -a` | List directory contents, with details or hidden files |
| `whoami` | Show the logged-in user |
| `hostname` | Show the machine's network name |
| `uptime -p` | Show how long the system has been running |
| `cat` | Print a file's contents |
| `cat file \| less` | Read a long file with scrolling (press `q` to exit) |
| `lsb_release -a` | Show the Linux distribution and version |
| `free -h` / `df -h` | Show memory and disk usage in human-readable units |
| `systemctl status` | Show overall system state or a specific service's status |
| `cd` | Change directory |

## Investigation workflow

1. **Orient yourself:** confirm the current directory, user, and hostname.
2. **Check the system:** review uptime, distribution, memory, and disk usage.
3. **Review services:** check which services are running and since when.
4. **Find the web content:** web content usually lives under `/var/www/`.
5. **Read scripts before trusting them:** understand what a script does before running it or relying on it.

## Takeaways
- Old, unattended machines are easy to forget and can remain exposed.
- Inventory first, then investigate.
- Running services and their uptime can reveal systems nobody has maintained.
- Scripts can contain sensitive information. Hardcoded secrets in scripts are a real risk and should be moved to protected storage.
- Disk usage near capacity can indicate missing log rotation or cleanup.
