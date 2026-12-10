# Day 9: IDOR (Insecure Direct Object Reference)

**Room:** Advent of Cyber 2026, Day 9
**Platform:** TryHackMe
**Focus:** Why changing an identifier in a URL can expose another user's data, and why hiding the identifier doesn't fix it

## Overview

An IDOR happens when a website uses an identifier from the request, such as a number in the URL, to fetch a record, and does not check whether the logged-in user is allowed to access that record. The room uses a subscriber portal to show how a logged-in user can read another user's private data just by changing one parameter.

## Concepts

- **URL parameters:** the part of a web address after `?` tells the page what to display. Each parameter is a name and value pair, such as `user_id` and its value.
- **Authentication vs authorisation:** authentication confirms who you are (logging in). Authorisation confirms whether you are allowed to access a specific item. IDOR happens when the second check is missing.
- **Enumeration:** systematically trying a range of identifiers. Attackers can script this to pull many records quickly.
- **Encoding is not protection:** Base64 and similar encodings are easily reversed, so they hide nothing.
- **Random identifiers:** reduce guessing, but do not fix the flaw. A leaked identifier still grants access.
- **Server-side enforcement:** the check has to run on the server, because anything enforced only in the browser can be bypassed.

## Why it happens
The application confirms the user is logged in, then trusts the identifier in the request to decide which record to return. Being logged in is treated as permission to see every record.

## Defensive takeaways
- On every request for a record, verify on the server that the record belongs to the logged-in user or that they have explicit permission.
- Do not rely on hidden, encoded, or random identifiers as access control.
- Test for IDOR during development, including by requesting other users' records with a normal account.
- Monitor logs for one account requesting many different record identifiers in quick succession, which can indicate enumeration.

