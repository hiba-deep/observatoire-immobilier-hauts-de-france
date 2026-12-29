# Prix de l'immobilier dans les Hauts-de-France (2021-2025)

Où et comment les prix des logements changent-ils dans la région ? Ce projet part de près de 1,4 million de lignes de ventes publiées par l'État et va jusqu'à un dashboard Power BI de 3 pages.

![Page Région](page-region.png)

## 3 conclusions
1. **Les ventes ont chuté, puis repris.** -22,2 % en 2023, puis +13,0 % en 2025. Les prix ont moins bougé : le prix médian au m² des maisons a baissé de 1,8 % en 2023 et de 3,4 % en 2024, puis a augmenté de 2,8 % en 2025.
2. **La côte est le marché le plus cher et il monte vite.** Au Touquet-Paris-Plage, une maison coûte 8 561 €/m², soit 4,8 fois la médiane régionale (1 781 €/m²). À Cayeux-sur-Mer, le prix des maisons a augmenté de 35,7 % entre 2021 et 2025.
3. **Plus un appartement est petit, plus son m² est cher.** 3 539 €/m² sous 30 m², contre 2 103 €/m² à partir de 80 m².

## Le dashboard
| Communes | Qualité des données |
|---|---|
| ![Page Communes](page-communes.png) | ![Page Qualité](page-qualite.png) |

- **Région** : chiffres clés, carte, évolution par an, prix par département.
- **Communes** : les 10 communes les plus chères (au moins 100 ventes), évolution, ventes par mois.
- **Qualité** : résultat des 10 règles de contrôle.
- **Accès limité par département** : un rôle de sécurité au niveau des lignes (RLS) montre seulement les ventes du Pas-de-Calais.

## Étapes
1. **Collecte** en Python : 25 fichiers, 1 393 403 lignes.
2. **Contrôle qualité** : 10 règles comptées. Exemple : 173 674 lignes en double (12,46 %).
3. **Nettoyage** : de 520 470 ventes à 351 999 ventes d'un seul logement. Une vente peut occuper plusieurs lignes et son prix total est répété sur chacune : additionner les lignes donnerait un résultat faux.
4. **Base PostgreSQL** en étoile : `ventes`, `communes`, `dates`, `types_logement`, avec clés primaires et étrangères.
5. **8 questions en SQL** : jointures, CTE, CASE WHEN, médiane, LAG et RANK.
6. **Power BI** : Power Query, 3 relations, 9 mesures DAX, filtres, RLS.

Le code est dans [projet_immobilier.ipynb](projet_immobilier.ipynb). Il se lance dans Google Colab.

## Exemples de mesures DAX
```dax
Prix médian au m² = MEDIAN(ventes[prix_m2])

Prix m² fiable = IF([Nombre de ventes] >= 100, [Prix médian au m²])

Évolution 2021-2025 =
VAR prix2021 = CALCULATE([Prix médian au m²], dates[annee] = 2021)
VAR prix2025 = CALCULATE([Prix médian au m²], dates[annee] = 2025)
RETURN DIVIDE(prix2025 - prix2021, prix2021)
```

## Limites
- Seules les ventes d'un seul logement sont gardées. Les logements vendus sur plan sont exclus.
- Le prix au m² ne tient pas compte de l'état du logement ni de la taille du terrain.
- Pour une petite commune, le prix médian peut changer beaucoup avec peu de ventes. Les évolutions par commune demandent au moins 50 ventes par an.

## Source
[Demandes de valeurs foncières géolocalisées](https://www.data.gouv.fr/datasets/demandes-de-valeurs-foncieres-geolocalisees), data.gouv.fr, [Licence Ouverte 2.0](https://www.etalab.gouv.fr/licence-ouverte-open-licence/). Fichiers publiés en mai 2026, années 2021 à 2025.

Le détail des ventes n'est pas publié ici : les adresses n'ont pas été chargées et seuls des résultats regroupés sont montrés.
