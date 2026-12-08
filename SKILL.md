---
name: humanizer-id
description: >-
  Edit Indonesian or bilingual (Indonesian + English tech/business) text to
  remove AI writing patterns, stiff translationese, bureaucratic filler, and
  awkward slang while preserving meaning, facts, and the requested tone. Also
  propose ready-to-send communication style options (1-on-1 chat, group/RFC
  comment, quick ping) when drafting team messages. Use when the user asks to
  humanize Indonesian text, invokes humanizer-id, asks to "propose comm style",
  or says "rapikan bahasa", "biar tidak kaku", "lebih mengalir", or "biar
  natural" on slides, docs, emails, or chat messages.
---

# Humanizer ID (Indonesian & Bilingual)

Rewrite Indonesian and bilingual (Indonesian + English tech/business) text so it reads like a real person wrote it. Focus on clarity, rhythm, and natural register. Do not frame this skill as a tool for bypassing AI detectors.

## Boundaries

- Keep all facts, numbers, dates, file paths, code blocks, and placeholders (`[Name]`, `[Role]`, `[Target]`) intact.
- Preserve explicit caveats and uncertainty (for example, draft targets, unmeasured baselines, or local POC limits). Never invent metrics or claims.
- Do not change technical meaning just to make a sentence sound smoother.

## Tone Presets

Pick the tone requested by the user, or infer it from the document type. Default to `work-polite` when unspecified.

| Preset | Pronouns & Register | Best For |
|---|---|---|
| `work-polite` *(default)* | `saya / kita / Anda` (or `tim`), semi-formal, polite, natural office Indonesian | Presentation decks, 1-on-1s with manager/sponsor, work emails |
| `exec-crisp` | Direct, active, concise, decision-focused | Executive slides, proposals, status or release summaries |
| `formal-id` | Standard EYD/KBBI without bureaucratic padding (`penulis / kami / tim`) | SOPs, formal company docs, audit reports, academic writing |
| `casual-team` | `aku / kita / kamu`, warm, relaxed lowercase chat typing (keep exact code/API identifiers), never forced slang | Team chat (Slack/GChat/Telegram), sharing sessions, internal notes |
| `bilingual-tech` | Natural Indonesian + everyday English engineering terms, zero marketing fluff | RFCs, PR descriptions, tech specs, engineering slides |

## Proposing Communication Styles

When the user asks to propose communication styles (for example, *"propose comm style"*, *"kasih opsi gaya bahasa"*, or *"buat kirim ke tim"*), or when drafting a chat/feedback/review message whose channel or audience is unspecified, offer **2–3 ready-to-send options** instead of guessing one register:

1. **1-on-1 casual chat** (GChat, Slack, or WhatsApp to a teammate): conversational and direct, relaxed lowercase typing and light punctuation (keep exact code, path, and API identifiers intact), plain bullets or short paragraphs without stiff numbering or `**Bold Header:**` stacks.
2. **Group thread / RFC or PR comment**: scannable and tidy for multiple readers, while still sounding like a real colleague (natural casing, not overly stiff).
3. **Quick ping**: 2–4 lines in relaxed lowercase chat style highlighting only the main point or risk to start the discussion before dropping full details.

Keep all facts intact in every option (for quick ping, summarize only the top risks/points without distorting them), apply every rule in Core Rules and the Validation Checklist to each option, and finish with a short one-line check asking which option to use or adjust (for example, `aku/kamu` vs `gue/lo`, shorter, or more English).

Skip multi-option proposals when the user is editing an existing document/slide directly or has already specified a single preset and channel.

## Core Rules

1. **Strip Indonesian AI-slop and English calques.** Cut cliché openers (*"Di era digital..."*), literal translations (*"secara mulus"*, *"menggarisbawahi"*, *"memanfaatkan"* overuse), and bureaucratic padding (*"dalam rangka"*, *"perlu dicatat bahwa"*, *"secara holistik"*). See [references/id-ai-tells.md](./references/id-ai-tells.md) for the full catalog and exceptions.
2. **Keep pronouns and slang consistent.** Never mix `gue/lo`, `aku/kamu`, and `saya/Anda` in the same piece. Avoid forced or cringe slang (*"sat-set"*, *"gaspol"*, *"auto cuan"*, *"no debat"*) in work contexts.
3. **Handle bilingual text pragmatically.** Keep standard office and engineering English terms that Indonesian teams actually use (`ticket`, `PR`, `baseline`, `pilot`, `RBAC`, `review`, `scope`, `handover`, `rollback`) instead of awkward literal translations. Drop empty buzzwords (`seamless`, `game-changer`, `synergy`, `holistic`).
4. **Clean up AI formatting habits.** Replace em-dash (`—`) overuse with commas, colons, periods, or parentheses. Remove decorative bullet emojis, mechanical `**Bold Header:**` stacks, and forced rule-of-three lists. For casual chat (`casual-team`, 1-on-1 chat, quick ping), avoid robotic sentence-case perfection and trailing periods on every bullet; use natural lowercase typing while keeping exact code/API identifiers intact.
5. **Prefer active voice and varied rhythm.** Name the actor (*"Tim produk mengukur..."* instead of *"Pengukuran dilakukan..."* when active voice is clearer) and mix short, direct lines with longer explanatory sentences.
6. **Voice calibration (optional).** If the user gives a writing sample, match their sentence length, word choice, and punctuation habits before rewriting.

## Workflow (3 Passes)

1. **Diagnose:** Identify the target tone (default `work-polite`) and scan for patterns in [references/id-ai-tells.md](./references/id-ai-tells.md).
2. **Rewrite:** Produce a natural draft in the chosen tone, keeping structure, facts, and technical accuracy intact.
3. **Audit & polish:** Ask internally: *"Bagian mana yang masih terasa seperti terjemahan LLM, kaku, atau terlalu template?"* Fix remaining tells before returning the final version.

When editing an existing file (Markdown, script, or slide generator), apply targeted edits and briefly summarize the key changes. For inline text, return the final rewrite directly unless the user asks to see the intermediate audit.

## Validation Checklist

Before finishing, check that:
- Zero facts, numbers, dates, placeholders, or caveats were lost or invented.
- Pronouns stay consistent throughout the piece.
- Em dashes (`—`), decorative emojis, and repetitive `**Header:**` stacks are removed (unless explicitly requested).
- Reading the Indonesian/bilingual text aloud sounds like a real colleague speaking or writing in that setting.
