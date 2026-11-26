---
name: science-check
description: "Verifies a scientific or health claim by cross-checking PubMed, Semantic Scholar, and the web. Produces a structured report with evidence levels, risks, and official positions. Use this skill whenever the user asks a question about health, nutrition, dietary supplements, medications, therapies, or asks if a scientific claim is true, proven, or reliable, even if the question is informal."
user-invocable: true
argument-hint: "[claim to verify]"
allowed-tools:
  - Agent
  - Bash
  - Read
  - WebSearch
  - WebFetch
  - mcp__duckduckgo__search
  - mcp__duckduckgo__fetch_content
  - mcp__tavily__tavily_search
  - mcp__tavily__tavily_extract
  - AskUserQuestion
  - Write
  - mcp__paper-search__search_pubmed
  - mcp__paper-search__search_arxiv
  - mcp__paper-search__search_google_scholar
  - mcp__paper-search__search_biorxiv
  - mcp__paper-search__search_medrxiv
  - mcp__paper-search__read_pubmed_paper
  - mcp__paper-search__read_biorxiv_paper
  - mcp__paper-search__read_medrxiv_paper
---

# Science Check

Verifies what science says about a given claim by cross-referencing multiple sources and producing a structured report.

## Progression

Copy and follow this checklist:

```
- [ ] Claim retrieved and translated to English
- [ ] ORIENTATION phase: 3 parallel searches launched
- [ ] DEEPENING phase: reference sources fetched
- [ ] VALIDATION phase: key studies verified
- [ ] SELF-VERIFICATION phase: quality checklist validated
- [ ] SYNTHESIS phase: report generated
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

## 1. Retrieve the claim

- If `$ARGUMENTS` is provided, use it as the claim to verify.
- Otherwise, ask the user via `AskUserQuestion`.
- Formulate the search query in English.

## 2. ORIENTATION phase — 3 parallel searches

Launch the 3 searches **in parallel via the Agent tool** (one per sub-agent). Copy the "Search tools" section above into each sub-agent's brief.

**Agent A — Meta-analyses and systematic reviews**
- WebSearch: `"[subject] systematic review meta-analysis site:pubmed.ncbi.nlm.nih.gov OR site:cochranelibrary.com"`
- MCP `paper-search` (`search_pubmed`) if available, otherwise PubMed API with the filter `(meta-analysis[pt] OR systematic review[pt])` ("Search tools" section)

**Agent B — Risks and negative effects**
- WebSearch: `"[subject] risks side effects adverse scientific evidence"`

**Agent C — Critical position / debunking**
- WebSearch: `"[subject] claims debunked OR confirmed OR evidence-based science"`

## 3. DEEPENING phase — Reference sources

Fetch the best sources found, prioritizing reliable sources listed in [TRUSTED_SOURCES.md](TRUSTED_SOURCES.md).

Citations and impact: `paper-search` (`search_google_scholar`) if available; Europe PMC provides `citedByCount`; Semantic Scholar as best-effort.

French/European official positions (ANSES, HAS, EFSA, Sante publique France): `mcp__duckduckgo__search` with `region="fr-fr"`.

## 4. VALIDATION phase — Cross-verification

For the 3-5 key studies identified:
- Sample size (n=?)
- Study type (RCT, observational, animal, in vitro)
- Funding (industry = potential bias)
- Replication of results
- Verify if retracted: PubMed query `PMID[uid] AND retracted publication[pt]` ("Search tools" section), then WebSearch Retraction Watch if in doubt

## 5. SELF-VERIFICATION phase — Quality checklist

Before writing the report, verify:
- [ ] At least 3 independent sources consulted
- [ ] At least 1 meta-analysis or systematic review found (otherwise report it)
- [ ] No conclusion based on a single study
- [ ] Risks and side effects identified (even if the claim is only about benefits)
- [ ] If no solid evidence found → verdict = "PREMATURE" or "NOT PROVEN"

If a point fails, launch targeted searches before moving to synthesis.

## 6. SYNTHESIS phase — deep thinking

Analyze all evidence with thorough reasoning, weighing contradictory evidence.

Generate the report according to the template in [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md).
Use the evidence levels grid in [EVIDENCE_HIERARCHY.md](EVIDENCE_HIERARCHY.md).

The final report is always in French.

## Rules

- **Minimum 3 independent sources** before any conclusion
- **Never conclude from a single study** — require replication
- **Flag weasel words**: "could", "suggests", "potential" = not proven
- **Prioritize meta-analyses** over isolated studies
- **Mention limitations**: sample size, duration, population studied
- **Search language**: English for scientific databases, French for ANSES/EFSA
- **Graceful degradation**: if an MCP tool or database is unavailable, use the public APIs (PubMed, Europe PMC) and flag it in the report
- **Search cascade**: follow the order WebSearch -> duckduckgo -> tavily, never two engines on the same query
