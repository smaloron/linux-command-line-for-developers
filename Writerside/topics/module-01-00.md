# Introduction à Linux et au terminal

## Introduction

Vous travaillez depuis des années sur un poste Windows ou macOS,
avec des interfaces graphiques, des clics, des menus déroulants.
Tout semble intuitif. Alors pourquoi, au seuil d'une carrière de
Concepteur Développeur d'Applications, devez-vous apprendre à taper
des commandes dans une fenêtre noire ?

La réponse tient en une statistique : selon les derniers chiffres de
W3Techs, plus de 96 % des serveurs web dans le monde tournent sous
Linux. Quand votre application sera déployée, quand elle sera en
production, quand elle devra être maintenue à 3 h du matin parce
qu'un bug critique vient d'apparaître, vous serez face à un terminal
Linux. Pas à une interface graphique. Pas à un panneau de contrôle.
À un curseur qui clignote, et à votre connaissance de la ligne de
commande.

Ce n'est pas une curiosité historique ni une tradition de puristes.
C'est la réalité du métier. Les pipelines CI/CD qui compilent et
déploient votre code automatiquement sont des scripts shell qui
s'exécutent sur des serveurs Linux. Les conteneurs Docker que vous
utiliserez au quotidien sont des environnements Linux allégés. Les
machines virtuelles sur lesquelles tournent vos applications dans le
cloud, qu'il s'agisse d'AWS, d'Azure ou de Google Cloud, sont le
plus souvent des instances Linux administrées via SSH — c'est-à-dire
via un terminal.

### Une analogie du quotidien

Imaginez que vous souhaitez préparer un gâteau. Vous pouvez le
commander dans une boulangerie : vous choisissez dans la vitrine,
vous payez, et vous repartez avec ce qui est disponible. C'est
confortable et rapide, mais vous n'avez aucune maîtrise sur la
recette, les ingrédients ou les proportions.

Vous pouvez aussi le préparer vous-même. Vous connaissez chaque
étape, vous pouvez adapter la recette, remplacer un ingrédient,
doubler les quantités, automatiser certaines tâches. C'est plus
exigeant au départ, mais vous avez le contrôle total.

Utiliser une interface graphique, c'est passer commande à la
boulangerie. Utiliser la ligne de commande, c'est cuisiner
soi-même : plus d'effort initial, mais une maîtrise, une précision
et une puissance sans commune mesure. Et quand vous devez préparer
cent gâteaux identiques, la ligne de commande vous permet d'écrire
une recette automatisée — un script — que vous n'avez à rédiger
qu'une seule fois.

### Contexte professionnel

Dans le référentiel du titre CDA, la compétence de déploiement et de
configuration d'environnements applicatifs est explicitement
mentionnée. Concrètement, cela signifie : configurer un serveur
Nginx, gérer les permissions de fichiers, lire des logs applicatifs,
orchestrer des conteneurs, automatiser des sauvegardes. Toutes ces
tâches se réalisent en ligne de commande Linux.

Les équipes DevOps, les développeurs back-end expérimentés et les
architectes systèmes considèrent la maîtrise du terminal comme une
compétence fondamentale — au même titre que Git ou SQL. Ce module
est votre point d'entrée dans cet univers.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Expliquer pourquoi Linux est incontournable dans le développement
  applicatif professionnel et identifier les principales distributions
  utilisées en entreprise
- Accéder à un environnement Linux depuis n'importe quel système
  d'exploitation (Linux natif, macOS, Windows via WSL 2, SSH, Docker)
- Lire et interpréter le prompt du shell, distinguer les différents
  shells disponibles et comprendre la structure générale d'une
  commande Linux
- Utiliser les outils d'aide intégrés (`man`, `--help`, `apropos`,
  `whatis`) pour trouver de manière autonome les informations dont
  vous avez besoin
- Adopter les bons réflexes de débutant : lire les messages d'erreur,
  chercher de l'aide, progresser par l'expérimentation
