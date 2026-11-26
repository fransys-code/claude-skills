# SEO Audit Checklist

Elements to verify systematically during an SEO audit.

## Metadata

### Title Tag
- [ ] Present on all pages
- [ ] Indicative length ~50-60 characters (no official limit, truncated to screen width, all languages)
- [ ] Contains the main keyword
- [ ] Unique for each page, without repeated boilerplate text
- [ ] Format: [keyword] | [Brand]

### Meta Description
- [ ] Present on all pages
- [ ] Indicative length ~150-160 characters
- [ ] Contains CTA or relevant context
- [ ] Unique per page

### Open Graph
- [ ] og:title present
- [ ] og:description present
- [ ] og:image present (1200x630px minimum), representative of the page (no generic logo, no text-heavy image, no extreme aspect ratio)
- [ ] og:url with canonical
- [ ] og:type correct (article, website, etc.)
- [ ] og:locale if multilingual

### Canonicals & Alternatives
- [ ] Canonical URL declared (rel="canonical")
- [ ] Points to the correct version
- [ ] Canonical identical in the initial HTML and the JavaScript-rendered HTML (or absent from the initial HTML)
- [ ] hreflang if multilingual
- [ ] No redirect chains

### Technical Meta Tags
- [ ] Viewport configured (meta viewport)
- [ ] Charset declared (UTF-8)
- [ ] robots meta in the `<head>` if needed (noindex on test pages)
- [ ] No `noindex` in the initial HTML of a page meant to be indexed (JS does not reliably remove it)
- [ ] No unintended `nosnippet` / restrictive `max-snippet` (also excludes from AI Overviews and AI Mode)

---

## Content

### Heading structure (H1-H6)
- [ ] One H1 per page
- [ ] H1 contains main keyword
- [ ] Logical hierarchy (H1 > H2 > H3, no jumps)
- [ ] H2-H6 contain secondary keywords
- [ ] Descriptive and informative titles

### Text content
- [ ] Fully covers the search intent (no ideal length; word count is only an indicator)
- [ ] "Non-commodity" content: unique point of view, first-hand experience, proprietary data (Information Gain)
- [ ] Original text (no duplicate content)
- [ ] Well-structured paragraphs (< 150 words)
- [ ] Bullet or numbered lists if applicable
- [ ] No pages mass-produced for every query variant ("scaled content abuse" risk)

### Images and Multimedia
- [ ] All images have descriptive alt text
- [ ] Descriptive file names
- [ ] Optimized compression (< 200KB per image)
- [ ] Modern format (WebP/AVIF with fallback)
- [ ] Lazy loading of images (except the LCP image)
- [ ] High-quality images and videos supporting the text (additional opportunities in AI features)

### Internal links
- [ ] Descriptive anchors (not "click here")
- [ ] Minimum 3-5 relevant internal links
- [ ] Links to pillar pages from related content
- [ ] No broken internal links

### Optimization for AI features and Featured Snippets
- [ ] Clearly titled sections (question-style headings when relevant)
- [ ] Comparative tables if applicable
- [ ] Concise definitions at section start
- [ ] Numbered lists for procedures
- [ ] Direct answer followed by elaboration
- [ ] Content visible without interaction (not hidden behind tabs/accordions) and `#fragment` anchors preserved, for "Read more" deep links
- [ ] No artificial "chunking" or AI-specific rewriting (unnecessary according to Google)

---

## Technical

### Site architecture
- [ ] Logical structure (coherent directories)
- [ ] Maximum depth 3-4 levels
- [ ] Clear navigation menu
- [ ] Breadcrumbs present on nested pages

### URLs
- [ ] Short and descriptive URLs
- [ ] Readable format (/blog/seo-audit, not /blog/p=123)
- [ ] Words separated by hyphens (`-`) rather than underscores (`_`)
- [ ] HTTPS on all domains
- [ ] 301 redirects if URL changed

### Crawling and rendering
- [ ] HTML and each resource (CSS/JS) < 2 MB uncompressed (Googlebot ignores the rest); PDF < 64 MB
- [ ] Main content present in HTTP 200 pages (non-200 pages may not be rendered)
- [ ] No history manipulation preventing users from going back ("back button hijacking", spam policy since April 2026), including through ad scripts

### Configuration files
- [ ] robots.txt present and optimized
- [ ] Valid XML sitemap
- [ ] llms.txt (llmstxt.org format): optional — Google states it does not use it and that it has no ranking effect; only useful for other services
- [ ] Favicon present (format supported by Google Search)

### AI Crawlers (robots.txt)

| Vendor | Search / citation | Training | User action |
|--------|-------------------|----------|-------------|
| OpenAI | OAI-SearchBot | GPTBot | ChatGPT-User (robots.txt may not apply) |
| Anthropic | Claude-SearchBot | ClaudeBot | Claude-User |
| Perplexity | PerplexityBot | — | Perplexity-User |
| Google | Googlebot (Search, AI Overviews, AI Mode) | Google-Extended (token, also non-Search grounding) | Google-Agent |
| Apple | Applebot | Applebot-Extended (token) | — |

- [ ] Search crawlers not blocked (OAI-SearchBot, Claude-SearchBot, PerplexityBot, Applebot, Bingbot, Googlebot)
- [ ] Training crawlers (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended) blocked only by deliberate choice — Google-Extended has no effect on Search or on AI Overviews / AI Mode
- [ ] Optional: IETF (draft) signal `User-Agent: __usage_ai-training` to express a no-training preference, honored by Anthropic since October 30, 2026

### CDN / WAF (Cloudflare)
- [ ] "AI crawlers" settings checked: AI bots blocked by default for new domains since July 2025
- [ ] Since September 15, 2026: Search / Agent / Training categories; Training and Agent blocked by default on pages with ads (new domains); **blocking Training also blocks Googlebot, Applebot and Bingbot** (multi-purpose crawlers) — critical for indexing
- [ ] Cloudflare-managed robots.txt: check the added `Content-Signal` line (e.g. `search=yes,ai-train=no,use=reference`) and its consistency with the strategy

### Search Console
- [ ] "Search generative AI" control (Settings) set to "Include" unless AI Overviews / AI Mode / Discover AI features are deliberately excluded
- [ ] "Generative AI performance" report reviewed (AI Overviews and AI Mode impressions)

### Mobile & Responsive
- [ ] Responsive test on 375px-1920px
- [ ] Buttons/links clickable (48px minimum)
- [ ] Text readable without zoom
- [ ] Images optimized for mobile

### Performance (Core Web Vitals, field data at the 75th percentile)
- [ ] Largest Contentful Paint (LCP) <= 2.5 s
- [ ] Interaction to Next Paint (INP) <= 200 ms
- [ ] Cumulative Layout Shift (CLS) <= 0.1
- [ ] CSS/JS minification
- [ ] GZIP/Brotli compression enabled

### HTTPS & Security
- [ ] Valid SSL/TLS certificate
- [ ] HTTP > HTTPS redirect
- [ ] No mixed HTTP/HTTPS content

---

## Structured data

### JSON-LD
- [ ] Present on main pages
- [ ] Valid according to Google Rich Results Test
- [ ] Correct type (Article, BlogPosting, WebPage, etc.)
- [ ] Preferred image specified (`primaryImageOfPage` or `image` on the main entity)

### Schemas by page type

**Articles / Blog:**
- [ ] @type: Article or BlogPosting
- [ ] headline, datePublished, dateModified, author, image

**Products:**
- [ ] @type: Product
- [ ] name, description, image, price, priceCurrency
- [ ] Merchant listing: `category`, sale period (`validFrom` / `validThrough` / `priceValidUntil`), return and shipping policy if applicable

**Reviews:**
- [ ] No fake or undisclosed incentivized reviews (review snippet guideline of July 2026)
- [ ] A single way of indicating the reviewed item (no ambiguous nesting)

**Video:**
- [ ] @type: VideoObject with `creator` (or `author`) if relevant

**Organization:**
- [ ] @type: Organization
- [ ] name, logo, contactPoint, sameAs

**Local Business:**
- [ ] @type: LocalBusiness
- [ ] name, address, telephone, geo, openingHours

### Restrictions and deprecations
- [ ] FAQPage: FAQ rich results no longer shown by Google since May 7, 2026 — do not recommend it for SEO gain (valid markup, no negative effect)
- [ ] HowTo: rich result removed
- [ ] Practice Problem: removed (documentation deleted in January 2026)
- [ ] Sitelinks Search Box: removed
- [ ] Course Info, Claim Review, Estimated Salary, Learning Video, Special Announcement, Vehicle Listing: removed (announced June 2025)
- [ ] Dataset: only used by Dataset Search, not by Google Search
- [ ] QAPage, Discussion Forum, Book Actions: **still supported**

---

## E-E-A-T and Credibility

### Experience
- [ ] Case studies or concrete examples
- [ ] Sharing first-hand professional experience
- [ ] Demonstrated technical depth

### Expertise
- [ ] Author biography present
- [ ] Accreditations or certifications mentioned
- [ ] Technical language appropriate to domain

### Authority
- [ ] Citations of studies or external sources
- [ ] Original content not duplicate
- [ ] sameAs entity linking to external profiles

### Trustworthiness
- [ ] Complete "About" page
- [ ] Legal notices and privacy policy
- [ ] Clear contact (form, email)
- [ ] Regular update frequency
- [ ] AI-generated content reviewed and fact-checked, including title, meta description, structured data and alt text

---

## Correction priority

### Critical (immediate impact)
- Missing Title or Description
- Missing or multiple H1
- Images without alt
- Duplicate content
- Indexation errors (unintended noindex)
- Googlebot or AI search crawlers blocked unintentionally (robots.txt, CDN/WAF)
- Back button hijacking (spam policy)

### Important (1-2 weeks)
- Missing Open Graph
- Missing or invalid JSON-LD
- Thin content that does not answer the intent
- Broken internal links
- Non-optimized mobile
- Unintended exclusion from AI features (nosnippet, Search Console control)

### Recommended (roadmap)
- Complete Social Cards
- Article byline/author bio
- Non-commodity content (experience, proprietary data)
- llms.txt if useful for third-party services (no Google effect)
