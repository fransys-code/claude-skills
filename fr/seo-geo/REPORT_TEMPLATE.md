# Modele de rapport GEO

Modele utilise par la skill seo-geo pour les rapports de visibilite en recherche IA.

---

## Rapport d'audit GEO

```markdown
# Rapport d'optimisation GEO

**Date :** [DATE]
**Contenu analyse :** [CHEMIN ou URL]
**Type :** [Audit | Comparatif]
**Moteurs cibles :** [ChatGPT, Claude, Gemini, Perplexity, Copilot, AI Overviews, AI Mode]

---

## Resume executif

**Score GEO global :** [XX]/100 — [Excellent | Bon | Moyen | Faible | Critique]

### Points cles
- [Point positif principal]
- [Point de preoccupation principal]
- [Opportunite principale]

---

## Crawlabilite IA

| Verification | Statut |
|-------------|--------|
| OAI-SearchBot accessible (ChatGPT search) | [OK / BLOQUE] |
| Claude-SearchBot / Claude-User accessibles | [OK / BLOQUE] |
| PerplexityBot accessible | [OK / BLOQUE] |
| Googlebot accessible (AI Overviews, AI Mode) | [OK / BLOQUE] |
| Bingbot accessible (Copilot) | [OK / BLOQUE] |
| Robots d'entrainement (GPTBot, ClaudeBot, Google-Extended, Applebot-Extended) | [Autorises / Bloques — choix editorial, non penalisant] |
| Controle IA generative Search Console | [Site inclus / Exclu / Non verifiable] |
| nosnippet / max-snippet / data-nosnippet | [Aucun / Volontaire / Involontaire] |
| Preferences Microsoft AI Training / AI Grounding | [Allow (defaut) / DisallowExtended / Disallow] |
| Cloudflare/WAF (blocage Training/Agent, Bot Fight Mode) | [OK / BLOQUE / Non detecte] |
| llms.txt | [Present / Absent] (informatif, non score) |
| Rendu HTML serveur | [OK / SPA client-only] |

---

## Scores par dimension

### 1. Autorite (E-E-A-T) : [XX]/100
**Elements positifs :**
- [Positif 1]

**Axes d'amelioration :**
- [Probleme 1] (Impact : -X points)

**Recommandations :**
1. [Action] (Gain estime : +X points)

---

### 2. Relations d'entites : [XX]/100
[Meme format]

### 3. Structure du contenu : [XX]/100
[Meme format]

### 4. Qualite des donnees : [XX]/100
[Meme format]

### 5. Densite de citations : [XX]/100
[Meme format]

### 6. Optimisation technique : [XX]/100
[Meme format]

---

## Performance par moteur IA

| Moteur | Score | Point fort | Point faible |
|--------|-------|------------|--------------|
| ChatGPT | [XX] | [Dimension] | [Dimension] |
| Claude | [XX] | [Dimension] | [Dimension] |
| Gemini | [XX] | [Dimension] | [Dimension] |
| Perplexity | [XX] | [Dimension] | [Dimension] |
| Copilot | [XX] | [Dimension] | [Dimension] |
| AI Overviews | [XX] | [Dimension] | [Dimension] |
| AI Mode | [XX] | [Dimension] | [Dimension] |

**Moteur le plus fort :** [Moteur] ([XX]/100)
**Moteur avec le plus de potentiel :** [Moteur] ([XX]/100)

---

## Gains rapides

### Priorite haute (Impact +15-30 points)
1. **[Action]**
   - Probleme : [Description]
   - Solution : [Actions detaillees]
   - Gain estime : +[XX] points
   - Effort : [Bas | Moyen | Eleve]

### Priorite moyenne (Impact +5-15 points)
1. **[Action]**
   - [Meme format]

### Priorite basse (Impact +1-5 points)
1. **[Action]**
   - [Meme format]

---

## Plan d'action

### Immediat (cette semaine)
- [ ] [Action 1] — Gain : +[X] points
- [ ] [Action 2] — Gain : +[X] points

### Court terme (ce mois)
- [ ] [Action 3] — Gain : +[X] points

### Long terme (3 mois)
- [ ] [Action 4] — Gain : +[X] points

**Projection** : Score actuel [XX]/100 > Score cible [YY]/100

---

## KPIs a suivre

| KPI | Valeur actuelle | Cible | Outil de suivi |
|-----|----------------|-------|----------------|
| AI Citation Share | [A mesurer] | [Cible] | Bing Webmaster Tools / SE Ranking / Otterly AI |
| Citation Sentiment | [A mesurer] | Positif | Peec AI |
| Impressions IA Google | [A mesurer] | [Cible] | Search Console (Generative AI performance) |
| Citations Copilot | [A mesurer] | [Cible] | Bing Webmaster Tools (AI Performance) |
| Trafic referent IA | [A mesurer] | [Cible] | Analytics (`utm_source=chatgpt.com`, referents IA) |
```

---

## Rapport comparatif

```markdown
# Comparaison GEO

**Date :** [DATE]
**Contenu A :** [CHEMIN ou URL]
**Contenu B :** [CHEMIN ou URL]

---

## Scores globaux

| Dimension | Contenu A | Contenu B | Ecart |
|-----------|-----------|-----------|-------|
| Autorite | [XX] | [XX] | [+/-X] |
| Entites | [XX] | [XX] | [+/-X] |
| Structure | [XX] | [XX] | [+/-X] |
| Donnees | [XX] | [XX] | [+/-X] |
| Citations | [XX] | [XX] | [+/-X] |
| Technique | [XX] | [XX] | [+/-X] |
| **Global** | **[XX]** | **[XX]** | **[+/-X]** |

---

## Avantages de A sur B
- [Avantage 1 avec detail]

## Avantages de B sur A
- [Avantage 1 avec detail]

---

## Recommandations pour combler les ecarts
1. [Action prioritaire]
2. [Action secondaire]
```

---

## Notes

- Remplacer `[XX]` par les scores calcules
- Remplacer `[TEXTE]` par le contenu pertinent
- Adapter les sections selon la sous-commande (audit/compare/entities/rewrite)
