Le modèle socio-fiscal France se compose d'un certain nombre de "compartiments":
- fiscalité
- cotisations sociales
- prestations sociales

Différents usages concourent au développement de ces compartiments; ainsi, les prestations sociales sont enrichies notamment pour les besoins de [Mes Aides](https://mes-aides.gouv.fr/) ou de [Mes Droits Sociaux](https://www.mesdroitssociaux.gouv.fr/), les cotisations sociales l'étaient historiquement pour les besoins du [Simulateur de Coût d'Embauche](https://embauche.beta.gouv.fr/), le domaine fiscal pour des études de l'IPP telles que l'évaluation du Projet de Loi de Finances (voir par exemple [l'édition 2019](https://www.ipp.eu/actualites/11-oct-evaluation-du-budget-2019/)). On peut envisager de nouveaux besoins qui conduiraient à affiner des mesures comptables des entreprises, etc.

Ces compartiments ne sont bien sûr pas indépendants. Ainsi un revenu imposable individuel contribue à déterminer le taux global d'imposition du foyer, mais il entre également dans de nombreux calculs visant à déterminer, en fonction d'un niveau de ressources, l'éligibilité à certaines aides. Ce revenu peut être à son tour calculé soit en examinant les données d'une déclaration d'impôt (c'est sous cette forme que les études de l'IPP par exemple en ont le plus souvent connaissance), soit en se basant sur la saisie d'un salaire brut et en décomptant les cotisations salariales.

Ces différentes perspectives doivent cependant rester cohérentes. Idéalement, si une variable représente par exemple les revenus agricoles dans le cadre du calcul d'un plafond de ressources, elle devrait également entrer dans le calcul de l'impôt. Sinon, il sera par exemple impossible d'utiliser des données fiscales pour chiffrer l'impact d'une réforme sociale ciblant les professions agricoles.


Incohérences à corriger:
- extraire les revenus annuels fictifs entrant dans rsa_base_ressources_patrimoine_individu dans une variable annuelle divisible en mensuel, cf https://github.com/openfisca/openfisca-france/issues/696
- entre [les revenus de remplacement et les revenus imposables](https://github.com/openfisca/openfisca-france/issues/591), voir aussi [#1150](https://github.com/openfisca/openfisca-france/pull/1150)
- [entre les rpns déclarés par Mes Aides et les revenus non salariés fiscaux](https://github.com/openfisca/openfisca-france/issues/564), voir aussi [#1201](https://github.com/openfisca/openfisca-france/issues/1201)
- et également rpns_individu, cf [#1220](https://github.com/openfisca/openfisca-france/issues/1220)
- concernant les [variables de patrimoine](https://github.com/openfisca/openfisca-france/issues/872)
- différentes notions de "handicap" ou "invalidite" coexistent; c'est cohérent avec les textes de loi qui les définissent de façons diverses, mais il n'est pas toujours facile de savoir quelle variable correspond à quel concept référencé par quel texte; il conviendrait d'ajouter des références législatives et de regrouper ces concepts afin d'éviter des confusions.