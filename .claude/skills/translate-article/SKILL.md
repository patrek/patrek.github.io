---
name: translate-article
description: Translate a blog article of this bilingual Hugo site (patrek.github.io) between French and English, or review an existing translation against its source, then ship it on a branch with a PR. Use this whenever the user asks to translate a post, make the English (or French) version of an article, check or proofread a translation, compare the English and French versions, or asks "how hard would it be to translate my latest article", even if they don't say "skill" or name the file.
---

# Translate or review a bilingual article

The site has French as its primary language (`content/fr/posts/`, locale `fr-ca`) and English as its second (`content/en/posts/`, locale `en-ca`). Hugo pairs translations by **identical filename** in each language folder, so a translation is simply the same filename in the other folder. The author writes in Québec French, in a personal, reflective voice, and the English version should read as if the author had written it in English.

There are two modes. Pick the one that matches the request:

- **Translate**: there is no counterpart yet, so write the first draft.
- **Review**: both versions exist; compare them line by line and propose fixes.

Both modes end the same way: verify the build, then ship if the user asks.

## 1. Find the article

"My latest article" means the most recent `date:` in the front matter among non-trivial posts, not the most recently modified file: stub drafts (a few hundred bytes) also live in the folders. Check `ls -l content/fr/posts content/en/posts` and the front matter `date:` and `draft:` fields, then confirm which article you picked in one line.

Before translating, size the job: word count, format (AsciiDoc with YAML `---` front matter, or Markdown with TOML `+++`), and whether there are code blocks, tables, `include::` or images that need special handling. Prose-only posts are easy; say so.

## 2. Translate

Keep the source's format and front matter delimiters, and write the translation under the same filename in the other language folder.

### Front matter
- Translate `title`, `description` and `summary` (don't add a `summary` the source lacks). Keep `date`, `featured_image`, `toc` and `[params]` identical; a `featured_image` under `/fr/posts/` still works from the English page, so leave it.
- **Tags are per language in Hugo**: French tags left on an English post create French tag pages on the English site. Translate French tags into English (`chiffrement` → `encryption`, `sécurité` → `security`, `multiples instances` → `multiple instances`), reusing tags that existing English posts already have (`grep -h '^tags' content/en/posts/*`). Tags that are already English or proper names stay as they are.
- Set `draft: true` (or `draft = true` in TOML) on a new translation, even if the source is published. The author flips it after reading. Say this explicitly, because merging a PR with `draft: true` publishes nothing.
- The AsciiDoc `= Title` line repeats the translated title.

### Code, links and the source's own problems
- **Copy code blocks byte for byte**, identifiers and placeholders included, so a reader can run exactly what the author tested. If French names or comments inside code would confuse an English reader (`cle_age_1`), propose the rename in your report instead of making it.
- **Point external links to their English page** when one exists and responds (`/fr/` → `/en/` on vendor sites). When the article was first published elsewhere only in French, keep that link and say so: "Originally published (in French) on dev.to".
- **Fix broken markup in the translation** (a Markdown link missing its `(`) and say you did.
- **List what is wrong in the source** in its own section of the report: French typos, broken links, commands or paths that contradict each other. The author will want to fix the French too, and the translator is often the first careful reader since publication.

### Headings
Use Title Case for English headings, as the existing English posts do (`== Externalize Configuration`, `== Multiple Disposable Instances to Provide a Single Service`).

### Cultural references in headings
Section titles may be cultural references (in the first translated article, every section was a French or Québécois song with a credit line and a YouTube link). Translating them literally loses the reference, and swapping in English songs changes the article. What worked:

- Heading: original title, an em dash, then the English translation: `== Le blues du développeur — The Developer's Blues`
- One italic line under the main title explaining the convention, for example: `_Each section of this article is named after a French or Québécois song. I kept the original titles, with an English translation, and a link to listen to each one._`
- Credit lines keep one pattern, author first: `_Luc Plamondon — "Le blues du businessman" (The Businessman's Blues), performed by Claude Dubois — https://…[listen on YouTube]_`. Use English double quotes, never « », and put a long full title in the credit line rather than the heading.
- If an official English title exists, use it (Aznavour's own English version of *Il faut savoir* is *You've Got to Learn*), and mention you checked.
- Keep the source's typography in headings (a curly ’ in `J’ai` stays curly).

### Voice and meaning
These are the slips that came up in review. Each one keeps the English accurate to what the author meant:

- **Keep the author's hedges.** *De façon caricaturale* means "this is an oversimplification", not "to put it bluntly". Rendering a hedge as a blunt statement makes the author claim more than they did. Prefer "oversimplifying a bit".
- **Keep personal markers.** *Ça m'a été très utile* is "it was very useful **to me**". Dropping "to me" turns a personal story into a general claim.
- **Don't swap a domain term for a nearby one.** *Cas d'utilisation* is use cases or usage scenarios, not "test cases".
- **Watch connotations.** *Odeur* (of code) is neutral in French; "smell" in English evokes "code smell", which is always negative. Use "a certain feel".
- **Québec idioms**: translate the meaning (*la poutine* means grunt work) and flag in your report that the local flavour was lost, so the author can choose to keep the word with a gloss.
- **Additions are allowed when they clarify.** "Oral tradition" for *une sorte de tradition* was kept because English "tradition" alone sounds like ritual, and "oral" sets up the storytelling comparison that follows. Mention any such addition so the author can decide.

### English mechanics
- Canadian spelling to match `en-ca`: behaviour, centre, travelled, realize.
- Uncountable nouns take no article: "expertise", not "an expertise".
- French italicizes English loanwords (_chat_, _prompt_, _user story_, _auto-complete_). In English they are ordinary words, so drop the italics. Keep italics only on technical terms of art the reader may not know (_frontier_ models, _harness_).
- Spell a compound term one way everywhere, front matter included ("autocomplete" in both the summary and the body).

### Disclosure
If the source ends with a `[NOTE]` about AI use, keep it and add: "The English version was translated with the help of AI."

## 3. Review an existing translation

Read both files in full, then report findings with line numbers in the translation, grouped and ordered:

1. **Meaning**: anything that changes what the author says (hedges, personal markers, domain terms, connotations, additions).
2. **Wording**: idiom, grammar, awkward phrasing.
3. **Formatting**: italics, quotes, credit-line consistency, spelling consistency, typography.

For each finding quote the current text, the French source, and a concrete replacement. Also say what is fine, briefly, so the author knows what was checked (front matter, featured image present, song titles).

The author decides each change. When they want to go through them one by one, number every suggestion (`3/11`), and ask with the question tool, four at a time, with the recommended wording as the first option and "Keep as is" always available. Apply only what they approve. When they ask for more context on one, show the French sentence, the current English, and why the choice matters, then ask that one again. Re-check the file with a grep after applying the edits.

## 4. Verify the build

Build with drafts into the scratchpad, not `public/`:

```bash
hugo -D -d <scratchpad>/build
```

Check that `<build>/en/posts/<slug>/index.html` exists, that it links to `/fr/posts/<slug>/` (the language switch), and that a translated heading appears in it.

## 5. Ship (only when asked)

The working tree usually holds unrelated work in progress, some of it already staged. Commit only the article:

```bash
git switch -c docs/en-<slug>        # never commit on main
git add content/en/posts/<slug>.adoc
git commit -m "docs(<slug>): add English translation draft" -- content/en/posts/<slug>.adoc
```

The trailing pathspec matters: without it, `git commit` would also take everything else that is staged. Check with `git show --stat HEAD` that the commit holds one file. Then push with `-u` and, if asked, open a PR into `main` whose body lists the review changes and states that `draft: true` means merging publishes nothing. Pushes to `main` deploy the site, so never push there directly.

## Report

End with a short summary: which file was written or changed, the choices the author should check (idioms, additions, official titles, tag translations, link swaps, proposed code renames), the problems found in the source, what is not committed, and that the post is still a draft.
