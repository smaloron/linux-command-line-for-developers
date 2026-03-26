# Atelier 6 — Administration serveur

## Introduction

Votre application Node.js vient d'être déployée sur un serveur Ubuntu.
Mais ce soir, plusieurs alertes arrivent en même temps : la page d'accueil
met dix secondes à charger, le disque affiche 94% d'utilisation, et un
service vient de tomber sans raison apparente.

Vous devez diagnostiquer et résoudre ces problèmes, puis prendre les mesures
préventives pour que cela ne se reproduise pas. C'est le quotidien de
l'administration d'un serveur : rien ne tombe pile quand c'est pratique,
et la résolution rapide passe par une méthode et des outils bien connus.

Cet atelier vous guide à travers la configuration de Nginx comme reverse
proxy, la gestion des services systemd, le diagnostic de ressources, et la
mise en place d'une tâche cron.

<warning>
Cet atelier nécessite les droits `sudo` et un accès à un serveur Linux
(ou une VM). Les manipulations sur Nginx et systemd ne peuvent pas être
simulées entièrement sans ces droits.
</warning>

### Objectifs de l'atelier

- Configurer Nginx comme reverse proxy vers une application Node.js
- Gérer les services avec systemctl : démarrer, arrêter, inspecter
- Créer un service systemd pour une application personnalisée
- Diagnostiquer et résoudre un problème d'espace disque
- Planifier une tâche cron de maintenance

### Durée estimée

2h30

### Prérequis techniques

- Droits `sudo` et connexion à un serveur Ubuntu
- Maîtrise des modules 8, 15, 16 et 17
- Nginx installé (`sudo apt install nginx`)

---

## Étape 1 : Configurer Nginx comme reverse proxy

### 1.1 Créer une application Node.js simple

Nous allons créer une application minimale qui écoute sur le port 3000,
puis la rendre accessible via Nginx sur le port 80.

```bash
# Créer le répertoire de l'application
sudo mkdir -p /srv/monapp
sudo chown $USER:$USER /srv/monapp

# Créer l'application Node.js
cat > /srv/monapp/app.js << 'EOF'
const http = require('http');

const server = http.createServer((req, res) => {
    res.writeHead(200, { 'Content-Type': 'text/plain' });
    res.end(`Bonjour depuis Node.js !
URL    : ${req.url}
Methode: ${req.method}
Serveur: ${require('os').hostname()}
Heure  : ${new Date().toISOString()}
`);
});

const PORT = process.env.PORT || 3000;
server.listen(PORT, () => {
    console.log(`Serveur démarré sur le port ${PORT}`);
});
EOF

# Tester l'application
node /srv/monapp/app.js &
APP_PID=$!
sleep 1
curl http://localhost:3000
kill $APP_PID
```

### 1.2 Créer la configuration Nginx

```bash
# Créer le fichier de configuration du virtual host
sudo nano /etc/nginx/sites-available/monapp
```

Contenu du fichier :

```nginx
# Configuration Nginx pour monapp
server {
    listen 80;
    server_name _;

    # Logs spécifiques à cette application
    access_log /var/log/nginx/monapp_access.log;
    error_log  /var/log/nginx/monapp_error.log;

    location / {
        # Proxy vers l'application Node.js
        proxy_pass http://localhost:3000;

        # En-têtes nécessaires pour que l'app connaisse
        # l'IP réelle du client
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Timeouts
        proxy_connect_timeout 10s;
        proxy_read_timeout    30s;
    }

    # Servir les fichiers statiques directement par Nginx
    location /static/ {
        alias /srv/monapp/public/;
        expires 1d;
        add_header Cache-Control "public";
    }
}
```

### 1.3 Activer et tester la configuration

```bash
# Activer le site en créant un lien symbolique
sudo ln -s /etc/nginx/sites-available/monapp \
    /etc/nginx/sites-enabled/monapp

# Désactiver le site par défaut si nécessaire
sudo rm -f /etc/nginx/sites-enabled/default

# Vérifier la syntaxe de la configuration
sudo nginx -t

# Recharger Nginx
sudo systemctl reload nginx

# Vérifier l'état
sudo systemctl status nginx
```

### 1.4 Tester le reverse proxy

```bash
# Lancer l'application Node.js en arrière-plan
node /srv/monapp/app.js &

# Tester via Nginx (port 80)
curl http://localhost

# Observer les logs en temps réel
sudo tail -f /var/log/nginx/monapp_access.log
```

---

## Étape 2 : Créer un service systemd

Lancer `node app.js &` n'est pas fiable : l'application s'arrête si le
terminal se ferme et ne redémarre pas en cas de crash. Un service systemd
résout ces problèmes.

### 2.1 Créer le fichier de service

```bash
sudo nano /etc/systemd/system/monapp.service
```

Contenu du fichier :

```ini
[Unit]
Description=Mon application Node.js
Documentation=https://github.com/exemple/monapp
After=network.target

[Service]
# Utilisateur et groupe avec lequel tourne le processus
User=www-data
Group=www-data

# Répertoire de travail
WorkingDirectory=/srv/monapp

# Variables d'environnement
Environment=NODE_ENV=production
Environment=PORT=3000

# Commande de démarrage
ExecStart=/usr/bin/node /srv/monapp/app.js

# Redémarrage automatique en cas de crash
Restart=on-failure
RestartSec=5s
StartLimitIntervalSec=60s
StartLimitBurst=3

# Logs : journald gère la sortie standard
StandardOutput=journal
StandardError=journal
SyslogIdentifier=monapp

[Install]
WantedBy=multi-user.target
```

### 2.2 Activer et démarrer le service

```bash
# S'assurer que l'application n'est plus en arrière-plan
pkill node 2>/dev/null || true

# Donner les droits à www-data sur le répertoire
sudo chown -R www-data:www-data /srv/monapp

# Recharger systemd après création du fichier
sudo systemctl daemon-reload

# Activer le service au démarrage
sudo systemctl enable monapp

# Démarrer le service
sudo systemctl start monapp

# Vérifier l'état
sudo systemctl status monapp
```

### 2.3 Inspecter les logs du service

```bash
# Tous les logs du service
sudo journalctl -u monapp

# Les 50 dernières lignes
sudo journalctl -u monapp -n 50

# Suivre en temps réel
sudo journalctl -u monapp -f

# Logs depuis le dernier démarrage du service
sudo journalctl -u monapp -b

# Logs des erreurs uniquement
sudo journalctl -u monapp -p err
```

### 2.4 Simuler un crash et observer le redémarrage

```bash
# Trouver le PID du processus Node
sudo systemctl status monapp | grep "Main PID"
# ou :
pgrep -f "node /srv/monapp/app.js"

# Tuer brutalement le processus
sudo kill -9 $(pgrep -f "node /srv/monapp/app.js")

# Observer : systemd doit redémarrer le service automatiquement
sleep 3
sudo systemctl status monapp
# L'état doit être "active (running)"
```

---

## Étape 3 : Diagnostiquer un espace disque saturé

### 3.1 Identifier le problème

```bash
# Vue d'ensemble des partitions
df -h

# Si une partition est proche de 100%, identifier les coupables
df -h | sort -k5 -rn | head -5
```

### 3.2 Localiser les fichiers volumineux

```bash
# Top 20 des plus gros répertoires dans /var
sudo du -sh /var/* 2>/dev/null | sort -rh | head -20

# Approfondir sur le répertoire le plus volumineux
sudo du -sh /var/log/* 2>/dev/null | sort -rh | head -10

# Trouver les fichiers de plus de 100 Mo
sudo find / -type f -size +100M \
    -not -path "/proc/*" \
    -not -path "/sys/*" \
    2>/dev/null \
    | sort

# Utiliser ncdu pour une navigation interactive (si installé)
sudo apt install ncdu -y
sudo ncdu /var
```

### 3.3 Nettoyer les logs applicatifs anciens

```bash
# Simuler des logs volumineux
mkdir -p /tmp/fake-logs
for i in $(seq 1 10); do
    dd if=/dev/urandom bs=1M count=5 2>/dev/null \
        | base64 > /tmp/fake-logs/app_$(date +%Y%m%d -d "$i days ago").log
done

du -sh /tmp/fake-logs/

# Supprimer les logs de plus de 7 jours
find /tmp/fake-logs -name "*.log" -mtime +7 -delete

# Compresser les logs entre 3 et 7 jours
find /tmp/fake-logs -name "*.log" -mtime +3 -mtime -7 \
    -exec gzip {} \;

du -sh /tmp/fake-logs/
```

### 3.4 Nettoyer les paquets système inutiles

```bash
# Nettoyer le cache APT
sudo apt clean

# Supprimer les paquets orphelins
sudo apt autoremove -y

# Vérifier l'espace récupéré
df -h /
```

### 3.5 Gérer les logs systemd

```bash
# Taille actuelle des logs journald
sudo journalctl --disk-usage

# Supprimer les logs de plus de 7 jours
sudo journalctl --vacuum-time=7d

# Limiter à 500 Mo maximum
sudo journalctl --vacuum-size=500M
```

---

## Étape 4 : Planifier des tâches cron

### 4.1 Créer un script de maintenance

```bash
cat > /srv/monapp/maintenance.sh << 'EOF'
#!/bin/bash
set -euo pipefail

LOG_FILE="/var/log/monapp/maintenance.log"
mkdir -p "$(dirname "$LOG_FILE")"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" >> "$LOG_FILE"
}

log "=== Maintenance démarrée ==="

# Nettoyer les logs applicatifs de plus de 30 jours
log "Nettoyage des logs > 30 jours..."
find /var/log/nginx -name "*.log.*" -mtime +30 -delete
log "Nettoyage terminé."

# Vérifier l'espace disque
DISK_USAGE=$(df / | tail -1 | awk '{print $5}' | tr -d '%')
log "Utilisation disque : ${DISK_USAGE}%"

if [ "$DISK_USAGE" -gt 80 ]; then
    log "ALERTE : Disque utilisé à plus de 80%"
    # Dans un vrai cas : envoyer une alerte par email ou Slack
fi

log "=== Maintenance terminée ==="
EOF

sudo chmod +x /srv/monapp/maintenance.sh
sudo chown root:root /srv/monapp/maintenance.sh
```

### 4.2 Configurer les tâches cron

```bash
# Éditer la crontab système
sudo crontab -e
```

Ajoutez ces lignes :

```cron
# Maintenance quotidienne à 2h30
30 2 * * * /srv/monapp/maintenance.sh

# Backup hebdomadaire le dimanche à 3h00
0 3 * * 0 tar -czf /backup/app_$(date +\%Y\%m\%d).tar.gz /srv/monapp

# Nettoyage APT mensuel (1er du mois à 4h00)
0 4 1 * * apt-get autoremove -y && apt-get clean
```

```bash
# Vérifier la crontab
sudo crontab -l

# Vérifier la syntaxe sur crontab.guru avant de sauvegarder
# https://crontab.guru/
```

### 4.3 Créer un timer systemd (alternative moderne)

```bash
# Créer le service de maintenance
sudo bash -c 'cat > /etc/systemd/system/monapp-maintenance.service << EOF
[Unit]
Description=Maintenance de monapp
After=network.target

[Service]
Type=oneshot
ExecStart=/srv/monapp/maintenance.sh
EOF'

# Créer le timer associé
sudo bash -c 'cat > /etc/systemd/system/monapp-maintenance.timer << EOF
[Unit]
Description=Timer de maintenance quotidienne de monapp

[Timer]
OnCalendar=daily
Persistent=true

[Install]
WantedBy=timers.target
EOF'

sudo systemctl daemon-reload
sudo systemctl enable --now monapp-maintenance.timer

# Vérifier les timers actifs
systemctl list-timers
```

---

## Étape 5 : Bilan de santé du serveur

Créez un script de diagnostic rapide que vous pouvez lancer à tout moment
pour avoir une vue d'ensemble de l'état du serveur.

```bash
cat > ~/check_server.sh << 'EOF'
#!/bin/bash

echo "======================================"
echo " Bilan de santé - $(hostname)"
echo " $(date '+%Y-%m-%d %H:%M:%S')"
echo "======================================"

echo ""
echo "--- CHARGE SYSTÈME ---"
uptime

echo ""
echo "--- MÉMOIRE ---"
free -h | grep -E 'Mem|Swap'

echo ""
echo "--- DISQUE ---"
df -h | grep -v tmpfs | grep -v udev

echo ""
echo "--- PROCESSUS TOP 5 (CPU) ---"
ps aux --sort=-%cpu | head -6 | \
    awk 'NR==1{print} NR>1{printf "%-12s %5s%% %5s%%  %s\n", \
    $1, $3, $4, $11}'

echo ""
echo "--- SERVICES CRITIQUES ---"
for service in nginx monapp postgresql mysql redis; do
    if systemctl is-active --quiet "$service" 2>/dev/null; then
        echo "  [OK] $service"
    elif systemctl list-unit-files --quiet \
            "$service.service" &>/dev/null; then
        echo "  [KO] $service (inactif)"
    fi
done

echo ""
echo "--- PORTS EN ÉCOUTE ---"
ss -tlnp | grep -v '127.0.0.1'

echo ""
echo "======================================"
EOF

chmod +x ~/check_server.sh
bash ~/check_server.sh
```

## Correction de l'atelier {collapsible="true"}

### Rappels sur les commandes systemd

```bash
# Cycle de vie d'un service
sudo systemctl start service     # Démarrer
sudo systemctl stop service      # Arrêter
sudo systemctl restart service   # Redémarrer
sudo systemctl reload service    # Recharger config (sans coupure)
sudo systemctl status service    # État détaillé
sudo systemctl enable service    # Activer au boot
sudo systemctl disable service   # Désactiver au boot
sudo systemctl is-active service # Tester si actif (0=oui, 1=non)

# Après modification d'un fichier .service
sudo systemctl daemon-reload

# Diagnostiquer un service qui ne démarre pas
sudo journalctl -u service -n 50 --no-pager
```

### Configuration Nginx minimale valide

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

L'essentiel est : le `server_name`, le `listen`, et les `proxy_set_header`
pour transmettre l'IP réelle du client. Tester toujours avec `nginx -t`
avant de recharger.

## Conclusion de l'atelier

Vous avez couvert les quatre piliers de l'administration serveur courante :
configurer un proxy, gérer des services, diagnostiquer les ressources, et
planifier des tâches automatiques. Ces compétences vous permettent de maintenir
une application en production, de réagir rapidement aux incidents, et de mettre
en place les bases d'une infrastructure fiable.
