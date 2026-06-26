# Calculateur d'Âge Biologique PhenoAge

> Outil clinique gratuit basé sur la formule de Levine et al. (2018, *PLOS Medicine*) pour estimer l'âge biologique à partir d'un bilan sanguin standard.

[![GitHub Pages](https://img.shields.io/badge/demo-live-success)](https://jetpod.github.io/phenoage-calculator/)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![Made by NutricellScience](https://img.shields.io/badge/made%20by-NutricellScience-01696F)](https://nutricellscience.blog)

🇫🇷 [**Lancer le calculateur**](https://jetpod.github.io/phenoage-calculator/) · 🇬🇧 [**English version**](https://jetpod.github.io/phenoage-calculator/?lang=en)

---

## 🎯 Concept

Les tests d'âge biologique épigénétiques (Horvath, GrimAge, DunedinPACE) coûtent **150 à 500 €** et nécessitent un prélèvement spécifique. Le **PhenoAge** de Levine (2018) propose une alternative **gratuite** basée sur 9 biomarqueurs disponibles dans un bilan sanguin standard, souvent remboursé en France.

Performance comparée : le PhenoAge prédit la mortalité toutes causes avec un **hazard ratio de 1,14 [IC 95 % 1,10–1,18] par écart-type d'accélération**, validé sur la cohorte NHANES III (n = 9 926), répliqué sur UK Biobank, Framingham et Rotterdam.

---

## 🧪 Biomarqueurs requis

| Biomarqueur | Unité SI | Norme indicative |
|---|---|---|
| Âge chronologique | années | — |
| Albumine | g/L | 35–50 |
| Créatinine | µmol/L | F 45–90 · H 60–110 |
| Glucose à jeun | mmol/L | 3,9–5,5 |
| CRP (idéalement hs-CRP) | mg/L | < 3 (idéal < 1) |
| Lymphocytes | % | 20–40 |
| VGM (MCV) | fL | 80–100 |
| IDR (RDW-CV) | % | 11,5–14,5 |
| Phosphatase alcaline (PAL) | U/L | 40–130 |
| Leucocytes (WBC) | 10³/µL | 4,0–10,0 |

Tous ces examens sont prescriptibles par tout médecin et habituellement pris en charge par l'Assurance Maladie en France.

---

## 📐 Formule

Le calcul applique l'équation de mortalité Gompertz à 10 ans de Levine et al. (2018), puis convertit cette mortalité en âge phénotypique :

```
xb = -19,907
   + (-0,0336 × albumine_g/L)
   + ( 0,0095 × créatinine_µmol/L)
   + ( 0,1953 × glucose_mmol/L)
   + ( 0,0954 × ln(CRP_mg/dL))
   + (-0,0120 × lymphocytes_%)
   + ( 0,0268 × VGM_fL)
   + ( 0,3306 × RDW_%)
   + ( 0,00188 × PAL_U/L)
   + ( 0,0554 × WBC_10³/µL)
   + ( 0,0804 × âge_années)

γ = 0,0077
Mortalité_10ans = 1 − exp(−exp(xb) × (exp(γ × 120) − 1) / γ)
PhenoAge = 141,50 + ln(−0,00553 × ln(1 − Mortalité_10ans)) / 0,090165
```

**Note importante sur les unités** : la formule originale utilise des unités américaines (albumine g/dL, créatinine mg/dL, glucose mmol/L, CRP mg/dL). Cette implémentation convertit automatiquement les unités SI françaises vers les unités algorithmiques avant calcul.

---

## 🔬 Source primaire

> **Levine ME, Lu AT, Quach A, Chen BH, Assimes TL, Bandinelli S, et al.** An epigenetic biomarker of aging for lifespan and healthspan. *Aging (Albany NY)*. 2018;10(4):573-591.
> DOI : [10.18632/aging.101414](https://doi.org/10.18632/aging.101414)

Publication méthodologique complémentaire :

> **Liu Z, Kuo PL, Horvath S, Crimmins E, Ferrucci L, Levine M.** A new aging measure captures morbidity and mortality risk across diverse subpopulations from NHANES IV: A cohort study. *PLOS Medicine*. 2018;15(12):e1002718.
> DOI : [10.1371/journal.pmed.1002718](https://doi.org/10.1371/journal.pmed.1002718)

---

## ⚙️ Stack technique

- **HTML/CSS/JS vanilla** (zéro dépendance, zéro build)
- **Calcul 100 % côté client** — aucune donnée n'est envoyée à un serveur
- **Pas de cookies, pas de tracking, pas de localStorage**
- **Bilingue FR/EN** (i18n natif via `data-i18n`, bascule par bouton ou paramètre `?lang=en`)
- **Schema.org** : `MedicalWebPage`, `SoftwareApplication`, `FAQPage`
- **Accessibilité** : labels associés, focus visible, contraste WCAG AA
- **Responsive** : grille adaptative, design mobile-first

---

## 🚀 Déploiement local

```bash
git clone https://github.com/JETPOD/phenoage-calculator.git
cd phenoage-calculator
# Ouvrir index.html dans un navigateur (aucun build requis)
python3 -m http.server 8000  # ou n'importe quel serveur statique
```

---

## 🩺 Avertissement médical

Cet outil est destiné à **l'éducation et à la sensibilisation grand public**. Il ne remplace **en aucun cas** un avis médical, un diagnostic ou un traitement. Le PhenoAge est un indicateur épidémiologique de risque populationnel, **pas un diagnostic individuel**.

En cas de doute sur vos résultats biologiques, **consultez votre médecin traitant**.

---

## 📜 Licence

Code : [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) — réutilisation libre à but non commercial avec attribution.
Formule Levine 2018 : domaine académique, publication open access.

---

## 👤 Auteur

**Dr Jean-Etienne Podik** — médecin de santé publique, spécialiste hygiène hospitalière.
Blog : [nutricellscience.blog](https://nutricellscience.blog) — science evidence-based en français.

Issues, PR et suggestions bienvenues.
