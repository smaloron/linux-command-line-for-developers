# Module 7 — Permissions et propriété des fichiers

## Introduction

Imaginez que vous travaillez dans une grande entreprise avec des dizaines
de développeurs. Chacun a accès à ses propres fichiers, mais pas à ceux
de ses collègues. Les scripts de déploiement sont exécutables par les
robots d'intégration continue, mais pas modifiables par n'importe qui.
Les clés SSH sont lisibles uniquement par leur propriétaire. Tout cela
fonctionne grâce à un système élégant et vieux de plusieurs décennies :
les permissions Unix.

Sous Linux, chaque fichier et chaque répertoire possède un ensemble de
règles qui définissent qui peut faire quoi. Ces règles ne sont pas
optionnelles ou cosmétiques — le noyau les applique de manière stricte,
sans exception. Tenter d'ouvrir un fichier sans les droits nécessaires
produit immédiatement une erreur `Permission denied`. C'est ce
mécanisme qui protège les fichiers système de modifications accidentelles,
qui empêche un utilisateur d'espionner les données d'un autre, et qui
garantit que seuls les programmes autorisés peuvent s'exécuter.

Pensez au système de permissions comme aux serrures et badges d'accès
d'un immeuble de bureaux. L'immeuble a différentes zones : les espaces
communs accessibles à tous, les bureaux individuels réservés à leur
occupant, la salle des serveurs accessible uniquement aux techniciens, et
le coffre-fort ouvert uniquement au responsable de la sécurité. Linux
fonctionne exactement de cette façon : chaque fichier définit trois
niveaux d'accès (propriétaire, groupe, tout le monde) et trois types
d'actions possibles (lire, écrire, exécuter).

En tant que Concepteur Développeur d'Applications, vous serez confronté
aux permissions dans de nombreuses situations concrètes. Lors d'un
déploiement, votre script `deploy.sh` doit être exécutable — si vous
oubliez de lui donner les droits d'exécution, le serveur refusera de le
lancer. En configurant une instance de base de données, les fichiers de
données doivent appartenir à l'utilisateur système dédié, pas à root.
Quand vous utilisez Docker avec des volumes montés, les permissions entre
l'hôte et le conteneur peuvent créer des conflits silencieux qui
bloquent votre application. Quand vous configurez un serveur Nginx, les
fichiers du site web doivent être lisibles par l'utilisateur `www-data`
mais pas modifiables depuis l'extérieur.

Ces situations ne sont pas des cas rares : elles surviennent
quotidiennement dans la vie d'un développeur. Comprendre les permissions
Unix vous permet de les résoudre en quelques secondes au lieu de perdre
des heures à chercher pourquoi votre application ne démarre pas.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Lire et interpréter les permissions d'un fichier ou répertoire
  affichées par `ls -l`
- Modifier les permissions avec `chmod` en notation symbolique
  et octale
- Changer le propriétaire et le groupe d'un fichier avec `chown`
  et `chgrp`
- Comprendre et utiliser les permissions spéciales (`setuid`,
  `setgid`, `sticky bit`)
- Configurer l'`umask` pour définir des permissions par défaut
  adaptées à votre environnement
- Appliquer les bonnes pratiques de permissions dans des contextes
  professionnels : scripts de déploiement, clés SSH, volumes Docker,
  serveurs web
