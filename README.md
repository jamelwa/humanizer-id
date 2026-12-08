# humanizer-id

An agent skill for rewriting Indonesian and bilingual (Indonesian + English tech/business) text so it reads naturally. It removes common AI writing patterns, stiff translationese, bureaucratic filler, and forced slang while preserving facts, numbers, and tone.

## Tone Presets

- `work-polite` *(default)*: semi-formal, polite office Indonesian (`saya / kita / Anda`) for decks, 1-on-1s, and work emails.
- `exec-crisp`: short, active, decision-focused copy for executive slides and proposals.
- `formal-id`: clean EYD/KBBI without bureaucratic padding for SOPs, reports, and academic docs.
- `casual-team`: warm, consistent (`aku / kita / kamu`) for team chats and internal notes, without cringe slang.
- `bilingual-tech`: natural Indonesian paired with everyday English engineering terms, minus marketing buzzwords.

## Comm-Style Proposals

When drafting a team chat, review, or feedback message without a fixed channel (or when asked to propose comm styles), the skill offers 2–3 ready-to-send options (1-on-1 casual chat, group thread / RFC comment, and quick ping), each following the same humanizer rules, then lets you pick or tweak pronouns/length.

## Install

Using the [skills.sh](https://skills.sh/) CLI:

```sh
npx skills add jamelwa/humanizer-id
```

Or copy the folder into your agent's skills directory:

- **Antigravity / Gemini:** `~/.gemini/config/skills/humanizer-id/` (or `.agents/skills/humanizer-id/` per repo)
- **Claude Code:** `~/.claude/skills/humanizer-id/`
- **Pi:** `~/.pi/agent/skills/humanizer-id/`

## Files

- `SKILL.md`: core instructions, tone presets, bilingual rules, 3-pass workflow, and validation checklist.
- `references/id-ai-tells.md`: catalog of Indonesian and bilingual AI-writing tells, examples, and false-positive exceptions.
