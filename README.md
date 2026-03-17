# Tweezr Marketing Hub

> Master index for all marketing materials. Start here to find anything.

## How This Is Organized

```
marketing/
├── core/                  # SOURCE OF TRUTH — all content derives from here
├── competitors/           # Competitive intelligence
│   ├── profiles/          # Individual competitor deep-dives
│   ├── messaging/         # How competitors communicate (website copy, taglines)
│   └── seo/               # SEO competitive intelligence & content gaps
├── content/               # Our content pipeline (briefs → drafts → published)
│   └── templates/         # Reusable content templates
├── design/                # Design assets, brand guidance, brochure SVGs
├── outreach/              # Sales & outreach materials
│   └── battlecards/       # 1-page sales battlecards per competitor
└── internal/              # Board materials, pricing — not for external use
```

## Quick Reference: What to Read When

| I need to... | Start here |
|---|---|
| Design or update brochure/print assets | `design/` → reference `design/README.md` for tokens + guidance |
| Write a blog post | `content/templates/` → reference `core/value_pillars.md` + `core/brand_voice.md` |
| Prepare for a sales call vs. a competitor | `competitors/profiles/[competitor].md` → `core/positioning_matrix.md` |
| Draft a LinkedIn message | `outreach/linkedin_sequences.md` |
| Understand our messaging | `core/messaging_framework.md` |
| Know our target personas | `core/personas.md` |
| Check how we should sound | `core/brand_voice.md` |
| Find SEO/content gaps | `competitors/seo/` |
| See how a competitor positions themselves | `competitors/messaging/` |
| Review financials or pricing | `internal/pricing.md` |

## For AI Agents

When generating content for Tweezr, always:
1. Read `core/messaging_framework.md` for the value proposition and key messages
2. Read `core/brand_voice.md` for tone and vocabulary guidelines
3. Read `core/value_pillars.md` for the proof points to reference
4. Check `core/personas.md` if the content targets a specific audience
5. Check `core/positioning_matrix.md` if the content involves competitive comparisons

## Source of Truth Hierarchy

1. **`core/`** — Overrides everything. If content conflicts with core, core wins.
2. **`competitors/profiles/`** — Authoritative on competitor capabilities and positioning.
3. **`outreach/`** — Approved templates. Adapt but don't deviate from core messaging.
4. **`content/templates/`** — Standard formats. Fill in with core messaging.

## SEO Keyword Landscape

### Keywords Tweezr Should Own
- "safe legacy change"
- "legacy code impact analysis"
- "COBOL change risk assessment"
- "banking legacy modernization AI"
- "blast radius legacy code"
- "legacy system change confidence"

### Most Contested Keywords
- "core banking modernization"
- "legacy system modernization"
- "mainframe modernization"
- "COBOL modernization"
- "digital banking transformation"

### Gap Opportunities
- "safe modification legacy banking" — most focus on migration, not in-place change
- "legacy code impact analysis AI" — Phase Change and CodeLogic touch this, nobody owns it
- "banking-specific AI for COBOL" — IBM is closest but positioned as generic mainframe tool
- "change confidence legacy systems" — unique to Tweezr's value prop
- "legacy developer onboarding AI" — all acknowledge the problem, few offer product solutions
