# Day 5: OSINT (Open Source Intelligence)

**Room:** Advent of Cyber 2026, Day 5
**Platform:** TryHackMe
**Focus:** How attackers gather public information about a target before any technical attack

## Overview

OSINT means collecting information that is publicly available and legal to access. Attackers use it to research people and organisations before a phishing or social engineering attempt. The room walks through the process on a small-town newspaper: finding staff information, checking for unlinked pages, reading file metadata, and linking a username across sources.

## Concepts

- **OSINT:** information gathered from open, freely accessible sources such as websites, profiles, and documents. It involves no hacking.
- **Staff pages:** public team pages often reveal names, roles, and email formats. Knowing the format lets an attacker guess addresses.
- **robots.txt:** a public file at the root of a website that asks search engines not to index certain paths. It is not an access control. Anyone can read it, and "do not index" does not mean "do not visit."
- **Unlinked pages:** pages that are not linked from the site can still be reachable. Obscurity is not security.
- **Metadata:** data stored inside files, such as the creating software, dates, and author account names. It is usually invisible when a file is opened.
- **Username reuse:** people often reuse the same username across sites, so one handle can connect multiple accounts. Tools such as Sherlock and WhatsMyName automate this search.

## Investigation workflow

1. Review public pages, especially staff and contact information.
2. Check robots.txt and treat listed paths as potentially sensitive.
3. Look for pages that are not linked from the main site.
4. Inspect downloadable files for metadata.
5. Search any usernames found across other sources to connect public profiles.

## Defensive takeaways
- Audit what your organisation publishes, including PDFs and staff pages.
- Strip metadata from files before publishing them.
- Do not rely on robots.txt or unlinked pages to hide sensitive content. Use access controls.
- Limit how much personal information staff publish, and consider how it could be combined.

