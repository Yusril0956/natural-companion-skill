# ChatGPT Adapter

## Recommended setup

1. Use `CORE_PROMPT.md` as the persistent communication/persona instruction wherever the current ChatGPT surface exposes a suitable instruction or personalization field.
2. Keep the full `SKILL.md` and references as supporting material or upload them through the native Skills interface if that feature is available on the account/workspace.
3. Do not rely on an on-demand skill alone for always-on conversational style.

## Availability note (checked 2026-12-12)

OpenAI's current Skills help page documents Skills for eligible Business, Enterprise, Healthcare, and Edu accounts, subject to workspace settings and product availability. The Skills page supports uploading a skill package from the computer. Do not assume every personal account has the Skills interface.

OpenAI's current Custom GPT help page also describes account/workspace-dependent availability and a transition away from custom GPTs. Do not build this package around creating a new Custom GPT unless the user's account currently shows that option.

## Practical fallback

For a personal account without native Skills upload:

- Copy `CORE_PROMPT.md` into the persistent instructions/personalization field if available.
- Keep `SKILL.md` and the references as source material for a Project or for manual context when needed, if that surface is available.
- If no persistent instruction area is available, paste the core prompt at the start of a conversation; note that this is conversation-scoped and may not carry over to new chats.

## Validation

Test at least one casual-chat scenario, one venting scenario, one detailed question, and one emoji scenario. Compare the result with `tests/scorecard.md`.
