# TP : Automatiser la mise en place d'un environnement de développement

## Introduction

### Contexte du TP

Vous venez d'intégrer la société **DevStack SARL** en tant que
Concepteur Développeur d'Applications. L'équipe technique souffre d'un
problème récurrent : chaque nouveau développeur passe une à deux journées
à configurer son poste de travail, en suivant un document Word qui n'est
plus à jour depuis six mois. Certains outils manquent, les versions
diffèrent d'un poste à l'autre, et des bugs inexplicables surgissent
en local alors que tout fonctionne en production.

Votre manager vous confie une mission : remplacer ce document Word par
un script de provisioning automatisé, idempotent et documenté. Ce script
devra installer l'ensemble de la stack technique de l'équipe sur Ubuntu
22.04, être exécutable plusieurs fois sans effet de bord, et produire
un rapport de vérification en fin d'exécution.

La stack technique de DevStack SARL comprend :

- Les utilitaires système de base (git, curl, jq, tree, htop...)
- Docker Engine et Docker Compose (pour l'environnement local)
- Node.js 20 via nvm (pour les services backend TypeScript)
- Python 3.11 via pyenv (pour les scripts de données et l'IA)
- GitHub CLI (`gh`) pour l'intégration avec les dépôts de l'entreprise
- Des alias et configurations shell pour harmoniser l'expérience

### Objectifs du TP

- Écrire un script Bash de provisioning complet, structuré et documenté
- Rendre le script idempotent (réexécutable sans effets de bord)
- Appliquer les bonnes pratiques : `set -euo pipefail`, fonctions
  utilitaires, messages de progression clairs
- Utiliser les trois méthodes d'installation : APT, gestionnaire de
  versions, dépôt tiers
- Produire un rapport de vérification des installations

### Durée estimée

3 à 4 heures

### Prérequis techniques

- Ubuntu 22.04 LTS (machine virtuelle, WSL 2, ou machine physique)
- Connexion internet
- Compte utilisateur avec droits sudo
- Notions de scripting Bash (Module 14)
- Modules 11-01, 11-02, 11-03 complétés

---

## Étape 1 : Mise en place de la structure du script

### 1.1 Créer le fichier et en définir la structure

Commencez par créer le fichier `setup.sh` et définir sa structure de
base. Un bon script de provisioning se lit comme un document : il a
une en-tête documentée, des fonctions claires, et une progression
logique.

```bash
mkdir -p ~/devstack-setup
cd ~/devstack-setup
touch setup.sh
chmod +x setup.sh
```

Ouvrez `setup.sh` et commencez par l'en-tête et les fonctions
utilitaires :

```bash
#!/bin/bash
# =============================================================================
# setup.sh — Script de provisioning DevStack SARL
# Système cible : Ubuntu 22.04 LTS
# Auteur : [Votre nom]
# Usage  : bash setup.sh
# =============================================================================

set -euo pipefail

# ---- Couleurs ----
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# ---- Fonctions utilitaires ----
log()     { echo -e "${BLUE}[INFO]${NC}  $1"; }
success() { echo -e "${GREEN}[OK]${NC}    $1"; }
warn()    { echo -e "${YELLOW}[WARN]${NC}  $1"; }
error()   { echo -e "${RED}[ERROR]${NC} $1"; exit 1; }

# Vérifie si une commande est disponible
is_installed() { command -v "$1" &>/dev/null; }

# Vérifie si un paquet APT est installé
apt_installed() { dpkg -s "$1" &>/dev/null 2>&1; }

# Affiche une section
section() {
    echo ""
    echo -e "${BLUE}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${NC}"
    echo -e "${BLUE}  $1${NC}"
    echo -e "${BLUE}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${NC}"
}
```

### 1.2 Ajouter le message d'accueil et les vérifications initiales

```bash
# ---- Message d'accueil ----
echo ""
echo -e "${GREEN}"
echo "  ██████╗ ███████╗██╗   ██╗███████╗████████╗ █████╗  ██████╗██╗  ██╗"
echo "  ██╔══██╗██╔════╝██║   ██║██╔════╝╚══██╔══╝██╔══██╗██╔════╝██║ ██╔╝"
echo "  ██║  ██║█████╗  ██║   ██║███████╗   ██║   ███████║██║     █████╔╝ "
echo "  ██║  ██║██╔══╝  ╚██╗ ██╔╝╚════██║   ██║   ██╔══██║██║     ██╔═██╗ "
echo "  ██████╔╝███████╗ ╚████╔╝ ███████║   ██║   ██║  ██║╚██████╗██║  ██╗"
echo -e "${NC}"
echo "  Script de provisioning — DevStack SARL"
echo ""

# ---- Vérifications initiales ----
log "Vérification du système..."

# Vérifier qu'on est sur Ubuntu
if ! grep -q "Ubuntu" /etc/os-release 2>/dev/null; then
    warn "Ce script est optimisé pour Ubuntu. Continuez à vos risques."
fi

# Vérifier les droits sudo
if ! sudo -n true 2>/dev/null; then
    log "Ce script nécessite des droits sudo. Veuillez entrer votre mot de passe."
fi
sudo true

success "Système vérifié."
```

**Questions de réflexion pour cette étape** :
- Pourquoi utiliser `set -euo pipefail` plutôt que `set -e` seul ?
- Quelle est la différence entre `is_installed` et `apt_installed` ?
- Pourquoi vérifier les droits `sudo` dès le début plutôt qu'attendre
  la première commande qui en a besoin ?

---

## Étape 2 : Installation des composants

### 2.1 Utilitaires système

Ajoutez une fonction pour installer les utilitaires de base de façon
idempotente. La fonction doit détecter les paquets déjà installés et
n'installer que ceux qui manquent.

```bash
install_base_tools() {
    section "Utilitaires système"

    local packages=(
        build-essential
        ca-certificates
        curl
        git
        gnupg
        htop
        jq
        less
        lsof
        net-tools
        openssh-client
        tree
        unzip
        vim
        wget
    )

    local to_install=()

    for pkg in "${packages[@]}"; do
        if apt_installed "$pkg"; then
            success "$pkg déjà installé."
        else
            to_install+=("$pkg")
        fi
    done

    if [ ${#to_install[@]} -eq 0 ]; then
        success "Tous les utilitaires de base sont déjà installés."
        return
    fi

    log "Installation de : ${to_install[*]}"
    sudo apt update -q
    sudo apt install -y "${to_install[@]}"

    success "Utilitaires installés."
}
```

### 2.2 Docker

Ajoutez une fonction `install_docker` qui :
- vérifie si Docker est déjà installé
- sinon, ajoute le dépôt officiel et installe Docker Engine et Compose
- ajoute l'utilisateur courant au groupe docker
- active et démarre le service

Référez-vous aux commandes de la partie 11-03. La fonction doit afficher
un message d'avertissement si l'utilisateur devra se déconnecter pour
activer le groupe docker.

### 2.3 Node.js via nvm

Ajoutez une fonction `install_nodejs` qui :
- vérifie si nvm est déjà présent (`$HOME/.nvm`)
- si absent, installe nvm via le script officiel
- charge nvm dans le script courant
- vérifie si Node.js 20 est installé, sinon l'installe
- définit Node.js 20 comme version par défaut

### 2.4 Python via pyenv

Ajoutez une fonction `install_python` qui :
- installe les dépendances de compilation nécessaires via APT
- installe pyenv si absent
- installe Python 3.11 si absent
- définit Python 3.11 comme version globale

### 2.5 GitHub CLI

Ajoutez une fonction `install_github_cli` qui utilise le dépôt APT
officiel de GitHub CLI pour installer `gh`.

---

## Étape 3 : Configuration du shell

### 3.1 Configurer le fichier ~/.bashrc

Ajoutez une fonction `configure_shell` qui ajoute les configurations
nécessaires dans `~/.bashrc`. La fonction doit être idempotente : elle
ne doit pas ajouter plusieurs fois la même configuration. Utilisez un
marqueur de section pour détecter si la configuration a déjà été ajoutée.

```bash
configure_shell() {
    section "Configuration du shell"

    local marker="# === DevStack SARL Setup ==="

    if grep -q "$marker" ~/.bashrc 2>/dev/null; then
        success "Configuration shell déjà présente dans ~/.bashrc."
        return
    fi

    log "Ajout des configurations dans ~/.bashrc..."

    cat >> ~/.bashrc << 'EOF'

# === DevStack SARL Setup ===

# nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

# Alias utiles
alias ll='ls -lah'
alias gs='git status'
alias gp='git pull'
alias dc='docker compose'
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'

# === Fin DevStack SARL Setup ===
EOF

    success "Configuration shell ajoutée."
}
```

---

## Étape 4 : Rapport de vérification

### 4.1 Écrire la fonction de rapport

La dernière étape du script doit produire un rapport clair sur l'état
de l'environnement. Ajoutez une fonction `print_report` qui :
- affiche un tableau des outils et leurs versions
- indique clairement ce qui est installé et ce qui ne l'est pas
- affiche les actions manuelles restantes à effectuer (rechargement
  du shell, déconnexion pour le groupe docker, etc.)

```bash
print_report() {
    section "Rapport d'installation"

    echo ""
    echo "  Outil              Version"
    echo "  ─────────────────────────────────────────"

    # Fonction interne pour afficher une ligne du rapport
    report_tool() {
        local name="$1"
        local cmd="$2"
        local version

        if is_installed "$cmd"; then
            version=$($cmd --version 2>&1 | head -1)
            printf "  %-18s %s\n" "[OK] $name" "$version"
        else
            printf "  %-18s %s\n" "[--] $name" "non installé"
        fi
    }

    report_tool "Git"        "git"
    report_tool "curl"       "curl"
    report_tool "jq"         "jq"
    report_tool "Docker"     "docker"
    report_tool "GitHub CLI" "gh"

    # Node.js via nvm (chargement nécessaire)
    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
    report_tool "Node.js" "node"
    report_tool "npm"     "npm"

    # Python via pyenv
    export PYENV_ROOT="$HOME/.pyenv"
    export PATH="$PYENV_ROOT/bin:$PATH"
    eval "$(pyenv init -)" 2>/dev/null || true
    report_tool "Python" "python"

    echo ""
    echo "  ─────────────────────────────────────────"
    echo ""
    warn "Actions manuelles requises :"
    echo "  1. Rechargez votre shell : source ~/.bashrc"
    echo "  2. Pour activer Docker sans sudo :"
    echo "     déconnectez-vous et reconnectez-vous, ou tapez : newgrp docker"
    echo "  3. Configurez Git si ce n'est pas fait :"
    echo "     git config --global user.name 'Votre Nom'"
    echo "     git config --global user.email 'votre@email.com'"
    echo "  4. Authentifiez GitHub CLI : gh auth login"
    echo ""
    success "Script terminé avec succès."
}
```

### 4.2 Assembler le script principal

À la fin de votre script, appelez les fonctions dans l'ordre logique :

```bash
# ---- Programme principal ----
install_base_tools
install_docker
install_nodejs
install_python
install_github_cli
configure_shell
print_report
```

---

## Correction du TP {collapsible="true"}

Voici la version complète et commentée du script `setup.sh` :

```bash
#!/bin/bash
# =============================================================================
# setup.sh — Script de provisioning DevStack SARL
# Système cible : Ubuntu 22.04 LTS
# Usage  : bash setup.sh
# =============================================================================

set -euo pipefail

# ---- Couleurs ----
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
BLUE='\033[0;34m'
NC='\033[0m'

# ---- Fonctions utilitaires ----
log()     { echo -e "${BLUE}[INFO]${NC}  $1"; }
success() { echo -e "${GREEN}[OK]${NC}    $1"; }
warn()    { echo -e "${YELLOW}[WARN]${NC}  $1"; }

is_installed() { command -v "$1" &>/dev/null; }
apt_installed() { dpkg -s "$1" &>/dev/null 2>&1; }

section() {
    echo ""
    echo -e "${BLUE}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${NC}"
    echo -e "${BLUE}  $1${NC}"
    echo -e "${BLUE}━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━${NC}"
}

# ---- Vérification sudo ----
log "Vérification des droits sudo..."
sudo true
success "Droits sudo confirmés."

# ============================================================
# 1. Utilitaires système
# ============================================================
install_base_tools() {
    section "Utilitaires système"
    sudo apt update -q

    local packages=(
        build-essential ca-certificates curl git gnupg
        htop jq less lsof net-tools openssh-client
        tree unzip vim wget
    )
    local to_install=()

    for pkg in "${packages[@]}"; do
        if ! apt_installed "$pkg"; then
            to_install+=("$pkg")
        fi
    done

    if [ ${#to_install[@]} -eq 0 ]; then
        success "Tous les utilitaires de base sont déjà installés."
    else
        log "Installation de : ${to_install[*]}"
        sudo apt install -y "${to_install[@]}"
        success "Utilitaires installés."
    fi
}

# ============================================================
# 2. Docker
# ============================================================
install_docker() {
    section "Docker Engine et Docker Compose"

    if is_installed docker; then
        success "Docker déjà installé : $(docker --version)"
        return
    fi

    log "Ajout du dépôt officiel Docker..."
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

    success "Docker installé : $(docker --version)"
    warn "Déconnexion requise pour activer le groupe docker."
}

# ============================================================
# 3. Node.js via nvm
# ============================================================
install_nodejs() {
    section "Node.js 20 via nvm"

    export NVM_DIR="$HOME/.nvm"

    if [ ! -d "$NVM_DIR" ]; then
        log "Installation de nvm..."
        curl -o- \
            https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.7/install.sh \
            | bash
    fi

    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"

    if nvm list 2>/dev/null | grep -q "v20"; then
        nvm use 20 --silent
        success "Node.js 20 déjà installé : $(node --version)"
    else
        log "Installation de Node.js 20..."
        nvm install 20
        nvm alias default 20
        success "Node.js installé : $(node --version)"
    fi
}

# ============================================================
# 4. Python via pyenv
# ============================================================
install_python() {
    section "Python 3.11 via pyenv"

    # Dépendances de compilation
    local deps=(
        build-essential libbz2-dev libffi-dev liblzma-dev
        libreadline-dev libsqlite3-dev libssl-dev zlib1g-dev
    )
    sudo apt install -y "${deps[@]}"

    export PYENV_ROOT="$HOME/.pyenv"
    export PATH="$PYENV_ROOT/bin:$PATH"

    if [ ! -d "$PYENV_ROOT" ]; then
        log "Installation de pyenv..."
        curl https://pyenv.run | bash
        eval "$(pyenv init -)"
    else
        eval "$(pyenv init -)"
        success "pyenv déjà installé."
    fi

    if pyenv versions 2>/dev/null | grep -q "3.11"; then
        pyenv global 3.11.8 2>/dev/null || true
        success "Python 3.11 déjà installé : $(python --version)"
    else
        log "Installation de Python 3.11..."
        pyenv install 3.11.8
        pyenv global 3.11.8
        success "Python installé : $(python --version)"
    fi
}

# ============================================================
# 5. GitHub CLI
# ============================================================
install_github_cli() {
    section "GitHub CLI"

    if is_installed gh; then
        success "GitHub CLI déjà installé : $(gh --version | head -1)"
        return
    fi

    log "Ajout du dépôt GitHub CLI..."
    curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg \
        | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg

    sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg

    echo "deb [arch=$(dpkg --print-architecture) \
signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] \
https://cli.github.com/packages stable main" \
        | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null

    sudo apt update -q
    sudo apt install -y gh

    success "GitHub CLI installé : $(gh --version | head -1)"
}

# ============================================================
# 6. Configuration du shell
# ============================================================
configure_shell() {
    section "Configuration du shell"

    local marker="# === DevStack SARL Setup ==="

    if grep -q "$marker" ~/.bashrc 2>/dev/null; then
        success "Configuration shell déjà présente."
        return
    fi

    cat >> ~/.bashrc << 'EOF'

# === DevStack SARL Setup ===

# nvm
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# pyenv
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"

# Alias DevStack
alias ll='ls -lah'
alias gs='git status'
alias gp='git pull'
alias dc='docker compose'
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'

# === Fin DevStack SARL Setup ===
EOF

    success "Configuration shell ajoutée dans ~/.bashrc."
}

# ============================================================
# 7. Rapport final
# ============================================================
print_report() {
    section "Rapport d'installation"
    echo ""

    report_tool() {
        local name="$1"
        local cmd="$2"
        if is_installed "$cmd"; then
            local version
            version=$($cmd --version 2>&1 | head -1)
            printf "  ${GREEN}[OK]${NC} %-14s %s\n" "$name" "$version"
        else
            printf "  ${YELLOW}[--]${NC} %-14s %s\n" \
                "$name" "non installé"
        fi
    }

    report_tool "git"    "git"
    report_tool "curl"   "curl"
    report_tool "jq"     "jq"
    report_tool "docker" "docker"
    report_tool "gh"     "gh"

    export NVM_DIR="$HOME/.nvm"
    [ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
    report_tool "node" "node"
    report_tool "npm"  "npm"

    export PYENV_ROOT="$HOME/.pyenv"
    export PATH="$PYENV_ROOT/bin:$PATH"
    eval "$(pyenv init -)" 2>/dev/null || true
    report_tool "python" "python"

    echo ""
    warn "Actions manuelles requises :"
    echo "  source ~/.bashrc     # Recharger la configuration"
    echo "  newgrp docker        # Activer Docker sans sudo (session courante)"
    echo "  gh auth login        # Authentifier GitHub CLI"
    echo "  git config --global user.name  'Votre Nom'"
    echo "  git config --global user.email 'votre@email.com'"
    echo ""
    success "Script terminé avec succès !"
}

# ============================================================
# Programme principal
# ============================================================
install_base_tools
install_docker
install_nodejs
install_python
install_github_cli
configure_shell
print_report
```

**Points clés de ce script** :

L'idempotence est assurée à chaque étape : chaque fonction vérifie
si l'outil est déjà installé avant de lancer l'installation. Cela
permet de relancer le script en cours de route en cas d'erreur, ou
de l'exécuter sur une machine déjà partiellement configurée.

Le marqueur dans `~/.bashrc` évite les doublons de configuration.
Sans cette précaution, chaque exécution du script ajouterait des
lignes en double, rendant le fichier illisible.

Les fonctions `is_installed` et `apt_installed` sont deux méthodes
complémentaires : la première vérifie si une commande est dans le
PATH, la seconde si un paquet APT est enregistré dans la base dpkg.
Certains outils installés hors APT (comme Docker) nécessitent la
première méthode.
