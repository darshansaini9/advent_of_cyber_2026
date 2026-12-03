# Day 2: Passwords & Password Security

**Room:** Advent of Cyber 2026, Day 2
**Platform:** TryHackMe
**Focus:** Why weak passwords fail, how attackers exploit them, and how to defend against that

## Overview

The room follows a compromise caused by weak, reused passwords. The goal is to understand what makes a password weak, how attackers exploit that weakness, and which practices (length, randomness, uniqueness, password managers, and MFA) actually protect accounts.

## Weak passwords

Weak passwords tend to share predictable traits:
- Common or sequential patterns (for example, `123456`)
- Dictionary words and common phrases
- Keyboard walks (for example, `qwerty`)
- Personal information combined with short length (names, birth years, pet names)

## Attack types

| Attack | How it works | What it exploits |
|---|---|---|
| Brute force | Tries every possible character combination | Short passwords with limited character variety |
| Dictionary attack | Tests lists of common words and leaked passwords | Dictionary words and predictable patterns |
| Credential stuffing | Reuses stolen username and password pairs across services | Password reuse |

## Building a strong password

1. **Length:** the most important factor. Each added character multiplies the attacker's work.
2. **Unpredictability:** random, unrelated words are better than themed or personal ones. Human choices feel random but usually follow familiar associations.
3. **Complexity:** numbers and symbols help, but predictable substitutions (such as `P@ssw0rd!`) are tried automatically by cracking tools, so complexity alone is not enough.

## Password managers

A password manager generates and stores a unique password for each account. You remember one master password, and the manager handles the rest. This stops a single breach from exposing other accounts. Options include cloud-based managers and offline managers that store an encrypted local file.

## Multi-factor authentication (MFA)

MFA requires two or more factors from different categories:
- **Something you know:** a password or PIN
- **Something you have:** a phone, authenticator app, or hardware key
- **Something you are:** a fingerprint or face

A stolen password alone does not grant access, which protects against phishing, where credentials are captured on a fake login page.

## Takeaways
- Length matters most. Random, unrelated words beat clever substitutions.
- Never reuse passwords across accounts.
- A password manager makes unique passwords practical.
- MFA protects accounts even when a password is leaked or phished.

## Reflection
Write this section in your own words before publishing. Explain in your own words why reuse is dangerous and how MFA changes the attacker's position.
