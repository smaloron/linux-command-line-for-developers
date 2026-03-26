# TP : Préparer l'environnement d'une application en production

## Introduction

### Contexte du TP

Vous venez d'intégrer une entreprise de e-commerce comme développeur
back-end. Votre premier jour, votre tech lead vous confie une mission
critique : préparer l'environnement de déploiement d'une nouvelle
version de l'application sur le serveur de staging.

L'application est un service de gestion de commandes en Python/Flask.
Elle n'a encore jamais été déployée sur ce serveur, et vous devez tout
mettre en place à partir d'un dépôt Git récupéré localement. La mission
inclut la création de la structure de répertoires, la configuration des
fichiers, le nettoyage des artefacts de l'ancienne version (qui traîne
encore sur le serveur), la mise en place de liens symboliques pour le
système de versioning du déploiement, et la vérification des permissions.

Votre tech lead vous a laissé un mémo avec les spécifications. Vous
travaillez en local (simulé dans `/tmp/staging/`) pour valider vos
commandes avant de les appliquer sur le vrai serveur.

### Objectifs du TP

- Créer des structures de répertoires complexes en une seule commande
- Organiser et déplacer des fichiers de configuration selon les
  conventions de l'équipe
- Mettre en place un système de déploiement versionné avec des liens
  symboliques
- Nettoyer un environnement existant en ciblant précisément les fichiers
  à supprimer
- Corriger les permissions de fichiers avec `find` et le globbing

### Durée estimée

90 minutes

### Prérequis techniques

- Shell bash (version 4+)
- Commandes : `mkdir`, `touch`, `cp`, `mv`, `rm`, `ln`, `find`, `chmod`
- Connaissances de base du globbing
- Commandes de navigation Linux (module 2)

---

## Étape 1 : Mise en place de l'environnement de simulation

### 1.1 Créer la simulation du serveur existant

Commencez par créer un environnement qui simule l'état actuel du
serveur — c'est-à-dire un environnement sale, avec des artefacts de
l'ancienne version.

```bash
# Créer la racine de simulation
mkdir -p /tmp/staging
cd /tmp/staging
```

Créez la structure suivante qui simule l'état actuel du serveur :

```
/tmp/staging/
├── releases/
│   └── v1.0.0/
│       ├── app/
│       │   ├── main.py
│       │   ├── routes.py
│       │   ├── models.py
│       │   └── __pycache__/
│       │       ├── main.cpython-311.pyc
│       │       └── routes.cpython-311.pyc
│       ├── config/
│       │   ├── settings.py
│       │   └── settings.py.bak
│       ├── logs/
│       │   ├── app-2024-01-10.log
│       │   ├── app-2024-01-15.log
│       │   └── error-2024-01-15.log
│       └── requirements.txt
├── shared/
│   └── uploads/
└── current -> releases/v1.0.0  (lien symbolique)
```

```bash
# Créer la structure de l'ancienne version
mkdir -p /tmp/staging/releases/v1.0.0/{app/__pycache__,config,logs}
mkdir -p /tmp/staging/shared/uploads

# Créer les fichiers de l'ancienne version
touch /tmp/staging/releases/v1.0.0/app/main.py
touch /tmp/staging/releases/v1.0.0/app/routes.py
touch /tmp/staging/releases/v1.0.0/app/models.py
touch /tmp/staging/releases/v1.0.0/app/__pycache__/main.cpython-311.pyc
touch /tmp/staging/releases/v1.0.0/app/__pycache__/routes.cpython-311.pyc
touch /tmp/staging/releases/v1.0.0/config/settings.py
touch /tmp/staging/releases/v1.0.0/config/settings.py.bak
touch /tmp/staging/releases/v1.0.0/logs/app-2024-01-10.log
touch /tmp/staging/releases/v1.0.0/logs/app-2024-01-15.log
touch /tmp/staging/releases/v1.0.0/logs/error-2024-01-15.log
touch /tmp/staging/releases/v1.0.0/requirements.txt

# Créer le lien symbolique "current" (ancienne version)
cd /tmp/staging
ln -s releases/v1.0.0 current

# Vérifier l'état initial
echo "=== État initial du serveur ==="
ls -la /tmp/staging/
tree /tmp/staging/ 2>/dev/null || find /tmp/staging -print | head -40
```

### 1.2 Simuler le code source récupéré

Créez maintenant le répertoire qui simule le code source de la nouvelle
version (`v2.0.0`) que vous avez récupéré depuis le dépôt Git :

```bash
mkdir -p /tmp/source-v2.0.0/{app/{routes,services,models},\
tests/{unit,integration},config,scripts}

# Fichiers source Python
touch /tmp/source-v2.0.0/app/__init__.py
touch /tmp/source-v2.0.0/app/main.py
touch /tmp/source-v2.0.0/app/routes/__init__.py
touch /tmp/source-v2.0.0/app/routes/orders.py
touch /tmp/source-v2.0.0/app/routes/products.py
touch /tmp/source-v2.0.0/app/services/__init__.py
touch /tmp/source-v2.0.0/app/services/order_service.py
touch /tmp/source-v2.0.0/app/models/__init__.py
touch /tmp/source-v2.0.0/app/models/order.py
touch /tmp/source-v2.0.0/app/models/product.py

# Fichiers de test
touch /tmp/source-v2.0.0/tests/unit/test_order_service.py
touch /tmp/source-v2.0.0/tests/unit/test_models.py
touch /tmp/source-v2.0.0/tests/integration/test_orders_api.py

# Fichiers de configuration et scripts
touch /tmp/source-v2.0.0/config/settings.py
touch /tmp/source-v2.0.0/config/settings.example.py
touch /tmp/source-v2.0.0/scripts/deploy.sh
touch /tmp/source-v2.0.0/scripts/db_migrate.sh
touch /tmp/source-v2.0.0/requirements.txt
touch /tmp/source-v2.0.0/Dockerfile
touch /tmp/source-v2.0.0/README.md

echo "=== Code source v2.0.0 prêt ==="
tree /tmp/source-v2.0.0/ 2>/dev/null || \
    find /tmp/source-v2.0.0 -print
```

---

## Étape 2 : Nettoyage de l'ancienne version

### 2.1 Supprimer les artefacts Python

L'ancienne version a laissé des fichiers compilés Python (`.pyc`) et des
répertoires `__pycache__` qui ne doivent pas être conservés.

Utilisez `find` pour localiser et supprimer ces fichiers :

```bash
cd /tmp/staging

# Lister d'abord (vérification)
echo "=== Fichiers à supprimer ==="
find releases/v1.0.0 -name "*.pyc" -type f
find releases/v1.0.0 -name "__pycache__" -type d

# Supprimer les .pyc
find releases/v1.0.0 -name "*.pyc" -delete

# Supprimer les répertoires __pycache__
find releases/v1.0.0 -name "__pycache__" -type d -exec rm -rf {} + \
    2>/dev/null || true

# Vérifier
echo "Après nettoyage :"
find releases/v1.0.0 -name "*.pyc" -o -name "__pycache__" | wc -l
echo "fichiers/répertoires Python compilés restants"
```

### 2.2 Archiver et supprimer les fichiers de sauvegarde

Les fichiers `.bak` et les sauvegardes temporaires doivent être archivés
avant suppression.

```bash
# Créer un répertoire d'archives
mkdir -p /tmp/archives

# Copier les .bak dans l'archive avant suppression
find releases/v1.0.0 -name "*.bak" -exec cp -v {} /tmp/archives/ \;

# Supprimer les .bak
find releases/v1.0.0 -name "*.bak" -delete

# Vérifier l'archive
echo "Fichiers archivés :"
ls /tmp/archives/
```

### 2.3 Déplacer les anciens logs

Les logs de l'ancienne version doivent être déplacés dans un répertoire
d'archives centralisé (hors de la release), organisés par mois.

```bash
mkdir -p /tmp/staging/shared/logs-archive/2024-01

# Déplacer les logs de janvier 2024
find releases/v1.0.0/logs -name "*-2024-01-*.log" \
    -exec mv -v {} shared/logs-archive/2024-01/ \;

# Déplacer les logs sans date dans une catégorie "old"
mkdir -p shared/logs-archive/old
find releases/v1.0.0/logs -name "*.log" \
    -exec mv -v {} shared/logs-archive/old/ \;

# Vérifier
echo "=== Logs archivés ==="
ls shared/logs-archive/2024-01/
ls shared/logs-archive/old/
```

---

## Étape 3 : Déploiement de la nouvelle version

### 3.1 Créer la structure de la release v2.0.0

La convention de l'équipe suit un pattern "releases versionnées" : chaque
déploiement crée un nouveau répertoire dans `releases/`, et le lien
`current` est mis à jour pour pointer vers la nouvelle version.

```bash
cd /tmp/staging

# Créer le répertoire de la nouvelle release
mkdir -p releases/v2.0.0/{app,config,logs,scripts}

# Copier le code source vers la release
cp -a /tmp/source-v2.0.0/app/. releases/v2.0.0/app/
cp /tmp/source-v2.0.0/requirements.txt releases/v2.0.0/
cp /tmp/source-v2.0.0/scripts/deploy.sh releases/v2.0.0/scripts/
cp /tmp/source-v2.0.0/scripts/db_migrate.sh releases/v2.0.0/scripts/

# Ne PAS copier les tests dans la release de production
# Ne PAS copier la config (elle vient des variables d'environnement)

echo "=== Contenu de la release v2.0.0 ==="
find releases/v2.0.0 -type f | sort
```

### 3.2 Configurer le fichier de settings

La configuration contient des secrets et varie par environnement. L'équipe
utilise un fichier `settings.example.py` comme template.

```bash
# Copier le template de configuration
cp /tmp/source-v2.0.0/config/settings.example.py \
   releases/v2.0.0/config/settings.py

# Ajouter du contenu simulant une vraie config
cat > releases/v2.0.0/config/settings.py << 'EOF'
# Configuration de staging - NE PAS COMMITER
DEBUG = False
DATABASE_URL = "postgresql://user:pass@localhost/staging_db"
SECRET_KEY = "staging-secret-key-change-in-production"
LOG_LEVEL = "INFO"
UPLOADS_DIR = "/tmp/staging/shared/uploads"
EOF

# Créer le fichier .env pour les variables d'environnement
cat > releases/v2.0.0/.env << 'EOF'
FLASK_ENV=staging
FLASK_APP=app.main
DATABASE_URL=postgresql://user:pass@localhost/staging_db
EOF

echo "Configuration créée."
```

### 3.3 Mettre à jour le lien symbolique

C'est l'opération clé du déploiement : basculer `current` de l'ancienne
vers la nouvelle version en une commande atomique.

```bash
cd /tmp/staging

# Vérifier l'état actuel du lien
echo "Lien current avant :"
ls -la current

# Mettre à jour le lien symbolique (ln -sf force le remplacement)
ln -sf releases/v2.0.0 current

# Vérifier la mise à jour
echo "Lien current après :"
ls -la current

# Le lien "current" pointe maintenant vers v2.0.0
# En cas de problème, le rollback est immédiat :
# ln -sf releases/v1.0.0 current

echo "Déploiement de v2.0.0 effectué."
echo "Pour rollback : ln -sf releases/v1.0.0 current"
```

---

## Étape 4 : Correction des permissions

### 4.1 Appliquer les permissions standard

Les fichiers copiés depuis Git peuvent avoir des permissions incorrectes.
Votre convention d'équipe :

- Répertoires : `755`
- Fichiers Python : `644`
- Scripts shell : `755`
- Fichier `.env` et configs sensibles : `600`

```bash
cd /tmp/staging/releases/v2.0.0

# Répertoires
find . -type d -exec chmod 755 {} \;

# Fichiers Python
find . -type f -name "*.py" -exec chmod 644 {} \;

# Scripts shell
find . -type f -name "*.sh" -exec chmod 755 {} \;

# Fichier .env (permissions restrictives)
chmod 600 .env

# Fichier de config sensible
chmod 600 config/settings.py

# Vérification
echo "=== Vérification des permissions ==="
echo "Répertoires :"
find . -type d -exec ls -ld {} \; | head -5

echo "Fichiers Python :"
find . -name "*.py" -exec ls -l {} \; | head -5

echo "Scripts :"
find . -name "*.sh" -exec ls -l {} \;

echo "Fichiers sensibles :"
ls -la .env config/settings.py
```

### 4.2 Créer des liens symboliques vers le stockage partagé

Le répertoire `uploads` est partagé entre les versions (les fichiers
uploadés par les utilisateurs ne doivent pas être dans la release).

```bash
cd /tmp/staging/releases/v2.0.0

# Créer un lien vers le répertoire uploads partagé
ln -s /tmp/staging/shared/uploads uploads

# Vérifier
ls -la | grep uploads
```

---

## Étape 5 : Vérification et rapport final

### 5.1 Vérification de la structure complète

Effectuez une vérification complète pour vous assurer que tout est
en ordre avant de valider le déploiement.

```bash
cd /tmp/staging

echo "==========================================="
echo " RAPPORT DE DÉPLOIEMENT v2.0.0 - STAGING  "
echo "==========================================="

echo ""
echo "--- Structure des releases ---"
ls -la releases/

echo ""
echo "--- Lien current ---"
ls -la current
ls -la current/     # Contenu de la release active

echo ""
echo "--- Fichiers Python sans permission d'exécution ---"
find current/app -name "*.py" -perm /111
# Ne doit retourner aucun résultat

echo ""
echo "--- Scripts exécutables ---"
find current/scripts -name "*.sh" -perm /111

echo ""
echo "--- Fichiers .pyc restants ---"
find current -name "*.pyc" | wc -l
echo "fichiers .pyc (doit être 0)"

echo ""
echo "--- Permissions des fichiers sensibles ---"
ls -la current/.env current/config/settings.py

echo ""
echo "--- Espace utilisé par chaque release ---"
du -sh releases/*/

echo ""
echo "==========================================="
echo " Déploiement validé"
echo " Rollback disponible : ln -sf releases/v1.0.0 current"
echo "==========================================="
```

### 5.2 Script de nettoyage des vieilles releases

En production, on garde généralement les 3 dernières releases pour
pouvoir effectuer un rollback. Utilisez le globbing et `find` pour
écrire un script qui liste les releases à supprimer.

```bash
cd /tmp/staging

# Lister toutes les releases triées par date
echo "=== Releases disponibles ==="
ls -lt releases/

# Compter les releases
release_count=$(ls releases/ | wc -l)
echo "Nombre de releases : $release_count"

# Afficher les releases à conserver (les 3 plus récentes)
echo ""
echo "=== Releases à conserver ==="
ls -t releases/ | head -3

# Afficher les releases à supprimer (au-delà des 3 dernières)
echo ""
echo "=== Releases à supprimer (si plus de 3) ==="
ls -t releases/ | tail -n +4

echo ""
echo "NOTE : Dans notre cas il y a seulement 2 releases."
echo "Aucune suppression nécessaire."
```

---

## Correction du TP {collapsible="true"}

### Vue d'ensemble de la solution

Ce TP illustre les patterns de déploiement professionnels utilisés
par des outils comme Capistrano, Deployer ou des scripts maison. Le
principe du lien symbolique `current` est au coeur des déploiements
sans interruption de service (zero-downtime deployments).

### Points clés à retenir

**Structure versionnée** : chaque release dans son propre répertoire
horodaté ou versionné. Le lien `current` bascule atomiquement.

```bash
# Pattern de déploiement standard
mkdir -p releases/v2.0.0
# ... copie du code ...
ln -sf releases/v2.0.0 current   # atomique, instantané
```

**Rollback immédiat** :

```bash
ln -sf releases/v1.0.0 current
```

**Permissions en une passe** :

```bash
# Pattern recommandé pour les permissions
find . -type d -exec chmod 755 {} \;
find . -type f -exec chmod 644 {} \;
find . -name "*.sh" -exec chmod 755 {} \;
find . -name ".env" -exec chmod 600 {} \;
```

**Nettoyage des artefacts** :

```bash
# Supprimer les .pyc et __pycache__ en une commande
find . -name "*.pyc" -delete
find . -name "__pycache__" -type d -exec rm -rf {} + 2>/dev/null

# Equivalent avec globbing + shopt
shopt -s globstar
rm -rf **/__pycache__/ **/*.pyc
```

**Gestion des logs** :

```bash
# Pattern de rotation des logs par mois
for month in 01 02 03; do
    mkdir -p "shared/logs-archive/2024-$month"
    find releases/v1.0.0/logs -name "*-2024-$month-*.log" \
        -exec mv {} "shared/logs-archive/2024-$month/" \;
done
```

### Script de déploiement complet

Voici comment ce TP se traduit en un script de déploiement réutilisable :

```bash
#!/bin/bash
# deploy.sh - Script de déploiement v2.0.0
set -euo pipefail

# Configuration
STAGING_DIR="/tmp/staging"
SOURCE_DIR="/tmp/source-v2.0.0"
VERSION="v2.0.0"
RELEASE_DIR="$STAGING_DIR/releases/$VERSION"
KEEP_RELEASES=3

echo "Déploiement $VERSION sur staging..."

# 1. Créer la structure de la release
mkdir -p "$RELEASE_DIR"/{app,config,logs,scripts}

# 2. Copier le code source
cp -a "$SOURCE_DIR/app/." "$RELEASE_DIR/app/"
cp "$SOURCE_DIR/requirements.txt" "$RELEASE_DIR/"
cp "$SOURCE_DIR/scripts/"*.sh "$RELEASE_DIR/scripts/"

# 3. Configurer les permissions
find "$RELEASE_DIR" -type d -exec chmod 755 {} \;
find "$RELEASE_DIR" -name "*.py" -exec chmod 644 {} \;
find "$RELEASE_DIR" -name "*.sh" -exec chmod 755 {} \;

# 4. Lien vers le stockage partagé
ln -sf "$STAGING_DIR/shared/uploads" "$RELEASE_DIR/uploads"

# 5. Basculer le lien current (déploiement effectif)
ln -sf "$RELEASE_DIR" "$STAGING_DIR/current"

echo "Déploiement $VERSION réussi."
echo "Rollback : ln -sf $STAGING_DIR/releases/v1.0.0 $STAGING_DIR/current"

# 6. Nettoyer les vieilles releases
cd "$STAGING_DIR/releases"
ls -t | tail -n "+$((KEEP_RELEASES + 1))" | while read -r old_release; do
    echo "Suppression de l'ancienne release : $old_release"
    rm -rf "$old_release"
done
```
