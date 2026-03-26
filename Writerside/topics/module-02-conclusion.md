# Conclusion du module 2

Ce module vous a conduit à travers les trois compétences fondamentales
de la navigation en ligne de commande Linux : comprendre la carte du
territoire (le FHS), maîtriser les outils de repérage et de
déplacement, et appliquer ces connaissances dans un contexte
professionnel réel.

La progression des deux parties du module couvre l'ensemble des
objectifs annoncés :

- **Partie 1** (*L'arborescence Linux et les chemins*) couvre les
  objectifs 1 et 2 : connaître le rôle de chaque répertoire du FHS
  et choisir le bon type de chemin selon le contexte.
- **Partie 2** (*Se déplacer dans l'arborescence*) couvre les
  objectifs 3, 4 et 5 : maîtriser `pwd`, `cd`, `ls` et `tree` avec
  leurs options et raccourcis essentiels.
- **Le TP** (*Exploration et cartographie d'un serveur*) met en
  pratique les cinq objectifs dans un scénario professionnel réaliste,
  en les combinant de façon concrète.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Dans quel répertoire se trouvent les fichiers de
configuration de la quasi-totalité des services Linux ?

A. `/var/conf`
B. `/etc`
C. `/usr/config`
D. `/opt`

---

**Question 2** : Vous êtes dans `/home/alice/projets/webapp`. Quel
chemin relatif mène vers `/home/alice/projets/api` ?

A. `/home/alice/projets/api`
B. `./api`
C. `../api`
D. `../../api`

---

**Question 3** : Quelle commande affiche le contenu d'un répertoire
avec les tailles de fichiers en format lisible (Ko, Mo), les fichiers
cachés inclus, et tous les détails ?

A. `ls -lah`
B. `ls -R`
C. `ls -lt`
D. `ls --all --human`

---

**Question 4** : Vous venez d'aller dans `/var/log` depuis `/etc/nginx`.
Quelle commande vous ramène dans `/etc/nginx` en une seule frappe ?

A. `cd /etc/nginx`
B. `cd back`
C. `cd -`
D. `cd ..`

---

**Question 5** : Quelle commande affiche uniquement les répertoires
de `/etc` sur 2 niveaux de profondeur ?

A. `ls -d /etc/**`
B. `tree -d -L 2 /etc`
C. `find /etc -type d -depth 2`
D. `tree /etc --dirs-only`

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre un chemin absolu et
un chemin relatif. Dans quels contextes professionnels choisissez-
vous l'un plutôt que l'autre ?

**Question 2** : Un collègue vous demande d'inspecter le serveur
pour trouver rapidement les 3 fichiers de log les plus volumineux
dans `/var/log`. Quelle commande utilisez-vous et pourquoi cette
combinaison d'options ?

**Question 3** : Vous lisez un script de déploiement qui contient
la ligne suivante :

```bash
cp ./dist/index.html ../public/index.html
```

Ce script est lancé automatiquement par un cron job depuis `/`.
Que se passe-t-il ? Quel serait le correctif approprié ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

`/etc` est le répertoire standard pour tous les fichiers de
configuration sous Linux, conformément au Filesystem Hierarchy
Standard. On y trouve la configuration de Nginx (`/etc/nginx/`),
de SSH (`/etc/ssh/`), de systemd (`/etc/systemd/`), des utilisateurs
(`/etc/passwd`), etc. `/opt` accueille les logiciels tiers installés
manuellement, pas leurs configurations. `/var/conf` et `/usr/config`
n'existent pas dans le FHS standard.

#### Réponse 2 : **C**

Depuis `/home/alice/projets/webapp`, `../api` signifie : remonter
d'un niveau vers `/home/alice/projets` (via `..`), puis descendre
dans `api`. La réponse A est un chemin absolu (commence par `/`),
non un relatif. La réponse B (`./api`) chercherait un répertoire
`api` à l'intérieur de `webapp`. La réponse D (`../../api`)
remonterait trop haut, vers `/home/alice/api`.

#### Réponse 3 : **A**

`ls -lah` combine : `-l` (format long avec tous les détails), `-a`
(tous les fichiers y compris les cachés dont le nom commence par
`.`), `-h` (tailles en format humain : Ko, Mo, Go). `ls -R` est
récursif mais n'affiche pas les détails ni les tailles lisibles.
`ls -lt` trie par date sans inclure les fichiers cachés. La syntaxe
`ls --all --human` n'existe pas (les noms longs corrects seraient
`--all` et `--human-readable`, et l'option long de `-l` est
`--format=long`).

#### Réponse 4 : **C**

`cd -` revient dans le répertoire précédent, celui d'avant la
dernière navigation. C'est le raccourci parfait pour basculer entre
deux répertoires. `cd ..` remonte d'un niveau dans l'arborescence
(de `/var/log` vers `/var`), ce qui n'est pas la même chose. `cd back`
n'est pas une commande valide.

#### Réponse 5 : **B**

`tree -d -L 2 /etc` combine : `-d` pour afficher uniquement les
répertoires (sans les fichiers), `-L 2` pour limiter la profondeur
à 2 niveaux. La syntaxe `ls -d /etc/**` affiche les fichiers du
premier niveau mais pas l'arborescence. `find /etc -type d -depth 2`
est une syntaxe valide mais affiche une liste plate, pas une
arborescence visuelle. L'option `--dirs-only` n'existe pas dans
`tree`.

---

### Réponses aux questions ouvertes

#### Réponse 1

Un **chemin absolu** commence par `/` et décrit l'emplacement complet
d'un fichier depuis la racine du système. Il est identique quel que
soit le répertoire courant, ce qui le rend non ambigu et fiable dans
tous les contextes.

Un **chemin relatif** décrit l'emplacement d'un fichier par rapport
au répertoire courant. Il ne commence jamais par `/` et utilise
les symboles `.` (répertoire courant) et `..` (répertoire parent).

Règles professionnelles de choix :

Les chemins **absolus** sont à privilégier dans les scripts shell
automatisés, les fichiers de configuration de services (Nginx,
systemd, cron), et toute commande qui peut être exécutée depuis
un répertoire courant inconnu ou variable. Un script de backup qui
utilise des chemins relatifs peut silencieusement sauvegarder le
mauvais répertoire s'il est lancé depuis un emplacement inattendu.

Les chemins **relatifs** sont adaptés aux opérations interactives
au sein d'un même projet (`cd src`, `cp ../config.json .`), aux
imports dans le code source (chemins relatifs entre modules), et
à la navigation quotidienne dans le terminal pour gagner du temps
de frappe.

#### Réponse 2

```bash
ls -lhS /var/log | grep "^-" | head -4
```

Décomposition :

- `-l` : format long pour voir la taille réelle de chaque fichier
- `-h` : tailles en format humain (Ko, Mo, Go), lisibles d'un coup
  d'œil
- `-S` : tri par taille décroissante, les plus volumineux en premier
- `grep "^-"` : filtre uniquement les fichiers ordinaires. Sans ce
  filtre, les répertoires (qui commencent par `d` dans `-l`) peuvent
  apparaître mélangés avec les fichiers et fausser le classement.
- `head -4` : 1 ligne d'en-tête (`total X`) + 3 fichiers = les 3
  plus volumineux.

#### Réponse 3

Le script utilise des chemins relatifs : `./dist/index.html` et
`../public/index.html`. Quand le cron job l'exécute depuis `/` (la
racine), ces chemins se résolvent ainsi :

- `./dist/index.html` → `/dist/index.html` (n'existe probablement
  pas)
- `../public/index.html` → `/public/index.html` (`..` depuis `/`
  reste `/`)

Le script échouera avec une erreur "No such file or directory", ou
pire, copiera vers un mauvais emplacement si des répertoires `dist`
ou `public` existent à la racine par hasard.

Le correctif est d'utiliser des chemins absolus ou d'expliciter le
répertoire de travail en début de script :

```bash
#!/bin/bash
# Option 1 : chemins absolus (recommandé)
cp /var/www/mon-app/dist/index.html /var/www/mon-app/public/index.html

# Option 2 : se placer dans le bon répertoire en début de script
cd /var/www/mon-app || exit 1
cp ./dist/index.html ../public/index.html
```

La commande `|| exit 1` est une bonne pratique : si le `cd` échoue
(répertoire inexistant), le script s'arrête immédiatement plutôt
que de continuer avec un répertoire courant incorrect.

---

## Conclusion du module

### Ce que vous avez appris

Vous avez acquis une maîtrise solide de la navigation en ligne de
commande Linux, depuis la compréhension théorique de l'arborescence
jusqu'à l'application pratique sur un serveur.

Vous connaissez la structure du Filesystem Hierarchy Standard et le
rôle de chaque répertoire principal : `/etc` pour la configuration,
`/var/log` pour les logs, `/usr/bin` pour les programmes, `/home`
pour les utilisateurs, `/tmp` pour le temporaire. Cette connaissance
vous rend immédiatement opérationnel sur n'importe quel serveur
Linux, sans avoir à chercher où se trouvent les fichiers.

Vous maîtrisez la distinction entre chemins absolus et relatifs et
savez choisir le bon type selon le contexte : absolu dans les scripts
et les configurations automatisées, relatif pour la navigation
interactive et les références internes aux projets.

Vous utilisez avec aisance les quatre commandes de navigation :
`pwd` pour vous repérer, `cd` avec ses raccourcis essentiels (`-`,
`~`, `..`, la tabulation), `ls` avec ses options clés (`-l`, `-a`,
`-h`, `-t`, `-S`) et leurs combinaisons, et `tree` pour une vue
globale de l'arborescence.

Le TP vous a permis de combiner ces compétences dans un scénario
professionnel réaliste, en explorant méthodiquement un serveur
inconnu et en produisant une cartographie structurée.

### Aller plus loin

Pour approfondir la compréhension du FHS et des systèmes de fichiers
Linux, la documentation officielle est disponible sur
[pathname.com/fhs/](https://www.pathname.com/fhs/). Elle décrit en
détail les conventions et les raisons historiques de chaque choix
d'organisation.

L'outil `ncdu` (NCurses Disk Usage) est une alternative interactive
à `du` et `tree` pour explorer l'espace disque : il permet de
naviguer dans l'arborescence et d'identifier visuellement les
répertoires et fichiers les plus volumineux. À installer avec
`sudo apt install ncdu`.

### Conseils pour la pratique professionnelle

Prenez l'habitude, dès le début d'une session sur un serveur inconnu,
de suivre une routine d'exploration : `whoami`, `pwd`, `uname -a`,
`cat /etc/os-release`. Ces quatre commandes vous donnent le contexte
nécessaire pour travailler en sécurité.

Dans vos scripts shell, définissez systématiquement le répertoire
de travail en début de script avec un `cd /chemin/absolu || exit 1`.
Cette ligne courte évite les bugs silencieux causés par un répertoire
courant inattendu.

Installez `tree` sur vos environnements de développement.
C'est un outil de visualisation très utile pour comprendre rapidement
la structure d'un projet ou d'une configuration, et pour
communiquer cette structure à votre équipe.

### Ressources complémentaires

- **Filesystem Hierarchy Standard** :
  [pathname.com/fhs/](https://www.pathname.com/fhs/)
  Documentation officielle de l'organisation du système de fichiers
  Linux.

- **Explainshell** : [explainshell.com](https://explainshell.com/)
  Collez n'importe quelle commande `ls`, `tree` ou `cd` pour voir
  la décomposition de chaque option.

- **TLDR — ls** : `tldr ls`
  Rappel rapide des options les plus utiles de `ls` avec des exemples
  pratiques.

- **Linux Journey** : [linuxjourney.com](https://linuxjourney.com/)
  Cours interactif en ligne avec exercices, incluant un module
  complet sur la navigation dans le système de fichiers.

- **OverTheWire Bandit** :
  [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/)
  Les premiers niveaux de ce jeu portent exactement sur la navigation
  dans un système Linux inconnu — exercice idéal pour consolider
  les acquis de ce module.

### Mot de fin

Naviguer dans le système de fichiers Linux finira par devenir aussi
naturel que de vous déplacer dans votre appartement — vous savez
instinctivement où se trouve chaque chose, sans avoir à réfléchir.
Ce niveau d'automatisme s'acquiert uniquement par la pratique.
À chaque fois que vous ouvrez un terminal, prenez le réflexe
d'explorer, de vous déplacer, d'inspecter. Le prochain module vous
donnera les outils pour passer à l'étape suivante : non plus
seulement naviguer, mais créer, copier, déplacer et supprimer des
fichiers.
