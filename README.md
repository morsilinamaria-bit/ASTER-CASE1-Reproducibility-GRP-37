# ASTER — CASE 1 : deux laboratoires, une étude, des résultats divergents

**Groupe 37.** Rapport scientifique de l’expertise indépendante. Les images sont des **simulations pédagogiques**.

## 1. Objectif

Vérifier, à partir des mêmes images, les affirmations de [Northbridge](NORTHBRIDGE_REPORT.md) et de [Westhaven](WESTHAVEN_MEMO.md) sur un effet du traitement dans des cellules de CCR : marquage EpCAM (IHC, immunofluorescence) et viabilité apparente.

## 2. Contributions

| Membre | Rôle |
|---|---|
| Membre 1 | IHC EpCAM |
| Membre 2 | Immunofluorescence et viabilité |
| Membre 3 | Python, contrôle qualité, comparaison |
| Membre 4 | Git/GitHub, traçabilité, README |

## 3. Organisation

| Élément | Contenu |
|---|---|
| `images/` | 14 images TIFF (9 IHC, 3 IF, 2 viabilité) |
| `measurements_raw.csv` | Export brut des deux laboratoires, non modifié |
| `fiji_results.csv` | Nos 16 mesures |
| `analysis_ASTER_final_corrige.ipynb` | Notebook d’analyse exécuté |
| `results/IHC - /fiji-exports/` | Exports Fiji IHC |
| `results/IHC - /screenshots/` | Captures d’écran IHC |
| `results/IF/` | Images des canaux rouges et mesures IF |
| `results/viability/` | Captures et résultats du comptage vivant/mort |
| `results/*.csv`, `results/figures/` | Tableaux et graphiques |

Pour reproduire l’analyse : installer `pandas`, `matplotlib` et Jupyter, puis exécuter `analysis_ASTER_final_corrige.ipynb` depuis la racine du dépôt.

## 4. Méthodes

Logiciel : Fiji (ImageJ 1.54p). Les mesures portent sur l’image entière.

### IHC

Déconvolution « H DAB », composante `Colour_2` (DAB), seuil **0–75** identique pour les neuf champs (1448 × 1024 pixels). Mesure : `dab_area_pct = 100 × aire positive / aire totale`.

Test de sensibilité sur IHC_POS_01 : **41,469 %** à 0–75 contre **55,551 %** à 0–150, soit 14,08 points de plus. Le seuil change donc fortement le résultat. Le seuil 0–75 a été retenu sur contrôle visuel, pour limiter la détection du stroma faiblement coloré.

[Exports Fiji IHC](<results/IHC - /fiji-exports/>) · [Captures IHC](<results/IHC - /screenshots/>)

### Immunofluorescence

Séparation des canaux, moyenne brute du canal rouge, sans seuil. IF_POS_01 contient 242 pixels saturés (255).

[Images des canaux rouges et mesures IF](results/IF/)

### Comptage vivant/mort

Vert : vivantes ; rouge : mortes. Seuil 80–255, taille 200 px² à l’infini, circularité 0–1, bords exclus, sans Watershed.

| Taille minimale | Avant : vivantes / mortes | Après : vivantes / mortes |
|---|---|---|
| 200 px² | 52 / 5 | 28 / 27 |
| 1000 px² | 52 / 1 | 24 / 22 |

Nous retenons 200 px² : les objets écartés à 1000 px² ressemblent à de petites cellules. Ce jugement visuel reste discutable.

[Résultats du comptage](<results/viability/viability results/>) · [Captures de comptage](results/viability/screenshots/)

## 5. FAIR et qualité des données

| Principe | Évaluation |
|---|---|
| Findable | Fichiers nommés par condition et rangés par analyse. Pas d’identifiant persistant (DOI). |
| Accessible | Dépôt GitHub, public à la remise. |
| Interoperable | TIFF, CSV, IPYNB, Markdown, PNG. Les métriques IF ne sont pas toutes comparables. |
| Reusable | Paramètres et règles de nettoyage documentés. Aucune licence de réutilisation n’est définie. |

| Étape | Lignes restantes | Ligne(s) retirée(s) |
|---|---:|---|
| Données brutes | 34 | |
| Doublons exacts | 32 | Northbridge IHC_NEG_01 ; Westhaven IHC_NEG_02 |
| Valeur manquante, sans imputation | 31 | Northbridge IHC_NEG_02 |
| Valeur impossible | 30 | Westhaven IHC_TRT_03 = 140 % |

Conséquences : n = 2 pour le négatif Northbridge et le traité Westhaven. Avec nos 16 mesures, `comparison_all.csv` contient 46 lignes.

## 6. Comparaison

### IHC (surface DAB positive moyenne, %)

| Équipe (seuil) | Négatif | Positif | Traité | Variation positif → traité |
|---|---:|---:|---:|---:|
| Northbridge (0–75) | 0,00 (n=2) | 40,82 (n=3) | 9,77 (n=3) | −76,06 % |
| Westhaven (0–150) | 0,00 (n=3) | 55,51 (n=3) | 28,80 (n=2) | −48,12 % |
| Independent (0–75) | 0,00 (n=3) | 40,60 (n=3) | 9,57 (n=3) | −76,44 % |

Une valeur négative indique une baisse. Westhaven annonçait −44,72 % (traité 30,68 %) ; l’exclusion de la valeur de 140 % explique que notre recalcul diffère.

![IHC](results/figures/ihc_comparison.png)

### Immunofluorescence (mean_red, 0–255)

| Équipe (méthode) | Négatif | Positif | Traité | Variation |
|---|---:|---:|---:|---:|
| Northbridge (binarisé ≥ 50) | 0,00 | 135,57 | 42,19 | −68,9 % |
| Westhaven (brut) | 1,58 | 64,05 | 28,81 | −55,0 % |
| Independent (brut) | 1,58 | 64,05 | 28,81 | −55,0 % |

La binarisation mesure en pratique la proportion de pixels au-dessus de 50, et non l’intensité moyenne. Les valeurs de Northbridge ne sont pas directement comparables aux autres.

### Viabilité apparente

| Équipe (taille min.) | Avant | Après |
|---|---:|---:|
| Northbridge (200 px²) | 91,23 % | 50,91 % |
| Westhaven (1000 px²) | 98,11 % | 52,17 % |
| Independent (200 px²) | 91,23 % | 50,91 % |

![Viabilité](results/figures/viability_comparison.png)

## 7. Verdict

**La direction des effets est retrouvée, mais leur ampleur dépend de la méthode.** Dans ces images, le marquage EpCAM et la viabilité apparente sont plus faibles après traitement.

- **Northbridge :** ses valeurs IHC et de viabilité concordent avec les nôtres. La « disparition presque complète » du signal est excessive : il reste 9,77 % de surface positive. Sa métrique IF binarisée amplifie la baisse par rapport à la mesure brute.
- **Westhaven :** son IF brute concorde avec la nôtre. Son IHC plus élevée s’explique au moins en partie par le seuil 0–150. Qualifier son comptage de « définitif » n’est pas justifié : le filtre à 1000 px² retire des objets qui peuvent être des cellules.
- **Aucune des deux études ne démontre l’efficacité thérapeutique du traitement.**

## 8. Limites

- Images simulées ; les champs traités sont des dérivés numériques des champs positifs, pas des réplicats biologiques indépendants.
- Une seule image par condition en IF et une par temps en viabilité ; aucun test statistique.
- La surface positive ne mesure ni la quantité de protéine ni le nombre de cellules EpCAM positives.
- Le test de seuil IHC n’est exporté que pour POS_01.
- La capture `03_resultats_0-75.png` a été faite avec « Limit to threshold » coché (aire 0, `NaN`), contrairement aux exports. Les valeurs retenues sont celles des exports.
- Sans Watershed, des cellules accolées peuvent être comptées comme un seul objet.
- Aucune calibration physique : les tailles restent en px².

## 9. Assistance IA

Claude (Anthropic) a été utilisé comme appui : aide à l’utilisation de Fiji, mise en forme des CSV, notebook et relecture (notamment le 25/12/2026), puis, le 29/12/2026, audit du dépôt, réécriture du notebook, génération des tableaux et graphiques, réorganisation des fichiers et rédaction de ce README, verdict proposé compris. L’équipe doit vérifier et valider les méthodes, résultats et conclusions.
