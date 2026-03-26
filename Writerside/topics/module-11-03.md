# Équiper un environnement de développement

## Introduction

Vous venez de recevoir un nouveau serveur ou une nouvelle machine
de développement. Le système est là, vierge. Par où commencer ?
Qu'installer en priorité ? Quels outils font partie du socle minimal
attendu dans un environnement professionnel de développement ?

Cette question revient régulièrement dans la carrière d'un développeur :
onboarding d'un nouveau collaborateur, création d'une image Docker de
base, mise en place d'un serveur de CI/CD, provisioning d'un environnement
de staging. Avoir une réponse claire et documentée à cette question, c'est
gagner un temps considérable et éviter les oublis qui font "ça marche sur
ma machine".

Cette partie présente l'outillage standard attendu dans un contexte
professionnel CDA, organisé par catégorie, avec pour chaque outil les
commandes d'installation et une justification de son utilité.

---

### Utilitaires système essentiels

Quel est le minimum vital sur un serveur Linux ? Avant même de penser
à votre stack applicative, certains outils de base rendent le système
utilisable et diagnosable.

Sur Ubuntu/Debian, une installation fraîche peut manquer de ces
utilitaires selon la variante choisie (notamment les images cloud
minimales). La séquence suivante couvre le socle indispensable :

```bash
sudo apt update && sudo apt install -y \
    build-essential \
    ca-certificates \
    curl \
    git \
    gnupg \
    htop \
    jq \
    less \
    lsof \
    net-tools \
    openssh-client \
    tree \
    unzip \
    vim \
    wget
```

Voici à quoi sert chacun de ces outils :

`build-essential` regroupe les compilateurs C/C++ et les outils de
build (gcc, make, etc.) — indispensable pour compiler certains paquets
natifs ou extensions de langages.

`ca-certificates` fournit les autorités de certification racines —
sans lui, les requêtes HTTPS échouent.

`curl` et `wget` permettent de faire des requêtes HTTP depuis le
terminal — `curl` est plus polyvalent, `wget` plus adapté aux
téléchargements.

`git` est le gestionnaire de versions, présent dans quasiment tous
les workflows de développement.

`gnupg` fournit les outils de chiffrement GPG — nécessaire pour
vérifier les signatures de paquets et gérer les clés.

`htop` est un moniteur de processus interactif, bien plus lisible
que `top`.

`jq` manipule le JSON en ligne de commande — indispensable pour
travailler avec des API REST.

`lsof` ("list open files") permet d'identifier quel processus utilise
un fichier ou un port réseau.

`net-tools` inclut `netstat` et d'autres outils réseau classiques.

`tree` affiche les arborescences de façon visuelle.

`unzip` et les outils d'archive permettent de manipuler les archives
courantes.

`vim` est l'éditeur en ligne de commande disponible partout.

#### Exemple pratique {id="exemple-pratique-base"}

Vérifier rapidement quels outils essentiels sont manquants sur un
système :

```bash
# Script de vérification des outils de base
TOOLS="curl wget git jq htop tree vim lsof"

echo "Vérification des outils de base :"
for tool in $TOOLS; do
    if command -v "$tool" &>/dev/null; then
        echo "  [OK] $tool : $(${tool} --version 2>&1 | head -1)"
    else
        echo "  [MANQUANT] $tool"
    fi
done
```

#### Exercice 1

Le script de vérification ci-dessus a une limitation : la commande
`--version` ne fonctionne pas de la même façon pour tous les outils
(certains utilisent `-V`, `version`, ou n'ont pas du tout d'option de
version). Modifiez le script pour simplement vérifier si l'outil est
présent ou absent, sans chercher à afficher sa version. Ajoutez à la
fin un compteur : "X outils sur Y sont installés."

##### Correction exercice 1 {collapsible="true"}

```bash
#!/bin/bash

# Vérification de la présence des outils de base
TOOLS="curl wget git jq htop tree vim lsof unzip nc"

total=0
installed=0

echo "=== Vérification de l'environnement ==="
echo ""

for tool in $TOOLS; do
    total=$((total + 1))
    if command -v "$tool" &>/dev/null; then
        installed=$((installed + 1))
        echo "  [OK]      $tool"
    else
        echo "  [ABSENT]  $tool"
    fi
done

echo ""
echo "${installed} outils sur ${total} sont installés."

if [ "$installed" -lt "$total" ]; then
    echo ""
    echo "Pour installer les outils manquants :"
    echo "  sudo apt update && sudo apt install -y <liste>"
fi
```

**Points d'attention** :
- `command -v` est la méthode POSIX pour vérifier si une commande
  existe — plus fiable que `which` dans les scripts
- `$((expression))` : syntaxe Bash pour l'arithmétique entière
- `&>/dev/null` redirige stdout et stderr vers le néant pour
  silencer les sorties

---

### Docker et Docker Compose

Docker est l'outil de conteneurisation incontournable dans le
développement moderne. Il vous permet de faire tourner n'importe quelle
application dans un conteneur isolé, sans polluer votre système, et
avec la garantie que le comportement sera identique en développement
et en production.

L'installation de Docker ne se fait pas via les dépôts Ubuntu par
défaut — la version disponible est souvent trop ancienne. Il faut
utiliser le dépôt officiel Docker.

```bash
# 1. Supprimer les anciennes versions éventuelles
sudo apt remove -y docker docker.io containerd runc 2>/dev/null || true

# 2. Installer les prérequis
sudo apt update
sudo apt install -y ca-certificates curl gnupg

# 3. Ajouter la clé GPG officielle Docker
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
    | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# 4. Configurer le dépôt
echo \
  "deb [arch=$(dpkg --print-architecture) \
  signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# 5. Installer Docker Engine et Docker Compose
sudo apt update
sudo apt install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin

# 6. Ajouter l'utilisateur courant au groupe docker
# (évite de préfixer chaque commande docker avec sudo)
sudo usermod -aG docker "$USER"

# 7. Activer et démarrer le service
sudo systemctl enable docker
sudo systemctl start docker
```

<note>
L'ajout au groupe `docker` ne prend effet qu'à la prochaine connexion.
Pour l'activer immédiatement dans la session courante sans se déconnecter :
`newgrp docker`
</note>

```bash
# Vérification de l'installation
docker --version
docker compose version

# Test rapide
docker run --rm hello-world
```

```mermaid
graph LR
    A[Suppression\nancienne version] --> B[Dépôt officiel\nDocker]
    B --> C[Installation\nDocker Engine]
    C --> D[Ajout au groupe\ndocker]
    D --> E[Test hello-world]
```

#### Exercice 2

Après avoir installé Docker, vous voulez vérifier que tout fonctionne
correctement sans avoir besoin de `sudo`. Rédigez une séquence de
commandes qui : active les droits docker pour la session courante,
vérifie que vous pouvez lancer un conteneur sans sudo, et affiche
les versions de docker et docker compose.

##### Correction exercice 2 {collapsible="true"}

```bash
# Activer le groupe docker pour la session courante
newgrp docker

# Vérifier les versions (sans sudo)
docker --version
docker compose version

# Lancer un conteneur de test sans sudo
docker run --rm hello-world

# Si hello-world affiche le message de bienvenue Docker,
# l'installation est correcte.

# Lister les images téléchargées
docker images

# Supprimer l'image hello-world (nettoyage)
docker rmi hello-world
```

Si `docker run` fonctionne sans `sudo`, c'est que l'ajout au groupe
`docker` a bien été pris en compte. Si vous obtenez une erreur de
permission, déconnectez-vous et reconnectez-vous à la session.

---

### Node.js, Python et Java

Ces trois runtimes couvrent la majorité des stacks applicatives
rencontrées dans un contexte CDA. La méthode d'installation varie
selon les exigences du projet.

#### Node.js via nvm

Pour le développement, nvm est fortement recommandé (cf. module
11-02). Pour un serveur de production sans besoin de gestion de
versions multiples, le dépôt NodeSource est une alternative directe :

```bash
# Via nvm (recommandé pour le développement)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh \
    | bash
source ~/.bashrc
nvm install --lts
nvm alias default lts/*

# Via NodeSource (pour un serveur, version fixe)
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs
```

#### Python via pyenv

```bash
# Installer les dépendances de compilation
sudo apt install -y \
    build-essential \
    libbz2-dev \
    libffi-dev \
    liblzma-dev \
    libreadline-dev \
    libsqlite3-dev \
    libssl-dev \
    zlib1g-dev

# Installer pyenv
curl https://pyenv.run | bash

# Configurer le PATH (ajouter dans ~/.bashrc)
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

source ~/.bashrc

# Installer Python
pyenv install 3.12.0
pyenv global 3.12.0

# Vérifier
python --version
pip --version
```

#### Java via SDKMAN

```bash
# Installer SDKMAN
curl -s "https://get.sdkman.io" | bash
source "$HOME/.sdkman/bin/sdkman-init.sh"

# Installer OpenJDK 21 (LTS)
sdk install java 21.0.2-open

# Installer les outils de build
sdk install maven
sdk install gradle

# Vérifier
java --version
mvn --version
gradle --version
```

---

### Éditeurs et outils de développement

#### Visual Studio Code

VS Code n'est pas un éditeur en ligne de commande, mais son intégration
avec le terminal en fait un outil central du workflow de développement.
La commande `code` permet d'ouvrir VS Code depuis n'importe quel
répertoire.

```bash
# Ajouter le dépôt Microsoft
wget -qO- https://packages.microsoft.com/keys/microsoft.asc \
    | gpg --dearmor > packages.microsoft.gpg
sudo install -D -o root -g root -m 644 packages.microsoft.gpg \
    /etc/apt/keyrings/packages.microsoft.gpg

echo "deb [arch=amd64,arm64,armhf \
signed-by=/etc/apt/keyrings/packages.microsoft.gpg] \
https://packages.microsoft.com/repos/code stable main" \
    | sudo tee /etc/apt/sources.list.d/vscode.list > /dev/null

sudo apt update
sudo apt install -y code

# Utilisation depuis le terminal
code .         # Ouvrir le répertoire courant
code fichier   # Ouvrir un fichier spécifique
```

#### Outils réseau et diagnostic

```bash
sudo apt install -y \
    dnsutils \
    net-tools \
    netcat-openbsd \
    nmap \
    openssh-client \
    traceroute
```

`dnsutils` fournit `dig` et `nslookup` pour les requêtes DNS.
`netcat-openbsd` (commande `nc`) est un outil polyvalent pour tester
les ports et les connexions.
`nmap` analyse les ports ouverts d'un hôte.

---

### Script de provisioning complet

Un script de provisioning est un fichier shell qui automatise la mise
en place complète d'un environnement. C'est la forme la plus simple
d'infrastructure-as-code, et une compétence directement applicable
dès le premier jour en entreprise.

#### Exemple pratique {id="exemple-pratique-provisioning"}

Script de provisioning pour un environnement de développement web
complet sur Ubuntu 22.04 :

```bash
#!/bin/bash
# setup-dev-environment.sh
# Usage : bash setup-dev-environment.sh

set -euo pipefail

# Couleurs pour les messages
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'

log() { echo -e "${GREEN}[INFO]${NC} $1"; }
warn() { echo -e "${YELLOW}[WARN]${NC} $1"; }

log "=== Mise en place de l'environnement de développement ==="

# ---- Mise à jour du système ----
log "Mise à jour du système..."
sudo apt update && sudo apt upgrade -y

# ---- Outils de base ----
log "Installation des outils de base..."
sudo apt install -y \
    build-essential \
    ca-certificates \
    curl \
    git \
    gnupg \
    htop \
    jq \
    lsof \
    tree \
    unzip \
    vim \
    wget

# ---- Configuration Git ----
log "Configuration de Git..."
git_name=$(git config --global user.name 2>/dev/null || echo "")
if [ -z "$git_name" ]; then
    warn "Git n'est pas configuré. Pensez à exécuter :"
    warn "  git config --global user.name 'Votre Nom'"
    warn "  git config --global user.email 'votre@email.com'"
fi

# ---- Docker ----
log "Installation de Docker..."
if ! command -v docker &>/dev/null; then
    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
        | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    sudo chmod a+r /etc/apt/keyrings/docker.gpg

    echo \
        "deb [arch=$(dpkg --print-architecture) \
        signed-by=/etc/apt/keyrings/docker.gpg] \
        https://download.docker.com/linux/ubuntu \
        $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
        | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

    sudo apt update
    sudo apt install -y \
        docker-ce \
        docker-ce-cli \
        containerd.io \
        docker-buildx-plugin \
        docker-compose-plugin

    sudo usermod -aG docker "$USER"
    sudo systemctl enable docker
    log "Docker installé. Déconnectez-vous pour activer le groupe docker."
else
    log "Docker déjà installé : $(docker --version)"
fi

# ---- nvm et Node.js ----
log "Installation de nvm..."
if [ ! -d "$HOME/.nvm" ]; then
    curl -o- \
        https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh \
        | bash

    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

    nvm install --lts
    nvm alias default lts/*
    log "Node.js installé : $(node --version)"
else
    log "nvm déjà installé."
fi

# ---- Résumé ----
log ""
log "=== Installation terminée ==="
log "Rechargez votre shell : source ~/.bashrc"
```

#### Exercice 3

Le script de provisioning ci-dessus ne vérifie pas si nvm est déjà
installé avant de lancer son script d'installation. Ajoutez une
vérification similaire à celle de Docker : si nvm est déjà présent,
afficher la version de Node.js active et passer à l'étape suivante.

##### Correction exercice 3 {collapsible="true"}

```bash
# Remplacement de la section nvm du script

# ---- nvm et Node.js ----
log "Vérification de nvm..."
if [ -d "$HOME/.nvm" ]; then
    # nvm déjà installé : charger et afficher la version active
    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

    if command -v node &>/dev/null; then
        log "nvm déjà installé. Node.js actif : $(node --version)"
    else
        log "nvm présent mais Node.js non installé. Installation LTS..."
        nvm install --lts
        nvm alias default lts/*
    fi
else
    log "Installation de nvm..."
    curl -o- \
        https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh \
        | bash

    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

    nvm install --lts
    nvm alias default lts/*
    log "nvm et Node.js installés. Version : $(node --version)"
fi
```

**Principes de scripts de provisioning idempotents** :
- Un script est **idempotent** s'il peut être exécuté plusieurs fois
  sans effets indésirables
- Toujours vérifier si un outil est déjà installé avant de le
  réinstaller
- Utiliser `command -v outil` ou `[ -d "~/.dossier" ]` pour les
  vérifications
- Afficher des messages clairs sur ce qui est fait ou sauté

---

## Exercice final

Vous devez rédiger un guide d'installation rapide (sous forme de
script commenté) pour un nouveau membre de l'équipe qui rejoint le
projet. L'environnement cible est Ubuntu 22.04. Le projet utilise
une API Node.js (version 20), une base de données PostgreSQL dans
Docker, et des outils de déploiement Kubernetes (`kubectl`).

Rédigez un script qui installe : les utilitaires de base, Docker,
Node.js 20 via nvm, et `kubectl` (binaire précompilé depuis le site
officiel Kubernetes). Le script doit être idempotent et afficher un
récapitulatif des versions installées à la fin.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# setup-projet.sh
# Mise en place de l'environnement pour le projet XYZ
# Compatible : Ubuntu 22.04 LTS
# Usage : bash setup-projet.sh

set -euo pipefail

# ---- Fonctions utilitaires ----
log()  { echo "[INFO] $1"; }
warn() { echo "[WARN] $1"; }
ok()   { echo "[OK]   $1"; }

is_installed() { command -v "$1" &>/dev/null; }

log "==================================================="
log "  Installation de l'environnement projet XYZ"
log "==================================================="
echo ""

# ---- 1. Utilitaires de base ----
log "1/4 - Installation des utilitaires de base..."

sudo apt update -q

PACKAGES="build-essential ca-certificates curl git gnupg jq tree unzip wget"
MISSING=""

for pkg in $PACKAGES; do
    if ! dpkg -s "$pkg" &>/dev/null 2>&1; then
        MISSING="$MISSING $pkg"
    fi
done

if [ -n "$MISSING" ]; then
    # shellcheck disable=SC2086
    sudo apt install -y $MISSING
    ok "Paquets installés :$MISSING"
else
    ok "Utilitaires de base déjà installés."
fi

# ---- 2. Docker ----
log ""
log "2/4 - Installation de Docker..."

if is_installed docker; then
    ok "Docker déjà installé : $(docker --version)"
else
    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
        | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    sudo chmod a+r /etc/apt/keyrings/docker.gpg

    echo \
        "deb [arch=$(dpkg --print-architecture) \
        signed-by=/etc/apt/keyrings/docker.gpg] \
        https://download.docker.com/linux/ubuntu \
        $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
        | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

    sudo apt update -q
    sudo apt install -y \
        docker-ce \
        docker-ce-cli \
        containerd.io \
        docker-buildx-plugin \
        docker-compose-plugin

    sudo usermod -aG docker "$USER"
    sudo systemctl enable docker --quiet
    sudo systemctl start docker

    ok "Docker installé : $(docker --version)"
    warn "Déconnectez-vous pour activer le groupe docker."
fi

# ---- 3. Node.js 20 via nvm ----
log ""
log "3/4 - Installation de Node.js 20 via nvm..."

export NVM_DIR="$HOME/.nvm"

if [ ! -d "$NVM_DIR" ]; then
    curl -o- \
        https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh \
        | bash
fi

[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

if nvm list | grep -q "v20"; then
    nvm use 20 --silent
    ok "Node.js 20 déjà installé : $(node --version)"
else
    nvm install 20
    nvm alias default 20
    ok "Node.js installé : $(node --version)"
fi

# ---- 4. kubectl ----
log ""
log "4/4 - Installation de kubectl..."

if is_installed kubectl; then
    ok "kubectl déjà installé : $(kubectl version --client --short 2>/dev/null)"
else
    KUBECTL_VERSION=$(curl -Ls \
        https://dl.k8s.io/release/stable.txt)

    curl -LO \
        "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl"

    sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
    rm kubectl

    ok "kubectl installé : $(kubectl version --client --short 2>/dev/null)"
fi

# ---- Récapitulatif ----
echo ""
log "==================================================="
log "  Récapitulatif des versions installées"
log "==================================================="
echo "  Git         : $(git --version)"
echo "  Docker      : $(docker --version)"
echo "  Docker Comp : $(docker compose version)"
echo "  Node.js     : $(node --version)"
echo "  npm         : $(npm --version)"
echo "  kubectl     : $(kubectl version --client --short 2>/dev/null)"
echo ""
log "Script terminé. Lancez : source ~/.bashrc"
```

## Conclusion de la partie

Équiper un environnement de développement professionnel est un art qui
s'acquiert avec l'expérience. L'objectif n'est pas d'installer le plus
de choses possible, mais de disposer exactement des outils nécessaires
au projet, installés de façon propre, documentée et reproductible.

Un script de provisioning bien écrit vaut bien plus qu'un long document
"Comment configurer son poste" : il est exécutable, versionnable dans
Git, et garantit que tous les membres de l'équipe travaillent dans le
même environnement. C'est une forme d'infrastructure-as-code accessible
immédiatement, sans avoir besoin d'apprendre des outils plus complexes
comme Ansible ou Terraform.
