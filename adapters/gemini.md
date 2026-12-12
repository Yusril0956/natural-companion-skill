# Gemini Adapter

## Recommended setup

1. Prefer the open `SKILL.md` import flow in Gemini in Chrome when it is available in the user's account and region.
2. Import the skill folder/package or create a skill from `SKILL.md`, then add the relevant reference files if the interface supports them.
3. Keep `CORE_PROMPT.md` in the persistent instructions for the custom assistant/agent surface being used, if available.
4. If the Gemini app surface has not received the Skills workflow, use its currently available custom-instruction or Gem-like configuration as a fallback and attach the reference files as knowledge where supported.

## Availability note (checked 2026-12-12)

Google announced on 2026-12-10 that Gemini in Chrome supports importing and downloading skills in the open `SKILL.md` format, adding reference files, and automatic skill use; the update is rolling out on Chrome desktop. Availability may differ by account, region, and Gemini surface. Do not assume Gemini in Chrome Skills and the Gemini mobile/web app have identical feature sets.

## Validation

Check that slang is not overused, that emoji meanings are not treated as universal, and that simple chat replies do not turn into polished multi-section essays. Use `tests/test-cases.md`.
