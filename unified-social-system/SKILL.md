---
name: unified-social-system
description: Unified social media content system. Compose platform-optimized posts using the Techiexpert voice DNA profile. Supports X/Twitter, LinkedIn, Instagram, Threads, and Facebook with per-platform formatting rules. Use when the user wants to write or batch social media posts. Text-only output, copy-paste ready.
version: 1.0.0
metadata:
  hermes:
    tags: [social-media, content, copywriting, marketing]
    category: social
---

# Unified Social Media System

Compose social media posts for multiple platforms using the Techiexpert voice DNA. Four layers: Voice → Compose → Humanize → Output.

## When to Use

- "Write 3 posts about Bitcoin ETF for X"
- "Batch a week of LinkedIn posts about AI"
- "Turn this article into posts for X, LinkedIn, and Threads"
- "Compose a Threads post about the NVIDIA earnings"
- Any request involving social media content creation

## How It Works

### Layer 1 — Load Voice Profile

Before writing anything, read `voice-profile.md`. This contains:
- Hook formula (number-first, contrast-driven)
- Vocabulary rules (do/avoid list)
- Platform-specific register adjustments
- Template library for survey, milestone, earnings, thesis posts
- 6-check quality checklist

### Layer 2 — Compose

Read `composer/platform-rules.md` for the target platform's format specs. Apply:

1. Identify the topic and content type (survey data, milestone, earnings, thesis, general)
2. Pick the matching template from voice-profile.md if available
3. Apply platform-specific adjustments from platform-rules.md
4. Run the 6-check quality checklist before output

### Layer 3 — Output

All output is **text-only — no images, no graphics, no visual elements.** Format:

```
## [Platform] Post [N] — [character count]
[Content]
---
```

For multi-platform requests, compose the same core idea adapted to each platform's voice rules.

### Layer 4 — Humanize (mandatory)

After composing, load the `humanizer` skill and run every post through it. The voice profile already strips some AI tells, but a dedicated humanization pass catches what slips through — promotional language, em dashes, rule-of-three parallelism, hyphenated pairs, persuasive authority tropes, and soulless neutrality.

**Process:**
1. Draft all posts following Layers 1–3
2. Load the `humanizer` skill
3. Run the 2-pass audit: identify AI patterns → rewrite → self-check "what makes this still AI?" → final
4. Add personality: first-person opinions, varied rhythm, specific reactions. The user prefers posts that sound like a real person wrote them, not a press release.

**Key targets (consistent with Techiexpert voice):**
- Remove: "best-in-class", "actually", em dashes, hyphenated compounds, "it's not X, it's Y"
- Replace: flat stat dumps with opinionated takes
- Inject: first-person observations ("I've seen", "Devs keep telling me", "I didn't expect")

## Platform Routing

| User says | Route to |
|-----------|----------|
| "X", "Twitter", "tweet" | X/Twitter rules |
| "LinkedIn", "LI" | LinkedIn rules |
| "Instagram", "IG" | Instagram rules |
| "Threads" | Threads rules |
| "Facebook", "FB" | Facebook rules |
| No platform specified | Ask which platform(s) |

## Batch Requests

For "write a week of posts" or "write N posts":
1. Vary content types across posts (don't repeat the same template)
2. Vary hook angles across posts
3. Output sequentially with platform tags

## Procedure

1. Read `voice-profile.md` to load the voice rules
2. Read `composer/platform-rules.md` to load platform formatting
3. Ask the user for topic and platform(s) if not provided
4. Compose content following voice rules + platform rules
5. Run the 6-check quality checklist
6. **Humanize**: load the `humanizer` skill, run every post through the 2-pass audit (identify patterns → rewrite → self-check → final)
7. **Deliver as file**: user prefers consolidated output saved to a `.md` file in `~/Downloads/` rather than raw text in chat. Use `write_file` to save all posts with platform headers and character counts. Tell the user the file path.
8. Confirm the file was written and ask if edits are needed

## Pitfalls

### Cloudflare-blocked article sources

Techiexpert.com is behind Cloudflare anti-bot protection. `curl`, `browser_navigate`, and `web_search` all fail with a block page. Workaround:

1. Ask the user to manually open the article in Chrome and Cmd+S save as "Web Page, Complete" to `~/Downloads/`
2. Find the saved `.html` file by modification time
3. Parse with Python: strip `<script>`, `<style>`, `<noscript>` tags, then strip all HTML tags, decode entities, collapse whitespace
4. Extract article content from the cleaned text

This workflow is covered in detail in `references/techiexpert-html-parsing.md`.

### Humanization without voice conflict

The Techiexpert voice profile (number-first hooks, contrast-driven) and the humanizer (strip promotional language, em dashes, hyphenated pairs) can feel at odds. Resolution: the voice profile governs *structure* (hook formula, stance markers, platform register), the humanizer governs *prose quality* (word choice, rhythm, personality). Apply voice rules first, then humanize the surface text without breaking the structural template.
