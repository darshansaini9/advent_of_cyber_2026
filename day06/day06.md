# Day 6: Large Language Models in Security

**Room:** Advent of Cyber 2026, Day 6
**Platform:** TryHackMe
**Focus:** How LLMs generate text, how they support security work, and their limits

## Overview

The room explains how large language models (LLMs) produce text and how security teams can use them for email analysis and research. It also covers the main risk: LLMs can produce confident, fluent answers that are wrong. The same technology that helps defenders can be used by attackers to write convincing phishing messages at scale.

## Concepts

- **Next-token prediction:** an LLM predicts the most probable next token (roughly a word or part of a word), adds it to the text, and repeats. It predicts rather than understands.
- **Training data:** models learn patterns from very large collections of text, which is why they can imitate professional writing.
- **Transformers:** the architecture behind modern LLMs. Unlike older systems that read left to right, transformers consider the whole input together, which helps keep long text consistent.
- **Hallucination:** an LLM can produce text that sounds correct but is false, such as a nonexistent phone number or policy. This is a side effect of how the technology works, not a bug that will simply disappear.

## Using LLMs in security work

- **Email analysis:** an assistant can review an email and point out red flags such as sender mismatches, suspicious links, and urgency. Well-trained models can be strong at this, but their output should still be verified.
- **Multi-stage research:** start with a broad question, then narrow down. Understanding the system first helps you ask better follow-up questions and spot errors.
- **Internal knowledge:** LLMs can be connected to documents, email, and chat tools, so answers can draw on an organisation's own material.

## Risks

- Hallucinated answers can look authoritative.
- Overtrusting AI without understanding the topic is risky.
- Attackers can use the same technology to write personalised phishing at scale, which removes the old giveaway of mass-sent, identical emails.

## Takeaways
- LLMs predict likely text. They do not verify facts.
- Use them to speed up analysis, then check the results against reliable sources.
- Multi-stage prompting produces better answers than jumping straight to the final question.
