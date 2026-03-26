# TP : Configurer un environnement de développement complet

## Introduction

### Contexte du TP

Vous venez d'être recruté dans une startup qui développe une
application de gestion de tâches collaboratives. Le projet existe
déjà : il comprend une API Node.js/Express, un frontend Vue.js,
et une base de données PostgreSQL. Tout tourne localement avec
Docker Compose.

Votre premier jour, votre responsable technique vous confie la
mission suivante : "Mets en place ton environnement de développement
complet. Il faut que tu puisses coder efficacement, que ta
configuration soit propre et sécurisée, et que tu prépares un
script d'initialisation pour les prochains développeurs qui
rejoindront l'équipe."

Vous allez devoir configurer votre shell, gérer les variables
d'environnement du projet, créer des raccourcis de travail adaptés
à ce projet, et produire un script de setup réutilisable.

### Objectifs du TP

- Mettre en place une configuration shell complète et persistante
- Gérer les fichiers `.env` de façon sécurisée pour un projet multi-services
- Créer des alias et fonctions adaptés au workflow du projet
- Écrire un script de setup de l'environnement de développement
- Appliquer les bonnes pratiques de sécurité autour des secrets

### Durée estimée

2 à 3 heures

### Prérequis techniques

- Bash fonctionnel (Linux ou WSL2)
- Git installé
- Docker et Docker Compose installés (optionnel pour les étapes avancées)
- Accès en écriture à votre répertoire home

---

## Étape 1 : Initialiser la structure du projet

### 1.1 Créer l'arborescence du projet

Commencez par créer la structure du projet qui simule le dépôt
de la startup :

```bash
# Créer le répertoire racine du projet
mkdir ~/todoapp && cd ~/todoapp

# Créer la structure multi-services
mkdir -p api/{src,config,scripts}
mkdir -p frontend/{src,public}
mkdir -p infra/{docker,nginx}
mkdir -p scripts

# Initialiser Git
git init
```

### 1.2 Créer les fichiers de base

Créez les fichiers de configuration minimaux pour simuler un
vrai projet :

```bash
# Fichier Docker Compose factice
cat > docker-compose.yml << 'EOF'
services:
  api:
    build: ./api
    ports:
      - "${API_PORT:-3000}:3000"
    environment:
      - NODE_ENV=${NODE_ENV}
      - DATABASE_URL=${DATABASE_URL}
      - JWT_SECRET=${JWT_SECRET}
    env_file:
      - .env

  frontend:
    build: ./frontend
    ports:
      - "${FRONTEND_PORT:-5173}:5173"
    environment:
      - VITE_API_URL=${VITE_API_URL}
    env_file:
      - .env.frontend

  postgres:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=${DB_NAME}
      - POSTGRES_USER=${DB_USER}
      - POSTGRES_PASSWORD=${DB_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
EOF

# Script de santé factice pour l'API
cat > api/scripts/healthcheck.sh << 'EOF'
#!/bin/bash
curl -sf http://localhost:${PORT:-3000}/health || exit 1
EOF
chmod +x api/scripts/healthcheck.sh
```

---

## Étape 2 : Configurer les fichiers .env

### 2.1 Créer les fichiers .env.example

Créez les templates de configuration (ces fichiers seront commités) :

```bash
# Template principal pour le backend
cat > .env.example << 'EOF'
# =====================================================
# Configuration du backend TodoApp
# Copier en .env et remplir avec vos valeurs locales
# =====================================================

# Environnement d'exécution
NODE_ENV=development

# Ports des services
API_PORT=3000
FRONTEND_PORT=5173

# Base de données PostgreSQL
DB_NAME=todoapp_dev
DB_USER=todoapp
DB_PASSWORD=
DATABASE_URL=postgresql://${DB_USER}:${DB_PASSWORD}@localhost:5432/${DB_NAME}

# Authentification JWT (générer avec : openssl rand -base64 32)
JWT_SECRET=
JWT_EXPIRY=7d

# CORS
CORS_ORIGIN=http://localhost:5173

# Logs
LOG_LEVEL=debug
EOF

# Template pour le frontend
cat > .env.frontend.example << 'EOF'
# Configuration du frontend Vue.js
VITE_API_URL=http://localhost:3000
VITE_APP_TITLE=TodoApp
VITE_ENABLE_DEVTOOLS=true
EOF
```

### 2.2 Créer vos fichiers .env locaux

Créez les fichiers avec vos vraies valeurs de développement :

```bash
# Backend
cat > .env << 'EOF'
NODE_ENV=development
API_PORT=3000
FRONTEND_PORT=5173
DB_NAME=todoapp_dev
DB_USER=todoapp
DB_PASSWORD=devpassword123
DATABASE_URL=postgresql://todoapp:devpassword123@localhost:5432/todoapp_dev
JWT_SECRET=dev-jwt-secret-suffisamment-long-pour-development-ok
JWT_EXPIRY=7d
CORS_ORIGIN=http://localhost:5173
LOG_LEVEL=debug
EOF

# Frontend
cat > .env.frontend << 'EOF'
VITE_API_URL=http://localhost:3000
VITE_APP_TITLE=TodoApp (Dev)
VITE_ENABLE_DEVTOOLS=true
EOF
```

### 2.3 Configurer .gitignore

Créez un `.gitignore` complet :

```bash
cat > .gitignore << 'EOF'
# Variables d'environnement (JAMAIS commités)
.env
.env.local
.env.*.local
.env.frontend
.env.backend

# Dépendances
node_modules/
vendor/

# Build
dist/
build/
.next/

# Logs
*.log
logs/

# OS
.DS_Store
Thumbs.db

# Éditeurs
.vscode/
.idea/
*.swp
EOF

# Vérifier que .env est bien ignoré
git status
# .env.example et .env.frontend.example doivent apparaître
# .env et .env.frontend ne doivent PAS apparaître
```

---

## Étape 3 : Personnaliser le shell pour le projet

### 3.1 Créer un fichier de configuration du projet

Créez un fichier `scripts/dev-aliases.sh` qui sera sourcé dans
votre `~/.bashrc` :

```bash
cat > scripts/dev-aliases.sh << 'EOF'
#!/bin/bash
# dev-aliases.sh : alias et fonctions pour le projet TodoApp
# Usage : source ~/todoapp/scripts/dev-aliases.sh

# ── Variables du projet ───────────────────────────────────────
export TODOAPP_ROOT="$HOME/todoapp"

# ── Navigation ────────────────────────────────────────────────
alias todo='cd $TODOAPP_ROOT'
alias todo-api='cd $TODOAPP_ROOT/api'
alias todo-front='cd $TODOAPP_ROOT/frontend'

# ── Docker Compose ────────────────────────────────────────────
alias dc='docker compose'
alias up='cd $TODOAPP_ROOT && docker compose up -d'
alias down='cd $TODOAPP_ROOT && docker compose down'
alias restart='cd $TODOAPP_ROOT && docker compose restart'
alias logs-api='docker compose logs -f api'
alias logs-db='docker compose logs -f postgres'
alias ps-todo='docker compose ps'

# ── Base de données ───────────────────────────────────────────
alias db-connect='docker compose exec postgres psql -U todoapp -d todoapp_dev'

# ── Git (conventions de l'équipe) ────────────────────────────
alias gs='git status'
alias gl='git log --oneline --graph --decorate --all'
alias gp='git push'
alias gpl='git pull --rebase'

# ── Fonctions ─────────────────────────────────────────────────

# Créer une nouvelle branche feature selon la convention
feature() {
    if [ -z "$1" ]; then
        echo "Usage : feature <nom-de-la-fonctionnalité>"
        return 1
    fi
    git checkout -b "feature/$1"
    echo "Branche feature/$1 créée"
}

# Créer une branche de correction de bug
bugfix() {
    if [ -z "$1" ]; then
        echo "Usage : bugfix <description-du-bug>"
        return 1
    fi
    git checkout -b "bugfix/$1"
    echo "Branche bugfix/$1 créée"
}

# Charger les variables d'environnement du projet
load-env() {
    local env_file="${1:-$TODOAPP_ROOT/.env}"
    if [ -f "$env_file" ]; then
        set -a
        source "$env_file"
        set +a
        echo "Variables chargées depuis $env_file"
    else
        echo "Erreur : $env_file introuvable"
        return 1
    fi
}

echo "Alias TodoApp chargés. Tapez 'todo' pour accéder au projet."
EOF
```

### 3.2 Ajouter le chargement automatique dans ~/.bashrc

```bash
# Ajouter à la fin de ~/.bashrc
cat >> ~/.bashrc << 'EOF'

# ── TodoApp (projet startup) ───────────────────────────────────
if [ -f "$HOME/todoapp/scripts/dev-aliases.sh" ]; then
    source "$HOME/todoapp/scripts/dev-aliases.sh"
fi
EOF

# Recharger la configuration
source ~/.bashrc

# Tester les alias
type feature
type load-env
alias | grep todo
```

---

## Étape 4 : Écrire le script de setup

Vous allez maintenant écrire le script que les prochains
développeurs utiliseront pour configurer leur environnement
en une seule commande.

### 4.1 Créer le script setup.sh

```bash
cat > setup.sh << 'SETUP'
#!/bin/bash
# setup.sh : initialisation de l'environnement de développement TodoApp
# Usage : bash setup.sh [--skip-git]

set -euo pipefail

# ── Couleurs pour l'affichage ─────────────────────────────────
RED='\033[0;31m'
GREEN='\033[0;32m'
YELLOW='\033[1;33m'
NC='\033[0m'  # No Color

ok()   { echo -e "${GREEN}[OK]${NC} $1"; }
warn() { echo -e "${YELLOW}[ATTENTION]${NC} $1"; }
err()  { echo -e "${RED}[ERREUR]${NC} $1"; }

# ── En-tête ──────────────────────────────────────────────────
echo ""
echo "==================================================="
echo "  Setup environnement développement — TodoApp"
echo "==================================================="
echo ""

# ── Étape 1 : vérifier les prérequis ─────────────────────────
echo "--- Vérification des prérequis ---"

check_tool() {
    if command -v "$1" &>/dev/null; then
        ok "$1 est installé ($(command -v "$1"))"
    else
        err "$1 n'est pas installé ou absent du PATH"
        return 1
    fi
}

tools_ok=true
for tool in git node npm docker; do
    check_tool "$tool" || tools_ok=false
done

if [ "$tools_ok" = false ]; then
    err "Des outils manquants empêchent la configuration."
    err "Installez-les et relancez ce script."
    exit 1
fi

echo ""

# ── Étape 2 : créer le fichier .env ──────────────────────────
echo "--- Configuration des variables d'environnement ---"

if [ -f ".env" ]; then
    warn ".env existe déjà — il ne sera pas écrasé."
else
    if [ ! -f ".env.example" ]; then
        err ".env.example introuvable. Êtes-vous dans le bon répertoire ?"
        exit 1
    fi

    cp .env.example .env
    ok ".env créé depuis .env.example"
    warn "Pensez à remplir les valeurs manquantes dans .env !"
fi

# ── Étape 3 : vérifier les variables requises ─────────────────
echo ""
echo "--- Vérification des variables d'environnement ---"

REQUIRED=(
    "NODE_ENV"
    "DATABASE_URL"
    "JWT_SECRET"
)

missing_vars=0
for var in "${REQUIRED[@]}"; do
    if [ -z "${!var:-}" ]; then
        warn "Variable non définie : $var"
        missing_vars=$((missing_vars + 1))
    else
        ok "$var est définie"
    fi
done

if [ "$missing_vars" -gt 0 ]; then
    warn "$missing_vars variable(s) à configurer dans .env"
fi

# ── Étape 4 : configurer les alias shell ──────────────────────
echo ""
echo "--- Configuration des alias shell ---"

BASHRC="$HOME/.bashrc"
ALIASES_SOURCE="source $PWD/scripts/dev-aliases.sh"

if grep -q "dev-aliases.sh" "$BASHRC" 2>/dev/null; then
    ok "Alias déjà configurés dans $BASHRC"
else
    echo "" >> "$BASHRC"
    echo "# TodoApp aliases" >> "$BASHRC"
    echo "[ -f \"$PWD/scripts/dev-aliases.sh\" ] && $ALIASES_SOURCE" \
        >> "$BASHRC"
    ok "Alias ajoutés dans $BASHRC"
    warn "Lancez : source ~/.bashrc pour activer les alias"
fi

# ── Résumé final ──────────────────────────────────────────────
echo ""
echo "==================================================="
echo "  Setup terminé !"
echo "==================================================="
echo ""
echo "Prochaines étapes :"
echo "  1. Éditer .env et remplir les valeurs manquantes"
echo "  2. Relancer : source ~/.bashrc"
echo "  3. Démarrer les services : docker compose up -d"
echo ""
SETUP

chmod +x setup.sh
ok "setup.sh créé et rendu exécutable"
```

### 4.2 Tester le script

```bash
# Tester le script (depuis le répertoire du projet)
cd ~/todoapp

# Charger d'abord le .env pour que les variables soient disponibles
set -a && source .env && set +a

# Lancer le script
bash setup.sh

# Observer la sortie et vérifier chaque étape
```

---

## Correction du TP {collapsible="true"}

### Vérifications et points d'attention

**Étape 1 — Structure du projet**

```bash
# Vérifier l'arborescence créée
tree ~/todoapp -L 3
# Résultat attendu :
# todoapp/
# ├── api/
# │   ├── config/
# │   ├── scripts/
# │   │   └── healthcheck.sh
# │   └── src/
# ├── docker-compose.yml
# ├── frontend/
# │   ├── public/
# │   └── src/
# ├── infra/
# ├── scripts/
# │   └── dev-aliases.sh
# ├── setup.sh
# ├── .env
# ├── .env.example
# ├── .env.frontend
# ├── .env.frontend.example
# └── .gitignore
```

**Étape 2 — Sécurité des .env**

```bash
# Vérification critique : .env ne doit pas être suivi par Git
cd ~/todoapp
git status

# La commande doit lister dans "Untracked files" :
# .env.example
# .env.frontend.example
# .gitignore
# docker-compose.yml
# setup.sh
# scripts/
# api/
# frontend/
# infra/

# Elle ne doit PAS lister :
# .env          ← doit être absent (dans .gitignore)
# .env.frontend ← doit être absent (dans .gitignore)

# Vérification via git check-ignore
git check-ignore -v .env
# Résultat attendu :
# .gitignore:4:.env    .env
```

**Étape 3 — Alias fonctionnels**

```bash
# Recharger la configuration
source ~/.bashrc

# Vérifier que les alias existent
alias | grep -E "^alias (todo|up|down|dc|gs)="

# Vérifier les fonctions
type feature
type bugfix
type load-env

# Tester la navigation
todo          # doit vous amener dans ~/todoapp
todo-api      # doit vous amener dans ~/todoapp/api
cd ~/         # retour à la racine
todo          # retour au projet
```

**Étape 4 — Script de setup**

Points importants dans le script :

```bash
# En-tête robuste
set -euo pipefail
# -e : arrêt à la première erreur
# -u : erreur sur variable non définie
# -o pipefail : propager les erreurs dans les pipes

# Test d'existence d'un outil
command -v "$1" &>/dev/null
# Plus portable que "which" dans les scripts

# Indirection pour tester des variables par nom
${!var:-}
# Lit la variable dont le nom est dans $var
# Sans erreur si non définie (grâce au :-)

# Ajouter dans .bashrc sans doublons
if grep -q "dev-aliases.sh" "$BASHRC" 2>/dev/null; then
    # Déjà présent : ne rien faire
    ...
```

**Vérification finale du setup**

```bash
# Simuler l'arrivée d'un nouveau développeur
cd ~/todoapp
rm .env    # Supprimer le .env existant pour tester le setup

# Charger les variables depuis le .env vide créé par setup
set -a && source .env && set +a

# Lancer le setup
bash setup.sh

# Observer :
# - Les prérequis vérifiés
# - .env créé depuis .env.example
# - Alerte sur les variables manquantes
# - Alias configurés dans ~/.bashrc

# Recréer le .env avec les vraies valeurs
cat > .env << 'EOF'
NODE_ENV=development
API_PORT=3000
DATABASE_URL=postgresql://todoapp:devpassword123@localhost:5432/todoapp_dev
JWT_SECRET=dev-jwt-secret-suffisamment-long-pour-development-ok
CORS_ORIGIN=http://localhost:5173
EOF

# Recharger et relancer
set -a && source .env && set +a
bash setup.sh
# Cette fois, toutes les variables requises doivent être validées
```
