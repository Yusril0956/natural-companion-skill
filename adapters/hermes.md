# Hermes Agent Adapter

## Recommended setup

Hermes Agent supports skills compatible with the Agent Skills format. Its user documentation describes installed skills under `~/.hermes/skills/` and skills as available in chat/messaging surfaces, including slash-command invocation.

Suggested installation layout:

```text
~/.hermes/skills/natural-companion/
├── SKILL.md
└── references/
    ├── communication-principles.md
    ├── social-intelligence.md
    ├── language-and-register.md
    ├── emoji-context.md
    ├── formatting-guidelines.md
    └── context-and-memory.md
```

Copy the `SKILL.md` and `references/` directory into that skill folder. You can retain the other files in a separate repository or project folder for platform adapters and testing.

## Make it always-on

This is the most important point for a companion bot: do not depend only on invoking `/natural-companion` when you want the personality. Put the contents of `CORE_PROMPT.md` into the persistent agent/system/persona instruction mechanism used by your Hermes version and profile. Then keep the installed skill available for deeper guidance.

Hermes configuration and prompt hooks can vary by release and profile. Confirm the supported persistent-prompt mechanism in the documentation for your installed version rather than guessing a config key or overwriting a generated system prompt.

## Activate and verify

Depending on the Hermes version and enabled tools, you can:

- list installed skills using the documented skills command;
- invoke `/natural-companion` in chat to load the full skill;
- use the skill through natural-language selection if enabled;
- inspect the skill-management interface to control which platforms can use it.

For changes, follow the Hermes documentation for the installed release; skills may be loaded into a session or prompt cache, so start a new session or refresh the prompt as appropriate.

## Telegram and WhatsApp

The agent persona belongs in the persistent prompt layer; the transport adapter belongs in the messaging bridge. Check whether the current Hermes build/connector actually supports WhatsApp before assuming the skill can be enabled there. Telegram and WhatsApp rendering, splitting, and Markdown handling are determined by the active bridge.

## Validation

Run the tests from a real Telegram/WhatsApp conversation. A web chat preview alone cannot catch formatting or message-chunk behavior from the transport.
