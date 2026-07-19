# Humanize Rules

Supplementary guide for the humanization pass. The primary engine is the bundled Hermes `humanizer` skill (v2.5.1, by @blader). This file provides platform-specific guidance and reinforces Techiexpert-voice constraints that the general humanizer may not know.

## Process

After composing posts (following voice-profile.md + platform-rules.md):

1. **Load the `humanizer` skill** (bundled with Hermes)
2. **Run the 2-pass audit**: identify AI patterns → rewrite → self-check "what makes this still AI?" → final
3. **Cross-check against this file** for platform-specific and Techiexpert-voice constraints
4. **Re-run the 6-check** from voice-profile.md

---

## AI Patterns to Strip

### Promotional language — delete on sight
| Strip | Keep |
|-------|------|
| "best-in-class" | top-tier (or omit) |
| "industry-leading" | leading |
| "revolutionary" | new |
| "unprecedented" | drop it, state the number |
| "game-changing" | important shift |
| "world-class" | strong |

### Corporate vocabulary — replace
| Avoid | Use |
|-------|-----|
| leverage | use |
| utilize | use |
| facilitate | help |
| paradigm shift | big change |
| synergistic | working together |
| holistic | complete |
| cutting-edge | newest |
| robust | strong |
| delve | explore |
| landscape | field, space |

### Structural AI tells — break
| Pattern | Fix |
|---------|-----|
| Em dashes | Convert to commas, periods, or line breaks |
| Hyphenated compound adjectives ("AI-led", "multi-channel") | Use sparingly — max 1 per post |
| "It's not X, it's Y" | Reframe as a straight contrast: "X is up. Y is down. Here's why." |
| Rule-of-three lists ("faster, smarter, cheaper") | Break the pattern — vary the structure |
| "In a world where..." | Never |
| ", and that's okay." | Never — condescending |
| "Let's dive in." | Delete the sentence |
| "Here's the thing:" | OK only if Techiexpert use it (they do) |

### Hedging — remove all
- "I think maybe..."
- "It could be argued that..."
- "Some might say..."
- "Arguably..."
- "In my opinion..." → "Hot take:" (if it's a stance)

---

## Voice Calibration (Techiexpert-specific)

### Number hooks must survive humanization
The humanizer may want to rephrase a number-first hook into a conversational opener. Don't let it. The voice profile is hardline: every post opens on a number or contrast.

```
❌ Humanizer might produce:
  "Hey everyone, there's some interesting data in the latest investor survey."

✅ Must be:
  "1,543 investors surveyed. Here's what they got wrong."
```

### Cashtags are intentional
`$BTC`, `$ETH`, `$NVDA` etc. stay inline. The humanizer might flag these as crypto spam — they're not. They're compact entity signals in Techiexpert's style.

### Stance markers stay
"Hot take:", "Here's what everyone's missing:", "The part that actually matters:" — these are voice fingerprints, not AI padding. Do not remove them.

### "Not financial advice" stays
On every financial post. Non-negotiable.

---

## Platform-Specific Humanizing

### X/Twitter & Threads
- Kill every word that doesn't earn its place
- Fragments are fine ("Not a chance." "22% up." "Game over.")
- If a sentence feels like it belongs in an email → cut it
- Short lines, whitespace between beats — preserve this structure
- No emoji-every-line pattern (voice rule: 0–2 max)

### LinkedIn
- Professional but conversational — read it aloud
- If it sounds like a corporate memo → loosen one sentence
- One personal or opinionated beat recommended ("What surprised me was...")
- Replace "The data shows a clear split:" only if the voice-profile template uses it
- No emoji. Period.

### Instagram
- Line 1 must hook — if it's generic, the caption is invisible
- Max 1-2 emoji total (voice rule, not just humanizer)
- The visual carries weight — caption is shorter than X
- Hashtag block at the end — don't dissolve into inline hashtags

### Facebook
- One extra context sentence up top is OK (voice rule)
- Slightly softer cadence than X but same structure
- Conversational without becoming a personal status update

---

## Self-Check After Humanizing

1. Did I remove at least one filler phrase or corporate word?
2. Did I break at least one structural AI tell (em dash, hyphenated pair, rule-of-three)?
3. Does every post have a personality beat (number/contrast/stance/example)?
4. Did the number-first hook survive?
5. Can I read it aloud without cringing?
6. On financial posts: cashtags present? "Not financial advice" present?

## Fallback

If the humanizer produces output that conflicts with voice-profile rules (e.g., removes number hooks, dissolves cashtags), **voice-profile.md wins**. The humanizer is a prose polisher — voice-profile.md is the source of truth for structure, tone, and platform register.
