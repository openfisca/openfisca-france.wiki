*To deprecate once [this PR](https://github.com/openfisca/openfisca-gitbook/pull/11) is merged*

Messages de commits
===================


Modification du nom de variables et formules
--------------------------------------------

Pour éviter que les utilisateurs d'OpenFisca ne découvrent des incompatibilités dans leur code suite à un renommage du style : « la formule “sali” doit maintenant être appelée “salaire_imposable” », nous utilisons des formulations spécifiques dans les messages de commits pour les en informer.
La syntaxe de ces messages est formalisée ci-dessous. Cette syntaxe doit être respectée précisément, afin de permettre l'extraction automatique de l'information.


### Renommage

Le renommage d’une ou plusieurs variables sera signalé par un message de commit contenant la formulation suivante, **sur une ligne indépendante pour chaque variable renommée** :

```
Rename ancien_nom to nouveau_nom
```

Aucune autre information ne doit figurer sur la ligne.


### Introduction

L'introduction de toute nouvelle formule ou variable sera signalée par un message de commit contenant la formulation suivante, **sur une ligne indépendante pour chaque variable créée** :

```
Introduce nouveau_nom
```

Aucune autre information ne doit figurer sur la ligne.


### Dépréciation

Si une formule ou variable ne doit plus être utilisée, elle sera signalée par un message de commit contenant la formulation suivante, **sur une ligne indépendante pour chaque variable dépréciée** :

```
Deprecate ancien_nom
```

Aucune autre information ne doit figurer sur la ligne.
