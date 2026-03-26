# TP : Automatisation d'un serveur de production

## Introduction

### Contexte du TP

Vous venez de rejoindre une startup qui développe une application
web de partage de recettes de cuisine. L'application tourne sur un
serveur Ubuntu 22.04 qui héberge une API Node.js, une base de données
PostgreSQL et un service de stockage de photos. L'équipe a jusqu'ici
géré les tâches de maintenance à la main : les sauvegardes sont
lancées manuellement, les logs ne sont jamais nettoyés, et une fois,
le disque a failli saturer à cause des photos temporaires oubliées.

Votre mission est de mettre en place une infrastructure d'automatisation
complète. L'objectif est que le serveur se gère lui-même pour les
opérations récurrentes, et qu'un nouveau développeur puisse comprendre
d'un coup d'œil ce qui se passe.

Vous avez accès à un répertoire `/srv/recettes/` qui contient
l'application, et à `/srv/scripts/` où vous déposerez vos scripts.
Vous travaillez en tant qu'utilisateur `recettes` (membre du groupe
`recettes`) pour les opérations applicatives, et vous avez accès
à `sudo` pour les opérations système.

### Objectifs du TP

- Créer des scripts Bash robustes avec gestion d'erreurs
- Configurer une crontab complète pour plusieurs tâches périodiques
- Mettre en place un timer systemd pour une tâche critique
- Implémenter une rotation de sauvegardes (conserver les N dernières)
- Diagnostiquer et corriger une tâche planifiée défaillante

### Durée estimée

2 heures 30 minutes

### Prérequis techniques

- Ubuntu 22.04 ou équivalent (peut être simulé avec une VM ou WSL2)
- Accès sudo
- Connaissances en scripting Bash (module 14)
- Connaissances en gestion des services systemd (module 15)

---

## Étape 1 : Préparer l'environnement

### 1.1 Créer la structure des répertoires

Commencez par créer l'arborescence qui accueillera scripts, logs
et sauvegardes :

```bash
# Répertoire des scripts
sudo mkdir -p /srv/scripts
sudo chown recettes:recettes /srv/scripts

# Répertoire des logs de tâches planifiées
sudo mkdir -p /var/log/recettes
sudo chown recettes:recettes /var/log/recettes

# Répertoire des sauvegardes
sudo mkdir -p /var/backups/recettes/{db,logs}
sudo chown -R recettes:recettes /var/backups/recettes

# Répertoire simulant l'application
sudo mkdir -p /srv/recettes/{uploads/tmp,sessions}
sudo chown -R recettes:recettes /srv/recettes
```

Vérifiez la structure créée :

```bash
tree /srv/recettes /srv/scripts /var/log/recettes \
     /var/backups/recettes 2>/dev/null \
     || find /srv/recettes /srv/scripts /var/log/recettes \
             /var/backups/recettes -type d
```

### 1.2 Créer des données de test

Pour pouvoir tester vos scripts, créez quelques fichiers de test
qui simulent les fichiers réels de l'application :

```bash
# Simuler des photos temporaires uploadées il y a longtemps
touch -t 202401010000 /srv/recettes/uploads/tmp/photo1.jpg
touch -t 202401010000 /srv/recettes/uploads/tmp/photo2.png
touch -t 202401010000 /srv/recettes/uploads/tmp/thumb1.jpg

# Simuler des sessions expirées
touch -t 202401010000 /srv/recettes/sessions/sess_abc123
touch -t 202401010000 /srv/recettes/sessions/sess_def456
# Une session récente (ne doit pas être supprimée)
touch /srv/recettes/sessions/sess_recent789

# Simuler des logs applicatifs existants
echo "Log de test" > /var/log/recettes/app.log
```

---

## Étape 2 : Écrire les scripts de maintenance

### 2.1 Script de nettoyage des fichiers temporaires

Créez le script `/srv/scripts/clean-tmp.sh` qui supprime les fichiers
temporaires de plus de 24h dans `/srv/recettes/uploads/tmp/` et les
sessions de plus de 30 minutes dans `/srv/recettes/sessions/`. Le
script doit :

- Afficher un résumé du nombre de fichiers supprimés
- Horodater chaque message
- Retourner un code d'erreur non nul si une suppression échoue
- S'exécuter sans erreur si les répertoires sont vides

```bash
nano /srv/scripts/clean-tmp.sh
```

Une fois le script écrit, rendez-le exécutable et testez-le :

```bash
chmod +x /srv/scripts/clean-tmp.sh
/srv/scripts/clean-tmp.sh
# Vérifiez que les anciens fichiers ont été supprimés
ls /srv/recettes/uploads/tmp/ /srv/recettes/sessions/
```

**Résultat attendu :** `photo1.jpg`, `photo2.png`, `thumb1.jpg`,
`sess_abc123` et `sess_def456` ont été supprimés. `sess_recent789`
est toujours présent.

### 2.2 Script de sauvegarde avec rotation

Créez le script `/srv/scripts/backup-db.sh` qui simule une sauvegarde
de base de données avec rotation. En production, ce script exécuterait
`pg_dump`, mais ici il créera simplement un fichier horodaté pour
simuler l'archive.

Le script doit :

- Créer une archive avec un nom au format `backup-YYYY-MM-DD.tar.gz`
  dans `/var/backups/recettes/db/`
- Supprimer les sauvegardes de plus de 7 jours
- Afficher la liste des sauvegardes conservées après nettoyage
- Retourner 1 en cas d'échec

```bash
nano /srv/scripts/backup-db.sh
chmod +x /srv/scripts/backup-db.sh
```

Testez en créant plusieurs faux backups et en vérifiant la rotation :

```bash
# Simuler des backups anciens
for d in 10 9 8 7 6 5 4 3 2 1; do
    name="backup-$(date -d "-${d} days" '+%Y-%m-%d').tar.gz"
    touch -d "-${d} days" "/var/backups/recettes/db/${name}"
done

# Exécuter le script et observer la rotation
/srv/scripts/backup-db.sh
ls -lh /var/backups/recettes/db/
```

**Résultat attendu :** Seuls les backups des 7 derniers jours
plus celui du jour sont conservés.

### 2.3 Script de health check

Créez le script `/srv/scripts/health-check.sh` qui vérifie que
l'application répond. En l'absence d'une vraie application, le script
vérifiera la présence du répertoire applicatif comme proxy :

```bash
nano /srv/scripts/health-check.sh
```

Le script doit :

- Tester si un fichier ou service est disponible (simulez avec la
  présence de `/srv/recettes/`)
- Afficher `OK` ou `ERREUR` avec un horodatage
- Retourner 0 si OK, 1 si erreur

---

## Étape 3 : Configurer la crontab

### 3.1 Écrire la crontab complète

Configurez la crontab de l'utilisateur `recettes` avec les tâches
suivantes :

| Tâche | Script | Fréquence | Log |
|---|---|---|---|
| Nettoyage tmp | `clean-tmp.sh` | Toutes les heures | `/var/log/recettes/clean-tmp.log` |
| Backup DB | `backup-db.sh` | Chaque nuit à 2h30 | `/var/log/recettes/backup.log` |
| Health check | `health-check.sh` | Toutes les 5 minutes | `/var/log/recettes/health.log` |

```bash
# Passer sur l'utilisateur recettes si nécessaire
sudo -u recettes crontab -e
```

N'oubliez pas :

- Les variables `SHELL` et `PATH` en début de crontab
- `MAILTO=""` pour désactiver les emails
- Des commentaires descriptifs pour chaque tâche
- Les redirections `>> log 2>&1`

### 3.2 Vérifier la crontab

Après configuration, vérifiez que la crontab est bien enregistrée :

```bash
sudo -u recettes crontab -l
```

Attendez quelques minutes et vérifiez que le health check produit
des logs :

```bash
# Attendre que cron déclenche le health check (jusqu'à 5 minutes)
watch -n 10 "cat /var/log/recettes/health.log 2>/dev/null \
    || echo 'Pas encore de log...'"
```

---

## Étape 4 : Configurer un timer systemd

### 4.1 Créer le service et le timer pour la rotation des logs

Pour la tâche la plus critique — la rotation des logs applicatifs
— vous allez utiliser un timer systemd plutôt que cron, pour bénéficier
de la journalisation intégrée.

Créez d'abord un script de rotation minimal :

```bash
cat << 'EOF' | sudo tee /srv/scripts/rotate-logs.sh
#!/bin/bash
# Rotation des logs applicatifs
set -euo pipefail

LOG_FILE="/var/log/recettes/app.log"
ARCHIVE_DIR="/var/backups/recettes/logs"
DATE=$(date '+%Y-%m-%d')

if [ -f "${LOG_FILE}" ] && [ -s "${LOG_FILE}" ]; then
    # Compresser et archiver le log courant
    gzip -c "${LOG_FILE}" > "${ARCHIVE_DIR}/app-${DATE}.log.gz"
    # Vider le log courant (ne pas le supprimer)
    > "${LOG_FILE}"
    echo "Log archivé : app-${DATE}.log.gz"
    # Supprimer les archives de plus de 30 jours
    find "${ARCHIVE_DIR}" -name "app-*.log.gz" -mtime +30 -delete
else
    echo "Rien à archiver."
fi
EOF
sudo chmod +x /srv/scripts/rotate-logs.sh
sudo chown recettes:recettes /srv/scripts/rotate-logs.sh
```

Créez maintenant les fichiers systemd :

```bash
# Fichier service
sudo nano /etc/systemd/system/rotate-logs-recettes.service

# Fichier timer
sudo nano /etc/systemd/system/rotate-logs-recettes.timer
```

Le timer doit s'exécuter chaque nuit à 23h50, en tant qu'utilisateur
`recettes`. Activez-le et vérifiez son état :

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rotate-logs-recettes.timer
systemctl list-timers rotate-logs-recettes.timer
```

### 4.2 Tester le service manuellement

Ajoutez quelques lignes au log pour avoir quelque chose à archiver,
puis déclenchez manuellement le service :

```bash
echo "Ligne de test 1" >> /var/log/recettes/app.log
echo "Ligne de test 2" >> /var/log/recettes/app.log

# Déclencher le service manuellement (sans attendre le timer)
sudo systemctl start rotate-logs-recettes.service

# Vérifier le résultat
ls -lh /var/backups/recettes/logs/
cat /var/log/recettes/app.log  # Doit être vide

# Consulter les logs systemd de la tâche
journalctl -u rotate-logs-recettes.service -n 20
```

---

## Correction du TP {collapsible="true"}

### Correction 2.1 : Script clean-tmp.sh

```bash
#!/bin/bash
# /srv/scripts/clean-tmp.sh
# Nettoyage des fichiers temporaires et sessions expirées

set -euo pipefail

TIMESTAMP="[$(date '+%Y-%m-%d %H:%M:%S')]"
UPLOAD_TMP="/srv/recettes/uploads/tmp"
SESSIONS="/srv/recettes/sessions"

echo "${TIMESTAMP} Début du nettoyage"

# Nettoyage des uploads temporaires (>24h = >1440 minutes)
if [ -d "${UPLOAD_TMP}" ]; then
    count_uploads=$(find "${UPLOAD_TMP}" -type f \
        -mmin +1440 | wc -l)
    find "${UPLOAD_TMP}" -type f -mmin +1440 -delete
    echo "${TIMESTAMP} ${count_uploads} fichier(s) upload supprimé(s)"
else
    echo "${TIMESTAMP} Répertoire uploads inexistant, ignoré"
fi

# Nettoyage des sessions expirées (>30 minutes)
if [ -d "${SESSIONS}" ]; then
    count_sessions=$(find "${SESSIONS}" -type f \
        -mmin +30 | wc -l)
    find "${SESSIONS}" -type f -mmin +30 -delete
    echo "${TIMESTAMP} ${count_sessions} session(s) supprimée(s)"
else
    echo "${TIMESTAMP} Répertoire sessions inexistant, ignoré"
fi

echo "${TIMESTAMP} Nettoyage terminé"
```

### Correction 2.2 : Script backup-db.sh

```bash
#!/bin/bash
# /srv/scripts/backup-db.sh
# Sauvegarde de la base de données avec rotation (7 jours)

set -euo pipefail

TIMESTAMP="[$(date '+%Y-%m-%d %H:%M:%S')]"
BACKUP_DIR="/var/backups/recettes/db"
DATE=$(date '+%Y-%m-%d')
BACKUP_FILE="${BACKUP_DIR}/backup-${DATE}.tar.gz"
RETENTION_DAYS=7

echo "${TIMESTAMP} Début de la sauvegarde"

# Vérifier que le répertoire de destination existe
if [ ! -d "${BACKUP_DIR}" ]; then
    echo "${TIMESTAMP} ERREUR : répertoire ${BACKUP_DIR} introuvable"
    exit 1
fi

# Simulation de pg_dump : en production, remplacer par :
# pg_dump -U recettes recettes_db | gzip > "${BACKUP_FILE}"
echo "Contenu simulé de la sauvegarde du ${DATE}" \
    | gzip > "${BACKUP_FILE}"

echo "${TIMESTAMP} Sauvegarde créée : ${BACKUP_FILE}"

# Rotation : supprimer les sauvegardes de plus de N jours
deleted=$(find "${BACKUP_DIR}" -name "backup-*.tar.gz" \
    -mtime "+${RETENTION_DAYS}" | wc -l)
find "${BACKUP_DIR}" -name "backup-*.tar.gz" \
    -mtime "+${RETENTION_DAYS}" -delete
echo "${TIMESTAMP} ${deleted} ancienne(s) sauvegarde(s) supprimée(s)"

# Afficher les sauvegardes conservées
echo "${TIMESTAMP} Sauvegardes conservées :"
ls -lh "${BACKUP_DIR}/backup-*.tar.gz" 2>/dev/null \
    | awk '{print "  " $NF " (" $5 ")"}'

echo "${TIMESTAMP} Sauvegarde terminée avec succès"
```

### Correction 2.3 : Script health-check.sh

```bash
#!/bin/bash
# /srv/scripts/health-check.sh
# Vérification de la disponibilité de l'application

TIMESTAMP="[$(date '+%Y-%m-%d %H:%M:%S')]"
APP_DIR="/srv/recettes"

# En production : curl --silent --fail http://localhost:3000/health
if [ -d "${APP_DIR}" ]; then
    echo "${TIMESTAMP} OK - Application disponible"
    exit 0
else
    echo "${TIMESTAMP} ERREUR - Application indisponible !"
    exit 1
fi
```

### Correction 3.1 : Crontab

```
# Crontab de recettes — serveur de production
# Application "Recettes de cuisine"

SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=""

# ─────────────────────────────────────────────────
# MONITORING
# ─────────────────────────────────────────────────

# Health check - toutes les 5 minutes
*/5 * * * * flock -n /tmp/healthcheck.lock \
    /srv/scripts/health-check.sh \
    >> /var/log/recettes/health.log 2>&1

# ─────────────────────────────────────────────────
# MAINTENANCE HORAIRE
# ─────────────────────────────────────────────────

# Nettoyage des fichiers temporaires - chaque heure
0 * * * * /srv/scripts/clean-tmp.sh \
    >> /var/log/recettes/clean-tmp.log 2>&1

# ─────────────────────────────────────────────────
# SAUVEGARDES
# ─────────────────────────────────────────────────

# Backup de la base de données - chaque nuit à 2h30
30 2 * * * /srv/scripts/backup-db.sh \
    >> /var/log/recettes/backup.log 2>&1
```

### Correction 4.1 : Timer systemd

**Fichier service :**

```ini
# /etc/systemd/system/rotate-logs-recettes.service
[Unit]
Description=Rotation des logs applicatifs - recettes
After=network.target

[Service]
Type=oneshot
User=recettes
Group=recettes
ExecStart=/srv/scripts/rotate-logs.sh
WorkingDirectory=/srv/scripts
```

**Fichier timer :**

```ini
# /etc/systemd/system/rotate-logs-recettes.timer
[Unit]
Description=Rotation des logs recettes - chaque nuit à 23h50
Requires=rotate-logs-recettes.service

[Timer]
OnCalendar=*-*-* 23:50:00
RandomizedDelaySec=60
Persistent=true

[Install]
WantedBy=timers.target
```

**Commandes complètes :**

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now rotate-logs-recettes.timer
systemctl status rotate-logs-recettes.timer
systemctl list-timers rotate-logs-recettes.timer
```
