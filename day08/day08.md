# Day 8: Hidden Pages and Directory Brute-Forcing

**Room:** Advent of Cyber 2026, Day 8
**Platform:** TryHackMe
**Focus:** How websites are organised on a server, why unlinked pages still exist, and how attackers find them

## Overview

A website is a set of folders and files on a web server. The homepage is one file, and other pages are other files or folders. Not every path is linked from the public site, but an unlinked path still responds if someone requests it directly. This room covers why those paths exist and how a tool can discover them automatically.

## Concepts

- **Web server structure:** each page or section of a site corresponds to a file or folder on the server.
- **Unlinked paths:** admin logins, backup files, and forgotten settings files are often not linked from the homepage, but they still work if their address is known.
- **Directory brute-forcing:** a tool tries many candidate folder and file names and reports which ones respond. Gobuster is a common example.
- **Wordlists:** lists of likely names, such as `admin`, `login`, and `backup`. Security professionals maintain large, ready-made wordlists.
- **Dictionary attack vs pure brute-force:** a dictionary approach tries the most likely names first, which is faster and works often in practice. Pure brute-force tries every possible combination, which is slower but eventually exhaustive.

## Why this matters

Obscurity is not security. If an admin panel or backup file is reachable, it is findable, and a scanner will find it quickly. Protection has to come from authentication, access control, and removing files that no longer belong on the server.

## Defensive takeaways
- Put authentication in front of admin panels and sensitive areas.
- Remove backup and leftover files from public directories.
- Monitor for scanning activity. A brute-force tool produces many rapid requests to paths that don't exist, which is a recognisable pattern in web server logs.
- Restrict which paths are reachable from the internet where possible.

