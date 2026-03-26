# TP : Diagnose et remise en service d'un serveur saturé

## Introduction

### Contexte du TP

L'entreprise TechFlow vous contacte en urgence. Leur serveur de production
héberge une application web Node.js avec une base de données PostgreSQL.
Depuis ce matin, les utilisateurs reçoivent des erreurs 500 et l'équipe
de support est débordée d'appels.

En accédant au serveur via SSH, vous constatez rapidement que l'application
ne répond plus. Votre mission est de diagnostiquer la situation, de remettre
le service en ligne le plus rapidement possible, puis de mettre en place des
mesures préventives pour éviter que l'incident se reproduise.

Le serveur dispose des caractéristiques suivantes :
- Ubuntu 22.04 LTS
- Partition racine `/` de 40 Go
- Partition `/var` de 30 Go (logs, données variables)
- Application Node.js (PM2) avec logs dans `/var/log/nodeapp/`
- PostgreSQL avec données dans `/var/lib/postgresql/`
- Nginx comme reverse proxy, logs dans `/var/log/nginx/`
- Un disque non utilisé `/dev/sdb` de 200 Go ajouté la semaine dernière
  mais jamais configuré

Pour réaliser ce TP, vous pouvez travailler sur votre propre machine Linux
ou dans un conteneur Docker. Les commandes sont présentées avec les valeurs
que vous seriez susceptible de rencontrer ; adaptez selon votre environnement.

### Objectifs du TP

- Diagnostiquer méthodiquement un incident de disque plein
- Identifier et libérer de l'espace en urgence
- Configurer un nouveau disque pour étendre la capacité de stockage
- Mettre en place la rotation automatique des logs
- Créer un script de monitoring préventif

### Durée estimée

2 heures à 2 heures 30 minutes

### Prérequis techniques

- Linux (Ubuntu/Debian recommandé) ou macOS avec un shell bash
- Droits `sudo` ou accès root
- Connaissances des modules 1 à 6 de ce cours (navigation, fichiers,
  redirections, pipes)
- Avoir suivi les parties 1 et 2 de ce module

---

## Étape 1 : Diagnostic initial

### 1.1 Évaluer l'état général du disque

La première chose à faire lors d'un incident est d'établir un état des lieux
rapide. Lancez les commandes suivantes et notez les résultats.

```bash
# Vue d'ensemble des partitions
df -h

# Vérifier les inodes (parfois la cause d'un disque "plein"
# alors qu'il reste de l'espace)
df -ih

# État des périphériques de stockage
lsblk -f
```

**Questions à se poser :**
- Quelle partition est proche de la saturation ?
- Y a-t-il des inodes épuisés ?
- Voit-on le disque `/dev/sdb` dans la liste ? Est-il monté ?

### 1.2 Identifier les répertoires les plus volumineux

Une fois la partition problématique identifiée, zoomez progressivement.

```bash
# Identifier les gros consommateurs à la racine de la partition /var
sudo du -sh /var/* 2>/dev/null | sort -rh | head -10

# Zoomer sur le répertoire le plus volumineux
# (adapter le chemin selon les résultats précédents)
sudo du -sh /var/log/* 2>/dev/null | sort -rh | head -10

# Si ncdu est disponible, l'exploration interactive est plus rapide
# sudo apt install ncdu
sudo ncdu /var
```

Notez le ou les répertoires problématiques avant de passer à l'étape 2.

### 1.3 Identifier les fichiers ouverts et les processus actifs

Avant toute suppression, vérifiez qu'un processus n'est pas en train
d'écrire dans les fichiers que vous allez toucher.

```bash
# Quels processus écrivent dans /var/log/nodeapp ?
sudo lsof +D /var/log/nodeapp/

# Vérifier l'état des services principaux
sudo systemctl status nginx
sudo systemctl status postgresql
# (adapter le nom du service Node.js selon votre config)
sudo systemctl status pm2-root 2>/dev/null \
    || sudo systemctl status nodeapp 2>/dev/null \
    || true
```

---

## Étape 2 : Libération d'urgence de l'espace disque

### 2.1 Nettoyer les logs applicatifs volumineux

Vous avez identifié des fichiers de logs dépassant plusieurs gigaoctets.
Il faut libérer de l'espace sans perdre la possibilité d'écrire de nouveaux
logs.

```bash
# Vérifier la taille exacte du fichier problématique
ls -lh /var/log/nodeapp/combined.log

# Créer une archive compressée du fichier avant de le tronquer
# (garde une trace pour analyse ultérieure)
sudo gzip -c /var/log/nodeapp/combined.log \
    > /var/log/nodeapp/combined.log.$(date +%Y%m%d).gz

# Tronquer le fichier original (ne pas le supprimer si un processus
# écrit dedans)
sudo truncate -s 0 /var/log/nodeapp/combined.log

# Vérifier l'espace libéré
df -h /var
```

### 2.2 Nettoyer les caches système

```bash
# Nettoyer le cache APT
sudo apt clean
sudo apt autoremove -y

# Afficher l'espace libéré
df -h /

# Nettoyer les anciens journaux systemd
sudo journalctl --vacuum-size=200M

# Vérifier qu'il ne reste pas de fichiers temporaires volumineux
sudo du -sh /tmp/* 2>/dev/null | sort -rh | head -5
```

### 2.3 Vérifier que les services redémarrent

```bash
# Redémarrer les services qui étaient bloqués
sudo systemctl restart nginx
sudo systemctl status nginx

# Tester que nginx répond correctement
curl -I http://localhost

# Vérifier les logs pour confirmer
sudo tail -n 20 /var/log/nginx/error.log
```

---

## Étape 3 : Configuration du disque supplémentaire

### 3.1 Préparer le nouveau disque

Le disque `/dev/sdb` de 200 Go est disponible mais non configuré.
Vous allez le préparer pour héberger les logs applicatifs.

```bash
# Vérifier l'état du disque
lsblk /dev/sdb
sudo fdisk -l /dev/sdb

# Créer la table de partitions et une partition unique
# (parted est plus adapté aux grands disques que fdisk)
sudo parted /dev/sdb --script \
    mklabel gpt \
    mkpart primary ext4 0% 100%

# Vérifier la partition créée
lsblk /dev/sdb
```

### 3.2 Formater et nommer la partition

```bash
# Formater en ext4 avec un label descriptif
sudo mkfs.ext4 -L applogs /dev/sdb1

# Vérifier les informations de la nouvelle partition
sudo blkid /dev/sdb1
lsblk -f /dev/sdb
```

### 3.3 Migrer les logs vers le nouveau disque

Vous allez déplacer le répertoire `/var/log/nodeapp` vers le nouveau
disque, puis créer un lien symbolique pour que l'application continue
de fonctionner sans modification.

```bash
# Créer le point de montage temporaire
sudo mkdir -p /mnt/new-logs

# Monter la nouvelle partition
sudo mount /dev/sdb1 /mnt/new-logs

# Créer la structure de répertoires
sudo mkdir -p /mnt/new-logs/nodeapp
sudo chown -R root:root /mnt/new-logs/nodeapp

# Copier les logs existants (si vous souhaitez les conserver)
sudo cp -a /var/log/nodeapp/. /mnt/new-logs/nodeapp/

# Démonter la partition temporaire
sudo umount /mnt/new-logs
sudo rmdir /mnt/new-logs

# Créer le point de montage définitif
sudo mkdir -p /opt/applogs

# Monter définitivement sur /opt/applogs
sudo mount /dev/sdb1 /opt/applogs
df -h /opt/applogs
```

### 3.4 Configurer le montage permanent

```bash
# Récupérer l'UUID de la nouvelle partition
LOGS_UUID=$(sudo blkid -s UUID -o value /dev/sdb1)
echo "UUID de la partition : $LOGS_UUID"

# Sauvegarder fstab
sudo cp /etc/fstab /etc/fstab.backup.$(date +%Y%m%d%H%M%S)
cat /etc/fstab.backup.* | head -5  # vérifier la sauvegarde

# Ajouter l'entrée dans fstab
echo "UUID=$LOGS_UUID  /opt/applogs  ext4  defaults,noatime  0  2" \
    | sudo tee -a /etc/fstab

# Tester la configuration sans redémarrer
sudo umount /opt/applogs
sudo mount -a
df -h /opt/applogs

# Vérifier le contenu du fstab
cat /etc/fstab
```

---

## Étape 4 : Mise en place de la rotation des logs

### 4.1 Configurer logrotate pour l'application

```bash
# Créer la configuration logrotate
sudo tee /etc/logrotate.d/nodeapp << 'EOF'
/var/log/nodeapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    size 100M
    create 0640 root root
    postrotate
        # Envoyer SIGUSR2 à PM2 pour qu'il recharge les fichiers de logs
        pm2 reloadLogs 2>/dev/null || true
    endscript
}
EOF

# Tester la configuration (mode dry-run)
sudo logrotate --debug /etc/logrotate.d/nodeapp

# Forcer une rotation pour vérifier
sudo logrotate --force /etc/logrotate.d/nodeapp

# Vérifier le résultat
ls -lh /var/log/nodeapp/
```

### 4.2 Nettoyer les logs Nginx

```bash
# Vérifier la configuration logrotate existante pour Nginx
cat /etc/logrotate.d/nginx

# Si absent ou insuffisant, créer/modifier
sudo tee /etc/logrotate.d/nginx << 'EOF'
/var/log/nginx/*.log {
    daily
    rotate 30
    compress
    delaycompress
    missingok
    notifempty
    size 50M
    sharedscripts
    postrotate
        if [ -f /var/run/nginx.pid ]; then
            kill -USR1 $(cat /var/run/nginx.pid)
        fi
    endscript
}
EOF

# Tester
sudo logrotate --debug /etc/logrotate.d/nginx
```

---

## Étape 5 : Script de monitoring et prévention

### 5.1 Créer le script de surveillance

```bash
sudo tee /usr/local/bin/disk-health-check.sh << 'SCRIPT'
#!/bin/bash
# disk-health-check.sh — surveillance de l'espace disque
# Usage : disk-health-check.sh [seuil_warning] [seuil_critique]

set -uo pipefail

WARNING_THRESHOLD="${1:-80}"
CRITICAL_THRESHOLD="${2:-90}"
HOSTNAME=$(hostname -f)
LOG_FILE="/var/log/disk-health.log"
EXIT_CODE=0

log() {
    local level="$1"
    local message="$2"
    local timestamp
    timestamp=$(date '+%Y-%m-%d %H:%M:%S')
    echo "[$timestamp] [$level] $message" | tee -a "$LOG_FILE"
}

check_disk_space() {
    log "INFO" "Vérification de l'espace disque sur $HOSTNAME"

    while IFS= read -r line; do
        local device usage mount_point
        device=$(echo "$line" | awk '{print $1}')
        usage=$(echo "$line" | awk '{gsub(/%/,""); print $5}')
        mount_point=$(echo "$line" | awk '{print $6}')

        if [ "$usage" -ge "$CRITICAL_THRESHOLD" ]; then
            log "CRITIQUE" "$mount_point ($device) : ${usage}% utilise"
            EXIT_CODE=2
        elif [ "$usage" -ge "$WARNING_THRESHOLD" ]; then
            log "WARNING" "$mount_point ($device) : ${usage}% utilise"
            [ "$EXIT_CODE" -lt 1 ] && EXIT_CODE=1
        else
            log "OK" "$mount_point ($device) : ${usage}% utilise"
        fi
    done < <(df -h | grep "^/dev" | grep -v "loop")
}

check_inode_usage() {
    log "INFO" "Vérification des inodes"

    while IFS= read -r line; do
        local device usage mount_point
        device=$(echo "$line" | awk '{print $1}')
        usage=$(echo "$line" | awk '{gsub(/%/,""); print $5}')
        mount_point=$(echo "$line" | awk '{print $6}')

        # Ignorer les valeurs non numériques (ex: -)
        if [[ "$usage" =~ ^[0-9]+$ ]] && [ "$usage" -ge "$CRITICAL_THRESHOLD" ]; then
            log "CRITIQUE" "Inodes $mount_point ($device) : ${usage}% utilises"
            EXIT_CODE=2
        fi
    done < <(df -i | grep "^/dev" | grep -v "loop")
}

check_disk_space
check_inode_usage

log "INFO" "Vérification terminée (code: $EXIT_CODE)"
exit "$EXIT_CODE"
SCRIPT

sudo chmod +x /usr/local/bin/disk-health-check.sh

# Tester le script
sudo /usr/local/bin/disk-health-check.sh 50 80
```

### 5.2 Planifier la surveillance automatique

```bash
# Ajouter une vérification toutes les 30 minutes
sudo tee /etc/cron.d/disk-health << 'EOF'
# Surveillance de l'espace disque toutes les 30 minutes
*/30 * * * * root /usr/local/bin/disk-health-check.sh >> /var/log/disk-health.log 2>&1

# Rapport quotidien à 8h00 (avec envoi mail si configuré)
0 8 * * * root /usr/local/bin/disk-health-check.sh 70 85 \
    && echo "Disques OK" || echo "ALERTE disque !"
EOF

# Vérifier la syntaxe cron
cat /etc/cron.d/disk-health
```

---

## Correction du TP {collapsible="true"}

### Récapitulatif des commandes clés

**Phase 1 — Diagnostic**

```bash
# Commandes essentielles de diagnostic
df -h && df -ih
lsblk -f
sudo du -sh /var/* 2>/dev/null | sort -rh | head -10
sudo du -sh /var/log/* 2>/dev/null | sort -rh | head -10
sudo lsof +D /var/log/nodeapp/
```

**Phase 2 — Libération d'urgence**

```bash
# Libérer l'espace sans casser les processus actifs
sudo truncate -s 0 /var/log/nodeapp/combined.log
sudo apt clean && sudo apt autoremove -y
sudo journalctl --vacuum-size=200M
```

**Phase 3 — Nouveau disque**

```bash
# Préparation complète d'un nouveau disque
sudo parted /dev/sdb --script mklabel gpt mkpart primary ext4 0% 100%
sudo mkfs.ext4 -L applogs /dev/sdb1
sudo mkdir -p /opt/applogs
sudo mount /dev/sdb1 /opt/applogs
LOGS_UUID=$(sudo blkid -s UUID -o value /dev/sdb1)
echo "UUID=$LOGS_UUID /opt/applogs ext4 defaults,noatime 0 2" \
    | sudo tee -a /etc/fstab
sudo umount /opt/applogs && sudo mount -a
```

**Phase 4 — Rotation des logs**

La clé est la directive `size 100M` combinée à `daily` : logrotate
intervient dès que le fichier dépasse 100 Mo ou chaque jour.

**Phase 5 — Monitoring**

Le script utilise `df -h` en combinaison avec `awk` pour extraire le
pourcentage d'utilisation. Les deux seuils (warning/critique) permettent
des alertes graduées.

### Points de vigilance

Trois erreurs fréquentes dans ce type d'intervention :

- **Supprimer un fichier de log ouvert** au lieu de le tronquer. Le processus
  continue d'écrire dans l'inode libéré, l'espace n'est pas rendu au système
  tant que le processus est vivant.
- **Oublier de tester `/etc/fstab`** avec `sudo mount -a` avant de redémarrer.
  Une erreur dans ce fichier peut empêcher le démarrage du serveur.
- **Configurer logrotate sans le signal `postrotate`**. Sans ce signal,
  l'application continue d'écrire dans l'ancien fichier renommé plutôt que
  dans le nouveau fichier créé par logrotate.
