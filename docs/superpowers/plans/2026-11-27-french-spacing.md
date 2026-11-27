# French Spacing Correction Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Normalize French punctuation spacing in `content/fr/posts/ai-a-journey.adoc`.

**Architecture:** Make precise character replacements in the article body only. Use a short read-only Python check first to demonstrate the remaining punctuation violations, then replace ordinary or regular no-break spaces before punctuation with U+202F.

**Tech Stack:** Python 3, Git, Hugo.

---

## File Structure

- Modify: `content/fr/posts/ai-a-journey.adoc`
- Test: no permanent test file; use a read-only Python assertion command
- Commit: only the article change, preserving unrelated staged or uncommitted work

### Task 1: Verify the current spacing violations

- [ ] **Step 1: Run the read-only punctuation-space check**

```bash
python3 - <<'PY'
from pathlib import Path

text = Path("content/fr/posts/ai-a-journey.adoc").read_text()
violations = sum(
    text.count(" " + punctuation) + text.count("\u00a0" + punctuation)
    for punctuation in ":;!?"
)
print(f"Ordinary or regular no-break spaces before punctuation: {violations}")
PY
```

Expected: a count greater than zero, showing that the check fails to meet the target.

### Task 2: Apply precise spacing replacements

- [ ] **Step 1: Replace ASCII and U+00A0 spaces before punctuation**

```bash
python3 - <<'PY'
from pathlib import Path

path = Path("content/fr/posts/ai-a-journey.adoc")
text = path.read_text()

for punctuation in ":;!?":
    text = text.replace(" " + punctuation, "\u202f" + punctuation)
    text = text.replace("\u00a0" + punctuation, "\u202f" + punctuation)

path.write_text(text)
PY
```

- [ ] **Step 2: Review the article diff**

```bash
git --no-pager diff --word-diff=plain -- content/fr/posts/ai-a-journey.adoc
```

Expected: only punctuation spacing characters change in the article body.

### Task 3: Verify typographic output and build

- [ ] **Step 1: Run the passing spacing assertion**

```bash
python3 - <<'PY'
from pathlib import Path

text = Path("content/fr/posts/ai-a-journey.adoc").read_text()
for punctuation in ":;!?":
    assert " " + punctuation not in text
    assert "\u00a0" + punctuation not in text
print("French punctuation spacing is normalized")
PY
```

Expected: `French punctuation spacing is normalized`.

- [ ] **Step 2: Build the site**

```bash
hugo --gc --minify
```

Expected: Hugo completes successfully; if Hugo or asciidoctor is unavailable, record the missing tool and perform a diff-only validation instead.

### Task 4: Commit the article correction

- [ ] **Step 1: Commit only the article file**

```bash
git add content/fr/posts/ai-a-journey.adoc
git diff --cached --stat -- content/fr/posts/ai-a-journey.adoc
git diff --cached --word-diff=plain -- content/fr/posts/ai-a-journey.adoc
git commit -m "fix(content): use French narrow no-break spaces" \
  -m "Co-authored-by: Copilot <223556219+Copilot@users.noreply.github.com>"
```

Expected: one Conventional Commit containing only `content/fr/posts/ai-a-journey.adoc`, with the required Copilot co-author trailer.
