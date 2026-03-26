# Obtenir de l'aide en ligne de commande

## Introduction

Personne ne mémorise toutes les commandes Linux et toutes leurs
options. Même les administrateurs systèmes expérimentés consultent
régulièrement la documentation. La différence entre un débutant et
un expert n'est pas la quantité de commandes mémorisées, mais la
capacité à trouver rapidement l'information dont on a besoin.

Linux a été conçu dès l'origine avec un système d'aide intégré,
riche et accessible directement depuis le terminal. Maîtriser ces
outils d'aide, c'est acquérir une autonomie qui vous permettra
d'apprendre par vous-même, de débloquer des situations inconnues
et de progresser en continu tout au long de votre carrière.

Imaginez un médecin urgentiste. Il ne connaît pas par cœur toutes
les interactions médicamenteuses. En revanche, il sait exactement où
chercher l'information, quelle référence consulter, et comment
interpréter ce qu'il trouve. Cette capacité à trouver l'information
juste au bon moment est plus précieuse que la mémoire seule. C'est
exactement ce que cette partie vous apprend pour Linux.

### La commande `man` : le manuel du système

Avez-vous déjà acheté un appareil électronique sans lire la notice ?
Vous finissez par utiliser 10 % des fonctionnalités et passer à côté
des réglages les plus utiles. Linux est livré avec une notice
complète pour chaque commande : le manuel, accessible via `man`.

`man` (abréviation de *manual*) est le système de documentation
historique de Unix et Linux. Chaque commande, chaque fichier de
configuration, chaque appel système dispose d'une page de manuel
rédigée par ses auteurs.

```bash
# Afficher la page de manuel d'une commande
man ls

# Afficher la page de manuel de grep
man grep

# Afficher la page de manuel de man lui-même
man man
```

#### Structure d'une page de manuel

Une page `man` est structurée en sections standardisées :

```
NOM
    ls - lister le contenu d'un répertoire

SYNOPSIS
    ls [OPTION]... [FICHIER]...

DESCRIPTION
    Liste les informations sur les FICHIER (le répertoire courant
    par défaut). Trie les entrées alphabétiquement si aucune des
    options -cftuvSUX ni --sort n'est indiquée.

OPTIONS
    -a, --all
        ne pas ignorer les entrées débutant par .
    ...
```

La section **SYNOPSIS** est particulièrement utile : elle montre la
syntaxe de la commande d'un seul coup d'œil. Les éléments entre
crochets `[]` sont optionnels ; les `...` indiquent que l'option
peut être répétée.

#### Naviguer dans une page man

Les pages de manuel s'affichent dans un programme de pagination
appelé `less`. Voici les commandes de navigation essentielles :

| Touche | Action |
|--------|--------|
| `Espace` ou `f` | Page suivante |
| `b` | Page précédente |
| `j` | Ligne suivante |
| `k` | Ligne précédente |
| `g` | Aller au début |
| `G` | Aller à la fin |
| `/motif` | Rechercher un motif |
| `n` | Occurrence suivante |
| `N` | Occurrence précédente |
| `q` | Quitter |

La recherche est particulièrement puissante : sur une longue page
de manuel, taper `/recursive` puis `n` pour naviguer entre toutes
les occurrences du mot "recursive" vous permet de trouver
l'information en secondes.

#### Les sections du manuel

Le manuel Linux est organisé en 9 sections numérotées. Quand une
commande et un fichier de configuration partagent le même nom, vous
devez préciser la section :

```bash
# Section 1 : commandes utilisateur (par défaut)
man passwd

# Section 5 : fichiers de configuration
man 5 passwd
# Affiche la documentation du fichier /etc/passwd, pas la commande

# Section 8 : commandes d'administration système
man 8 mount
```

Les sections les plus utiles pour un CDA :
- **1** : commandes utilisateur (le plus courant)
- **5** : formats de fichiers et conventions
- **8** : commandes d'administration

#### Exemple pratique {id="exemple-pratique-6"}

Exercez-vous à utiliser `man` pour répondre à ces questions :

```bash
# Quel est le rôle de l'option -t de la commande ls ?
man ls
# puis taper /-t et naviguer avec n

# Quelle option de grep affiche le numéro de ligne ?
man grep
# puis taper /-n

# Comment fonctionne la commande wc ?
man wc
```

Vous remarquerez que le simple fait de chercher dans la documentation
vous expose à d'autres options utiles que vous ne connaissiez pas.
C'est l'un des bénéfices de la consultation régulière des pages man.

#### Exercice 1

Sans exécuter de commande (uniquement avec `man`), répondez aux
questions suivantes :

1. Quelle option de `cp` permet de préserver les attributs du fichier
   (permissions, horodatage) lors de la copie ?
2. Quelle option de `ls` trie les fichiers par taille, du plus grand
   au plus petit ?
3. Quel est le format exact du fichier `/etc/passwd` ? (chercher
   dans la section 5 du manuel)

##### Correction exercice 1 {collapsible="true"}

```bash
# Question 1 : option de cp pour préserver les attributs
man cp
# Chercher /-p ou /--preserve
# Réponse : l'option -p (ou --preserve) préserve les attributs.
# Plus précisément, --preserve=all préserve tous les attributs.

# Question 2 : tri par taille dans ls
man ls
# Chercher /-S
# Réponse : l'option -S trie par taille (décroissante par défaut).
# Pour inverser (croissant) : ls -lS -r ou ls -lSr

# Question 3 : format de /etc/passwd
man 5 passwd
# La page décrit les champs séparés par des deux-points (:) :
# login:password:UID:GID:GECOS:home:shell
```

La clé de l'exercice 3 est de penser à préciser la section : sans
`man 5 passwd`, vous obtenez la documentation de la commande
`passwd` (changement de mot de passe), pas celle du fichier de
configuration.

---

### L'aide rapide avec `--help`

Parfois, vous n'avez pas besoin de lire toute la page de manuel.
Vous voulez juste un rappel rapide des options disponibles.
La plupart des commandes Linux acceptent l'option `--help` (ou `-h`)
qui affiche un résumé concis.

```bash
# Aide rapide de grep
grep --help

# Aide rapide de find
find --help

# Aide rapide de tar
tar --help
```

La sortie de `--help` est plus courte et plus directe qu'une page
`man`. Elle est idéale pour se rappeler une option dont on se souvient
à moitié.

<tip>
Si la sortie de `--help` est longue, combinez avec `less` pour
naviguer :

```bash
grep --help | less
```

Ou filtrez directement ce que vous cherchez :

```bash
# Trouver rapidement l'option pour les expressions régulières
grep --help | grep -i "regex\|expression"
```
</tip>

#### Exemple pratique {id="exemple-pratique-7"}

Comparez la sortie de `man ls` et de `ls --help`. Observez les
différences :

```bash
# Version complète (man)
man ls

# Version condensée (--help)
ls --help
```

`man ls` donne une documentation détaillée avec des exemples et
des explications de chaque option. `ls --help` affiche un tableau
compact de toutes les options, idéal comme aide-mémoire.

---

### `whatis` et `apropos` : chercher une commande

Que faire quand vous ne connaissez pas le nom de la commande dont
vous avez besoin ? Ou quand vous voulez vérifier rapidement à quoi
sert une commande que vous avez rencontrée dans un script ?

#### `whatis` : description en une ligne

`whatis` affiche la description courte d'une commande, telle qu'elle
apparaît dans la section NAME de sa page man.

```bash
# Décrire la commande grep
whatis grep
# grep (1)  - print lines that match patterns

# Décrire plusieurs commandes
whatis ls pwd cd
# ls (1)  - list directory contents
# pwd (1) - print name of current/working directory
# cd (1)  - change the shell working directory
```

C'est l'outil idéal pour vérifier rapidement qu'une commande fait
bien ce que vous pensez, ou pour démystifier une commande rencontrée
dans un script écrit par quelqu'un d'autre.

#### `apropos` : recherche par mot-clé

`apropos` résout un problème différent et très fréquent : vous savez
ce que vous voulez faire, mais pas le nom de la commande pour le
faire. `apropos` cherche dans les descriptions de toutes les pages
de manuel.

```bash
# Trouver les commandes liées à la compression
apropos compress
# gzip (1)      - compress or expand files
# bzip2 (1)     - a block-sorting file compressor
# zip (1)       - package and compress files
# xz (1)        - compress or decompress .xz and .lzma files

# Trouver les commandes de gestion des utilisateurs
apropos "user"

# Trouver les commandes réseau
apropos network
```

<note>
Si `whatis` ou `apropos` retournent "nothing appropriate" ou une
base de données vide, c'est que la base de données des pages man
n'a pas encore été construite. Lancez :

```bash
sudo mandb
```

Cela peut prendre quelques secondes. Sur les systèmes fraîchement
installés ou dans les conteneurs, cette étape est parfois nécessaire.
</note>

#### Exemple pratique {id="exemple-pratique-8"}

```bash
# Scénario : vous voulez renommer des fichiers en masse,
# mais vous ne connaissez pas la commande.
apropos rename
# rename (1) - renames multiple files
# mv (1)     - move (rename) files

# Maintenant que vous avez un candidat, vérifiez :
whatis rename
# rename (1) - renames multiple files

# Et consultez le manuel pour les détails :
man rename
```

---

### `type`, `which` et `whereis` : localiser une commande

Quand vous tapez une commande, d'où vient-elle exactement ? Est-ce
un programme installé sur le disque, un alias que vous avez défini,
une fonction du shell, ou une commande intégrée à Bash ? Ces outils
répondent à cette question.

#### `type` : la vraie nature d'une commande

`type` révèle comment le shell va interpréter une commande donnée.

```bash
# Qu'est-ce que 'ls' ?
type ls
# ls est un alias de « ls --color=auto »
# (sur Ubuntu, ls est aliasé par défaut pour afficher les couleurs)

# Qu'est-ce que 'cd' ?
type cd
# cd est une primitive du shell
# cd est une commande intégrée à Bash, pas un programme externe

# Qu'est-ce que 'grep' ?
type grep
# grep est /usr/bin/grep
# Chemin absolu vers le binaire

# Qu'est-ce qu'une fonction définie dans .bashrc ?
type ma_fonction
# ma_fonction est une fonction
```

`type` est particulièrement utile pour comprendre pourquoi une
commande se comporte différemment selon le contexte, ou pour déboguer
un problème lié à un alias qui masque une commande.

#### `which` : trouver l'emplacement d'un exécutable

`which` cherche dans les répertoires du `PATH` et retourne le chemin
complet de l'exécutable d'une commande.

```bash
# Où est installé Python ?
which python3
# /usr/bin/python3

# Où est Node.js ?
which node
# /usr/local/bin/node  (si installé via nvm)
# ou /usr/bin/node     (si installé via apt)

# Où est git ?
which git
# /usr/bin/git
```

Si `which` ne retourne rien, c'est que la commande n'est pas dans
votre `PATH` — soit elle n'est pas installée, soit son répertoire
n'est pas dans la variable d'environnement `PATH`.

#### `whereis` : localiser binaire, source et documentation

`whereis` est plus complet que `which` : il cherche le binaire, le
code source et les pages de manuel d'une commande.

```bash
# Localiser tous les fichiers associés à grep
whereis grep
# grep: /usr/bin/grep /usr/share/man/man1/grep.1.gz

# Localiser tous les fichiers associés à nginx
whereis nginx
# nginx: /usr/sbin/nginx /etc/nginx /usr/share/man/man8/nginx.8.gz
```

Dans le cadre du CDA, `whereis` est utile pour vérifier qu'un
logiciel est bien installé et localiser ses fichiers de configuration.

#### Exemple pratique {id="exemple-pratique-9"}

```bash
# Scénario courant : déboguer un problème de commande introuvable

# 1. Vérifier si python3 est installé et où
which python3

# 2. Si la commande échoue, chercher toutes les versions de python
whereis python
# python: /usr/bin/python3 /usr/lib/python3 /usr/share/man/...

# 3. Vérifier si 'll' est une commande ou un alias
type ll
# ll est un alias de « ls -alF »

# 4. Trouver la vraie commande derrière un alias
type -a ls
# ls est un alias de « ls --color=auto »
# ls est /usr/bin/ls
# L'option -a montre toutes les occurrences
```

#### Exercice 2

Dans un script partagé par un collègue, vous découvrez les commandes
suivantes. Utilisez `type`, `which` et `whatis` pour identifier la
nature de chacune et ce qu'elle fait :

```bash
awk
sed
tee
nohup
```

Pour chaque commande, notez : sa description courte, son chemin
absolu et si c'est un binaire, un alias ou une commande intégrée.

##### Correction exercice 2 {collapsible="true"}

```bash
# Analyser awk
whatis awk
# awk (1) - pattern scanning and text processing language
type awk
# awk est /usr/bin/awk (binaire externe)
which awk
# /usr/bin/awk

# Analyser sed
whatis sed
# sed (1) - stream editor for filtering and transforming text
type sed
# sed est /usr/bin/sed (binaire externe)
which sed
# /usr/bin/sed

# Analyser tee
whatis tee
# tee (1) - read from standard input and write to standard output
#           and files
type tee
# tee est /usr/bin/tee (binaire externe)

# Analyser nohup
whatis nohup
# nohup (1) - run a command immune to hangups, with output to
#             a non-tty
type nohup
# nohup est /usr/bin/nohup (binaire externe)
```

Résumé :
- **awk** : traitement de texte par colonnes — binaire dans
  `/usr/bin/awk`
- **sed** : éditeur de flux pour transformer du texte — binaire dans
  `/usr/bin/sed`
- **tee** : duplique la sortie vers l'écran ET vers un fichier —
  binaire dans `/usr/bin/tee`
- **nohup** : exécute une commande qui survit à la fermeture du
  terminal — binaire dans `/usr/bin/nohup`

Ces quatre commandes seront étudiées en détail dans les modules
suivants. Vous venez de les découvrir vous-même grâce aux outils
d'aide.

---

### `tldr` : la documentation simplifiée

Les pages `man` sont exhaustives, mais parfois intimidantes. `tldr`
(Too Long; Didn't Read) propose des pages de manuel alternatives,
rédigées par la communauté, qui vont à l'essentiel : exemples
pratiques, cas d'usage courants, syntaxe simplifiée.

`tldr` n'est pas installé par défaut. Il s'installe facilement :

```bash
# Sur Ubuntu/Debian
sudo apt install tldr

# Mettre à jour la base de données des pages
tldr --update
```

Utilisation :

```bash
# Page tldr de tar
tldr tar

# Page tldr de git
tldr git

# Page tldr de docker
tldr docker
```

Exemple de sortie pour `tldr tar` :

```
tar
Archiving utility.
Often combined with a compression method, such as gzip or bzip2.
More information: https://www.gnu.org/software/tar.

- [c]reate an archive and write it to a [f]ile:
  tar cf target.tar file1 file2 file3

- [c]reate a g[z]ipped archive and write it to a [f]ile:
  tar czf target.tar.gz file1 file2 file3

- E[x]tract a (compressed) archive [f]ile into the current directory:
  tar xf source.tar[.gz|.bz2|.xz]
```

<tip>
Utilisez `man` pour comprendre en profondeur une commande, et `tldr`
pour un rappel rapide lors du travail quotidien. Ces deux outils
sont complémentaires.
</tip>

---

## Exercice final

Vous prenez en charge la maintenance d'un serveur Linux que vous
ne connaissez pas. Vous découvrez dans un script de déploiement
les commandes suivantes, dont vous ignorez la signification :

```bash
rsync -avz --delete /var/app/ deploy@prod:/var/app/
chmod 755 /var/app/public
chown -R www-data:www-data /var/app/
systemctl restart nginx
journalctl -u nginx -n 50
```

Sans exécuter ces commandes, utilisez uniquement les outils d'aide
(`man`, `whatis`, `tldr`, `apropos`) pour :

1. Identifier le rôle de chaque commande en une phrase
2. Expliquer les options utilisées pour `rsync`
3. Identifier quel utilisateur et groupe sont définis par `chown`
   dans ce contexte (indice : `whatis www-data` ne fonctionnera pas —
   réfléchissez à où chercher)
4. Expliquer ce que fait `journalctl -u nginx -n 50`

### Correction exercice final {collapsible="true"}

**1. Rôle de chaque commande**

```bash
whatis rsync
# rsync (1) - a fast, versatile, remote (and local) file-copying tool

whatis chmod
# chmod (1) - change file mode bits

whatis chown
# chown (1) - change file owner and group

whatis systemctl
# systemctl (1) - Control the systemd system and service manager

whatis journalctl
# journalctl (1) - Query the systemd journal
```

**2. Options de `rsync`**

```bash
man rsync
# Rechercher -a, -v, -z, --delete
```

- `-a` (archive) : préserve les permissions, horodatages, liens
  symboliques, propriétaires — équivalent à `-rlptgoD`
- `-v` (verbose) : affiche les fichiers transférés
- `-z` : compresse les données pendant le transfert
- `--delete` : supprime sur la destination les fichiers qui
  n'existent plus sur la source

La commande synchronise `/var/app/` local vers `/var/app/` sur
le serveur `prod` via SSH, avec compression, en gardant les
deux répertoires strictement identiques.

**3. L'utilisateur `www-data`**

`www-data` n'est pas une commande mais un utilisateur système.
Pour l'identifier :

```bash
# Chercher www-data dans le fichier des utilisateurs
grep www-data /etc/passwd
# www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin

# Ou chercher dans la documentation de nginx/apache
apropos www-data
man 5 passwd   # pour comprendre le format du fichier
```

`www-data` est l'utilisateur sous lequel tournent les serveurs web
Nginx et Apache sur Debian/Ubuntu. Il n'a pas de shell de connexion
(`nologin`), ce qui est une bonne pratique de sécurité. La commande
`chown -R www-data:www-data /var/app/` rend le serveur web
propriétaire des fichiers de l'application.

**4. `journalctl -u nginx -n 50`**

```bash
man journalctl
# Chercher -u et -n
```

- `-u nginx` : filtrer les logs du service `nginx` uniquement
- `-n 50` : afficher les 50 dernières lignes de logs

La commande affiche les 50 dernières entrées du journal système
pour le service Nginx. C'est la commande de diagnostic de base pour
comprendre pourquoi Nginx ne démarre pas ou génère des erreurs.

---

## Conclusion de la partie

Vous disposez maintenant d'un arsenal complet pour trouver de l'aide
en autonomie : `man` pour la documentation exhaustive, `--help` pour
un rappel rapide, `whatis` pour identifier une commande inconnue,
`apropos` pour trouver la commande adaptée à un besoin, `type` et
`which` pour comprendre la nature d'une commande, et `tldr` pour
des exemples pratiques immédiats.

Ces outils sont votre filet de sécurité permanent. Aucun développeur
ne connaît toutes les options de toutes les commandes par cœur. Ce
qui distingue un professionnel, c'est sa capacité à trouver
rapidement ce dont il a besoin, à lire la documentation efficacement,
et à apprendre sur le tas.

À chaque nouvelle commande que vous rencontrerez dans ce cours,
prenez l'habitude de consulter sa page `man` ou son `tldr`. C'est
ainsi que vous construirez, progressivement et solidement, votre
culture de la ligne de commande Linux.
