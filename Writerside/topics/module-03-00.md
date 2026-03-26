# Module 3 — Gestion des fichiers et répertoires

## Introduction

Imaginez que vous arrivez dans une nouvelle ville et que l'on vous
confie les clés d'un grand entrepôt. Vous savez maintenant vous repérer
dans cet entrepôt — vous avez appris à lire les plans, à vous déplacer
d'un rayon à l'autre, à comprendre l'organisation générale des lieux.
C'est ce que le module précédent vous a appris : naviguer dans
l'arborescence Linux.

Mais connaître un entrepôt ne suffit pas pour travailler dedans. Il faut
aussi savoir créer de nouvelles étagères, déplacer des cartons d'un
rayon à un autre, copier des documents importants, retirer les articles
obsolètes, retrouver un colis précis parmi des milliers, et parfois
sélectionner d'un seul geste tous les articles d'une même catégorie.
C'est exactement ce que vous allez apprendre dans ce module : manipuler
les fichiers et les répertoires avec précision et efficacité.

Chaque jour, en tant que développeur, vous créez des fichiers de
configuration, des scripts, des répertoires de projet. Vous copiez des
templates, vous déplacez des artefacts de build, vous supprimez des
fichiers temporaires. Ces gestes, que vous effectuez peut-être encore
à la souris dans un gestionnaire de fichiers graphique, peuvent être
réalisés en une fraction de seconde depuis le terminal, avec une
précision et une puissance que l'interface graphique ne peut pas égaler.

### Une question de méthode

Avez-vous déjà cherché un fichier pendant vingt minutes sur votre
ordinateur, en cliquant frénétiquement dans des répertoires imbriqués ?
Ou passé une matinée à renommer cent fichiers un par un ? En ligne de
commande, ces opérations prennent quelques secondes. La commande `find`
parcourt des milliers de fichiers en un instant. Le globbing permet de
sélectionner en un seul pattern tous les fichiers `.log` d'un projet,
quelle que soit leur profondeur dans l'arborescence.

Mais cette puissance a un revers : une commande mal formulée peut
supprimer des fichiers importants sans demander confirmation. Le terminal
ne met pas à la corbeille — il supprime définitivement. C'est pourquoi
ce module accorde autant d'importance aux bonnes pratiques qu'aux
commandes elles-mêmes. Comprendre ce que l'on fait, vérifier avant
d'agir, utiliser les options de sécurité disponibles : ce sont des
réflexes que vous allez construire ici.

### Ce que fait un développeur au quotidien

Lors d'une journée de travail typique, un développeur manipule des
fichiers en permanence. Il initialise la structure d'un nouveau projet
en créant plusieurs répertoires d'un seul coup. Il déplace des fichiers
de configuration entre des environnements. Il crée des liens symboliques
pour partager des ressources entre plusieurs projets sans les dupliquer.
Il recherche tous les fichiers contenant un certain pattern pour
effectuer un refactoring. Il nettoie les fichiers temporaires générés
par un build. Il archive une ancienne version d'un projet avant d'en
démarrer une nouvelle.

Toutes ces opérations peuvent se faire graphiquement, mais un bon
développeur les fait en ligne de commande parce que c'est plus rapide,
plus précis, et surtout automatisable. Un script de déploiement qui
crée des répertoires, copie des fichiers, configure des permissions
et nettoie les anciens artefacts — voilà ce que vous saurez écrire
à l'issue de ce module.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Créer des fichiers et des structures de répertoires complexes en une
  seule commande
- Copier, déplacer et renommer des fichiers et répertoires en maîtrisant
  les options essentielles
- Supprimer des fichiers et répertoires en toute sécurité, avec les
  protections appropriées
- Distinguer les liens symboliques des liens physiques et choisir le bon
  type selon le contexte
- Rechercher des fichiers selon des critères variés (nom, type, taille,
  date) avec la commande `find`
- Utiliser le globbing pour sélectionner et manipuler des ensembles de
  fichiers en une seule opération
