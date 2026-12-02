# Vipère aspic et imperméabilisation des sols — Bordeaux Métropole

**GLM, analyse de puissance et modèles d'occupancy en R**

Projet de statistique pour données environnementales — Master MSS, Université de Bordeaux (2026)
Auteurs : **Oumar KABA**, Ndeye Penda DIATTA, Serine Saliou COUNDOUL

📄 **[Voir le rapport complet (HTML)](https://oumar-kaba.github.io/vipera-aspis-bordeaux-metropole/)**

---

## Problématique

L'artificialisation des sols menace-t-elle la vipère aspic (*Vipera aspis*) en milieu périurbain ?
À partir des suivis naturalistes de l'association Cistude Nature sur **52 mailles de 500 × 500 m** de Bordeaux Métropole (2018–2019 et 2022–2025, 3 à 4 passages par saison), on mesure l'effet de la **surface imperméabilisée** (`MOS11`, buffer 500 m) sur la présence de l'espèce, et on évalue si le plan d'échantillonnage permet de conclure de façon fiable.

## Démarche

| Étape | Méthode |
|---|---|
| 1 | Nettoyage, harmonisation taxonomique et **reconstruction des absences** (données de présence seule) |
| 2 | Imputation de la température (médiane en deux passes) et jointure des variables d'occupation du sol |
| 3 | **GLM binomial** (présence) et **GLM de Poisson** (abondance) - diagnostic de séparation complète |
| 4 | **Analyse de puissance par simulation** (1 000 réplications) : deux plans d'échantillonnage comparés |
| 5 | **Modèles d'occupancy** (`unmarked`) séparant occupation ψ et détection p, sélection par AIC |
| 6 | Puissance du modèle d'occupancy selon le nombre de sites |
| 7 | Cartographie des sites (`sf`, `ggplot2`, `leaflet`) |

## Résultats clés

- **Seuil écologique net** : toutes les détections se trouvent dans les mailles où moins de 1,5 % du sol est imperméabilisé ; aucune détection au-delà, sur un gradient allant jusqu'à 78,6 %.
- La sélection de modèles par AIC confirme que `MOS11` est la covariable dominante (ΔAIC ≈ 10, poids d'Akaike de 98,9 %).
- **Probabilité de détection ≈ 40 % par passage** : une vipère présente a environ 22 % de chances de passer inaperçue sur 3 passages.
- **Le design actuel manque de puissance** : 14 % (design 1) et 31 % (design 2) pour le modèle d'occupancy. Il faudrait **environ 120 à 150 sites** pour atteindre 80 %.

<p align="center">
  <img src="figures/presence_vs_mos11.png" width="48%" alt="Taux de présence en fonction de MOS11">
  <img src="figures/occupancy_vs_mos11.png" width="48%" alt="Probabilité d'occupancy en fonction de MOS11">
</p>
<p align="center">
  <img src="figures/puissance_vs_nb_sites.png" width="48%" alt="Puissance selon le nombre de sites">
  <img src="figures/carte_sites.png" width="48%" alt="Carte des sites de suivi">
</p>

## Organisation du dépôt

```
├── analyse_vipera_aspis.Rmd   # Code R complet et commenté (R Markdown)
├── docs/index.html            # Rapport HTML généré
├── figures/                   # Principaux graphiques
└── data/                      # Données (non incluses, voir data/README.md)
```

## Reproduire l'analyse

1. Placer les trois fichiers de données dans `data/` (voir [`data/README.md`](data/README.md)).
2. Installer les packages :
   ```r
   install.packages(c("ggplot2", "dplyr", "tidyr", "unmarked", "sf", "leaflet", "rmarkdown"))
   ```
3. Générer le rapport :
   ```r
   rmarkdown::render("analyse_vipera_aspis.Rmd")
   ```

## Compétences mobilisées

R · tidyverse · GLM · simulation Monte-Carlo · analyse de puissance · modèles hiérarchiques d'occupancy · sélection de modèles (AIC) · données spatiales (`sf`, Lambert 93 → WGS84) · R Markdown
