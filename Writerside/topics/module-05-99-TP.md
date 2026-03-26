# TP : Configuration d'un serveur Node.js depuis le terminal

## Introduction

### Contexte du TP

Vous venez d'être recruté dans une startup de e-commerce. Votre
premier jour, votre responsable technique vous confie une mission :
configurer l'environnement de staging pour une application Node.js
existante. Le serveur est accessible uniquement en SSH. Pas d'accès
graphique, pas de VS Code connecté à distance.

L'application utilise Express.js, se connecte à une base de données
PostgreSQL et à un service Redis pour le cache. Un fichier
`app.js` partiel vous est fourni, ainsi qu'un fichier de
configuration avec des erreurs volontaires que vous devrez corriger.

Vous devrez créer et modifier plusieurs fichiers de configuration,
corriger des erreurs dans des scripts existants, et documenter
votre intervention. Tout cela en ligne de commande, avec `nano` et
`vim`.

### Objectifs du TP

- Créer des fichiers de configuration depuis le terminal en utilisant
  `nano`
- Corriger un fichier existant avec erreurs en utilisant `vim` et
  ses commandes de substitution
- Rédiger un fichier de documentation en Markdown depuis le terminal
- Choisir l'outil adapté selon le contexte de chaque tâche

### Durée estimée

90 minutes

### Prérequis techniques

- `nano` installé (`sudo apt install nano` si absent)
- `vim` installé (`sudo apt install vim` si absent)
- Connaissance des commandes de base du terminal (modules 1 à 4)
- Aucun serveur réel nécessaire : tout se fait en local dans un
  répertoire de travail

---

## Étape 1 : Mise en place de la structure du projet

### 1.1 Créer l'arborescence du projet

Créez un répertoire de travail `tp-editeurs` dans votre répertoire
personnel, puis créez la structure de répertoires suivante :

```
tp-editeurs/
├── config/
├── scripts/
├── logs/
└── docs/
```

```bash
mkdir -p ~/tp-editeurs/{config,scripts,logs,docs}
cd ~/tp-editeurs
```

Vérifiez la structure avec `tree` ou `ls -la`.

### 1.2 Créer le fichier de variables d'environnement

Avec `nano`, créez le fichier `config/app.env` contenant les
variables d'environnement suivantes. Ces variables seront utilisées
par l'application Node.js :

```
NODE_ENV=staging
PORT=3000
HOST=0.0.0.0

DB_HOST=db-staging.internal
DB_PORT=5432
DB_NAME=ecommerce_staging
DB_USER=app_user
DB_PASSWORD=ChangeMe123!

REDIS_HOST=redis-staging.internal
REDIS_PORT=6379

JWT_SECRET=staging-secret-key-change-in-prod
LOG_LEVEL=debug
```

### 1.3 Créer le fichier de configuration Nginx

Avec `nano`, créez le fichier `config/nginx.conf` avec le contenu
suivant, qui configure Nginx comme reverse proxy vers l'application
Node.js :

```nginx
server {
    listen 80;
    server_name staging.monapp.com;

    access_log /var/log/nginx/monapp-staging.access.log;
    error_log  /var/log/nginx/monapp-staging.error.log;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    location /health {
        proxy_pass http://127.0.0.1:3000/health;
        access_log off;
    }
}
```

---

## Étape 2 : Correction d'un script bugué avec vim

### 2.1 Créer le fichier de départ

Créez le fichier `scripts/deploy-buggy.sh` avec le contenu suivant
(copiez-le tel quel, avec les erreurs intentionnelles) :

```bash
cat > scripts/deploy-buggy.sh << 'SCRIPT'
#!/bin/bash
# Script de déploiement — staging
# Ce script contient des erreurs volontaires à corriger

set -euo pipefail

APP_DIR="/var/www/monapp"
LOG_FILE="/var/log/deploy-staging.log"
ENVIRONNEMENT="STAGNG"
NODE_VERSION="18"

log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $1" | tee -a $LOG_FILE
}

log "=== Début du déploiement sur $ENVIRONNEMENT ==="

# Aller dans le répertoire de l'application
if [ ! -d "$APP_DIR" ]; then
    log "ERREUR : répertoire $APP_DIR introuvable"
    exit 1
fi

cd $APP_DIR

# Récupérer les dernières modifications
log "Pull des dernières modifications..."
git pull orgin main

# Installer les dépendances
log "Installation des dépendances..."
npm installl --production

# Builder l'application
log "Build de l'application..."
npm run buildd

# Relancer le service
log "Relance du service monapp..."
systemctl restartt monapp-staging

# Vérifier que le service tourne
sleep 2
if systemctl is-activve monapp-staging > /dev/null 2>&1; then
    log "Service démarré avec succès"
else
    log "ERREUR : le service n'a pas démarré"
    exit 1
fi

log "=== Déploiement terminé avec succès ==="
SCRIPT
```

### 2.2 Identifier et corriger les erreurs avec vim

Ouvrez le fichier avec `vim` et corrigez toutes les erreurs en
utilisant les commandes de substitution (`:s` et `:%s`). Les erreurs
à corriger sont :

- `STAGNG` → `STAGING` (faute dans la valeur de la variable)
- `orgin` → `origin` (faute dans la commande git)
- `installl` → `install` (faute dans la commande npm)
- `buildd` → `build` (faute dans la commande npm)
- `restartt` → `restart` (faute dans systemctl)
- `is-activve` → `is-active` (faute dans systemctl)

Après correction, rendez le script exécutable et vérifiez sa
syntaxe Bash :

```bash
chmod +x scripts/deploy-buggy.sh
bash -n scripts/deploy-buggy.sh
```

La commande `bash -n` vérifie la syntaxe sans exécuter le script.
Aucune erreur ne doit s'afficher.

---

## Étape 3 : Création du script de health check

### 3.1 Créer le script avec nano

Avec `nano`, créez le fichier `scripts/healthcheck.sh`. Ce script
vérifie que l'application répond correctement en interrogeant son
endpoint `/health`.

Le script doit :
- Définir l'URL à tester (`http://localhost:3000/health`)
- Utiliser `curl` pour tester l'URL (avec un timeout de 5 secondes)
- Afficher "OK" si le code de retour HTTP est 200
- Afficher "ERREUR" suivi du code HTTP sinon
- Retourner le code de sortie 0 si OK, 1 si erreur

```bash
#!/bin/bash
# Vérifie que l'application Node.js répond correctement
# Usage : ./healthcheck.sh

URL="http://localhost:3000/health"
TIMEOUT=5

# Effectuer la requête et récupérer le code HTTP
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" \
    --connect-timeout $TIMEOUT "$URL" 2>/dev/null || echo "000")

if [ "$HTTP_CODE" -eq 200 ]; then
    echo "[OK] Application disponible (HTTP $HTTP_CODE)"
    exit 0
else
    echo "[ERREUR] Application indisponible (HTTP $HTTP_CODE)"
    exit 1
fi
```

Rendez-le exécutable avec `chmod +x scripts/healthcheck.sh`.

### 3.2 Modifier l'URL avec vim

Après réflexion, votre responsable vous indique que le health check
doit utiliser le hostname `staging.monapp.com` au lieu de
`localhost`. Ouvrez le fichier avec `vim` et effectuez le
remplacement avec la commande `:s`.

---

## Étape 4 : Documentation de l'intervention

### 4.1 Créer le fichier de documentation

Avec `nano`, créez le fichier `docs/intervention.md` qui documente
votre intervention de configuration. Ce fichier doit contenir :

- Un titre "Rapport d'intervention — Configuration staging"
- La date du jour (vous pouvez l'écrire manuellement)
- Votre nom (fictif si vous le souhaitez)
- Une section "Fichiers créés" listant les fichiers que vous avez
  créés avec leur emplacement et leur rôle
- Une section "Corrections effectuées" décrivant les erreurs
  corrigées dans `deploy-buggy.sh`
- Une section "Points d'attention" avec au moins deux remarques
  sur des éléments à vérifier ou améliorer avant la mise en
  production

Rédigez ce fichier avec vos propres mots. Il doit faire au minimum
20 lignes.

### 4.2 Vérification finale

Une fois tous les fichiers créés, effectuez une vérification
complète de votre travail :

```bash
# Vérifier la structure finale
tree ~/tp-editeurs

# Vérifier le nombre de lignes de chaque fichier
wc -l ~/tp-editeurs/config/*.env
wc -l ~/tp-editeurs/config/*.conf
wc -l ~/tp-editeurs/scripts/*.sh
wc -l ~/tp-editeurs/docs/*.md

# Vérifier la syntaxe des scripts
bash -n ~/tp-editeurs/scripts/deploy-buggy.sh
bash -n ~/tp-editeurs/scripts/healthcheck.sh

# Vérifier les permissions des scripts
ls -la ~/tp-editeurs/scripts/
```

Les deux scripts doivent avoir le bit exécutable (`x`) et passer
la vérification de syntaxe sans erreur.

---

## Correction du TP {collapsible="true"}

### Étape 1 — Structure et fichiers de configuration

**Structure du projet :**

```bash
mkdir -p ~/tp-editeurs/{config,scripts,logs,docs}
cd ~/tp-editeurs
```

**Fichier config/app.env (créé avec nano) :**

```bash
nano config/app.env
# Saisir le contenu, Ctrl+O, Entrée, Ctrl+X
```

Le contenu est celui fourni dans l'énoncé. Aucune modification
n'est requise, recopiez-le tel quel.

**Fichier config/nginx.conf (créé avec nano) :**

```bash
nano config/nginx.conf
# Même procédure
```

### Étape 2 — Correction avec vim

```bash
vim scripts/deploy-buggy.sh
```

Séquence de commandes vim (mode Commande) :

```
:%s/STAGNG/STAGING/g
:%s/orgin/origin/g
:%s/installl/install/g
:%s/buildd/build/g
:%s/restartt/restart/g
:%s/is-activve/is-active/g
:wq
```

Vérification :

```bash
chmod +x scripts/deploy-buggy.sh
bash -n scripts/deploy-buggy.sh
echo "Code retour : $?"
# Doit afficher : Code retour : 0
```

**Pourquoi utiliser vim ici plutôt que nano ?**

`vim` est plus efficace pour les corrections multiples grâce à la
commande `:%s`. Avec `nano`, il aurait fallu faire `Ctrl+\` six fois
de suite. Avec `vim`, les six substitutions peuvent être effectuées
en séquence rapide en mode Commande.

### Étape 3 — Health check

**Création avec nano :**

```bash
nano scripts/healthcheck.sh
# Saisir le contenu de l'énoncé
chmod +x scripts/healthcheck.sh
```

**Modification avec vim :**

```bash
vim scripts/healthcheck.sh
```

En mode Commande :

```
:%s/localhost/staging.monapp.com/g
:wq
```

Ligne modifiée :

```bash
URL="http://staging.monapp.com/health"
```

### Étape 4 — Documentation

Exemple de fichier `docs/intervention.md` :

```markdown
# Rapport d'intervention — Configuration staging

**Date** : 26 février 2026
**Intervenant** : Jean Dupont
**Durée** : 1h30

## Fichiers créés

### config/app.env
Variables d'environnement de l'application Node.js pour le serveur
de staging. Contient les credentials de base de données PostgreSQL
et Redis, ainsi que les paramètres de l'application.

A NE PAS COMMITER — contient des secrets.

### config/nginx.conf
Configuration Nginx en reverse proxy vers l'application Node.js
sur le port 3000. Configure les logs d'accès et d'erreur séparés
pour le staging.

### scripts/deploy-buggy.sh
Script de déploiement automatisé (après correction des erreurs,
voir section suivante).

### scripts/healthcheck.sh
Script de surveillance : vérifie que l'endpoint /health de
l'application répond avec un HTTP 200.

## Corrections effectuées

Le fichier deploy-buggy.sh contenait 6 fautes de frappe :

- STAGNG → STAGING (variable ENVIRONNEMENT)
- orgin → origin (commande git pull)
- installl → install (commande npm)
- buildd → build (commande npm run)
- restartt → restart (commande systemctl)
- is-activve → is-active (commande systemctl is-active)

Toutes les corrections ont été effectuées avec vim, commande :%s.
La syntaxe du script a été vérifiée avec bash -n.

## Points d'attention

1. Le mot de passe DB_PASSWORD dans app.env est un placeholder
   (ChangeMe123!). Il doit être remplacé par un mot de passe fort
   avant tout déploiement réel.

2. Le JWT_SECRET est générique et prévisible. En production, il
   doit s'agir d'une chaîne aléatoire d'au moins 256 bits.

3. Le script healthcheck.sh ne vérifie pas le contenu de la
   réponse, seulement le code HTTP. Une amélioration serait de
   vérifier que la réponse JSON contient un champ "status": "ok".

4. Le fichier app.env devrait être dans .gitignore et ne jamais
   être commité dans le dépôt Git.
```

### Vérification finale

```bash
tree ~/tp-editeurs
```

Résultat attendu :

```
/home/user/tp-editeurs
├── config
│   ├── app.env
│   └── nginx.conf
├── docs
│   └── intervention.md
├── logs
└── scripts
    ├── deploy-buggy.sh
    └── healthcheck.sh

4 directories, 5 files
```

```bash
ls -la ~/tp-editeurs/scripts/
```

Les deux fichiers `.sh` doivent afficher `-rwxr-xr-x` (ou similaire
avec le `x` présent).

```bash
bash -n ~/tp-editeurs/scripts/deploy-buggy.sh && echo "OK"
bash -n ~/tp-editeurs/scripts/healthcheck.sh && echo "OK"
```

Les deux commandes doivent afficher "OK" sans message d'erreur.
