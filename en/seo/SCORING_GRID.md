# SEO Scoring Grid

Scoring system based on 7 dimensions. Total: 100 points.

## 1. Metadata completeness (18 points)

| Element | Points | Criteria |
|---------|--------|----------|
| **Title** | 6 | Present: 2 pts / Suitable length (~50-60 chars, indicative): 2 pts / Target keyword: 2 pts |
| **Meta Description** | 7 | Present: 2 pts / Suitable length (~150-160 chars, indicative): 2 pts / CTA or context: 2 pts / Unique: 1 pt |
| **Open Graph** | 3 | og:title + og:description + og:image: 3 pts |
| **Social Cards** | 2 | og:type + og:url: 2 pts |

**Scoring**: Excellent (16-18) / Good (13-15) / Needs improvement (<13)

---

## 2. Structured data (13 points)

| Element | Points | Criteria |
|---------|--------|----------|
| **JSON-LD present** | 6 | Present and valid: 6 pts / Present but invalid: 3 pts / Absent: 0 pts |
| **Mandatory fields** | 4 | According to schema type (Article, WebPage, Organization, Product) |
| **Validation** | 3 | No warnings: 3 pts / 1-2 warnings: 1 pt / Errors: 0 pts |

Note: Do not penalize absence of FAQPage (FAQ rich results no longer shown by Google since May 7, 2026). Do not recommend removed schemas (HowTo, Practice Problem, Special Announcement, etc.). QAPage is still supported.

**Scoring**: Excellent (11-13) / Good (8-10) / Needs improvement (<8)

---

## 3. Content quality (22 points)

| Element | Points | Criteria |
|---------|--------|----------|
| **Heading structure** | 5 | Unique H1: 2 pts / Logical hierarchy: 2 pts / Keywords in headings: 1 pt |
| **Topic coverage** | 5 | Fully answers the search intent: 3 pts / Suitable depth, no padding: 2 pts (no ideal length according to Google; word count is only an indicator) |
| **Non-commodity content** | 4 | Unique point of view or first-hand experience: 2 pts / Unique or proprietary data: 2 pts |
| **Link quality** | 3 | Relevant internal links: 2 pts / Descriptive anchors: 1 pt |
| **Multimedia** | 3 | Images with alt: 1 pt / Videos or graphics: 1 pt / Infographics: 1 pt |
| **Structural readability** | 2 | Direct answer at section start: 1 pt / Clear headings, lists and tables: 1 pt |

**Scoring**: Excellent (18-22) / Good (14-17) / Needs improvement (<14)

---

## 4. E-E-A-T Authority (18 points)

| Element | Points | Criteria |
|---------|--------|----------|
| **Experience** | 6 | Case studies: 2 pts / Real experience: 2 pts / Technical depth: 2 pts |
| **Expertise** | 5 | Author bio with accreditations: 2 pts / Technical precision: 2 pts / Professional language: 1 pt |
| **Authority** | 4 | External citations: 2 pts / Unique and original content: 2 pts |
| **Trustworthiness** | 3 | "About" page: 1 pt / Regular updates: 1 pt / Transparent sources: 1 pt |

YMYL sectors (health, finance): minimum 15/18 recommended.

**Scoring**: Excellent (15-18) / Good (11-14) / Needs improvement (<11)

---

## 5. Content strategy (10 points)

| Element | Points | Criteria |
|---------|--------|----------|
| **Cluster structure** | 4 | Pillar pages: 2 pts / Cluster linking: 2 pts |
| **Editorial calendar** | 3 | Content regularly updated: 2 pts / No orphaned content: 1 pt |
| **Cannibalization** | 3 | No duplication: 3 pts / 1-2 competing pages: 1 pt / 3+: 0 pts |

**Scoring**: Excellent (9-10) / Good (6-8) / Needs improvement (<6)

---

## 6. Technical SEO (10 points)

| Element | Points | Criteria |
|---------|--------|----------|
| **robots.txt & Sitemap** | 2 | Valid robots.txt: 1 pt / XML Sitemap present: 1 pt |
| **Image optimization** | 2 | Complete alt text: 1 pt / Modern formats + compression: 1 pt |
| **URL structure** | 2 | Descriptive URLs: 1 pt / Correct canonicals: 1 pt |
| **Mobile & CWV** | 3 | Valid responsive: 1 pt / LCP <= 2.5 s: 1 pt / INP <= 200 ms + CLS <= 0.1: 1 pt (field data, 75th percentile) |
| **HTTPS** | 1 | HTTPS active and valid: 1 pt |

**Scoring**: Excellent (9-10) / Good (6-8) / Needs improvement (<6)

---

## 7. AI Visibility (9 points)

Dimension evaluating eligibility for Google AI features (AI Overviews, AI Mode) and access for AI search engines.

| Element | Points | Criteria |
|---------|--------|----------|
| **Search crawlers accessible** | 3 | Googlebot, Bingbot, OAI-SearchBot, Claude-SearchBot, PerplexityBot, Applebot accessible (robots.txt **and** CDN/WAF): 3 pts / Partially: 1 pt |
| **Google AI features eligibility** | 2 | Page indexable with a snippet, no unintended `nosnippet`/restrictive `max-snippet`: 1 pt / Search Console "Search generative AI" control set to Include (or deliberate exclusion): 1 pt |
| **Usable content** | 2 | Titled sections with a direct answer: 1 pt / Relevant high-quality images and videos: 1 pt |
| **Entity linking** | 2 | sameAs to external profiles: 1 pt / Clearly defined entities: 1 pt |

Note: blocking training crawlers (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended) is not penalized — it is a business choice. llms.txt is not scored: Google states it does not use it (mention it as optional).

**Scoring**: Excellent (8-9) / Good (5-7) / Needs improvement (<5)

---

## Global score

**Formula**: Metadata (18) + Structured (13) + Content (22) + E-E-A-T (18) + Strategy (10) + Technical (10) + AI Visibility (9) = /100

| Score | Evaluation |
|-------|-----------|
| **90-100** | Excellent |
| **75-89** | Good |
| **60-74** | Satisfactory |
| **40-59** | Needs improvement |
| **0-39** | Urgent |

---

## Notes by sector

### Health & Finance (YMYL)
- E-E-A-T critical: minimum 15/18
- Verified sources and mandatory citations
- Author bio with accreditations

### E-commerce
- Structured data Product + Review + AggregateRating
- Image optimization and descriptions
- Original content (not copied manufacturer descriptions)
- Merchant Center feeds and Google Business Profile (used in AI responses and Google results)

### News & Blog
- Content freshness (prominent dateModified)
- Author and information source
- Non-commodity content (analysis, experience, proprietary data) and clearly titled sections

### B2B & SaaS
- Case studies and social proof
- Pillar pages and topic clusters
- Clear and conversion-oriented CTAs
