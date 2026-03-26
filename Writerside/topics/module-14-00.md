# Module 14 — Scripting Bash

## Introduction

Imaginez que vous rejoignez une équipe de développement et que,
chaque matin, un développeur passe vingt minutes à accomplir
exactement la même séquence d'actions : se connecter au serveur,
vérifier les logs de la nuit, relancer les services qui ont planté,
archiver les anciens fichiers de log, puis envoyer un rapport par
email. Vingt minutes chaque matin, cinq jours par semaine, cinquante
semaines par an : cela représente plus de quatre-vingt heures de
travail répétitif, soit deux semaines entières perdues chaque année.

Ce développeur ne fait rien de mal — il est rigoureux, méthodique.
Mais il fait ce qu'un ordinateur ferait mieux que lui : exécuter
une séquence d'instructions de façon fiable, rapide et sans
fatigue. C'est là qu'intervient le scripting Bash.

Un script Bash n'est rien d'autre qu'un fichier texte contenant
une liste de commandes que le shell exécute dans l'ordre. Ce que
vous tapez dans votre terminal, vous pouvez l'écrire dans un
fichier et le rejouer à volonté. Mais Bash va bien au-delà de
la simple répétition : il propose des variables, des conditions,
des boucles, des fonctions — tout ce qu'il faut pour écrire de
véritables programmes capables de prendre des décisions, de
réagir aux erreurs et de traiter des données.

### Une analogie du quotidien

Pensez à une recette de cuisine. Quand vous suivez une recette
pour la première fois, vous lisez chaque étape attentivement,
vous vérifiez les quantités, vous gérez les imprévus (le four
trop chaud, la pâte trop liquide). La deuxième fois, vous savez
déjà quoi faire. La dixième fois, c'est automatique.

Un script Bash, c'est comme noter votre recette améliorée, avec
des notes en marge ("si le four dépasse 200°C, réduire à 180°C"),
des variantes selon les ingrédients disponibles et des étapes
parallèles pour gagner du temps. Une fois écrit, n'importe qui
dans votre équipe peut reproduire le plat à la perfection, sans
votre présence.

En développement, vos "recettes" s'appellent : déployer une
application, initialiser un projet, sauvegarder une base de
données, vérifier la santé d'un serveur. Ces recettes méritent
d'être écrites une fois, bien, plutôt que répétées dix fois
approximativement.

### Pourquoi Bash en particulier ?

Vous pourriez automatiser ces tâches avec Python, Ruby ou n'importe
quel langage de scripting. Et parfois, c'est le bon choix. Mais
Bash présente des avantages décisifs dans un contexte système :

Il est **omniprésent**. Tout serveur Linux dispose de Bash. Pas
besoin d'installer un interpréteur, de gérer des dépendances, de
se demander quelle version est disponible. Un script Bash s'exécute
partout, immédiatement.

Il est **natif du shell**. Bash n'appelle pas des commandes système
à travers une couche d'abstraction — il est le shell. Chaque
commande que vous avez apprise dans les modules précédents peut
être directement intégrée dans un script.

Il est **attendu**. Dans les pipelines CI/CD (GitHub Actions,
GitLab CI, Jenkins), les scripts Bash sont la lingua franca de
l'automatisation. Les équipes DevOps, les administrateurs systèmes,
les ingénieurs cloud : tous lisent et écrivent du Bash.

En maîtrisant le scripting Bash, vous passez d'utilisateur du
terminal à architecte de l'automatisation. Vous ne subissez plus
les tâches répétitives — vous les déléguez à des scripts fiables
et documentés.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Créer, rendre exécutable et documenter un script Bash structuré
  respectant les conventions professionnelles
- Déclarer et manipuler des variables, exploiter les variables
  spéciales et gérer les arguments passés en ligne de commande
- Implémenter des structures conditionnelles (`if`, `case`) et des
  boucles (`for`, `while`) pour contrôler le flux d'un script
- Écrire des fonctions réutilisables avec paramètres, variables
  locales et codes de retour explicites
- Mettre en place une gestion robuste des erreurs avec `set -euo
  pipefail`, `trap` et la vérification des codes de retour
- Écrire des scripts de production couvrant des cas d'usage CDA
  concrets : déploiement, backup, monitoring, initialisation de
  projet
