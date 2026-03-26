# Atelier 5 — Écrire des scripts Bash

## Introduction

Vous gérez l'infrastructure de développement de votre équipe. Chaque
semaine, les mêmes tâches se répètent : lancer les tests, déployer sur
staging, faire un backup de la base de données, vérifier que les services
fonctionnent. À chaque fois, vous tapez les mêmes commandes, dans le même
ordre, avec le risque d'en oublier une.

Un développeur efficace automatise. L'automatisation commence par quelques
scripts Bash bien écrits. Ces scripts ne sont pas de simples suites de
commandes : ils gèrent les erreurs, informent l'opérateur, et s'adaptent
à leur environnement.

Cet atelier vous fait écrire trois scripts réalistes, du plus simple au
plus complexe : un script de setup d'environnement, un script de déploiement,
et un script de backup avec rotation.

### Objectifs de l'atelier

- Écrire des scripts Bash robustes avec gestion des erreurs
- Utiliser les variables, les conditions et les boucles en situation réelle
- Implémenter une rotation de sauvegardes
- Rendre les scripts configurables et réutilisables

### Durée estimée

2h30

### Prérequis techniques

- Maîtrise du module 14 (Scripting Bash)
- Un environnement Linux avec `bash`, `git` (optionnel), `tar`

---

## Étape 1 : Bonnes pratiques avant d'écrire la première ligne

### 1.1 L'en-tête obligatoire

Tout script Bash professionnel commence par ces trois lignes :

```bash
#!/bin/bash
set -euo pipefail

# Description courte du script
# Auteur : Votre Nom
# Date : $(date '+%Y-%m-%d')
```

Ce que fait `set -euo pipefail` :
- `-e` : stoppe le script dès qu'une commande échoue
- `-u` : stoppe le script si une variable non définie est utilisée
- `-o pipefail` : propage les erreurs dans les pipes

Sans ces options, un script peut continuer à s'exécuter après une erreur
silencieuse, avec des conséquences imprévisibles.

### 1.2 Journalisation minimale

```bash
# Préparer le répertoire de travail
mkdir -p ~/atelier-05/scripts ~/atelier-05/logs

# Fonctions de log réutilisables
cat > ~/atelier-05/scripts/_utils.sh << 'EOF'
#!/bin/bash
# Fonctions utilitaires partagées entre les scripts

LOG_FILE="${LOG_FILE:-/tmp/scripts.log}"

log_info() {
    local message="$1"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [INFO]  $message" \
        | tee -a "$LOG_FILE"
}

log_warn() {
    local message="$1"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [WARN]  $message" \
        | tee -a "$LOG_FILE" >&2
}

log_error() {
    local message="$1"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [ERROR] $message" \
        | tee -a "$LOG_FILE" >&2
}

log_success() {
    local message="$1"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [OK]    $message" \
        | tee -a "$LOG_FILE"
}
EOF
```

---

## Étape 2 : Script de setup d'environnement

Ce script installe et configure un environnement de développement Node.js
sur un nouveau serveur Ubuntu.

### 2.1 Écrire le script

```bash
cat > ~/atelier-05/scripts/setup_env.sh << 'EOF'
#!/bin/bash
set -euo pipefail

# ==========================================================
# setup_env.sh — Configure un environnement de dev Node.js
# ==========================================================

# Importer les utilitaires de log
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/_utils.sh"

# -- Configuration ------------------------------------------
NODE_VERSION="20"
APP_USER="${1:-deploy}"  # Premier argument ou "deploy" par défaut
APP_DIR="/srv/app"

# -- Fonctions ----------------------------------------------
check_root() {
    if [ "$(id -u)" -ne 0 ]; then
        log_error "Ce script doit être exécuté avec sudo."
        exit 1
    fi
}

install_packages() {
    log_info "Mise à jour du système..."
    apt-get update -qq
    log_info "Installation des paquets essentiels..."
    apt-get install -y -q \
        curl \
        git \
        build-essential \
        jq \
        htop \
        tree
    log_success "Paquets installés."
}

install_nodejs() {
    if command -v node &>/dev/null; then
        local current_version
        current_version=$(node --version)
        log_warn "Node.js déjà installé : $current_version"
        return 0
    fi

    log_info "Installation de Node.js $NODE_VERSION..."
    curl -fsSL \
        "https://deb.nodesource.com/setup_${NODE_VERSION}.x" \
        | bash -
    apt-get install -y nodejs
    log_success "Node.js installé : $(node --version)"
}

create_app_user() {
    if id "$APP_USER" &>/dev/null; then
        log_warn "L'utilisateur '$APP_USER' existe déjà."
        return 0
    fi
    log_info "Création de l'utilisateur '$APP_USER'..."
    useradd -m -s /bin/bash "$APP_USER"
    log_success "Utilisateur '$APP_USER' créé."
}

setup_app_directory() {
    log_info "Création du répertoire applicatif '$APP_DIR'..."
    mkdir -p "$APP_DIR"
    chown -R "$APP_USER:$APP_USER" "$APP_DIR"
    chmod 755 "$APP_DIR"
    log_success "Répertoire '$APP_DIR' configuré."
}

configure_git() {
    log_info "Configuration de Git..."
    git config --system core.autocrlf false
    git config --system init.defaultBranch main
    log_success "Git configuré."
}

# -- Gestionnaire d'erreur ----------------------------------
on_error() {
    log_error "Le script a échoué à la ligne $1."
    log_error "Vérifiez les logs : $LOG_FILE"
    exit 1
}

trap 'on_error $LINENO' ERR

# -- Point d'entrée -----------------------------------------
main() {
    log_info "====== Démarrage du setup d'environnement ======"
    log_info "Utilisateur applicatif cible : $APP_USER"

    check_root
    install_packages
    install_nodejs
    create_app_user
    setup_app_directory
    configure_git

    log_success "===== Setup terminé avec succès ====="
    log_info "Prochaines étapes :"
    log_info "  1. Cloner le dépôt dans $APP_DIR"
    log_info "  2. Configurer les variables d'environnement"
    log_info "  3. Lancer : npm install && npm run build"
}

main "$@"
EOF

chmod +x ~/atelier-05/scripts/setup_env.sh
```

### 2.2 Analyser le script

Avant de l'exécuter, répondez à ces questions en lisant le code :

- Que se passe-t-il si le script est lancé sans `sudo` ?
- Que fait la ligne `APP_USER="${1:-deploy}"` ?
- Pourquoi utilise-t-on `command -v node &>/dev/null` plutôt que
  `which node` ?
- À quoi sert le `trap 'on_error $LINENO' ERR` ?

---

## Étape 3 : Script de déploiement

Ce script simule un déploiement : pull Git, installation des dépendances,
build, et redémarrage du service.

### 3.1 Préparer l'environnement simulé

```bash
# Créer un faux projet pour tester sans vrai serveur
mkdir -p ~/atelier-05/fake-app
cd ~/atelier-05/fake-app
git init
echo '{"name": "fake-app", "version": "1.0.0"}' > package.json
echo 'console.log("App démarrée");' > app.js
echo '# Fake App' > README.md
git add .
git commit -m "Initial commit"
```

### 3.2 Écrire le script de déploiement

```bash
cat > ~/atelier-05/scripts/deploy.sh << 'EOF'
#!/bin/bash
set -euo pipefail

# ==========================================================
# deploy.sh — Déploiement de l'application
# Usage : ./deploy.sh [staging|production]
# ==========================================================

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/_utils.sh"

# -- Configuration ------------------------------------------
ENVIRONMENT="${1:-staging}"
APP_DIR="${APP_DIR:-$HOME/atelier-05/fake-app}"
BRANCH="main"
SERVICE_NAME="fake-app"  # Nom du service systemd
TIMESTAMP=$(date '+%Y%m%d_%H%M%S')

# -- Validation ---------------------------------------------
validate_environment() {
    case "$ENVIRONMENT" in
        staging|production)
            log_info "Environnement : $ENVIRONMENT"
            ;;
        *)
            log_error \
                "Environnement invalide : '$ENVIRONMENT'."
            log_error "Valeurs acceptées : staging, production"
            exit 1
            ;;
    esac

    if [ ! -d "$APP_DIR" ]; then
        log_error "Répertoire applicatif introuvable : $APP_DIR"
        exit 1
    fi
}

# -- Étapes de déploiement ----------------------------------
pull_code() {
    log_info "Récupération du code (branche : $BRANCH)..."
    cd "$APP_DIR"

    # Vérifier qu'il n'y a pas de modifications non committées
    if ! git diff --quiet; then
        log_error "Des fichiers modifiés non committés existent."
        log_error "Annulez ou commitez avant de déployer."
        exit 1
    fi

    git fetch origin
    git checkout "$BRANCH"
    git pull origin "$BRANCH"

    local commit
    commit=$(git log --oneline -1)
    log_success "Code à jour. Commit : $commit"
}

install_dependencies() {
    log_info "Installation des dépendances..."
    cd "$APP_DIR"

    if [ -f "package.json" ]; then
        # npm ci est plus strict et reproductible que npm install
        npm install --silent 2>/dev/null \
            || log_warn "npm install sans lock file."
        log_success "Dépendances installées."
    else
        log_warn "Pas de package.json trouvé, étape ignorée."
    fi
}

build_app() {
    log_info "Build de l'application..."
    cd "$APP_DIR"

    # Vérifier si un script build est défini
    if node -e "require('./package.json').scripts.build" \
            &>/dev/null 2>&1; then
        npm run build
        log_success "Build réussi."
    else
        log_warn "Pas de script 'build', étape ignorée."
    fi
}

run_tests() {
    # En production, on vérifie les tests avant de redémarrer
    if [ "$ENVIRONMENT" = "production" ]; then
        log_info "Exécution des tests..."
        cd "$APP_DIR"
        if node -e "require('./package.json').scripts.test" \
                &>/dev/null 2>&1; then
            npm test
            log_success "Tests passés."
        else
            log_warn "Pas de script 'test', étape ignorée."
        fi
    fi
}

restart_service() {
    log_info "Redémarrage du service '$SERVICE_NAME'..."

    if systemctl is-active --quiet "$SERVICE_NAME" 2>/dev/null; then
        systemctl restart "$SERVICE_NAME"
        log_success "Service redémarré."
    else
        log_warn \
            "Service '$SERVICE_NAME' inactif ou introuvable."
        log_warn \
            "Démarrage manuel : node $APP_DIR/app.js"
    fi
}

notify_success() {
    log_success "=== Déploiement terminé ==="
    log_success "Environnement : $ENVIRONMENT"
    log_success "Heure         : $(date '+%H:%M:%S')"
    log_success "Commit        : $(cd "$APP_DIR" && git log --oneline -1)"
}

# -- Gestion d'erreur ---------------------------------------
on_deploy_error() {
    local line="$1"
    log_error "DÉPLOIEMENT ÉCHOUÉ à la ligne $line."
    log_error "Rollback nécessaire. Logs : $LOG_FILE"
    # Dans un vrai script, on déclencherait ici un rollback
    exit 1
}

trap 'on_deploy_error $LINENO' ERR

# -- Point d'entrée -----------------------------------------
main() {
    LOG_FILE="$HOME/atelier-05/logs/deploy_${TIMESTAMP}.log"
    log_info "=== Démarrage du déploiement ($ENVIRONMENT) ==="

    validate_environment
    pull_code
    install_dependencies
    build_app
    run_tests
    restart_service
    notify_success
}

main "$@"
EOF

chmod +x ~/atelier-05/scripts/deploy.sh
```

### 3.3 Tester le script

```bash
# Déploiement sur staging (sans vraie connexion réseau)
LOG_FILE=~/atelier-05/logs/test_deploy.log \
    bash ~/atelier-05/scripts/deploy.sh staging

# Voir les logs
cat ~/atelier-05/logs/test_deploy.log
```

---

## Étape 4 : Script de backup avec rotation

Ce script crée une sauvegarde compressée et conserve uniquement les N
dernières sauvegardes.

### 4.1 Écrire le script de backup

```bash
mkdir -p ~/atelier-05/backups

cat > ~/atelier-05/scripts/backup.sh << 'EOF'
#!/bin/bash
set -euo pipefail

# ==========================================================
# backup.sh — Sauvegarde avec rotation automatique
# Usage : ./backup.sh [source] [destination] [nb_a_garder]
# ==========================================================

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
source "$SCRIPT_DIR/_utils.sh"

# -- Configuration ------------------------------------------
SOURCE_DIR="${1:-$HOME/atelier-05/fake-app}"
BACKUP_DIR="${2:-$HOME/atelier-05/backups}"
MAX_BACKUPS="${3:-5}"
TIMESTAMP=$(date '+%Y%m%d_%H%M%S')
BACKUP_NAME="backup_${TIMESTAMP}.tar.gz"
LOG_FILE="$BACKUP_DIR/backup.log"

# -- Fonctions ----------------------------------------------
validate_inputs() {
    if [ ! -d "$SOURCE_DIR" ]; then
        log_error "Source introuvable : '$SOURCE_DIR'"
        exit 1
    fi

    mkdir -p "$BACKUP_DIR"

    if ! [[ "$MAX_BACKUPS" =~ ^[0-9]+$ ]] \
            || [ "$MAX_BACKUPS" -lt 1 ]; then
        log_error \
            "Nombre de backups invalide : '$MAX_BACKUPS'"
        exit 1
    fi
}

create_backup() {
    local backup_path="$BACKUP_DIR/$BACKUP_NAME"

    log_info "Création de la sauvegarde : $BACKUP_NAME"
    log_info "Source : $SOURCE_DIR"

    tar -czf "$backup_path" \
        --exclude="node_modules" \
        --exclude=".git" \
        --exclude="*.log" \
        -C "$(dirname "$SOURCE_DIR")" \
        "$(basename "$SOURCE_DIR")"

    local size
    size=$(du -sh "$backup_path" | cut -f1)
    log_success "Sauvegarde créée : $BACKUP_NAME ($size)"
}

rotate_backups() {
    log_info "Rotation des sauvegardes (max : $MAX_BACKUPS)..."

    # Lister les sauvegardes par date (les plus anciennes en premier)
    local backups
    mapfile -t backups < <(
        ls -t "$BACKUP_DIR"/backup_*.tar.gz 2>/dev/null
    )
    local count="${#backups[@]}"

    log_info "$count sauvegarde(s) présente(s)."

    if [ "$count" -le "$MAX_BACKUPS" ]; then
        log_info "Aucune rotation nécessaire."
        return 0
    fi

    # Supprimer les sauvegardes en trop (les plus anciennes)
    local to_delete=$(( count - MAX_BACKUPS ))
    log_info "Suppression de $to_delete sauvegarde(s) ancienne(s)."

    for ((i = MAX_BACKUPS; i < count; i++)); do
        log_info "  Suppression : $(basename "${backups[$i]}")"
        rm -f "${backups[$i]}"
    done

    log_success "Rotation terminée. $MAX_BACKUPS backup(s) conservé(s)."
}

show_summary() {
    log_info "=== Sauvegardes actuelles ==="
    ls -lh "$BACKUP_DIR"/backup_*.tar.gz 2>/dev/null \
        | awk '{print "  " $9, "(" $5 ")"}' \
        || log_warn "Aucune sauvegarde trouvée."
    log_info "Espace disque disponible :"
    df -h "$BACKUP_DIR" | tail -1 \
        | awk '{print "  Disponible: " $4 " sur " $2}'
}

# -- Point d'entrée -----------------------------------------
main() {
    log_info "=== Démarrage de la sauvegarde ==="
    validate_inputs
    create_backup
    rotate_backups
    show_summary
    log_success "=== Sauvegarde terminée ==="
}

main "$@"
EOF

chmod +x ~/atelier-05/scripts/backup.sh
```

### 4.2 Tester la rotation

```bash
# Lancer la sauvegarde 7 fois pour déclencher la rotation
# (MAX_BACKUPS=3 pour accélérer le test)
for i in $(seq 1 7); do
    echo "--- Sauvegarde $i ---"
    sleep 1  # Nécessaire pour avoir des timestamps différents
    bash ~/atelier-05/scripts/backup.sh \
        ~/atelier-05/fake-app \
        ~/atelier-05/backups \
        3
done

# Vérifier qu'il ne reste que 3 sauvegardes
ls ~/atelier-05/backups/backup_*.tar.gz | wc -l
```

---

## Étape 5 : Rendre les scripts configurables

### 5.1 Créer un fichier de configuration centralisé

```bash
cat > ~/atelier-05/scripts/config.sh << 'EOF'
#!/bin/bash
# Configuration centralisée pour tous les scripts

export APP_DIR="$HOME/atelier-05/fake-app"
export BACKUP_DIR="$HOME/atelier-05/backups"
export LOG_DIR="$HOME/atelier-05/logs"
export MAX_BACKUPS=5
export SERVICE_NAME="fake-app"
export DEPLOY_BRANCH="main"
EOF
```

```bash
# Sourcer la config dans un script
source ~/atelier-05/scripts/config.sh
bash ~/atelier-05/scripts/backup.sh
```

### 5.2 Vérification finale

```bash
# Vérifier les scripts avec ShellCheck (si installé)
# ShellCheck détecte les erreurs et mauvaises pratiques Bash
which shellcheck &>/dev/null && \
    shellcheck ~/atelier-05/scripts/*.sh \
    || echo "ShellCheck non installé. Installez avec : apt install shellcheck"
```

## Correction de l'atelier {collapsible="true"}

### Réponses aux questions de l'étape 2

**`APP_USER="${1:-deploy}"`** : utilise le premier argument passé au script.
Si aucun argument n'est fourni (`$1` est vide ou indéfini), utilise la valeur
par défaut `deploy`. Cette syntaxe de substitution de paramètre est l'une
des plus utiles de Bash.

**`command -v node &>/dev/null`** : `command -v` retourne le chemin d'une
commande si elle existe, et un code de retour non nul sinon. C'est la méthode
portable recommandée. `which` existe sur la plupart des systèmes mais n'est
pas garantie et son comportement varie.

**`trap 'on_error $LINENO' ERR`** : déclenche la fonction `on_error` dès
qu'une commande échoue (signal ERR). `$LINENO` contient le numéro de la
ligne courante au moment du déclenchement, ce qui facilite le diagnostic.

### Points d'amélioration possibles

Un vrai script de déploiement en production comporterait également : un
mécanisme de rollback automatique (garder la version précédente et revenir
dessus en cas d'échec), des notifications (Slack, email), une vérification
de l'état de l'application après redémarrage (health check avec `curl`),
et un verrou pour éviter deux déploiements simultanés.

## Conclusion de l'atelier

Vous disposez maintenant de scripts réutilisables que vous pouvez adapter
à vos projets réels. La clé d'un bon script Bash est sa robustesse : il doit
se comporter correctement dans les cas nominaux, mais aussi échouer
proprement (et lisiblement) quand quelque chose se passe mal. L'en-tête
`set -euo pipefail` et le `trap ERR` sont vos deux meilleurs alliés pour
cela.
