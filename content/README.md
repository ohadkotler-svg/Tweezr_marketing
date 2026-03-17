# Content Pipeline

> Our content creation workflow: from SEO research → briefs → drafts → published.

## Structure

```
content/
├── README.md          # This file
├── templates/         # Reusable content templates (start here when writing)
├── briefs/            # Content briefs (pre-writing specs)
├── drafts/            # Work in progress
└── published/         # Final versions (for reference and reuse)
    └── linkedin/      # Published LinkedIn posts with engagement data & comments
```

## Content Creation Workflow

```
competitors/seo/          →  briefs/           →  drafts/        →  published/
(keyword gaps, teardowns)    (topic + outline)    (writing WIP)     (final)
        ↑                         ↑
core/messaging_framework   core/brand_voice
core/value_pillars         core/personas
```

### Step 1: Identify Topic
- Check `competitors/seo/content_gaps.md` for SEO opportunities
- Check `competitors/seo/competitor_content/blog_teardowns/` for inspiration
- Review `core/value_pillars.md` for pillar alignment

### Step 2: Create Brief
- Use `templates/seo_brief.md` as the starting template
- Reference specific core messaging, personas, and competitive positioning
- Save to `briefs/[topic-slug].md`

### Step 3: Write Draft
- Start from the appropriate template in `templates/`
- Follow `core/brand_voice.md` for tone and vocabulary
- Save to `drafts/[topic-slug].md`

### Step 4: Publish
- Move finalized content to `published/[topic-slug].md`
- Note publication date and channel (blog, LinkedIn, etc.)

## Content Types

| Type | Template | When to Use |
|---|---|---|
| Blog post | `templates/blog_post.md` | Thought leadership, educational, SEO |
| Competitor comparison | `templates/comparison_post.md` | "Tweezr vs. X" content |
| SEO content brief | `templates/seo_brief.md` | Pre-writing spec for any SEO content |

## LinkedIn Post Archive

Published LinkedIn posts are archived in `published/linkedin/` with:
- Full post text and comment threads
- Engagement metrics (impressions, reactions, comments, reposts)
- Takeaways on what resonated, objections surfaced, and messaging insights

See [published/linkedin/README.md](published/linkedin/README.md) for the full index.

## File Naming Convention

Use kebab-case slugs: `safe-legacy-change-banking.md`, `tweezr-vs-cast-comparison.md`
LinkedIn posts: `YYYY-MM-DD_short-topic-slug.md`
