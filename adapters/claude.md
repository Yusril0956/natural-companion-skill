# Claude Adapter

## Recommended setup

1. Put the full skill directory in a ZIP archive or use the supported custom-skill upload route in Claude.
2. Keep `CORE_PROMPT.md` in persistent project/account instructions or the equivalent instruction surface so the persona applies across ordinary turns.
3. Upload the `natural-companion` skill for deeper rules and references when the interface supports custom Agent Skills.
4. Check skill status and execution/code settings required by the current Claude product before use.

## Important behavior distinction

Claude Agent Skills use progressive disclosure: metadata is available for skill discovery, while the main `SKILL.md` body is loaded when the skill is triggered. This is useful for reusable guidance but may not guarantee that the full companion behavior is active on every unrelated turn. Keep the short core prompt persistent.

## Validation

Use the same test prompts in `tests/test-cases.md` as on other platforms. Specifically check whether Claude begins casual replies with unnecessary framing or overuses structured lists. If so, strengthen the persistent instruction rather than merely expanding the reference files.
