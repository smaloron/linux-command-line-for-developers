# TP : Projet intégrateur — Déployer une application web sur Linux

## Introduction

### Contexte du TP

Vous venez de rejoindre l'équipe technique d'une startup qui développe
une application de gestion de projets appelée "TaskFlow". Le CTO vous
confie votre première mission en autonomie : déployer la version 1.0 de
l'application sur un nouveau serveur VPS Ubuntu 22.04.

L'application est une API REST Node.js avec une base de données PostgreSQL.
Elle doit être accessible en HTTPS, maintenue en vie par systemd, proxifiée
par Nginx, et sauvegardée automatiquement chaque nuit. Un script de
déploiement réutilisable doit permettre aux futures mises à jour de se
faire en une seule commande.

Ce projet intégrateur combine toutes les compétences acquises dans les
modules et les ateliers précédents. Vous travaillez ici comme vous le
feriez dans un contexte professionnel réel.

### Objectifs du TP

- Provisionner un serveur Linux depuis zéro (sécurité, utilisateurs, paquets)
- Déployer une application Node.js avec Nginx et systemd
- Configurer HTTPS avec Certbot (ou certificat auto-signé en environnement
  de test)
- Mettre en place une sauvegarde automatique de la base de données
- Écrire un script de déploiement complet et réutilisable
- Diagnostiquer et corriger des problèmes courants lors du déploiement

### Durée estimée

4 à 6 heures (peut être réparti sur deux sessions)

### Prérequis techniques

- Un serveur Ubuntu 22.04 avec accès `sudo` (VPS, VM, ou Vagrant)
- Clé SSH générée sur votre poste de travail
- Node.js 20+ installé sur le serveur (ou à installer lors du TP)
- PostgreSQL 15+ (ou à installer lors du TP)
- Nginx (ou à installer lors du TP)
- Certbot (pour HTTPS en environnement avec nom de domaine réel)

---

## Étape 1 : Sécuriser le serveur

### 1.1 Connexion initiale et première sécurisation

```bash
# Connexion au serveur en tant que root (première connexion)
ssh root@adresse-ip-serveur

# Mettre à jour le système en priorité
apt update && apt upgrade -y

# Installer les outils essentiels
apt install -y \
    curl \
    git \
    tree \
    htop \
    jq \
    fail2ban \
    ufw \
    unattended-upgrades
```

### 1.2 Créer un utilisateur de déploiement

Ne travaillez jamais en root. Créez un utilisateur dédié qui aura les droits
`sudo` pour les opérations ponctuelles et les droits nécessaires pour le
déploiement.

```bash
# Créer l'utilisateur deploy
useradd -m -s /bin/bash -G sudo deploy

# Définir un mot de passe robuste
passwd deploy

# Copier votre clé SSH pour cet utilisateur
mkdir -p /home/deploy/.ssh
cp ~/.ssh/authorized_keys /home/deploy/.ssh/
chown -R deploy:deploy /home/deploy/.ssh
chmod 700 /home/deploy/.ssh
chmod 600 /home/deploy/.ssh/authorized_keys

# Tester la connexion depuis votre poste (nouveau terminal)
# ssh deploy@adresse-ip-serveur
```

### 1.3 Sécuriser SSH

```bash
# Éditer la configuration SSH
nano /etc/ssh/sshd_config
```

Modifiez ou ajoutez ces directives :

```
# Désactiver la connexion root
PermitRootLogin no

# Désactiver l'authentification par mot de passe
PasswordAuthentication no

# Limiter à l'authentification par clé
PubkeyAuthentication yes

# Port SSH (optionnel : changer pour réduire les scans automatiques)
# Port 2222

# Timeout de session inactive (10 minutes)
ClientAliveInterval 600
ClientAliveCountMax 0
```

```bash
# Redémarrer SSH après modification
systemctl restart sshd

# IMPORTANT : testez la connexion dans un nouveau terminal AVANT
# de fermer le terminal courant, pour éviter d'être bloqué dehors
```

### 1.4 Configurer le pare-feu

```bash
# Activer ufw
ufw default deny incoming
ufw default allow outgoing

# Autoriser SSH (ajustez si vous avez changé le port)
ufw allow 22/tcp

# Autoriser HTTP et HTTPS
ufw allow 80/tcp
ufw allow 443/tcp

# Activer le pare-feu
ufw enable

# Vérifier l'état
ufw status verbose
```

---

## Étape 2 : Installer les dépendances

Toutes les commandes de cette étape sont exécutées en tant que `deploy`
(connectez-vous avec `ssh deploy@adresse-ip-serveur`).

### 2.1 Installer Node.js

```bash
# Télécharger et exécuter le script d'installation NodeSource
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -

# Installer Node.js
sudo apt install -y nodejs

# Vérifier
node --version
npm --version
```

### 2.2 Installer PostgreSQL

```bash
# Installer PostgreSQL
sudo apt install -y postgresql postgresql-contrib

# Démarrer et activer le service
sudo systemctl enable --now postgresql

# Vérifier l'état
sudo systemctl status postgresql
```

### 2.3 Configurer la base de données

```bash
# Se connecter en tant que l'utilisateur postgres
sudo -u postgres psql

-- Dans le prompt psql :
CREATE USER taskflow WITH PASSWORD 'MotDePasseRobuste123!';
CREATE DATABASE taskflow_db OWNER taskflow;
GRANT ALL PRIVILEGES ON DATABASE taskflow_db TO taskflow;
\q
```

### 2.4 Installer Nginx

```bash
sudo apt install -y nginx
sudo systemctl enable nginx
sudo systemctl status nginx
```

---

## Étape 3 : Déployer l'application

### 3.1 Créer la structure de l'application

```bash
# Créer les répertoires applicatifs
sudo mkdir -p /srv/taskflow/{releases,shared,logs}
sudo chown -R deploy:deploy /srv/taskflow
```

### 3.2 Créer l'application simulée

Pour ce TP, nous simulons le clonage d'un dépôt Git en créant
directement les fichiers de l'application.

```bash
# Simuler un dépôt Git de l'application
mkdir -p /srv/taskflow/releases/v1.0.0
cd /srv/taskflow/releases/v1.0.0

# Créer l'application Node.js
cat > app.js << 'EOF'
const http = require('http');
const os = require('os');

const app = http.createServer((req, res) => {
    if (req.url === '/health') {
        res.writeHead(200, {'Content-Type': 'application/json'});
        res.end(JSON.stringify({
            status: 'ok',
            version: '1.0.0',
            host: os.hostname(),
            uptime: process.uptime()
        }));
        return;
    }

    res.writeHead(200, {'Content-Type': 'application/json'});
    res.end(JSON.stringify({
        message: 'TaskFlow API v1.0.0',
        timestamp: new Date().toISOString()
    }));
});

const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
    console.log(`TaskFlow démarré sur le port ${PORT}`);
});
EOF

# Initialiser le projet Node
cat > package.json << 'EOF'
{
  "name": "taskflow",
  "version": "1.0.0",
  "description": "API de gestion de projets",
  "main": "app.js",
  "scripts": {
    "start": "node app.js"
  }
}
EOF

# Créer un lien symbolique "current" vers la release active
ln -sfn /srv/taskflow/releases/v1.0.0 /srv/taskflow/current

# Vérifier
ls -la /srv/taskflow/
ls -la /srv/taskflow/current
```

### 3.3 Créer le fichier d'environnement

```bash
# Créer le fichier .env partagé (hors du dépôt Git)
cat > /srv/taskflow/shared/.env << 'EOF'
NODE_ENV=production
PORT=3000
DB_HOST=localhost
DB_PORT=5432
DB_NAME=taskflow_db
DB_USER=taskflow
DB_PASSWORD=MotDePasseRobuste123!
EOF

chmod 600 /srv/taskflow/shared/.env

# Lier le .env dans la release courante
ln -s /srv/taskflow/shared/.env \
    /srv/taskflow/current/.env
```

---

## Étape 4 : Configurer systemd et Nginx

### 4.1 Créer le service systemd

```bash
sudo nano /etc/systemd/system/taskflow.service
```

```ini
[Unit]
Description=TaskFlow API
Documentation=https://github.com/exemple/taskflow
After=network.target postgresql.service

[Service]
Type=simple
User=deploy
Group=deploy
WorkingDirectory=/srv/taskflow/current

# Charger les variables d'environnement
EnvironmentFile=/srv/taskflow/shared/.env

# Commande de démarrage
ExecStart=/usr/bin/node /srv/taskflow/current/app.js

# Redémarrage automatique
Restart=on-failure
RestartSec=5s
StartLimitIntervalSec=120s
StartLimitBurst=5

# Logs
StandardOutput=append:/srv/taskflow/logs/app.log
StandardError=append:/srv/taskflow/logs/error.log
SyslogIdentifier=taskflow

[Install]
WantedBy=multi-user.target
```

```bash
# Créer le répertoire de logs
mkdir -p /srv/taskflow/logs
chown deploy:deploy /srv/taskflow/logs

# Recharger et démarrer
sudo systemctl daemon-reload
sudo systemctl enable taskflow
sudo systemctl start taskflow
sudo systemctl status taskflow

# Tester directement
curl http://localhost:3000/health | jq '.'
```

### 4.2 Configurer Nginx

```bash
sudo nano /etc/nginx/sites-available/taskflow
```

```nginx
# Upstream : l'application Node.js
upstream taskflow_app {
    server 127.0.0.1:3000;
    keepalive 32;
}

server {
    listen 80;
    server_name votre-domaine.fr;  # ou _ pour toutes les adresses

    # Logs
    access_log /var/log/nginx/taskflow_access.log;
    error_log  /var/log/nginx/taskflow_error.log;

    # Limiter la taille des requêtes (protection)
    client_max_body_size 10M;

    # Endpoint de santé Nginx
    location /nginx-status {
        stub_status on;
        allow 127.0.0.1;
        deny all;
    }

    location / {
        proxy_pass http://taskflow_app;

        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 10s;
        proxy_read_timeout    30s;
        proxy_send_timeout    30s;
    }
}
```

```bash
# Activer le site
sudo ln -s /etc/nginx/sites-available/taskflow \
    /etc/nginx/sites-enabled/

# Supprimer le site par défaut
sudo rm -f /etc/nginx/sites-enabled/default

# Tester la configuration
sudo nginx -t

# Recharger Nginx
sudo systemctl reload nginx

# Tester via Nginx
curl http://localhost/health | jq '.'
```

---

## Étape 5 : Configurer HTTPS

### 5.1 Avec Certbot (si vous avez un nom de domaine)

```bash
# Installer Certbot
sudo apt install -y certbot python3-certbot-nginx

# Obtenir un certificat Let's Encrypt
# (remplacez votre-domaine.fr par votre vrai domaine)
sudo certbot --nginx -d votre-domaine.fr \
    --non-interactive \
    --agree-tos \
    --email votre@email.fr

# Certbot modifie automatiquement la config Nginx
# et configure le renouvellement automatique

# Vérifier le timer de renouvellement
systemctl list-timers | grep certbot
```

### 5.2 Avec un certificat auto-signé (environnement de test)

```bash
# Générer un certificat auto-signé pour les tests
sudo openssl req -x509 -nodes -days 365 \
    -newkey rsa:2048 \
    -keyout /etc/ssl/private/taskflow-selfsigned.key \
    -out /etc/ssl/certs/taskflow-selfsigned.crt \
    -subj "/CN=localhost/O=TaskFlow/C=FR"

# Modifier la config Nginx pour HTTPS
sudo nano /etc/nginx/sites-available/taskflow
```

Ajoutez un bloc serveur HTTPS :

```nginx
server {
    listen 443 ssl;
    server_name localhost;

    ssl_certificate /etc/ssl/certs/taskflow-selfsigned.crt;
    ssl_certificate_key /etc/ssl/private/taskflow-selfsigned.key;
    ssl_protocols TLSv1.2 TLSv1.3;
    ssl_ciphers HIGH:!aNULL:!MD5;

    location / {
        proxy_pass http://taskflow_app;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-Proto https;
    }
}

# Redirection HTTP -> HTTPS
server {
    listen 80;
    server_name localhost;
    return 301 https://$host$request_uri;
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx

# Tester HTTPS (avec -k pour ignorer le certificat auto-signé)
curl -k https://localhost/health | jq '.'
```

---

## Étape 6 : Backup automatique et script de déploiement

### 6.1 Script de backup PostgreSQL

```bash
cat > /srv/taskflow/scripts/backup_db.sh << 'EOF'
#!/bin/bash
set -euo pipefail

# Charger la configuration
source /srv/taskflow/shared/.env

BACKUP_DIR="/srv/taskflow/backups/db"
TIMESTAMP=$(date '+%Y%m%d_%H%M%S')
BACKUP_FILE="$BACKUP_DIR/taskflow_${TIMESTAMP}.sql.gz"
MAX_BACKUPS=7
LOG_FILE="/srv/taskflow/logs/backup.log"

mkdir -p "$BACKUP_DIR"

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" \
    | tee -a "$LOG_FILE"; }

log "Démarrage du backup..."

# Dump de la base de données
PGPASSWORD="$DB_PASSWORD" pg_dump \
    -h "$DB_HOST" \
    -p "$DB_PORT" \
    -U "$DB_USER" \
    "$DB_NAME" \
    | gzip > "$BACKUP_FILE"

SIZE=$(du -sh "$BACKUP_FILE" | cut -f1)
log "Backup créé : $(basename $BACKUP_FILE) ($SIZE)"

# Rotation : garder MAX_BACKUPS fichiers
BACKUPS=($(ls -t "$BACKUP_DIR"/*.sql.gz 2>/dev/null))
COUNT="${#BACKUPS[@]}"

if [ "$COUNT" -gt "$MAX_BACKUPS" ]; then
    for ((i=MAX_BACKUPS; i<COUNT; i++)); do
        log "Suppression : $(basename ${BACKUPS[$i]})"
        rm -f "${BACKUPS[$i]}"
    done
fi

log "Backup terminé. $(ls "$BACKUP_DIR"/*.sql.gz | wc -l)\
 backup(s) conservé(s)."
EOF

chmod +x /srv/taskflow/scripts/backup_db.sh
mkdir -p /srv/taskflow/scripts
chmod +x /srv/taskflow/scripts/backup_db.sh
```

### 6.2 Script de déploiement complet

```bash
cat > /srv/taskflow/scripts/deploy.sh << 'EOF'
#!/bin/bash
set -euo pipefail

# ==========================================================
# deploy.sh — Déploiement de TaskFlow
# Usage : ./deploy.sh <version>
# Exemple : ./deploy.sh v1.1.0
# ==========================================================

DEPLOY_USER="deploy"
APP_DIR="/srv/taskflow"
RELEASES_DIR="$APP_DIR/releases"
SHARED_DIR="$APP_DIR/shared"
LOG_FILE="$APP_DIR/logs/deploy.log"
VERSION="${1:-}"
TIMESTAMP=$(date '+%Y-%m-%d %H:%M:%S')

log()     { echo "[$TIMESTAMP] [INFO]  $1" | tee -a "$LOG_FILE"; }
success() { echo "[$TIMESTAMP] [OK]    $1" | tee -a "$LOG_FILE"; }
error()   {
    echo "[$TIMESTAMP] [ERROR] $1" | tee -a "$LOG_FILE" >&2
}

# -- Validation ---------------------------------------------
if [ -z "$VERSION" ]; then
    error "Version manquante. Usage : $0 <version>"
    exit 1
fi

if [ "$(id -u -n)" != "$DEPLOY_USER" ]; then
    error "Ce script doit être lancé par l'utilisateur $DEPLOY_USER"
    exit 1
fi

RELEASE_DIR="$RELEASES_DIR/$VERSION"

if [ ! -d "$RELEASE_DIR" ]; then
    error "La release '$VERSION' n'existe pas dans $RELEASES_DIR"
    exit 1
fi

# -- Backup avant déploiement -------------------------------
pre_deploy_backup() {
    log "Backup pré-déploiement..."
    bash "$APP_DIR/scripts/backup_db.sh" \
        >> "$LOG_FILE" 2>&1
    success "Backup terminé."
}

# -- Lien de la release courante ----------------------------
switch_release() {
    log "Activation de la release $VERSION..."
    ln -sfn "$RELEASE_DIR" "$APP_DIR/current"

    # S'assurer que le .env partagé est lié
    if [ ! -L "$RELEASE_DIR/.env" ]; then
        ln -s "$SHARED_DIR/.env" "$RELEASE_DIR/.env"
    fi

    success "Release $VERSION activée."
}

# -- Redémarrage du service ---------------------------------
restart_service() {
    log "Redémarrage de taskflow..."
    sudo systemctl restart taskflow
    sleep 3

    if systemctl is-active --quiet taskflow; then
        success "Service taskflow démarré."
    else
        error "Le service taskflow n'a pas démarré !"
        sudo journalctl -u taskflow -n 20 --no-pager \
            | tee -a "$LOG_FILE"
        exit 1
    fi
}

# -- Health check -------------------------------------------
health_check() {
    log "Vérification de l'application..."
    local retries=5
    local delay=2

    for ((i=1; i<=retries; i++)); do
        if curl -sf http://localhost:3000/health \
                > /dev/null 2>&1; then
            success "Health check OK après $i tentative(s)."
            return 0
        fi
        log "Tentative $i/$retries..."
        sleep $delay
    done

    error "Health check échoué après $retries tentatives."
    exit 1
}

# -- Rollback -----------------------------------------------
rollback() {
    error "Déploiement échoué ! Rollback en cours..."
    local previous
    previous=$(ls -t "$RELEASES_DIR" \
        | grep -v "^$VERSION$" | head -1)

    if [ -n "$previous" ]; then
        ln -sfn "$RELEASES_DIR/$previous" "$APP_DIR/current"
        sudo systemctl restart taskflow
        error "Rollback vers $previous effectué."
    else
        error "Pas de version précédente disponible."
    fi
}

trap 'rollback' ERR

# -- Point d'entrée -----------------------------------------
main() {
    log "=== Déploiement TaskFlow $VERSION ==="
    pre_deploy_backup
    switch_release
    restart_service
    health_check
    success "=== Déploiement $VERSION réussi ==="
}

main
EOF

chmod +x /srv/taskflow/scripts/deploy.sh
```

### 6.3 Configurer la crontab

```bash
# Éditer la crontab de l'utilisateur deploy
crontab -e
```

```cron
# Backup de la base de données tous les jours à 2h00
0 2 * * * /srv/taskflow/scripts/backup_db.sh

# Rotation des logs Nginx tous les dimanches à 3h30
30 3 * * 0 sudo logrotate /etc/logrotate.d/nginx

# Vérification de santé toutes les 5 minutes
*/5 * * * * curl -sf http://localhost:3000/health > /dev/null \
    || echo "TaskFlow KO" | mail -s "ALERTE TaskFlow" admin@exemple.fr
```

---

## Étape 7 : Surveillance et vérification finale

### 7.1 Vérification complète de l'installation

```bash
cat > /srv/taskflow/scripts/check_deployment.sh << 'EOF'
#!/bin/bash

echo "======================================"
echo " Vérification du déploiement TaskFlow"
echo " $(date '+%Y-%m-%d %H:%M:%S')"
echo "======================================"

ERRORS=0

check() {
    local label="$1"
    local cmd="$2"
    if eval "$cmd" > /dev/null 2>&1; then
        echo "  [OK] $label"
    else
        echo "  [KO] $label"
        ((ERRORS++))
    fi
}

echo ""
echo "--- Services ---"
check "Nginx actif" "systemctl is-active nginx"
check "PostgreSQL actif" "systemctl is-active postgresql"
check "TaskFlow actif" "systemctl is-active taskflow"

echo ""
echo "--- Réseau ---"
check "Port 80 en écoute" "ss -tlnp | grep -q ':80 '"
check "Port 443 en écoute" "ss -tlnp | grep -q ':443 '"
check "Port 3000 en écoute" "ss -tlnp | grep -q ':3000 '"

echo ""
echo "--- Application ---"
check "Health check HTTP" \
    "curl -sf http://localhost/health"
check "Health check HTTPS" \
    "curl -sfk https://localhost/health"

echo ""
echo "--- Sécurité ---"
check "Pare-feu actif" "ufw status | grep -q 'active'"
check "Connexion root SSH désactivée" \
    "grep -q 'PermitRootLogin no' /etc/ssh/sshd_config"

echo ""
echo "--- Disque ---"
DISK=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
if [ "$DISK" -lt 80 ]; then
    echo "  [OK] Disque : ${DISK}% utilisé"
else
    echo "  [KO] Disque : ${DISK}% utilisé (> 80%)"
    ((ERRORS++))
fi

echo ""
echo "======================================"
if [ "$ERRORS" -eq 0 ]; then
    echo " Déploiement VALIDE - Aucune erreur"
else
    echo " $ERRORS ERREUR(S) DÉTECTÉE(S)"
fi
echo "======================================"

exit "$ERRORS"
EOF

chmod +x /srv/taskflow/scripts/check_deployment.sh
bash /srv/taskflow/scripts/check_deployment.sh
```

### 7.2 Surveiller les logs en temps réel

```bash
# Suivre plusieurs logs simultanément avec tail
tail -f /srv/taskflow/logs/app.log \
    /var/log/nginx/taskflow_access.log

# Ou avec journalctl pour le service systemd
sudo journalctl -u taskflow -f
```

---

## Correction du TP {collapsible="true"}

### Architecture de la solution

```
Internet
    |
    | (HTTPS port 443 / HTTP port 80)
    |
[ Nginx - Reverse Proxy ]
    |
    | (proxy_pass localhost:3000)
    |
[ Node.js - TaskFlow API ]
    |
    | (connexion locale)
    |
[ PostgreSQL - Base de données ]
```

### Récapitulatif des fichiers créés

| Fichier | Rôle |
|---------|------|
| `/etc/ssh/sshd_config` | Sécurisation SSH |
| `/etc/nginx/sites-available/taskflow` | Configuration Nginx |
| `/etc/systemd/system/taskflow.service` | Service systemd |
| `/srv/taskflow/shared/.env` | Variables d'environnement |
| `/srv/taskflow/scripts/deploy.sh` | Script de déploiement |
| `/srv/taskflow/scripts/backup_db.sh` | Script de backup |
| `/srv/taskflow/scripts/check_deployment.sh` | Script de vérification |

### Points d'attention classiques

**Problème : le service ne démarre pas**

```bash
# Toujours commencer par lire les logs
sudo journalctl -u taskflow -n 50 --no-pager
# Causes fréquentes : port déjà utilisé, permissions incorrectes,
# fichier .env manquant, chemin Node.js incorrect
```

**Problème : Nginx retourne 502 Bad Gateway**

```bash
# L'application Node.js ne tourne pas ou n'écoute pas sur le bon port
curl http://localhost:3000/health
sudo systemctl status taskflow
```

**Problème : permissions refusées sur /srv/taskflow**

```bash
ls -la /srv/taskflow/
# Vérifier que l'utilisateur deploy est propriétaire
sudo chown -R deploy:deploy /srv/taskflow
```

**Problème : le backup PostgreSQL échoue**

```bash
# Tester la connexion manuellement
PGPASSWORD="votre_mdp" pg_dump \
    -h localhost -U taskflow taskflow_db \
    | head -5
# Vérifier que pg_dump est installé : which pg_dump
# Vérifier les droits de l'utilisateur DB
```
