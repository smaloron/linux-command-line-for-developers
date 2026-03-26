# Conclusion du module 3

## Récapitulatif

Ce module vous a emmené du début à la fin du cycle de vie d'un fichier
sous Linux : de sa création à sa suppression, en passant par la copie,
le déplacement, le renommage, la mise en lien, et la recherche.

Voici les compétences que vous avez développées, en lien avec les
objectifs annoncés en introduction :

**Créer des structures de répertoires complexes** (partie 1) : la
combinaison de `mkdir -p` et de l'expansion des accolades vous permet
d'initialiser un projet entier en une seule ligne. Cette technique est
au coeur des scripts d'initialisation de projet et des scripts de
déploiement.

**Copier, déplacer et renommer en maîtrisant les options** (partie 1) :
`cp -a` pour les sauvegardes qui préservent les attributs, `cp -i` pour
la sécurité, `mv` pour le déplacement et le renommage, `rename` pour le
renommage en masse — vous savez choisir le bon outil selon le contexte.

**Supprimer en toute sécurité** (partie 1) : la règle de lister avant
d'agir, l'utilisation de `-i`, la vérification des variables dans les
scripts avant un `rm -rf` — ces réflexes font la différence entre un
développeur prudent et un développeur qui a un jour supprimé des données
de production.

**Maîtriser les liens symboliques et physiques** (partie 2) : les
symlinks sont au coeur des déploiements versionnés, de la gestion
des dotfiles, des gestionnaires de versions. Vous savez créer, vérifier
et mettre à jour des liens symboliques — y compris les mettre à jour
atomiquement avec `ln -sf`.

**Rechercher des fichiers avec `find`** (partie 2) : cette commande
est votre loupe. Recherche par nom, par type, par taille, par date,
par permissions, combinaison de critères, action sur les résultats —
vous avez couvert l'essentiel de ce que `find` peut faire.

**Utiliser le globbing** (partie 3) : les wildcards `*`, `?`, `[...]`
et l'expansion des accolades `{}` vous permettent de travailler sur
des ensembles de fichiers avec la même concision que sur un seul.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande crée simultanément les répertoires
`src/`, `tests/` et `docs/` s'ils n'existent pas encore, dans un
répertoire `projet/` lui-même inexistant ?

A. `mkdir projet/src projet/tests projet/docs`
B. `touch -p projet/{src,tests,docs}`
C. `mkdir -p projet/{src,tests,docs}`
D. `mkdir -r projet/src projet/tests projet/docs`

---

**Question 2** : Vous exécutez `ln -s /opt/node-v20/bin/node /usr/bin/node`.
Que se passe-t-il si vous supprimez ensuite `/opt/node-v20/` ?

A. Le fichier `/usr/bin/node` est aussi supprimé automatiquement
B. Le lien `/usr/bin/node` devient cassé (dangling symlink)
C. Le contenu de `node` est copié dans `/usr/bin/node` avant suppression
D. Linux refuse de supprimer `/opt/node-v20/` car un lien y pointe

---

**Question 3** : Quelle commande `find` permet de trouver tous les
fichiers `.log` modifiés dans les 24 dernières heures dans `/var/log` ?

A. `find /var/log -name "*.log" -mtime 1`
B. `find /var/log -name "*.log" -mtime -1`
C. `find /var/log -name "*.log" -mtime +1`
D. `find /var/log -name "*.log" -date -24h`

---

**Question 4** : Vous souhaitez copier le répertoire `config/` vers
`config-backup/` en préservant les permissions et les dates de
modification. Quelle commande utiliser ?

A. `cp -r config/ config-backup/`
B. `cp -a config/ config-backup/`
C. `cp -p config/ config-backup/`
D. `mv config/ config-backup/ && cp config-backup/ config/`

---

**Question 5** : Quel pattern globbing sélectionne les fichiers
`test_orders.py`, `test_products.py` mais pas `test_orders.pyc` ni
`unit_test.py` ?

A. `test*.py`
B. `test_*.py`
C. `test_?*.py`
D. `[t]est_*.py`

---

### Questions ouvertes

**Question 1** : Expliquez la différence fondamentale entre un lien
symbolique et un lien physique. Dans quel cas professionnel préféreriez-vous
utiliser un lien symbolique plutôt qu'une simple copie de fichier ?

**Question 2** : Vous travaillez sur un serveur et vous devez supprimer
tous les fichiers `.log` de plus de 30 jours dans `/var/log/app/`. Décrivez
la démarche prudente pour effectuer cette opération, en indiquant les
commandes que vous utiliseriez dans l'ordre.

**Question 3** : Quelle est la différence entre `cp -a` et `cp -r` ?
Laquelle choisiriez-vous pour effectuer une sauvegarde avant une
opération risquée, et pourquoi ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`mkdir -p projet/{src,tests,docs}` est la bonne réponse. L'option `-p`
crée tous les répertoires parents manquants (ici `projet/`) et ne génère
pas d'erreur si un répertoire existe déjà. L'expansion des accolades
`{src,tests,docs}` est développée par le shell avant d'appeler `mkdir`.
La réponse A fonctionnerait aussi (si `projet/` existait déjà), mais
elle ne crée pas `projet/` elle-même. `touch` (B) crée des fichiers,
pas des répertoires. L'option `-r` (D) n'existe pas pour `mkdir`.

#### Réponse 2 : **B**

Un lien symbolique est un fichier séparé dont le contenu est le chemin
vers la cible. Si la cible est supprimée, le lien devient "cassé" :
il existe toujours dans le système de fichiers, mais pointe vers un
chemin inexistant. Toute tentative d'utiliser le lien produit une erreur
"No such file or directory". Linux ne suit pas les liens symboliques pour
protéger les cibles de suppression.

#### Réponse 3 : **B**

`-mtime -1` signifie "modifié il y a moins de 1 jour" (c'est-à-dire dans
les 24 dernières heures). La convention de `find` est : `-mtime -N` pour
moins de N jours, `-mtime +N` pour plus de N jours, `-mtime N` pour
exactement N jours (rare). L'option `-date` (D) n'existe pas dans `find`.

#### Réponse 4 : **B**

`cp -a` est équivalent à `cp -rp --preserve=all` : elle copie
récursivement (`-r`), préserve les attributs (`-p` : permissions,
propriétaire, dates) et conserve les liens symboliques. C'est l'option
de référence pour les sauvegardes. `cp -r` (A) copie récursivement mais
ne garantit pas la préservation des attributs. `cp -p` (C) ne fonctionne
pas sur les répertoires sans `-r`.

#### Réponse 5 : **B**

`test_*.py` est la bonne réponse. Le `*` correspond à n'importe quelle
chaîne de caractères, mais l'extension `.py` est spécifiée explicitement,
ce qui exclut `.pyc`. Le préfixe `test_` avec l'underscore exclut
`unit_test.py` (qui ne commence pas par `test_`). La réponse A (`test*.py`)
inclurait des fichiers comme `testing.py` ou `testeur.py`. Les réponses C
et D sont fonctionnellement identiques à B dans ce contexte, mais B est
la forme la plus claire et directe.

---

### Réponses aux questions ouvertes

#### Réponse 1

Un lien symbolique est un fichier spécial qui contient le chemin vers
un autre fichier ou répertoire. Si la cible est supprimée, le lien
devient cassé. Un lien physique est un second nom pour le même inode :
les deux noms sont absolument équivalents, et le fichier n'est supprimé
que quand tous les liens physiques vers lui sont effacés.

Un cas professionnel typique pour préférer un symlink à une copie : le
déploiement versionné. On maintient plusieurs versions d'une application
dans des répertoires distincts (`releases/v1.0.0/`, `releases/v2.0.0/`)
et on utilise un lien symbolique `current` qui pointe vers la version
active. La mise à jour du lien (`ln -sf releases/v2.0.0 current`) est
instantanée et atomique, permettant un rollback immédiat en cas de
problème. Une copie serait volumineuse, lente, et le retour arrière
serait une nouvelle opération de copie.

#### Réponse 2

La démarche prudente se déroule en trois temps. D'abord, identifier
précisément ce qui sera supprimé sans rien supprimer encore :

```bash
find /var/log/app -type f -name "*.log" -mtime +30
```

Ensuite, si la liste est cohérente, vérifier l'espace récupérable :

```bash
find /var/log/app -type f -name "*.log" -mtime +30 \
    -exec du -ch {} + | tail -1
```

Enfin, effectuer la suppression avec un affichage de ce qui est supprimé
pour avoir une trace :

```bash
find /var/log/app -type f -name "*.log" -mtime +30 \
    -exec rm -v {} \;
```

L'alternative plus concise avec `-delete` peut être utilisée mais
n'affiche pas les fichiers supprimés. Ne jamais utiliser `rm -rf` sur
un répertoire de logs complet sans avoir identifié précisément les
fichiers concernés.

#### Réponse 3

`cp -r` copie récursivement le contenu d'un répertoire, mais peut
ne pas préserver les métadonnées : les permissions peuvent être
modifiées par le umask en vigueur, les dates de modification sont
réinitialisées, et les liens symboliques peuvent être suivis et
dupliqués plutôt que recréés.

`cp -a` (archive) est équivalent à `cp -rp --preserve=all` : la copie
est récursive, les permissions sont préservées exactement, les dates
de modification sont conservées, et les liens symboliques sont recréés
tels quels au lieu d'être suivis.

Pour une sauvegarde avant une opération risquée, on choisit `cp -a`
sans hésiter : l'objectif est d'obtenir une copie identique à l'original
sous tous les aspects. Si les permissions changent ou si les symlinks
sont cassés dans la sauvegarde, le retour arrière peut échouer ou
produire un comportement différent de l'original.

---

## Conclusion du module

### Ce que vous avez appris

Ce module vous a donné les compétences pratiques pour gérer des fichiers
et des répertoires sous Linux avec précision et efficacité. Vous savez
maintenant créer des structures de projet complexes en une seule commande,
maîtriser les opérations de copie et de déplacement avec leurs options
de sécurité, supprimer des fichiers en toute connaissance de cause, et
retrouver n'importe quel fichier dans une arborescence complexe.

Les objectifs annoncés en introduction ont été atteints : vous pouvez
créer des structures de répertoires imbriquées avec `mkdir -p` et les
accolades (partie 1), copier et déplacer des fichiers avec les bonnes
options selon le contexte (partie 1), supprimer de façon sécurisée avec
les protections appropriées (partie 1), utiliser les liens symboliques
pour les patterns de déploiement professionnels (partie 2), rechercher
des fichiers selon des critères multiples avec `find` (partie 2), et
sélectionner des ensembles de fichiers avec le globbing (partie 3).

Le TP final vous a permis de mettre tout cela en oeuvre dans un
scénario réaliste de déploiement : l'un des contextes où ces compétences
sont les plus précieuses.

### Aller plus loin

Pour approfondir vos compétences en gestion de fichiers :

- Explorez `rsync` pour la synchronisation avancée de répertoires,
  notamment avec l'option `--dry-run` qui simule les opérations sans
  les effectuer
- Apprenez `inotifywait` pour surveiller les changements de fichiers
  en temps réel — utile pour déclencher des actions automatiques
- Intéressez-vous aux ACL (Access Control Lists) avec `getfacl` et
  `setfacl` pour des politiques de permissions plus fines que le modèle
  Unix classique
- Découvrez `locate` et `updatedb` pour des recherches encore plus rapides
  que `find` sur des systèmes où la base d'index est maintenue à jour

### Conseils pour la pratique professionnelle

Adoptez dès maintenant deux réflexes fondamentaux. Le premier : ne
supprimez jamais sans vérifier — un `ls` ou un `find` préalable, et si
possible un test avec `echo rm` pour voir la commande sans l'exécuter.
Le second : dans vos scripts, testez toujours que vos variables ne sont
pas vides avant de les utiliser dans des commandes destructrices.

Pour la gestion de configuration en équipe, adoptez le pattern des
dotfiles versionnés avec des liens symboliques : un seul dépôt Git
contient vos `.bashrc`, `.vimrc`, `.gitconfig`, et des symlinks dans
votre répertoire home pointent vers ces fichiers. Tout changement est
versionné, et l'installation sur un nouveau poste se réduit à un `git clone`
suivi d'un script qui crée les liens.

### Ressources complémentaires

- Documentation GNU de `find` :
  [https://www.gnu.org/software/findutils/manual/html_mono/find.html](https://www.gnu.org/software/findutils/manual/html_mono/find.html)
  — la référence complète avec tous les prédicats disponibles

- Explainshell : [https://explainshell.com](https://explainshell.com)
  — collez n'importe quelle commande pour obtenir une explication
  détaillée de chaque argument

- TLDR Pages pour `find` : `tldr find` dans votre terminal (après
  installation de `tldr`) — les cas d'usage les plus courants avec
  des exemples concrets

- Guide Bash avancé sur le globbing :
  [https://www.gnu.org/software/bash/manual/bash.html#Pattern-Matching](https://www.gnu.org/software/bash/manual/bash.html#Pattern-Matching)

- Capistrano et les déploiements versionnés :
  [https://capistranorb.com/documentation/getting-started/structure/](https://capistranorb.com/documentation/getting-started/structure/)
  — pour voir comment le pattern `releases/` + `current` est utilisé
  en production

### Mot de fin

La gestion de fichiers en ligne de commande est l'une de ces compétences
qui semblent secondaires mais qui font la différence au quotidien. Ce
ne sont pas les commandes les plus complexes de Linux, mais ce sont
celles que vous utiliserez tous les jours, dans vos scripts, dans vos
déploiements, dans vos sessions de debugging. Prenez le temps de les
pratiquer jusqu'à ce qu'elles deviennent des réflexes, et vous gagnerez
un temps précieux sur l'ensemble de votre carrière.
