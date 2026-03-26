# Les gestionnaires de paquets

## Introduction

Avez-vous déjà essayé d'installer un logiciel sur Windows et découvert
que l'installeur en téléchargeait silencieusement quatre autres ? Ou
bien désinstallé un programme pour réaliser des semaines plus tard que
des fichiers éparpillés dans le système n'avaient pas bougé ? Sous
Linux, ce problème est résolu depuis les années 1990 par un mécanisme
élégant : le **gestionnaire de paquets**.

Un gestionnaire de paquets est le chef d'orchestre de l'installation
logicielle. Il connaît la liste de tout ce qui est disponible, ce que
chaque logiciel nécessite pour fonctionner, ce qui est déjà installé,
et ce qui doit être mis à jour. Il garantit la cohérence de votre
système à chaque opération.

En entreprise, vous rencontrerez essentiellement trois familles de
distributions Linux, chacune avec son gestionnaire :

- **Ubuntu / Debian** : APT — l'environnement de référence pour les
  serveurs web et les pipelines CI/CD
- **Fedora / CentOS / RHEL** : DNF (ou l'ancien YUM) — très présent
  dans les environnements d'entreprise et les systèmes RHEL
- **Alpine Linux** : APK — ultra-léger, dominant dans les conteneurs
  Docker

Ce module commence par APT, qui est le plus courant dans les contextes
de développement et de déploiement web.

---

### APT — Le gestionnaire de paquets Debian/Ubuntu

Saviez-vous que lorsque vous tapez `apt install nginx`, APT effectue
silencieusement une dizaine d'opérations en votre nom ? Il interroge
les dépôts, calcule les dépendances, télécharge les archives, vérifie
les signatures cryptographiques, puis installe tout dans le bon ordre.
C'est cette sophistication invisible qui fait la force des gestionnaires
de paquets modernes.

#### Comprendre les dépôts et les paquets

APT fonctionne avec un système de **dépôts** (repositories) : des
serveurs qui hébergent des milliers de paquets validés et signés
cryptographiquement. La liste de ces dépôts est stockée dans
`/etc/apt/sources.list` et dans le répertoire `/etc/apt/sources.list.d/`.

Un **paquet** est une archive (format `.deb`) contenant :
- les fichiers du logiciel à installer
- les métadonnées (nom, version, description, dépendances)
- des scripts d'installation et de désinstallation

Le mécanisme de **dépendances** est central : si vous installez
`curl`, APT installe automatiquement les bibliothèques dont `curl` a
besoin. Si vous désinstallez un paquet, APT peut retirer les
dépendances devenues inutiles.

```mermaid
graph TD
    A[apt install nginx] --> B[Consulter la liste des paquets]
    B --> C[Calculer les dépendances]
    C --> D[Télécharger les archives .deb]
    D --> E[Vérifier les signatures]
    E --> F[Installer dans le bon ordre]
    F --> G[Logiciel opérationnel]
```

#### Les commandes APT essentielles

La première règle avec APT : **toujours mettre à jour la liste des
paquets avant d'installer**. Cette liste est un cache local ; sans mise
à jour, vous risquez d'installer une version obsolète ou de ne pas
trouver un paquet récent.

```bash
# Mettre à jour la liste des paquets disponibles
# (ne met pas à jour les logiciels installés)
sudo apt update

# Mettre à jour les paquets installés
sudo apt upgrade

# Mettre à jour et gérer les changements de dépendances
sudo apt full-upgrade

# Installer un paquet
sudo apt install nom-du-paquet

# Installer plusieurs paquets en une commande
sudo apt install git curl wget tree

# Installer sans demande de confirmation (scripts)
sudo apt install -y nom-du-paquet

# Désinstaller un paquet (conserve la configuration)
sudo apt remove nom-du-paquet

# Désinstaller et supprimer la configuration
sudo apt purge nom-du-paquet

# Supprimer les paquets devenus inutiles
sudo apt autoremove

# Rechercher un paquet
apt search mot-cle

# Afficher les informations sur un paquet
apt show nom-du-paquet

# Lister les paquets installés
apt list --installed

# Lister les paquets installables (filtrer avec grep)
apt list --installed | grep nginx
```

<tip>
La différence entre `apt remove` et `apt purge` est importante en
production. `remove` conserve les fichiers de configuration, ce qui
peut être utile pour une réinstallation rapide. `purge` efface tout,
y compris la configuration : préférez-le pour une désinstallation
propre définitive.
</tip>

#### Ajouter des dépôts tiers

Les dépôts officiels Ubuntu/Debian ne contiennent pas toujours la
version la plus récente d'un logiciel. Pour Node.js, Docker ou
certains outils de développement, il faut souvent ajouter un dépôt
tiers fourni par l'éditeur.

La méthode moderne utilise les **clés GPG** et les **sources.list.d** :

```bash
# Exemple : ajouter le dépôt officiel Docker sur Ubuntu

# 1. Installer les prérequis
sudo apt update
sudo apt install -y ca-certificates curl

# 2. Créer le répertoire pour les clés GPG
sudo install -m 0755 -d /etc/apt/keyrings

# 3. Télécharger et ajouter la clé GPG Docker
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
    -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# 4. Ajouter le dépôt Docker
echo \
  "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. Mettre à jour et installer Docker
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io
```

<note>
Ajouter un dépôt tiers signifie faire confiance à son éditeur pour la
sécurité des paquets. Utilisez toujours les sources officielles des
projets (Docker Inc., NodeSource, etc.) et vérifiez les clés GPG avant
de les ajouter.
</note>

#### Exemple pratique {id="exemple-pratique-apt"}

Vous devez préparer un serveur Ubuntu 22.04 pour héberger une API
Node.js. Voici la séquence d'installation type :

```bash
# Mettre le système à jour
sudo apt update && sudo apt upgrade -y

# Installer les utilitaires de base
sudo apt install -y curl wget git build-essential

# Vérifier l'installation
git --version
curl --version
```

Résultat attendu :
```
git version 2.34.1
curl 7.81.0 (x86_64-pc-linux-gnu)
```

#### Exercice 1

Vous disposez d'un serveur Ubuntu fraîchement installé. Votre équipe
a besoin que soient installés les outils suivants : `jq` (pour
manipuler du JSON), `tree` (pour visualiser les arborescences) et
`htop` (moniteur de processus amélioré). Après installation, vérifiez
que les trois sont bien installés, puis désinstallez `htop` en
supprimant également sa configuration.

##### Correction exercice 1 {collapsible="true"}

Voici la séquence de commandes commentée :

```bash
# Étape 1 : toujours commencer par mettre à jour la liste
sudo apt update

# Étape 2 : installer les trois outils en une commande
sudo apt install -y jq tree htop

# Étape 3 : vérifier l'installation des trois outils
jq --version
tree --version
htop --version

# Résultat attendu (versions variables selon l'OS) :
# jq-1.6
# tree v2.0.2
# htop 3.0.5

# Étape 4 : désinstaller htop et supprimer sa configuration
sudo apt purge -y htop

# Étape 5 : supprimer les dépendances devenues inutiles
sudo apt autoremove -y

# Étape 6 : vérifier que htop n'est plus disponible
htop
# Doit retourner : htop: command not found

# Vérifier que jq et tree sont toujours là
jq --version
tree --version
```

L'enchaînement `apt update` → `apt install` → `apt purge` →
`apt autoremove` est la séquence propre à retenir pour toute
gestion de paquet.

---

### DNF et YUM — CentOS, RHEL, Fedora

Avez-vous l'habitude de travailler avec Ubuntu, puis vous vous
retrouvez face à un serveur CentOS en production ? La philosophie
est identique, seuls les noms changent.

**DNF** (Dandified YUM) est le successeur de **YUM** sur les
distributions Red Hat. Vous le rencontrerez sur Fedora, CentOS Stream,
AlmaLinux, Rocky Linux et RHEL (Red Hat Enterprise Linux). YUM reste
présent sur les anciennes versions de CentOS (7 et antérieures).

Le format de paquet n'est plus `.deb` mais `.rpm` (Red Hat Package
Manager). Les dépôts ne sont plus les mêmes. Mais le comportement
général est très proche d'APT.

```bash
# Mettre à jour la liste ET les paquets installés
sudo dnf update

# Installer un paquet
sudo dnf install nom-du-paquet

# Installer sans confirmation
sudo dnf install -y nom-du-paquet

# Supprimer un paquet
sudo dnf remove nom-du-paquet

# Rechercher un paquet
dnf search mot-cle

# Afficher les informations sur un paquet
dnf info nom-du-paquet

# Lister les paquets installés
dnf list installed

# Nettoyer le cache
sudo dnf clean all
```

<note>
Sur les anciens serveurs CentOS 7, remplacez `dnf` par `yum` : les
options sont quasi-identiques. YUM et DNF partagent la même syntaxe
de base, DNF étant simplement plus rapide et plus fiable.
</note>

La différence notable avec APT : `dnf update` met à jour à la fois
la liste des paquets ET les logiciels installés, en une seule
commande. Sous APT, ce sont deux commandes distinctes (`apt update`
puis `apt upgrade`).

#### Exemple pratique {id="exemple-pratique-dnf"}

Même scénario que précédemment, mais sur un serveur CentOS Stream :

```bash
# Mise à jour complète du système
sudo dnf update -y

# Installation des outils de base
sudo dnf install -y curl wget git

# Ajouter le dépôt EPEL (Extra Packages for Enterprise Linux)
# pour accéder à des paquets supplémentaires
sudo dnf install -y epel-release

# Installer des outils disponibles via EPEL
sudo dnf install -y htop jq tree
```

EPEL est l'équivalent des PPA Ubuntu pour l'écosystème Red Hat : un
dépôt communautaire qui étend considérablement la liste des paquets
disponibles.

#### Exercice 2

Un collègue vous demande la liste des commandes équivalentes entre
APT et DNF pour les opérations suivantes : installer un paquet,
supprimer un paquet, rechercher un paquet, et mettre à jour le
système. Rédigez un tableau comparatif avec les commandes pour chaque
gestionnaire.

##### Correction exercice 2 {collapsible="true"}

Voici le tableau comparatif des commandes équivalentes :

| Action                    | APT (Debian/Ubuntu)        | DNF (Fedora/RHEL)       |
|---------------------------|----------------------------|-------------------------|
| Mettre à jour la liste    | `sudo apt update`          | *(inclus dans upgrade)* |
| Mettre à jour les paquets | `sudo apt upgrade`         | `sudo dnf update`       |
| Installer un paquet       | `sudo apt install paquet`  | `sudo dnf install paquet` |
| Désinstaller              | `sudo apt remove paquet`   | `sudo dnf remove paquet` |
| Désinstaller + config     | `sudo apt purge paquet`    | `sudo dnf remove paquet` |
| Rechercher                | `apt search mot`           | `dnf search mot`        |
| Informations              | `apt show paquet`          | `dnf info paquet`       |
| Lister les installés      | `apt list --installed`     | `dnf list installed`    |
| Nettoyer les orphelins    | `sudo apt autoremove`      | `sudo dnf autoremove`   |

**Point clé** : sous APT, la mise à jour de la liste et celle des
paquets sont deux commandes distinctes. Sous DNF, `dnf update`
effectue les deux en une seule opération.

---

### APK — Alpine Linux et les conteneurs

Pourquoi Alpine Linux est-elle si populaire dans les conteneurs Docker ?
Parce qu'une image Alpine de base pèse environ 5 Mo contre 75 Mo pour
Ubuntu. Dans un contexte où des centaines de conteneurs sont déployés,
cette différence est significative.

**APK** (Alpine Package Keeper) est le gestionnaire de paquets d'Alpine.
Sa syntaxe est légèrement différente mais la logique reste la même.
Vous le rencontrerez principalement dans les Dockerfiles.

```bash
# Mettre à jour la liste des paquets
apk update

# Mettre à jour les paquets installés
apk upgrade

# Installer un paquet
apk add nom-du-paquet

# Installer sans mise en cache (recommandé dans les Dockerfiles)
apk add --no-cache nom-du-paquet

# Supprimer un paquet
apk del nom-du-paquet

# Rechercher un paquet
apk search mot-cle

# Informations sur un paquet
apk info nom-du-paquet
```

L'option `--no-cache` est particulièrement importante dans les
Dockerfiles : elle évite de stocker le cache des paquets dans l'image,
ce qui réduit sa taille finale.

```docker
# Exemple typique dans un Dockerfile Alpine
FROM alpine:3.19

RUN apk update && apk add --no-cache \
    curl \
    git \
    bash \
    nodejs \
    npm

WORKDIR /app
COPY . .
RUN npm install
```

#### Exercice 3

Vous écrivez un Dockerfile pour une application Python qui a besoin de
`python3`, `pip3` et `curl`. Rédigez la section d'installation des
paquets avec APK en respectant les bonnes pratiques (une seule commande
`RUN`, option `--no-cache`, tri alphabétique des paquets).

##### Correction exercice 3 {collapsible="true"}

```docker
FROM alpine:3.19

# Installation des dépendances système
# Une seule instruction RUN pour minimiser les couches Docker
# --no-cache évite de stocker le cache dans l'image
# Les paquets sont triés alphabétiquement pour la lisibilité
RUN apk add --no-cache \
    curl \
    py3-pip \
    python3

# Vérification optionnelle (utile en développement)
RUN python3 --version && pip3 --version
```

**Bonnes pratiques appliquées** :
- Une seule instruction `RUN` : chaque `RUN` crée une couche Docker ;
  les regrouper réduit la taille de l'image
- `--no-cache` : pas de cache stocké dans l'image finale
- Paquets triés : facilite la lecture et évite les doublons
- Noms de paquets Alpine : `py3-pip` et `python3` sont les noms
  corrects sur Alpine (différents d'Ubuntu où ce serait `python3-pip`)

---

## Exercice final

Vous rejoignez une startup qui utilise une infrastructure mixte : des
serveurs Ubuntu 22.04 pour la production, des conteneurs Alpine pour
les microservices, et un serveur de développement CentOS Stream pour
les tests. Votre mission est de préparer la documentation d'installation
des outils de base pour chacun de ces environnements.

Rédigez les commandes d'installation pour les outils suivants sur
chaque distribution : `git`, `curl`, `jq` (manipulation JSON) et
`htop` (monitoring). Notez que `jq` peut nécessiter un dépôt
supplémentaire sur CentOS.

### Correction exercice final {collapsible="true"}

**Ubuntu 22.04 :**

```bash
# Mise à jour de la liste des paquets
sudo apt update

# Installation des outils de base
# jq et htop sont disponibles dans les dépôts officiels Ubuntu
sudo apt install -y git curl jq htop

# Vérification
git --version && curl --version && jq --version && htop --version
```

**CentOS Stream / AlmaLinux / Rocky Linux :**

```bash
# Mise à jour du système
sudo dnf update -y

# Installation des outils de base (git et curl disponibles nativement)
sudo dnf install -y git curl

# jq et htop nécessitent EPEL sur les distributions RHEL
sudo dnf install -y epel-release
sudo dnf install -y jq htop

# Vérification
git --version && curl --version && jq --version && htop --version
```

**Alpine Linux (contexte Dockerfile) :**

```docker
FROM alpine:3.19

# git, curl, jq et htop sont tous disponibles dans les dépôts Alpine
RUN apk add --no-cache \
    curl \
    git \
    htop \
    jq

# Vérification au build (optionnel)
RUN git --version && curl --version && jq --version
```

**Points de vigilance** :
- Sur RHEL/CentOS, `jq` et `htop` ne sont pas dans les dépôts de base :
  EPEL est indispensable
- Les noms de paquets peuvent différer légèrement entre distributions
  (ex: `python3-pip` sur Ubuntu, `py3-pip` sur Alpine)
- Dans un Dockerfile, toujours utiliser `--no-cache` et regrouper
  les `RUN` pour limiter la taille de l'image

## Conclusion de la partie

Les gestionnaires de paquets sont le socle de toute gestion logicielle
sous Linux. APT pour Debian/Ubuntu, DNF pour RHEL/CentOS, APK pour
Alpine : trois syntaxes légèrement différentes, mais un même principe
— des paquets validés, des dépendances gérées automatiquement, des
installations reproductibles.

Cette reproductibilité est la vraie valeur ajoutée. Là où une
installation manuelle est unique et potentiellement non documentée,
une séquence de commandes `apt install` est scriptable, versionnable
et partageable avec toute une équipe. C'est la fondation sur laquelle
s'appuient les Dockerfiles, les scripts de provisioning et les
pipelines CI/CD que vous utiliserez au quotidien.
