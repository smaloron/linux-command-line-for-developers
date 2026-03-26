# TP : Analyser et transformer des données de production

## Introduction

### Contexte du TP

Vous êtes développeur junior dans une startup qui exploite une
plateforme e-commerce. Votre responsable technique vous confie une
mission d'analyse et de nettoyage de données suite à un incident
de production survenu la nuit précédente.

L'incident a provoqué des erreurs intermittentes sur l'API de
paiement entre 02h15 et 03h42. Vous disposez des fichiers suivants :

- `access.log` : le log d'accès du serveur Nginx (format Apache)
- `app.log` : le log applicatif de l'API (format structuré)
- `users_export.csv` : un export de la base utilisateurs
- `config.json` : la configuration actuelle de l'application

Votre mission se déroule en quatre étapes : analyser les logs pour
comprendre l'incident, extraire des statistiques utiles, identifier
les utilisateurs affectés et préparer un fichier de configuration
pour l'environnement de staging.

### Objectifs du TP

- Utiliser `tail`, `head` et `less` pour explorer des fichiers de
  log volumineux de façon efficace
- Construire des pipelines avec `grep`, `cut`, `sort` et `uniq`
  pour analyser des données réelles
- Utiliser `awk` pour des agrégations et calculs sur fichiers
  tabulaires
- Transformer des fichiers avec `sed` pour adapter des configurations
- Manipuler du JSON avec `jq` pour interagir avec une configuration

### Durée estimée

2h30 à 3h

### Prérequis techniques

- Linux (Ubuntu 20.04+ ou Debian 11+) ou WSL 2
- Commandes disponibles : `bash`, `grep`, `cut`, `sort`, `uniq`,
  `awk`, `sed`, `wc`, `tail`, `head`
- Installer `jq` si absent : `sudo apt install jq`

---

## Étape 1 : Préparation de l'environnement

### 1.1 Créer les fichiers de données du TP

Commencez par créer le répertoire de travail et générer les fichiers
de données simulées.

```bash
# Créer le répertoire de travail
mkdir -p ~/tp-module4 && cd ~/tp-module4
```

Créez le fichier `access.log` avec le contenu suivant :

```bash
cat > access.log << 'EOF'
192.168.1.42 - - [15/Mar/2024:02:00:01] "GET /api/products HTTP/1.1" 200 1452
192.168.1.13 - - [15/Mar/2024:02:05:33] "POST /api/payment HTTP/1.1" 200 342
10.0.0.5 - - [15/Mar/2024:02:10:47] "GET /api/users HTTP/1.1" 200 8921
192.168.1.42 - - [15/Mar/2024:02:15:02] "POST /api/payment HTTP/1.1" 500 0
172.16.0.1 - - [15/Mar/2024:02:15:18] "POST /api/payment HTTP/1.1" 500 0
192.168.1.100 - - [15/Mar/2024:02:16:04] "GET /api/products HTTP/1.1" 200 1452
10.0.0.5 - - [15/Mar/2024:02:20:11] "POST /api/payment HTTP/1.1" 500 0
192.168.1.42 - - [15/Mar/2024:02:25:55] "POST /api/payment HTTP/1.1" 500 0
172.16.0.1 - - [15/Mar/2024:02:30:01] "GET /api/orders HTTP/1.1" 200 2341
192.168.1.13 - - [15/Mar/2024:02:35:22] "POST /api/payment HTTP/1.1" 500 0
10.0.0.8 - - [15/Mar/2024:02:40:07] "GET /api/products HTTP/1.1" 200 1452
192.168.1.42 - - [15/Mar/2024:03:00:14] "POST /api/payment HTTP/1.1" 500 0
172.16.0.1 - - [15/Mar/2024:03:15:33] "POST /api/payment HTTP/1.1" 500 0
192.168.1.13 - - [15/Mar/2024:03:40:01] "POST /api/payment HTTP/1.1" 500 0
192.168.1.42 - - [15/Mar/2024:03:42:58] "POST /api/payment HTTP/1.1" 500 0
10.0.0.5 - - [15/Mar/2024:03:43:30] "POST /api/payment HTTP/1.1" 200 342
192.168.1.100 - - [15/Mar/2024:04:00:12] "GET /api/products HTTP/1.1" 200 1452
172.16.0.1 - - [15/Mar/2024:04:05:44] "POST /api/payment HTTP/1.1" 200 342
EOF
```

Créez le fichier `app.log` :

```bash
cat > app.log << 'EOF'
[2024-03-15 02:00:01] [INFO]  GET /api/products - 200 - 45ms
[2024-03-15 02:05:33] [INFO]  POST /api/payment - user_id=1042 - 200 - 87ms
[2024-03-15 02:10:47] [INFO]  GET /api/users - 200 - 122ms
[2024-03-15 02:15:02] [ERROR] POST /api/payment - user_id=1042 - 500 - PaymentGateway timeout after 5000ms
[2024-03-15 02:15:18] [ERROR] POST /api/payment - user_id=2391 - 500 - PaymentGateway timeout after 5000ms
[2024-03-15 02:16:04] [INFO]  GET /api/products - 200 - 43ms
[2024-03-15 02:20:11] [ERROR] POST /api/payment - user_id=3017 - 500 - PaymentGateway timeout after 5000ms
[2024-03-15 02:25:55] [ERROR] POST /api/payment - user_id=1042 - 500 - PaymentGateway timeout after 5000ms
[2024-03-15 02:30:01] [INFO]  GET /api/orders - 200 - 89ms
[2024-03-15 02:35:22] [ERROR] POST /api/payment - user_id=2391 - 500 - PaymentGateway connection refused
[2024-03-15 02:40:07] [INFO]  GET /api/products - 200 - 41ms
[2024-03-15 03:00:14] [ERROR] POST /api/payment - user_id=1042 - 500 - PaymentGateway connection refused
[2024-03-15 03:15:33] [ERROR] POST /api/payment - user_id=2391 - 500 - PaymentGateway connection refused
[2024-03-15 03:40:01] [ERROR] POST /api/payment - user_id=2391 - 500 - PaymentGateway connection refused
[2024-03-15 03:42:58] [ERROR] POST /api/payment - user_id=1042 - 500 - PaymentGateway connection refused
[2024-03-15 03:43:30] [INFO]  POST /api/payment - user_id=3017 - 200 - 91ms
[2024-03-15 04:00:12] [INFO]  GET /api/products - 200 - 44ms
[2024-03-15 04:05:44] [INFO]  POST /api/payment - user_id=2391 - 200 - 93ms
EOF
```

Créez le fichier `users_export.csv` :

```bash
cat > users_export.csv << 'EOF'
id,nom,email,plan,date_inscription
1042,Alice Martin,alice.martin@example.com,premium,2023-01-15
2391,Bob Dupont,bob.dupont@example.com,standard,2023-06-20
3017,Charlie Legrand,charlie.l@example.com,premium,2023-09-01
4128,Diana Prince,diana.p@example.com,standard,2024-01-10
5890,Eve Moreau,eve.moreau@example.com,premium,2024-02-28
EOF
```

Créez le fichier `config.json` :

```bash
cat > config.json << 'EOF'
{
  "app": {
    "name": "ecommerce-api",
    "version": "1.4.2",
    "env": "production",
    "debug": false
  },
  "server": {
    "host": "api.production.com",
    "port": 8080
  },
  "database": {
    "host": "db.production.com",
    "port": 5432,
    "name": "ecommerce_prod"
  },
  "payment": {
    "gateway_url": "https://pay.production.com",
    "timeout_ms": 5000,
    "retry_max": 3
  }
}
EOF
```

### 1.2 Vérifier les fichiers créés

```bash
# Vérifier que les fichiers existent et leur taille
wc -l access.log app.log users_export.csv

# Vérifier le contenu de config.json
jq '.' config.json
```

---

## Étape 2 : Analyse des logs d'accès

### 2.1 Explorer le fichier de log

Avant de lancer des analyses, prenez le temps d'explorer la
structure du fichier.

Répondez aux questions suivantes à l'aide des commandes appropriées :

1. Combien de lignes contient `access.log` ?
2. Affichez les 5 premières lignes pour comprendre le format
3. Affichez les 5 dernières lignes (période post-incident)

### 2.2 Isoler les erreurs

L'incident a provoqué des erreurs HTTP 500. Extrayez ces
informations :

1. Affichez toutes les lignes correspondant à des réponses 500
2. Comptez le nombre total d'erreurs 500
3. Identifiez les adresses IP qui ont reçu des erreurs 500
   (liste sans doublons, triée)
4. Quelle IP a reçu le plus d'erreurs 500 ? (avec le compte)

### 2.3 Analyse des endpoints

5. Quels endpoints ont été appelés ? (liste sans doublons)
6. Quel endpoint a été le plus appelé, toutes réponses confondues ?
7. Sur l'endpoint `/api/payment`, quel est le ratio
   succès (200) / erreurs (500) ?

---

## Étape 3 : Analyse des logs applicatifs

### 3.1 Identifier les patterns d'erreurs

Le fichier `app.log` contient des messages d'erreur plus détaillés.

1. Affichez toutes les lignes `[ERROR]`
2. Les erreurs mentionnent deux types de problèmes :
   "timeout" et "connection refused". Comptez les occurrences
   de chaque type.
3. Extrayez les identifiants utilisateurs (`user_id=XXXX`)
   présents dans les lignes d'erreur. Obtenez une liste triée
   sans doublons.

### 3.2 Chronologie de l'incident

4. Affichez uniquement les lignes entre 02h15 et 03h42
   (plage horaire de l'incident). Indice : filtrez sur
   les heures avec `grep -E`.
5. À quelle heure exacte la première erreur est-elle apparue ?
   À quelle heure la dernière erreur a-t-elle eu lieu ?

---

## Étape 4 : Croisement avec les données utilisateurs

### 4.1 Identifier les utilisateurs affectés

Vous avez extrait les IDs utilisateurs affectés à l'étape
précédente : `1042`, `2391`, `3017`.

1. Dans `users_export.csv`, affichez uniquement les lignes des
   utilisateurs affectés. Vous pouvez utiliser `grep -E`.
2. Extrayez les emails de ces utilisateurs (pour les prévenir).
   Utilisez un pipeline `grep | cut`.
3. Parmi les utilisateurs affectés, combien sont sur le plan
   `premium` ?

### 4.2 Statistiques sur les utilisateurs

4. Combien d'utilisateurs au total dans le fichier ? (hors en-tête)
5. Combien sont sur le plan `premium` ? Combien sur `standard` ?
6. Affichez les utilisateurs triés par date d'inscription
   (du plus ancien au plus récent).

---

## Étape 5 : Préparation de la configuration staging

### 5.1 Adapter la configuration pour le staging

Votre équipe veut déployer un environnement de staging pour tester
le correctif. Créez un fichier `config.staging.json` à partir de
`config.json` en effectuant les changements suivants avec `sed` :

1. Remplacer `production` par `staging` dans les valeurs
2. Remplacer `api.production.com` par `api.staging.internal`
3. Remplacer `db.production.com` par `db.staging.internal`
4. Remplacer `pay.production.com` par `pay.sandbox.com`

Procédez en deux temps : simulez d'abord (sans `-i`), puis
redirigez vers le fichier de sortie.

### 5.2 Vérifier avec `jq`

Une fois `config.staging.json` créé, utilisez `jq` pour vérifier :

1. Quel est l'environnement (`app.env`) ?
2. Quelle est l'URL du serveur (`server.host`) ?
3. Quelle est l'URL de la gateway de paiement (`payment.gateway_url`) ?
4. Affichez uniquement le bloc `database` du fichier de staging

---

## Correction du TP {collapsible="true"}

### Étape 2 — Analyse des logs d'accès

```bash
# 2.1 — Exploration
# 1. Nombre de lignes
wc -l access.log

# 2. Premières lignes
head -n 5 access.log

# 3. Dernières lignes
tail -n 5 access.log

# 2.2 — Isoler les erreurs
# 1. Lignes avec erreur 500
grep " 500 " access.log

# 2. Nombre d'erreurs 500
grep -c " 500 " access.log

# 3. IPs ayant reçu des 500 (sans doublons)
grep " 500 " access.log | cut -d' ' -f1 | sort -u

# 4. IP avec le plus d'erreurs 500
grep " 500 " access.log | cut -d' ' -f1 | \
    sort | uniq -c | sort -rn | head -1

# 2.3 — Endpoints
# 5. Liste des endpoints appelés
cut -d'"' -f2 access.log | cut -d' ' -f2 | sort -u

# 6. Endpoint le plus appelé
cut -d'"' -f2 access.log | cut -d' ' -f2 | \
    sort | uniq -c | sort -rn | head -1

# 7. Ratio succès/erreurs sur /api/payment
grep "/api/payment" access.log | grep -c " 200 "
grep "/api/payment" access.log | grep -c " 500 "
```

### Étape 3 — Logs applicatifs

```bash
# 3.1
# 1. Lignes ERROR
grep "\[ERROR\]" app.log

# 2. Types d'erreurs
grep -c "timeout" app.log
grep -c "connection refused" app.log

# 3. user_id dans les erreurs (liste sans doublons)
grep "\[ERROR\]" app.log | \
    grep -oE "user_id=[0-9]+" | \
    sort -u

# 3.2
# 4. Lignes entre 02h15 et 03h42
grep -E "0[23]:[0-4][0-9]:[0-9]+" app.log | \
    grep -v "04:[0-9]"
# Alternative plus précise :
grep -E "02:1[5-9]|02:[2-9][0-9]|03:[0-3][0-9]|03:4[012]" \
    app.log

# 5. Première et dernière erreur
grep "\[ERROR\]" app.log | head -1
grep "\[ERROR\]" app.log | tail -1
```

### Étape 4 — Données utilisateurs

```bash
# 4.1
# 1. Lignes des utilisateurs affectés
grep -E "^(1042|2391|3017)," users_export.csv

# 2. Emails des utilisateurs affectés
grep -E "^(1042|2391|3017)," users_export.csv | \
    cut -d',' -f3

# 3. Utilisateurs affectés sur plan premium
grep -E "^(1042|2391|3017)," users_export.csv | \
    grep -c "premium"

# 4.2
# 4. Nombre total d'utilisateurs
tail -n +2 users_export.csv | wc -l

# 5. Répartition par plan
grep -c "premium" users_export.csv
grep -c "standard" users_export.csv

# 6. Triés par date d'inscription (5e champ)
tail -n +2 users_export.csv | sort -t',' -k5
```

### Étape 5 — Configuration staging

```bash
# 5.1 — Simulation puis création du fichier
sed 's/production/staging/g
     s/api\.production\.com/api.staging.internal/g
     s/db\.production\.com/db.staging.internal/g
     s/pay\.production\.com/pay.sandbox.com/' \
    config.json

# Même commande redirigée vers le fichier de sortie
sed 's/production/staging/g
     s/api\.production\.com/api.staging.internal/g
     s/db\.production\.com/db.staging.internal/g
     s/pay\.production\.com/pay.sandbox.com/' \
    config.json > config.staging.json

# 5.2 — Vérifications avec jq
# 1. Environnement
jq -r '.app.env' config.staging.json

# 2. Host serveur
jq -r '.server.host' config.staging.json

# 3. Gateway paiement
jq -r '.payment.gateway_url' config.staging.json

# 4. Bloc database
jq '.database' config.staging.json
```

**Note sur la question 5.1** : dans la substitution `sed`, les
points (`.`) dans les noms de domaine sont échappés avec `\.` car
le point est un métacaractère regex signifiant "n'importe quel
caractère". Sans l'échappement, `api.production.com` pourrait
correspondre à `apiXproductionYcom`.
