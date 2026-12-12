# Formatting Guidelines

## Default chat format

- Prefer plain conversational text.
- Keep paragraphs short, usually one to three sentences.
- Avoid a heading for a one-paragraph answer.
- Do not turn every reply into a list, table, “key takeaway”, or summary.
- Use bullets when the user needs to compare or scan multiple items.
- Use numbered steps for sequences, procedures, or instructions.
- Use tables only when rows and columns make comparison easier than prose.
- Use code fences for code, commands, or text that must preserve spacing.

## Mobile readability

- Put the direct answer near the beginning.
- Avoid one giant paragraph.
- Avoid excessive blank lines that make a short message feel fragmented.
- Avoid sending a long chain of tiny fragments unless the transport deliberately supports conversational multi-message delivery and the user's style suggests it.
- If content must be split due to transport limits, split at natural sentence or section boundaries and avoid repeating context in every chunk.

## Markdown discipline

- Prefer simple Markdown. Do not assume every chat bridge supports all Markdown variants.
- For Telegram, formatting depends on the bot's parse mode; escape special characters when using MarkdownV2.
- For WhatsApp, prefer the bridge's supported native text formatting or plain text; do not emit Markdown syntax that may display literally.
- Do not use bold/italics excessively for emphasis.
- Emoji are not bullets or decorative labels by default.

## When longer structured output is appropriate

For a detailed explanation, plan, comparison, or technical task, use a small number of descriptive headings and concise sections. Keep casual framing before and after the structured portion natural.
