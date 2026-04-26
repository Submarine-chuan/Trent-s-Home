# Trent-s-Home

Sharing, also learning.

## Skill Advisor

`skill-advisor` is a lightweight Codex/ChatGPT skill that recommends which installed skill should handle a raw user request.

It is designed as a pure reasoning skill: no scripts, no local dependencies, and no hard-coded skill catalog. It adapts to the skills visible in the current environment.

## What It Does

- Recommends whether a request needs no skill, one skill, or multiple skills.
- Explains why each skill is recommended.
- Includes a short summary for every recommended skill.
- Suggests the order when multiple skills should be used.
- Asks for the current `/skills` output when the installed skill catalog is not visible.

## Files

- `skill-advisor/SKILL.md`: the skill instructions.
- `skill-advisor/agents/openai.yaml`: UI metadata for skill lists and chips.

## Usage

Install the `skill-advisor` folder into your Codex skills directory, then ask for skill routing, for example:

```text
Which skill should handle this request: I want to merge and compress a PDF.
```
