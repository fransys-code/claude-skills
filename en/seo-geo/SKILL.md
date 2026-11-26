---
name: seo-geo
description: "GEO (Generative Engine Optimization) for AI search engines. Audits the citation potential of content by ChatGPT, Claude, Gemini, Perplexity, Copilot, Google AI Overviews, and Google AI Mode. Compares with competitors, extracts entities, and rewrites to maximize AI visibility. Use this skill whenever the user wants to optimize content for AI engines, improve visibility in generative responses, or learn how to appear in ChatGPT, Perplexity, AI Overviews, or AI Mode."
user-invocable: true
argument-hint: "<subcommand> [args] — subcommands: audit, compare, entities, rewrite"
allowed-tools:
  - Agent
  - Read
  - Grep
  - Glob
  - Bash
  - WebFetch
  - WebSearch
  - Write
---

# GEO — Generative Engine Optimization

Content optimization to maximize visibility and citations in AI search engines (ChatGPT, Claude, Gemini, Perplexity, Copilot, Google AI Overviews, Google AI Mode).

## Progression

Copy and follow this checklist:

```
- [ ] Subcommand and target identified
- [ ] Source content read and analyzed
- [ ] CRAWLABILITY phase: AI accessibility verified
- [ ] ANALYSIS phase: 4 dimensions evaluated in parallel
- [ ] SCORING phase: scores calculated per engine
- [ ] SYNTHESIS phase: report generated with actionable recommendations
```

## Subcommands

### `audit <file-or-url> [options]`
Analyzes the AI citation potential of content.
- `--detailed` : detailed analysis
- `--engines <list>` : target engines (chatgpt, claude, gemini, perplexity, copilot, ai-overviews, ai-mode)

### `compare <file1> <file2> [--deep-analysis]`
Compares the GEO potential of two pieces of content.

### `entities <file-or-url> [--format <type>]`
Extracts key entities and generates Schema.org markup.

### `rewrite <file> [--focus <geo|readability|structure|all>]`
Rewrites content to improve GEO scores.

## 1. Reading Content

- Analyze `$ARGUMENTS` to determine the subcommand and target.
- If local file: read with Read.
- If URL: fetch with WebFetch.
- If `$ARGUMENTS` is empty, ask via AskUserQuestion.

## 2. CRAWLABILITY Phase — Pre-analysis Verification

Before any content analysis, verify that AI engines can access the site. For each vendor, distinguish the **search/citation** robot (must be allowed to get cited), the **training** robot (can be blocked without losing visibility), and the **user-triggered** fetcher:

| Vendor | Search / citation | Training | User request |
|--------|-------------------|----------|--------------|
| OpenAI (ChatGPT) | `OAI-SearchBot` | `GPTBot` | `ChatGPT-User` (robots.txt may not apply) |
| Anthropic (Claude) | `Claude-SearchBot` | `ClaudeBot` | `Claude-User` |
| Perplexity | `PerplexityBot` | — (not used for training) | `Perplexity-User` (generally ignores robots.txt) |
| Google (AI Overviews, AI Mode) | `Googlebot` (the only control for Search) | `Google-Extended` (robots.txt token) | — |
| Microsoft (Copilot, Bing) | `Bingbot` | AI Training preference (see below) | — |
| Apple (Siri, Spotlight, Safari) | `Applebot` | `Applebot-Extended` | — |

Checkpoints:

- **robots.txt** : are the search robots above allowed? Blocking `GPTBot`, `ClaudeBot`, `Google-Extended`, or `Applebot-Extended` limits training without removing the site from the corresponding search answers. OpenAI states it takes about 24 hours for `OAI-SearchBot` to pick up a change.
- **Google** : AI Overviews and AI Mode have no additional technical requirements — the page must be indexed and eligible for a snippet. `Google-Extended` has no effect on inclusion in Search; it limits training and grounding in Google's other AI products (e.g. the Gemini app). Specific controls: the **Search Console generative AI control** (excludes the site from AI Overviews / AI Mode with no effect on classic ranking), `nosnippet` / `max-snippet` / `data-nosnippet` (limit use of a passage as a source), `noindex`. Check that none of these is active by mistake.
- **Microsoft** : new AI Training (robots.txt, IETF aipref syntax) and AI Grounding (per-page meta/header, `Allow` / `DisallowExtended` / `Disallow`) preferences replace NoArchive/NoCache, effective February 1, 2027; sites using NoArchive/NoCache must publish their preferences before March 1, 2027. `ai-grounding:disallow` sharply reduces visibility in Copilot.
- **IETF aipref signal** : Anthropic honors it since October 30, 2026 (a robots.txt rule naming `ClaudeBot` still takes priority); Microsoft adopts it for AI Training.
- **Cloudflare / WAF** : since September 15, 2026, new Cloudflare domains block the Training and Agent categories by default on pages that display ads (Search stays allowed). Multi-purpose crawlers (Googlebot, Applebot, Bingbot) are blocked as soon as Training is blocked — a critical risk for Google/Bing visibility. Also check Bot Fight Mode and WAF rules (Perplexity publishes its IP ranges to allow).
- **llms.txt** : informational only. Google Search does not use it (no positive or negative effect); an Ahrefs study (137K domains, May 2026) shows 97% of files receive no requests at all. Do not recommend it as a GEO lever.
- **Rendering** : is the content in the HTML source or generated client-side only (SPA without SSR)?

If search robots are blocked, flag this as a critical issue before continuing.

## 3. ANALYSIS Phase — 4 Parallel Agents

Launch **in parallel via the Agent tool**:

**Agent A — Authority and E-E-A-T**
- Author information (bio, qualifications, affiliations)
- Citation sources (number, quality, links)
- Publication and modification dates
- Trust signals (About page, legal mentions)
- Authentic off-site brand mentions (press, YouTube, forums, reviews)

**Agent B — Structure and Extractability**
- Heading hierarchy (H1-H6)
- Presence of a summary/TL;DR at the beginning of the article
- FAQ sections at the end of the article
- Paragraph length (target 50-150 words)
- Semantic units: self-contained passages of 100-300 words extractable by AI engines
- Headings phrased as questions (alignment with user prompts)
- Coverage of related sub-questions (query fan-out)
- Logical transitions between sections

**Agent C — Data Quality and Citations**
- Content accuracy (factual errors?)
- Freshness (last update, recent data)
- Completeness of subject coverage
- "Non-commodity" content: unique point of view, first-hand experience, proprietary data (original research, benchmarks, frameworks)
- Practical utility and actionability
- Concrete examples and case studies

**Agent D — Technical Optimization**
- Indexability and snippet eligibility (no accidental `noindex` / `nosnippet`)
- Schema.org present (Article, Organization/Person, BreadcrumbList) and consistent with the visible text
- Complete OpenGraph metadata
- H1-H6 tags semantically correct
- Alt attributes on images
- Entity linking (sameAs to profiles and external sources)

## 4. SCORING Phase

Calculate scores according to [GEO_SCORING.md](GEO_SCORING.md):

### Global score (weighted average of 6 dimensions)
1. Authority (E-E-A-T)
2. Entity relationships
3. Content structure
4. Data quality
5. Citation density
6. Technical optimization

### Scores per AI engine
Each engine has different weights (see [GEO_SCORING.md](GEO_SCORING.md)):
- **ChatGPT** : strong weight on authority
- **Claude** : strong weight on structure and entity relationships
- **Gemini** : strong weight on authority and technical (Google indexing, entities)
- **Perplexity** : strong weight on data quality and freshness
- **Copilot** : strong weight on structure and technical
- **Google AI Overviews** : strong weight on technical and E-E-A-T
- **Google AI Mode** : strong weight on authority (brand signals) and sub-question coverage

## 5. SYNTHESIS Phase — Deep Reasoning

Analyze all results with thorough reasoning.
Generate the report according to [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md).

### For `audit`
- Global score + scores per engine
- Strengths and improvement areas by dimension
- Quick wins with estimated point impact
- Prioritized action plan

### For `compare`
- Comparison table dimension by dimension
- Advantages and weaknesses of each content
- Recommendations to close gaps

### For `entities`
- List of extracted entities with Schema.org types
- Generated JSON-LD code ready to insert
- Recommended sameAs connections

### For `rewrite`
- Content rewritten with applied improvements:
  - TL;DR added at the beginning of the article
  - Explicit definitions of key concepts
  - Source citations with links
  - Structure optimized for AI extraction (semantic units)
  - FAQ at the end of the article
  - Headings phrased as questions

The final report is in the language of the analyzed content.

## Rules

- **Think in prompts, not keywords** — users ask conversational questions to AI engines, not keyword queries
- **The unit of GEO competition is the "claim"** — a verifiable sentence that an LLM can extract and attribute
- **Citation-worthy, non-commodity content** : original research, proprietary data, first-hand experience > summaries of what already exists (Google states this explicitly)
- **Freshness is critical, without cosmetics** : AI engines favor up-to-date sources, but only change the date (dateModified) after a substantial update — Google explicitly asks for this
- **Extractable passages** : structure in self-contained semantic units of 100-300 words, for the reader first — Google states that no artificial "chunking", special file, or AI markup is needed for its AI features
- **SEO remains the foundation** : Google's AI features rely on its ranking systems, but through query fan-out — only ~38% of URLs cited in AI Overviews also rank in the top 10 for the query (Ahrefs, March 2026, vs ~76% in July 2025) — cover related sub-questions
- **Authentic off-site mentions** : brand mentions (including YouTube) correlate strongly with AI visibility; inauthentic mentions don't help (Google)
- **No mass content per query variant** : creating pages for every fan-out query violates Google's scaled content abuse policy
- **Graceful degradation** : if a tool isn't available, continue with others
- **No hard-coded time references in recommendations** — criteria evolve; the reference facts below are dated and must be rechecked before each audit

## Reference Facts (verified November 2026)

- OpenAI robots: https://platform.openai.com/docs/bots
- Anthropic robots: https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Perplexity robots: https://docs.perplexity.ai/guides/bots
- Applebot: https://support.apple.com/en-us/119829
- Google — AI features and your website: https://developers.google.com/search/docs/appearance/ai-features
- Google — generative AI optimization guide (mythbusting): https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google — generative AI controls: https://developers.google.com/search/docs/fundamentals/gen-ai-controls
- Google — attribution and factuality: https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality
- Microsoft — training/grounding preferences: https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/
- Cloudflare — new AI traffic options: https://blog.cloudflare.com/content-independence-day-ai-options/

## Support Files

- **[GEO_SCORING.md](GEO_SCORING.md)** : Scoring dimensions, engine weights, and calculations
- **[REPORT_TEMPLATE.md](REPORT_TEMPLATE.md)** : GEO report template

## Related Skill

- `/seo` : Traditional SEO audit (technical, metadata, E-E-A-T, Core Web Vitals)
