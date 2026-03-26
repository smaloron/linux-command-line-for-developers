# TP : Système de sauvegarde et déploiement automatisé

## Introduction

### Contexte du TP

Vous venez d'être recruté comme développeur dans une PME qui héberge
une application web interne pour la gestion des ressources humaines.
Le responsable technique vous confie votre première mission : mettre
en place un système de sauvegarde fiable et un script de déploiement
réutilisable.

Jusqu'à présent, les sauvegardes étaient faites manuellement, de
manière irrégulière, et les déploiements se faisaient à la main sans
procédure documentée. Une restauration d'urgence récente a pris quatre
heures parce que personne ne savait exactement où étaient les
sauvegardes ni comment les utiliser.

Votre mission : automatiser tout cela proprement, avec des scripts
robustes, documentés et testables.

L'application est une application Node.js. Sur votre machine locale,
elle est dans `~/tp-module13/app/`. Vous simulerez le serveur distant
en utilisant un second répertoire local, `~/tp-module13/remote/`,
qui jouera le rôle du serveur de production.

### Objectifs du TP

- Créer et vérifier des archives tar.gz excluant les fichiers non
  pertinents
- Mettre en place un système de sauvegarde avec rotation
- Écrire un script de déploiement complet avec `rsync`
- Valider un déploiement avec `curl`
- Comparer les formats de compression et choisir le bon selon
  le contexte

### Durée estimée

2h30 à 3h

### Prérequis techniques

- Linux ou WSL2 avec Bash
- `tar`, `gzip`, `zip`, `rsync`, `curl`, `jq` installés
- Notions de base de scripting bash (Module 14 ou équivalent)
- SSH configuré pour la connexion à votre serveur (pour l'étape
  optionnelle)

---

## Étape 1 : Mise en place de l'environnement

### 1.1 Créer la structure de l'application simulée

Commencez par créer une arborescence qui simule une vraie application
Node.js.

```bash
# Créer les répertoires de travail
mkdir -p ~/tp-module13/{app,remote,backups,scripts}

# Créer la structure de l'application
mkdir -p ~/tp-module13/app/{src,config,public,logs,node_modules,.git}

# Créer les fichiers de l'application
cat > ~/tp-module13/app/src/index.js << 'EOF'
// Point d'entrée de l'application
const express = require('express');
const app = express();
app.get('/health', (req, res) => {
    res.json({ status: 'ok', version: '1.0.0' });
});
app.listen(3000);
EOF

cat > ~/tp-module13/app/config/app.conf << 'EOF'
PORT=3000
NODE_ENV=production
LOG_LEVEL=info
EOF

cat > ~/tp-module13/app/.env << 'EOF'
DB_PASSWORD=secret123
API_KEY=mysecretapikey
EOF

echo "Fichier HTML principal" > ~/tp-module13/app/public/index.html
echo "body { margin: 0; }" > ~/tp-module13/app/public/style.css

# Simuler un répertoire node_modules volumineux
mkdir -p ~/tp-module13/app/node_modules/express/lib
echo "// module express simulé" > \
    ~/tp-module13/app/node_modules/express/index.js

# Simuler des logs
echo "2024-01-15 10:00:01 INFO Server started" > \
    ~/tp-module13/app/logs/app.log
echo "2024-01-15 10:05:22 ERROR Database connection failed" >> \
    ~/tp-module13/app/logs/app.log

cat > ~/tp-module13/app/package.json << 'EOF'
{
    "name": "rh-app",
    "version": "1.0.0",
    "description": "Application RH interne"
}
EOF

echo "# Application RH" > ~/tp-module13/app/README.md

echo "Structure créée :"
find ~/tp-module13/app -type f | sort
```

### 1.2 Vérifier la structure

```bash
# Lister l'arborescence complète
ls -la ~/tp-module13/app/
echo ""
echo "Taille totale de l'application :"
du -sh ~/tp-module13/app/
```

---

## Étape 2 : Création et vérification des archives

### 2.1 Créer votre première archive

Créez une archive compressée de l'application en excluant les
éléments qui ne doivent pas être archivés.

**À exclure :** `node_modules/`, `.git/`, `.env`, `logs/`

```bash
cd ~/tp-module13/

# Créer l'archive
tar -czvf backups/app-test.tar.gz app/ \
    --exclude="app/node_modules" \
    --exclude="app/.git" \
    --exclude="app/.env" \
    --exclude="app/logs"

# Vérifier le contenu de l'archive
echo "=== Contenu de l'archive ==="
tar -tvf backups/app-test.tar.gz

# Vérifier que .env et node_modules sont bien absents
echo ""
echo "=== Vérification : .env présent ? ==="
tar -tvf backups/app-test.tar.gz | grep ".env" \
    && echo "PROBLEME : .env trouvé !" \
    || echo "OK : .env absent de l'archive"

echo "=== Vérification : node_modules présent ? ==="
tar -tvf backups/app-test.tar.gz | grep "node_modules" \
    && echo "PROBLEME : node_modules trouvé !" \
    || echo "OK : node_modules absent de l'archive"
```

### 2.2 Comparer les formats de compression

Comparez l'efficacité de gzip, bzip2 et zip sur votre archive.

```bash
cd ~/tp-module13/

# gzip
tar -czf backups/app-compare.tar.gz app/ \
    --exclude="app/node_modules" \
    --exclude="app/.git" \
    --exclude="app/.env" \
    --exclude="app/logs"

# bzip2
tar -cjf backups/app-compare.tar.bz2 app/ \
    --exclude="app/node_modules" \
    --exclude="app/.git" \
    --exclude="app/.env" \
    --exclude="app/logs"

# zip
zip -r backups/app-compare.zip app/ \
    --exclude "app/node_modules/*" \
    --exclude "app/.git/*" \
    --exclude "app/.env" \
    --exclude "app/logs/*"

# Comparer les tailles
echo "=== Comparaison des tailles ==="
echo "Répertoire source :"
du -sh app/
echo ""
echo "Archives :"
ls -lh backups/app-compare.*
du -sh backups/app-compare.*
```

**Question de réflexion :** Quel format choisiriez-vous pour une
sauvegarde nocturne automatisée ? Pourquoi ?

---

## Étape 3 : Script de sauvegarde avec rotation

### 3.1 Écrire le script de sauvegarde

Créez un script `backup.sh` qui automatise la sauvegarde et conserve
uniquement les N dernières sauvegardes.

```bash
cat > ~/tp-module13/scripts/backup.sh << 'SCRIPT'
#!/bin/bash
# Script de sauvegarde avec rotation
# Usage : ./backup.sh [nombre_de_sauvegardes_a_conserver]
set -euo pipefail

# --- Configuration ---
APP_DIR="${HOME}/tp-module13/app"
BACKUP_DIR="${HOME}/tp-module13/backups"
# Nombre de sauvegardes à conserver (défaut : 5)
MAX_BACKUPS="${1:-5}"
APP_NAME="rh-app"

# --- Fonctions ---
log() {
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"
}

# --- Vérifications préliminaires ---
if [ ! -d "${APP_DIR}" ]; then
    log "ERREUR : Le répertoire source n'existe pas : ${APP_DIR}"
    exit 1
fi

mkdir -p "${BACKUP_DIR}"

# --- Création de la sauvegarde ---
DATE=$(date +%Y%m%d-%H%M%S)
ARCHIVE="${BACKUP_DIR}/${APP_NAME}-${DATE}.tar.gz"

log "Début de la sauvegarde vers ${ARCHIVE}"

tar -czf "${ARCHIVE}" -C "$(dirname "${APP_DIR}")" \
    "$(basename "${APP_DIR}")/" \
    --exclude="$(basename "${APP_DIR}")/node_modules" \
    --exclude="$(basename "${APP_DIR}")/.git" \
    --exclude="$(basename "${APP_DIR}")/.env" \
    --exclude="$(basename "${APP_DIR}")/logs"

# Vérifier l'intégrité de l'archive
if tar -tzf "${ARCHIVE}" > /dev/null 2>&1; then
    log "Archive valide : ${ARCHIVE}"
    log "Taille : $(du -sh "${ARCHIVE}" | cut -f1)"
else
    log "ERREUR : L'archive est corrompue !"
    rm -f "${ARCHIVE}"
    exit 1
fi

# --- Rotation : supprimer les anciennes sauvegardes ---
BACKUP_COUNT=$(ls "${BACKUP_DIR}/${APP_NAME}-"*.tar.gz 2>/dev/null \
    | wc -l)
log "Nombre de sauvegardes existantes : ${BACKUP_COUNT}"

if [ "${BACKUP_COUNT}" -gt "${MAX_BACKUPS}" ]; then
    EXCESS=$((BACKUP_COUNT - MAX_BACKUPS))
    log "Suppression des ${EXCESS} sauvegardes les plus anciennes..."
    ls -t "${BACKUP_DIR}/${APP_NAME}-"*.tar.gz \
        | tail -n "${EXCESS}" \
        | xargs rm -f
    log "Rotation terminée"
fi

# --- Résumé ---
log "=== Sauvegarde terminée ==="
log "Sauvegardes conservées :"
ls -lht "${BACKUP_DIR}/${APP_NAME}-"*.tar.gz 2>/dev/null \
    || log "Aucune sauvegarde trouvée"
SCRIPT

chmod +x ~/tp-module13/scripts/backup.sh
```

### 3.2 Tester le script de sauvegarde

```bash
cd ~/tp-module13/

# Premier lancement
./scripts/backup.sh

# Attendre 2 secondes et relancer (pour avoir des dates différentes)
sleep 2
./scripts/backup.sh

sleep 2
./scripts/backup.sh

sleep 2
./scripts/backup.sh

# Lancer avec rotation à 3 sauvegardes maximum
./scripts/backup.sh 3

# Vérifier que la rotation fonctionne
echo ""
echo "=== Sauvegardes présentes ==="
ls -lht ~/tp-module13/backups/*.tar.gz
echo "Nombre : $(ls ~/tp-module13/backups/*.tar.gz | wc -l)"
echo "Attendu : 3 maximum"
```

---

## Étape 4 : Script de déploiement avec `rsync`

### 4.1 Simuler un déploiement local

Puisque nous n'avons pas accès à un serveur distant dans ce TP,
nous allons simuler le serveur avec un répertoire local. `rsync`
fonctionne de la même manière en local et en distant.

```bash
# Créer la "destination distante" simulée
mkdir -p ~/tp-module13/remote/www/rh-app

# Premier déploiement
echo "=== Premier déploiement ==="
rsync -avz --progress \
    --exclude=".git/" \
    --exclude="node_modules/" \
    --exclude=".env" \
    --exclude="logs/" \
    ~/tp-module13/app/ \
    ~/tp-module13/remote/www/rh-app/

echo ""
echo "=== Contenu déployé ==="
find ~/tp-module13/remote/www/rh-app -type f | sort

# Modifier un fichier dans l'application
echo "// Version 1.0.1" >> ~/tp-module13/app/src/index.js

# Ajouter un nouveau fichier
echo "SELECT 1;" > ~/tp-module13/app/src/db.js

# Deuxième déploiement : seulement les changements
echo ""
echo "=== Deuxième déploiement (incrémental) ==="
rsync -avz --progress \
    --exclude=".git/" \
    --exclude="node_modules/" \
    --exclude=".env" \
    --exclude="logs/" \
    ~/tp-module13/app/ \
    ~/tp-module13/remote/www/rh-app/
```

### 4.2 Écrire le script de déploiement complet

```bash
cat > ~/tp-module13/scripts/deploy.sh << 'SCRIPT'
#!/bin/bash
# Script de déploiement de l'application RH
# Usage : ./deploy.sh [local|prod]
set -euo pipefail

# --- Configuration ---
ENVIRONMENT="${1:-local}"
LOCAL_SRC="${HOME}/tp-module13/app/"

# Destinations selon l'environnement
case "${ENVIRONMENT}" in
    local)
        DEST="${HOME}/tp-module13/remote/www/rh-app/"
        HEALTH_URL=""  # Pas de health check en local
        ;;
    prod)
        DEST="deploy@prod.example.com:/var/www/rh-app/"
        HEALTH_URL="https://prod.example.com/health"
        SSH_KEY="${HOME}/.ssh/id_prod"
        ;;
    *)
        echo "Usage : $0 [local|prod]" >&2
        exit 1
        ;;
esac

# --- Fonctions ---
log() {
    echo "[$(date '+%H:%M:%S')] [$ENVIRONMENT] $*"
}

check_health() {
    local url="$1"
    local max_attempts=5
    local attempt=1

    while [ $attempt -le $max_attempts ]; do
        log "Health check (tentative ${attempt}/${max_attempts})..."
        STATUS=$(curl -sf --max-time 5 "${url}" \
            | jq -r '.status' 2>/dev/null || echo "error")

        if [ "${STATUS}" = "ok" ]; then
            log "Application opérationnelle"
            return 0
        fi

        log "Pas encore prête, nouvelle tentative dans 3s..."
        sleep 3
        attempt=$((attempt + 1))
    done

    log "ERREUR : L'application ne répond pas après ${max_attempts} tentatives"
    return 1
}

build_rsync_cmd() {
    local cmd="rsync -avz --progress --delete"
    cmd="${cmd} --exclude='.git/'"
    cmd="${cmd} --exclude='node_modules/'"
    cmd="${cmd} --exclude='.env'"
    cmd="${cmd} --exclude='logs/'"

    if [ "${ENVIRONMENT}" = "prod" ] && [ -f "${SSH_KEY}" ]; then
        cmd="${cmd} -e 'ssh -i ${SSH_KEY}'"
    fi

    echo "${cmd}"
}

# --- Étape 1 : Dry-run ---
log "=== Simulation du déploiement ==="
RSYNC_CMD=$(build_rsync_cmd)
eval "${RSYNC_CMD} --dry-run '${LOCAL_SRC}' '${DEST}'"

echo ""
read -rp "Confirmer le déploiement ? [o/N] " CONFIRM
if [ "${CONFIRM,,}" != "o" ]; then
    log "Déploiement annulé par l'utilisateur"
    exit 0
fi

# --- Étape 2 : Sauvegarde préalable ---
log "=== Sauvegarde avant déploiement ==="
"$(dirname "$0")/backup.sh" 5

# --- Étape 3 : Déploiement ---
log "=== Déploiement en cours ==="
eval "${RSYNC_CMD} '${LOCAL_SRC}' '${DEST}'"
log "Fichiers synchronisés avec succès"

# --- Étape 4 : Health check (si URL définie) ---
if [ -n "${HEALTH_URL}" ]; then
    log "=== Vérification de l'application ==="
    sleep 5
    check_health "${HEALTH_URL}"
fi

log "=== Déploiement ${ENVIRONMENT} terminé avec succès ==="
SCRIPT

chmod +x ~/tp-module13/scripts/deploy.sh
```

### 4.3 Tester le script de déploiement

```bash
# Tester le déploiement local
cd ~/tp-module13/
./scripts/deploy.sh local

# Vérifier que le déploiement est correct
echo ""
echo "=== Vérification du déploiement ==="
echo "Fichiers déployés :"
find ~/tp-module13/remote/www/rh-app -type f | sort

echo ""
echo "=== .env absent du déploiement ? ==="
find ~/tp-module13/remote/www/rh-app -name ".env" \
    && echo "PROBLEME : .env déployé !" \
    || echo "OK : .env non déployé"

echo ""
echo "=== Sauvegardes créées par le déploiement ==="
ls -lht ~/tp-module13/backups/*.tar.gz 2>/dev/null || true
```

---

## Étape 5 : Téléchargement et traitement avec `curl`

### 5.1 Consommer une API publique

Utilisez `curl` et `jq` pour récupérer des données depuis une API
publique et les traiter.

```bash
# API publique : JSONPlaceholder (données de test)

echo "=== Récupérer les utilisateurs ==="
curl -s https://jsonplaceholder.typicode.com/users \
    | jq '.[0:3] | .[] | {id, name, email}'

echo ""
echo "=== Compter les posts par utilisateur ==="
curl -s https://jsonplaceholder.typicode.com/posts \
    | jq 'group_by(.userId) | .[] | {
        userId: .[0].userId,
        nb_posts: length
    }'

echo ""
echo "=== Sauvegarder les données en local ==="
curl -s https://jsonplaceholder.typicode.com/users \
    > ~/tp-module13/backups/users-backup.json

echo "Fichier créé :"
ls -lh ~/tp-module13/backups/users-backup.json
echo "Préview :"
jq '.[0] | {id, name, email}' \
    ~/tp-module13/backups/users-backup.json
```

### 5.2 Simuler le téléchargement d'un artifact

Dans les pipelines CI/CD, on télécharge souvent des artifacts depuis
un serveur. Simulons ce cas avec `wget`.

```bash
# Télécharger un fichier de référence (exemple avec un petit fichier)
echo "=== Téléchargement avec wget ==="
wget -q --show-progress \
    -O ~/tp-module13/backups/jq-linux.tar.gz \
    "https://github.com/nicowillis/public-test-files/raw/main/sample.tar.gz" \
    2>/dev/null \
    || echo "(URL de test - à adapter avec un vrai artifact)"

# Alternative : créer un artifact local à distribuer
echo "=== Création d'un artifact de release ==="
cd ~/tp-module13
tar -czvf backups/rh-app-v1.0.0-release.tar.gz app/ \
    --exclude="app/node_modules" \
    --exclude="app/.git" \
    --exclude="app/.env" \
    --exclude="app/logs"

# Créer un checksum SHA256 pour vérifier l'intégrité
sha256sum backups/rh-app-v1.0.0-release.tar.gz \
    > backups/rh-app-v1.0.0-release.tar.gz.sha256

echo ""
echo "=== Artifact et checksum créés ==="
ls -lh backups/rh-app-v1.0.0-release.tar.gz*
cat backups/rh-app-v1.0.0-release.tar.gz.sha256

# Vérifier le checksum
echo ""
echo "=== Vérification du checksum ==="
cd backups && sha256sum -c rh-app-v1.0.0-release.tar.gz.sha256
```

---

## Étape 6 : Bilan et récapitulatif

### 6.1 Vérifier l'ensemble du travail

```bash
echo "=== Bilan du TP Module 13 ==="
echo ""
echo "Structure créée :"
find ~/tp-module13 -not -path "*/node_modules/*" \
    -not -path "*/.git/*" | sort

echo ""
echo "Scripts créés :"
ls -lh ~/tp-module13/scripts/

echo ""
echo "Sauvegardes créées :"
ls -lh ~/tp-module13/backups/

echo ""
echo "Espace total utilisé :"
du -sh ~/tp-module13/
```

### 6.2 Nettoyage (optionnel)

```bash
# Supprimer tout l'environnement de TP
# ATTENTION : cette commande est irréversible
read -rp "Supprimer l'environnement de TP ? [o/N] " CONFIRM
if [ "${CONFIRM,,}" = "o" ]; then
    rm -rf ~/tp-module13/
    echo "Environnement supprimé"
fi
```

---

## Correction du TP {collapsible="true"}

### Étape 1 — Structure

La structure doit ressembler à ceci après l'étape 1 :

```
tp-module13/
├── app/
│   ├── .env
│   ├── .git/
│   ├── config/
│   │   └── app.conf
│   ├── logs/
│   │   └── app.log
│   ├── node_modules/
│   │   └── express/
│   ├── package.json
│   ├── public/
│   │   ├── index.html
│   │   └── style.css
│   ├── README.md
│   └── src/
│       └── index.js
├── backups/
├── remote/
└── scripts/
```

### Étape 2 — Formats de compression

Pour des fichiers de code source (texte), les résultats typiques sont :

- `gzip` : ratio ~60-70%, vitesse élevée
- `bzip2` : ratio ~65-75%, vitesse modérée
- `zip` : ratio ~60-70%, vitesse élevée, compatible multi-OS

**Pour une sauvegarde automatisée nocturne** : `gzip` est le meilleur
choix car il offre un bon ratio de compression avec une vitesse
suffisante pour ne pas bloquer d'autres processus. `bzip2` et `xz`
sont intéressants pour des archives de distribution qui seront
téléchargées de nombreuses fois.

### Étape 3 — Points critiques du script backup.sh

Les éléments clés du script :

1. `set -euo pipefail` : robustesse essentielle
2. La vérification d'intégrité avec `tar -tzf` avant de considérer
   la sauvegarde comme valide
3. La rotation avec `ls -t ... | tail -n N | xargs rm -f` : trier
   par date de modification (`-t`), prendre les N derniers (`tail`),
   supprimer
4. Les vérifications préliminaires (existence du répertoire source)

### Étape 4 — Déploiement rsync

Le point le plus important est l'exclusion de `.env` et `logs/` :
ces fichiers ne doivent jamais être déployés ou écrasés sur le
serveur. En production, `.env` est géré séparément (secrets manager
ou configuration manuelle initiale).

Le `--delete` de rsync est puissant mais dangereux : toujours faire
un `--dry-run` d'abord.

### Étape 5 — Checksum

Le fichier `.sha256` est une bonne pratique pour distribuer des
artifacts : il permet aux destinataires de vérifier que le fichier
n'a pas été corrompu ou altéré lors du transfert. Sur GitHub, toutes
les releases incluent des checksums pour cette raison.
