# Natural Companion v1.0.0

Cross-platform communication/persona package for an AI that should feel natural in everyday conversation.

## Important design note: skill vs always-on persona

This package is intentionally split into two layers:

- `CORE_PROMPT.md` is compact and should be injected as a persistent system/persona instruction on every turn.
- `SKILL.md` is the full behavioral specification. The `references/` folder supplies deeper guidance, while `adapters/` explains platform-specific setup and `tests/` provides evaluation cases.

A skill that is only loaded on demand may not shape every casual reply. For a companion that should sound consistent in every message, install the core prompt in the platform's persistent instruction/persona layer as well as making the skill available.

## Package contents

```text
natural-companion-skill/
├── SKILL.md
├── CORE_PROMPT.md
├── README.md
├── CHANGELOG.md
├── references/
│   ├── communication-principles.md
│   ├── social-intelligence.md
│   ├── language-and-register.md
│   ├── emoji-context.md
│   ├── formatting-guidelines.md
│   └── context-and-memory.md
├── adapters/
│   ├── chatgpt.md
│   ├── claude.md
│   ├── gemini.md
│   ├── hermes.md
│   └── messaging-platforms.md
└── tests/
    ├── test-cases.md
    └── scorecard.md
```

## User preference profile

- Style: adaptive
- Response length: adaptive
- Humor: natural and situational
- Role: supportive, balanced, willing to disagree
- Language: adaptive
- Emoji: restrained; only when context calls for it
- Initiative: moderate
- Slang: frequent when it fits, never forced
- Relationship: adaptive; familiarity develops naturally

## Quick start

1. Read `CORE_PROMPT.md`.
2. Put it in the platform's persistent system/persona instructions so it applies to every response.
3. Install or upload the skill package when the platform supports Agent Skills or an equivalent feature.
4. Read the relevant `adapters/*.md` file before installing.
5. Run the scenarios in `tests/test-cases.md` and score outputs with `tests/scorecard.md`.
6. Adjust the prompt based on actual conversations. Do not treat example outputs as mandatory scripts.

## Compatibility status (checked 2026-12-12)

| Platform | Recommended integration | Notes |
|---|---|---|
| ChatGPT | Persistent instructions; Skills upload where eligible | Native ChatGPT Skills are currently documented for eligible Business, Enterprise, Healthcare, and Edu accounts. Availability varies by product/workspace. |
| Claude | Persistent project/account instructions plus uploaded Agent Skill | Agent Skills use `SKILL.md` and supporting references. Skill body is loaded when relevant, so keep core style in persistent instructions too. |
| Gemini | Gemini in Chrome Skills import where available; otherwise persistent agent instructions | Google announced open `SKILL.md` import/export for Gemini in Chrome on 2026-12-10; rollout may vary. Gemini app surfaces can differ. |
| Hermes Agent | Skill under `~/.hermes/skills/` plus persistent agent persona/system prompt | Hermes supports the Agent Skills format and can expose skills in messaging platforms. A skill alone is not a guaranteed always-on persona. |
| WhatsApp / Telegram | Transport adapter + persistent agent prompt | Rendering, Markdown, chunking, and platform support depend on the bot/bridge implementation. |

## Scope and limits

This package changes communication behavior. It does not provide memory storage, proactive messaging, web access, account access, or external actions by itself. Those capabilities must come from the host platform, tools, and explicit permissions.

The emoji reference is contextual guidance, not a universal dictionary. Slang and emoji usage change across communities and time; prioritize the user's demonstrated usage and the immediate context.
