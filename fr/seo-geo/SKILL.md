---
name: seo-geo
description: "Optimisation GEO (Generative Engine Optimization) pour les moteurs de recherche IA. Audite le potentiel de citation d'un contenu par ChatGPT, Claude, Gemini, Perplexity, Copilot, Google AI Overviews et Google AI Mode. Compare avec des concurrents, extrait les entites et reecrit pour maximiser la visibilite IA. Utiliser cette skill des que l'utilisateur veut optimiser son contenu pour les moteurs IA, ameliorer sa visibilite dans les reponses generatives, ou demande comment apparaitre dans ChatGPT, Perplexity, AI Overviews ou AI Mode."
user-invocable: true
argument-hint: "<sous-commande> [args] — sous-commandes : audit, compare, entities, rewrite"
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

Optimisation du contenu pour maximiser la visibilite et les citations dans les moteurs de recherche IA (ChatGPT, Claude, Gemini, Perplexity, Copilot, Google AI Overviews, Google AI Mode).

## Progression

Copier et suivre cette checklist :

```
- [ ] Sous-commande et cible identifiees
- [ ] Contenu source lu et analyse
- [ ] Phase CRAWLABILITE : accessibilite IA verifiee
- [ ] Phase ANALYSE : 4 dimensions evaluees en parallele
- [ ] Phase SCORING : scores calcules par moteur
- [ ] Phase SYNTHESE : rapport genere avec recommandations actionnables
```

## Sous-commandes

### `audit <fichier-ou-url> [options]`
Analyse le potentiel de citation IA d'un contenu.
- `--detailed` : analyse detaillee
- `--engines <liste>` : moteurs cibles (chatgpt, claude, gemini, perplexity, copilot, ai-overviews, ai-mode)

### `compare <fichier1> <fichier2> [--deep-analysis]`
Compare le potentiel GEO de deux contenus.

### `entities <fichier-ou-url> [--format <type>]`
Extrait les entites cles et genere le balisage Schema.org.

### `rewrite <fichier> [--focus <geo|readability|structure|all>]`
Reecrit le contenu pour ameliorer les scores GEO.

## 1. Lecture du contenu

- Analyser `$ARGUMENTS` pour determiner la sous-commande et la cible.
- Si fichier local : lire avec Read.
- Si URL : fetcher avec WebFetch.
- Si `$ARGUMENTS` est vide, demander via AskUserQuestion.

## 2. Phase CRAWLABILITE — Verification pre-analyse

Avant toute analyse de contenu, verifier que les moteurs IA peuvent acceder au site. Distinguer pour chaque editeur le robot de **recherche/citation** (a autoriser pour etre cite), le robot d'**entrainement** (bloquable sans perdre la visibilite) et le fetcher **declenche par l'utilisateur** :

| Editeur | Recherche / citation | Entrainement | Requete utilisateur |
|---------|---------------------|--------------|---------------------|
| OpenAI (ChatGPT) | `OAI-SearchBot` | `GPTBot` | `ChatGPT-User` (robots.txt peut ne pas s'appliquer) |
| Anthropic (Claude) | `Claude-SearchBot` | `ClaudeBot` | `Claude-User` |
| Perplexity | `PerplexityBot` | — (non utilise pour l'entrainement) | `Perplexity-User` (ignore generalement robots.txt) |
| Google (AI Overviews, AI Mode) | `Googlebot` (seul controle pour la recherche) | `Google-Extended` (jeton robots.txt) | — |
| Microsoft (Copilot, Bing) | `Bingbot` | preference AI Training (voir ci-dessous) | — |
| Apple (Siri, Spotlight, Safari) | `Applebot` | `Applebot-Extended` | — |

Points de controle :

- **robots.txt** : les robots de recherche ci-dessus sont-ils autorises ? Bloquer `GPTBot`, `ClaudeBot`, `Google-Extended` ou `Applebot-Extended` limite l'entrainement sans retirer le site des reponses de recherche correspondantes. OpenAI indique un delai d'environ 24 h pour la prise en compte d'un changement par `OAI-SearchBot`.
- **Google** : AI Overviews et AI Mode ne demandent aucune exigence technique supplementaire — page indexee et eligible a un snippet. `Google-Extended` n'a aucun effet sur l'inclusion dans Search ; il limite l'entrainement et le grounding des autres produits IA de Google (ex. application Gemini). Controles specifiques : le **controle IA generative de Search Console** (exclut le site d'AI Overviews / AI Mode sans effet sur le classement classique), `nosnippet` / `max-snippet` / `data-nosnippet` (limitent l'usage d'un passage comme source), `noindex`. Verifier qu'aucun de ces controles n'est actif par erreur.
- **Microsoft** : de nouvelles preferences AI Training (robots.txt, syntaxe IETF aipref) et AI Grounding (meta/en-tete par page, `Allow` / `DisallowExtended` / `Disallow`) remplacent NoArchive/NoCache, effectives au 1er fevrier 2027 ; les sites utilisant NoArchive/NoCache doivent publier leurs preferences avant le 1er mars 2027. `ai-grounding:disallow` reduit fortement la visibilite dans Copilot.
- **Signal IETF aipref** : Anthropic l'honore depuis le 30 octobre 2026 (une regle robots.txt nommant `ClaudeBot` reste prioritaire) ; Microsoft l'adopte pour AI Training.
- **Cloudflare / WAF** : depuis le 15 septembre 2026, les nouveaux domaines Cloudflare bloquent par defaut les categories Training et Agent sur les pages affichant de la publicite (Search reste autorise). Les crawlers multi-usages (Googlebot, Applebot, Bingbot) sont bloques des que Training est bloque — risque critique pour la visibilite Google/Bing. Verifier aussi Bot Fight Mode et les regles WAF (Perplexity publie ses plages IP a autoriser).
- **llms.txt** : informatif uniquement. Google Search ne l'utilise pas (ni effet positif ni negatif) ; une etude Ahrefs (137K domaines, mai 2026) montre que 97 % des fichiers ne recoivent aucune requete. Ne pas le recommander comme levier GEO.
- **Rendu** : le contenu est-il dans le HTML source ou genere cote client uniquement (SPA sans SSR) ?

Si des robots de recherche sont bloques, le signaler comme probleme critique avant de continuer.

## 3. Phase ANALYSE — 4 agents paralleles

Lancer **en parallele via l'outil Agent** :

**Agent A — Autorite et E-E-A-T**
- Informations d'auteur (bio, qualifications, affiliations)
- Sources de citation (nombre, qualite, liens)
- Dates de publication et modification
- Signaux de confiance (page A propos, mentions legales)
- Mentions authentiques de la marque hors site (presse, YouTube, forums, avis)

**Agent B — Structure et extractibilite**
- Hierarchie des titres (H1-H6)
- Presence d'un resume/TL;DR en debut d'article
- Sections FAQ en fin d'article
- Longueur des paragraphes (cible 50-150 mots)
- Unites semantiques : passages auto-suffisants de 100-300 mots extractibles par les moteurs IA
- Headings formules comme des questions (alignement avec les prompts utilisateur)
- Couverture des sous-questions connexes (query fan-out)
- Transitions logiques entre sections

**Agent C — Qualite des donnees et citations**
- Exactitude du contenu (erreurs factuelles ?)
- Fraicheur (derniere mise a jour, donnees recentes)
- Completude de la couverture du sujet
- Contenu "non-commodity" : point de vue unique, experience de premiere main, donnees proprietaires (recherche originale, benchmarks, frameworks)
- Utilite pratique et actionabilite
- Exemples concrets et etudes de cas

**Agent D — Optimisation technique**
- Indexabilite et eligibilite au snippet (pas de `noindex` / `nosnippet` involontaire)
- Schema.org present (Article, Organization/Person, BreadcrumbList) et coherent avec le texte visible
- Metadonnees OpenGraph completes
- Balises H1-H6 semantiquement correctes
- Attributs alt sur images
- Entity linking (sameAs vers profils et sources externes)

## 4. Phase SCORING

Calculer les scores selon [GEO_SCORING.md](GEO_SCORING.md) :

### Score global (moyenne ponderee des 6 dimensions)
1. Autorite (E-E-A-T)
2. Relations d'entites
3. Structure du contenu
4. Qualite des donnees
5. Densite de citations
6. Optimisation technique

### Scores par moteur IA
Chaque moteur a des poids differents (voir [GEO_SCORING.md](GEO_SCORING.md)) :
- **ChatGPT** : poids fort sur autorite
- **Claude** : poids fort sur structure et relations d'entites
- **Gemini** : poids fort sur autorite et technique (indexation Google, entites)
- **Perplexity** : poids fort sur qualite des donnees et fraicheur
- **Copilot** : poids fort sur structure et technique
- **Google AI Overviews** : poids fort sur technique et E-E-A-T
- **Google AI Mode** : poids fort sur autorite (signaux de marque) et couverture des sous-questions

## 5. Phase SYNTHESE — ultrathink

Analyser l'ensemble des resultats avec un raisonnement approfondi.
Generer le rapport selon [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md).

### Pour `audit`
- Score global + scores par moteur
- Points forts et axes d'amelioration par dimension
- Gains rapides avec impact estime en points
- Plan d'action priorise

### Pour `compare`
- Tableau comparatif dimension par dimension
- Avantages et faiblesses de chaque contenu
- Recommandations pour combler les ecarts

### Pour `entities`
- Liste des entites extraites avec types Schema.org
- Code JSON-LD genere et pret a inserer
- Connexions sameAs recommandees

### Pour `rewrite`
- Contenu reecrit avec les ameliorations appliquees :
  - TL;DR ajoute en debut d'article
  - Definitions explicites des concepts cles
  - Citations de sources avec liens
  - Structure optimisee pour extraction IA (unites semantiques)
  - FAQ en fin d'article
  - Headings en forme de questions

Le rapport final est dans la langue du contenu analyse.

## Regles

- **Penser en prompts, pas en mots-cles** — les utilisateurs posent des questions conversationnelles aux moteurs IA, pas des requetes a mots-cles
- **L'unite de competition GEO est le "claim"** — une phrase verifiable qu'un LLM peut extraire et attribuer
- **Contenu citation-worthy et non-commodity** : recherche originale, donnees proprietaires, experience de premiere main > resume de ce qui existe deja (Google le formule explicitement)
- **Fraicheur critique, sans maquillage** : les moteurs IA privilegient les sources a jour, mais ne changer la date (dateModified) qu'apres une mise a jour substantielle — Google le demande explicitement
- **Passages extractibles** : structurer en unites semantiques auto-suffisantes de 100-300 mots, pour le lecteur d'abord — Google precise qu'aucun "chunking" artificiel, fichier special ou balisage IA n'est necessaire pour ses fonctions IA
- **SEO reste la fondation** : les fonctions IA de Google reposent sur ses systemes de classement, mais via le query fan-out — seulement ~38 % des URLs citees dans AI Overviews sont aussi dans le top 10 de la requete (Ahrefs, mars 2026, contre ~76 % en juillet 2025) — couvrir les sous-questions connexes
- **Mentions hors site authentiques** : les mentions de marque (dont YouTube) sont fortement correlees a la visibilite IA ; les mentions inauthentiques ne servent a rien (Google)
- **Pas de contenu de masse par variante de requete** : creer des pages pour chaque requete fan-out viole la politique Google sur le contenu a grande echelle
- **Graceful degradation** : si un outil n'est pas disponible, continuer avec les autres
- **Pas de references temporelles en dur dans les recommandations** — les criteres evoluent ; les faits de reference ci-dessous sont dates et a reverifier avant chaque audit

## Faits de reference (verifies en novembre 2026)

- Robots OpenAI : https://platform.openai.com/docs/bots
- Robots Anthropic : https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler
- Robots Perplexity : https://docs.perplexity.ai/guides/bots
- Applebot : https://support.apple.com/en-us/119829
- Google — fonctions IA et site : https://developers.google.com/search/docs/appearance/ai-features
- Google — guide d'optimisation IA generative (mythbusting) : https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
- Google — controles IA generative : https://developers.google.com/search/docs/fundamentals/gen-ai-controls
- Google — attribution et factualite : https://developers.google.com/search/docs/fundamentals/gen-ai-attribution-factuality
- Microsoft — preferences training/grounding : https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/
- Cloudflare — nouvelles options IA : https://blog.cloudflare.com/content-independence-day-ai-options/

## Fichiers de support

- **[GEO_SCORING.md](GEO_SCORING.md)** : Dimensions de scoring, ponderations par moteur et calculs
- **[REPORT_TEMPLATE.md](REPORT_TEMPLATE.md)** : Modele de rapport GEO

## Skill connexe

- `/seo` : Audit SEO traditionnel (technique, metadonnees, E-E-A-T, Core Web Vitals)
