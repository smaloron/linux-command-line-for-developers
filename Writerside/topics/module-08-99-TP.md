# TP — Diagnostiquer et gérer les processus d'un serveur de staging

## Introduction

### Contexte du TP

Vous venez d'être recruté dans une startup qui développe une application
SaaS. L'équipe de développement rencontre des problèmes récurrents sur
son serveur de staging : des processus qui bloquent les ports, des
builds qui consomment toutes les ressources, des services qui ne
répondent plus après un déploiement raté. Jusqu'ici, la "solution"
était de redémarrer le serveur — ce qui coupait tout le monde pendant
5 minutes.

Votre mission : mettre en place des outils et des bonnes pratiques
pour diagnostiquer et résoudre ces situations proprement, sans jamais
avoir besoin de redémarrer.

Ce TP simule plusieurs scénarios réels que vous rencontrerez en
entreprise. Vous allez construire une boîte à outils de scripts que
l'équipe pourra réutiliser.

### Objectifs du TP

- Diagnostiquer l'état d'un système Linux en utilisant `ps`, `top`,
  `htop` et `pgrep`
- Gérer des processus en arrière-plan avec `&`, `nohup`, `jobs`
- Terminer des processus proprement avec les signaux appropriés
- Écrire des scripts de gestion robustes avec `trap` et gestion d'erreur
- Résoudre des problèmes concrets de type "port occupé" ou "processus
  bloqué"

### Durée estimée

2h à 2h30

### Prérequis techniques

- Terminal Linux (Ubuntu 22.04 ou Debian 12 recommandé)
- Bash 5.x (`bash --version`)
- Commandes disponibles : `ps`, `top`, `kill`, `pkill`, `pgrep`,
  `lsof`, `sleep`, `nohup`
- `htop` recommandé (`sudo apt install htop`)
- Droits sudo pour certaines étapes

---

## Étape 1 : Audit de l'état du serveur

Avant toute intervention, un bon développeur commence par observer.
Vous allez créer un script d'audit qui produit un rapport complet
de l'état du système.

### 1.1 Exploration manuelle

Commencez par explorer manuellement le système pour comprendre
ce que vous allez automatiser.

```bash
# 1. Charge et uptime
uptime

# 2. Processus par état
ps -eo stat= | sort | uniq -c

# 3. Top 5 consommateurs CPU
ps aux --sort=-%cpu --no-headers | head -5

# 4. Top 5 consommateurs mémoire
ps aux --sort=-%mem --no-headers | head -5

# 5. Processus zombies ou bloqués
ps -eo pid,stat,comm | awk '$2 ~ /[ZD]/'

# 6. Mémoire disponible
free -h
```

Notez les résultats. Sur votre système :
- Combien de processus sont dans l'état `S` (sleeping) ?
- Y a-t-il des processus dans l'état `D` ?
- Quel processus consomme le plus de mémoire ?

### 1.2 Créer le script d'audit

Créez un fichier `audit.sh` dans votre répertoire de travail.
Ce script doit produire un rapport formaté lisible par un humain
et aussi exportable en fichier texte.

Le rapport doit contenir :

1. Un en-tête avec la date et le nom du serveur (`hostname`)
2. La charge système et le nombre de cœurs
3. Un indicateur de saturation CPU (OK / ATTENTION / CRITIQUE)
4. L'utilisation mémoire avec indication de saturation
5. Les 5 processus les plus gourmands en CPU
6. Les 5 processus les plus gourmands en mémoire
7. La liste des processus anormaux (zombies, disk sleep)
8. Un résumé en une ligne

Le script doit accepter un argument optionnel `-o fichier.txt`
pour écrire le rapport dans un fichier en plus de l'affichage.

```bash
# Utilisation :
./audit.sh
./audit.sh -o /tmp/rapport-$(date +%Y%m%d).txt
```

---

## Étape 2 : Simulation et résolution de problèmes

Vous allez simuler des situations problématiques, puis les résoudre
avec les outils appropriés.

### 2.1 Simulation : processus gourmand

Lancez un processus qui simule une application qui "s'emballe" :

```bash
# Simuler un processus gourmand en CPU
# (Cette commande consomme 100% d'un cœur CPU)
yes > /dev/null &
GREEDY_PID=$!
echo "Processus gourmand lancé : PID $GREEDY_PID"
```

Maintenant :

1. Observez son impact dans `top` (appuyez sur P pour trier par CPU)
2. Notez sa consommation CPU
3. Envoyez-lui SIGSTOP pour le suspendre temporairement
4. Vérifiez que la charge CPU baisse
5. Envoyez SIGCONT pour le reprendre
6. Terminez-le proprement avec SIGTERM
7. Vérifiez qu'il est bien terminé

Toutes ces étapes en ligne de commande, sans utiliser l'interface
de `htop`.

### 2.2 Simulation : port occupé

Simulez le scénario du port occupé :

```bash
# Simuler une application qui écoute sur un port
# (nécessite Python 3, présent sur Ubuntu)
python3 -m http.server 8080 &
FAKE_SERVER_PID=$!
echo "Faux serveur lancé sur le port 8080 : PID $FAKE_SERVER_PID"
```

Maintenant :

1. Essayez de lancer un second serveur sur le même port :
   `python3 -m http.server 8080` — observez l'erreur
2. Trouvez le PID du processus occupant le port 8080 avec `lsof`
3. Terminez-le proprement
4. Vérifiez que le port est libéré en relançant le serveur

Écrivez vos commandes dans un fichier `etape2.sh` pour garder
une trace.

### 2.3 Simulation : processus orphelin

```bash
# Lancer un processus en arrière-plan dans un sous-shell
# pour simuler un processus dont le parent va mourir
(sleep 3600 &) ; echo "Sous-shell terminé, sleep continue"

# Trouver ce sleep orphelin
pgrep -a sleep
```

Répondez aux questions :
- Quel est le PPID de ce processus `sleep` maintenant que son
  parent (le sous-shell) est mort ?
- Quel processus a adopté ce processus orphelin ?
- Comment le retrouver et le terminer ?

---

## Étape 3 : Scripts de gestion

Vous allez construire deux scripts utilitaires que l'équipe pourra
utiliser au quotidien.

### 3.1 Script `process-manager.sh`

Créez un script interactif qui propose un menu :

```
============================
  GESTIONNAIRE DE PROCESSUS
============================
1. Afficher les processus actifs (tri CPU)
2. Chercher un processus par nom
3. Arrêter un processus par PID
4. Arrêter tous les processus par nom
5. Libérer un port
6. Afficher l'arborescence d'un processus
0. Quitter
============================
Votre choix :
```

Chaque option doit :
- Demander les informations nécessaires à l'utilisateur
- Effectuer une confirmation avant toute action destructive
- Afficher un message clair de succès ou d'erreur
- Toujours revenir au menu après l'action

Pour l'option 3 (arrêt par PID) : tenter SIGTERM d'abord, attendre
5 secondes, puis proposer SIGKILL si le processus est toujours actif.

### 3.2 Script `launch-app.sh`

Créez un script de lancement d'application qui :

1. Vérifie qu'une instance n'est pas déjà en cours (via un fichier
   de PID dans `/tmp/myapp.pid`)
2. Lance l'application en arrière-plan avec `nohup`, les logs
   redirigés vers `./logs/app.log`
3. Attend 3 secondes et vérifie que l'application a bien démarré
4. Sauvegarde le PID dans `/tmp/myapp.pid`
5. Intercepte les signaux SIGTERM et SIGINT pour arrêter l'application
   proprement quand le script lui-même est stoppé

Pour simuler "l'application", utilisez :
```bash
# Simulation d'une application (dure 3600 secondes)
sleep 3600
```

Écrivez aussi `stop-app.sh` qui lit le PID depuis
`/tmp/myapp.pid`, envoie SIGTERM, attend, et force avec SIGKILL
si nécessaire.

---

## Étape 4 : Monitoring en continu

### 4.1 Script de surveillance `watchdog.sh`

Créez un script qui surveille en continu un processus et le redémarre
s'il se termine de manière inattendue.

Le script doit :
1. Accepter un argument : le nom de la commande à surveiller
   (ex : `./watchdog.sh "sleep 10"`)
2. Lancer la commande et mémoriser son PID
3. Toutes les 2 secondes, vérifier que le processus est toujours actif
4. Si le processus s'est arrêté, afficher un message avec la date
   et le code de retour, puis le relancer
5. Compter le nombre de redémarrages
6. S'arrêter proprement sur Ctrl+C en affichant les statistiques

```bash
# Exemple de sortie attendue :
# [14:32:01] Démarrage de "sleep 10" (PID: 4567)
# [14:32:11] Processus terminé (code: 0). Redémarrage #1...
# [14:32:11] Démarrage de "sleep 10" (PID: 4580)
# [14:32:21] Processus terminé (code: 0). Redémarrage #2...
# ^C
# [14:32:25] Arrêt du watchdog. Statistiques :
#   Durée totale    : 24 secondes
#   Redémarrages    : 2
#   Dernier PID     : 4580
```

### 4.2 Test du watchdog

Testez votre watchdog avec une commande qui se termine d'elle-même :
```bash
./watchdog.sh "sleep 5"
```

Laissez-le tourner 30 secondes pour observer plusieurs redémarrages,
puis interrompez avec Ctrl+C.

---

## Correction du TP {collapsible="true"}

### Correction — Étape 1 : Script audit.sh

```bash
#!/bin/bash
# audit.sh - Rapport d'état du serveur

set -euo pipefail

# Gestion de l'argument -o
OUTPUT_FILE=""
while getopts "o:" opt; do
    case $opt in
        o) OUTPUT_FILE="$OPTARG" ;;
        *) echo "Usage: $0 [-o fichier]" >&2; exit 1 ;;
    esac
done

# Fonction d'affichage (écran + fichier si demandé)
report() {
    if [ -n "$OUTPUT_FILE" ]; then
        echo "$@" | tee -a "$OUTPUT_FILE"
    else
        echo "$@"
    fi
}

# Initialiser le fichier de sortie
if [ -n "$OUTPUT_FILE" ]; then
    > "$OUTPUT_FILE"
fi

# En-tête
report "======================================================"
report "  RAPPORT D'AUDIT SERVEUR"
report "  Date    : $(date '+%Y-%m-%d %H:%M:%S')"
report "  Serveur : $(hostname)"
report "======================================================"
report ""

# Charge et cœurs
LOAD1=$(uptime | awk -F'load average:' '{print $2}' | \
    awk -F',' '{print $1}' | tr -d ' ')
LOAD5=$(uptime | awk -F'load average:' '{print $2}' | \
    awk -F',' '{print $2}' | tr -d ' ')
LOAD15=$(uptime | awk -F'load average:' '{print $2}' | \
    awk -F',' '{print $3}' | tr -d ' ')
CORES=$(nproc)
UPTIME=$(uptime -p)

report "--- CHARGE SYSTÈME ---"
report "Uptime  : $UPTIME"
report "Cœurs   : $CORES"
report "Load    : 1min=$LOAD1  5min=$LOAD5  15min=$LOAD15"

# Indicateur saturation CPU
LOAD15_INT=$(echo "$LOAD15" | awk '{printf "%d", $1}')
if [ "$LOAD15_INT" -lt "$CORES" ]; then
    STATUT_CPU="OK"
elif [ "$LOAD15_INT" -lt "$((CORES * 2))" ]; then
    STATUT_CPU="ATTENTION"
else
    STATUT_CPU="CRITIQUE"
fi
report "Saturation CPU : $STATUT_CPU"
report ""

# Mémoire
report "--- MÉMOIRE ---"
MEM_TOTAL=$(free -m | awk '/^Mem:/ {print $2}')
MEM_USED=$(free -m | awk '/^Mem:/ {print $3}')
MEM_AVAIL=$(free -m | awk '/^Mem:/ {print $7}')
MEM_PCT=$((MEM_USED * 100 / MEM_TOTAL))

report "Total     : ${MEM_TOTAL} Mo"
report "Utilisée  : ${MEM_USED} Mo (${MEM_PCT}%)"
report "Disponible: ${MEM_AVAIL} Mo"

if [ "$MEM_PCT" -lt 70 ]; then
    report "Saturation mémoire : OK"
elif [ "$MEM_PCT" -lt 90 ]; then
    report "Saturation mémoire : ATTENTION"
else
    report "Saturation mémoire : CRITIQUE"
fi
report ""

# Top 5 CPU
report "--- TOP 5 PAR CPU ---"
report "$(printf '%-6s %-5s %-5s %s' PID %CPU %MEM COMMANDE)"
ps aux --sort=-%cpu --no-headers | head -5 | \
    awk '{printf "%-6s %-5s %-5s %s\n", $2, $3, $4, $11}' | \
    while read -r line; do report "$line"; done
report ""

# Top 5 mémoire
report "--- TOP 5 PAR MÉMOIRE ---"
report "$(printf '%-6s %-5s %-5s %s' PID %CPU %MEM COMMANDE)"
ps aux --sort=-%mem --no-headers | head -5 | \
    awk '{printf "%-6s %-5s %-5s %s\n", $2, $3, $4, $11}' | \
    while read -r line; do report "$line"; done
report ""

# Processus anormaux
ZOMBIES=$(ps -eo stat= | grep -c 'Z' || echo 0)
DISK_SLEEP=$(ps -eo stat= | grep -c 'D' || echo 0)
report "--- PROCESSUS ANORMAUX ---"
report "Zombies     : $ZOMBIES"
report "Disk sleep  : $DISK_SLEEP"

if [ "$ZOMBIES" -gt 0 ]; then
    report "Détail zombies :"
    ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/' | \
        while read -r line; do report "  $line"; done
fi
report ""

# Résumé
TOTAL_PROCS=$(ps aux --no-headers | wc -l)
report "--- RÉSUMÉ ---"
report "Processus totaux: $TOTAL_PROCS | CPU: $STATUT_CPU | \
Mémoire: ${MEM_PCT}% | Zombies: $ZOMBIES"
report ""
report "======================================================"

if [ -n "$OUTPUT_FILE" ]; then
    echo "Rapport sauvegardé dans : $OUTPUT_FILE"
fi
```

### Correction — Étape 2 : Résoudre les problèmes

```bash
#!/bin/bash
# etape2.sh - Solutions aux scénarios

# -----------------------------------------------
# 2.1 : Processus gourmand
# -----------------------------------------------

# Lancer
yes > /dev/null &
GREEDY_PID=$!
echo "PID gourmand : $GREEDY_PID"

# Observer (snapshot)
ps -p $GREEDY_PID -o pid,stat,%cpu,comm

# Suspendre
kill -STOP $GREEDY_PID
echo "Suspendu. Vérification :"
ps -p $GREEDY_PID -o pid,stat,%cpu,comm
sleep 2

# Reprendre
kill -CONT $GREEDY_PID
echo "Repris."
sleep 1

# Terminer
kill -TERM $GREEDY_PID
sleep 1
if ! kill -0 $GREEDY_PID 2>/dev/null; then
    echo "Processus $GREEDY_PID terminé proprement"
fi

# -----------------------------------------------
# 2.2 : Port occupé
# -----------------------------------------------

# Lancer faux serveur
python3 -m http.server 8080 &
SERVER_PID=$!
echo "Serveur PID : $SERVER_PID"
sleep 1

# Trouver le PID via lsof
PORT_PID=$(lsof -ti :8080)
echo "PID sur port 8080 : $PORT_PID"
echo "Détails :"
ps -p $PORT_PID -o pid,user,comm,args

# Terminer
kill -TERM $PORT_PID
sleep 1
echo "Port 8080 libéré : $(lsof -ti :8080 || echo 'personne')"

# -----------------------------------------------
# 2.3 : Processus orphelin
# -----------------------------------------------

# Lancer l'orphelin
(sleep 3600 &)
sleep 0.5
ORPHAN_PID=$(pgrep -n sleep)  # le plus récent

# Vérifier son PPID
echo "PID orphelin : $ORPHAN_PID"
echo "PPID actuel :"
ps -p $ORPHAN_PID -o pid,ppid,comm

# Le PPID sera 1 (systemd) ou 2 car son parent est mort
# Terminer
kill $ORPHAN_PID
echo "Orphelin terminé"
```

### Correction — Étape 3 : Scripts de gestion

```bash
#!/bin/bash
# process-manager.sh

show_menu() {
    echo ""
    echo "============================"
    echo "  GESTIONNAIRE DE PROCESSUS"
    echo "============================"
    echo "1. Processus actifs (tri CPU)"
    echo "2. Chercher par nom"
    echo "3. Arrêter par PID"
    echo "4. Arrêter par nom"
    echo "5. Libérer un port"
    echo "6. Arborescence d'un processus"
    echo "0. Quitter"
    echo "============================"
    printf "Votre choix : "
}

stop_pid_gracefully() {
    local pid="$1"
    if ! kill -0 "$pid" 2>/dev/null; then
        echo "PID $pid introuvable."
        return 1
    fi

    echo "Envoi de SIGTERM au PID $pid..."
    kill -TERM "$pid"

    local waited=0
    while kill -0 "$pid" 2>/dev/null; do
        sleep 1
        waited=$((waited + 1))
        if [ $waited -ge 5 ]; then
            echo "Délai dépassé."
            read -p "Forcer avec SIGKILL ? (o/N) : " force
            if [ "${force,,}" = "o" ]; then
                kill -9 "$pid"
                echo "PID $pid tué de force."
            fi
            return
        fi
    done
    echo "PID $pid terminé proprement en ${waited}s."
}

while true; do
    show_menu
    read -r choice

    case $choice in
        1)
            echo ""
            ps aux --sort=-%cpu | head -15
            ;;
        2)
            printf "Nom du processus : "
            read -r name
            echo ""
            pgrep -la "$name" || echo "Aucun processus trouvé."
            ;;
        3)
            printf "PID à arrêter : "
            read -r pid
            ps -p "$pid" -o pid,comm,args 2>/dev/null || \
                { echo "PID $pid introuvable."; continue; }
            printf "Confirmer l'arrêt ? (o/N) : "
            read -r confirm
            [ "${confirm,,}" = "o" ] && stop_pid_gracefully "$pid"
            ;;
        4)
            printf "Nom du processus : "
            read -r name
            PIDS=$(pgrep -d' ' "$name" || true)
            if [ -z "$PIDS" ]; then
                echo "Aucun processus '$name' trouvé."
                continue
            fi
            echo "PIDs trouvés : $PIDS"
            printf "Confirmer l'arrêt de tous ? (o/N) : "
            read -r confirm
            if [ "${confirm,,}" = "o" ]; then
                for p in $PIDS; do
                    stop_pid_gracefully "$p"
                done
            fi
            ;;
        5)
            printf "Numéro de port : "
            read -r port
            PID=$(lsof -ti ":$port" 2>/dev/null || true)
            if [ -z "$PID" ]; then
                echo "Port $port libre."
                continue
            fi
            echo "Processus sur le port $port :"
            ps -p "$PID" -o pid,comm,args
            printf "Libérer le port ? (o/N) : "
            read -r confirm
            [ "${confirm,,}" = "o" ] && stop_pid_gracefully "$PID"
            ;;
        6)
            printf "PID racine : "
            read -r pid
            pstree -p "$pid" 2>/dev/null || \
                ps --forest -o pid,ppid,stat,comm --ppid "$pid" \
                    -p "$pid"
            ;;
        0)
            echo "Au revoir."
            exit 0
            ;;
        *)
            echo "Choix invalide."
            ;;
    esac
done
```

```bash
#!/bin/bash
# launch-app.sh

PID_FILE="/tmp/myapp.pid"
LOG_DIR="./logs"
LOG_FILE="$LOG_DIR/app.log"
APP_CMD="sleep 3600"   # Remplacer par la vraie commande

mkdir -p "$LOG_DIR"

# Vérifier si déjà lancée
if [ -f "$PID_FILE" ]; then
    OLD_PID=$(cat "$PID_FILE")
    if kill -0 "$OLD_PID" 2>/dev/null; then
        echo "Application déjà en cours (PID: $OLD_PID)"
        exit 1
    else
        echo "PID obsolète trouvé, nettoyage..."
        rm -f "$PID_FILE"
    fi
fi

# Cleanup si le script est interrompu
cleanup() {
    if [ -f "$PID_FILE" ]; then
        APP_PID=$(cat "$PID_FILE")
        echo "Arrêt de l'application (PID: $APP_PID)..."
        kill -TERM "$APP_PID" 2>/dev/null || true
        rm -f "$PID_FILE"
    fi
    exit 0
}
trap cleanup SIGTERM SIGINT

# Lancer l'application
echo "Lancement de l'application..."
nohup $APP_CMD >> "$LOG_FILE" 2>&1 &
APP_PID=$!

echo "$APP_PID" > "$PID_FILE"
echo "Application lancée (PID: $APP_PID)"
echo "Logs : $LOG_FILE"

# Vérifier le démarrage
sleep 3
if kill -0 "$APP_PID" 2>/dev/null; then
    echo "Démarrage confirmé"
else
    echo "ERREUR : l'application s'est arrêtée immédiatement"
    rm -f "$PID_FILE"
    exit 1
fi

echo "En attente... (Ctrl+C pour arrêter)"
wait "$APP_PID"
```

```bash
#!/bin/bash
# stop-app.sh

PID_FILE="/tmp/myapp.pid"

[ -f "$PID_FILE" ] || { echo "Application non démarrée."; exit 1; }

PID=$(cat "$PID_FILE")
kill -0 "$PID" 2>/dev/null || \
    { echo "PID $PID introuvable."; rm -f "$PID_FILE"; exit 1; }

echo "Arrêt de l'application (PID: $PID)..."
kill -TERM "$PID"

for i in $(seq 1 10); do
    kill -0 "$PID" 2>/dev/null || break
    echo "  Attente... ($i/10)"
    sleep 1
done

if kill -0 "$PID" 2>/dev/null; then
    echo "Timeout : arrêt forcé"
    kill -9 "$PID"
fi

rm -f "$PID_FILE"
echo "Application arrêtée."
```

### Correction — Étape 4 : Watchdog

```bash
#!/bin/bash
# watchdog.sh

APP_CMD="${1:?Usage: $0 \"commande\"}"

START_TIME=$(date +%s)
RESTART_COUNT=0
APP_PID=""

timestamp() {
    date '+%H:%M:%S'
}

# Fonction de lancement
launch() {
    eval "$APP_CMD" &
    APP_PID=$!
    echo "[$(timestamp)] Démarrage de \"$APP_CMD\" (PID: $APP_PID)"
}

# Arrêt propre du watchdog
shutdown() {
    echo ""
    local END_TIME
    END_TIME=$(date +%s)
    local DURATION=$((END_TIME - START_TIME))

    echo "[$(timestamp)] Arrêt du watchdog. Statistiques :"
    echo "  Durée totale    : $DURATION secondes"
    echo "  Redémarrages    : $RESTART_COUNT"
    echo "  Dernier PID     : ${APP_PID:-N/A}"

    # Arrêter l'application supervisée
    if [ -n "$APP_PID" ] && kill -0 "$APP_PID" 2>/dev/null; then
        kill -TERM "$APP_PID" 2>/dev/null
    fi

    exit 0
}

trap shutdown SIGINT SIGTERM

# Lancer la première fois
launch

# Boucle de surveillance
while true; do
    sleep 2

    if ! kill -0 "$APP_PID" 2>/dev/null; then
        # Récupérer le code de sortie si possible
        wait "$APP_PID" 2>/dev/null
        EXIT_CODE=$?

        RESTART_COUNT=$((RESTART_COUNT + 1))
        echo "[$(timestamp)] Processus terminé \
(code: $EXIT_CODE). Redémarrage #$RESTART_COUNT..."

        launch
    fi
done
```

```bash
# Rendre tous les scripts exécutables
chmod +x audit.sh etape2.sh process-manager.sh \
         launch-app.sh stop-app.sh watchdog.sh

# Tester le watchdog
./watchdog.sh "sleep 5"
# Laisser tourner 30 secondes, puis Ctrl+C
```
