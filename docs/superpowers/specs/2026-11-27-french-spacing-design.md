# Correct French spacing in `ai-a-journey.adoc`

## Scope

Apply typographic corrections only to
`content/fr/posts/ai-a-journey.adoc`.

## Rules

- Use U+202F NARROW NO-BREAK SPACE before `:`, `;`, `!`, and `?`.
- Replace ordinary ASCII spaces before those characters.
- Replace U+00A0 NO-BREAK SPACE before punctuation with U+202F.
- Do not change punctuation in URLs, front matter, code spans, or AsciiDoc markup.

## Validation

- Inspect the complete diff for `content/fr/posts/ai-a-journey.adoc`.
- Verify there are no ordinary ASCII or U+00A0 spaces immediately before
  `:`, `;`, `!`, or `?` in the article body.
- Build the Hugo site if local dependencies are available.
