# Checklist d'audit SEO

Elements a verifier systematiquement lors d'un audit SEO.

## Metadonnees

### Title Tag
- [ ] Present sur toutes les pages
- [ ] Longueur indicative ~50-60 caracteres (pas de limite officielle, troncature selon la largeur d'ecran, toutes langues)
- [ ] Contient le mot-cle principal
- [ ] Unique pour chaque page, sans texte repetitif (boilerplate)
- [ ] Format : [mot-cle] | [Brand]

### Meta Description
- [ ] Present sur toutes les pages
- [ ] Longueur indicative ~150-160 caracteres
- [ ] Contient CTA ou contexte pertinent
- [ ] Unique par page

### Open Graph
- [ ] og:title present
- [ ] og:description present
- [ ] og:image present (1200x630px minimum), representative de la page (pas de logo generique, pas d'image chargee de texte, pas de ratio extreme)
- [ ] og:url avec canonical
- [ ] og:type correct (article, website, etc.)
- [ ] og:locale si multilingue

### Canonicals & Alternatives
- [ ] Canonical URL declare (rel="canonical")
- [ ] Pointe vers la version correcte
- [ ] Canonical identique dans le HTML initial et le HTML rendu par JavaScript (ou absent du HTML initial)
- [ ] hreflang si multilingue
- [ ] Pas de chaines de redirections

### Technical Meta Tags
- [ ] Viewport configure (meta viewport)
- [ ] Charset declare (UTF-8)
- [ ] robots meta dans le `<head>` si besoin (noindex sur pages test)
- [ ] Pas de `noindex` dans le HTML initial sur une page destinee a etre indexee (JS ne le retire pas de facon fiable)
- [ ] Pas de `nosnippet` / `max-snippet` restrictif involontaire (exclut aussi des AI Overviews et AI Mode)

---

## Contenu

### Structure des titres (H1-H6)
- [ ] Un seul H1 par page
- [ ] H1 contient mot-cle principal
- [ ] Hierarchie logique (H1 > H2 > H3, pas de sauts)
- [ ] H2-H6 contiennent mots-cles secondaires
- [ ] Titres descriptifs et informatifs

### Contenu textuel
- [ ] Couvre completement l'intention de recherche (pas de longueur ideale ; le nombre de mots n'est qu'un indicateur)
- [ ] Contenu « non-commodity » : point de vue unique, experience de premiere main, donnees propres (Information Gain)
- [ ] Texte original (pas de contenu duplique)
- [ ] Paragraphes bien structures (< 150 mots)
- [ ] Listes a puces ou numerotees si applicable
- [ ] Pas de pages creees en masse pour chaque variante de requete (risque « scaled content abuse »)

### Images et Multimedia
- [ ] Toutes images ont texte alt descriptif
- [ ] Noms de fichiers descriptifs
- [ ] Compression optimisee (< 200KB par image)
- [ ] Format moderne (WebP/AVIF avec fallback)
- [ ] Lazy loading des images (hors image LCP)
- [ ] Images et videos de qualite en appui du texte (opportunites supplementaires dans les fonctionnalites IA)

### Liens internes
- [ ] Ancres descriptives (pas "cliquez ici")
- [ ] Au minimum 3-5 liens internes pertinents
- [ ] Liens vers pages piliers depuis contenu connexe
- [ ] Pas de liens casses internes

### Optimisation pour fonctionnalites IA et Featured Snippets
- [ ] Sections clairement titrees (titres en forme de question si pertinent)
- [ ] Tableaux comparatifs si applicable
- [ ] Definitions concises en debut de section
- [ ] Listes numerotees pour procedures
- [ ] Reponse directe suivie d'elaboration
- [ ] Contenu visible sans interaction (pas cache derriere onglets/accordeons) et ancres `#fragment` preservees, pour les liens profonds « Read more »
- [ ] Pas de « chunking » artificiel ni de reecriture specifique IA (inutile selon Google)

---

## Technique

### Architecture du site
- [ ] Structure logique (repertoires coherents)
- [ ] Profondeur max 3-4 niveaux
- [ ] Menu de navigation clair
- [ ] Breadcrumbs presents sur pages imbriquees

### URLs
- [ ] URLs courtes et descriptives
- [ ] Format lisible (/blog/seo-audit, pas /blog/p=123)
- [ ] Mots separes par des tirets (`-`) plutot que des underscores (`_`)
- [ ] HTTPS sur tous les domaines
- [ ] Redirections 301 si changement d'URL

### Crawl et rendu
- [ ] HTML et chaque ressource (CSS/JS) < 2 Mo non compresses (Googlebot ignore la suite) ; PDF < 64 Mo
- [ ] Contenu principal present dans les pages en HTTP 200 (les pages non-200 peuvent ne pas etre rendues)
- [ ] Pas de manipulation de l'historique empechant le retour arriere (« back button hijacking », regle anti-spam depuis avril 2026), y compris via scripts publicitaires

### Fichiers de configuration
- [ ] robots.txt present et optimise
- [ ] Sitemap XML valide
- [ ] llms.txt (format llmstxt.org) : optionnel — Google indique ne pas l'utiliser et qu'il n'a aucun effet sur le classement ; utile seulement pour d'autres services
- [ ] Favicon present (format supporte par Google Search)

### Crawlers IA (robots.txt)

| Editeur | Recherche / citation | Entrainement | Action utilisateur |
|---------|----------------------|--------------|--------------------|
| OpenAI | OAI-SearchBot | GPTBot | ChatGPT-User (robots.txt peut ne pas s'appliquer) |
| Anthropic | Claude-SearchBot | ClaudeBot | Claude-User |
| Perplexity | PerplexityBot | — | Perplexity-User |
| Google | Googlebot (Search, AI Overviews, AI Mode) | Google-Extended (token, aussi grounding hors Search) | Google-Agent |
| Apple | Applebot | Applebot-Extended (token) | — |

- [ ] Crawlers de recherche non bloques (OAI-SearchBot, Claude-SearchBot, PerplexityBot, Applebot, Bingbot, Googlebot)
- [ ] Blocage des crawlers d'entrainement (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended) uniquement si choix delibere — Google-Extended n'a aucun effet sur Search ni sur AI Overviews / AI Mode
- [ ] Optionnel : signal IETF (brouillon) `User-Agent: __usage_ai-training` pour exprimer un refus d'entrainement, pris en compte par Anthropic depuis le 30 octobre 2026

### CDN / WAF (Cloudflare)
- [ ] Reglages « AI crawlers » verifies : blocage par defaut des bots IA pour les nouveaux domaines depuis juillet 2025
- [ ] Depuis le 15 septembre 2026 : categories Search / Agent / Training ; Training et Agent bloques par defaut sur les pages avec publicite (nouveaux domaines) ; **bloquer Training bloque aussi Googlebot, Applebot et Bingbot** (crawlers multi-usages) — critique pour l'indexation
- [ ] robots.txt gere par Cloudflare : verifier la ligne `Content-Signal` ajoutee (ex. `search=yes,ai-train=no,use=reference`) et sa coherence avec la strategie

### Search Console
- [ ] Controle « Search generative AI » (Parametres) sur « Inclure » sauf exclusion deliberee des AI Overviews / AI Mode / Discover IA
- [ ] Rapport « Generative AI performance » consulte (impressions AI Overviews et AI Mode)

### Mobile & Responsive
- [ ] Test responsive sur 375px-1920px
- [ ] Boutons/liens cliquables (48px minimum)
- [ ] Texte lisible sans zoom
- [ ] Images optimisees pour mobile

### Performance (Core Web Vitals, donnees terrain au 75e percentile)
- [ ] Largest Contentful Paint (LCP) <= 2,5 s
- [ ] Interaction to Next Paint (INP) <= 200 ms
- [ ] Cumulative Layout Shift (CLS) <= 0,1
- [ ] Minification CSS/JS
- [ ] Compression GZIP/Brotli activee

### HTTPS & Securite
- [ ] Certificat SSL/TLS valide
- [ ] Redirection HTTP > HTTPS
- [ ] Pas de contenu mixte HTTP/HTTPS

---

## Donnees structurees

### JSON-LD
- [ ] Present sur pages principales
- [ ] Valide selon Google Rich Results Test
- [ ] Type correct (Article, BlogPosting, WebPage, etc.)
- [ ] Image preferee indiquee (`primaryImageOfPage` ou `image` sur l'entite principale)

### Schemas selon type de page

**Articles / Blog :**
- [ ] @type: Article ou BlogPosting
- [ ] headline, datePublished, dateModified, author, image

**Produits :**
- [ ] @type: Product
- [ ] name, description, image, price, priceCurrency
- [ ] Merchant listing : `category`, periode de promotion (`validFrom` / `validThrough` / `priceValidUntil`), politique de retour et de livraison si applicable

**Avis :**
- [ ] Pas d'avis faux ou incites non divulgues (consigne review snippet de juillet 2026)
- [ ] Une seule facon d'indiquer l'element evalue (pas d'imbrication ambigue)

**Video :**
- [ ] @type: VideoObject avec `creator` (ou `author`) si pertinent

**Organisation :**
- [ ] @type: Organization
- [ ] name, logo, contactPoint, sameAs

**Local Business :**
- [ ] @type: LocalBusiness
- [ ] name, address, telephone, geo, openingHours

### Restrictions et deprecations
- [ ] FAQPage : rich results FAQ plus affiches par Google depuis le 7 mai 2026 — ne pas le recommander pour un gain SEO (balisage valide, sans effet negatif)
- [ ] HowTo : rich result retire
- [ ] Practice Problem : retire (documentation supprimee en janvier 2026)
- [ ] Sitelinks Search Box : retire
- [ ] Course Info, Claim Review, Estimated Salary, Learning Video, Special Announcement, Vehicle Listing : retires (annonce juin 2025)
- [ ] Dataset : utilise uniquement par Dataset Search, pas par Google Search
- [ ] QAPage, Discussion Forum, Book Actions : **toujours supportes**

---

## E-E-A-T et Credibilite

### Experience
- [ ] Etudes de cas ou exemples concrets
- [ ] Partage d'experience professionnelle de premiere main
- [ ] Profondeur technique demontree

### Expertise
- [ ] Biographie d'auteur presente
- [ ] Accreditations ou certifications mentionnees
- [ ] Langage technique approprie au domaine

### Autorite
- [ ] Citations d'etudes ou sources externes
- [ ] Contenu original non duplique
- [ ] Entite sameAs reliant aux profils externes

### Fiabilite
- [ ] Page "A propos" complete
- [ ] Mentions legales et politique de confidentialite
- [ ] Contact clair (formulaire, email)
- [ ] Frequence de mise a jour reguliere
- [ ] Contenu genere par IA relu et verifie, y compris title, meta description, donnees structurees et alt text

---

## Priorite de correction

### Critique (impact immediat)
- Title ou Description manquants
- H1 absent ou multiple
- Images sans alt
- Contenu duplique
- Erreurs d'indexation (noindex par erreur)
- Googlebot ou crawlers de recherche IA bloques involontairement (robots.txt, CDN/WAF)
- Back button hijacking (regle anti-spam)

### Important (1-2 semaines)
- Open Graph manquants
- JSON-LD absent ou invalide
- Contenu mince ne repondant pas a l'intention
- Liens casses internes
- Mobile non-optimise
- Exclusion involontaire des fonctionnalites IA (nosnippet, controle Search Console)

### Recommande (roadmap)
- Social Cards completes
- Article byline/author bio
- Contenu non-commodity (experience, donnees propres)
- llms.txt si utile pour des services tiers (aucun effet Google)
