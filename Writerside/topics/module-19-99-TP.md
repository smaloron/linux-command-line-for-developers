# TP : Atelier productivité terminal — optimiser son environnement de travail

## Introduction

### Contexte du TP

Vous venez d'intégrer une startup en tant que développeur full-stack. Votre
premier jour commence par une mauvaise nouvelle : le développeur que vous
remplacez a laissé son poste de travail dans un état minimum — aucune
configuration personnalisée, historique non configuré, aucun outil de
productivité installé.

Votre responsable technique vous donne deux heures pour prendre en main
votre environnement de travail et montrer que vous êtes opérationnel.
La bonne nouvelle : vous avez les droits `sudo` sur la machine de
développement.

À la fin de ce TP, votre terminal sera configuré de manière professionnelle,
avec les outils modernes installés, un `tmux` opérationnel, et un script
de configuration qui vous permettra de reproduire ce setup sur n'importe
quelle machine en moins de dix minutes.

### Objectifs du TP

1. Configurer l'historique Bash de manière professionnelle
2. Installer et configurer `tmux` pour un usage quotidien
3. Installer les outils modernes (`bat`, `ripgrep`, `fd`, `fzf`)
4. Écrire des alias et fonctions utiles dans `~/.bashrc`
5. Créer un script de setup automatisé et réutilisable

### Durée estimée

2h30 à 3h

### Prérequis techniques

- Machine Linux avec Ubuntu 22.04 ou supérieur (ou WSL 2)
- Droits `sudo`
- Connexion internet
- Connaissances des modules précédents (shell, scripting Bash)

---

## Étape 1 : Audit de l'environnement existant

Avant de modifier quoi que ce soit, vous allez faire un état des lieux.
Cette habitude professionnelle vous évitera de casser ce qui fonctionnait.

### 1.1 Audit du shell et de l'historique

```bash
# Vérifier le shell actif
echo $SHELL

# Vérifier la version de Bash
bash --version

# Consulter la configuration actuelle de l'historique
echo "HISTSIZE=$HISTSIZE"
echo "HISTFILESIZE=$HISTFILESIZE"
echo "HISTCONTROL=$HISTCONTROL"

# Combien d'entrées dans l'historique actuel ?
history | wc -l

# Voir les 10 dernières commandes
history 10
```

### 1.2 Audit des outils disponibles

```bash
# Vérifier quels outils modernes sont déjà installés
for tool in bat batcat rg fd fdfind fzf tmux zoxide eza exa; do
    if command -v "$tool" &>/dev/null; then
        echo "[OK] $tool : $(command -v $tool)"
    else
        echo "[--] $tool : non installé"
    fi
done
```

Notez les outils manquants. Vous les installerez à l'étape 2.

### 1.3 Audit de la configuration shell

```bash
# Afficher le contenu actuel de ~/.bashrc
cat ~/.bashrc

# Y a-t-il des alias définis ?
alias

# Y a-t-il un ~/.tmux.conf ?
ls -la ~/.tmux.conf 2>/dev/null || echo "Pas de .tmux.conf"
```

---

## Étape 2 : Installation des outils

Vous allez installer les outils manquants identifiés à l'étape 1.

### 2.1 Outils modernes via apt

```bash
# Mettre à jour la liste des paquets
sudo apt update

# Installer les outils disponibles dans les dépôts Ubuntu
sudo apt install -y \
    bat \
    ripgrep \
    fd-find \
    fzf \
    tmux \
    tree \
    htop \
    jq
```

### 2.2 Vérification post-installation

```bash
# bat s'appelle parfois batcat sur Ubuntu 22.04
which batcat || which bat

# fd s'appelle fdfind sur Ubuntu 22.04
which fdfind || which fd

# Tester rg
rg --version

# Tester fzf
fzf --version
```

### 2.3 Résoudre les problèmes de noms

Sur Ubuntu, certains paquets ont des noms de commandes différents pour
éviter les conflits. Vous allez créer des liens symboliques :

```bash
# Créer le répertoire ~/bin si inexistant
mkdir -p ~/bin

# Créer des liens symboliques pour les commandes renommées
[ -f "$(which batcat)" ] && ln -sf "$(which batcat)" ~/bin/bat
[ -f "$(which fdfind)" ] && ln -sf "$(which fdfind)" ~/bin/fd

# Vérifier que ~/bin est dans le PATH
echo $PATH | grep -q "$HOME/bin" || \
    echo "Ajouter ~/bin au PATH dans ~/.bashrc"
```

---

## Étape 3 : Configuration de l'environnement

C'est l'étape centrale. Vous allez construire votre configuration
personnelle. Créez d'abord une sauvegarde :

```bash
# Sauvegarder la configuration existante
cp ~/.bashrc ~/.bashrc.backup.$(date +%Y%m%d)
```

### 3.1 Configuration de l'historique

Ajoutez ces lignes dans votre `~/.bashrc` :

```bash
cat >> ~/.bashrc << 'EOF'

# === Configuration de l'historique ===
export HISTSIZE=10000
export HISTFILESIZE=20000
export HISTCONTROL=ignoreboth
export HISTTIMEFORMAT="%Y-%m-%d %H:%M:%S "
shopt -s histappend
PROMPT_COMMAND="history -a; $PROMPT_COMMAND"

EOF
```

L'option `PROMPT_COMMAND="history -a"` force la sauvegarde de l'historique
après chaque commande. Ainsi, si vous avez plusieurs terminaux ouverts, les
commandes de chacun sont immédiatement disponibles dans les autres.

### 3.2 Configuration du PATH et des alias

```bash
cat >> ~/.bashrc << 'EOF'

# === PATH ===
export PATH="$HOME/bin:$PATH"

# === Alias essentiels ===
# Navigation
alias ll='ls -lah'
alias la='ls -A'
alias ..='cd ..'
alias ...='cd ../..'

# Outils modernes (si disponibles)
command -v bat   &>/dev/null && alias cat='bat --pager=never'
command -v eza   &>/dev/null && alias ls='eza'
command -v fd    &>/dev/null || \
command -v fdfind &>/dev/null && alias fd='fdfind'

# Git
alias gs='git status'
alias ga='git add'
alias gc='git commit'
alias gp='git push'
alias gl='git log --oneline --graph --all'

# Docker
alias dc='docker compose'
alias dps='docker ps --format \
    "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dlog='docker logs -f'

# Sécurité
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'

EOF
```

### 3.3 Fonctions utiles

```bash
cat >> ~/.bashrc << 'EOF'

# === Fonctions ===

# Créer un répertoire et y naviguer
mkcd() {
    mkdir -p "$1" && cd "$1"
}

# Chercher dans l'historique
hgrep() {
    history | grep "$1"
}

# Extraire n'importe quelle archive
extract() {
    case "$1" in
        *.tar.gz|*.tgz)  tar -xzf "$1"  ;;
        *.tar.bz2|*.tbz) tar -xjf "$1"  ;;
        *.tar.xz)        tar -xJf "$1"  ;;
        *.tar)           tar -xf  "$1"  ;;
        *.zip)           unzip    "$1"  ;;
        *.gz)            gunzip   "$1"  ;;
        *.bz2)           bunzip2  "$1"  ;;
        *.xz)            unxz     "$1"  ;;
        *)
            echo "Format non supporté : $1" >&2
            return 1
            ;;
    esac
}

# Résumé rapide de l'état du système
sysinfo() {
    echo "=== Charge ==="
    uptime
    echo ""
    echo "=== Mémoire ==="
    free -h
    echo ""
    echo "=== Disque ==="
    df -h /
}

EOF
```

### 3.4 Intégration de fzf

```bash
cat >> ~/.bashrc << 'EOF'

# === Intégration fzf ===
if [ -f /usr/share/doc/fzf/examples/key-bindings.bash ]; then
    source /usr/share/doc/fzf/examples/key-bindings.bash
fi
if [ -f /usr/share/bash-completion/completions/fzf ]; then
    source /usr/share/bash-completion/completions/fzf
fi

# Configuration fzf : aperçu avec bat
export FZF_DEFAULT_OPTS='--height 40% --layout=reverse --border'
if command -v bat &>/dev/null; then
    export FZF_CTRL_T_OPTS="--preview 'bat --color=always {}'"
fi

EOF
```

### 3.5 Configuration de tmux

```bash
cat > ~/.tmux.conf << 'EOF'
# Touche préfixe : Ctrl+A
unbind C-b
set-option -g prefix C-a
bind-key C-a send-prefix

# Activer la souris
set -g mouse on

# Numérotation à partir de 1
set -g base-index 1
setw -g pane-base-index 1

# Historique étendu
set -g history-limit 50000

# Recharger la configuration
bind r source-file ~/.tmux.conf \; \
    display-message "Config rechargée !"

# Barre de statut
set -g status-left "[#S] "
set -g status-right " %H:%M %d/%m "
set -g status-style bg=colour235,fg=colour250

# Navigation entre les panneaux avec Alt+flèches
bind -n M-Left select-pane -L
bind -n M-Right select-pane -R
bind -n M-Up select-pane -U
bind -n M-Down select-pane -D

EOF
```

---

## Étape 4 : Vérification et test de la configuration

### 4.1 Recharger la configuration

```bash
source ~/.bashrc
```

### 4.2 Tester les alias et fonctions

```bash
# Tester les alias de navigation
ll
gs      # doit retourner "not a git repository" ou l'état git

# Tester mkcd
mkcd /tmp/test-tp-module19
pwd     # doit afficher /tmp/test-tp-module19
cd ~

# Tester extract (créer une archive de test d'abord)
tar -czf /tmp/test.tar.gz /etc/hosts
extract /tmp/test.tar.gz   # doit extraire dans le répertoire courant

# Tester sysinfo
sysinfo

# Tester hgrep
hgrep "tar"
```

### 4.3 Tester fzf

```bash
# Ctrl+R : recherche dans l'historique (doit être interactive)

# Ctrl+T : sélection de fichier interactive

# Tester directement
ls /etc | fzf
```

### 4.4 Tester tmux

```bash
# Créer une session de test
tmux new -s test

# Dans la session :
# Ctrl+A, % pour diviser verticalement
# Ctrl+A, " pour diviser horizontalement
# Alt+flèches pour naviguer
# Ctrl+A, d pour se détacher

# Vérifier que la session persiste
tmux ls

# Se rattacher
tmux attach -t test
```

---

## Étape 5 : Script de setup automatisé

La dernière étape consiste à packager tout ce travail dans un script
réutilisable. Ainsi, si vous changez de machine ou configurez un nouveau
serveur, vous pouvez reproduire votre environnement en une commande.

Créez le fichier `~/setup-env.sh` :

```bash
#!/bin/bash

set -euo pipefail

# ============================================================
# Script de configuration de l'environnement de développement
# Usage : bash setup-env.sh
# ============================================================

readonly BASHRC="$HOME/.bashrc"
readonly TMUX_CONF="$HOME/.tmux.conf"
readonly BIN_DIR="$HOME/bin"

info() { echo "[INFO] $*"; }
success() { echo "[OK]   $*"; }
warning() { echo "[WARN] $*"; }

# --- Installation des paquets ---
install_packages() {
    info "Mise à jour des paquets..."
    sudo apt update -q

    local packages=(
        bat ripgrep fd-find fzf tmux tree htop jq
    )

    info "Installation des outils..."
    sudo apt install -y "${packages[@]}"
    success "Paquets installés"
}

# --- Création des liens symboliques ---
create_symlinks() {
    mkdir -p "$BIN_DIR"

    if command -v batcat &>/dev/null && ! command -v bat &>/dev/null; then
        ln -sf "$(which batcat)" "$BIN_DIR/bat"
        success "Lien bat créé"
    fi

    if command -v fdfind &>/dev/null && ! command -v fd &>/dev/null; then
        ln -sf "$(which fdfind)" "$BIN_DIR/fd"
        success "Lien fd créé"
    fi
}

# --- Configuration de .bashrc ---
configure_bashrc() {
    # Sauvegarde
    cp "$BASHRC" "$BASHRC.backup.$(date +%Y%m%d)" 2>/dev/null || true

    # Vérifier si déjà configuré
    if grep -q "=== Configuration de l'historique ===" "$BASHRC" 2>/dev/null
    then
        warning ".bashrc déjà configuré, ignoré"
        return
    fi

    cat >> "$BASHRC" << 'BASHRC_EOF'

# === Configuration de l'historique ===
export HISTSIZE=10000
export HISTFILESIZE=20000
export HISTCONTROL=ignoreboth
shopt -s histappend

# === PATH ===
export PATH="$HOME/bin:$PATH"

# === Alias essentiels ===
alias ll='ls -lah'
alias ..='cd ..'
alias gs='git status'
alias dc='docker compose'
command -v bat &>/dev/null && alias cat='bat --pager=never'

# === Fonctions ===
mkcd() { mkdir -p "$1" && cd "$1"; }

BASHRC_EOF

    success ".bashrc configuré"
}

# --- Configuration de tmux ---
configure_tmux() {
    if [ -f "$TMUX_CONF" ]; then
        warning "~/.tmux.conf existe déjà, ignoré"
        return
    fi

    cat > "$TMUX_CONF" << 'TMUX_EOF'
unbind C-b
set-option -g prefix C-a
bind-key C-a send-prefix
set -g mouse on
set -g base-index 1
set -g history-limit 50000
bind r source-file ~/.tmux.conf \; display-message "Rechargé !"
TMUX_EOF

    success "~/.tmux.conf créé"
}

# --- Main ---
main() {
    info "Démarrage de la configuration..."
    install_packages
    create_symlinks
    configure_bashrc
    configure_tmux
    info "Rechargez votre shell : source ~/.bashrc"
    success "Configuration terminée !"
}

main "$@"
```

```bash
# Rendre le script exécutable
chmod +x ~/setup-env.sh

# Vérifier sa syntaxe
bash -n ~/setup-env.sh && echo "Syntaxe OK"
```

---

## Correction du TP {collapsible="true"}

### Points de validation

L'objectif de ce TP est autant le résultat que le processus. Voici les
points de vérification pour valider votre travail.

**Étape 1 — Audit** :

```bash
# Vérification de l'audit des outils
for tool in bat rg fd fzf tmux; do
    command -v "$tool" &>/dev/null && \
        echo "[OK] $tool" || echo "[KO] $tool"
done
```

**Étape 2 — Installation** :

```bash
# Tous ces outils doivent répondre sans erreur
bat --version
rg --version
fd --version
fzf --version
tmux -V
```

**Étape 3 — Configuration** : les sections suivantes doivent être
présentes dans `~/.bashrc` :

```bash
grep -c "HISTSIZE" ~/.bashrc
grep -c "mkcd" ~/.bashrc
grep -c "fzf" ~/.bashrc
# Chaque grep doit retourner au moins 1
```

**Étape 5 — Script de setup** :

```bash
# Tester la syntaxe
bash -n ~/setup-env.sh
echo "Code de retour : $?"
# Doit retourner 0

# Vérifier les droits
ls -l ~/setup-env.sh
# Doit afficher -rwxr-xr-x ou similaire (x présent)
```

### Conseils pour améliorer le script

Le script fourni est un point de départ. Voici des améliorations possibles
pour aller plus loin :

```bash
# Vérifier que le script tourne sur Debian/Ubuntu
if ! command -v apt &>/dev/null; then
    echo "Erreur : ce script nécessite apt (Debian/Ubuntu)" >&2
    exit 1
fi

# Ajouter une option --dry-run pour simuler sans modifier
if [ "${1:-}" = "--dry-run" ]; then
    echo "Mode simulation : aucune modification effectuée"
    exit 0
fi

# Journaliser l'exécution
exec > >(tee -a ~/setup-env.log) 2>&1
echo "=== $(date) ==="
```

Ces améliorations font de votre script un outil robuste, utilisable en
confiance sur n'importe quelle machine.
