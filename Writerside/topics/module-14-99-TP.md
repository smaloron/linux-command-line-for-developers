# TP : Construire un système d'automatisation pour une application web

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe backend d'une startup qui développe
une API REST en Node.js. L'équipe est petite (trois développeurs)
et jusqu'à présent, les déploiements se faisaient manuellement :
connexion SSH au serveur, `git pull`, `npm install`, redémarrage
du service à la main. Trois fois par semaine, parfois tard le soir.

Le problème : deux semaines ont passé, et déjà trois incidents
se sont produits. Une fois, un développeur a oublié de relancer
le service après le pull. Une autre fois, le `npm install` a
échoué silencieusement à cause d'un problème réseau — personne
ne s'en est aperçu pendant deux heures. Et la semaine dernière,
un disque presque plein a provoqué un crash silencieux du serveur.

Le tech lead vous a confié une mission claire : automatiser tout
ça. Vous allez construire un système de trois scripts qui couvrent
les besoins de l'équipe :

- Un script de **déploiement** fiable, avec vérifications et rollback
- Un script de **sauvegarde** de la base de données avec rotation
- Un script de **monitoring** à planifier par cron

Ces trois scripts doivent être professionnels : commentés,
robustes, avec une gestion des erreurs sérieuse, et installables
en quelques commandes sur n'importe quel serveur Ubuntu.

### Objectifs du TP

- Écrire un script de déploiement complet utilisant fonctions,
  conditions, boucles et gestion des erreurs
- Implémenter une rotation de sauvegardes avec logique de rétention
- Créer un script de monitoring avec alertes et codes de retour
- Organiser des scripts en librairie réutilisable
- Installer et tester des scripts via cron

### Durée estimée

3 heures à 3 h 30

### Prérequis techniques

- Bash version 4+ (`bash --version`)
- Commandes disponibles : `git`, `curl`, `nc`, `tar`, `find`,
  `awk`, `sed`, `tee`, `crontab`
- Droits suffisants pour créer des répertoires dans `/opt/` et
  `/var/log/`
- Optionnel : `jq` pour le traitement JSON dans l'étape bonus

---

## Étape 1 : Créer la structure du projet

### 1.1 Initialiser les répertoires

Créez l'arborescence suivante pour votre projet d'automatisation :

```
~/scripts-automation/
├── lib/
│   └── common.sh       # Fonctions communes
├── bin/
│   ├── deploy.sh       # Script de déploiement
│   ├── backup.sh       # Script de sauvegarde
│   └── monitor.sh      # Script de monitoring
├── config/
│   └── settings.env    # Variables de configuration
└── logs/               # Répertoire des logs
```

Créez cette structure avec une seule commande `mkdir -p`.

Puis créez le fichier `config/settings.env` avec le contenu
suivant (adaptez les valeurs à votre environnement local) :

```bash
# config/settings.env
# Variables de configuration de l'automatisation

APP_NAME="mon-api"
APP_PORT="3000"
DEPLOY_DIR="/opt/mon-api"
REPO_URL="https://github.com/votre-org/mon-api.git"
LOG_DIR="${HOME}/scripts-automation/logs"
BACKUP_DIR="${HOME}/scripts-automation/backups"
MAX_BACKUPS=5
DISK_THRESHOLD=85
```

### 1.2 Créer la librairie commune

Créez `lib/common.sh` avec les fonctions suivantes :

- `log_info`, `log_warning`, `log_error`, `log_step` : fonctions
  de logging colorisées (si terminal) avec horodatage
- `check_command(cmd)` : vérifie qu'une commande est disponible,
  retourne 0 ou 1
- `ensure_dir(chemin)` : crée un répertoire si absent, retourne
  0 ou 1
- `send_alert(message)` : écrit dans un fichier d'alerte
- La librairie NE doit PAS contenir de logique métier, uniquement
  des utilitaires génériques

Vérifiez votre librairie en la sourcant dans un script de test :

```bash
#!/bin/bash
source ~/scripts-automation/lib/common.sh
log_info "Test de la librairie"
log_warning "Un avertissement de test"
log_error "Une erreur de test"
check_command "git" && log_info "git est disponible"
check_command "commande_inexistante" \
    || log_warning "commande_inexistante non trouvée"
```

---

## Étape 2 : Script de déploiement

### 2.1 Structure du script

Créez `bin/deploy.sh`. Le script doit :

**Vérifications préalables (fonction `preflight_checks`)** :
- Sourcer `lib/common.sh` et `config/settings.env`
- Vérifier les dépendances : `git`, `node`, `npm`
- Vérifier que `DEPLOY_DIR` et `LOG_DIR` existent (ou les créer)
- Vérifier l'espace disque disponible (utiliser `DISK_THRESHOLD`)

**Déploiement (fonction `deploy`)** :
- Cloner le repo si `DEPLOY_DIR` n'est pas un dépôt git, sinon
  faire `git pull`
- Capturer la version déployée (hash git court) pour le rapport
- Copier les sources dans un répertoire de travail temporaire
- Installer les dépendances (`npm install`)
- Lancer les tests (`npm test`) si un script `test` existe dans
  `package.json`

**Rollback (fonction `rollback`)** :
- Cette fonction est appelée par le `trap ERR`
- Elle doit afficher clairement que le déploiement a échoué et
  quelle action manuelle est requise

**Rapport (fonction `deploy_report`)** :
- Afficher un résumé : version déployée, heure, durée totale

### 2.2 Tester le script

Testez votre script avec une URL de dépôt Git accessible (vous
pouvez utiliser un dépôt public Node.js minimal sur GitHub).
Observez les logs produits dans `~/scripts-automation/logs/`.

Testez également le comportement en cas d'erreur : que se
passe-t-il si vous mettez une URL de dépôt invalide ?

---

## Étape 3 : Script de sauvegarde avec rotation

### 3.1 Créer `bin/backup.sh`

Ce script simule la sauvegarde d'une base de données PostgreSQL
(ou crée une archive d'un répertoire si PostgreSQL n'est pas
disponible) et applique une politique de rétention.

Le script doit :

**Fonction `create_backup()`** :
- Créer le répertoire `BACKUP_DIR` si absent
- Générer un nom de fichier horodaté :
  `${APP_NAME}_backup_YYYYMMDD_HHMMSS.tar.gz`
- Archiver le répertoire cible (ou créer un fichier factice
  avec des métadonnées si le répertoire source n'existe pas)
- Vérifier l'intégrité de l'archive avec `tar -tzf`
- Retourner le chemin de l'archive créée

**Fonction `rotate_backups()`** :
- Lister les archives existantes triées par date (du plus ancien)
- Supprimer les plus anciennes si le total dépasse `MAX_BACKUPS`
- Afficher un rapport : conservés, supprimés

**Rapport final** :
- Nom et taille de la nouvelle archive
- Nombre total d'archives après rotation
- Chemin du répertoire de sauvegarde

### 3.2 Simuler des sauvegardes

Exécutez le script cinq à six fois de suite (en modifiant
brièvement le timestamp si nécessaire pour créer plusieurs
fichiers distincts). Vérifiez que la rotation fonctionne
correctement en n'en conservant que `MAX_BACKUPS`.

---

## Étape 4 : Script de monitoring

### 4.1 Créer `bin/monitor.sh`

Ce script est conçu pour être lancé par cron toutes les 5 minutes.

**Important** : ce script ne doit PAS utiliser `set -e`, car
il doit continuer à vérifier tous les services même si l'un
d'eux échoue. En revanche, utilisez `set -uo pipefail`.

Le script doit effectuer les vérifications suivantes :

**Fonction `check_service_port(host, port, nom)`** :
- Utilise `nc -z -w 3` pour tester le port
- Retourne 0 si OK, 1 si KO
- Appelle `send_alert` en cas d'échec

**Fonction `check_http_endpoint(url, nom)`** :
- Utilise `curl` avec un timeout de 5 secondes
- Vérifie que le code HTTP est 200
- Retourne 0 ou 1

**Fonction `check_disk_space()`** :
- Vérifie l'utilisation de `/`
- Retourne 0, 1 (avertissement) ou 2 (critique)

**Fonction `check_process(nom_processus)`** :
- Vérifie qu'un processus tourne avec `pgrep`
- Retourne 0 ou 1

**Rapport final** :
- Nombre de checks OK / en échec
- Heure du dernier check (écrire dans un fichier
  `logs/last_check.txt`)
- Code de retour global : 0 si tous OK, 1 sinon

### 4.2 Planifier via cron

Ajoutez les entrées cron suivantes pour automatiser vos scripts :

```bash
crontab -e
```

Contenu à ajouter :

```
# Monitoring toutes les 5 minutes
*/5 * * * * /home/user/scripts-automation/bin/monitor.sh \
    >> /home/user/scripts-automation/logs/monitor.log 2>&1

# Sauvegarde chaque nuit à 2h00
0 2 * * * /home/user/scripts-automation/bin/backup.sh \
    >> /home/user/scripts-automation/logs/backup.log 2>&1
```

Vérifiez vos entrées cron avec `crontab -l`.

---

## Correction du TP {collapsible="true"}

### Correction étape 1.1 — Structure

```bash
mkdir -p ~/scripts-automation/{lib,bin,config,logs,backups}
```

### Correction étape 1.2 — lib/common.sh

```bash
#!/bin/bash
# lib/common.sh
# Librairie de fonctions utilitaires communes

# =============================================================
# Couleurs (désactivées si pas de terminal)
# =============================================================
if [ -t 1 ]; then
    RED='\033[0;31m'
    YELLOW='\033[0;33m'
    GREEN='\033[0;32m'
    BLUE='\033[0;34m'
    CYAN='\033[0;36m'
    NC='\033[0m'
else
    RED='' YELLOW='' GREEN='' BLUE='' CYAN='' NC=''
fi

# =============================================================
# Logging
# =============================================================
_log() {
    local color="$1"
    local level="$2"
    shift 2
    local timestamp
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo -e "${color}[${timestamp}] [${level}]${NC} $*"
}

log_info()    { _log "$GREEN"  "INFO   " "$@"; }
log_warning() { _log "$YELLOW" "WARNING" "$@" >&2; }
log_error()   { _log "$RED"    "ERROR  " "$@" >&2; }
log_step()    { echo -e "\n${CYAN}==> $*${NC}"; }
log_debug() {
    [ "${DEBUG:-0}" = "1" ] \
        && _log "$BLUE" "DEBUG  " "$@" >&2 || true
}

# =============================================================
# Utilitaires
# =============================================================
check_command() {
    local cmd="$1"
    if command -v "$cmd" &>/dev/null; then
        return 0
    else
        log_warning "Commande introuvable : $cmd"
        return 1
    fi
}

ensure_dir() {
    local dir="$1"
    if [ -d "$dir" ]; then
        return 0
    fi
    if mkdir -p "$dir"; then
        log_info "Répertoire créé : $dir"
        return 0
    else
        log_error "Impossible de créer : $dir"
        return 1
    fi
}

send_alert() {
    local message="$1"
    local alert_log="${ALERT_LOG:-/tmp/alerts.log}"
    local timestamp
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    local host
    host=$(hostname)

    ensure_dir "$(dirname "$alert_log")" 2>/dev/null || true
    echo "[$timestamp] [ALERTE] [$host] $message" >> "$alert_log"
    log_error "ALERTE : $message"
}

elapsed_time() {
    local start="$1"
    local end
    end=$(date +%s)
    local seconds=$((end - start))
    printf '%dm%ds' $((seconds / 60)) $((seconds % 60))
}
```

### Correction étape 2 — bin/deploy.sh

```bash
#!/bin/bash
# bin/deploy.sh
# Déploiement automatisé avec rollback
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
source "${SCRIPT_DIR}/lib/common.sh"
source "${SCRIPT_DIR}/config/settings.env"

ALERT_LOG="${LOG_DIR}/alerts.log"
DEPLOY_LOG="${LOG_DIR}/deploy.log"
TEMP_DIR=$(mktemp -d)
START_TIME=$(date +%s)
DEPLOYED_VERSION=""

# =============================================================
# Gestion des erreurs
# =============================================================
rollback() {
    local line=$1
    log_error "Déploiement interrompu à la ligne $line"
    log_error "Le service n'a pas été modifié."
    send_alert "ÉCHEC déploiement $APP_NAME (ligne $line)"
    log_step "Action manuelle requise : vérifiez les logs dans $DEPLOY_LOG"
}

cleanup() {
    rm -rf "$TEMP_DIR"
    log_info "Fichiers temporaires supprimés"
}

trap 'rollback $LINENO' ERR
trap cleanup EXIT

# =============================================================
# Vérifications préalables
# =============================================================
preflight_checks() {
    log_step "Vérifications préalables"

    # Dépendances
    local deps=("git" "node" "npm")
    local missing=()
    for dep in "${deps[@]}"; do
        check_command "$dep" || missing+=("$dep")
    done

    if [ ${#missing[@]} -gt 0 ]; then
        log_error "Dépendances manquantes : ${missing[*]}"
        return 1
    fi

    # Répertoires
    ensure_dir "$DEPLOY_DIR"
    ensure_dir "$LOG_DIR"

    # Espace disque
    local usage
    usage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')
    if [ "$usage" -ge "$DISK_THRESHOLD" ]; then
        log_error "Espace disque insuffisant : ${usage}%"
        return 1
    fi

    log_info "Toutes les vérifications sont OK"
}

# =============================================================
# Déploiement
# =============================================================
deploy() {
    log_step "Récupération du code source"

    if [ -d "${DEPLOY_DIR}/.git" ]; then
        git -C "$DEPLOY_DIR" pull origin main \
            2>&1 | tee -a "$DEPLOY_LOG"
    else
        git clone "$REPO_URL" "$DEPLOY_DIR" \
            2>&1 | tee -a "$DEPLOY_LOG"
    fi

    DEPLOYED_VERSION=$(git -C "$DEPLOY_DIR" \
        rev-parse --short HEAD 2>/dev/null || echo "inconnue")
    log_info "Version : $DEPLOYED_VERSION"

    log_step "Installation des dépendances"
    cd "$DEPLOY_DIR"
    npm install 2>&1 | tee -a "$DEPLOY_LOG"

    # Tests si disponibles
    if npm run | grep -q "^  test$" 2>/dev/null; then
        log_step "Exécution des tests"
        npm test 2>&1 | tee -a "$DEPLOY_LOG"
    else
        log_info "Pas de script de test configuré, étape ignorée"
    fi
}

# =============================================================
# Rapport
# =============================================================
deploy_report() {
    local duration
    duration=$(elapsed_time "$START_TIME")

    log_step "Rapport de déploiement"
    log_info "Application  : $APP_NAME"
    log_info "Version      : $DEPLOYED_VERSION"
    log_info "Répertoire   : $DEPLOY_DIR"
    log_info "Durée totale : $duration"
    log_info "Logs         : $DEPLOY_LOG"
}

# =============================================================
# Point d'entrée
# =============================================================
main() {
    log_step "Déploiement de $APP_NAME"
    preflight_checks
    deploy
    deploy_report
    log_info "Déploiement terminé avec succès"
}

main "$@" 2>&1 | tee -a "$DEPLOY_LOG"
```

### Correction étape 3 — bin/backup.sh

```bash
#!/bin/bash
# bin/backup.sh
# Sauvegarde avec rotation automatique
set -euo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
source "${SCRIPT_DIR}/lib/common.sh"
source "${SCRIPT_DIR}/config/settings.env"

ALERT_LOG="${LOG_DIR}/alerts.log"
TIMESTAMP=$(date '+%Y%m%d_%H%M%S')
ARCHIVE_NAME="${APP_NAME}_backup_${TIMESTAMP}.tar.gz"
ARCHIVE_PATH="${BACKUP_DIR}/${ARCHIVE_NAME}"

# =============================================================
create_backup() {
    log_step "Création de la sauvegarde"
    ensure_dir "$BACKUP_DIR"

    local source="${DEPLOY_DIR}"

    if [ ! -d "$source" ]; then
        log_warning "Source introuvable ($source), archive de test"
        mkdir -p "${TEMP_DIR}/fake_source"
        echo "APP_NAME=${APP_NAME}" > "${TEMP_DIR}/fake_source/meta.txt"
        echo "TIMESTAMP=${TIMESTAMP}" >> "${TEMP_DIR}/fake_source/meta.txt"
        source="${TEMP_DIR}/fake_source"
    fi

    if tar -czf "$ARCHIVE_PATH" -C "$(dirname "$source")" \
            "$(basename "$source")" 2>/dev/null; then
        log_info "Archive créée : $ARCHIVE_NAME"
    else
        log_error "Échec de la création de l'archive"
        return 1
    fi

    log_step "Vérification de l'intégrité"
    if tar -tzf "$ARCHIVE_PATH" > /dev/null 2>&1; then
        local count
        count=$(tar -tzf "$ARCHIVE_PATH" | wc -l)
        log_info "Archive valide ($count entrées)"
    else
        log_error "Archive corrompue"
        rm -f "$ARCHIVE_PATH"
        return 1
    fi
}

rotate_backups() {
    log_step "Rotation des sauvegardes (max : $MAX_BACKUPS)"

    mapfile -t archives < <(
        ls -t "${BACKUP_DIR}/${APP_NAME}_backup_"*.tar.gz \
            2>/dev/null || true
    )

    local total=${#archives[@]}
    log_info "Archives existantes : $total"

    if [ "$total" -le "$MAX_BACKUPS" ]; then
        log_info "Aucune rotation nécessaire"
        return 0
    fi

    local a_supprimer=$((total - MAX_BACKUPS))
    local supprimes=0

    # Les archives sont triées du plus récent au plus ancien
    # On supprime les dernières (les plus anciennes)
    for ((i = MAX_BACKUPS; i < total; i++)); do
        rm -f "${archives[$i]}"
        log_info "Supprimée : $(basename "${archives[$i]}")"
        ((supprimes++))
    done

    log_info "Supprimées : $supprimes | Conservées : $MAX_BACKUPS"
}

TEMP_DIR=$(mktemp -d)
cleanup() { rm -rf "$TEMP_DIR"; }
trap cleanup EXIT

main() {
    log_step "Sauvegarde de $APP_NAME"

    create_backup
    rotate_backups

    local taille
    taille=$(du -sh "$ARCHIVE_PATH" | cut -f1)

    log_step "Résumé"
    log_info "Archive : $ARCHIVE_NAME ($taille)"
    log_info "Dossier : $BACKUP_DIR"

    mapfile -t restantes < <(
        ls "${BACKUP_DIR}/${APP_NAME}_backup_"*.tar.gz 2>/dev/null \
        || true
    )
    log_info "Archives conservées : ${#restantes[@]}"
}

main "$@"
```

### Correction étape 4 — bin/monitor.sh

```bash
#!/bin/bash
# bin/monitor.sh
# Surveillance des services critiques
set -uo pipefail

SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")/.." && pwd)"
source "${SCRIPT_DIR}/lib/common.sh"
source "${SCRIPT_DIR}/config/settings.env"

ALERT_LOG="${LOG_DIR}/alerts.log"
LAST_CHECK_FILE="${LOG_DIR}/last_check.txt"
checks_ok=0
checks_failed=0

record_result() {
    local status="$1"
    local nom="$2"
    if [ "$status" -eq 0 ]; then
        log_info "OK      - $nom"
        ((checks_ok++)) || true
    else
        log_warning "ECHEC   - $nom"
        ((checks_failed++)) || true
    fi
}

check_service_port() {
    local host="$1"
    local port="$2"
    local nom="${3:-$host:$port}"

    if nc -z -w 3 "$host" "$port" 2>/dev/null; then
        record_result 0 "$nom"
        return 0
    else
        send_alert "$nom inaccessible (port $port)"
        record_result 1 "$nom"
        return 1
    fi
}

check_http_endpoint() {
    local url="$1"
    local nom="${2:-$url}"
    local code

    code=$(curl -s -o /dev/null -w "%{http_code}" \
        --connect-timeout 5 --max-time 10 "$url" 2>/dev/null \
        || echo "000")

    if [ "$code" = "200" ]; then
        record_result 0 "$nom (HTTP $code)"
        return 0
    else
        send_alert "$nom : HTTP $code"
        record_result 1 "$nom (HTTP $code)"
        return 1
    fi
}

check_disk_space() {
    local seuil="${1:-$DISK_THRESHOLD}"
    local usage

    usage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

    if [ "$usage" -ge 90 ]; then
        send_alert "Disque CRITIQUE : ${usage}%"
        record_result 1 "Disque (${usage}%)"
        return 2
    elif [ "$usage" -ge "$seuil" ]; then
        send_alert "Disque à ${usage}%"
        record_result 1 "Disque (${usage}% >= ${seuil}%)"
        return 1
    else
        record_result 0 "Disque (${usage}%)"
        return 0
    fi
}

check_process() {
    local process_name="$1"

    if pgrep -x "$process_name" > /dev/null 2>&1; then
        record_result 0 "Processus $process_name"
        return 0
    else
        send_alert "Processus $process_name non trouvé"
        record_result 1 "Processus $process_name"
        return 1
    fi
}

main() {
    ensure_dir "$LOG_DIR" 2>/dev/null || true

    log_step "Monitoring de $APP_NAME — $(hostname)"

    # Vérifications (|| true pour continuer en cas d'échec)
    check_service_port "localhost" "80" "Frontend HTTP" || true
    check_service_port "localhost" "$APP_PORT" "API $APP_NAME" || true
    check_service_port "localhost" "5432" "PostgreSQL" || true
    check_disk_space || true

    # Rapport
    local timestamp
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    log_step "Résultats : ${checks_ok} OK | ${checks_failed} ÉCHEC(S)"
    echo "$timestamp — OK:${checks_ok} FAIL:${checks_failed}" \
        > "$LAST_CHECK_FILE"

    [ $checks_failed -eq 0 ]
}

main "$@"
```
