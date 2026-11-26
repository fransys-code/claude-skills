---
name: seo
description: "Technical and on-page SEO audit of a web project. Covers metadata, structured data, content, E-E-A-T, Core Web Vitals, AI Overviews / AI Mode, AI crawlers and scoring. Use this skill whenever the user requests an SEO audit, wants to verify their metadata, optimize their referencing, improve their technical score, or asks a question about the SEO of a site or page."
user-invocable: true
argument-hint: "[path or URL] [--mode quick|full|eeat] — or sub-command : metadata, structured-data, robots-txt, llms-txt"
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

# SEO — Audit & On-Page Optimization

Technical and on-page SEO audit. Covers technical analysis, content, metadata, structured data, E-E-A-T, AI visibility and configuration files.

## Progress

Copy and follow this checklist:

```
- [ ] Target identified and mode determined
- [ ] Project type detected (Next.js App/Pages Router, other)
- [ ] TECHNICAL phase: infrastructure and performance analyzed
- [ ] CONTENT phase: structure, quality and optimization evaluated
- [ ] METADATA phase: title, description, OG, canonical verified
- [ ] STRUCTURED DATA phase: JSON-LD and schemas validated
- [ ] E-E-A-T phase: authority and credibility evaluated
- [ ] AI VISIBILITY phase: AI Overviews / AI Mode eligibility and AI crawler access verified
- [ ] SYNTHESIS phase: report generated with score and recommendations
```

## 1. Detection and validation

- Analyze `$ARGUMENTS` to determine the mode and target.
- If `$ARGUMENTS` is empty, use the current directory in quick mode.
- Detect project type (Next.js App Router / Pages Router / HTML / other).
- Detect content language (FR/EN/other).

**Available modes:**
- `--mode quick` (default): target file or directory, essential verifications
- `--mode full`: entire project, 7 scoring dimensions (see [SCORING_GRID.md](SCORING_GRID.md))
- `--mode eeat`: targeted E-E-A-T analysis (see [EEAT_RUBRIC.md](EEAT_RUBRIC.md))

**Sub-commands:**
- `metadata <path> [--brand "Brand"]`: generates Title, Meta Description, Open Graph, Canonical
- `structured-data <path> [schema-type]`: generates JSON-LD with auto-detection of Schema.org type
- `robots-txt [domain]`: generates an optimized robots.txt, distinguishing search crawlers, training crawlers and user agents
- `llms-txt [--verbose]`: generates an llms.txt file (llmstxt.org format) — optional, no effect on Google Search

## 2. TECHNICAL phase — 3 parallel analyses

Launch **in parallel via Agent tool**:

**Agent A — Infrastructure and configuration**
- Verify robots.txt, XML sitemap, llms.txt (optional)
- Verify HTTPS, redirects, URL structure (hyphens rather than underscores to separate words)
- Verify mobile configuration (viewport, responsive)
- Verify HTML weight: Googlebot only indexes the first 2 MB (uncompressed) of each HTML file/resource, 64 MB for a PDF
- JavaScript sites: `noindex` and canonical consistent between initial HTML and rendered HTML (do not rely on JS to remove a `noindex`); non-200 pages may not be rendered

**Agent B — Performance and Core Web Vitals**
- Evaluate the 3 Core Web Vitals on field data at the 75th percentile: LCP <= 2.5 s, INP <= 200 ms, CLS <= 0.1
- Verify CSS/JS minification, GZIP/Brotli compression
- Verify image optimization (WebP/AVIF, lazy loading, alt text)

**Agent C — AI and crawler compatibility**
- Verify that AI **search** crawlers are not blocked (OAI-SearchBot, Claude-SearchBot, PerplexityBot, Applebot, Bingbot, Googlebot); blocking **training** crawlers (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended) is a business choice, not an SEO error
- Verify the CDN/WAF: Cloudflare blocks AI bots by default for new domains since July 2025, and since September 15, 2026 blocking the "Training" category also blocks multi-purpose crawlers (Googlebot, Applebot, Bingbot) — critical deindexing risk
- Verify eligibility for Google AI features: page indexable with a snippet (no unintended `nosnippet` / restrictive `max-snippet`) and Search Console "Search generative AI" control set to "Include" (unless deliberately excluded)
- llms.txt: note its presence but do not treat it as blocking — Google states it does not use it

## 3. CONTENT phase — Quality analysis

- Heading structure: unique H1, logical H1-H6 hierarchy
- Topic coverage: does the page fully answer the intent? No ideal length according to Google — word count is only an indicator
- Relevant internal links with descriptive anchors
- High-quality images and videos with alt text, modern formats
- "Non-commodity" content: unique point of view, first-hand experience, proprietary data ("Information Gain" signal) rather than rewording what already exists
- Readable structures favoring Featured Snippets and AI features: titled sections, tables, definitions, lists
- No artificial "chunking" or AI-specific rewriting: Google states it is not needed
- No pages mass-produced to cover every query variant ("fan-out"): "scaled content abuse" spam risk

## 4. METADATA phase

- Title: present, unique, descriptive, main keyword; aim for ~50-60 characters (indicative: no official limit, Google truncates to the screen width, whatever the language)
- Meta Description: present, unique, relevant summary; aim for ~150-160 characters (indicative)
- Open Graph: og:title, og:description, og:image (1200x630px min, representative of the page — not the logo or a text-heavy image), og:url, og:type
- og:image and `primaryImageOfPage` (Schema.org) are used by Google to choose the thumbnail in Search and Discover
- Canonical URL correctly declared
- hreflang if multilingual

## 5. STRUCTURED DATA phase

- JSON-LD present and valid (Google recommended format)
- Correct type according to page (Article, Product, Organization, LocalBusiness, BreadcrumbList, VideoObject, ProfilePage, DiscussionForumPosting, QAPage…)
- Mandatory fields filled according to type
- **FAQPage**: FAQ rich results no longer appear in Google since May 7, 2026 (documentation removed in June 2026). The markup remains valid Schema.org with no negative effect, but no longer yields a rich result
- **Types removed from Google results**: HowTo, Practice Problem (docs removed January 2026), Sitelinks Search Box, Course Info, Claim Review, Estimated Salary, Learning Video, Special Announcement, Vehicle Listing. Dataset is only used by Dataset Search
- **Still supported** (do not classify as deprecated): QAPage (new properties in March 2026), Book Actions, Discussion Forum
- Validation via Google Rich Results Test

## 6. E-E-A-T phase

Evaluate according to the rubric in [EEAT_RUBRIC.md](EEAT_RUBRIC.md):
- **Experience**: case studies, concrete examples, first-hand experience
- **Expertise**: author biography, accreditations, professional language
- **Authority**: external citations, unique and original content
- **Trustworthiness**: "About" page, legal notices, contact, update frequency, verified AI content

YMYL sectors (health, finance): reinforced requirement.

## 7. SYNTHESIS phase — ultrathink

Analyze all results with deep reasoning.

**Quick mode:**
- Executive summary with general status
- Compliant points and improvement points by priority
- Immediate recommendations with effort/impact

**Full mode:**
- Calculate scores according to [SCORING_GRID.md](SCORING_GRID.md) (7 dimensions, 100 points)
- Generate report according to [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md)
- Roadmap by priority

**EEAT mode:**
- Detailed E-E-A-T score with action plan

The final report is in the language of the analyzed content.

## Monitoring context (as of 2026-11-26)

Check before attributing a traffic change to a technical issue:
- **Google updates in 2026**: March, May and November core updates; **December 2026 core update rolling out since November 24, 2026**; March, June, August and September spam updates; Discover core update in February. Up-to-date source: Google Search Status Dashboard
- **New spam policy** (April 2026): "back button hijacking" (history manipulation preventing users from going back), including through third-party ad scripts
- **Search Console** (rolled out worldwide as of August 31, 2026): "Generative AI performance" report (AI Overviews / AI Mode impressions) and "Search generative AI" control (inclusion/exclusion from Search AI features)

## Rules

- **Always read files before judging** — do not guess content
- **Prioritize critical problems**: missing title/description, missing H1, unintended noindex, Googlebot blocked by the CDN/WAF
- **Distinguish critical / important / recommended** in corrections
- **Do not recommend FAQPage to get a rich result** (no longer shown by Google)
- **Do not recommend removed schemas** (HowTo, Special Announcement, Practice Problem, etc.)
- **Do not present llms.txt, "chunking" or special AI markup as Google levers** — Google explicitly states it does not use them
- **Length thresholds are indicative**: title and description are truncated by display width, not by language
- **Graceful degradation**: if a tool is not available, continue with others
- **Criteria evolve** — base on current standards and re-check the dates in the monitoring section

## Support files

- **[SCORING_GRID.md](SCORING_GRID.md)**: Scoring criteria and scales (7 dimensions, 100 points)
- **[CHECKLIST.md](CHECKLIST.md)**: Elements to verify by category
- **[EEAT_RUBRIC.md](EEAT_RUBRIC.md)**: Detailed E-E-A-T evaluation rubric
- **[REPORT_TEMPLATE.md](REPORT_TEMPLATE.md)**: Output report structure

## Related skill

- `/seo-geo`: Optimization for AI search engines (ChatGPT, Claude, Gemini, Perplexity, AI Overviews)
