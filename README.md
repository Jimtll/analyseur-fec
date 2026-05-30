# Analyseur FEC

Outil web qui transforme un **Fichier des Écritures Comptables (FEC)** en classeur Excel d'analyse, conforme **PCG ANC 2022-06**.

100 % navigateur — aucune donnée n'est envoyée sur un serveur, tout est traité en local.

## Utilisation

**Option 1 — En ligne** (recommandé) : ouvrir l'URL GitHub Pages du repo.

**Option 2 — Local** : télécharger `index.html` et l'ouvrir dans un navigateur (Chrome, Firefox, Safari, Edge récents).

Ensuite :

1. Glisser-déposer un fichier FEC (`.txt`, `.csv`, `.tsv`)
2. Cliquer sur **Générer le classeur Excel**
3. Le fichier `<nom>_analyse.xlsx` est téléchargé automatiquement

## Formats acceptés

- **Délimiteur** : tabulation, pipe (`|`) ou point-virgule — détection automatique
- **Montants** : colonnes `Debit`/`Credit` **OU** `Montant`/`Sens` (D/C) — les deux formats sont supportés
- **Encodage** : UTF-8

## Onglets générés

Le classeur contient **11 feuilles** et **4 tableaux croisés dynamiques** prêts à l'emploi :

| Catégorie | Onglet | Contenu |
|---|---|---|
| Source | `FEC_Brut` | Écritures + colonnes calculées (Solde, Mois, TFT_Rubrique, Tableau, Type 1/2/3) via VLOOKUP |
| Source | `Mapping_PCG` | Table de référence du Plan Comptable Général ANC 2022-06 |
| Clients (411) | `Base_Clients` | Détail des écritures clients avec lettrage (SUMIF par clé aux+let) |
| Clients (411) | `Balance_Clients` | TCD synthèse Débit / Crédit / Solde par tiers |
| Clients (411) | `Balance_Âgée_Clients` | TCD par mois avec filtre Statut_Lettrage |
| Fournisseurs (401) | `Base_Fournisseurs` | Idem côté fournisseurs |
| Fournisseurs (401) | `Balance_Fournisseurs` | TCD synthèse |
| Fournisseurs (401) | `Balance_Âgée_Fourn` | TCD par mois |
| Synthèses | `TFT` | Tableau de Flux de Trésorerie (méthode indirecte) — formules SUMIFS dynamiques |
| Synthèses | `Immobilisations` | Variation brut / amort / VNC par compte 2x |
| Synthèses | `Capitaux_Propres` | Variation par compte 1x |

## Confidentialité

Aucune donnée n'est transmise. Le parsing du FEC, le calcul des balances et la génération du `.xlsx` se font intégralement dans ton navigateur via JavaScript. Tu peux couper internet après chargement de la page — ça marche toujours.

## Stack technique

- Vanilla JS, pas de framework, pas de build
- [`xlsx-js-style`](https://github.com/gitbrent/xlsx-js-style) pour la génération Excel
- [`JSZip`](https://stuk.github.io/jszip/) pour patcher les XML des TCD à la main
- Police : IBM Plex Sans / IBM Plex Mono

## Licence

MIT
