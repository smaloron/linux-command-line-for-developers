# TP : Sécuriser le déploiement d'une application web

## Introduction

### Contexte du TP

Vous venez d'être recruté comme développeur back-end dans une startup qui
gère une plateforme de réservation en ligne. L'équipe technique est
composée de trois développeurs back-end (groupe `backend`), deux
développeurs front-end (groupe `frontend`), un DevOps (groupe `devops`),
et un responsable technique qui appartient aux trois groupes.

La startup dispose d'un serveur Ubuntu 22.04 sur lequel tourne une
application Node.js exposée via Nginx. Jusqu'ici, le serveur a été mis
en place rapidement et sans rigueur : tout appartient à `root`, les
scripts sont éparpillés, les permissions sont soit trop laxistes (`777`
partout), soit trop restrictives (l'application plante car elle ne peut
pas écrire ses logs).

Votre première mission : auditer et corriger les permissions du serveur
pour le rendre sécurisé et fonctionnel.

### Objectifs du TP

- Analyser et diagnostiquer des problèmes de permissions réels
- Appliquer `chmod` et `chown` pour corriger une configuration défaillante
- Mettre en place des permissions adaptées à chaque type de fichier
- Configurer un répertoire partagé avec setgid et sticky bit
- Utiliser `umask` pour sécuriser les créations de fichiers futures

### Durée estimée

2 heures

### Prérequis techniques

- Linux (Ubuntu 22.04 recommandé), accessible en local ou via WSL
- Droits `sudo` sur la machine de travail
- Modules 7.1 et 7.2 vus et compris
- Notions de base sur Nginx et Node.js (pas de configuration, juste
  la connaissance de leur existence)

---

## Étape 1 : Mise en place de l'environnement

### 1.1 Créer les utilisateurs et groupes de test

Pour simuler l'environnement de la startup, créez les utilisateurs et
groupes suivants sur votre machine :

```bash
# Créer les groupes
sudo groupadd backend
sudo groupadd frontend
sudo groupadd devops

# Créer des utilisateurs de test
sudo useradd -m -G backend sara
sudo useradd -m -G frontend theo
sudo useradd -m -G devops,backend,frontend alexis

# Créer l'utilisateur applicatif (sans login interactif)
sudo useradd --system --no-create-home --shell /sbin/nologin nodeapp
sudo usermod -aG backend nodeapp
```

Vérifiez la création avec :

```bash
getent group backend frontend devops
id sara
id theo
id alexis
```

### 1.2 Créer la structure de fichiers initiale (avec les mauvaises permissions)

Exécutez le script suivant pour reproduire la situation problématique
du serveur :

```bash
# Créer la structure du projet
sudo mkdir -p /opt/reservation-app/{src,public,logs,scripts,config}
sudo mkdir -p /opt/reservation-app/public/{css,js,images}

# Créer des fichiers représentatifs
sudo touch /opt/reservation-app/src/server.js
sudo touch /opt/reservation-app/src/database.js
sudo touch /opt/reservation-app/config/app.conf
sudo touch /opt/reservation-app/config/.env
sudo touch /opt/reservation-app/public/index.html
sudo touch /opt/reservation-app/public/css/style.css
sudo touch /opt/reservation-app/scripts/deploy.sh
sudo touch /opt/reservation-app/scripts/backup.sh
sudo touch /opt/reservation-app/scripts/healthcheck.sh
sudo touch /opt/reservation-app/logs/app.log
sudo touch /opt/reservation-app/logs/error.log

# Appliquer les "mauvaises" permissions d'origine
sudo chmod -R 777 /opt/reservation-app/
sudo chown -R root:root /opt/reservation-app/
```

### 1.3 Auditer la situation initiale

Avant de corriger quoi que ce soit, documentez l'état actuel :

```bash
# Afficher toutes les permissions récursivement
ls -laR /opt/reservation-app/

# Ou de façon plus lisible avec tree (si installé)
sudo apt install tree -y
tree -p -u -g /opt/reservation-app/
```

Répondez aux questions d'audit suivantes avant de passer à l'étape 2 :

1. Quel utilisateur peut modifier le fichier `.env` ?
2. Un utilisateur malveillant extérieur pourrait-il lire `.env` ?
3. Les scripts `.sh` ont-ils trop ou pas assez de permissions ?
4. Nginx (qui tourne sous `www-data`) peut-il servir les fichiers de
   `public/` ?

---

## Étape 2 : Correction de la propriété

### 2.1 Attribuer la propriété aux bons utilisateurs

Voici les règles de propriété à appliquer :

- L'application tourne sous `nodeapp:backend`
- Les scripts de déploiement appartiennent au groupe `devops`
- Les fichiers publics sont lisibles par `www-data` (others)
- Les logs appartiennent à `nodeapp:backend`

```bash
# Propriété générale du projet
sudo chown -R nodeapp:backend /opt/reservation-app/

# Les scripts de déploiement appartiennent au devops
sudo chown root:devops /opt/reservation-app/scripts/deploy.sh
sudo chown root:devops /opt/reservation-app/scripts/backup.sh

# Le healthcheck est utilisé par nodeapp
sudo chown nodeapp:backend /opt/reservation-app/scripts/healthcheck.sh
```

Vérifiez avec `ls -la /opt/reservation-app/scripts/`.

### 2.2 Configurer la propriété du répertoire de logs

Le répertoire `logs/` doit permettre à `nodeapp` d'écrire, et aux
membres de `backend` de lire (pour déboguer). Les `devops` doivent aussi
pouvoir accéder aux logs :

```bash
# nodeapp:backend possède les logs
sudo chown -R nodeapp:backend /opt/reservation-app/logs/

# Vérifier
ls -la /opt/reservation-app/logs/
```

---

## Étape 3 : Configuration des permissions

### 3.1 Permissions des fichiers de configuration

Les fichiers de configuration contiennent des informations sensibles
(mots de passe de base de données, clés API). Appliquez les permissions
appropriées :

```bash
# .env : lisible et modifiable uniquement par nodeapp
sudo chmod 600 /opt/reservation-app/config/.env

# app.conf : lisible par backend, modifiable par nodeapp
sudo chmod 640 /opt/reservation-app/config/app.conf

# Répertoire config : accessible uniquement par backend
sudo chmod 750 /opt/reservation-app/config/
```

Testez que `theo` (frontend) ne peut pas lire `.env` :

```bash
sudo -u theo cat /opt/reservation-app/config/.env
# Doit afficher : Permission denied
```

### 3.2 Permissions des fichiers sources

Le code source doit être lisible par `backend` pour permettre le
débogage, mais le serveur web ne doit pas exposer les sources :

```bash
# Répertoire src : accessible par backend
sudo chmod 750 /opt/reservation-app/src/
# Fichiers sources
sudo find /opt/reservation-app/src -type f -exec chmod 640 {} +
```

### 3.3 Permissions des fichiers publics

Les fichiers dans `public/` doivent être servis par Nginx (`www-data`).
`www-data` n'est dans aucun groupe du projet, donc il accède via
"others" :

```bash
# Répertoire public : lisible par tous (pour www-data)
sudo chmod 755 /opt/reservation-app/public/
sudo find /opt/reservation-app/public -type d -exec chmod 755 {} +
sudo find /opt/reservation-app/public -type f -exec chmod 644 {} +
```

Testez que `www-data` peut lire `index.html` :

```bash
sudo -u www-data cat /opt/reservation-app/public/index.html
# Doit fonctionner (fichier vide mais accessible)
```

### 3.4 Permissions des scripts

Les scripts de déploiement doivent être exécutables uniquement par les
personnes autorisées :

```bash
# deploy.sh et backup.sh : exécutables par devops uniquement
sudo chmod 750 /opt/reservation-app/scripts/deploy.sh
sudo chmod 750 /opt/reservation-app/scripts/backup.sh

# healthcheck.sh : exécutable par nodeapp et backend
sudo chmod 750 /opt/reservation-app/scripts/healthcheck.sh

# Vérifier que theo (frontend) ne peut pas exécuter deploy.sh
sudo -u theo /opt/reservation-app/scripts/deploy.sh
# Doit afficher : Permission denied
```

---

## Étape 4 : Répertoire partagé avec permissions spéciales

### 4.1 Créer un espace de travail collaboratif

L'équipe a besoin d'un répertoire `/srv/shared-assets` où front-end et
back-end peuvent déposer des fichiers partagés (maquettes, contrats
d'API, documentation). Les règles sont :

- Tous les membres de `frontend` et `backend` peuvent lire et écrire
- Les fichiers créés appartiennent automatiquement au groupe `backend`
  (groupe de référence pour le projet)
- Un développeur ne peut pas supprimer les fichiers d'un autre

```bash
# Créer le groupe partagé
sudo groupadd sharedteam
sudo usermod -aG sharedteam sara
sudo usermod -aG sharedteam theo
sudo usermod -aG sharedteam alexis

# Créer le répertoire
sudo mkdir -p /srv/shared-assets

# Propriété
sudo chown root:sharedteam /srv/shared-assets

# Permissions : 3770 = setgid + sticky + rwxrwx---
# setgid (2) : héritage de groupe
# sticky (1) : protection des fichiers individuels
# 770 : rwx pour user et group, rien pour others
sudo chmod 3770 /srv/shared-assets
```

### 4.2 Tester le comportement

```bash
# sara (backend) crée un fichier
sudo -u sara touch /srv/shared-assets/api-spec.md
ls -la /srv/shared-assets/api-spec.md
# Le groupe doit être sharedteam (pas backend grâce au setgid)

# theo (frontend) peut lire et écrire
sudo -u theo echo "contenu" >> /srv/shared-assets/api-spec.md
sudo -u theo cat /srv/shared-assets/api-spec.md

# theo ne peut PAS supprimer le fichier de sara (sticky bit)
sudo -u theo rm /srv/shared-assets/api-spec.md
# Doit afficher : Operation not permitted

# sara peut supprimer son propre fichier
sudo -u sara rm /srv/shared-assets/api-spec.md
# Doit fonctionner
```

---

## Étape 5 : Configurer l'umask

### 5.1 Définir un umask approprié

Pour l'utilisateur `nodeapp`, vous souhaitez que les fichiers créés
(notamment les logs) ne soient pas lisibles par les "others" :

```bash
# Simuler la création de fichiers avec différents umask
# Umask par défaut (022)
umask 022
touch /tmp/test-022.txt
ls -la /tmp/test-022.txt
# -rw-r--r-- : lisible par tous

# Umask plus restrictif (027)
umask 027
touch /tmp/test-027.txt
ls -la /tmp/test-027.txt
# -rw-r----- : lisible uniquement par le groupe

# Remettre le umask standard
umask 022
```

### 5.2 Persister la configuration pour nodeapp

Pour que `nodeapp` utilise toujours `umask 027`, ajoutez-le au profil
système :

```bash
# Créer un fichier de configuration d'environnement pour nodeapp
sudo bash -c 'cat > /etc/profile.d/nodeapp-umask.sh << EOF
# Umask restrictif pour l application nodeapp
if [ "\$(id -un)" = "nodeapp" ]; then
    umask 027
fi
EOF'

sudo chmod 644 /etc/profile.d/nodeapp-umask.sh
```

---

## Correction du TP {collapsible="true"}

### Résumé des commandes complètes

Voici le script de configuration complet, commenté :

```bash
#!/bin/bash
# Script de sécurisation des permissions - Reservation App
# Usage : sudo bash securise-permissions.sh

set -euo pipefail

APP_DIR="/opt/reservation-app"

echo "=== Étape 1 : Propriété des fichiers ==="

# Propriété générale
chown -R nodeapp:backend "$APP_DIR"

# Scripts devops
chown root:devops "$APP_DIR/scripts/deploy.sh"
chown root:devops "$APP_DIR/scripts/backup.sh"
chown nodeapp:backend "$APP_DIR/scripts/healthcheck.sh"

echo "=== Étape 2 : Permissions des fichiers sensibles ==="

# Fichiers de configuration
chmod 750 "$APP_DIR/config/"
chmod 600 "$APP_DIR/config/.env"
chmod 640 "$APP_DIR/config/app.conf"

echo "=== Étape 3 : Permissions du code source ==="

chmod 750 "$APP_DIR/src/"
find "$APP_DIR/src" -type f -exec chmod 640 {} +

echo "=== Étape 4 : Permissions des fichiers publics ==="

find "$APP_DIR/public" -type d -exec chmod 755 {} +
find "$APP_DIR/public" -type f -exec chmod 644 {} +

echo "=== Étape 5 : Permissions des scripts ==="

chmod 750 "$APP_DIR/scripts/deploy.sh"
chmod 750 "$APP_DIR/scripts/backup.sh"
chmod 750 "$APP_DIR/scripts/healthcheck.sh"

echo "=== Étape 6 : Permissions des logs ==="

chmod 750 "$APP_DIR/logs/"
find "$APP_DIR/logs" -type f -exec chmod 640 {} +

echo "=== Étape 7 : Répertoire partagé ==="

# Créer seulement si absent
if [ ! -d /srv/shared-assets ]; then
    mkdir -p /srv/shared-assets
fi
chown root:sharedteam /srv/shared-assets
# 3770 = setgid(2) + sticky(1) + rwxrwx--- (770)
chmod 3770 /srv/shared-assets

echo ""
echo "=== Résultat final ==="
ls -laR "$APP_DIR"
ls -ld /srv/shared-assets

echo ""
echo "Configuration terminée."
```

### Réponses aux questions d'audit (étape 1.3)

**1. Qui peut modifier `.env` ?**

Avec `777` et propriétaire `root`, n'importe quel utilisateur du système
peut modifier le fichier. C'est une faille de sécurité critique car
`.env` contient les secrets de l'application.

**2. Un utilisateur extérieur peut-il lire `.env` ?**

Oui, avec `777`, le fichier est lisible, modifiable et exécutable par
tous. Un utilisateur `charlie` sans aucun groupe du projet peut accéder
au fichier.

**3. Les scripts ont-ils trop ou pas assez de permissions ?**

Trop : `777` permet à n'importe qui d'exécuter et de modifier les scripts.
Un utilisateur malveillant pourrait modifier `deploy.sh` pour y injecter
des commandes arbitraires, qui s'exécuteraient lors du prochain déploiement
avec les droits du propriétaire.

**4. Nginx peut-il servir les fichiers ?**

Oui, mais seulement parce que `777` donne accès à tous. C'est une
coïncidence dangereuse — les bons fichiers sont accessibles pour les
mauvaises raisons. Après correction, `www-data` accède via "others"
avec les permissions `r--` (644), ce qui est à la fois suffisant
et sécurisé.

### Tableau récapitulatif des permissions finales

```
/opt/reservation-app/
├── config/              drwxr-x---  nodeapp:backend  (750)
│   ├── .env             -rw-------  nodeapp:backend  (600)
│   └── app.conf         -rw-r-----  nodeapp:backend  (640)
├── src/                 drwxr-x---  nodeapp:backend  (750)
│   ├── server.js        -rw-r-----  nodeapp:backend  (640)
│   └── database.js      -rw-r-----  nodeapp:backend  (640)
├── public/              drwxr-xr-x  nodeapp:backend  (755)
│   ├── index.html       -rw-r--r--  nodeapp:backend  (644)
│   └── css/             drwxr-xr-x  nodeapp:backend  (755)
│       └── style.css    -rw-r--r--  nodeapp:backend  (644)
├── scripts/             drwxr-x---  nodeapp:backend  (750)
│   ├── deploy.sh        -rwxr-x---  root:devops      (750)
│   ├── backup.sh        -rwxr-x---  root:devops      (750)
│   └── healthcheck.sh   -rwxr-x---  nodeapp:backend  (750)
└── logs/                drwxr-x---  nodeapp:backend  (750)
    ├── app.log          -rw-r-----  nodeapp:backend  (640)
    └── error.log        -rw-r-----  nodeapp:backend  (640)

/srv/shared-assets/      drwxrws--T  root:sharedteam  (3770)
```
