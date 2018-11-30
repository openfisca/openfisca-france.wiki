Cette page recense les dispositifs législatifs, de petite ou de grande envergure, que le modèle actuel ne couvre pas et qu'il serait souhaitable de modéliser.

## Prestations sociales pour les DOM

Partiellement sourcées [ici](https://github.com/openfisca/openfisca-france/issues/647); certains de ces dispositifs ne sont pas encore codés pour tenir compte de la résidence dans les DOM, il s'agit donc d'intégrer les paramètres pour les DOM mais aussi de généraliser les formules. Il y a également une question potentielle de cohérence dans la façon dont ces différentes formules traitent la modulation des paramètres selon le lieu de résidence.

## [Divers dispositifs](https://github.com/openfisca/openfisca-france/issues/1023) de l'impôt sur le revenu

Certains dispositifs de l'impôt sur le revenu sont manquants dans Openfisca : 

- Crédit d'impôt pour investissements forestiers (depuis 2014) qui prend en partie le relais de la réduction d'impôt *"invfor"*
- Crédit d'impôt pour investissements dans les DOM-TOM dans le cadre d'une entreprise (depuis 2015), en complément de la réduction d'impôt *"doment"*
- Réduction d'impôt pour souscription au capital d'entreprises de presses (depuis 2016)
- Plafonnement global des niches fiscales (depuis 2009) : les paramètres sont renseignés mais ils ne sont pas utilisés

## Allocation [RSO](https://github.com/openfisca/openfisca-france/issues/835)

En savoir plus (issue Mes Aides associée) : https://github.com/sgmap/mes-aides-ui/issues/531 .

Il s'agit d'une nouvelle ressource.

"Créé par la loi d'orientation pour l'outre-mer du 13 décembre 2000, le Rso a été mis en place dans l'archipel au printemps 2002.

Cette allocation concerne les résidents permanents de l'archipel ou d'un DOM, bénéficiaires depuis au moins deux ans, sans interruption, du revenu de solidarité active, âgés d’au moins 55 ans(1) et de moins de 65 ans, s’engageant à n’exercer aucune activité rémunérée pendant la période de perception du revenu de solidarité. L’allocation ne peut être cumulée avec certaines prestations (allocation aux adultes handicapés…)."

## Allocation [Garantie jeunes](https://github.com/openfisca/openfisca-france/issues/834)

Il s'agit d'une ressource potentielle. En savoir plus : https://www.service-public.fr/particuliers/vosdroits/F32700

"La garantie jeunes permet d'accompagner les jeunes en situation de grande précarité vers l'emploi ou la formation. C'est une modalité spécifique du parcours contractualisé d'accompagnement vers l'emploi et l'autonomie (PACEA). Pour la mettre en œuvre, un contrat est signé entre le jeune et la mission locale. Ce dispositif s'accompagne d'une aide financière."

## Taux accident du travail et maladie professionnelle

- intégrer [la grille AT/MP](https://github.com/openfisca/openfisca-france/issues/560)
- conserver ou non des taux "forfaitaires" par grandes catégories ?

## Mise à jour de la modélisation de la déclaration de revenus

- pour la [campagne fiscale 2019](https://github.com/openfisca/openfisca-france/issues/1083)
- pour compléter certaines [cases manquantes](https://github.com/openfisca/openfisca-france/issues/529) (1AT, F6QS)

## Rémunération des fonctionnaires

Ce travail, conséquent, a déjà été entamé sans aboutir, les issues et PR pertinentes sont recensées ci-dessous.

Nécessite
- la grille des [taux de prime](https://github.com/openfisca/openfisca-france/issues/1089)
- les [grilles d'indice en fonction des corps, grade et échelon](https://github.com/openfisca/openfisca-france/pull/729) dans un format explorable
- les [zones d'indemnité de résidence](https://github.com/openfisca/openfisca-france/issues/487)

Pourrait être aidé grâce à la publication sur data.gouv.fr (suite à une demande CADA de l'association Ouvre Boîte, semble-t-il) des [référentiels du CISIRH](https://www.data.gouv.fr/en/datasets/description-du-noyau-rh-fpe-base-de-donnees-des-nomenclatures-et-referentiels-des-regles-rh-de-la-fonction-publique-detat/).

## Ajout du régime des micro-bénéfices agricoles (depuis 2016 )

Comme décrit dans la PR #917, le **régime du forfait agricole** qui s'appliquait aux agriculteurs dont les recettes ne dépassaient pas un certain plafond est remplacé à partir de l'imposition des revenus 2016 par le **régime du micro-bénéfice agricole**. La formule de calcul ainsi que les paramètres sont modifiés.

## Ristournes Juppé (I, II et III) (1995-2003)

Ces allègements de cotisations sociales (patronales) sur les bas salaires introduits par Juppé en 1995 pour remplacer les allègements famille sont absents.  Cf. les paramètres du [fichier excel](http://www.ipp.eu/wp-content/uploads/2015/04/baremes-ipp-prelevements-sociaux-social-security-contributions.xlsx), onglet ALLEG_GEN.  

## Allègement Aubry (2000-2003)

Ces allègements de cotisations sociales (patronales) sur les bas salaires sont absents. Ils ont été introduits par Aubry pour les entreprises appliquant la réforme de réduction du temps de travail (passage au 35h). Cf. les paramètres du [fichier excel](http://www.ipp.eu/wp-content/uploads/2015/04/baremes-ipp-prelevements-sociaux-social-security-contributions.xlsx), onglets AUBRY I et AUBRY II.  

## Allègements de cotisations sociales transitoires (2003-2005)

Ces allègements de cotisations sociales (patronales) sur les bas salaires sont absents. Ils ont été introduits par la réforme Fillon pour permettre une convergence des barèmes d'allègement, différant suivant que les entreprises applique la RTT ou pas. Cf. les paramètres du [fichier excel](http://www.ipp.eu/wp-content/uploads/2015/04/baremes-ipp-prelevements-sociaux-social-security-contributions.xlsx), onglet FILLON.
