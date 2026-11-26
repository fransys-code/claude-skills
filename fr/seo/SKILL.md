---
name: seo
description: "Audit SEO technique et on-page d'un projet web. Couvre metadonnees, donnees structurees, contenu, E-E-A-T, Core Web Vitals, AI Overviews / AI Mode, crawlers IA et scoring. Utiliser cette skill des que l'utilisateur demande un audit SEO, veut verifier ses metadonnees, optimiser son referencement, ameliorer son score technique, ou pose une question sur le SEO d'un site ou d'une page."
user-invocable: true
argument-hint: "[chemin ou URL] [--mode quick|full|eeat] — ou sous-commande : metadata, structured-data, robots-txt, llms-txt"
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

# SEO — Audit & Optimisation On-Page

Audit SEO technique et on-page. Couvre l'analyse technique, le contenu, les metadonnees, les donnees structurees, E-E-A-T, la visibilite IA et les fichiers de configuration.

## Progression

Copier et suivre cette checklist :

```
- [ ] Cible identifiee et mode determine
- [ ] Type de projet detecte (Next.js App/Pages Router, autre)
- [ ] Phase TECHNIQUE : infrastructure et performance analysees
- [ ] Phase CONTENU : structure, qualite et optimisation evaluees
- [ ] Phase METADONNEES : title, description, OG, canonical verifiees
- [ ] Phase STRUCTURED DATA : JSON-LD et schemas valides
- [ ] Phase E-E-A-T : autorite et credibilite evaluees
- [ ] Phase AI VISIBILITY : eligibilite AI Overviews / AI Mode et acces des crawlers IA verifies
- [ ] Phase SYNTHESE : rapport genere avec score et recommandations
```

## 1. Detection et validation

- Analyser `$ARGUMENTS` pour determiner le mode et la cible.
- Si `$ARGUMENTS` est vide, utiliser le repertoire courant en mode quick.
- Detecter le type de projet (Next.js App Router / Pages Router / HTML / autre).
- Detecter la langue du contenu (FR/EN/autre).

**Modes disponibles :**
- `--mode quick` (defaut) : fichier ou repertoire cible, verifications essentielles
- `--mode full` : projet entier, 7 dimensions de scoring (voir [SCORING_GRID.md](SCORING_GRID.md))
- `--mode eeat` : analyse ciblee E-E-A-T (voir [EEAT_RUBRIC.md](EEAT_RUBRIC.md))

**Sous-commandes :**
- `metadata <chemin> [--brand "Marque"]` : genere Title, Meta Description, Open Graph, Canonical
- `structured-data <chemin> [schema-type]` : genere JSON-LD avec detection auto du type Schema.org
- `robots-txt [domain]` : genere un robots.txt optimise, en distinguant crawlers de recherche, d'entrainement et agents utilisateurs
- `llms-txt [--verbose]` : genere un fichier llms.txt (format llmstxt.org) — optionnel, sans effet sur Google Search

## 2. Phase TECHNIQUE — 3 analyses paralleles

Lancer **en parallele via l'outil Agent** :

**Agent A — Infrastructure et configuration**
- Verifier robots.txt, sitemap XML, llms.txt (optionnel)
- Verifier HTTPS, redirections, structure des URLs (tirets plutot que underscores pour separer les mots)
- Verifier la configuration mobile (viewport, responsive)
- Verifier le poids du HTML : Googlebot n'indexe que les 2 premiers Mo (non compresses) de chaque fichier HTML/ressource, 64 Mo pour un PDF
- Sites JavaScript : `noindex` et canonical coherents entre HTML initial et HTML rendu (ne pas compter sur JS pour retirer un `noindex`) ; les pages non-200 peuvent ne pas etre rendues

**Agent B — Performance et Core Web Vitals**
- Evaluer les 3 Core Web Vitals sur donnees terrain au 75e percentile : LCP <= 2,5 s, INP <= 200 ms, CLS <= 0,1
- Verifier minification CSS/JS, compression GZIP/Brotli
- Verifier optimisation images (WebP/AVIF, lazy loading, alt text)

**Agent C — Compatibilite AI et crawlers**
- Verifier que les crawlers de **recherche** IA ne sont pas bloques (OAI-SearchBot, Claude-SearchBot, PerplexityBot, Applebot, Bingbot, Googlebot) ; le blocage des crawlers d'**entrainement** (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended) est un choix business, pas une erreur SEO
- Verifier le CDN/WAF : Cloudflare bloque les bots IA par defaut pour les nouveaux domaines depuis juillet 2025, et depuis le 15 septembre 2026 bloquer la categorie « Training » bloque aussi les crawlers multi-usages (Googlebot, Applebot, Bingbot) — risque critique de desindexation
- Verifier l'eligibilite aux fonctionnalites IA de Google : page indexable avec snippet (pas de `nosnippet` / `max-snippet` restrictif involontaire) et controle Search Console « Search generative AI » sur « Inclure » (sauf exclusion deliberee)
- llms.txt : presence a noter mais non bloquante — Google indique ne pas l'utiliser

## 3. Phase CONTENU — Analyse de la qualite

- Structure des titres : H1 unique, hierarchie H1-H6 logique
- Couverture du sujet : la page repond-elle completement a l'intention ? Pas de longueur ideale selon Google — le nombre de mots n'est qu'un indicateur
- Liens internes pertinents avec ancres descriptives
- Images et videos de qualite avec alt text, formats modernes
- Contenu « non-commodity » : point de vue unique, experience de premiere main, donnees propres (signal « Information Gain ») plutot que reformulation de l'existant
- Structures lisibles favorisant Featured Snippets et fonctionnalites IA : sections titrees, tableaux, definitions, listes
- Pas de « chunking » artificiel ni de reecriture specifique IA : Google indique que ce n'est pas necessaire
- Pas de pages creees en masse pour couvrir chaque variante de requete (« fan-out ») : risque de spam « scaled content abuse »

## 4. Phase METADONNEES

- Title : present, unique, descriptif, mot-cle principal ; viser ~50-60 caracteres (indicatif : pas de limite officielle, Google tronque selon la largeur de l'ecran, quelle que soit la langue)
- Meta Description : presente, unique, resume pertinent ; viser ~150-160 caracteres (indicatif)
- Open Graph : og:title, og:description, og:image (1200x630px min, representative de la page — pas le logo ni une image pleine de texte), og:url, og:type
- og:image et `primaryImageOfPage` (Schema.org) sont utilises par Google pour choisir la vignette dans Search et Discover
- Canonical URL correctement declare
- hreflang si multilingue

## 5. Phase STRUCTURED DATA

- JSON-LD present et valide (format recommande par Google)
- Type correct selon la page (Article, Product, Organization, LocalBusiness, BreadcrumbList, VideoObject, ProfilePage, DiscussionForumPosting, QAPage…)
- Champs obligatoires remplis selon le type
- **FAQPage** : les rich results FAQ ne s'affichent plus dans Google depuis le 7 mai 2026 (documentation retiree en juin 2026). Le balisage reste du Schema.org valide et sans effet negatif, mais n'apporte plus de rich result
- **Types retires des resultats Google** : HowTo, Practice Problem (doc retiree janvier 2026), Sitelinks Search Box, Course Info, Claim Review, Estimated Salary, Learning Video, Special Announcement, Vehicle Listing. Dataset n'est utilise que par Dataset Search
- **Toujours supportes** (ne pas les classer comme deprecies) : QAPage (nouvelles proprietes en mars 2026), Book Actions, Discussion Forum
- Validation via Google Rich Results Test

## 6. Phase E-E-A-T

Evaluer selon la grille dans [EEAT_RUBRIC.md](EEAT_RUBRIC.md) :
- **Experience** : etudes de cas, exemples concrets, experience de premiere main
- **Expertise** : biographie d'auteur, accreditations, langage professionnel
- **Autorite** : citations externes, contenu unique et original
- **Fiabilite** : page "A propos", mentions legales, contact, frequence de mise a jour, contenu IA verifie

Secteurs YMYL (sante, finance) : exigence renforcee.

## 7. Phase SYNTHESE — ultrathink

Analyser l'ensemble des resultats avec un raisonnement approfondi.

**Mode quick :**
- Resume executif avec etat general
- Points conformes et points a ameliorer par priorite
- Recommandations immediates avec effort/impact

**Mode full :**
- Calculer les scores selon [SCORING_GRID.md](SCORING_GRID.md) (7 dimensions, 100 points)
- Generer le rapport selon [REPORT_TEMPLATE.md](REPORT_TEMPLATE.md)
- Feuille de route par priorite

**Mode eeat :**
- Score E-E-A-T detaille avec plan d'action

Le rapport final est dans la langue du contenu analyse.

## Contexte de veille (etat au 2026-11-26)

A verifier avant d'attribuer une variation de trafic a un probleme technique :
- **Mises a jour Google 2026** : core updates de mars, mai et novembre ; **core update de decembre 2026 en cours de deploiement depuis le 24 novembre 2026** ; spam updates de mars, juin, aout et septembre ; Discover core update en fevrier. Source a jour : Google Search Status Dashboard
- **Nouvelle regle anti-spam** (avril 2026) : « back button hijacking » (manipulation de l'historique empechant le retour arriere), y compris via scripts publicitaires tiers
- **Search Console** (deploye mondialement au 31 aout 2026) : rapport « Generative AI performance » (impressions AI Overviews / AI Mode) et controle « Search generative AI » (inclusion/exclusion des fonctionnalites IA de Search)

## Regles

- **Toujours lire les fichiers avant de juger** — ne pas deviner le contenu
- **Prioriser les problemes critiques** : titre/description manquants, H1 absent, noindex par erreur, Googlebot bloque par le CDN/WAF
- **Distinguer critique / important / recommande** dans les corrections
- **Ne pas recommander FAQPage pour obtenir un rich result** (plus affiche par Google)
- **Ne pas recommander des schemas retires** (HowTo, Special Announcement, Practice Problem, etc.)
- **Ne pas presenter llms.txt, le « chunking » ou un balisage special IA comme leviers Google** — Google indique explicitement ne pas les utiliser
- **Seuils de longueur indicatifs** : title et description sont tronques selon la largeur d'affichage, pas selon la langue
- **Graceful degradation** : si un outil n'est pas disponible, continuer avec les autres
- **Criteres evolutifs** — se baser sur les standards actuels et reverifier les dates de la section veille

## Fichiers de support

- **[SCORING_GRID.md](SCORING_GRID.md)** : Criteres et baremes de scoring (7 dimensions, 100 points)
- **[CHECKLIST.md](CHECKLIST.md)** : Elements a verifier par categorie
- **[EEAT_RUBRIC.md](EEAT_RUBRIC.md)** : Rubrique d'evaluation E-E-A-T detaillee
- **[REPORT_TEMPLATE.md](REPORT_TEMPLATE.md)** : Structure du rapport de sortie

## Skill connexe

- `/seo-geo` : Optimisation pour moteurs de recherche IA (ChatGPT, Claude, Gemini, Perplexity, AI Overviews)
