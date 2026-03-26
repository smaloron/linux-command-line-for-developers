# Partie 3 — Fonctions et gestion des erreurs

## Introduction

Avez-vous déjà relu un script de cent lignes et eu du mal à
comprendre ce qu'il fait, même si vous l'avez écrit vous-même
deux semaines plus tôt ? C'est le signe qu'il est temps d'y
introduire des fonctions. Et avez-vous déjà vu un script
s'arrêter à mi-chemin d'une tâche critique, en laissant le
système dans un état inconsistant — des fichiers à moitié
copiés, une base de données à moitié migrée ? C'est le signe
qu'il manque une gestion des erreurs sérieuse.

Imaginez un cuisinier dans un restaurant. Il ne réinvente pas
la sauce béchamel à chaque plat : il a une recette maîtrisée,
qu'il applique de façon identique. Si quelque chose tourne mal
— un ingrédient manquant, une casserole qui déborde — il a des
procédures d'urgence claires pour minimiser les dégâts et
informer son équipe.

Les fonctions Bash jouent le rôle de ces recettes standardisées :
une logique nommée, réutilisable, testable. La gestion des
erreurs, c'est le protocole d'urgence qui garantit que votre
script se comporte de façon prévisible même quand quelque chose
se passe mal.

---

### Les fonctions

Une fonction Bash permet de regrouper des commandes sous un nom,
de les appeler à volonté et de leur passer des arguments.

**Déclarer et appeler une fonction**

Il existe deux syntaxes équivalentes. La première est la plus
courante en pratique professionnelle :

```bash
# Syntaxe recommandée
nom_fonction() {
    # corps de la fonction
    echo "Je suis une fonction"
}

# Syntaxe alternative (mot-clé function)
function nom_fonction {
    echo "Je suis une fonction"
}

# Appel de la fonction (sans parenthèses)
nom_fonction
```

<note>
Une fonction doit être déclarée AVANT d'être appelée dans le
script. La convention est de regrouper toutes les déclarations
de fonctions en haut du script, après les variables de
configuration, et d'appeler la logique principale en bas.
</note>

**Passer des arguments à une fonction**

Les arguments d'une fonction fonctionnent exactement comme les
arguments du script : `$1`, `$2`, `$@`, etc. Ces variables sont
locales à la fonction et n'écrasent pas les arguments du script.

```bash
#!/bin/bash

# Fonction qui affiche un message formaté
log_message() {
    local level="$1"    # INFO, WARNING, ERROR
    local message="$2"
    local timestamp=$(date '+%H:%M:%S')

    echo "[$timestamp] [$level] $message"
}

# Appels de la fonction
log_message "INFO" "Démarrage du script"
log_message "WARNING" "Espace disque faible"
log_message "ERROR" "Connexion impossible"
```

**Variables locales avec `local`**

Sans le mot-clé `local`, toute variable définie dans une fonction
est globale et peut écraser une variable du même nom définie
ailleurs dans le script. C'est une source fréquente de bugs.

```bash
#!/bin/bash

compteur=100  # Variable globale

incrementer() {
    local compteur=0  # Variable LOCALE — n'affecte pas la globale
    local pas="${1:-1}"
    ((compteur += pas))
    echo "Local : $compteur"
}

incrementer 5
echo "Global : $compteur"  # Affiche toujours 100
```

Règle d'or : **toujours utiliser `local` pour les variables
internes d'une fonction**, sauf si vous avez explicitement
besoin d'une variable globale.

**Codes de retour des fonctions**

Une fonction retourne un code numérique via `return`. Par
convention, 0 signifie succès et toute autre valeur signifie
une erreur. Ce code est accessible via `$?` immédiatement
après l'appel de la fonction :

```bash
#!/bin/bash

verifier_port() {
    local port="$1"
    local host="${2:-localhost}"

    if nc -z "$host" "$port" 2>/dev/null; then
        return 0  # Le port répond
    else
        return 1  # Le port ne répond pas
    fi
}

if verifier_port 3000; then
    echo "L'application est en écoute sur le port 3000"
else
    echo "L'application ne répond pas sur le port 3000"
fi

if verifier_port 5432; then
    echo "PostgreSQL est disponible"
else
    echo "PostgreSQL n'est pas accessible"
fi
```

**Capturer la sortie d'une fonction**

Si vous avez besoin qu'une fonction "retourne" une valeur (pas
juste un code de succès/erreur), faites-lui afficher la valeur
avec `echo` et capturez sa sortie avec `$()` :

```bash
#!/bin/bash

get_timestamp() {
    echo "$(date '+%Y%m%d_%H%M%S')"
}

get_backup_name() {
    local app="$1"
    local timestamp
    timestamp=$(get_timestamp)
    echo "${app}_backup_${timestamp}.tar.gz"
}

nom_sauvegarde=$(get_backup_name "mon-app")
echo "Fichier de sauvegarde : $nom_sauvegarde"
# Affiche : Fichier de sauvegarde : mon-app_backup_20240115_143200.tar.gz
```

**Organiser un script avec des fonctions**

Voici un exemple d'organisation professionnelle qui montre
comment structurer un script plus complexe :

```bash
#!/bin/bash
# deploy.sh
# Déploiement automatisé d'une application web

# =============================================================
# Configuration
# =============================================================
APP_NAME="mon-app"
DEPLOY_DIR="/var/www/${APP_NAME}"
REPO_URL="git@github.com:mon-org/mon-app.git"
LOG_FILE="/var/log/${APP_NAME}/deploy.log"

# =============================================================
# Fonctions utilitaires
# =============================================================

log() {
    local level="${1:-INFO}"
    local message="$2"
    local timestamp
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] [$level] $message" | tee -a "$LOG_FILE"
}

check_dependencies() {
    local deps=("git" "node" "npm" "nginx")
    local missing=()

    for dep in "${deps[@]}"; do
        if ! command -v "$dep" &>/dev/null; then
            missing+=("$dep")
        fi
    done

    if [ ${#missing[@]} -gt 0 ]; then
        log "ERROR" "Dépendances manquantes : ${missing[*]}"
        return 1
    fi

    log "INFO" "Toutes les dépendances sont présentes"
    return 0
}

pull_code() {
    log "INFO" "Récupération du code source..."

    if [ -d "$DEPLOY_DIR/.git" ]; then
        cd "$DEPLOY_DIR" || return 1
        git pull origin main
    else
        git clone "$REPO_URL" "$DEPLOY_DIR"
    fi
}

build_app() {
    log "INFO" "Build de l'application..."
    cd "$DEPLOY_DIR" || return 1
    npm ci --production
    npm run build
}

restart_service() {
    log "INFO" "Redémarrage du service ${APP_NAME}..."
    systemctl restart "$APP_NAME"
    sleep 2
    if systemctl is-active --quiet "$APP_NAME"; then
        log "INFO" "Service démarré avec succès"
        return 0
    else
        log "ERROR" "Le service n'a pas démarré"
        return 1
    fi
}

# =============================================================
# Point d'entrée principal
# =============================================================

main() {
    log "INFO" "=== Début du déploiement : $APP_NAME ==="

    check_dependencies || exit 1
    pull_code || exit 1
    build_app || exit 1
    restart_service || exit 1

    log "INFO" "=== Déploiement réussi ==="
}

main "$@"
```

Cette structure — configuration, fonctions utilitaires, fonction
`main` — est un standard reconnaissable immédiatement par tout
développeur Bash expérimenté.

#### Exemple pratique {id="exemple-pratique-5"}

Une bibliothèque de fonctions de logging réutilisables :

```bash
#!/bin/bash
# lib_log.sh
# Bibliothèque de fonctions de logging

# Couleurs ANSI (désactivées si pas de terminal)
if [ -t 1 ]; then
    RED='\033[0;31m'
    YELLOW='\033[0;33m'
    GREEN='\033[0;32m'
    BLUE='\033[0;34m'
    NC='\033[0m'    # No Color
else
    RED='' YELLOW='' GREEN='' BLUE='' NC=''
fi

log_info() {
    echo -e "${GREEN}[INFO]${NC}    $*"
}

log_warning() {
    echo -e "${YELLOW}[WARNING]${NC} $*" >&2
}

log_error() {
    echo -e "${RED}[ERROR]${NC}   $*" >&2
}

log_debug() {
    if [ "${DEBUG:-0}" = "1" ]; then
        echo -e "${BLUE}[DEBUG]${NC}   $*" >&2
    fi
}

log_step() {
    echo ""
    echo -e "${BLUE}==>${NC} $*"
}
```

Ce fichier peut être inclus dans n'importe quel script avec :

```bash
source /chemin/vers/lib_log.sh
```

#### Exercice 5

Écrivez un ensemble de fonctions pour un script de gestion de
sauvegardes. Créez un fichier `backup_functions.sh` contenant :

- `create_backup(app_name, source_dir)` : crée une archive
  `.tar.gz` dans `/tmp/` avec un nom horodaté, retourne 0 ou 1
- `verify_backup(archive_path)` : vérifie l'intégrité de
  l'archive (avec `tar -tzf`), retourne 0 ou 1
- `get_backup_size(archive_path)` : affiche la taille lisible
  de l'archive
- Un bloc principal qui utilise ces trois fonctions en séquence

##### Correction exercice 5 {collapsible="true"}

```bash
#!/bin/bash
# backup_functions.sh
# Fonctions de gestion des sauvegardes

# =============================================================
# Fonctions
# =============================================================

create_backup() {
    local app_name="$1"
    local source_dir="$2"
    local timestamp
    timestamp=$(date '+%Y%m%d_%H%M%S')
    local archive="/tmp/${app_name}_${timestamp}.tar.gz"

    if [ ! -d "$source_dir" ]; then
        echo "Erreur : Répertoire source introuvable : $source_dir" >&2
        return 1
    fi

    echo "Création de l'archive : $archive"
    if tar -czf "$archive" -C "$(dirname "$source_dir")" \
           "$(basename "$source_dir")" 2>/dev/null; then
        echo "$archive"  # Affiche le chemin pour la capture
        return 0
    else
        echo "Erreur lors de la création de l'archive" >&2
        return 1
    fi
}

verify_backup() {
    local archive="$1"

    if [ ! -f "$archive" ]; then
        echo "Erreur : Archive introuvable : $archive" >&2
        return 1
    fi

    echo "Vérification de l'intégrité : $archive"
    if tar -tzf "$archive" > /dev/null 2>&1; then
        local file_count
        file_count=$(tar -tzf "$archive" | wc -l)
        echo "Archive valide ($file_count entrées)"
        return 0
    else
        echo "Erreur : Archive corrompue ou incomplète" >&2
        return 1
    fi
}

get_backup_size() {
    local archive="$1"

    if [ ! -f "$archive" ]; then
        echo "Erreur : Archive introuvable" >&2
        return 1
    fi

    du -sh "$archive" | cut -f1
}

# =============================================================
# Programme principal
# =============================================================

main() {
    local app="${1:-mon-app}"
    local source="${2:-/var/www/mon-app}"

    echo "=== Sauvegarde de : $app ==="

    # Étape 1 : Créer la sauvegarde
    archive_path=$(create_backup "$app" "$source")
    if [ $? -ne 0 ]; then
        echo "Échec de la création de la sauvegarde"
        exit 1
    fi

    # Étape 2 : Vérifier l'intégrité
    if ! verify_backup "$archive_path"; then
        echo "La sauvegarde est invalide, suppression..."
        rm -f "$archive_path"
        exit 1
    fi

    # Étape 3 : Afficher la taille
    taille=$(get_backup_size "$archive_path")
    echo "Taille de la sauvegarde : $taille"
    echo "Emplacement : $archive_path"
    echo "=== Sauvegarde terminée avec succès ==="
}

main "$@"
```

---

### Gestion des erreurs

Un script sans gestion des erreurs est une bombe à retardement.
En environnement de production, les erreurs surviennent toujours
à un moment ou un autre : un répertoire inaccessible, un service
qui ne répond pas, un disque plein. Sans traitement explicite,
Bash continue d'exécuter les commandes suivantes même après une
erreur, potentiellement dans un état inconsistant.

**Le code de retour : la base**

Chaque commande en Bash retourne un code de retour (exit code).
0 signifie succès, toute autre valeur signifie une erreur.
Ce code est accessible via `$?` immédiatement après la commande :

```bash
mkdir /nouveau/répertoire
if [ $? -ne 0 ]; then
    echo "Impossible de créer le répertoire"
    exit 1
fi

# Syntaxe plus compacte avec &&
mkdir /nouveau/répertoire && echo "Répertoire créé"

# Ou avec ||
mkdir /nouveau/répertoire || { echo "Erreur"; exit 1; }
```

**`set -e` : arrêt automatique sur erreur**

Par défaut, Bash continue l'exécution même quand une commande
échoue. `set -e` change ce comportement : le script s'arrête
dès qu'une commande retourne un code non-nul.

```bash
#!/bin/bash
set -e  # Arrêt sur la première erreur

cd /répertoire/inexistant   # Échoue -> le script s'arrête ici
echo "Cette ligne n'est jamais atteinte"
```

**`set -u` : erreur sur variable non définie**

Sans `set -u`, utiliser une variable non définie retourne une
chaîne vide — source de bugs difficiles à tracer. Avec `set -u`,
Bash lève une erreur explicite :

```bash
#!/bin/bash
set -u

echo "$VARIABLE_INDEFINIE"
# Erreur : VARIABLE_INDEFINIE : variable non définie
```

**`set -o pipefail` : propager les erreurs dans les pipes**

Par défaut, un pipe retourne le code de retour de sa dernière
commande. Si `grep` échoue mais que `wc` réussit, le pipe
retourne 0. `pipefail` corrige ce comportement :

```bash
#!/bin/bash
set -o pipefail

# Sans pipefail : retourne 0 (wc a réussi)
# Avec pipefail : retourne 1 (grep a échoué)
cat fichier_inexistant | wc -l
```

**L'en-tête recommandé : `set -euo pipefail`**

La convention professionnelle est de placer cet en-tête en
debut de tout script de production :

```bash
#!/bin/bash
set -euo pipefail
```

Ces trois options combinées :
- `-e` : arrêt sur erreur
- `-u` : erreur sur variable non définie
- `-o pipefail` : erreur dans les pipes propagée

**`trap` : nettoyer en cas d'erreur ou de sortie**

`trap` permet d'exécuter une commande ou une fonction quand
un signal est reçu. En scripting, il est surtout utilisé pour
nettoyer les fichiers temporaires et afficher un message
d'erreur contextualisé :

```bash
#!/bin/bash
set -euo pipefail

# Fichier temporaire
TEMP_FILE=$(mktemp)

# Nettoyage automatique à la sortie du script
# (qu'elle soit normale, suite à une erreur ou Ctrl+C)
cleanup() {
    local exit_code=$?
    rm -f "$TEMP_FILE"
    if [ $exit_code -ne 0 ]; then
        echo "Le script a échoué avec le code : $exit_code" >&2
    fi
}
trap cleanup EXIT

# Nettoyage supplémentaire sur Ctrl+C
trap 'echo "Interruption par l utilisateur"; exit 130' INT

# Le reste du script...
echo "Travail en cours avec $TEMP_FILE"
```

**`trap ERR` : afficher la ligne d'erreur**

Ce trap très pratique affiche le numéro de ligne où l'erreur
s'est produite, ce qui aide considérablement au debugging :

```bash
#!/bin/bash
set -euo pipefail

on_error() {
    local exit_code=$?
    local line=$1
    echo "" >&2
    echo "ERREUR : le script a échoué à la ligne $line" >&2
    echo "Code de retour : $exit_code" >&2
}
trap 'on_error $LINENO' ERR
```

**Un modèle de script robuste complet**

Voici un gabarit que vous pouvez réutiliser comme point de
départ pour tout script de production :

```bash
#!/bin/bash
# =============================================================
# nom_script.sh
# Description courte
# Usage : ./nom_script.sh [options]
# =============================================================
set -euo pipefail

# =============================================================
# Configuration
# =============================================================
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
SCRIPT_NAME="$(basename "$0")"
LOG_FILE="${SCRIPT_DIR}/${SCRIPT_NAME%.sh}.log"
TEMP_DIR=$(mktemp -d)

# =============================================================
# Fonctions utilitaires
# =============================================================

log() {
    echo "[$(date '+%H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

die() {
    log "ERREUR : $*"
    exit 1
}

cleanup() {
    rm -rf "$TEMP_DIR"
    log "Nettoyage terminé"
}

on_error() {
    local line=$1
    log "Script interrompu à la ligne $line"
}

trap cleanup EXIT
trap 'on_error $LINENO' ERR

# =============================================================
# Vérification des arguments
# =============================================================

usage() {
    echo "Usage : $SCRIPT_NAME <argument>"
    echo ""
    echo "Arguments :"
    echo "  argument   Description de l'argument"
    exit 1
}

[ $# -ge 1 ] || usage

# =============================================================
# Fonctions métier
# =============================================================

run() {
    log "Début de l'exécution"
    # Logique principale ici
    log "Exécution terminée avec succès"
}

# =============================================================
# Point d'entrée
# =============================================================

run "$@"
```

#### Exemple pratique {id="exemple-pratique-6"}

Un script de migration de base de données avec gestion d'erreurs
complète :

```bash
#!/bin/bash
# db_migrate.sh
# Applique les migrations de base de données en toute sécurité
set -euo pipefail

DB_HOST="${DB_HOST:-localhost}"
DB_NAME="${DB_NAME:-}"
MIGRATIONS_DIR="${1:-./migrations}"
BACKUP_FILE="/tmp/pre_migration_$(date +%Y%m%d_%H%M%S).sql"

[ -n "$DB_NAME" ] || {
    echo "Erreur : Variable DB_NAME non définie" >&2
    exit 1
}

on_error() {
    echo "" >&2
    echo "ERREUR à la ligne $1. Vérifiez $BACKUP_FILE" >&2
    echo "Pour restaurer : psql $DB_NAME < $BACKUP_FILE" >&2
}
trap 'on_error $LINENO' ERR

echo "=== Migration de la base : $DB_NAME ==="
echo "Sauvegarde préalable..."
pg_dump "$DB_NAME" > "$BACKUP_FILE"
echo "Sauvegarde créée : $BACKUP_FILE"

migration_count=0
for sql_file in "${MIGRATIONS_DIR}"/*.sql; do
    [ -f "$sql_file" ] || continue
    echo "Application : $(basename "$sql_file")"
    psql "$DB_NAME" < "$sql_file"
    ((migration_count++))
done

echo "=== $migration_count migration(s) appliquée(s) avec succès ==="
```

#### Exercice 6

Reprenez le script `deploy.sh` de la section précédente et
ajoutez-y :

- L'en-tête `set -euo pipefail`
- Une fonction `on_error` avec `trap` qui affiche la ligne
  d'erreur et un message de rollback
- Une fonction `cleanup` avec `trap EXIT` qui supprime les
  fichiers temporaires créés pendant le déploiement
- Une vérification que les variables d'environnement essentielles
  (`APP_NAME`, `DEPLOY_DIR`) sont définies et non vides

##### Correction exercice 6 {collapsible="true"}

```bash
#!/bin/bash
# deploy_robust.sh
# Déploiement avec gestion des erreurs complète
set -euo pipefail

# =============================================================
# Configuration
# =============================================================
APP_NAME="${APP_NAME:-}"
DEPLOY_DIR="${DEPLOY_DIR:-}"
REPO_URL="${REPO_URL:-}"
LOG_FILE="/var/log/${APP_NAME:-app}/deploy.log"
TEMP_DIR=$(mktemp -d)

# =============================================================
# Vérification des variables obligatoires
# =============================================================
check_env() {
    local errors=()

    [ -n "$APP_NAME" ]  || errors+=("APP_NAME")
    [ -n "$DEPLOY_DIR" ] || errors+=("DEPLOY_DIR")
    [ -n "$REPO_URL" ]   || errors+=("REPO_URL")

    if [ ${#errors[@]} -gt 0 ]; then
        echo "Erreur : Variables non définies : ${errors[*]}" >&2
        echo "Définissez-les dans votre environnement ou un .env" >&2
        exit 1
    fi
}

# =============================================================
# Fonctions de gestion des erreurs
# =============================================================
log() {
    echo "[$(date '+%H:%M:%S')] $*" | tee -a "$LOG_FILE"
}

cleanup() {
    log "Nettoyage des fichiers temporaires..."
    rm -rf "$TEMP_DIR"
}

on_error() {
    local line=$1
    log "ERREUR CRITIQUE à la ligne $line"
    log "Le déploiement a échoué. L'application précédente"
    log "reste active. Vérifiez les logs : $LOG_FILE"
}

trap cleanup EXIT
trap 'on_error $LINENO' ERR

# =============================================================
# Fonctions de déploiement
# =============================================================
pull_code() {
    log "Récupération du code source..."
    if [ -d "$DEPLOY_DIR/.git" ]; then
        git -C "$DEPLOY_DIR" pull origin main
    else
        git clone "$REPO_URL" "$DEPLOY_DIR"
    fi
}

build_app() {
    log "Build de l'application dans $TEMP_DIR..."
    cp -r "$DEPLOY_DIR" "$TEMP_DIR/build"
    cd "$TEMP_DIR/build"
    npm ci --production
    npm run build
    log "Build réussi"
}

restart_service() {
    log "Redémarrage de $APP_NAME..."
    systemctl restart "$APP_NAME"
    sleep 3
    systemctl is-active --quiet "$APP_NAME" \
        || { log "Le service n'a pas démarré"; return 1; }
    log "Service actif"
}

# =============================================================
# Point d'entrée
# =============================================================
main() {
    check_env
    log "=== Déploiement de $APP_NAME ==="
    pull_code
    build_app
    restart_service
    log "=== Déploiement réussi ==="
}

main "$@"
```

---

## Exercice final de partie

Vous êtes développeur dans une agence web et vous devez créer
un script de monitoring qui sera exécuté toutes les 5 minutes
par cron. Ce script doit surveiller plusieurs services critiques
et envoyer une alerte si l'un d'eux est défaillant.

Écrivez `monitor.sh` avec les exigences suivantes :

1. En-tête `set -euo pipefail` et gestion des erreurs
2. Fonctions distinctes pour chaque vérification :
   - `check_http(url, nom)` : vérifie qu'une URL retourne HTTP 200
   - `check_port(host, port, nom)` : vérifie qu'un port répond
   - `check_disk(seuil_pct)` : vérifie l'espace disque
3. Une fonction `send_alert(message)` qui écrit dans un fichier
   d'alerte horodaté dans `/var/log/monitor/alerts.log`
4. Un bloc principal qui vérifie votre frontend (port 80),
   votre API (port 3000), votre base de données (port 5432)
   et l'espace disque (seuil : 85 %)
5. Chaque vérification échouée doit déclencher une alerte mais
   NE PAS arrêter le script (les autres vérifications doivent
   continuer)

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# monitor.sh
# Surveillance des services critiques
set -uo pipefail  # Pas de -e : on gère chaque erreur manuellement

# =============================================================
# Configuration
# =============================================================
ALERT_LOG="/var/log/monitor/alerts.log"
HOSTNAME=$(hostname)
STATUS_OK=0
STATUS_FAIL=1
checks_ok=0
checks_failed=0

# =============================================================
# Utilitaires
# =============================================================
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

send_alert() {
    local message="$1"
    local timestamp
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')

    mkdir -p "$(dirname "$ALERT_LOG")"
    echo "[$timestamp] [ALERTE] [$HOSTNAME] $message" \
        >> "$ALERT_LOG"

    log "ALERTE envoyée : $message"
}

# =============================================================
# Vérifications
# =============================================================
check_http() {
    local url="$1"
    local nom="${2:-$url}"
    local http_code

    http_code=$(curl -s -o /dev/null -w "%{http_code}" \
        --connect-timeout 5 --max-time 10 "$url" 2>/dev/null \
        || echo "000")

    if [ "$http_code" = "200" ]; then
        log "OK    - $nom (HTTP $http_code)"
        ((checks_ok++))
        return $STATUS_OK
    else
        send_alert "$nom indisponible (HTTP $http_code)"
        ((checks_failed++))
        return $STATUS_FAIL
    fi
}

check_port() {
    local host="$1"
    local port="$2"
    local nom="${3:-$host:$port}"

    if nc -z -w 5 "$host" "$port" 2>/dev/null; then
        log "OK    - $nom (port $port ouvert)"
        ((checks_ok++))
        return $STATUS_OK
    else
        send_alert "$nom inaccessible (port $port fermé)"
        ((checks_failed++))
        return $STATUS_FAIL
    fi
}

check_disk() {
    local seuil="$1"
    local usage

    usage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

    if [ "$usage" -lt "$seuil" ]; then
        log "OK    - Disque (${usage}% < ${seuil}%)"
        ((checks_ok++))
        return $STATUS_OK
    else
        send_alert "Espace disque critique : ${usage}% (seuil : ${seuil}%)"
        ((checks_failed++))
        return $STATUS_FAIL
    fi
}

# =============================================================
# Programme principal
# =============================================================
main() {
    log "=== Début du monitoring : $HOSTNAME ==="

    # Chaque vérification est isolée avec || true pour ne pas
    # arrêter le script en cas d'échec
    check_http "http://localhost" "Frontend" || true
    check_port "localhost" "3000" "API Node.js" || true
    check_port "localhost" "5432" "PostgreSQL" || true
    check_disk "85" || true

    log "=== Monitoring terminé ==="
    log "Résultats : $checks_ok OK | $checks_failed ÉCHEC(S)"

    # Retourner un code non-nul si des checks ont échoué
    [ $checks_failed -eq 0 ]
}

main "$@"
```

**Points clés de la correction :**

- `set -uo pipefail` sans `-e` : on veut que les erreurs des
  vérifications ne stoppent pas le script
- `|| true` : force le code de retour à 0 après chaque check
  pour que le script continue quoi qu'il arrive
- `((checks_ok++))` avec `set -u` : les variables doivent être
  initialisées (ce qui est fait en haut du script)
- `[ $checks_failed -eq 0 ]` en dernière ligne : le script
  retourne 0 si tout va bien, 1 sinon — utile pour cron et les
  outils de monitoring

---

## Conclusion de la partie

Vous maîtrisez maintenant les deux piliers qui transforment un
script fonctionnel en script professionnel : les fonctions et
la gestion des erreurs.

Les fonctions vous permettent de découper votre logique en
blocs nommés, testables indépendamment, et réutilisables d'un
script à l'autre. La convention `main() { ... }; main "$@"`,
associée aux variables `local` et aux codes de retour explicites,
produit des scripts aussi lisibles qu'un programme structuré.

La combinaison `set -euo pipefail` avec `trap` vous donne un
filet de sécurité solide : votre script s'arrête dès qu'une
erreur survient, nettoie ses fichiers temporaires et vous
indique exactement où le problème s'est produit.

Ces pratiques, appliquées systématiquement, font la différence
entre un script jetable et un outil de production maintenu
avec confiance par toute une équipe.
