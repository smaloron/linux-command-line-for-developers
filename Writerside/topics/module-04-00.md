# Module 4 — Visualiser et manipuler le contenu des fichiers

## Introduction

Vous savez désormais naviguer dans l'arborescence Linux, créer des
fichiers et des répertoires, et les organiser. Mais un fichier vide
ou dont on ignore le contenu n'a guère d'utilité. La véritable
puissance de la ligne de commande se révèle dès que l'on commence à
lire, interroger et transformer des fichiers — sans jamais avoir
besoin d'ouvrir un éditeur graphique.

Imaginez la situation suivante : il est 3h du matin, une alerte tombe
sur votre serveur de production. Vous vous connectez en SSH, les yeux
mi-clos. Il faut trouver en quelques secondes d'où vient l'erreur
dans un fichier de logs de 500 000 lignes. Pas question d'ouvrir
Visual Studio Code depuis une connexion SSH distante, et encore moins
de copier ce fichier sur votre poste pour le consulter. Vous avez
uniquement le terminal — et les bons outils.

Ce module vous donne précisément ces outils. Vous apprendrez à lire
un fichier de façon intelligente (en ne chargeant que ce dont vous
avez besoin), à compter et classer des données textuelles, à chercher
un motif en quelques millisecondes dans des milliers de lignes, et
enfin à transformer du texte à la volée pour le nettoyer, l'extraire
ou le reformater.

### Pourquoi ces compétences sont-elles indispensables pour un CDA ?

En tant que Concepteur Développeur d'Applications, vous serez
régulièrement confronté à des fichiers que vous ne pouvez pas (ou
ne voulez pas) ouvrir dans un éditeur graphique :

- Des fichiers de logs d'application ou de serveur web
- Des fichiers de configuration système (`/etc/nginx/nginx.conf`,
  `~/.bashrc`, `docker-compose.yml`)
- Des fichiers CSV ou JSON issus d'exports de bases de données
- Des fichiers de code source volumineux dans lesquels vous cherchez
  un motif précis
- Des résultats d'API REST que vous souhaitez filtrer ou formater

Dans ces situations, les commandes `cat`, `less`, `grep`, `awk`,
`sed` et `jq` ne sont pas des curiosités académiques : ce sont des
outils professionnels que vous utiliserez quotidiennement.

### Une analogie pour comprendre l'approche Unix

Pensez à ces outils comme à des lentilles et des filtres
photographiques. Un seul objectif peut faire beaucoup, mais c'est
l'association de plusieurs filtres qui donne le résultat parfait.
Unix a été conçu selon ce principe : chaque outil fait une seule
chose, mais il la fait parfaitement, et on peut les combiner à
l'infini via des pipes.

`cat fichier.log | grep "ERROR" | cut -d' ' -f1 | sort | uniq -c`

Cette ligne — que vous serez capable d'écrire à la fin de ce module —
lit un fichier de logs, extrait les erreurs, isole les dates, les
trie et compte les occurrences par date. Cinq outils, chacun simple,
ensemble puissants.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Afficher le contenu d'un fichier de façon adaptée à sa taille et
  à vos besoins (lecture complète, partielle, en temps réel)
- Compter, trier et dédupliquer des données textuelles avec `wc`,
  `sort` et `uniq`
- Extraire des colonnes et des champs depuis des fichiers structurés
  avec `cut` et `awk`
- Rechercher des motifs dans des fichiers avec `grep` et les
  expressions régulières de base
- Transformer du texte à la volée avec `sed` pour des substitutions
  et des suppressions
- Manipuler des données JSON en ligne de commande avec `jq`
- Construire des pipelines de traitement combinant plusieurs de ces
  outils
