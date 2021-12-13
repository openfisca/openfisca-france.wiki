Statut de cette page: RFC

Les recommandations de ce document sont proposées pour discussion par la communauté. Pour apporter un commentaire, éditez cette page à la section "Commentaires" ci-dessous, intervenez sur le Slack ou ouvrez une issue sur le dépôt.

# Avant de contribuer

OpenFisca France a pour ambition d'être une représentation exécutable des aspects calculables du droit français, notamment social, fiscal et du travail.

Les manifestations les plus notables de cette intention sont :
- une API de calcul exposée via le web
- un référentiel des éléments du modèle (variables, paramètres, entités…), accessible par le web

Le code source d'OpenFisca étant ouvert, toute personne est libre de le réutiliser en l'état et de le modifier pour l'adapter à ses besoins. Pour autant, la communauté OpenFisca n'intègre les modifications proposées comme contributions que sous certaines conditions.

Les contributions sont pertinentes quant elles constituent une évolution du système socio-fiscal sous la forme de variables, formules ou paramètres, ou une amélioration technique de l'existant. Les contributions qui ajoutent un nouveau "modèle d'exploitation" sont intrinsèquement plus difficiles à relire et évaluer, donc à intégrer.

Si vous vous proposer de contribuer à OpenFisca un travail qui présente l'une des caractéristiques ci-desous, nous vous invitons à prendre préalablement contact avec les mainteneurs pour guider vos contributions :
- contribution autre que l'ajout d'une variable, d'un paramètre, d'une formule
- modifications très substantielles (de nombreuses formules) du modèle

# Avant d'ouvrir une PR

Une Pull Request représente l'aboutissement d'un travail de contribution, et l'étape qui précède immédiatement l'intégration de celle-ci dans OpenFisca-France.

Avant d'ouvrir une Pull Request, assurez-vous d'avoir répondu aux interrogations suivantes :

## Définition du besoin usager
- de quelle demande découle cette fonctionnalité ?
- dans quel contexte cette fonctionnalité serait-elle utilisée ?
- quelles exigences de qualité (précision du calcul, mise à jour des données) en résulte ?

## Apport fonctionnel
- quels sont les apports les plus substantiels de votre travail ?
- quel(les) formule(s) serviront probablement de point d'entrée ?

## Besoin d'expertise et d'organisation
- avez-vous besoin pour ce travail d'un avis d'expert, fonctionnel ou technique ?
- si oui, avez-vous pris contact au préalable avec la communauté pour un accompagnement ?
- avez-vous pris soin de bien vérifier que votre modification n'affecte pas la cohérence globale du modèle entre ses différentes composantes de revenus, prélèvements sociaux, cotisations sociales, impôts et prestations ? 

## Dette technique
- votre contribution adhère-t-elle aux standards techniques du dépôt ?
- avez-vous limité autant que possible la duplication avec le code existant ?
- tous les éléments de votre PR sont-ils absolument nécessaires, avez-vous effacé vos "traits de construction" ?

## Impact sur la maintenance
- votre PR ajoute-t-elle des éléments inédits dont il faut assurer la maintenance dans le temps ?
- si oui, avez-vous documenté les procédures, la temporalité, les conditions de cette maintenance ?

## Tests
- avez-vous doté cette PR d'un ensemble de cas de test qui en documente le fonctionnement ?
- cette couverture de test est-elle suffisante pour en assurer la non régression ?

# Méthode de contribution relative au chantier d'harmonisation

En 2021, il a été décidé de favoriser le reversement des travaux de l'Institut des Politiques Publiques vers OpenFisca. Cela implique de travailler sur des fichiers communs, notamment les fichiers de **paramètres**. Il a donc été enclanché le projet d'**harmonisation**, qui vise à fusionner les paramètres IPP et les paramètres OF tels qu'ils l'étaient.

Ces fichiers avaient divergé, par leur présence, pas tous n'existent dans l'un ou l'autre repo, et par leur contenu, notamment les différents champs des métadonnées. Cette fusion indiquait donc de:
1. Choisir les champs à garder/supprimer
2. Déterminer les règles de remplissage de chaque champ
3. Déterminer une méthode de travail pour réaliser l'harmonisation

Une partie des règles listées dans la section **Bonnes pratiques de la modélisation** est donc issue de ce travail. Quant à la méthode de travail, nous allons la détailler ci-dessous.

## Principes généraux

La première règle de l'harmonisation est de **ne perdre aucune information** en cours de route. Cela implique notamment que les `#commentaires` trouvés dans les fichiers .yaml sont déplacés dans le champ `notes`.

La deuxième règle est de **se plier aux formalismes décidés par la communauté OpenFisca** (cf. section *Bonnes pratiques de modélisation*). Dans les cas où les règles ne sont pas exhaustives et où il faudrait faire des choix, la recommandation est la suivante:
- Expliciter le problème et le choix fait sur la PR
- Faire remonter la question en *issue* et ouvrir aux propositions en RFC
- Détailler le choix final de la conduite à tenir sur le présent WiKi

L'objectif est de garder un maximum de cohérence dans le travail effectué.

## Méthode itérative et collaboration



# Commentaires

[🤔 @sandcha] Dans la section `Apport fonctionnel`, nous évoquons `quels sont les apports les plus substantiels de votre travail ?` : N'est-ce pas un peu vaste ? Une fois l'apport substantiel principal identifié, en quoi est-ce que cela peut guider la décision d'ouvrir la PR ? On peut interpréter cela en `quels sont les calculs principaux apportés par votre travail ?` (ce que nous souhaiterions ?) ou `votre proposition a-t-elle un apport substantiel ?` (ce qui ne devrait pas être une question ou venir à la revue ?)