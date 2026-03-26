# Installer des logiciels hors gestionnaire de paquets

## Introduction

Les gestionnaires de paquets officiels sont excellents, mais ils ont une
limite : ils privilégient la stabilité sur la nouveauté. Un paquet dans
les dépôts Ubuntu LTS peut avoir plusieurs mois, voire un an de retard
sur la version officielle. Pour un système d'exploitation, c'est une
sage décision. Pour un développeur qui a besoin de la dernière version
de Node.js ou de Go, c'est parfois problématique.

C'est pourquoi il existe plusieurs méthodes complémentaires pour
installer des logiciels sous Linux : les gestionnaires de versions
spécialisés (nvm, pyenv, sdkman), les paquets `.deb` téléchargés
directement, les binaires précompilés, et dans de rares cas, la
compilation depuis les sources. Chaque méthode a ses cas d'usage,
ses avantages et ses pièges.

Savoir choisir la bonne méthode d'installation est une compétence
professionnelle. Un logiciel mal installé peut causer des conflits de
dépendances, des problèmes de mises à jour, ou des différences de
comportement entre les environnements de développement et de production.

---

### Installer un paquet `.deb` manuellement avec dpkg

Avez-vous déjà voulu installer un logiciel qui distribue son propre
fichier `.deb` sans passer par un dépôt APT ? C'est le cas de Visual
Studio Code, Google Chrome, ou de nombreux outils propriétaires.

`dpkg` est l'outil bas niveau qui gère les paquets `.deb` directement.
APT l'utilise en coulisses, mais vous pouvez aussi l'invoquer
manuellement pour installer une archive téléchargée.

```bash
# Télécharger un paquet .deb (exemple : VS Code)
wget -O /tmp/vscode.deb \
    "https://code.visualstudio.com/sha/download?build=stable&os=linux-deb-x64"

# Installer le paquet .deb
sudo dpkg -i /tmp/vscode.deb

# En cas de dépendances manquantes, les résoudre avec APT
sudo apt install -f

# Vérifier l'installation
dpkg -l | grep code

# Lister les fichiers installés par un paquet
dpkg -L nom-du-paquet

# Désinstaller un paquet installé via dpkg
sudo dpkg -r nom-du-paquet
```

<note>
L'option `-f` de `apt install` signifie "fix broken" : elle résout les
dépendances manquantes après une installation `dpkg` incomplète. C'est
le combo classique pour les paquets `.deb` téléchargés manuellement.
</note>

La principale différence entre `dpkg -i` et `apt install` : `dpkg` ne
gère pas les dépendances automatiquement. Si le paquet nécessite des
bibliothèques absentes, `dpkg` les signalera en erreur ; c'est alors
`apt install -f` qui les résoudra.

```mermaid
graph LR
    A[Télécharger .deb] --> B[dpkg -i paquet.deb]
    B --> C{Dépendances\nmanquantes ?}
    C -- Oui --> D[apt install -f]
    C -- Non --> E[Installation réussie]
    D --> E
```

#### Exemple pratique {id="exemple-pratique-dpkg"}

Installation de GitHub CLI (outil en ligne de commande pour GitHub)
via son paquet `.deb` officiel :

```bash
# Télécharger la dernière version de GitHub CLI
# (adapter l'URL selon la version souhaitée)
wget -O /tmp/gh.deb \
    https://github.com/cli/cli/releases/download/v2.40.0/gh_2.40.0_linux_amd64.deb

# Installer
sudo dpkg -i /tmp/gh.deb

# Résoudre les éventuelles dépendances
sudo apt install -f

# Vérifier
gh --version
# gh version 2.40.0 (2023-11-13)

# Nettoyer
rm /tmp/gh.deb
```

#### Exercice 1

Vous devez écrire un script qui télécharge et installe un paquet `.deb`
de façon robuste. Le script doit : définir l'URL du paquet en variable,
télécharger dans `/tmp`, installer avec `dpkg`, résoudre les dépendances
avec `apt install -f`, vérifier que la commande est disponible, et
nettoyer le fichier téléchargé. Utilisez une gestion d'erreurs de base.

##### Correction exercice 1 {collapsible="true"}

```bash
#!/bin/bash

set -euo pipefail

# Variables de configuration
PACKAGE_URL="https://example.com/paquet.deb"
PACKAGE_NAME="mon-logiciel"
TMP_FILE="/tmp/${PACKAGE_NAME}.deb"

echo "Installation de ${PACKAGE_NAME}..."

# Téléchargement
echo "Téléchargement depuis ${PACKAGE_URL}..."
wget -q -O "${TMP_FILE}" "${PACKAGE_URL}"

# Installation
echo "Installation du paquet..."
sudo dpkg -i "${TMP_FILE}" || true

# Résolution des dépendances (le || true évite l'échec si dpkg
# retourne une erreur de dépendances, que apt -f va corriger)
echo "Résolution des dépendances..."
sudo apt install -f -y

# Vérification
if command -v "${PACKAGE_NAME}" &>/dev/null; then
    echo "Installation réussie : $(${PACKAGE_NAME} --version)"
else
    echo "Erreur : ${PACKAGE_NAME} n'est pas disponible"
    exit 1
fi

# Nettoyage
rm -f "${TMP_FILE}"
echo "Terminé."
```

**Points clés** :
- `set -euo pipefail` : arrêt immédiat en cas d'erreur
- `|| true` après `dpkg -i` : permet de continuer même si des
  dépendances manquent (elles seront résolues juste après)
- `command -v` : vérifie si une commande est disponible sans lancer
  le logiciel (plus fiable que `which`)
- Nettoyage systématique du fichier temporaire

---

### Installer un binaire précompilé

Certains outils — particulièrement dans l'écosystème Go ou Rust — se
distribuent sous forme de **binaires statiques précompilés**. C'est
le cas de `kubectl`, `helm`, `terraform`, `rclone`, ou encore `fzf`.
Un seul fichier exécutable, aucune dépendance : le rêve du déploiement.

L'installation suit toujours le même schéma :

```
1. Télécharger le binaire
2. Vérifier l'intégrité (checksum)
3. Rendre exécutable (chmod +x)
4. Déplacer dans un répertoire du PATH
```

```bash
# Exemple : installer kubectl (CLI Kubernetes)

# 1. Définir la version
KUBECTL_VERSION="v1.29.0"

# 2. Télécharger le binaire
curl -LO \
    "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"

# 3. Vérifier le checksum (bonne pratique de sécurité)
curl -LO \
    "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256) kubectl" | sha256sum --check

# 4. Rendre exécutable et déplacer
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl

# 5. Vérifier
kubectl version --client
```

Le répertoire `/usr/local/bin/` est la convention Linux pour les
binaires installés manuellement (hors gestionnaire de paquets). Il
est inclus dans le `PATH` par défaut sur toutes les distributions.

<warning>
Vérifiez toujours le checksum d'un binaire téléchargé avant de
l'installer. Un binaire corrompu ou altéré peut compromettre votre
système. Les projets sérieux publient leurs checksums sur leur site
officiel.
</warning>

#### Désarchiver et installer depuis une archive

De nombreux logiciels sont distribués sous forme d'archive `.tar.gz`
ou `.tar.xz` contenant un binaire et parfois une documentation. Le
processus est similaire :

```bash
# Exemple : installer Terraform

# 1. Télécharger l'archive
wget https://releases.hashicorp.com/terraform/1.6.6/terraform_1.6.6_linux_amd64.zip

# 2. Décompresser
unzip terraform_1.6.6_linux_amd64.zip

# 3. Installer
sudo mv terraform /usr/local/bin/
sudo chmod +x /usr/local/bin/terraform

# 4. Vérifier
terraform --version

# Nettoyage
rm terraform_1.6.6_linux_amd64.zip
```

```bash
# Exemple avec archive .tar.gz : installer Go (langage)

# 1. Télécharger
wget https://go.dev/dl/go1.21.6.linux-amd64.tar.gz

# 2. Supprimer une éventuelle installation précédente
sudo rm -rf /usr/local/go

# 3. Extraire vers /usr/local (convention Go)
sudo tar -C /usr/local -xzf go1.21.6.linux-amd64.tar.gz

# 4. Ajouter au PATH (à mettre dans ~/.bashrc pour persister)
export PATH=$PATH:/usr/local/go/bin

# 5. Vérifier
go version

# Nettoyage
rm go1.21.6.linux-amd64.tar.gz
```

#### Exemple pratique {id="exemple-pratique-binaire"}

Installation de `fzf` (recherche floue interactive) depuis GitHub :

```bash
# Méthode 1 : script d'installation officiel
git clone --depth 1 https://github.com/junegunn/fzf.git ~/.fzf
~/.fzf/install --all

# Méthode 2 : binaire précompilé
FZF_VERSION="0.46.1"
wget -O /tmp/fzf.tar.gz \
    "https://github.com/junegunn/fzf/releases/download/${FZF_VERSION}/fzf-${FZF_VERSION}-linux_amd64.tar.gz"
tar -xzf /tmp/fzf.tar.gz -C /tmp/
sudo mv /tmp/fzf /usr/local/bin/
rm /tmp/fzf.tar.gz

fzf --version
```

---

### Gestionnaires de versions spécialisés

Voici le scénario classique qui illustre pourquoi ces outils existent :
un projet A nécessite Node.js 16, un projet B nécessite Node.js 20.
Comment les faire coexister sur la même machine ? La réponse est un
**gestionnaire de versions**.

Ces outils permettent d'installer plusieurs versions d'un langage ou
runtime en parallèle, et de basculer de l'une à l'autre selon le projet.
C'est une approche professionnelle indispensable pour travailler sur
plusieurs projets simultanément.

```mermaid
graph TD
    A[Projet A\nNode.js 16] --> B[nvm]
    C[Projet B\nNode.js 20] --> B
    D[Projet C\nNode.js 18] --> B
    B --> E[Sélection automatique\nselon le répertoire]
```

#### nvm — Node Version Manager

```bash
# Installation de nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh \
    | bash

# Recharger le shell (ou ouvrir un nouveau terminal)
source ~/.bashrc

# Installer une version de Node.js
nvm install 20
nvm install 18
nvm install --lts  # Installe la dernière version LTS

# Lister les versions installées
nvm list

# Utiliser une version spécifique
nvm use 20

# Définir la version par défaut
nvm alias default 20

# Vérifier la version active
node --version
npm --version
```

Le point fort de nvm : un fichier `.nvmrc` à la racine du projet
peut définir automatiquement la version à utiliser :

```bash
# Créer un fichier .nvmrc dans le projet
echo "20" > .nvmrc

# Dans ce répertoire, utiliser automatiquement la version définie
nvm use
# Found '/home/user/projet/.nvmrc' with version <20>
# Now using node v20.11.0
```

#### pyenv — Python Version Manager

```bash
# Installation de pyenv (via le script officiel)
curl https://pyenv.run | bash

# Ajouter dans ~/.bashrc (affiché par le script d'installation)
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

# Recharger
source ~/.bashrc

# Installer des versions Python
pyenv install 3.12.0
pyenv install 3.9.18

# Définir la version globale
pyenv global 3.12.0

# Définir la version locale (pour un projet)
pyenv local 3.9.18
# Crée un fichier .python-version dans le répertoire courant

# Vérifier
python --version
```

#### SDKMAN — Gestionnaire pour l'écosystème JVM

SDKMAN gère Java, Kotlin, Scala, Gradle, Maven, Spring Boot et de
nombreux autres outils de l'écosystème JVM.

```bash
# Installation de SDKMAN
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Lister les JDK disponibles
sdk list java

# Installer un JDK spécifique (OpenJDK 21)
sdk install java 21.0.2-open

# Installer une autre version
sdk install java 17.0.9-open

# Basculer entre les versions
sdk use java 21.0.2-open

# Définir la version par défaut
sdk default java 21.0.2-open

# Installer Maven
sdk install maven

# Installer Gradle
sdk install gradle

# Vérifier
java --version
mvn --version
```

#### Exercice 2

Vous travaillez sur deux projets JavaScript en parallèle. Le premier
(`legacy-app`) utilise Node.js 16, le second (`modern-app`) utilise
Node.js 20. Écrivez les commandes pour configurer nvm de façon à ce
que la bonne version soit utilisée automatiquement dans chaque
répertoire de projet.

##### Correction exercice 2 {collapsible="true"}

```bash
# Prérequis : nvm installé et configuré

# 1. Installer les deux versions de Node.js
nvm install 16
nvm install 20

# 2. Vérifier qu'elles sont bien installées
nvm list
# ->      v16.20.2
# ->      v20.11.0

# 3. Configurer le projet legacy-app
mkdir -p ~/projets/legacy-app
cd ~/projets/legacy-app

# Créer le fichier .nvmrc avec la version requise
echo "16" > .nvmrc

# Vérifier
cat .nvmrc
# 16

# 4. Configurer le projet modern-app
mkdir -p ~/projets/modern-app
cd ~/projets/modern-app
echo "20" > .nvmrc

# 5. Test de fonctionnement
cd ~/projets/legacy-app
nvm use
# Found '/home/user/projets/legacy-app/.nvmrc' with version <16>
# Now using node v16.20.2

node --version
# v16.20.2

cd ~/projets/modern-app
nvm use
# Found '/home/user/projets/modern-app/.nvmrc' with version <20>
# Now using node v20.11.0

node --version
# v20.11.0
```

**Aller plus loin** : pour que le changement de version soit
automatique sans taper `nvm use`, ajoutez dans `~/.bashrc` la
fonction fournie dans la documentation nvm :

```bash
# Auto-switch nvm quand on entre dans un répertoire
# Coller dans ~/.bashrc
cdnvm() {
    command cd "$@" || return $?
    if [[ -f .nvmrc && -r .nvmrc ]]; then
        nvm use
    fi
}
alias cd=cdnvm
```

---

### Compiler depuis les sources

La compilation depuis les sources est rare en pratique — réservée aux
cas où aucune autre méthode n'est disponible, ou pour des paquets très
spécifiques avec des options de compilation particulières. La séquence
classique :

```bash
# Prérequis : outils de compilation
sudo apt install -y build-essential

# Télécharger les sources
wget https://example.com/logiciel-1.0.tar.gz
tar -xzf logiciel-1.0.tar.gz
cd logiciel-1.0/

# Configurer la compilation (vérifie les dépendances)
./configure --prefix=/usr/local

# Compiler (utiliser tous les cœurs disponibles)
make -j$(nproc)

# Installer
sudo make install
```

<warning>
La compilation depuis les sources contourne la gestion de paquets.
Les mises à jour sont manuelles, les désinstallations laborieuses, et
les conflits possibles. Préférez systématiquement une autre méthode
quand elle existe.
</warning>

---

## Exercice final

Vous devez mettre en place votre environnement de développement sur
un nouveau poste Ubuntu 22.04. Votre stack de développement comprend :
Node.js (en utilisant nvm, version LTS), Python 3.11 (via pyenv),
et l'outil de ligne de commande `gh` (GitHub CLI) que vous installerez
via son dépôt APT officiel.

Pour chaque outil, rédigez les commandes d'installation complètes,
en ajoutant les configurations nécessaires dans `~/.bashrc`. Terminez
par un script de vérification qui affiche les versions de chaque outil
installé.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash

# Script de mise en place de l'environnement de développement
set -euo pipefail

echo "=== Installation de l'environnement de développement ==="

# --------------------------------------------------------
# 1. GitHub CLI via le dépôt APT officiel
# --------------------------------------------------------
echo ""
echo "--- Installation de GitHub CLI ---"

sudo apt update

# Ajouter la clé GPG et le dépôt officiel GitHub CLI
curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
    | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg

sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg

echo "deb [arch=$(dpkg --print-architecture) \
signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] \
https://cli.github.com/packages stable main" \
    | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null

sudo apt update
sudo apt install -y gh

# --------------------------------------------------------
# 2. nvm et Node.js LTS
# --------------------------------------------------------
echo ""
echo "--- Installation de nvm et Node.js ---"

# Installer nvm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh \
    | bash

# Charger nvm pour la suite du script
export NVM_DIR="$HOME/.nvm"
# shellcheck source=/dev/null
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

# Installer la version LTS de Node.js
nvm install --lts
nvm alias default lts/*

# --------------------------------------------------------
# 3. pyenv et Python 3.11
# --------------------------------------------------------
echo ""
echo "--- Installation de pyenv et Python 3.11 ---"

# Dépendances nécessaires à la compilation Python
sudo apt install -y \
    build-essential \
    curl \
    libbz2-dev \
    libffi-dev \
    liblzma-dev \
    libncursesw5-dev \
    libreadline-dev \
    libsqlite3-dev \
    libssl-dev \
    libxml2-dev \
    libxmlsec1-dev \
    tk-dev \
    xz-utils \
    zlib1g-dev

# Installer pyenv
curl https://pyenv.run | bash

# Configurer pyenv dans le script courant
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

# Installer Python 3.11
pyenv install 3.11.8
pyenv global 3.11.8

# --------------------------------------------------------
# 4. Configuration ~/.bashrc persistante
# --------------------------------------------------------
echo ""
echo "--- Configuration de ~/.bashrc ---"

cat >> ~/.bashrc << 'EOF'

# nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
EOF

# --------------------------------------------------------
# 5. Vérification
# --------------------------------------------------------
echo ""
echo "=== Vérification des installations ==="
echo "GitHub CLI : $(gh --version | head -1)"
echo "Node.js    : $(node --version)"
echo "npm        : $(npm --version)"
echo "Python     : $(python --version)"
echo ""
echo "Environnement prêt. Rechargez votre terminal ou tapez :"
echo "  source ~/.bashrc"
```

## Conclusion de la partie

Les gestionnaires de paquets système ne sont qu'un premier niveau.
Pour un développeur professionnel, la palette complète inclut les
paquets `.deb` manuels pour les logiciels qui ne sont pas dans les
dépôts, les binaires précompilés pour les outils modernes comme `kubectl`
ou `terraform`, et les gestionnaires de versions spécialisés (nvm,
pyenv, sdkman) pour gérer plusieurs versions d'un même runtime en
parallèle.

Chaque méthode a son contexte : il s'agit de choisir la plus simple
et la plus maintenable selon la situation. Un développeur expérimenté
ne cherche pas à tout compiler depuis les sources par principe ; il
choisit la méthode la plus reproductible, la mieux documentée et la
plus facile à mettre à jour.
