# Serpstat Help Center — Knowledge Base Skill

> A Claude skill for writing and publishing Intercom Help Center articles with consistent structure, brand-safe terminology, and automated cross-linking.
> Built by the Serpstat team as part of our AI-automated KB workflow.

---

## How to Use This Skill

1. Place this file in your Claude workspace folder
2. Connect Claude to your Intercom account via the [Intercom MCP connector](https://www.anthropic.com/claude-code)
3. Tell Claude: *"Write and publish the [section name] article to our Help Center"*

Claude will read this file automatically and follow the structure, terminology rules, and publishing workflow defined below.

---

## Article HTML Structure

Every Help Center article uses this exact section order. Do not add or remove sections.

```html
<h1 id="h_[section]_intro">[Article Title]</h1>
<p class="no-margin">[Intro paragraph — what the report does and why it matters]</p>

[MAIN SCREENSHOT — placed here, after intro, before first <hr>]

<hr>
<h2 id="h_what_achieve">What you can achieve:</h2>
<ul>
  <li><p class="no-margin"><b>[Outcome]:</b> [Explanation]</p></li>
  <!-- 3 bullet points -->
</ul>

<hr>
<h2 id="h_getting_started">Getting Started</h2>
<ol>
  <li><p class="no-margin">[Step]</p></li>
  <!-- 4-6 steps -->
</ol>

<hr>
<h2 id="h_key_metrics">Key Metrics Explained</h2>
<ol>
  <li><p class="no-margin"><b>[Metric name]:</b> [Explanation]</p></li>
</ol>

[2ND SCREENSHOT — optionally placed after Key Metrics ol, before <hr>]

<hr>
<h2 id="h_pro_tip">Pro Tip: [Workflow Name]</h2>
<p class="no-margin"><i>[One-sentence framing]</i></p>
<ol>
  <li><p class="no-margin">[Step]</p></li>
</ol>

[3RD SCREENSHOT — optionally placed after Pro Tip ol, before Important note]

<div class="intercom-interblocks-table-container"><table role="presentation"><tbody><tr><td>
  <p class="no-margin">⚠️ <b>Important:</b> [Caveat or important note]</p>
</td></tr></tbody></table></div>

<hr>
<h2 id="h_faq">❓ Frequently Asked Questions</h2>
<p class="no-margin"><b>Q: [Question]</b><br><b>A:</b> [Answer]<br>​</p>
<!-- 2-3 Q&A pairs -->

<hr>
<h2 id="h_next_steps">Next Steps</h2>
<ul>
  <li><p class="no-margin"><a href="https://help.yourcompany.com/en/articles/[ID]-[slug]" target="_blank" class="intercom-content-link"><b>[Article Title]</b></a> — [One-line description]</p></li>
  <!-- 3 cross-links -->
</ul>
```

---

## Intercom HTML Rules — Critical

**The single most important rule:** The entire article body must be on **one continuous line** — no `\n` newline characters anywhere. Even a single newline creates blank `<p class="no-margin"></p>` spacing bugs in the rendered article.

**Always verify before sending:**
```python
body = open('file.html').read()
assert body.count('\n') == 0, "NEWLINES FOUND — fix before updating"
assert body.count('<img src=') == expected_img_count
```

**Other rules:**
- `<br>` works and renders correctly — use for Q&A separators
- Inline `style=""` attributes are stripped by Intercom — never rely on them
- `<details>/<summary>` must be on a single line or they break
- Images: send `<img src="ORIGINAL_URL">` — Intercom re-hosts on its CDN automatically
- Image placement: always **after** `</ol>` or `</p>`, never inside a list item
- `.webp` images cause a 400 error — use `.png` or `.jpg` only

---

## Screenshot Workflow

**Quick summary:**
1. Find the article's section in your source documentation
2. Extract the first 1–5 screenshot URL candidates for that section
3. Select 1–3 screenshots that show actual data/UI (not blank states)
4. Place them using Python string replacement with the anchor patterns below

**Insertion anchors for 2nd and 3rd screenshots:**
```python
# 2nd screenshot — after Key Metrics list, before Pro Tip
ANCHOR_KM = '</ol><hr><h2 id="h_pro_tip">'
REPL_KM   = f'</ol><img src="{url2}"><hr><h2 id="h_pro_tip">'

# 3rd screenshot — after Pro Tip list, before Important note
ANCHOR_PT = '</ol><div class="intercom-interblocks-table-container">'
REPL_PT   = f'</ol><img src="{url3}"><div class="intercom-interblocks-table-container">'

body = body.replace(ANCHOR_KM, REPL_KM, 1)
body = body.replace(ANCHOR_PT, REPL_PT, 1)
```

---

## Writing Rules

**Tone:** Professional, medium energy. Senior consultant presenting findings — not a salesperson.
**Sentences:** Max 20 words per sentence in body copy.
**No:** rhetorical questions, exclamation marks, passive voice in CTAs.

**Forbidden words:** seamless, robust, game-changer, unlock, unleash, supercharge, skyrocket, revolutionary, secret, magic, hack, master, decode, future-proof, powerful, ultimate, incredible, amazing, cutting-edge

**Terminology (adapt to your product):**

| ✅ Use | ❌ Never use |
|---|---|
| keywords | key queries, semantic core |
| search volume | keyword frequency |
| referring domain | backlink donor |
| negative keywords | stop-words, minus words |
| credits | limits |
| SERP / search results | issuance |

**Self-check before publishing:**
- [ ] Zero forbidden words
- [ ] Correct terminology throughout
- [ ] Body is one continuous line (no newlines)
- [ ] All CTAs verb-led, active voice, ≤10 words
- [ ] Cross-links in Next Steps use real article IDs

---

## Workflow: Writing a New Article

1. Read your brand context document (tone, proof points, forbidden words)
2. Find the section in your source documentation
3. Extract key information: what the feature does, main metrics, use cases
4. Follow the Article HTML Structure template above exactly
5. Apply screenshot workflow
6. Verify: no newlines, correct terminology
7. Use `create_article` via Intercom MCP to publish
8. Add cross-links to related articles in Next Steps

## Workflow: Updating an Existing Article

1. Fetch current article body with `get_article`
2. Save original to a backup file
3. Make changes using Python string replacement (never manual editing — risk of newlines)
4. Verify: 0 newlines, correct image count
5. Send `update_article` — confirm changes appear in response body

## Quality Check: The Gold Standard Method

Before publishing a batch of articles, designate one article as the **gold standard** — your best, most complete published article. Before publishing each new article:

1. Fetch the gold standard article via `get_article`
2. Ask Claude to compare the new article's structure against it
3. Fix any discrepancies before publishing

This single step eliminates ~80% of structural formatting errors.

---

## Finding Collection IDs

Never ask your team for collection IDs. Always find them via the test article:

```
search_articles(phrase="test", state="published")
```

Find the most recently created article titled "test" with a non-empty `parent_ids` array. That `parent_ids[0]` value is the collection ID.
