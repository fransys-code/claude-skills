# GEO Report Template

Template used by the seo-geo skill for AI search visibility reports.

---

## GEO Audit Report

```markdown
# GEO Optimization Report

**Date:** [DATE]
**Content Analyzed:** [PATH or URL]
**Type:** [Audit | Comparative]
**Target Engines:** [ChatGPT, Claude, Gemini, Perplexity, Copilot, AI Overviews, AI Mode]

---

## Executive Summary

**Global GEO Score:** [XX]/100 — [Excellent | Good | Fair | Poor | Critical]

### Key Points
- [Main positive point]
- [Main concern point]
- [Main opportunity]

---

## AI Crawlability

| Verification | Status |
|-------------|--------|
| OAI-SearchBot accessible (ChatGPT search) | [OK / BLOCKED] |
| Claude-SearchBot / Claude-User accessible | [OK / BLOCKED] |
| PerplexityBot accessible | [OK / BLOCKED] |
| Googlebot accessible (AI Overviews, AI Mode) | [OK / BLOCKED] |
| Bingbot accessible (Copilot) | [OK / BLOCKED] |
| Training robots (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended) | [Allowed / Blocked — editorial choice, no penalty] |
| Search Console generative AI control | [Site included / Excluded / Not verifiable] |
| nosnippet / max-snippet / data-nosnippet | [None / Intentional / Accidental] |
| Microsoft AI Training / AI Grounding preferences | [Allow (default) / DisallowExtended / Disallow] |
| Cloudflare/WAF (Training/Agent blocking, Bot Fight Mode) | [OK / BLOCKED / Not detected] |
| llms.txt | [Present / Absent] (informational, not scored) |
| Server-side HTML rendering | [OK / Client-only SPA] |

---

## Scores by Dimension

### 1. Authority (E-E-A-T) : [XX]/100
**Positive Elements:**
- [Positive 1]

**Areas for Improvement:**
- [Problem 1] (Impact: -X points)

**Recommendations:**
1. [Action] (Estimated gain: +X points)

---

### 2. Entity Relationships : [XX]/100
[Same format]

### 3. Content Structure : [XX]/100
[Same format]

### 4. Data Quality : [XX]/100
[Same format]

### 5. Citation Density : [XX]/100
[Same format]

### 6. Technical Optimization : [XX]/100
[Same format]

---

## Performance by AI Engine

| Engine | Score | Strength | Weakness |
|--------|-------|----------|----------|
| ChatGPT | [XX] | [Dimension] | [Dimension] |
| Claude | [XX] | [Dimension] | [Dimension] |
| Gemini | [XX] | [Dimension] | [Dimension] |
| Perplexity | [XX] | [Dimension] | [Dimension] |
| Copilot | [XX] | [Dimension] | [Dimension] |
| AI Overviews | [XX] | [Dimension] | [Dimension] |
| AI Mode | [XX] | [Dimension] | [Dimension] |

**Strongest Engine:** [Engine] ([XX]/100)
**Engine with Most Potential:** [Engine] ([XX]/100)

---

## Quick Wins

### High Priority (Impact +15-30 points)
1. **[Action]**
   - Problem: [Description]
   - Solution: [Detailed actions]
   - Estimated gain: +[XX] points
   - Effort: [Low | Medium | High]

### Medium Priority (Impact +5-15 points)
1. **[Action]**
   - [Same format]

### Low Priority (Impact +1-5 points)
1. **[Action]**
   - [Same format]

---

## Action Plan

### Immediate (This Week)
- [ ] [Action 1] — Gain: +[X] points
- [ ] [Action 2] — Gain: +[X] points

### Short Term (This Month)
- [ ] [Action 3] — Gain: +[X] points

### Long Term (3 Months)
- [ ] [Action 4] — Gain: +[X] points

**Projection:** Current score [XX]/100 > Target score [YY]/100

---

## KPIs to Track

| KPI | Current Value | Target | Tracking Tool |
|-----|----------------|--------|----------------|
| AI Citation Share | [To measure] | [Target] | Bing Webmaster Tools / SE Ranking / Otterly AI |
| Citation Sentiment | [To measure] | Positive | Peec AI |
| Google AI Impressions | [To measure] | [Target] | Search Console (Generative AI performance) |
| Copilot Citations | [To measure] | [Target] | Bing Webmaster Tools (AI Performance) |
| AI Referral Traffic | [To measure] | [Target] | Analytics (`utm_source=chatgpt.com`, AI referrers) |
```

---

## Comparative Report

```markdown
# GEO Comparison

**Date:** [DATE]
**Content A:** [PATH or URL]
**Content B:** [PATH or URL]

---

## Global Scores

| Dimension | Content A | Content B | Gap |
|-----------|-----------|-----------|-----|
| Authority | [XX] | [XX] | [+/-X] |
| Entities | [XX] | [XX] | [+/-X] |
| Structure | [XX] | [XX] | [+/-X] |
| Data | [XX] | [XX] | [+/-X] |
| Citations | [XX] | [XX] | [+/-X] |
| Technical | [XX] | [XX] | [+/-X] |
| **Global** | **[XX]** | **[XX]** | **[+/-X]** |

---

## A's Advantages over B
- [Advantage 1 with detail]

## B's Advantages over A
- [Advantage 1 with detail]

---

## Recommendations to Close Gaps
1. [Priority action]
2. [Secondary action]
```

---

## Notes

- Replace `[XX]` with calculated scores
- Replace `[TEXT]` with relevant content
- Adapt sections according to subcommand (audit/compare/entities/rewrite)
