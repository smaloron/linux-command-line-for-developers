# Partie 3 — Fichiers .env et gestion des secrets

## Introduction

En 2022, un stagiaire d'une grande entreprise technologique a poussé
un code sur GitHub en oubliant de retirer ses clés AWS. En 6 minutes,
des bots automatiques ont scanné le dépôt public, détecté les clés
et commencé à provisionner des centaines de machines virtuelles pour
miner de la cryptomonnaie. La facture AWS a dépassé 50 000 dollars
avant que l'alerte ne soit donnée. Ce type d'incident se produit
quotidiennement.

Ce scénario illustre parfaitement pourquoi la gestion des secrets
est une compétence critique pour tout développeur. Les mots de passe,
clés API, tokens d'authentification et autres informations sensibles
ne doivent jamais se retrouver dans le code source. La solution
éprouvée dans l'industrie : les fichiers `.env`.

Dans cette partie, vous allez apprendre à utiliser les fichiers
`.env` pour séparer la configuration du code, à les charger
correctement dans votre shell et vos applications, et surtout à
éviter les pièges de sécurité qui ont coûté cher à beaucoup de
développeurs avant vous.

---

### Comprendre les fichiers .env

Un fichier `.env` (prononcé "dot env") est un fichier texte simple
dont le nom commence par un point — ce qui le rend caché sous Linux.
Il contient des paires clé-valeur, une par ligne, représentant la
configuration d'une application.

L'idée fondamentale vient du manifeste "Twelve-Factor App" :
**la configuration qui change entre les environnements
(développement, recette, production) doit être séparée du code**.
Si vous devez modifier votre code pour passer de la base de données
de développement à celle de production, c'est une mauvaise pratique.

#### Format d'un fichier .env

```bash
# Ceci est un commentaire (les lignes commençant par # sont ignorées)
# Format : CLE=valeur (pas d'espaces autour du =)

# Configuration de l'application
NODE_ENV=development
PORT=3000
APP_NAME=MonAPI

# Base de données
DATABASE_URL=postgresql://localhost:5432/dev_database
DATABASE_POOL_SIZE=5

# Authentification
JWT_SECRET=une-cle-tres-longue-et-complexe-pour-le-developpement
JWT_EXPIRY=7d

# Services externes
STRIPE_API_KEY=sk_test_abcdefghijklmnop
SENDGRID_API_KEY=SG.xxxxxxxxxxxxx
REDIS_URL=redis://localhost:6379

# Fonctionnalités
ENABLE_CACHE=true
LOG_LEVEL=debug
MAX_FILE_SIZE=10mb
```

Règles de syntaxe à respecter :

```bash
# CORRECT : pas d'espaces autour du =
PORT=3000
DATABASE_URL=postgresql://localhost/db

# INCORRECT : espaces autour du = (erreur de parsing)
# PORT = 3000
# DATABASE_URL = postgresql://localhost/db

# Les valeurs avec espaces ou caractères spéciaux : utiliser des guillemets
APP_DESCRIPTION="Mon API de gestion des tâches"
SECRET_KEY="ma clé avec des espaces"

# Les valeurs sans caractères spéciaux : guillemets optionnels
PORT=3000
NODE_ENV=development
```

#### Charger un fichier .env dans le shell

Par défaut, un fichier `.env` n'est pas chargé automatiquement.
Il faut le lire explicitement :

```bash
# Méthode 1 : exporter les variables avec xargs (la plus courante)
export $(cat .env | xargs)

# Méthode 1 bis : ignorer les lignes de commentaires
export $(grep -v '^#' .env | xargs)

# Méthode 2 : source le fichier (avec précaution)
# Fonctionne si le fichier est syntaxiquement compatible bash
set -a   # toutes les variables définies seront exportées
source .env
set +a   # revenir au comportement normal

# Méthode 3 : utiliser un outil dédié
# (voir section sur direnv plus bas)
```

<warning>
La méthode `export $(cat .env | xargs)` échoue si les valeurs
contiennent des espaces ou des caractères spéciaux. Dans ce cas,
utilisez `set -a && source .env && set +a` qui gère correctement
ces cas.
</warning>

#### Vérifier le chargement

```bash
# Après le chargement, vérifier que les variables sont disponibles
echo $DATABASE_URL
echo $JWT_SECRET

# Voir toutes les variables chargées
env | sort | head -30

# Vérifier une variable spécifique
printenv PORT
```

#### Exemple pratique {id="exemple-pratique-5"}

Voici un scénario complet : initialiser et utiliser un projet
Node.js avec un fichier `.env`.

```bash
# Créer la structure du projet
mkdir mon-api && cd mon-api
npm init -y

# Créer le fichier .env
cat > .env << 'EOF'
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/mon_api_dev
JWT_SECRET=dev-secret-key-not-for-production
LOG_LEVEL=debug
EOF

# TRÈS IMPORTANT : créer .gitignore immédiatement
cat > .gitignore << 'EOF'
node_modules/
.env
.env.local
.env.*.local
EOF

# Créer un template pour que l'équipe sache quelles
# variables sont nécessaires (sans les valeurs sensibles)
cat > .env.example << 'EOF'
# Configuration de l'application
NODE_ENV=development
PORT=3000

# Base de données (remplacer par vos valeurs)
DATABASE_URL=postgresql://localhost:5432/nom_de_la_base

# Sécurité (générer une clé forte)
JWT_SECRET=

# Logs
LOG_LEVEL=debug
EOF

# Vérifier que .env est bien ignoré par Git
git init
git status
# .env ne doit PAS apparaître dans les fichiers non suivis
# .env.example DOIT apparaître (c'est lui qu'on commit)
```

Dans l'application Node.js, la bibliothèque `dotenv` lit
automatiquement le fichier `.env` :

```javascript
// En haut de app.js ou server.js
require('dotenv').config();

// Les variables sont maintenant disponibles via process.env
const port = process.env.PORT || 3000;
const dbUrl = process.env.DATABASE_URL;
const jwtSecret = process.env.JWT_SECRET;

if (!jwtSecret) {
    console.error('Erreur : JWT_SECRET non défini');
    process.exit(1);
}
```

#### Exercice 5

Vous développez une application qui se connecte à une API météo.
Créez un répertoire `meteo-app`, initialisez un projet Git, et
mettez en place la gestion de configuration avec `.env` :

1. Créez le fichier `.env` avec les variables : `API_KEY`,
   `API_URL` (valeur : `https://api.openweathermap.org/data/2.5`),
   `DEFAULT_CITY`, `UNITS` (valeur : `metric`)
2. Créez le fichier `.gitignore` qui exclut `.env`
3. Créez le fichier `.env.example` avec les mêmes clés mais des
   valeurs vides ou des commentaires explicatifs
4. Chargez les variables dans votre shell et vérifiez avec `echo`
5. Vérifiez que `git status` ne propose pas de suivre `.env`

##### Correction exercice 5 {collapsible="true"}

```bash
# Étape 1-3 : structure du projet
mkdir meteo-app && cd meteo-app
git init

# Fichier .env avec les vraies valeurs (JAMAIS commité)
cat > .env << 'EOF'
API_KEY=ma-cle-api-openweathermap-secrete
API_URL=https://api.openweathermap.org/data/2.5
DEFAULT_CITY=Paris
UNITS=metric
EOF

# .gitignore
cat > .gitignore << 'EOF'
.env
.env.local
node_modules/
EOF

# .env.example (commité dans le dépôt)
cat > .env.example << 'EOF'
# Clé API OpenWeatherMap
# Obtenir une clé gratuite sur https://openweathermap.org/api
API_KEY=

# URL de base de l'API (ne pas modifier)
API_URL=https://api.openweathermap.org/data/2.5

# Ville affichée par défaut
DEFAULT_CITY=Paris

# Unités de mesure : metric (Celsius), imperial (Fahrenheit), standard (Kelvin)
UNITS=metric
EOF

# Étape 4 : charger les variables
set -a
source .env
set +a

# Vérification
echo "Clé API : $API_KEY"
echo "URL : $API_URL"
echo "Ville : $DEFAULT_CITY"

# Étape 5 : vérifier git status
git status
# Le résultat doit montrer :
# Untracked files: .env.example, .gitignore
# .env ne doit pas apparaître
```

---

### Gérer plusieurs environnements

En développement professionnel, une même application tourne dans
plusieurs environnements : développement local, serveur de recette,
production. Chaque environnement a sa propre configuration.

#### Convention de nommage des fichiers .env

```bash
.env              # Configuration par défaut (développement)
.env.local        # Surcharge locale (non commité)
.env.development  # Spécifique à l'environnement de développement
.env.staging      # Spécifique à la recette
.env.production   # Spécifique à la production
.env.test         # Spécifique aux tests automatisés
.env.example      # Template commité, montrant les clés nécessaires
```

<note>
Aucun fichier `.env` contenant des secrets réels ne doit être
commité. Seul `.env.example` (sans valeurs sensibles) est versionné.
</note>

#### Priorité des fichiers (convention Create React App / Vite)

```
.env.local          → priorité la plus haute (non commité)
.env.<environment>  → spécifique à l'environnement
.env                → valeurs par défaut
```

Exemple pour un projet Vite :

```bash
# .env (valeurs de développement par défaut)
VITE_API_URL=http://localhost:3000
VITE_APP_NAME=MonApp

# .env.production (valeurs de production)
VITE_API_URL=https://api.monapp.com
VITE_APP_NAME=MonApp

# .env.local (valeurs personnelles, non commité)
VITE_API_URL=http://localhost:4000  # Port différent pour ce développeur
```

#### Passer en production : bonnes pratiques

En production, les variables d'environnement ne proviennent jamais
d'un fichier `.env`. Elles sont injectées par le système
d'hébergement :

```bash
# Exemple : définir les variables en production sur un serveur Linux
# Dans /etc/environment (persistant, tous les utilisateurs)
DATABASE_URL="postgresql://prod-server:5432/prod_db"
NODE_ENV="production"

# Dans le service systemd de l'application
# Fichier : /etc/systemd/system/mon-api.service
# [Service]
# Environment="NODE_ENV=production"
# Environment="PORT=3000"
# EnvironmentFile=/etc/mon-api/production.env

# Sur les plateformes cloud (Heroku, Railway, Render, Vercel)
# → Interface web ou CLI pour définir les variables
heroku config:set JWT_SECRET="ma-clé-de-production"
```

#### L'outil direnv : chargement automatique

`direnv` est un outil qui charge automatiquement un fichier `.env`
quand vous entrez dans un répertoire, et le décharge quand vous
en sortez. C'est extrêmement pratique pour jongler entre plusieurs
projets.

```bash
# Installation (Ubuntu/Debian)
sudo apt install direnv

# Activation dans ~/.bashrc
echo 'eval "$(direnv hook bash)"' >> ~/.bashrc
source ~/.bashrc

# Dans chaque projet, autoriser le chargement automatique
cd mon-projet
direnv allow

# Maintenant, chaque fois que vous entrez dans ce répertoire,
# les variables du .env sont chargées automatiquement.
# En sortant du répertoire, elles sont déchargées.
```

#### Exercice 6

Vous travaillez sur deux projets en parallèle : une API backend
(`api-projet`) et un frontend (`front-projet`). Chaque projet
a ses propres variables d'environnement.

1. Créez les deux répertoires avec leurs fichiers `.env` respectifs
   (inventer des valeurs plausibles pour chaque)
2. Montrez comment les variables changent quand on passe d'un
   répertoire à l'autre (sans direnv, en chargeant manuellement)
3. Créez une fonction shell `loadenv` dans `~/.bashrc` qui prend
   un chemin optionnel en argument (par défaut `./.env`) et
   charge le fichier `.env` correspondant de façon sécurisée

##### Correction exercice 6 {collapsible="true"}

```bash
# Étape 1 : créer les deux projets
mkdir api-projet front-projet

# .env du backend
cat > api-projet/.env << 'EOF'
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://localhost:5432/api_db
JWT_SECRET=api-secret-key-dev
LOG_LEVEL=debug
EOF

# .env du frontend
cat > front-projet/.env << 'EOF'
NODE_ENV=development
PORT=5173
VITE_API_URL=http://localhost:3000
VITE_APP_TITLE=MonApplication
EOF

# Étape 2 : charger et vérifier pour chaque projet
cd api-projet
set -a && source .env && set +a
echo "PORT du backend : $PORT"   # 3000
echo "DATABASE_URL : $DATABASE_URL"

cd ../front-projet
# Recharger les variables du frontend
set -a && source .env && set +a
echo "PORT du frontend : $PORT"   # 5173
echo "API URL : $VITE_API_URL"

# Étape 3 : fonction loadenv dans ~/.bashrc
cat >> ~/.bashrc << 'EOF'

# Charger un fichier .env de façon sécurisée
loadenv() {
    local env_file="${1:-./.env}"

    if [ ! -f "$env_file" ]; then
        echo "Erreur : fichier '$env_file' introuvable"
        return 1
    fi

    # Compter les variables chargées
    local count=0

    while IFS= read -r line || [ -n "$line" ]; do
        # Ignorer les lignes vides et les commentaires
        [[ -z "$line" || "$line" =~ ^[[:space:]]*# ]] && continue

        # Exporter la variable
        if [[ "$line" =~ ^[A-Z_][A-Z0-9_]*= ]]; then
            export "$line"
            count=$((count + 1))
        fi
    done < "$env_file"

    echo "$count variables chargées depuis $env_file"
}
EOF

source ~/.bashrc

# Test
loadenv ./api-projet/.env
# Résultat : 5 variables chargées depuis ./api-projet/.env

echo $PORT          # 3000
echo $DATABASE_URL  # postgresql://...
```

---

### Sécurité : les règles absolues

La gestion des secrets est un domaine où les erreurs peuvent avoir
des conséquences immédiates et graves. Voici les règles à respecter
sans exception.

#### Ce qu'il ne faut jamais faire

```bash
# ❌ Jamais : écrire un secret en dur dans le code
const apiKey = "sk-proj-abcdefgh12345";

# ❌ Jamais : commiter un .env avec des secrets réels
git add .env
git commit -m "ajout config"

# ❌ Jamais : afficher des secrets dans les logs
console.log("Connexion avec la clé :", process.env.API_KEY);

# ❌ Jamais : partager des secrets par email ou Slack
# (utiliser un gestionnaire de secrets dédié)
```

#### Ce qu'il faut toujours faire

```bash
# ✅ Toujours : .env dans .gitignore AVANT le premier commit
echo ".env" >> .gitignore
git add .gitignore
git commit -m "init : configuration gitignore"

# ✅ Toujours : .env.example commité (valeurs vides ou exemples)
cat > .env.example << 'EOF'
DATABASE_URL=
JWT_SECRET=
API_KEY=
EOF
git add .env.example
git commit -m "docs : ajout du template .env.example"

# ✅ Toujours : vérifier avant de pusher
git diff --cached   # Voir ce qui va être commité
git status          # Vérifier qu'aucun .env n'est listé

# ✅ Toujours : utiliser des secrets différents par environnement
# (la clé de dev n'est pas la clé de prod)
```

#### Que faire si on a commité un secret par erreur ?

```bash
# URGENT : si le dépôt est public, considérer le secret comme compromis
# Révoquer et régénérer la clé immédiatement (avant tout nettoyage Git)

# Retirer le fichier de Git sans le supprimer du disque
git rm --cached .env

# Ajouter .env au .gitignore
echo ".env" >> .gitignore

# Commiter la correction
git add .gitignore
git commit -m "fix : retrait .env du suivi Git"

# Pour effacer de l'historique Git (plus complexe) :
# → Utiliser git-filter-repo ou BFG Repo-Cleaner
# → Force-pusher sur toutes les branches

# Dans tous les cas : régénérer les clés compromises
```

---

## Exercice final

Vous intégrez un projet d'API REST existant dont voici le dépôt
que vous clonez. Le projet utilise Node.js et PostgreSQL. Votre
mission est de mettre en place une gestion propre de la configuration.

Le projet nécessite ces variables :
- `NODE_ENV` : environnement d'exécution
- `PORT` : port d'écoute (défaut : 3000)
- `DATABASE_URL` : URL complète de connexion PostgreSQL
- `JWT_SECRET` : clé de signature des tokens (minimum 32 caractères)
- `CORS_ORIGIN` : URL du frontend autorisée (`http://localhost:5173`)
- `RATE_LIMIT_MAX` : nombre max de requêtes par minute (défaut : 100)

**Travail demandé :**

1. Créez le fichier `.env.example` documenté (avec commentaires
   expliquant chaque variable)
2. Créez votre fichier `.env` local avec des valeurs de développement
3. Vérifiez que `.env` est bien exclu du dépôt Git
4. Écrivez un script shell `check-env.sh` qui vérifie que toutes
   les variables requises sont définies avant de lancer l'application.
   Le script doit afficher quelles variables sont présentes (sans
   afficher leur valeur) et celles qui manquent, et retourner un
   code d'erreur si au moins une variable est absente.
5. Chargez votre `.env` et lancez le script pour valider

### Correction exercice final {collapsible="true"}

```bash
# ── Étape 1 : .env.example documenté ─────────────────────────
cat > .env.example << 'EOF'
# =============================================================
# Configuration de l'API
# Copier ce fichier en .env et remplir les valeurs
# Ne jamais commiter .env !
# =============================================================

# Environnement d'exécution
# Valeurs possibles : development | test | staging | production
NODE_ENV=development

# Port d'écoute du serveur (3000 par défaut)
PORT=3000

# URL de connexion à la base de données PostgreSQL
# Format : postgresql://utilisateur:mot_de_passe@hôte:port/base
DATABASE_URL=postgresql://postgres:password@localhost:5432/monapi

# Clé secrète pour signer les tokens JWT
# Générer avec : openssl rand -base64 32
JWT_SECRET=

# URL du frontend autorisée par CORS
CORS_ORIGIN=http://localhost:5173

# Nombre maximum de requêtes par minute par IP
RATE_LIMIT_MAX=100
EOF

# ── Étape 2 : .env local avec valeurs de développement ───────
cat > .env << 'EOF'
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://postgres:devpassword@localhost:5432/monapi_dev
JWT_SECRET=cette-cle-jwt-est-suffisamment-longue-pour-le-dev-32c
CORS_ORIGIN=http://localhost:5173
RATE_LIMIT_MAX=100
EOF

# ── Étape 3 : vérifier le .gitignore ─────────────────────────
grep ".env" .gitignore || echo ".env" >> .gitignore
git status
# .env ne doit pas apparaître (seulement .env.example si non commité)

# ── Étape 4 : script de vérification ─────────────────────────
cat > check-env.sh << 'SCRIPT'
#!/bin/bash
# check-env.sh : vérifier que toutes les variables requises sont définies

set -euo pipefail

# Liste des variables requises
REQUIRED_VARS=(
    "NODE_ENV"
    "PORT"
    "DATABASE_URL"
    "JWT_SECRET"
    "CORS_ORIGIN"
    "RATE_LIMIT_MAX"
)

missing=0
present=0

echo "=== Vérification des variables d'environnement ==="
echo ""

for var in "${REQUIRED_VARS[@]}"; do
    if [ -z "${!var:-}" ]; then
        echo "  ABSENT  : $var"
        missing=$((missing + 1))
    else
        echo "  PRESENT : $var (longueur: ${#!var})"
        present=$((present + 1))
    fi
done

echo ""
echo "Résultat : $present présente(s), $missing absente(s)"

if [ "$missing" -gt 0 ]; then
    echo ""
    echo "Erreur : $missing variable(s) requise(s) absente(s)."
    echo "Vérifiez votre fichier .env."
    exit 1
fi

echo "Toutes les variables sont présentes. Démarrage possible."
exit 0
SCRIPT

chmod +x check-env.sh

# ── Étape 5 : charger et tester ───────────────────────────────
set -a && source .env && set +a

./check-env.sh
# Résultat attendu :
# === Vérification des variables d'environnement ===
#   PRESENT : NODE_ENV (longueur: 11)
#   PRESENT : PORT (longueur: 4)
#   PRESENT : DATABASE_URL (longueur: 52)
#   PRESENT : JWT_SECRET (longueur: 52)
#   PRESENT : CORS_ORIGIN (longueur: 22)
#   PRESENT : RATE_LIMIT_MAX (longueur: 3)
# Résultat : 6 présente(s), 0 absente(s)
# Toutes les variables sont présentes. Démarrage possible.
```

**Points importants :**

- `${!var:-}` est une indirection avec valeur par défaut vide :
  lit la variable dont le nom est dans `$var`, sans erreur si absente
- `${#variable}` donne la longueur de la valeur sans l'afficher
  (technique pour confirmer qu'une variable est définie sans exposer
  son contenu dans les logs)
- `chmod +x` rend le script exécutable avant de l'appeler

---

## Conclusion de la partie

Dans cette partie, vous avez maîtrisé l'un des patterns les plus
importants du développement professionnel moderne : la séparation
de la configuration et du code via les fichiers `.env`. Vous savez
créer et charger ces fichiers, gérer plusieurs environnements,
et appliquer les règles de sécurité fondamentales pour ne jamais
exposer de secrets dans votre dépôt Git.

Ces compétences sont directement utilisées dans les pratiques
DevOps, les déploiements sur le cloud, et les pipelines CI/CD.
Tout projet professionnel sérieux applique ces conventions.
