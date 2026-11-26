---
name: fact-check
description: "Verifies the truthfulness of information, articles, or claims by cross-referencing web sources, scientific papers, fact-checking APIs, and official positions. Covers all domains: science, technology, energy, economics, geopolitics, society. Produces a structured report with verdict, confidence level, and detected biases. Use this skill whenever the user asks if information is true, reliable, exaggerated, or fake, or when they share an article/screenshot to verify."
user-invocable: true
argument-hint: "[URL, text, or description of the claim to verify]"
allowed-tools:
  - Agent
  - Bash
  - Read
  - Write
  - WebSearch
  - WebFetch
  - mcp__duckduckgo__search
  - mcp__duckduckgo__fetch_content
  - mcp__tavily__tavily_search
  - mcp__tavily__tavily_extract
  - AskUserQuestion
  - mcp__paper-search__search_pubmed
  - mcp__paper-search__search_arxiv
  - mcp__paper-search__search_google_scholar
  - mcp__paper-search__search_biorxiv
  - mcp__paper-search__search_medrxiv
  - mcp__paper-search__read_pubmed_paper
  - mcp__paper-search__read_arxiv_paper
  - mcp__paper-search__read_biorxiv_paper
  - mcp__paper-search__read_medrxiv_paper
---

# Fact Check

Verifies the truthfulness of information by cross-referencing multiple independent sources, fact-checking APIs, and web research. Produces a structured report with a graded verdict.

## Progress Checklist

Copy and follow this checklist:

```
- [ ] Claim extracted and decomposed into sub-claims
- [ ] Source of origin classified (reliability)
- [ ] PRE-CHECK phase: fact-checking APIs queried
- [ ] RESEARCH phase: 4 parallel searches launched
- [ ] DEEPENING phase: primary sources consulted
- [ ] CROSS-VERIFICATION phase: key facts verified
- [ ] BIAS phase: biases and manipulation detected
- [ ] SYNTHESIS phase: report generated with verdict
```

## Search tools (cascade, to be followed by sub-agents too)

**Web engines** — only move to the next level if the previous one yields nothing usable, and **never run two engines on the same query**:
1. `WebSearch` — default. Mostly English/US index.
2. `mcp__duckduckgo__search` — as soon as the query targets **FR/EU** sources (`region="fr-fr"`: gouv.fr, ANSES, AFP Factuel, Les Decodeurs...) or if (1) finds nothing.
3. `mcp__tavily__tavily_search` — limited paid quota: only for a high-stakes point or when (1) and (2) fail.

**Reading a page**: `WebFetch`; if empty, truncated or blocked (anti-bot, JS) -> `WebFetch` on `https://r.jina.ai/<url>`, or `mcp__duckduckgo__fetch_content`.

**Scientific databases**: MCP `paper-search` if available (PubMed, arXiv, bioRxiv, medRxiv, Google Scholar). Otherwise, keyless public APIs via `curl`:
```bash
# PubMed (NCBI E-utilities): IDs of meta-analyses / systematic reviews, then abstracts
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&retmax=20&term=$(python3 -c 'import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))' "SUJET AND (meta-analysis[pt] OR systematic review[pt])")"
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&retmode=json&id=PMID1,PMID2"
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&rettype=abstract&retmode=text&id=PMID1"

# Europe PMC: search + abstracts + open access full text
curl -s "https://www.ebi.ac.uk/europepmc/webservices/rest/search?format=json&pageSize=20&resultType=core&query=$(python3 -c 'import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))' "SUJET")"

# Retraction: is a given PMID retracted? (count > 0 = retracted)
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&term=PMID%5Buid%5D%20AND%20retracted%20publication%5Bpt%5D"
```
Semantic Scholar (`api.semanticscholar.org/graph/v1/paper/search`) often returns HTTP 429 without a key: best-effort for citations, do not depend on it. Always bound the output (`| head -c 4000` or `python3 -m json.tool | head -80`).

## 1. Extract the Claim

- Analyze `$ARGUMENTS` (URL, text, or screenshot).
- If it's a URL, fetch the article with WebFetch to extract key claims.
- If it's a screenshot, read the image with Read to extract text.
- If `$ARGUMENTS` is empty, ask the user via `AskUserQuestion`.
- Break down into **verifiable sub-claims** (facts, figures, attributions).

## 2. Classify the Original Source

Evaluate the source of the claim according to the grid in [SOURCE_RELIABILITY.md](SOURCE_RELIABILITY.md):
- Which media/author?
- What type of content (news article, LinkedIn post, tweet, blog, press release)?
- Are sources cited in the original article?

## 3. PRE-CHECK Phase — Fact-checking APIs (NEW)

Before any manual research, query existing fact-check databases **in parallel**:

### 3a. Google Fact Check API

Check if the claim has already been fact-checked by professionals.
See [API_INTEGRATION.md](API_INTEGRATION.md) for technical details.

```bash
# French search
curl -s "https://factchecktools.googleapis.com/v1alpha1/claims:search?query=$(python3 -c 'import urllib.parse; print(urllib.parse.quote("CLAIM_HERE"))')&languageCode=fr&key=${GOOGLE_FACTCHECK_API_KEY}" | python3 -m json.tool

# English search
curl -s "https://factchecktools.googleapis.com/v1alpha1/claims:search?query=$(python3 -c 'import urllib.parse; print(urllib.parse.quote("CLAIM_IN_ENGLISH"))')&languageCode=en&key=${GOOGLE_FACTCHECK_API_KEY}" | python3 -m json.tool
```

If fact-checks already exist: integrate them directly into the report as Tier 2 sources.

**Note**: If the Google Fact Check API key is not configured, skip this phase and move directly to the RESEARCH phase. Do not fail due to missing API key.

## 4. RESEARCH Phase — 4 Parallel Searches

Launch **in parallel via the Agent tool** (one per sub-agent). Copy the "Search tools" section above into each sub-agent's brief.

**Agent A — Direct fact verification**
- `mcp__duckduckgo__search` (`region="fr-fr"`): `"[sujet] [fait cle]"` in French
- WebSearch: `"[subject] [key fact]"` in English
- Search for primary sources cited in the article

**Agent B — Official and institutional sources**
- `mcp__duckduckgo__search` (`region="fr-fr"`): `"[sujet] site:gouv.fr OR site:europa.eu OR site:cnrs.fr"`; WebSearch for `site:.edu` / English-language sources
- Search for press releases, official reports, scientific publications

**Agent C — Counter-arguments and debunking**
- WebSearch: `"[subject] fake OR debunk OR misleading"` (Snopes, Full Fact, PolitiFact)
- `mcp__duckduckgo__search` (`region="fr-fr"`): `"[sujet] faux OR exagere OR intox"` (AFP Factuel, Les Decodeurs, Libe CheckNews)

**Agent D — Context and nuance** (if scientific/technical subject)
- If relevant: PubMed / arXiv / Google Scholar via MCP `paper-search`, otherwise PubMed / Europe PMC APIs ("Search tools" section)
- WebSearch: `"[subject] nuance OR limitations OR uncertainties OR caveats"`

## 5. DEEPENING Phase — Primary Sources

For each key fact:
- Trace back to the **primary source** (original study, official statement, raw data)
- WebFetch the most relevant sources
- Verify cited figures: are they exact, rounded, distorted?
- Verify citations: are they in context or cherry-picked?

## 6. CROSS-VERIFICATION Phase — Cross-checking

For each sub-claim:
- How many independent sources confirm it?
- Are there contradictions between reliable sources?
- Are figures consistent across sources?
- Are cited experts actually experts in that domain?
- Do API fact-checks (step 3) converge with web searches (step 4)?

## 7. BIAS Phase — Manipulation Detection

Analyze the original article for biases listed in [BIAS_PATTERNS.md](BIAS_PATTERNS.md):
- Sensationalism / clickbait
- Cherry-picking data
- Confusion between correlation and causation
- Omission of important context
- Fallacious appeals to authority
- Figures without reference or out of context

## 8. SYNTHESIS Phase — Deep Reasoning

Analyze all evidence with in-depth reasoning.
Generate the report according to the template in [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md).
Use the verdict grid in [VERDICT_SCALE.md](VERDICT_SCALE.md).

The final report is always in French.

## Rules

- **Minimum 3 independent sources** before any conclusion
- **Always trace back to the primary source** — do not rely on media reprints
- **Distinguish fact, interpretation, and speculation** in the analyzed article
- **Flag sensationalism** even if the substance is true
- **Never say "false" if it's "exaggerated"** — nuance matters
- **Language of research**: French AND English systematically
- **If scientific subject**: also apply science-check criteria (levels of evidence)
- **Graceful degradation**: if an API or an MCP is unavailable, move to the next level of the cascade and flag it in the report
- **Search cascade**: follow the order WebSearch -> duckduckgo -> tavily, never two engines on the same query
