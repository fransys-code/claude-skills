---
name: science-check
description: "Verifie une affirmation scientifique ou de sante en croisant PubMed, Semantic Scholar, et le web. Produit un rapport structure avec niveaux de preuve, risques et positions officielles. Utiliser cette skill des que l'utilisateur pose une question sur la sante, la nutrition, un complement alimentaire, un medicament, une therapie, ou demande si une affirmation scientifique est vraie, prouvee ou fiable, meme si la question est informelle."
user-invocable: true
argument-hint: "[affirmation a verifier]"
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

Verifie ce que dit la science sur une affirmation donnee, en croisant plusieurs sources et en produisant un rapport structure.

## Progression

Copier et suivre cette checklist :

```
- [ ] Affirmation recuperee et traduite en anglais
- [ ] Phase ORIENTATION : 3 recherches paralleles lancees
- [ ] Phase APPROFONDISSEMENT : sources de reference fetchees
- [ ] Phase VALIDATION : etudes cles verifiees
- [ ] Phase AUTO-VERIFICATION : checklist qualite validee
- [ ] Phase SYNTHESE : rapport genere
```

## Outils de recherche (cascade, a respecter aussi par les sous-agents)

**Moteurs web** — ne passer au niveau suivant que si le precedent ne donne rien d'exploitable, et **ne jamais lancer deux moteurs sur la meme requete** :
1. `WebSearch` — defaut. Index surtout anglophone/US.
2. `mcp__duckduckgo__search` — des que la requete vise des sources **FR/EU** (`region="fr-fr"` : gouv.fr, ANSES, AFP Factuel, Les Decodeurs...) ou si (1) ne trouve rien.
3. `mcp__tavily__tavily_search` — quota payant limite : seulement pour un point a fort enjeu ou (1) et (2) echouent.

**Lire une page** : `WebFetch` ; si vide, tronquee ou bloquee (anti-bot, JS) -> `WebFetch` sur `https://r.jina.ai/<url>`, ou `mcp__duckduckgo__fetch_content`.

**Bases scientifiques** : MCP `paper-search` s'il est disponible (PubMed, arXiv, bioRxiv, medRxiv, Google Scholar). Sinon, APIs publiques sans cle via `curl` :
```bash
# PubMed (NCBI E-utilities) : IDs des meta-analyses / revues systematiques, puis resumes
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&retmax=20&term=$(python3 -c 'import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))' "SUJET AND (meta-analysis[pt] OR systematic review[pt])")"
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esummary.fcgi?db=pubmed&retmode=json&id=PMID1,PMID2"
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=pubmed&rettype=abstract&retmode=text&id=PMID1"

# Europe PMC : recherche + resumes + texte integral open access
curl -s "https://www.ebi.ac.uk/europepmc/webservices/rest/search?format=json&pageSize=20&resultType=core&query=$(python3 -c 'import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1]))' "SUJET")"

# Retractation : un PMID donne est-il retracte ? (count > 0 = retracte)
curl -s "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/esearch.fcgi?db=pubmed&retmode=json&term=PMID%5Buid%5D%20AND%20retracted%20publication%5Bpt%5D"
```
Semantic Scholar (`api.semanticscholar.org/graph/v1/paper/search`) renvoie souvent HTTP 429 sans cle : best-effort pour les citations, ne pas en dependre. Toujours borner la sortie (`| head -c 4000` ou `python3 -m json.tool | head -80`).

## 1. Recuperer l'affirmation

- Si `$ARGUMENTS` est fourni, l'utiliser comme affirmation a verifier.
- Sinon, demander a l'utilisateur via `AskUserQuestion`.
- Formuler la requete de recherche en anglais.

## 2. Phase ORIENTATION — 3 recherches paralleles

Lancer les 3 recherches **en parallele via l'outil Agent** (une par sous-agent). Copier dans le brief de chaque sous-agent la section "Outils de recherche" ci-dessus.

**Agent A — Meta-analyses et revues systematiques**
- WebSearch: `"[sujet] systematic review meta-analysis site:pubmed.ncbi.nlm.nih.gov OR site:cochranelibrary.com"`
- MCP `paper-search` (`search_pubmed`) s'il est disponible, sinon API PubMed avec le filtre `(meta-analysis[pt] OR systematic review[pt])` (section "Outils de recherche")

**Agent B — Risques et effets negatifs**
- WebSearch: `"[sujet] risks side effects adverse scientific evidence"`

**Agent C — Position critique / debunking**
- WebSearch: `"[sujet] claims debunked OR confirmed OR evidence-based science"`

## 3. Phase APPROFONDISSEMENT — Sources de reference

Fetcher les meilleures sources trouvees, en privilegiant les sources fiables listees dans [TRUSTED_SOURCES.md](TRUSTED_SOURCES.md).

Citations et impact : `paper-search` (`search_google_scholar`) s'il est disponible ; Europe PMC donne `citedByCount` ; Semantic Scholar en best-effort.

Positions officielles francaises/europeennes (ANSES, HAS, EFSA, Sante publique France) : `mcp__duckduckgo__search` avec `region="fr-fr"`.

## 4. Phase VALIDATION — Verification croisee

Pour les 3-5 etudes cles identifiees :
- Taille d'echantillon (n=?)
- Type d'etude (RCT, observationnelle, animale, in vitro)
- Financement (industrie = biais potentiel)
- Replication des resultats
- Verifier si retractees : requete PubMed `PMID[uid] AND retracted publication[pt]` (section "Outils de recherche"), puis WebSearch Retraction Watch si doute

## 5. Phase AUTO-VERIFICATION — Checklist qualite

Avant de rediger le rapport, verifier :
- [ ] Au moins 3 sources independantes consultees
- [ ] Au moins 1 meta-analyse ou revue systematique trouvee (sinon le signaler dans le rapport)
- [ ] Aucune conclusion basee sur une seule etude
- [ ] Risques et effets secondaires identifies (meme si l'affirmation ne porte que sur les benefices)
- [ ] Si aucune preuve solide trouvee → verdict = "PREMATURE" ou "NON PROUVE"

Si un point echoue, relancer des recherches ciblees avant de passer a la synthese.

## 6. Phase SYNTHESE — ultrathink

Analyser l'ensemble des preuves avec un raisonnement approfondi, en pesant les preuves contradictoires.

Generer le rapport selon le template dans [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md).
Utiliser la grille de niveaux de preuve dans [EVIDENCE_HIERARCHY.md](EVIDENCE_HIERARCHY.md).

Le rapport final est toujours en francais.

## Regles

- **Minimum 3 sources independantes** avant toute conclusion
- **Ne jamais conclure a partir d'une seule etude** — exiger la replication
- **Signaler les mots weasel** : "pourrait", "suggere", "potentiel" = pas prouve
- **Privilegier les meta-analyses** sur les etudes isolees
- **Mentionner les limites** : taille echantillon, duree, population etudiee
- **Langue des recherches** : anglais pour les bases scientifiques, francais pour ANSES/EFSA
- **Graceful degradation** : si un outil MCP ou une base n'est pas disponible, utiliser les APIs publiques (PubMed, Europe PMC) et le signaler dans le rapport
- **Cascade de recherche** : respecter l'ordre WebSearch -> duckduckgo -> tavily, jamais deux moteurs sur la meme requete
