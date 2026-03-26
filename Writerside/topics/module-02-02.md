# Se déplacer dans l'arborescence

## Introduction

Vous connaissez maintenant la carte du territoire Linux. Il est temps
d'apprendre à vous y déplacer. Quatre commandes constituent le socle
de toute navigation en ligne de commande : `pwd`, `cd`, `ls` et
`tree`. Elles semblent simples — et elles le sont dans leur usage
de base. Mais leurs options et leurs combinaisons font la différence
entre un développeur qui tâtonne et un professionnel qui se déplace
avec aisance et efficacité.

Pensez à un pilote de ligne. Il n'a pas besoin de réfléchir pour
lire ses instruments de bord : la lecture est automatique, instantanée.
De même, un développeur expérimenté utilise `pwd`, `cd` et `ls`
sans même y penser. L'objectif de cette partie est de vous amener
à ce niveau d'automatisme.

Ces commandes sont celles que vous utiliserez des milliers de fois.
Autant les maîtriser complètement dès maintenant.

### `pwd` : se repérer dans l'arborescence

Avez-vous déjà perdu le fil dans une longue session de terminal,
au point de ne plus savoir dans quel répertoire vous vous trouviez ?
`pwd` résout ce problème en une fraction de seconde.

`pwd` signifie **P**rint **W**orking **D**irectory. C'est la commande
la plus simple de Linux : elle affiche le chemin absolu du répertoire
courant. Rien de plus, mais c'est souvent exactement ce dont on a
besoin.

```bash
# Afficher le répertoire courant
pwd
# Exemple de sortie :
# /home/alice/projets/webapp
```

`pwd` est particulièrement utile dans deux situations :

Quand vous avez navigué dans plusieurs répertoires et perdu le fil.
Quand vous écrivez un script et que vous voulez capturer le répertoire
de travail pour l'utiliser plus tard.

```bash
# Capturer le répertoire courant dans une variable
REPERTOIRE_PROJET=$(pwd)
echo "Je travaille dans : $REPERTOIRE_PROJET"

# Revenir à ce répertoire après l'avoir quitté
cd /tmp
# ... opérations diverses ...
cd "$REPERTOIRE_PROJET"
```

<note>
Dans la grande majorité des terminaux modernes, le répertoire courant
est affiché dans le prompt. `pwd` reste utile dans les scripts et
quand le prompt est personnalisé de façon à ne pas afficher le
chemin complet.
</note>

#### Exemple pratique {id="exemple-pratique-12"}

```bash
# Séquence de navigation avec pwd pour se repérer
pwd
# /home/alice

cd /etc/nginx
pwd
# /etc/nginx

cd sites-enabled
pwd
# /etc/nginx/sites-enabled

cd ~
pwd
# /home/alice
```

---

### `cd` : se déplacer dans l'arborescence

`cd` (**C**hange **D**irectory) est la commande de déplacement de
Linux. Elle semble triviale, mais ses variantes et raccourcis sont
essentiels à l'efficacité quotidienne. Considérez `cd` comme votre
système de transport : vous pouvez marcher à pied (taper tout le
chemin), mais il y a des raccourcis bien plus rapides.

#### Syntaxe de base

```bash
# Aller dans un répertoire par chemin absolu
cd /var/log

# Aller dans un sous-répertoire (chemin relatif)
cd nginx

# Remonter d'un niveau
cd ..

# Remonter de deux niveaux
cd ../..

# Aller dans son répertoire personnel (trois façons équivalentes)
cd
cd ~
cd $HOME
```

#### Les raccourcis de `cd` à connaître absolument

Au-delà de la syntaxe de base, quatre raccourcis transforment votre
efficacité :

**`cd -` : revenir au répertoire précédent**

C'est l'un des raccourcis les plus utiles et les moins connus des
débutants. Il permet de basculer rapidement entre deux répertoires,
comme un bouton "retour" dans un navigateur.

```bash
cd /var/log
cd /etc/nginx
cd -        # retourne dans /var/log
cd -        # retourne dans /etc/nginx
```

**`cd ~` : toujours à portée de main**

Quel que soit l'endroit où vous vous trouvez dans l'arborescence,
`cd ~` ou simplement `cd` vous ramène instantanément à votre
répertoire personnel.

```bash
# Depuis n'importe où
cd /proc/sys/kernel
cd ~
pwd
# /home/alice
```

**`cd ..` et `cd ../..` : remonter l'arborescence**

La navigation vers les répertoires parents est fréquente. Habituez-
vous à enchaîner les `..` pour remonter de plusieurs niveaux.

```bash
# Depuis /home/alice/projets/webapp/src
cd ..       # → /home/alice/projets/webapp
cd ../..    # → /home/alice/projets
```

**La complétion par tabulation**

Ce n'est pas une option de `cd`, mais un comportement du shell.
Appuyez sur `Tab` après avoir commencé à taper un nom de répertoire :
le shell complète automatiquement. Deux `Tab` successifs affichent
toutes les possibilités.

```bash
cd /etc/ng<Tab>         # complète en /etc/nginx/
cd /home/ali<Tab>       # complète en /home/alice/
```

<tip>
La complétion par tabulation fonctionne pour toutes les commandes,
pas seulement `cd`. C'est l'une des fonctionnalités les plus
précieuses du terminal : prenez l'habitude de l'utiliser
systématiquement.
</tip>

#### Exemple pratique {id="exemple-pratique-13"}

Voici une séquence de navigation typique lors de la maintenance d'un
serveur web :

```bash
# Départ depuis le répertoire personnel
pwd
# /home/deploy

# Aller voir la configuration Nginx
cd /etc/nginx/sites-enabled
ls

# Aller voir les logs correspondants
cd /var/log/nginx
ls -lt          # trier par date pour voir les plus récents

# Revenir rapidement à la configuration
cd -
# /etc/nginx/sites-enabled

# Rentrer à la maison
cd ~
pwd
# /home/deploy
```

#### Exercice 1

Partant du répertoire `/home/alice/projets/webapp`, écrivez la
séquence de commandes `cd` pour atteindre chacune des destinations
suivantes en utilisant des chemins relatifs chaque fois que c'est
pertinent :

1. `/home/alice/projets/api`
2. `/home/alice`
3. `/etc/nginx`
4. Revenir à `/home/alice/projets/webapp` depuis `/etc/nginx`
   en une seule commande

##### Correction exercice 1 {collapsible="true"}

Point de départ : `/home/alice/projets/webapp`

```bash
# 1. Aller dans /home/alice/projets/api
cd ../api
# Explication : .. remonte vers /home/alice/projets,
# puis on descend dans api/

# 2. Aller dans /home/alice
cd ~/
# ou
cd ../..
# ../.. depuis /home/alice/projets/webapp :
#   ..  → /home/alice/projets
#   ../.. → /home/alice

# 3. Aller dans /etc/nginx
# Ici, un chemin relatif serait peu pratique (trop de .. nécessaires
# pour remonter jusqu'à la racine). Le chemin absolu est le bon choix.
cd /etc/nginx

# 4. Revenir dans /home/alice/projets/webapp depuis /etc/nginx
# Si c'était le dernier répertoire visité, cd - est la solution :
cd -
# Sinon, chemin absolu :
cd /home/alice/projets/webapp
```

Le point clé de la question 3 : quand un chemin relatif serait plus
long et moins lisible qu'un chemin absolu, le chemin absolu est le
bon choix. `cd /etc/nginx` est bien plus clair que
`cd ../../../../etc/nginx`.

---

### `ls` : explorer le contenu d'un répertoire

`ls` (**l**i**s**t) est la commande que vous taperez le plus souvent
dans votre vie de développeur Linux. Elle liste le contenu d'un
répertoire. Sa syntaxe de base est triviale, mais ses options la
transforment en un outil de diagnostic puissant.

#### `ls` sans options : le minimum

```bash
# Lister le répertoire courant
ls

# Lister un répertoire spécifique
ls /etc

# Lister plusieurs répertoires
ls /etc /var/log
```

Sans options, `ls` affiche les noms des fichiers et répertoires,
triés alphabétiquement, en colonnes. Les fichiers cachés (dont le
nom commence par `.`) ne sont pas affichés.

#### Les options essentielles

**`-l` : format long (le plus utilisé)**

Affiche les détails complets de chaque entrée sur une ligne :
permissions, nombre de liens, propriétaire, groupe, taille, date
de modification et nom.

```bash
ls -l /etc/nginx
# -rw-r--r-- 1 root root 1490 nov  8 14:32 nginx.conf
# drwxr-xr-x 2 root root 4096 nov  8 14:32 sites-available
```

Lecture d'une ligne en format long :

```
-rw-r--r--  1  root  root  1490  nov 8 14:32  nginx.conf
     |       |   |     |     |       |             |
permissions liens proprio. groupe taille   date     nom
```

**`-a` : afficher les fichiers cachés**

Sous Linux, tout fichier ou répertoire dont le nom commence par `.`
est considéré comme caché. Ces fichiers contiennent souvent des
configurations importantes (`.bashrc`, `.gitignore`, `.env`).

```bash
ls -a ~
# .  ..  .bash_history  .bashrc  .profile  .ssh  projets
```

**`-h` : tailles lisibles**

Par défaut, `-l` affiche les tailles en octets. `-h` (human-readable)
les convertit en Ko, Mo, Go selon les cas.

```bash
ls -lh /var/log
# -rw-r--r-- 1 root root 4,2M nov  8 14:32 syslog
# -rw-r--r-- 1 root root 120K nov  8 12:00 auth.log
```

**`-t` : trier par date de modification**

Affiche les fichiers du plus récent au plus ancien. Précieux pour
identifier les derniers fichiers modifiés dans un répertoire de logs
ou de déploiement.

```bash
ls -lt /var/log
# Affiche les logs les plus récents en premier
```

**`-S` : trier par taille**

Affiche les fichiers du plus grand au plus petit. Utile pour
identifier rapidement les fichiers volumineux qui saturent un disque.

```bash
ls -lhS /var/log
# Affiche les logs les plus volumineux en premier
```

**`-R` : récursif**

Liste le contenu du répertoire et de tous ses sous-répertoires.
Utile pour avoir une vue d'ensemble, bien que `tree` (vu plus loin)
soit souvent plus lisible pour cet usage.

```bash
ls -R /etc/nginx
```

#### Combinaisons courantes

Les options se combinent librement. Voici les combinaisons que tout
développeur Linux utilise régulièrement :

```bash
# Le couteau suisse : détails + cachés + tailles lisibles
ls -lah

# Détails + tailles lisibles (sans les cachés)
ls -lh

# Les plus récents en premier avec tailles lisibles
ls -lht /var/log

# Les plus volumineux en premier
ls -lhS /var/log

# Tout voir, même les cachés, trié par date
ls -laht ~
```

<note>
Sur Ubuntu, `ls` est configuré pour afficher les couleurs par défaut
(via l'alias `ls --color=auto`). Les répertoires apparaissent en
bleu, les fichiers exécutables en vert, les liens symboliques en
cyan. Ces couleurs facilitent la lecture mais n'apparaissent pas
dans les scripts ou les pipes.
</note>

#### Exemple pratique {id="exemple-pratique-14"}

Voici comment utiliser `ls` pour diagnostiquer rapidement un serveur :

```bash
# Voir l'état d'un répertoire de déploiement
ls -lah /var/www/mon-app/

# Trouver les logs les plus récents
ls -lt /var/log | head -10

# Trouver les fichiers les plus volumineux dans /var/log
ls -lhS /var/log | head -10

# Vérifier les fichiers de configuration actifs de Nginx
ls -la /etc/nginx/sites-enabled/
# Les liens symboliques (l en début de ligne) pointent vers
# sites-available/
```

#### Exercice 2

Vous avez accès à un serveur de production et votre responsable vous
demande de répondre rapidement à ces questions en une seule commande
chacune :

1. Quels fichiers se trouvent dans `/etc/ssh` (avec les détails et
   les tailles lisibles) ?
2. Quels sont les 5 fichiers de log les plus récents dans `/var/log`
   (avec les détails) ?
3. Y a-t-il des fichiers cachés dans `/home/deploy` ?
4. Quels sont les fichiers les plus volumineux dans `/var/log`
   (avec tailles lisibles) ?

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Contenu de /etc/ssh avec détails et tailles lisibles
ls -lh /etc/ssh
# Attendu : les clés du serveur (ssh_host_*), sshd_config, etc.

# 2. Les 5 fichiers de log les plus récents
ls -lt /var/log | head -6
# head -6 : la première ligne est l'en-tête "total X",
# les 5 suivantes sont les fichiers.
# Ou sans la ligne d'en-tête :
ls -lt /var/log | tail -n +2 | head -5

# 3. Fichiers cachés dans /home/deploy
ls -la /home/deploy
# Les entrées commençant par . sont les fichiers cachés.
# Chercher notamment : .ssh, .bashrc, .bash_history, .profile

# 4. Les fichiers les plus volumineux dans /var/log
ls -lhS /var/log
# Le premier fichier listé est le plus volumineux.
# Combiner avec head pour limiter l'affichage :
ls -lhS /var/log | head -10
```

---

### `tree` : visualiser l'arborescence

`ls` est excellent pour inspecter un répertoire à la fois, mais que
faire quand vous avez besoin de comprendre l'organisation complète
d'un projet ou d'un répertoire avec plusieurs niveaux de
sous-répertoires ? C'est le rôle de `tree`.

`tree` affiche l'arborescence complète d'un répertoire sous forme
d'un diagramme arborescent, immédiatement lisible.

<note>
`tree` n'est pas installé par défaut sur toutes les distributions.
Sur Ubuntu/Debian :

```bash
sudo apt install tree
```
</note>

#### Utilisation de base

```bash
# Afficher l'arborescence du répertoire courant
tree

# Afficher l'arborescence d'un répertoire spécifique
tree /etc/nginx
```

Exemple de sortie pour un projet web :

```
/home/alice/projets/webapp
├── package.json
├── README.md
├── src
│   ├── index.js
│   ├── routes
│   │   ├── auth.js
│   │   └── api.js
│   └── models
│       └── user.js
├── tests
│   └── auth.test.js
└── docs
    └── api.md

5 directories, 8 files
```

#### Options utiles de `tree`

**`-L n` : limiter la profondeur**

Sur un grand projet, `tree` sans limite peut afficher des milliers
de lignes. `-L n` limite l'affichage à `n` niveaux de profondeur.

```bash
# Afficher seulement 2 niveaux de profondeur
tree -L 2 /etc

# Premier niveau uniquement (équivalent à ls pour les répertoires)
tree -L 1 /
```

**`-a` : inclure les fichiers cachés**

```bash
tree -a ~
# Affiche également les .bashrc, .ssh, .gitignore, etc.
```

**`-d` : afficher uniquement les répertoires**

Utile pour comprendre l'organisation générale sans être noyé dans
les fichiers.

```bash
tree -d /etc/nginx
```

**`-h` : tailles lisibles**

Affiche la taille de chaque fichier en format humain.

```bash
tree -h /var/log
```

**`--prune` et `-I` : filtrer l'affichage**

```bash
# Ignorer le répertoire node_modules (utile sur les projets Node.js)
tree -I node_modules

# Ignorer plusieurs patterns
tree -I "node_modules|*.log|.git"
```

#### Exemple pratique {id="exemple-pratique-15"}

`tree` est particulièrement utile pour comprendre la structure d'un
projet ou d'une configuration :

```bash
# Structure d'un projet Node.js (sans node_modules)
tree -I node_modules -L 3 /home/alice/mon-projet

# Structure de configuration Nginx
tree /etc/nginx

# Répertoires de premier niveau du système
tree -L 1 -d /

# Aperçu d'un répertoire de déploiement
tree -h -L 2 /var/www/

# Arborescence avec fichiers cachés pour auditer le home
tree -a -L 2 ~
```

#### Exercice 3

Vous êtes en charge de documenter la structure d'un serveur pour
un audit. Votre responsable vous demande :

1. La structure des répertoires de `/etc/nginx` sur 2 niveaux, en
   n'affichant que les répertoires
2. La liste de tous les fichiers (y compris cachés) du répertoire
   personnel de l'utilisateur courant, sur 1 niveau de profondeur
3. La structure complète du répertoire `/var/www` avec les tailles
   de fichiers

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Structure répertoires /etc/nginx sur 2 niveaux
tree -d -L 2 /etc/nginx
# Exemple de sortie :
# /etc/nginx
# ├── conf.d
# ├── modules-available
# ├── modules-enabled
# ├── sites-available
# └── sites-enabled

# 2. Fichiers et cachés du home sur 1 niveau
tree -a -L 1 ~
# Exemple de sortie :
# /home/alice
# ├── .bash_history
# ├── .bashrc
# ├── .profile
# ├── .ssh
# └── projets

# 3. Structure /var/www avec tailles
tree -h /var/www
# Affiche les fichiers avec leurs tailles en Ko/Mo
```

---

## Exercice final

Vous avez pris en charge l'administration d'un nouveau serveur Linux.
Votre première mission est de produire un rapport d'exploration du
système pour votre équipe. Pour chaque point, rédigez la commande
exacte et expliquez le résultat attendu.

1. Affichez où vous vous trouvez au démarrage de votre session.
2. Naviguez vers `/etc/nginx` et listez son contenu avec tous les
   détails et les tailles lisibles.
3. Sans quitter `/etc/nginx`, affichez le contenu du répertoire
   `/var/log` trié du plus récent au plus ancien, en ne montrant
   que les 5 premiers résultats.
4. Revenez instantanément là où vous étiez avant d'aller dans
   `/etc/nginx`.
5. Affichez la structure complète du répertoire `/etc/nginx` sur
   2 niveaux avec `tree`.
6. Depuis n'importe où, revenez en une commande dans votre répertoire
   personnel et affichez les fichiers cachés qu'il contient.

### Correction exercice final {collapsible="true"}

```bash
# 1. Afficher le répertoire de démarrage
pwd
# Attendu : /home/alice (ou le home de l'utilisateur courant)

# 2. Aller dans /etc/nginx et lister avec détails et tailles
cd /etc/nginx
ls -lh
# Attendu : liste avec permissions, propriétaires, tailles (K/M)
# et noms des fichiers (nginx.conf, mime.types, sites-available/, etc.)

# 3. Lister /var/log trié par date sans quitter /etc/nginx
ls -lt /var/log | head -6
# Explication :
#   -l : format long
#   -t : tri par date de modification (plus récent en premier)
#   head -6 : 1 ligne d'en-tête + 5 fichiers
# La commande est lancée depuis /etc/nginx mais liste /var/log
# grâce au chemin absolu en argument de ls.

# 4. Revenir au répertoire précédent
cd -
# Retourne là où on était avant cd /etc/nginx
# (la cible dépend de l'étape 1, probablement /home/alice)

# 5. Arborescence de /etc/nginx sur 2 niveaux
tree -L 2 /etc/nginx
# Exemple de sortie :
# /etc/nginx
# ├── conf.d
# ├── mime.types
# ├── nginx.conf
# ├── sites-available
# │   └── default
# └── sites-enabled
#     └── default -> /etc/nginx/sites-available/default

# 6. Retourner au home et afficher les fichiers cachés
cd ~
ls -a
# ou en une ligne :
cd ~ && ls -a
# Les fichiers cachés : .bash_history, .bashrc, .profile,
# .ssh/, etc.
```

**Point important sur la commande 3** : `ls -lt /var/log | head -6`
illustre un principe clé — vous pouvez inspecter n'importe quel
répertoire du système en le passant en argument à `ls`, sans avoir
à vous y déplacer avec `cd`. C'est plus rapide et ne modifie pas
votre répertoire courant.

---

## Conclusion de la partie

Vous maîtrisez maintenant les quatre commandes de navigation
fondamentales : `pwd` pour vous repérer, `cd` pour vous déplacer
avec ses raccourcis essentiels (`cd -`, `cd ~`, la tabulation), `ls`
avec ses options clés (`-l`, `-a`, `-h`, `-t`, `-S`) et leurs
combinaisons courantes, et `tree` pour une vision globale de
l'arborescence.

Ces commandes sont le quotidien de tout développeur travaillant sur
Linux. Elles ne nécessitent pas de mémorisation forcée : elles
s'acquièrent naturellement par la pratique. Dès la prochaine session
de terminal, utilisez-les systématiquement. Dans quelques semaines,
elles seront aussi naturelles que d'ouvrir un explorateur de fichiers.

Le TP qui suit vous donne l'occasion de les combiner dans un contexte
professionnel réaliste.
