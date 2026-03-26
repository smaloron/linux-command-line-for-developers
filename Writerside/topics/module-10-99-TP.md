# TP : Déploiement et diagnostic réseau d'une API REST

## Introduction

### Contexte du TP

Vous rejoignez l'équipe infrastructure de Velolib, une startup qui
développe une application de location de vélos. L'équipe vient de
terminer le développement d'une nouvelle API REST et vous confie la
tâche de la déployer sur un serveur de staging, de la sécuriser, et
de mettre en place les outils de diagnostic réseau nécessaires pour
surveiller son bon fonctionnement.

L'API est une application Node.js qui expose des endpoints pour
gérer les vélos, les stations et les locations. Elle doit communiquer
avec une base de données PostgreSQL et un cache Redis. Un reverse proxy
Nginx est prévu pour servir le trafic HTTPS.

Votre rôle dans ce TP est double : opérationnel (déployer et sécuriser
l'infrastructure) et diagnostic (construire les outils pour surveiller
et déboguer cette infrastructure).

Vous travaillerez sur votre machine locale ou une machine virtuelle
Ubuntu 22.04 ou 24.04. Les commandes qui nécessitent des services
distants seront adaptées pour fonctionner en local (localhost).

### Objectifs du TP

- Configurer un pare-feu ufw adapté à une architecture web typique
- Diagnostiquer la connectivité et la disponibilité de services réseau
- Tester une API REST avec `curl` et `jq` de façon systématique
- Écrire un script de monitoring réseau complet
- Configurer SSH pour un accès sécurisé à un environnement distant

### Durée estimée

3 heures

### Prérequis techniques

- Ubuntu 22.04 ou 24.04 (ou WSL2 sur Windows)
- Packages installés : `curl`, `jq`, `net-tools` ou `iproute2`, `ufw`,
  `netcat` (`nc`), `openssh-client`

```bash
# Vérification des prérequis
sudo apt update
sudo apt install -y curl jq ufw netcat-openbsd openssh-client
```

---

## Étape 1 : Mise en place de l'environnement

### 1.1 Démarrage d'une API de test locale

Pour simuler l'environnement de staging sans avoir besoin d'un vrai
serveur Node.js, nous allons utiliser `json-server`, un outil qui crée
une fausse API REST à partir d'un fichier JSON.

```bash
# Installer json-server (nécessite Node.js)
# Si Node.js n'est pas installé : sudo apt install nodejs npm
npm install -g json-server

# Créer les données de l'API Velolib
mkdir -p ~/velolib-tp && cd ~/velolib-tp

cat > db.json << 'EOF'
{
  "stations": [
    {
      "id": 1,
      "name": "Gare du Nord",
      "address": "18 Rue de Dunkerque, Paris",
      "capacity": 30,
      "available_bikes": 12,
      "lat": 48.8809,
      "lng": 2.3553
    },
    {
      "id": 2,
      "name": "République",
      "address": "Place de la République, Paris",
      "capacity": 25,
      "available_bikes": 8,
      "lat": 48.8673,
      "lng": 2.3629
    },
    {
      "id": 3,
      "name": "Bastille",
      "address": "Place de la Bastille, Paris",
      "capacity": 20,
      "available_bikes": 15,
      "lat": 48.8533,
      "lng": 2.3692
    }
  ],
  "bikes": [
    {"id": 1, "station_id": 1, "type": "classique", "status": "available"},
    {"id": 2, "station_id": 1, "type": "electrique", "status": "available"},
    {"id": 3, "station_id": 2, "type": "classique", "status": "maintenance"},
    {"id": 4, "station_id": 3, "type": "electrique", "status": "available"}
  ],
  "rentals": [
    {
      "id": 1,
      "bike_id": 1,
      "user": "alice@velolib.fr",
      "start_station": 1,
      "end_station": 2,
      "duration_minutes": 25
    }
  ]
}
EOF

# Démarrer l'API en arrière-plan sur le port 3000
json-server --watch db.json --port 3000 &
API_PID=$!
echo "API démarrée (PID: ${API_PID}) sur le port 3000"

# Vérifier qu'elle répond
sleep 1
curl -s http://localhost:3000/stations | jq '.[0]'
```

### 1.2 Vérification de l'environnement

Avant de configurer le pare-feu, inventoriez les services actifs sur
votre machine.

```bash
# Lister tous les ports en écoute
sudo ss -tlnp

# Notez dans un fichier les ports ouverts avant configuration pare-feu
sudo ss -tlnp > ~/velolib-tp/ports-before-firewall.txt
cat ~/velolib-tp/ports-before-firewall.txt
```

**Question** : quels services sont déjà en écoute sur votre machine ?
Sur quelles interfaces écoutent-ils ?

---

## Étape 2 : Diagnostic réseau de base

### 2.1 Tester la connectivité de l'API

Utilisez les outils vus en cours pour diagnostiquer l'état de votre
API locale.

```bash
cd ~/velolib-tp

# Test 1 : connectivité de base
ping -c 3 127.0.0.1

# Test 2 : est-ce que le port 3000 répond ?
nc -zv localhost 3000

# Test 3 : quel processus écoute sur 3000 ?
sudo lsof -i :3000

# Test 4 : premier appel API
curl -s http://localhost:3000/stations

# Test 5 : afficher les en-têtes de réponse
curl -I http://localhost:3000/stations
```

### 2.2 Exploration de l'API avec curl et jq

Créez un fichier `test-api.sh` qui teste chaque endpoint de l'API et
présente les résultats de façon claire.

```bash
cat > ~/velolib-tp/test-api.sh << 'EOF'
#!/bin/bash
# test-api.sh — Tests de l'API Velolib

set -euo pipefail

BASE_URL="http://localhost:3000"
FAILURES=0

run_test() {
    local name="$1"
    local url="$2"
    local expected_code="${3:-200}"

    HTTP_CODE=$(curl -s -o /tmp/response.json \
        -w "%{http_code}" "${url}")

    if [ "${HTTP_CODE}" = "${expected_code}" ]; then
        echo "[OK] ${name} (HTTP ${HTTP_CODE})"
        # Afficher le nombre d'éléments si c'est un tableau
        COUNT=$(jq 'if type == "array" then length else 1 end' \
            /tmp/response.json 2>/dev/null || echo "?")
        echo "     ${COUNT} élément(s) retourné(s)"
    else
        echo "[ECHEC] ${name} (attendu: ${expected_code}, reçu: ${HTTP_CODE})"
        FAILURES=$((FAILURES + 1))
    fi
}

echo "=== Tests API Velolib ==="
echo ""

run_test "Liste des stations" "${BASE_URL}/stations"
run_test "Station par ID" "${BASE_URL}/stations/1"
run_test "Station inexistante" "${BASE_URL}/stations/999" "404"
run_test "Liste des vélos" "${BASE_URL}/bikes"
run_test "Vélos disponibles" "${BASE_URL}/bikes?status=available"
run_test "Liste des locations" "${BASE_URL}/rentals"

echo ""
echo "=== Analyse des données ==="

# Nombre de vélos par statut
echo "Vélos par statut :"
curl -s "${BASE_URL}/bikes" | \
    jq 'group_by(.status) | .[] | "\(.[0].status): \(length)"'

# Station avec le plus de vélos disponibles
echo ""
echo "Station la plus disponible :"
curl -s "${BASE_URL}/stations" | \
    jq 'max_by(.available_bikes) | "\(.name): \(.available_bikes) vélos"'

echo ""
if [ "${FAILURES}" -eq 0 ]; then
    echo "Tous les tests sont passés."
else
    echo "${FAILURES} test(s) en échec."
    exit 1
fi
EOF

chmod +x ~/velolib-tp/test-api.sh
./test-api.sh
```

---

## Étape 3 : Configuration du pare-feu

### 3.1 Définir la politique de sécurité

Sur le serveur de staging Velolib, la politique de sécurité réseau
est la suivante :

- Port `22` (SSH) : accessible uniquement depuis `127.0.0.1`
  (en TP on simule l'accès local)
- Port `80` (HTTP) et `443` (HTTPS) : accessibles depuis partout
- Port `3000` (API Node.js) : accessible uniquement en local
- Tous les autres ports : bloqués

### 3.2 Appliquer la configuration

```bash
# ATTENTION : sur une vraie machine distante, vérifiez toujours
# que la règle SSH est en place avant d'activer ufw !

# Vérifier l'état actuel
sudo ufw status

# Configurer la politique
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Règles d'accès
sudo ufw allow 22/tcp        # SSH
sudo ufw allow 80/tcp        # HTTP
sudo ufw allow 443/tcp       # HTTPS

# En TP : autoriser l'API en local (pour les tests)
# Sur un vrai serveur : UNIQUEMENT si Nginx est configuré
sudo ufw allow from 127.0.0.1 to any port 3000

# Activer
sudo ufw enable

# Vérifier
sudo ufw status verbose
```

### 3.3 Vérifier que les règles fonctionnent

```bash
# L'API doit toujours répondre en local
curl -s http://localhost:3000/stations | jq 'length'

# Simuler un accès depuis l'extérieur (en changeant l'interface)
# Sur une vraie machine, vous testeriez depuis une autre IP
# Ici on vérifie juste que la configuration est correcte
sudo ufw status numbered
```

---

## Étape 4 : Script de monitoring réseau

### 4.1 Construire un outil de surveillance

Créez un script `monitor.sh` qui sera exécuté régulièrement pour
vérifier l'état de l'infrastructure Velolib.

```bash
cat > ~/velolib-tp/monitor.sh << 'SCRIPT'
#!/bin/bash
# monitor.sh — Surveillance de l'infrastructure Velolib

set -uo pipefail

# Configuration
API_URL="http://localhost:3000"
LOG_FILE=~/velolib-tp/monitor.log
ALERT_THRESHOLD_MS=500   # alerte si réponse > 500ms
FAILURES=0

# Journalisation
log() {
    local level="$1"
    local message="$2"
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] [${level}] ${message}" | \
        tee -a "${LOG_FILE}"
}

# Mesurer le temps de réponse d'un endpoint
check_endpoint() {
    local name="$1"
    local url="$2"
    local expected_code="${3:-200}"

    RESULT=$(curl -s -o /tmp/monitor_response.json \
        -w "%{http_code} %{time_total}" \
        --connect-timeout 5 \
        "${url}" 2>/dev/null || echo "000 0")

    HTTP_CODE=$(echo "${RESULT}" | awk '{print $1}')
    TIME_MS=$(echo "${RESULT}" | \
        awk '{printf "%d", $2 * 1000}')

    if [ "${HTTP_CODE}" = "${expected_code}" ]; then
        if [ "${TIME_MS}" -gt "${ALERT_THRESHOLD_MS}" ]; then
            log "WARN" "${name} lent : ${TIME_MS}ms \
(seuil : ${ALERT_THRESHOLD_MS}ms)"
            FAILURES=$((FAILURES + 1))
        else
            log "INFO" "${name} OK : ${TIME_MS}ms"
        fi
    else
        log "ERROR" "${name} ECHEC : HTTP ${HTTP_CODE} (attendu ${expected_code})"
        FAILURES=$((FAILURES + 1))
    fi
}

# Vérifier qu'un port est accessible
check_port() {
    local name="$1"
    local host="$2"
    local port="$3"

    if nc -z -w 3 "${host}" "${port}" 2>/dev/null; then
        log "INFO" "Port ${port} (${name}) : accessible"
    else
        log "ERROR" "Port ${port} (${name}) : INACCESSIBLE"
        FAILURES=$((FAILURES + 1))
    fi
}

log "INFO" "=== Début du monitoring ==="

# Vérifications réseau
check_port "API Velolib" "localhost" 3000

# Vérifications applicatives
check_endpoint "Health API" "${API_URL}/stations"
check_endpoint "Stations" "${API_URL}/stations"
check_endpoint "Vélos" "${API_URL}/bikes"
check_endpoint "Page inexistante" "${API_URL}/inexistant" "404"

# Métriques métier
AVAILABLE_BIKES=$(curl -s "${API_URL}/bikes?status=available" | \
    jq 'length' 2>/dev/null || echo "?")
log "INFO" "Vélos disponibles : ${AVAILABLE_BIKES}"

log "INFO" "=== Fin du monitoring (${FAILURES} erreur(s)) ==="

exit "${FAILURES}"
SCRIPT

chmod +x ~/velolib-tp/monitor.sh
./monitor.sh
```

### 4.2 Lire les logs de monitoring

```bash
# Afficher les logs du monitoring
cat ~/velolib-tp/monitor.log

# Filtrer par niveau
grep "\[ERROR\]" ~/velolib-tp/monitor.log
grep "\[WARN\]" ~/velolib-tp/monitor.log

# Compter les erreurs
grep -c "\[ERROR\]" ~/velolib-tp/monitor.log || echo "0 erreur"
```

---

## Étape 5 : Simulation d'incident et diagnostic

### 5.1 Simulation d'une panne

```bash
# Arrêter l'API pour simuler une panne
kill "${API_PID}" 2>/dev/null || \
    pkill -f "json-server" 2>/dev/null || true
echo "API arrêtée. Simulation de panne en cours..."

# Lancer le monitoring : il doit détecter la panne
~/velolib-tp/monitor.sh || true  # ne pas arrêter le TP sur l'erreur

# Vérifier les logs d'erreur
grep "\[ERROR\]" ~/velolib-tp/monitor.log | tail -5
```

### 5.2 Diagnostic de la panne

```bash
cat > ~/velolib-tp/diagnose.sh << 'SCRIPT'
#!/bin/bash
# diagnose.sh — Diagnostic d'incident Velolib

echo "=== Diagnostic de l'infrastructure Velolib ==="
echo "Date : $(date)"
echo ""

echo "--- Connectivité de base ---"
if ping -c 1 -q 127.0.0.1 > /dev/null 2>&1; then
    echo "[OK] Loopback (127.0.0.1)"
else
    echo "[ECHEC] Loopback inaccessible - problème réseau grave"
fi

echo ""
echo "--- État des ports ---"
echo "Ports en écoute :"
ss -tlnp | grep -E ":(3000|80|443|22)" || echo "  Aucun port applicatif en écoute"

echo ""
echo "--- API Velolib (port 3000) ---"
if nc -z -w 2 localhost 3000 2>/dev/null; then
    echo "[OK] Port 3000 accessible"
    HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" \
        --connect-timeout 3 http://localhost:3000/stations)
    echo "     Code HTTP /stations : ${HTTP_CODE}"
else
    echo "[ECHEC] Port 3000 inaccessible"
    echo "Processus utilisant le port 3000 :"
    sudo lsof -i :3000 2>/dev/null || echo "  Aucun processus"
fi

echo ""
echo "--- Processus json-server ---"
if pgrep -f "json-server" > /dev/null 2>&1; then
    echo "[OK] json-server en cours d'exécution"
    pgrep -a -f "json-server"
else
    echo "[ECHEC] json-server n'est pas démarré"
    echo "Pour redémarrer : cd ~/velolib-tp && json-server \\"
    echo "                  --watch db.json --port 3000 &"
fi

echo ""
echo "--- Résumé ---"
echo "Consultez les logs : ~/velolib-tp/monitor.log"
SCRIPT

chmod +x ~/velolib-tp/diagnose.sh
~/velolib-tp/diagnose.sh
```

### 5.3 Résolution de la panne

```bash
# Redémarrer l'API
cd ~/velolib-tp
json-server --watch db.json --port 3000 &
sleep 2

# Vérifier que l'API est revenue
~/velolib-tp/monitor.sh
echo "Panne résolue."
```

---

## Correction du TP {collapsible="true"}

### Analyse de l'étape 1.2 (inventaire des ports)

La commande `sudo ss -tlnp` devrait typiquement montrer sur une machine
Ubuntu fraîche :
- Port `22` : sshd (si SSH installé)
- Éventuellement d'autres services selon votre configuration

Après démarrage de json-server, le port `3000` doit apparaître :
```
LISTEN  0  128  0.0.0.0:3000  0.0.0.0:*  users:(("node",pid=XXXX,...))
```

### Analyse de l'étape 2.2 (exploration API)

La sortie attendue de `test-api.sh` doit montrer que :
- Les endpoints principaux retournent 200
- L'endpoint inexistant retourne 404 (json-server gère cela nativement)
- L'analyse avec `jq` fonctionne : 2 vélos disponibles, 1 en maintenance

Commandes jq utilisées :
- `group_by(.status)` : regroupe les vélos par statut
- `max_by(.available_bikes)` : trouve la station la plus disponible

### Analyse de l'étape 3 (pare-feu)

La configuration ufw finale doit ressembler à :
```
To              Action  From
--              ------  ----
22/tcp          ALLOW   Anywhere
80/tcp          ALLOW   Anywhere
443/tcp         ALLOW   Anywhere
3000            ALLOW   127.0.0.1
```

L'API reste accessible en local (tests) mais pas depuis l'extérieur.
Sur un vrai serveur, le port 3000 ne serait autorisé que si Nginx
sert de proxy — ou pas du tout, Nginx passant par un socket Unix.

### Analyse de l'étape 4 (monitoring)

Le script `monitor.sh` illustre plusieurs techniques importantes :
- Utilisation de `curl -w` pour mesurer le temps de réponse
- Logging avec timestamp via `tee` (sortie console ET fichier)
- Vérification combinée du code HTTP et des performances
- Code de sortie non nul en cas d'erreur (pour intégration CI/CD)

### Analyse de l'étape 5 (incident)

Lors de la panne simulée, `diagnose.sh` devrait afficher :
```
[ECHEC] Port 3000 inaccessible
  Aucun processus
[ECHEC] json-server n'est pas démarré
```

Cette approche structurée de diagnostic (connectivité → ports →
processus) est la méthode à suivre systématiquement lors d'un incident
réel. Elle évite de chercher un bug applicatif alors que le service
n'est simplement pas démarré.

### Points de vigilance

Le pare-feu doit être configuré avant le déploiement, pas après. Sur
un vrai serveur, l'ordre est critique : si vous activez ufw sans règle
SSH, vous perdez l'accès à distance. Testez toujours la connexion SSH
dans une session séparée pendant la configuration.

Le monitoring doit être idempotent : il peut être relancé autant de
fois que nécessaire sans effet de bord. Le fichier de log grossit à
chaque exécution — en production, on utilise `logrotate` pour limiter
sa taille.
