Ces lignes directrices documentent les consensus construits au sein de la communauté de personnes qui modélisent le modèle socio-fiscal français depuis des années, au fur et à mesure que les tensions sont apparues.

## Variables

### Nommage des variables

#### Préfixes

- Si une variable décrit la réalité, sans interprétation législative, on ne préfixe pas son nom. _Par exemple : distance entre domicile et lieu d'études (`distance_domicile_etudes`), âge (`age`) peuvent être décrites sans avoir besoin de faire référence à un autre concept._
- Si une variable décrit la réalité dans une certaine interprétation définie par la loi, on ne préfixe pas selon le contexte de réutilisation mais on décrit l'interprétation retenue dans le nom de la variable. Par exemple : distance entre domicile et lieu d'études en kilomètres, distance orthodromique à l'hexagone (`distance_orthodromique` plutôt que `aides_mobilite_distance`).

Sinon, on a un risque de faible découvrabilité par les réutilisateurs, et de multiplication des variables qui seront redéfinies pour chaque contexte d'usage, ce qui a un coût mémoire.


### Variables intermédiaires

- Par défaut, on minimise le nombre de variables intermédiaires. _Sinon, on a un risque de doublon, un coût mémoire et une perte de découvrabilité. Voir par exemple les variables créées dans [le code M de la DGFIP](https://gitlab.adullact.net/dgfip/ir-calcul/-/blob/master/sources2019m_8_0/tgvI.m?expanded=true&viewer=simple)._
- Une variable intermédiaire peut être créée si la définition qu'elle modélise est réutilisable, complexe, ou si son implémentation est vraiment trop lourde. L'arbitrage se fait donc en priorité sur la complexité de la formule de calcul.


## Paramètres

### Ajouter ou updater un paramètre

### Règles spécifiques à chaque champ

## Tests 

- Les tests doivent être faits sur les variables le plus en aval possible. Les différents cas doivent être distingués par des différences d'attributs en amont et non avec des valeurs différentes pour les variables intermédiaires. _Sinon, le risque est de ne pas arriver à tester des situations réelles mais des abstractions partielles._
