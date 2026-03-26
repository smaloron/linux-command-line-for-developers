# L'arborescence Linux et les chemins

## Introduction

Avant de savoir se déplacer quelque part, il faut comprendre la
carte du territoire. Cette partie vous donne les deux outils de
base pour vous orienter dans Linux : la connaissance de l'arborescence
standard du système, et la maîtrise de la notion de chemin.

Ces deux compétences sont indissociables. Connaître l'arborescence
Linux, c'est savoir où chercher ; comprendre les chemins, c'est
savoir comment y aller. Ensemble, elles vous rendent autonome sur
n'importe quel serveur Linux que vous rencontrerez, que ce soit un
serveur de production Ubuntu, un conteneur Alpine minimaliste ou
une instance cloud fraîchement provisionnée.

Pensez à ce couple comme aux coordonnées GPS et au plan de ville :
le plan vous dit ce qui existe et où, les coordonnées vous indiquent
comment y accéder avec précision. Aucun des deux n'est utile sans
l'autre.

### L'arborescence Linux : le Filesystem Hierarchy Standard

Avez-vous déjà cherché un fichier de configuration sur un serveur
Linux inconnu et trouvé du premier coup, parce que vous saviez que
les configurations sont dans `/etc` ? C'est la puissance du FHS.

Sous Windows, chaque application installe ses fichiers un peu partout :
`C:\Program Files`, `C:\Users\machin\AppData`, `C:\ProgramData`. Il
n'y a pas de règle universelle, et retrouver un fichier de
configuration peut demander une véritable enquête.

Linux suit une norme internationale, le **Filesystem Hierarchy
Standard** (FHS), qui définit le rôle et le contenu de chaque
répertoire. Depuis les années 1990, toutes les distributions Linux
respectent cette norme, avec quelques variantes mineures. Cela
signifie qu'un développeur qui connaît le FHS se retrouve chez lui
sur n'importe quelle installation Linux.

L'arborescence Linux est un arbre inversé : la racine est en haut,
notée `/` (appelée "slash" ou "racine"), et tous les autres
répertoires en descendent.

```mermaid
graph TD
    R["/"]
    R --> home["/home"]
    R --> etc["/etc"]
    R --> var["/var"]
    R --> usr["/usr"]
    R --> tmp["/tmp"]
    R --> opt["/opt"]
    R --> dev["/dev"]
    R --> bin["/bin"]
    R --> root["/root"]

    home --> alice["/home/alice"]
    home --> bob["/home/bob"]
    var --> log["/var/log"]
    var --> www["/var/www"]
    usr --> usrbin["/usr/bin"]
    usr --> usrlib["/usr/lib"]
```

#### Les répertoires essentiels

Voici les répertoires que vous croiserez au quotidien en tant que
CDA, avec leur rôle précis :

**`/` — La racine**
Point de départ de toute l'arborescence. Tout part de là. Il n'y a
qu'une seule racine, contrairement à Windows qui peut avoir
`C:\`, `D:\`, etc.

**`/home` — Les répertoires personnels des utilisateurs**
Chaque utilisateur du système dispose d'un répertoire dans `/home`.
L'utilisateur `alice` aura `/home/alice`, accessible via le raccourci
`~` dans son shell. C'est là que se trouvent ses fichiers personnels,
ses configurations (fichiers cachés comme `.bashrc`, `.ssh`) et ses
projets.

**`/root` — Le répertoire de l'administrateur**
L'utilisateur `root` (administrateur) a son propre répertoire
personnel en dehors de `/home`. Cette séparation est intentionnelle
pour des raisons de sécurité et de disponibilité en cas de problème
avec `/home`.

**`/etc` — Les fichiers de configuration**
Tous les fichiers de configuration du système et des applications
installées se trouvent ici. C'est l'un des répertoires les plus
importants pour un développeur : vous y trouverez la configuration
de Nginx (`/etc/nginx/`), de SSH (`/etc/ssh/`), des utilisateurs
(`/etc/passwd`) ou de systemd (`/etc/systemd/`).

```bash
# Exemples de fichiers de configuration courants
/etc/nginx/nginx.conf       # configuration principale de Nginx
/etc/ssh/sshd_config        # configuration du serveur SSH
/etc/hosts                  # résolution de noms locale
/etc/crontab                # tâches planifiées système
/etc/environment            # variables d'environnement globales
```

**`/var` — Les données variables**
`var` est l'abréviation de "variable". Ce répertoire contient les
données qui changent au fil du temps : logs, bases de données, caches,
files de messages. C'est là que vous irez chercher les logs de vos
applications.

```bash
/var/log/nginx/access.log   # logs d'accès Nginx
/var/log/syslog             # log système global
/var/www/html               # fichiers web servis par Nginx/Apache
/var/lib/mysql              # données MySQL
/var/lib/postgresql         # données PostgreSQL
```

**`/tmp` — Les fichiers temporaires**
Répertoire pour les fichiers temporaires créés par les applications
et les utilisateurs. Son contenu est généralement vidé au démarrage
du système. N'y stockez jamais de données importantes.

**`/usr` — Les programmes utilisateur**
`usr` signifiait historiquement "Unix System Resources". C'est là
que sont installés la majorité des programmes. Il contient
lui-même plusieurs sous-répertoires :

- `/usr/bin` : les binaires des programmes installés (`grep`, `git`,
  `python3`, etc.)
- `/usr/lib` : les bibliothèques partagées
- `/usr/local` : logiciels installés manuellement (hors gestionnaire
  de paquets)
- `/usr/share` : données partagées (documentation, icônes, etc.)

**`/bin` et `/sbin` — Les binaires essentiels du système**
Contiennent les commandes indispensables au démarrage et à la
maintenance du système (`ls`, `cp`, `bash`, `mount`). Sur les
systèmes modernes (Ubuntu 20.04+), `/bin` est souvent un lien
symbolique vers `/usr/bin`.

**`/opt` — Les logiciels tiers**
Répertoire conventionnel pour les logiciels installés manuellement,
hors du gestionnaire de paquets. Vous y trouverez souvent des
logiciels d'entreprise propriétaires ou des versions spécifiques
d'outils installés manuellement.

**`/dev` — Les fichiers de périphériques**
Sous Linux, tout est fichier, y compris les périphériques matériels.
`/dev/sda` représente le premier disque dur, `/dev/null` est le
"trou noir" (toute donnée écrite y est ignorée), `/dev/random`
génère des données aléatoires.

**`/proc` et `/sys` — Les systèmes de fichiers virtuels**
Ces répertoires n'existent pas sur le disque : ils sont générés par
le noyau en mémoire et exposent des informations sur les processus
en cours et le matériel. `/proc/cpuinfo` donne les infos processeur,
`/proc/meminfo` l'état de la mémoire.

**`/mnt` et `/media` — Les points de montage**
Répertoires pour monter des systèmes de fichiers externes : clés USB,
disques durs supplémentaires, partages réseau. Sous Ubuntu, les
périphériques amovibles sont souvent montés automatiquement dans
`/media/utilisateur/`.

<tip>
**Mémo professionnel** : Quand vous cherchez un fichier de
configuration → `/etc`. Quand vous cherchez des logs → `/var/log`.
Quand vous cherchez un programme → `/usr/bin`. Ces trois réflexes
couvrent 80 % des situations du quotidien.
</tip>

#### Exemple pratique {id="exemple-pratique-10"}

Explorons quelques répertoires clés pour comprendre leur contenu :

```bash
# Lister le contenu de la racine
ls /

# Voir les fichiers de configuration disponibles
ls /etc | head -20

# Explorer les logs système
ls /var/log

# Voir où sont installés les binaires courants
ls /usr/bin | grep -E "^(git|python|node|npm)"

# Inspecter les infos processeur via /proc
cat /proc/cpuinfo | grep "model name" | head -1

# Vérifier l'espace mémoire disponible via /proc
cat /proc/meminfo | grep MemAvailable
```

#### Exercice 1

Sans utiliser de moteur de recherche, et en vous basant uniquement
sur votre connaissance du FHS, indiquez dans quel répertoire vous
iriez chercher les éléments suivants. Justifiez chaque réponse.

1. Le fichier de configuration de PostgreSQL
2. Les logs d'erreurs de votre application Node.js (gérée par
   systemd)
3. L'exécutable de la commande `git`
4. Les fichiers d'un site web servi par Nginx
5. La clé privée SSH de l'utilisateur `deploy`

##### Correction exercice 1 {collapsible="true"}

**1. Configuration de PostgreSQL**

```
/etc/postgresql/
```

Tous les fichiers de configuration sont dans `/etc`. PostgreSQL y
crée un sous-répertoire à son nom. Le fichier principal est
typiquement `/etc/postgresql/14/main/postgresql.conf` (le numéro
de version peut varier).

**2. Logs d'une application Node.js gérée par systemd**

```
/var/log/
# Et plus spécifiquement, via journalctl :
journalctl -u nom-du-service
```

Les logs variables sont dans `/var/log`. Cependant, avec systemd,
les logs sont aussi centralisés dans le journal systemd, accessible
via `journalctl`. Le répertoire physique du journal est
`/var/log/journal/`.

**3. L'exécutable de `git`**

```
/usr/bin/git
```

Les programmes installés via le gestionnaire de paquets (`apt`)
atterrissent dans `/usr/bin`. Vérifiable avec `which git`.

**4. Les fichiers d'un site web servi par Nginx**

```
/var/www/
```

Par convention, les fichiers web sont dans `/var/www/`. Un site
typique sera dans `/var/www/html/` (racine par défaut) ou dans
un sous-répertoire dédié comme `/var/www/mon-site/`.

**5. La clé privée SSH de l'utilisateur `deploy`**

```
/home/deploy/.ssh/id_ed25519
# ou
/home/deploy/.ssh/id_rsa
```

Les fichiers SSH sont dans le répertoire personnel de l'utilisateur,
dans le sous-répertoire caché `.ssh/`. Les fichiers cachés (dont le
nom commence par `.`) ne sont pas affichés par `ls` sans l'option
`-a`.

---

### Chemins absolus et relatifs

Avez-vous déjà eu un problème de script qui fonctionnait sur votre
machine mais pas sur le serveur, parce que le chemin vers un fichier
ne correspondait pas ? Ce type de bug est souvent causé par une
confusion entre chemins absolus et relatifs.

La notion de chemin est la façon dont Linux identifie l'emplacement
d'un fichier ou d'un répertoire dans l'arborescence. Il en existe
deux types, fondamentalement différents dans leur logique.

#### Le chemin absolu

Un **chemin absolu** commence toujours par `/` (la racine) et décrit
l'emplacement complet d'un fichier depuis la racine du système.
Il est identique quel que soit le répertoire dans lequel vous vous
trouvez lorsque vous l'utilisez. C'est une adresse complète, comme
un numéro de rue avec ville et code postal.

```bash
/home/alice/projets/webapp/src/index.js
/etc/nginx/sites-available/default
/var/log/syslog
/usr/bin/git
```

Un chemin absolu est toujours valide, peu importe où vous vous
trouvez dans l'arborescence. Si vous tapez
`cat /etc/nginx/nginx.conf`, cette commande fonctionnera que vous
soyez dans `/home/alice`, `/tmp` ou `/var/log`.

#### Le chemin relatif

Un **chemin relatif** décrit un emplacement par rapport au répertoire
courant. Il ne commence jamais par `/`. C'est une direction à partir
de votre position actuelle, comme "prenez la deuxième rue à gauche".

```bash
# Si vous êtes dans /home/alice/projets :
webapp/src/index.js       # accès à un sous-répertoire
../autres-projets/        # remonter d'un niveau, puis descendre
./README.md               # fichier dans le répertoire courant
```

Les caractères spéciaux de navigation relative :

| Symbole | Signification |
|---------|---------------|
| `.` | Le répertoire courant |
| `..` | Le répertoire parent (un niveau au-dessus) |
| `~` | Le répertoire personnel de l'utilisateur courant |
| `~alice` | Le répertoire personnel de l'utilisateur `alice` |

```bash
# Exemples avec les symboles spéciaux
cd ..           # remonter d'un niveau
cd ../..        # remonter de deux niveaux
cd ~/projets    # aller dans projets depuis n'importe où
cp ./config.json ../backup/   # copier vers le répertoire parent
```

#### Quand utiliser l'un ou l'autre ?

Le choix entre absolu et relatif n'est pas arbitraire. Il y a des
règles professionnelles :

**Utilisez les chemins absolus** dans les scripts d'automatisation,
les fichiers de configuration de services, et les cron jobs. Un
script qui tourne automatiquement peut être exécuté depuis n'importe
quel répertoire : sans chemin absolu, il peut échouer silencieusement.

```bash
#!/bin/bash
# Bon : chemin absolu dans un script de backup
cp /var/www/app/config.json /var/backups/config-$(date +%Y%m%d).json

# Risqué : chemin relatif dans un script (dépend du répertoire
# d'où le script est lancé)
cp config.json ../backups/config-$(date +%Y%m%d).json
```

**Utilisez les chemins relatifs** pour les opérations interactives
dans le terminal quand vous travaillez dans un répertoire donné,
ou dans les fichiers de code pour référencer des ressources internes
à un projet (imports, chemins de fichiers de configuration).

```bash
# Interactif : relatif est plus rapide à taper
cd src
cat ../package.json
```

```mermaid
graph TD
    Q["Quel type de chemin utiliser ?"]
    Q -->|"Script automatisé,<br>cron, systemd"| ABS["Chemin absolu<br>/home/user/script.sh"]
    Q -->|"Usage interactif,<br>imports dans le code"| REL["Chemin relatif<br>../src/index.js"]
```

#### Exemple pratique {id="exemple-pratique-11"}

Exercez-vous à traduire des chemins d'un type à l'autre. Si
l'utilisateur courant est `alice` et que le répertoire courant
est `/home/alice/projets/webapp` :

```bash
# Chemin absolu → chemin relatif équivalent

# 1. /home/alice/projets/webapp/src/index.js
./src/index.js          # ou simplement src/index.js

# 2. /home/alice/projets/autres/config.json
../autres/config.json

# 3. /home/alice/.bashrc
~/.bashrc               # avec le raccourci tilde
# ou
../../.bashrc           # en relatif pur (deux niveaux au-dessus)

# 4. /etc/nginx/nginx.conf
# Pas de chemin relatif pratique depuis ce répertoire :
# utiliser le chemin absolu est le bon choix ici.
/etc/nginx/nginx.conf
```

#### Exercice 2

Vous travaillez dans le répertoire `/home/deploy/app`. Pour chacune
des commandes suivantes, indiquez si le chemin utilisé est absolu
ou relatif, et expliquez ce qu'il désigne concrètement (chemin
complet dans l'arborescence).

```bash
cp ./config/database.yml /etc/app/database.yml
ls ../scripts/
cat ~/.ssh/authorized_keys
nano ../../var/log/app/error.log
cd /var/www/html
```

##### Correction exercice 2 {collapsible="true"}

**`./config/database.yml`** — chemin **relatif**

Désigne : `/home/deploy/app/config/database.yml`

Le `.` représente le répertoire courant (`/home/deploy/app`). La
commande copie ce fichier vers `/etc/app/database.yml` (chemin
absolu, destination).

---

**`../scripts/`** — chemin **relatif**

Désigne : `/home/deploy/scripts/`

`..` remonte d'un niveau depuis `/home/deploy/app` vers
`/home/deploy`, puis descend dans `scripts/`.

---

**`~/.ssh/authorized_keys`** — chemin **relatif** (avec `~`)

Désigne : `/home/deploy/.ssh/authorized_keys`

`~` est un raccourci vers le répertoire personnel de l'utilisateur
courant (`deploy`). C'est techniquement un chemin relatif à
l'utilisateur, bien qu'il soit non ambigu quel que soit le
répertoire courant.

---

**`../../var/log/app/error.log`** — chemin **relatif**, mais
**incorrect dans ce contexte**

Ce chemin remonterait de deux niveaux depuis `/home/deploy/app`
vers `/home`, puis tenterait d'aller dans `/home/var/log/app/error.log`.
Ce chemin n'existe probablement pas. Le fichier voulu est
probablement `/var/log/app/error.log` (chemin absolu). C'est une
erreur typique : confondre `../../var/...` (relatif) avec
`/var/...` (absolu).

---

**`/var/www/html`** — chemin **absolu**

Désigne exactement `/var/www/html`. Cette commande change le
répertoire courant vers cet emplacement, indépendamment de là
où l'on se trouvait.

---

## Exercice final

Vous venez d'être recruté pour maintenir un serveur de production
Ubuntu. Votre responsable vous demande de produire une carte mentale
du serveur en répondant à ces questions, en utilisant uniquement
la ligne de commande.

Pour chaque question, indiquez le chemin que vous irez inspecter
et la commande que vous utiliserez :

1. Où sont stockés les fichiers de l'application web actuellement
   servie par Nginx ?
2. Quel est le contenu du fichier de configuration principal de
   Nginx ?
3. Depuis combien de temps le serveur fonctionne-t-il et quel
   utilisateur est actuellement connecté ?
4. Y a-t-il des erreurs récentes dans les logs système ?
5. Quel est le shell par défaut de l'utilisateur `deploy` ?

### Correction exercice final {collapsible="true"}

**1. Fichiers de l'application web Nginx**

```bash
# Les sites configurés dans Nginx
ls /etc/nginx/sites-enabled/
cat /etc/nginx/sites-enabled/default
# La directive root indique le répertoire des fichiers web

# Répertoire web par défaut
ls /var/www/html/
ls /var/www/          # pour voir tous les sites
```

La configuration Nginx (`/etc/nginx/sites-enabled/`) indique via
la directive `root` où se trouvent les fichiers servis. Par défaut :
`/var/www/html/`.

**2. Configuration principale de Nginx**

```bash
# Lire le fichier de configuration principal
cat /etc/nginx/nginx.conf

# Pour un affichage paginé (fichier souvent long)
less /etc/nginx/nginx.conf
```

Le fichier principal est toujours `/etc/nginx/nginx.conf`. Il
inclut souvent les configurations des sites via des directives
`include /etc/nginx/sites-enabled/*`.

**3. Uptime et utilisateur connecté**

```bash
# Uptime (temps de fonctionnement du serveur)
uptime

# Utilisateurs connectés
who
# ou plus détaillé :
w
```

`uptime` affiche le temps écoulé depuis le dernier démarrage,
la charge moyenne sur 1, 5 et 15 minutes. `who` liste les
sessions ouvertes avec l'heure de connexion.

**4. Erreurs récentes dans les logs système**

```bash
# Logs système général
tail -n 50 /var/log/syslog

# Uniquement les erreurs
grep -i "error\|fail\|critical" /var/log/syslog | tail -20

# Via journalctl (si systemd)
journalctl -p err --since "1 hour ago"
```

`/var/log/syslog` est le log système principal sur Ubuntu. La
combinaison de `grep` et `tail` permet de filtrer les erreurs
récentes sans lire tout le fichier.

**5. Shell par défaut de l'utilisateur `deploy`**

```bash
# Lire le fichier des utilisateurs
grep "^deploy" /etc/passwd

# Ou plus élégamment avec cut
grep "^deploy" /etc/passwd | cut -d: -f7
```

Le fichier `/etc/passwd` contient une ligne par utilisateur avec
7 champs séparés par `:`. Le 7e champ est le shell par défaut.
Exemple de sortie : `/bin/bash`.

---

## Conclusion de la partie

Vous disposez maintenant des deux éléments fondamentaux pour vous
orienter dans Linux : la carte (l'arborescence FHS) et la boussole
(la distinction chemin absolu vs relatif).

Le FHS n'est pas une contrainte arbitraire. C'est une convention
qui rend l'ensemble des systèmes Linux prévisibles et cohérents.
Internalisez les répertoires clés — `/etc`, `/var`, `/usr`, `/home`,
`/tmp` — et vous vous sentirez chez vous sur n'importe quel serveur.

La distinction absolu/relatif, quant à elle, vous évitera des bugs
insidieux dans vos scripts et vos fichiers de configuration. La
règle est simple : en automatisation, privilégiez les chemins
absolus. En interactif, les relatifs vous feront gagner du temps.

Dans la prochaine partie, vous mettez tout cela en pratique avec
les commandes de navigation : `pwd`, `cd`, `ls` et `tree`.
