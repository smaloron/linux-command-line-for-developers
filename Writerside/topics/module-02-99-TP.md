# TP : Exploration et cartographie d'un serveur Linux

## Introduction

### Contexte du TP

Vous intégrez aujourd'hui l'équipe infrastructure d'une agence web
qui développe et héberge des applications pour ses clients. L'agence
utilise des serveurs Ubuntu et vous êtes la nouvelle recrue chargée
de la maintenance et du déploiement.

Votre responsable vous confie une première mission : **explorer et
documenter un serveur de production** qui héberge plusieurs sites
web. L'objectif est de produire une cartographie du serveur pour
l'équipe, afin que chacun sache exactement où trouver les fichiers
de configuration, les logs et les applications déployées.

Ce serveur n'a pas de documentation à jour. Vous devez tout découvrir
par vous-même, uniquement avec les commandes Linux vues dans ce
module.

Vous disposez d'un accès SSH à ce serveur (ou d'un terminal Linux
local pour simuler l'exercice). Toutes les informations dont vous
avez besoin se trouvent dans le système de fichiers — il suffit de
savoir où chercher.

### Objectifs du TP

- Appliquer les connaissances du FHS pour localiser des fichiers
  sans aide extérieure
- Maîtriser la navigation avec `pwd`, `cd`, `ls` et `tree` dans
  un contexte professionnel réaliste
- Distinguer et utiliser correctement les chemins absolus et relatifs
- Produire une exploration méthodique et documentée d'un système

### Durée estimée

60 à 90 minutes

### Prérequis techniques

- Accès à un terminal Linux (Ubuntu 20.04+ ou 22.04 recommandé)
- Installation alternative : WSL 2 sous Windows, ou un conteneur
  Docker Ubuntu
- La commande `tree` doit être installée :
  `sudo apt install tree`
- Aucun accès root nécessaire pour la majorité des étapes

---

## Étape 1 : Prise en main du serveur

### 1.1 Première orientation

Dès votre connexion au serveur, votre première action est de vous
repérer. Vous ne connaissez rien de ce système. Commencez par
répondre aux questions suivantes en utilisant uniquement des commandes
Linux.

Exécutez les commandes suivantes et notez les résultats :

```bash
# Qui suis-je sur ce serveur ?
whoami

# Dans quel répertoire suis-je au démarrage ?
pwd

# Quelles informations identifient ce serveur ?
uname -a

# Quelle distribution Linux est installée ?
cat /etc/os-release
```

Notez les valeurs de `PRETTY_NAME` et `VERSION_ID` dans votre
compte-rendu.

### 1.2 Explorer le répertoire personnel

Votre répertoire personnel est votre espace de travail sur ce
serveur. Explorez-le en détail.

```bash
# Aller dans le répertoire personnel
cd ~

# Vérifier où vous êtes
pwd

# Lister le contenu, y compris les fichiers cachés, avec les détails
ls -lah

# Afficher la structure sur 2 niveaux avec tree
tree -a -L 2 ~
```

Notez les fichiers cachés présents (`.bashrc`, `.profile`, `.ssh`,
etc.) et leur rôle dans votre compte-rendu.

### 1.3 Explorer le premier niveau de l'arborescence

Affichez et mémorisez les répertoires présents à la racine du
système.

```bash
# Lister la racine avec les détails
ls -lh /

# Visualiser l'arborescence de premier niveau
tree -L 1 -d /
```

Identifiez les répertoires correspondant aux catégories suivantes
et notez leur chemin exact : configuration, logs applicatifs,
répertoires des utilisateurs, programmes installés, fichiers
temporaires.

---

## Étape 2 : Exploration de la configuration système

### 2.1 La configuration réseau et système

Les fichiers de configuration les plus importants se trouvent dans
`/etc`. Explorez ce répertoire méthodiquement.

```bash
# Aller dans /etc
cd /etc

# Vérifier votre position
pwd

# Lister le contenu avec détails et tailles lisibles
ls -lh

# Afficher l'arborescence sur 2 niveaux (répertoires uniquement)
tree -d -L 2 /etc
```

Recherchez et notez la localisation des fichiers suivants :

- Le fichier de résolution de noms locaux (`hosts`)
- Le fichier listant les utilisateurs du système (`passwd`)
- Le fichier de variables d'environnement globales (`environment`)

Pour chaque fichier trouvé, affichez son contenu avec `cat` :

```bash
cat /etc/hosts
cat /etc/environment
```

### 2.2 Exploration de la configuration Nginx

Si Nginx est installé sur votre système, explorez sa configuration.
Sinon, cette étape peut être simulée en explorant `/etc/ssh` qui
suit une organisation similaire.

```bash
# Aller dans le répertoire de configuration Nginx
cd /etc/nginx

# Afficher l'arborescence complète
tree /etc/nginx

# Lister les sites activés
ls -la sites-enabled/

# Lister les sites disponibles
ls -la sites-available/
```

Notez les éléments suivants dans votre compte-rendu :
- Combien de sites sont disponibles ?
- Combien sont activés ?
- Quel est le fichier de configuration principal ?

Pour aller plus loin, lisez les 20 premières lignes du fichier de
configuration principal :

```bash
# Afficher les premières lignes de la configuration
head -n 20 /etc/nginx/nginx.conf
```

### 2.3 Navigation entre la configuration et les logs

Depuis `/etc/nginx`, naviguez vers les logs correspondants sans
retourner par le répertoire personnel. Utilisez un chemin absolu.

```bash
# Depuis /etc/nginx, aller dans les logs
cd /var/log/nginx

# Vérifier votre position
pwd

# Lister les logs avec les détails et trier par date
ls -lt

# Lister les logs avec les tailles lisibles
ls -lh
```

Notez les types de fichiers de log présents (access.log, error.log)
et leur taille respective.

Revenez ensuite instantanément dans `/etc/nginx` en une seule
commande.

---

## Étape 3 : Exploration des logs système

### 3.1 Vue d'ensemble des logs

Les logs sont votre outil de diagnostic principal en production.
Apprenez à les localiser et à les parcourir rapidement.

```bash
# Aller dans le répertoire des logs
cd /var/log

# Lister les logs avec détails et tailles lisibles
ls -lh

# Trouver les 10 fichiers de log les plus récents
ls -lt | head -11

# Trouver les 5 fichiers de log les plus volumineux
ls -lhS | head -6

# Afficher l'arborescence des logs
tree -h /var/log
```

Identifiez et notez :
- Le log système principal (syslog ou messages selon la distribution)
- Les logs d'authentification (auth.log)
- La taille du log le plus volumineux

### 3.2 Lire des logs de façon ciblée

Sans ouvrir de fichier en entier, récupérez des informations précises :

```bash
# Afficher les 20 dernières lignes du log système
tail -n 20 /var/log/syslog
# (ou /var/log/messages sur CentOS/RHEL)

# Afficher les 5 premières lignes du fichier d'authentification
head -n 5 /var/log/auth.log
```

<note>
Il est possible que vous n'ayez pas les permissions pour lire certains
fichiers de log sans `sudo`. C'est normal : les logs d'authentification
sont restreints pour des raisons de sécurité. Notez simplement les
messages d'erreur de permission dans votre compte-rendu.
</note>

### 3.3 Explorer les logs d'application

Si un répertoire applicatif existe dans `/var/log`, explorez-le :

```bash
# Lister les sous-répertoires de /var/log
ls -d /var/log/*/

# Explorer le répertoire d'un service spécifique
# (choisir parmi les résultats précédents)
ls -lh /var/log/nginx/
# ou
ls -lh /var/log/apt/
```

---

## Étape 4 : Cartographie d'une application web

### 4.1 Explorer le répertoire web

L'application web de l'agence est déployée quelque part dans le
système. Par convention, les fichiers web se trouvent dans `/var/www`.

```bash
# Aller dans le répertoire web
cd /var/www

# Afficher l'arborescence complète avec les tailles
tree -h /var/www

# Lister le contenu avec détails
ls -lah
```

Si `/var/www` n'existe pas sur votre système, créez-le pour la suite
de l'exercice :

```bash
# Créer la structure pour simuler un serveur web
mkdir -p /tmp/simulation-serveur/var/www/html
mkdir -p /tmp/simulation-serveur/var/www/app-client1
mkdir -p /tmp/simulation-serveur/var/www/app-client2

# Poursuivre l'exercice dans ce répertoire
cd /tmp/simulation-serveur
tree .
```

### 4.2 Naviguer dans la structure de l'application

Depuis `/var/www` (ou votre répertoire de simulation), réalisez les
déplacements suivants en utilisant exclusivement des chemins relatifs
et les raccourcis de `cd` :

```bash
# Situation de départ : vous êtes dans /var/www

# 1. Aller dans le sous-répertoire html
cd html

# 2. Vérifier votre position
pwd

# 3. Remonter d'un niveau
cd ..

# 4. Aller dans le premier sous-répertoire d'application trouvé
#    (remplacer nom-appli par le nom réel)
cd nom-appli

# 5. Revenir dans /var/www en une commande
cd -
# ou
cd ..
```

### 4.3 Comparaison chemins absolus vs relatifs

Depuis `/var/www`, effectuez la même opération (aller dans le log
système) avec les deux types de chemin, et comparez :

```bash
# Avec un chemin relatif : trop de .. nécessaires, peu lisible
cd ../../var/log    # depuis /var/www, ceci ne fonctionne pas correctement
# /var/www → .. → /var → .. → / → var/log ?
# Non : /var/../var/log = /var/log... mais écrire ../../var/log
# depuis /var/www donne /log (incorrect)

# Avec un chemin absolu : clair et non ambigu
cd /var/log

# Conclusion : pour naviguer entre branches différentes de l'arbre,
# le chemin absolu est toujours préférable.
```

Notez dans votre compte-rendu pourquoi les chemins relatifs sont
peu adaptés pour naviguer entre `/var/www` et `/var/log`, et quelle
règle professionnelle vous en déduisez.

---

## Étape 5 : Synthèse et rapport d'exploration

### 5.1 Produire la cartographie du serveur

En utilisant `tree` et `ls`, produisez une vue d'ensemble du
serveur. Exécutez les commandes suivantes et conservez leurs
sorties :

```bash
# Structure de premier niveau du système
tree -L 1 -d /

# Fichiers de configuration principaux
ls -lh /etc | grep -v "^d"

# Répertoires de configuration (uniquement les dossiers)
ls -d /etc/*/

# Vue d'ensemble des logs
ls -lhS /var/log | head -15

# Structure de configuration Nginx (si disponible)
tree -L 2 /etc/nginx 2>/dev/null || echo "Nginx non installé"

# Structure web
tree -h -L 2 /var/www 2>/dev/null || echo "/var/www non disponible"
```

### 5.2 Vérification des connaissances acquises

Répondez à ces questions en utilisant uniquement des commandes Linux,
sans aide extérieure :

```bash
# Question 1 : Quel est le shell par défaut de l'utilisateur root ?
grep "^root" /etc/passwd | cut -d: -f7

# Question 2 : Combien d'utilisateurs ont un répertoire dans /home ?
ls /home | wc -l

# Question 3 : Quel est le fichier le plus volumineux dans /var/log ?
ls -lhS /var/log | grep "^-" | head -1

# Question 4 : Depuis /tmp, atteignez /etc en chemin relatif.
#              Est-ce pratique ? Pourquoi ?
cd /tmp
cd ../../etc    # Incorrect : ../../ depuis /tmp = /
                # /tmp est à un niveau de la racine
cd ../etc       # Correct : .. depuis /tmp = /, puis etc
```

---

## Correction du TP {collapsible="true"}

### Étape 1 — Correction

**1.1 Prise en main**

```bash
whoami          # Affiche le nom d'utilisateur (ex: alice, deploy)
pwd             # Affiche /home/alice ou similaire
uname -a        # Ex: Linux hostname 5.15.0-91-generic #101-Ubuntu...
cat /etc/os-release
# PRETTY_NAME="Ubuntu 22.04.3 LTS"
# VERSION_ID="22.04"
```

**1.2 Fichiers cachés du répertoire personnel**

Les fichiers importants typiquement présents :
- `.bashrc` : configuration interactive de Bash (alias, fonctions,
  variables)
- `.bash_history` : historique des commandes
- `.profile` : configuration chargée au login
- `.ssh/` : répertoire des clés et de la configuration SSH

**1.3 Arborescence de premier niveau**

| Catégorie | Répertoire |
|-----------|------------|
| Configuration | `/etc` |
| Logs applicatifs | `/var/log` |
| Répertoires utilisateurs | `/home` |
| Programmes installés | `/usr/bin` |
| Fichiers temporaires | `/tmp` |

---

### Étape 2 — Correction

**2.1 Localisation des fichiers clés**

```bash
# Résolution de noms locaux
/etc/hosts

# Liste des utilisateurs
/etc/passwd

# Variables d'environnement globales
/etc/environment
```

**2.2 Navigation entre configuration et logs**

Pour revenir dans `/etc/nginx` depuis `/var/log/nginx` :

```bash
cd -    # Si /etc/nginx était le dernier répertoire visité
# ou
cd /etc/nginx   # Chemin absolu, toujours fiable
```

---

### Étape 3 — Correction

**3.1 Commandes pour les logs les plus récents et volumineux**

```bash
# 10 fichiers les plus récents
ls -lt /var/log | head -11
# head -11 car la première ligne est "total X"

# 5 fichiers les plus volumineux
ls -lhS /var/log | head -6
```

**3.2 Erreurs de permission**

Si `tail -n 20 /var/log/auth.log` retourne :
`tail: cannot open '/var/log/auth.log' for reading: Permission denied`

C'est normal et attendu. Le fichier `auth.log` contient des données
sensibles (tentatives de connexion). Il est accessible uniquement
par root. La solution en production : `sudo tail /var/log/auth.log`.

---

### Étape 4 — Correction

**4.3 Chemins absolus vs relatifs entre `/var/www` et `/var/log`**

Depuis `/var/www`, `cd ../../var/log` donne :
- `..` depuis `/var/www` → `/var`
- `..` depuis `/var` → `/`
- Puis `var/log` → `/var/log`

Soit `../../var/log` = `/var/log`. Cela fonctionne dans ce cas
particulier, mais c'est peu lisible et fragile. Si le répertoire
courant change, le calcul des `..` est à refaire.

**Règle professionnelle** : quand vous naviguez entre deux branches
différentes de l'arborescence (par exemple de `/var/www` vers
`/etc/nginx`, ou de `/home/alice` vers `/var/log`), utilisez
toujours un chemin absolu. Les chemins relatifs sont réservés
aux déplacements au sein d'un même projet ou d'une même branche.

---

### Étape 5 — Correction

**5.2 Réponses aux questions de vérification**

```bash
# 1. Shell par défaut de root
grep "^root" /etc/passwd | cut -d: -f7
# Attendu : /bin/bash ou /usr/bin/bash

# 2. Nombre d'utilisateurs avec un répertoire dans /home
ls /home | wc -l
# wc -l compte les lignes, chaque ligne étant un utilisateur

# 3. Fichier le plus volumineux dans /var/log
ls -lhS /var/log | grep "^-" | head -1
# grep "^-" filtre uniquement les fichiers (pas les répertoires
# qui commencent par "d")

# 4. Depuis /tmp, aller dans /etc en relatif
cd /tmp
cd ../etc
# Explication : /tmp est à la racine, donc .. = /,
# puis etc donne /etc.
# C'est correct mais peu pratique : taper /etc est plus court
# et plus lisible que ../etc quand on part de /tmp.
```

**Bilan de l'étape 4** : les chemins relatifs sont efficaces quand
la relation entre la source et la destination est courte et stable
(naviguer dans un projet, accéder à un fichier voisin). Ils deviennent
contre-productifs pour les déplacements entre branches distinctes
de l'arborescence : le chemin absolu est alors systématiquement
préférable.
