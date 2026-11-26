# Rubrique d'Evaluation E-E-A-T

Evaluation structuree de l'Experience, Expertise, Authoritativeness et Trustworthiness.

## 1. Experience — 0-25 points

| Score | Niveau | Caracteristiques |
|-------|--------|------------------|
| 20-25 | Excellent | Experience personnelle directe, demontree et verifiable. Exemples concrets, cas d'etude bases sur l'experience reelle. |
| 15-19 | Bon | Experience professionnelle claire. Quelques exemples pratiques ou references a des projets anterieurs. |
| 10-14 | Acceptable | Connaissance du domaine avec quelques references pratiques. Manque de profondeur. |
| 5-9 | Faible | Connaissance generale, peu d'experience pratique visible. Contenu principalement theorique. |
| 0-4 | Tres faible | Pas d'experience demontrable. Contenu secondaire ou copie. |

### Points de verification
- Auteur nomme ses realisations specifiques
- Inclusion de details concrets de projets anterieurs
- Cas d'etude ou exemples tires de l'experience reelle
- Description claire du role et des responsabilites
- Contenu « non-commodity » : apporte ce qu'un resume de l'existant ou un modele IA ne pourrait pas produire

---

## 2. Expertise — 0-25 points

| Score | Niveau | Caracteristiques |
|-------|--------|------------------|
| 20-25 | Excellent | Expertise pointue demontree. Terminologie technique correcte. Comprehension approfondie et nuancee. |
| 15-19 | Bon | Bonne comprehension du domaine. Utilisation correcte de la terminologie. |
| 10-14 | Acceptable | Connaissance generale solide. Terminologie generalement correcte. |
| 5-9 | Faible | Connaissance basique. Erreurs mineures dans la terminologie. |
| 0-4 | Tres faible | Connaissances insuffisantes. Erreurs factuelles significatives. |

### Points de verification
- Pas d'erreurs factuelles ou terminologiques
- Explications techniques correctes et precises
- Capacite a explorer les nuances du sujet
- References a des concepts avances ou specialises

---

## 3. Authoritativeness (Autorite) — 0-25 points

| Score | Niveau | Caracteristiques |
|-------|--------|------------------|
| 20-25 | Excellent | Auteur reconnu comme expert. Citations par d'autres sources. Publications dans des publications faisant autorite. |
| 15-19 | Bon | Credibilite etablie. Quelques publications ou reconnaissance dans le domaine. |
| 10-14 | Acceptable | Reconnu par ses pairs. Quelques publications ou mentions. |
| 5-9 | Faible | Presence basique dans le domaine. Peu de reconnaissance externe. |
| 0-4 | Tres faible | Aucune autorite etablie. |

### Points de verification
- Bio d'auteur complete avec accreditations
- Liens vers portfolio ou publications anterieures
- Affiliations professionnelles claires
- Certifications ou diplomes pertinents
- Propriete sameAs reliant aux profils externes (LinkedIn, etc.)

---

## 4. Trustworthiness (Fiabilite) — 0-25 points

| Score | Niveau | Caracteristiques |
|-------|--------|------------------|
| 20-25 | Excellent | Contenu transparent et verifiable. Sources citees explicitement avec liens. Divulgation des conflits d'interets. |
| 15-19 | Bon | Contenu generalement fiable. Plupart des sources citees. |
| 10-14 | Acceptable | Sources mentionnees mais pas toujours avec liens directs. |
| 5-9 | Faible | Sources vagues ou incompletes. Faible transparence. |
| 0-4 | Tres faible | Pas de sources citees. Identite de l'auteur douteuse. |

### Points de verification
- Sources citees avec liens directs et accessibles
- Auteur clairement identifie avec contact
- Divulgations explicites des affiliations
- Date de publication/mise a jour visible
- Contenu genere par IA relu et verifie avant publication (y compris title, meta description, donnees structurees, alt text)
- Contexte donne au lecteur sur la facon dont le contenu a ete produit si l'automatisation est importante
- Avis clients authentiques (pas d'avis faux ou incites non divulgues)

---

## Score E-E-A-T Total

**Formule :** (Experience + Expertise + Authority + Trustworthiness) / 4

| Score | Niveau | Interpretation |
|-------|--------|------------------|
| 22-25 | Excellent | Contenu hautement digne de confiance, adapte aux sujets YMYL |
| 18-21 | Bon | Contenu fiable pour la majorite des sujets |
| 14-17 | Acceptable | Contenu publie mais avec reserves |
| 10-13 | Faible | Ameliorations importantes recommandees |
| 0-9 | Tres faible | Revision majeure necessaire |

**Passage au score du rapport (/18)** : cette grille (/25) sert a l'analyse detaillee. Le rapport (`/seo` et `--mode eeat`) utilise la ponderation de `SCORING_GRID.md` section 4 (Experience 6 + Expertise 5 + Autorite 4 + Fiabilite 3 = 18) : noter chaque pilier sur 25 ici, puis le convertir `round(note25 x poids / 25)` (ex. Experience 20/25 -> round(20 x 6 / 25) = 5/6).

---

## Contenu genere par IA

Les Quality Rater Guidelines (citees par la documentation Google sur le contenu IA, mise a jour en octobre 2026) classent au plus bas :
- **Section 4.6.5** : abus de contenu a grande echelle (« scaled content abuse »), y compris pages generees en masse sans valeur ajoutee
- **Section 4.6.6** : contenu principal cree avec peu ou pas d'effort, d'originalite ou de valeur ajoutee

L'usage de l'IA n'est pas penalise en soi : penaliser l'absence de verification, de valeur ajoutee et d'experience. Ces guidelines servent a evaluer les systemes de classement, ce n'est pas un guide de classement.

---

## Sujets YMYL (Your Money Your Life)

Exigence minimale : Score E-E-A-T >= 20

- **Sante** : conseils medicaux, nutrition, supplements, sante mentale
- **Finances** : investissement, retraite, credit, taxes, assurance
- **Securite/Legal** : conseils legaux, securite du foyer
- **Grandes decisions** : immobilier, etudes, carriere

---

## Objectifs standards

- Blog posts : Score E-E-A-T >= 18
- Articles d'autorite : Score E-E-A-T >= 22
- Contenu YMYL : Score E-E-A-T >= 20
- Guides techniques : Score E-E-A-T >= 19
