# Day 3: Phishing Analysis

**Room:** Advent of Cyber 2026, Day 3
**Platform:** TryHackMe
**Focus:** Recognising phishing emails by checking the sender, the destination, and the request

## Overview

Phishing is a scam delivered electronically, usually by email, that persuades a person to click a link, enter a password, or approve a payment. It targets human judgment rather than software, which makes it a form of social engineering. The room has you review a series of emails in an inbox and decide, for each one, whether it is real or a phish.

## Persuasion levers

Phishing emails usually pull on one or more of these:
- **Authority:** the message appears to come from someone in charge, such as an employer or IT team.
- **Tempting offer:** a reward or gift that lowers the reader's guard.
- **Urgency:** a deadline that pushes the reader to act before checking.

## Red flags

1. **Real sender versus display name.** The display name is just a label anyone can set. Expand the sender to see the actual address.
2. **Lookalike domains.** Attackers register domains that look correct at a glance, such as swapping `l` for `I`, adding a word, or dropping a letter.
3. **Masked links.** The text of a link can differ from its real destination.
4. **Urgency and pressure.** Real organisations rarely require action within minutes.
5. **Generic greetings.** "Dear Customer" can indicate a mass-sent message.

Good grammar is no longer a reliable sign of legitimacy, since attackers can use AI to write polished messages.

## Checking a link safely

- **Desktop:** hover over the link and read the destination in the bottom corner of the browser.
- **Mobile:** press and hold the link to preview the address.

If the destination does not match the text or the expected domain, do not click.

## Verification workflow

1. **Verify the source:** check the real sender address.
2. **Verify the destination:** preview links without clicking.
3. **Verify the request:** if the request is unexpected, confirm it through a second channel you already trust, not contact details inside the message.

If any check fails, do not click. Report the email and confirm through another channel.

## Takeaways
- Judge the sender and the destination, not the tone or the grammar.
- Urgency is a reason to slow down.
- A legitimate email can still sound alarming, and a flawless email can still be a fake.
- Some phishing comes from a genuine address after an account has been compromised, so unexpected requests still need a second check.

## Reflection
Write this section in your own words. Describe which red flag you found most useful and why, and how you would handle a suspicious email at work.
