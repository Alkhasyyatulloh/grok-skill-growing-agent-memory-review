# Growing Agent Memory Review Skill for Grok

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

![Animated demo](demo.gif)


A growing agent memory review skill for Grok that reviews and prunes an agent's growing memory so it improves without hoarding stale facts.

This growing agent memory review is for creators and builders who use Grok and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable growing agent memory review workflow instead of improvising each time.

**Platform:** for Grok  
**Tier:** Overpower (Overpower)

> Independent project for Grok. Not official and not endorsed by Grok.

## What it produces

A complete growing agent memory review deliverable: inventory memories by type and age; flag stale, contradicted, or sensitive entries; consolidate duplicates into dated facts; promotion rules: what becomes long-term; deletion and user-correction workflow.

## Install

To install this growing agent memory review: paste `SYSTEM-PROMPT.md` as a system / custom instruction for Grok, then give your request in the chat. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (agent and its job; memory store description; retention/privacy rules; known wrong/stale facts), then ask it to run the growing agent memory review workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Personal agent memory audit.

Output (shortened):

> Prune and consolidate plan.

See `examples.md` for three worked examples.

## Guardrails

- Exclude secrets and private data from memory.
- Every memory dated; corrections override, not append blindly.

## FAQ

**Is this growing agent memory review official?** No. It is an independent, MIT-licensed skill for Grok, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Linkedin Skill Profile Story Brief Skill for Grok](https://github.com/Alkhasyyatulloh/grok-skill-linkedin-skill-profile-story-brief)
- [Agent Skill Sync Tool Spec Skill for ChatGPT/Codex](https://github.com/Alkhasyyatulloh/codex-skill-agent-skill-sync-tool-spec)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
