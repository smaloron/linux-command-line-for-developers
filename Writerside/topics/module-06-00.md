# Module 6 — Redirections, pipes et flux

## Introduction

Imaginez une usine de traitement de données. Des matières brutes
arrivent sur un tapis roulant, passent par plusieurs machines qui
les transforment successivement, et ressortent à l'autre bout sous
forme de produit fini. Chaque machine n'a besoin de savoir que deux
choses : ce qu'elle reçoit et ce qu'elle produit. Elle ignore
totalement ce qui se passe avant elle ou après elle.

C'est exactement ainsi que fonctionne le système de flux de Linux.
Chaque commande est une machine : elle lit des données en entrée, les
traite, puis produit une sortie. Ce qui rend Linux si puissant, c'est
la capacité à brancher ces machines ensemble, à rediriger leurs sorties
vers des fichiers, ou à les faire communiquer entre elles via des
tuyaux — les fameux **pipes**.

Avez-vous déjà eu besoin de compter combien de fois une erreur
précise apparaît dans un fichier de logs de 100 000 lignes ? Ou
d'extraire toutes les adresses IP qui ont déclenché des erreurs 404
sur un serveur web, de les classer par fréquence, et d'en garder
les dix plus courantes ? Sans les pipes et les redirections, vous
devriez écrire un programme pour cela. Avec eux, quelques secondes
et une ligne de commande suffisent.

Cette philosophie est au cœur de la conception Unix : des programmes
qui font une seule chose, mais qui la font bien, et qui peuvent être
combinés à l'infini. `grep` cherche des motifs. `sort` trie des
lignes. `uniq` élimine les doublons. `wc` compte. Aucun de ces
outils n'est spectaculaire pris isolément — mais branchés les uns aux
autres, ils forment une chaîne de traitement d'une redoutable
efficacité.

### La puissance des flux

En Linux, tout est flux de texte. Un fichier est un flux de
caractères. La sortie d'une commande est un flux. L'entrée clavier
est un flux. Cette uniformité est ce qui permet de brancher n'importe
quelle commande sur n'importe quelle autre : elles parlent toutes le
même langage.

Trois flux fondamentaux structurent toute interaction avec une
commande : l'entrée standard (ce qu'elle lit), la sortie standard
(ce qu'elle écrit en cas de succès) et la sortie d'erreur (ce
qu'elle écrit en cas de problème). En maîtrisant la redirection de
ces trois flux, vous contrôlez totalement le comportement de vos
commandes.

### Dans votre vie de développeur

Ces techniques sont omniprésentes dans le travail quotidien d'un
développeur back-end ou d'un DevOps :

- Analyser des logs d'application ou de serveur
- Construire des pipelines de données dans des scripts de déploiement
- Automatiser des traitements de fichiers (CSV, JSON, logs)
- Déboguer des scripts en capturant les sorties d'erreur
- Conditionner l'exécution de commandes dans des chaînes de build

Dans les pipelines CI/CD (GitHub Actions, GitLab CI), chaque étape
est précisément une commande dont la sortie est exploitée par la
suivante. Maîtriser les flux, c'est maîtriser l'automatisation.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Distinguer les trois flux standard (`stdin`, `stdout`, `stderr`)
  et expliquer le rôle de chacun
- Rediriger les sorties d'une commande vers un fichier, ou lire
  l'entrée d'une commande depuis un fichier
- Enchaîner des commandes avec le pipe `|` pour construire des
  pipelines de traitement de données
- Utiliser la substitution de commandes `$()` pour capturer la
  sortie d'une commande dans une variable ou une autre commande
- Contrôler le flux d'exécution avec les opérateurs `&&`, `||`
  et `;`
- Utiliser `xargs` et `tee` pour des traitements avancés
