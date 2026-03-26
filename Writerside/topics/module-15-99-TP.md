# TP : Déployer et superviser une application Node.js avec systemd

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe de développement de TechAgri, une
startup qui développe une API météo pour les agriculteurs. L'équipe
DevOps vient de vous confier la responsabilité du déploiement de la
version 2.0 de l'API sur le nouveau serveur de production Ubuntu 22.04.

L'application est une API REST en Node.js qui expose plusieurs
endpoints météorologiques. Elle doit être déployée comme un service
systemd robuste, avec démarrage automatique, supervision, et journaux
accessibles. L'ancienne version était lancée manuellement dans un
`screen`, ce qui causait des problèmes à chaque redémarrage du
serveur. Votre objectif est de mettre en place une solution
professionnelle et pérenne.

En parallèle, un Nginx est déjà installé sur le serveur et doit
servir de reverse proxy devant l'API. Vous devrez également configurer
la supervision des deux services et mettre en place un script de
diagnostic rapide.

### Objectifs du TP

- Déployer une application Node.js comme service systemd selon les
  bonnes pratiques (utilisateur dédié, fichier d'environnement
  sécurisé, redémarrage automatique)
- Configurer Nginx comme reverse proxy devant l'application
- Manipuler les commandes `systemctl` pour gérer le cycle de vie
  des services
- Diagnostiquer des pannes en utilisant `journalctl`
- Écrire un script Bash de supervision qui interroge l'état des
  services

### Durée estimée

3 à 4 heures

### Prérequis techniques

- Serveur Ubuntu 22.04 ou VM locale avec accès sudo
- Node.js installé (`node --version` doit retourner une version)
- Nginx installé (`sudo apt install nginx`)
- Modules précédents suivis : shell, permissions, scripting Bash,
  réseau (curl), systemd (parties 1, 2 et 3 de ce module)

---

## Étape 1 : Préparer l'environnement de déploiement

### 1.1 Créer l'utilisateur et la structure de répertoires

La première règle de sécurité pour un service en production : ne
jamais faire tourner l'application en `root`. Créez un utilisateur
système dédié et la structure de fichiers.

```bash
# Créer l'utilisateur système (sans shell de connexion, sans home)
sudo useradd \
    --system \
    --no-create-home \
    --shell /bin/false \
    techagri

# Créer la structure de répertoires
sudo mkdir -p /opt/api-techagri
sudo mkdir -p /var/log/api-techagri

# Attribuer les permissions
sudo chown -R techagri:techagri /opt/api-techagri
sudo chown -R techagri:techagri /var/log/api-techagri
```

### 1.2 Créer l'application Node.js

Pour ce TP, nous allons créer une API minimaliste simulant des
données météo.

```bash
# Créer le fichier principal de l'application
sudo tee /opt/api-techagri/index.js > /dev/null << 'EOF'
const http = require('http');
const os = require('os');

const PORT = process.env.PORT || 3000;
const API_KEY = process.env.API_KEY;

// Données météo simulées
const meteoData = {
    paris: { temp: 12, humidity: 78, condition: 'nuageux' },
    lyon: { temp: 15, humidity: 65, condition: 'ensoleillé' },
    bordeaux: { temp: 18, humidity: 72, condition: 'partiellement nuageux' }
};

const server = http.createServer((req, res) => {
    // Vérification de la clé API
    const url = new URL(req.url, `http://localhost:${PORT}`);
    const key = url.searchParams.get('key');

    if (req.url === '/health') {
        res.writeHead(200, {'Content-Type': 'application/json'});
        res.end(JSON.stringify({
            status: 'OK',
            hostname: os.hostname(),
            uptime: process.uptime(),
            env: process.env.NODE_ENV
        }));
        return;
    }

    if (!API_KEY || key !== API_KEY) {
        res.writeHead(401, {'Content-Type': 'application/json'});
        res.end(JSON.stringify({ error: 'Clé API invalide ou manquante' }));
        return;
    }

    if (req.url.startsWith('/meteo')) {
        const city = url.searchParams.get('ville') || 'paris';
        const data = meteoData[city.toLowerCase()];

        if (!data) {
            res.writeHead(404, {'Content-Type': 'application/json'});
            res.end(JSON.stringify({ error: 'Ville non trouvée' }));
            return;
        }

        res.writeHead(200, {'Content-Type': 'application/json'});
        res.end(JSON.stringify({ ville: city, ...data }));
        return;
    }

    res.writeHead(404, {'Content-Type': 'application/json'});
    res.end(JSON.stringify({ error: 'Route non trouvée' }));
});

server.listen(PORT, () => {
    console.log(
        `[${new Date().toISOString()}] API TechAgri démarrée sur le port ${PORT}`
    );
    console.log(`Environnement : ${process.env.NODE_ENV}`);
});

// Gestion des erreurs non capturées
process.on('uncaughtException', (err) => {
    console.error(`[${new Date().toISOString()}] Erreur non capturée :`, err);
    process.exit(1);
});
EOF

# Donner la propriété à l'utilisateur techagri
sudo chown techagri:techagri /opt/api-techagri/index.js
```

### 1.3 Créer le fichier d'environnement

```bash
sudo tee /opt/api-techagri/.env > /dev/null << 'EOF'
NODE_ENV=production
PORT=3000
API_KEY=techagri-secret-2024
LOG_LEVEL=info
EOF

# Sécuriser le fichier (seul techagri peut le lire)
sudo chown techagri:techagri /opt/api-techagri/.env
sudo chmod 600 /opt/api-techagri/.env

# Vérifier les permissions
ls -la /opt/api-techagri/
```

Vérifiez que le résultat ressemble à ceci :

```
total 12
drwxr-xr-x 2 techagri techagri ...
-rw------- 1 techagri techagri ... .env
-rw-r--r-- 1 techagri techagri ... index.js
```

---

## Étape 2 : Créer et activer le service systemd

### 2.1 Écrire le fichier d'unité

```bash
sudo tee /etc/systemd/system/api-techagri.service > /dev/null << 'EOF'
[Unit]
Description=API Météo TechAgri - Version 2.0
Documentation=https://docs.techagri.example.com
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=techagri
Group=techagri
WorkingDirectory=/opt/api-techagri
EnvironmentFile=/opt/api-techagri/.env

ExecStart=/usr/bin/node /opt/api-techagri/index.js

# Redémarrage automatique en cas d'échec
Restart=on-failure
RestartSec=5
StartLimitBurst=5
StartLimitInterval=60

# Journalisation dans un fichier dédié en plus du journal systemd
StandardOutput=append:/var/log/api-techagri/app.log
StandardError=append:/var/log/api-techagri/error.log

# Sécurité
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
EOF
```

### 2.2 Activer et démarrer le service

```bash
# Recharger systemd pour prendre en compte le nouveau fichier
sudo systemctl daemon-reload

# Activer le service au démarrage
sudo systemctl enable api-techagri

# Démarrer le service
sudo systemctl start api-techagri

# Vérifier l'état
systemctl status api-techagri
```

La sortie doit montrer `Active: active (running)`. Vérifiez aussi
que l'application répond :

```bash
# Tester l'endpoint de santé
curl http://localhost:3000/health

# Tester un endpoint météo (sans clé = 401)
curl http://localhost:3000/meteo?ville=paris

# Tester avec la clé API
curl "http://localhost:3000/meteo?ville=paris&key=techagri-secret-2024"
```

### 2.3 Vérifier les journaux du service

```bash
# Journaux systemd
journalctl -u api-techagri -n 20

# Journaux dans les fichiers dédiés
cat /var/log/api-techagri/app.log
cat /var/log/api-techagri/error.log
```

---

## Étape 3 : Configurer Nginx comme reverse proxy

### 3.1 Créer la configuration Nginx

Nginx va écouter sur le port 80 et transmettre les requêtes à
l'API qui écoute sur le port 3000.

```bash
sudo tee /etc/nginx/sites-available/api-techagri << 'EOF'
server {
    listen 80;
    server_name localhost;

    # Logs dédiés à l'API
    access_log /var/log/nginx/api-techagri-access.log;
    error_log /var/log/nginx/api-techagri-error.log;

    location / {
        # Transmettre les requêtes à l'API Node.js
        proxy_pass http://127.0.0.1:3000;

        # En-têtes pour que l'application connaisse le vrai client
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        # Timeouts
        proxy_connect_timeout 5s;
        proxy_read_timeout 30s;
    }

    # Endpoint de santé direct (sans passer par le proxy)
    location /nginx-status {
        return 200 "nginx OK\n";
        add_header Content-Type text/plain;
    }
}
EOF

# Activer la configuration
sudo ln -s /etc/nginx/sites-available/api-techagri \
    /etc/nginx/sites-enabled/api-techagri

# Désactiver la configuration par défaut si nécessaire
sudo rm -f /etc/nginx/sites-enabled/default

# Tester la configuration
sudo nginx -t

# Recharger Nginx (sans interruption de service)
sudo systemctl reload nginx
```

### 3.2 Tester la configuration complète

```bash
# Tester via Nginx (port 80)
curl http://localhost/health
curl "http://localhost/meteo?ville=lyon&key=techagri-secret-2024"

# Vérifier les logs Nginx
journalctl -u nginx -n 10
tail -f /var/log/nginx/api-techagri-access.log
```

---

## Étape 4 : Superviser et diagnostiquer

### 4.1 Simuler et diagnostiquer une panne

Vous allez simuler une panne de l'application et utiliser
`journalctl` pour diagnostiquer le problème.

```bash
# Arrêter brutalement l'application
PID=$(systemctl show api-techagri --property=MainPID --value)
sudo kill -9 "$PID"

# Observer le comportement de systemd
# (systemd devrait redémarrer l'application dans 5 secondes)
watch -n 1 "systemctl status api-techagri | head -10"

# Pendant ce temps, observer les logs en temps réel dans un
# autre terminal
journalctl -u api-techagri -f
```

Observez les messages de systemd indiquant le crash et le
redémarrage automatique. Notez l'heure du crash et le délai
de redémarrage.

### 4.2 Écrire un script de supervision

Créez un script Bash qui vérifie l'état des services et produit
un rapport de supervision.

```bash
sudo tee /opt/supervision/check-services.sh > /dev/null << 'SCRIPT'
#!/bin/bash
# Script de supervision des services TechAgri
# Usage : ./check-services.sh

set -euo pipefail

# Liste des services à superviser
SERVICES=("api-techagri" "nginx")
REPORT_FILE="/tmp/supervision-$(date +%Y%m%d-%H%M%S).txt"
ERRORS=0

# Couleurs pour la sortie terminal
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m' # Reset

log_to_file() {
    echo "$1" >> "$REPORT_FILE"
}

check_service() {
    local service="$1"
    local status

    # is-active retourne "active" ou autre chose
    status=$(systemctl is-active "$service" 2>/dev/null || true)

    log_to_file "Service $service : $status"

    if [ "$status" = "active" ]; then
        echo -e "  [${GREEN}OK${NC}] $service : actif"
    else
        echo -e "  [${RED}KO${NC}] $service : $status"
        ERRORS=$((ERRORS + 1))

        # Récupérer les dernières erreurs du service
        log_to_file "--- Dernières erreurs de $service ---"
        journalctl -u "$service" -n 10 -p err \
            --no-pager >> "$REPORT_FILE" 2>/dev/null || true
        log_to_file ""
    fi
}

check_http() {
    local url="$1"
    local label="$2"
    local http_code

    http_code=$(curl -s -o /dev/null -w "%{http_code}" \
        --max-time 5 "$url" 2>/dev/null || echo "000")

    log_to_file "HTTP $label ($url) : $http_code"

    if [ "$http_code" = "200" ]; then
        echo -e "  [${GREEN}OK${NC}] HTTP $label : 200"
    else
        echo -e "  [${YELLOW}WARN${NC}] HTTP $label : $http_code"
        ERRORS=$((ERRORS + 1))
    fi
}

# En-tête du rapport
echo "============================================"
echo "  SUPERVISION TECHAGRI - $(date)"
echo "============================================"
log_to_file "Rapport de supervision - $(date)"
log_to_file "Serveur : $(hostname)"
log_to_file ""

# Vérification des services
echo ""
echo "Services systemd :"
log_to_file "=== Services ==="
for service in "${SERVICES[@]}"; do
    check_service "$service"
done

# Vérifications HTTP
echo ""
echo "Points de contrôle HTTP :"
log_to_file ""
log_to_file "=== HTTP ==="
check_http "http://localhost/health" "API (via Nginx)"
check_http "http://localhost/nginx-status" "Nginx status"

# Résumé
echo ""
echo "============================================"
if [ "$ERRORS" -eq 0 ]; then
    echo -e "  Résultat : ${GREEN}TOUT EST OK${NC}"
else
    echo -e "  Résultat : ${RED}$ERRORS problème(s) détecté(s)${NC}"
    echo "  Rapport complet : $REPORT_FILE"
fi
echo "============================================"

exit "$ERRORS"
SCRIPT

sudo mkdir -p /opt/supervision
sudo mv /opt/supervision/check-services.sh /opt/supervision/check-services.sh
sudo chmod +x /opt/supervision/check-services.sh

# Tester le script
/opt/supervision/check-services.sh
```

### 4.3 Explorer les journaux croisés

Répondez aux questions suivantes en utilisant `journalctl` :

```bash
# Quand l'API a-t-elle démarré pour la première fois aujourd'hui ?
journalctl -u api-techagri --since "today" \
    | grep "Démarré\|started\|Started"

# Combien de fois a-t-elle été redémarrée depuis ce matin ?
journalctl -u api-techagri --since "today" \
    | grep -c "Started\|Restarting"

# Y a-t-il eu des requêtes avec des erreurs 4xx via Nginx ?
journalctl -u nginx --since "today" --no-pager \
    | grep -E '" (4|5)[0-9]{2} '

# Afficher les 5 dernières minutes de logs des deux services
journalctl -u api-techagri -u nginx \
    --since "5 minutes ago"
```

---

## Correction du TP {collapsible="true"}

### Récapitulatif des commandes clés

Cette correction présente les points d'attention et les erreurs
courantes plutôt que de répéter chaque commande déjà fournie dans
les étapes.

**Étape 1 — Points d'attention**

La création de l'utilisateur système avec `--no-create-home` et
`--shell /bin/false` est une bonne pratique de sécurité. Si vous
oubliez `--shell /bin/false`, l'utilisateur pourrait se connecter
(théoriquement). La commande `id techagri` vous permet de vérifier
que l'utilisateur a bien été créé.

Les permissions `600` sur `.env` sont cruciales : sans elles, les
mots de passe et clés API seraient lisibles par tous les utilisateurs
du système.

**Étape 2 — Erreurs fréquentes**

La directive `StandardOutput=append:/var/log/...` dans le fichier
d'unité écrit les logs dans un fichier ET dans le journal systemd.
Si le répertoire `/var/log/api-techagri/` n'existe pas ou
n'appartient pas à `techagri`, le service démarre mais ne peut pas
écrire les logs, ce qui peut déclencher des erreurs. Toujours créer
et chown les répertoires de logs avant de démarrer le service.

Si `systemctl start api-techagri` retourne une erreur, la première
chose à faire est :

```bash
journalctl -u api-techagri -n 30 --no-pager
```

**Étape 3 — Test du reverse proxy**

Si `curl http://localhost/health` retourne une erreur 502, cela
signifie que Nginx ne peut pas joindre l'API sur le port 3000.
Vérifiez que l'API tourne bien (`systemctl status api-techagri`)
et que le port est correct dans la configuration Nginx.

```bash
# Diagnostiquer un 502
ss -tlnp | grep 3000
# Si rien n'apparaît, l'API ne tourne pas sur ce port
```

**Étape 4 — Comportement du redémarrage automatique**

Après un `kill -9`, systemd attend `RestartSec=5` secondes avant
de redémarrer. Pendant cette fenêtre, les requêtes vers l'API
retournent 502. C'est pourquoi les politiques de redémarrage et les
health checks des load balancers sont importants en production.

Si le service dépasse `StartLimitBurst=5` redémarrages en
`StartLimitInterval=60` secondes, systemd arrête de redémarrer
et le service passe en état `failed`. Pour le récupérer :

```bash
sudo systemctl reset-failed api-techagri
sudo systemctl start api-techagri
```

**Vérification finale**

```bash
# État complet des deux services
systemctl status api-techagri nginx

# Test de bout en bout via Nginx
curl -s "http://localhost/meteo?ville=bordeaux&key=techagri-secret-2024" \
    | python3 -m json.tool

# Résultat attendu :
# {
#     "ville": "bordeaux",
#     "temp": 18,
#     "humidity": 72,
#     "condition": "partiellement nuageux"
# }

# Lancer le script de supervision
/opt/supervision/check-services.sh
```
