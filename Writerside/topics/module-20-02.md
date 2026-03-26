# Atelier 2 — Pipes, redirections et traitement de texte

## Introduction

Votre application web est en production depuis deux semaines. Cette nuit,
un utilisateur a signalé des erreurs. Votre responsable technique vous
demande d'analyser les logs du serveur Nginx et de préparer un rapport
synthétique avant la réunion du matin. Vous avez accès aux logs bruts.
Vous n'avez ni interface graphique ni outil tiers : juste votre terminal
et les commandes Unix.

Cet atelier vous place dans cette situation. Vous allez générer des fichiers
de logs et de données réalistes, puis les analyser avec des pipelines de
commandes. Vous travaillerez également sur un fichier CSV de données
métier, et vous interrogerez une API publique pour traiter du JSON.

La capacité à construire des pipelines de traitement est l'une des
compétences les plus valorisées chez un développeur Linux. Un pipeline bien
construit peut analyser des millions de lignes en quelques secondes, sans
aucun code Python ou Node.js.

### Objectifs de l'atelier

- Analyser des fichiers de logs réels avec `grep`, `awk`, `sort`, `uniq`
- Extraire des informations structurées avec `cut` et `awk`
- Construire des pipelines multi-étapes pour produire des rapports
- Utiliser les redirections pour capturer et trier les résultats
- Manipuler du JSON avec `jq`

### Durée estimée

2 heures

### Prérequis techniques

- Maîtrise des modules 4 (Contenu des fichiers) et 6 (Pipes et redirections)
- `jq` installé (`sudo apt install jq`)
- Accès réseau pour l'étape `curl` (optionnel, une alternative locale est
  fournie)

---

## Étape 1 : Générer les données de l'atelier

### 1.1 Créer le répertoire de travail

```bash
mkdir -p ~/atelier-02/{logs,data,rapports}
cd ~/atelier-02
```

### 1.2 Générer un fichier de logs Nginx réaliste

Exécutez le script suivant pour générer un fichier de logs simulé :

```bash
cat > ~/atelier-02/logs/access.log << 'EOF'
192.168.1.10 - - [15/Jan/2024:08:12:01 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
10.0.0.5 - - [15/Jan/2024:08:12:03 +0000] "POST /api/auth/login HTTP/1.1" 200 456 "-" "curl/7.68"
192.168.1.42 - - [15/Jan/2024:08:12:05 +0000] "GET /static/app.js HTTP/1.1" 200 98765 "-" "Chrome/120"
192.168.1.10 - - [15/Jan/2024:08:12:08 +0000] "GET /api/products HTTP/1.1" 404 234 "-" "Mozilla/5.0"
10.0.0.22 - - [15/Jan/2024:08:12:11 +0000] "DELETE /api/users/42 HTTP/1.1" 403 89 "-" "curl/7.68"
192.168.1.55 - - [15/Jan/2024:08:12:15 +0000] "GET /admin HTTP/1.1" 301 0 "-" "Mozilla/5.0"
192.168.1.10 - - [15/Jan/2024:08:12:18 +0000] "GET /api/orders HTTP/1.1" 500 512 "-" "Mozilla/5.0"
10.0.0.5 - - [15/Jan/2024:08:13:01 +0000] "GET /api/users/1 HTTP/1.1" 200 876 "-" "curl/7.68"
192.168.1.99 - - [15/Jan/2024:08:13:04 +0000] "POST /api/products HTTP/1.1" 201 345 "-" "axios/1.0"
192.168.1.42 - - [15/Jan/2024:08:13:07 +0000] "GET /static/styles.css HTTP/1.1" 304 0 "-" "Chrome/120"
10.0.0.22 - - [15/Jan/2024:08:13:10 +0000] "GET /api/admin/users HTTP/1.1" 403 89 "-" "curl/7.68"
192.168.1.10 - - [15/Jan/2024:08:13:15 +0000] "GET /api/orders HTTP/1.1" 500 512 "-" "Mozilla/5.0"
192.168.1.55 - - [15/Jan/2024:08:13:22 +0000] "PUT /api/products/7 HTTP/1.1" 200 234 "-" "axios/1.0"
10.0.0.5 - - [15/Jan/2024:08:14:02 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "curl/7.68"
192.168.1.88 - - [15/Jan/2024:08:14:10 +0000] "GET /api/products HTTP/1.1" 404 234 "-" "Python-urllib"
192.168.1.88 - - [15/Jan/2024:08:14:11 +0000] "GET /api/products/abc HTTP/1.1" 404 234 "-" "Python-urllib"
192.168.1.88 - - [15/Jan/2024:08:14:12 +0000] "GET /api/products/def HTTP/1.1" 404 234 "-" "Python-urllib"
192.168.1.10 - - [15/Jan/2024:08:14:20 +0000] "GET /api/orders/99 HTTP/1.1" 500 512 "-" "Mozilla/5.0"
10.0.0.22 - - [15/Jan/2024:08:14:35 +0000] "POST /api/auth/login HTTP/1.1" 401 89 "-" "curl/7.68"
10.0.0.22 - - [15/Jan/2024:08:14:36 +0000] "POST /api/auth/login HTTP/1.1" 401 89 "-" "curl/7.68"
10.0.0.22 - - [15/Jan/2024:08:14:37 +0000] "POST /api/auth/login HTTP/1.1" 401 89 "-" "curl/7.68"
192.168.1.10 - - [15/Jan/2024:08:15:01 +0000] "GET /api/users HTTP/1.1" 200 1234 "-" "Mozilla/5.0"
192.168.1.42 - - [15/Jan/2024:08:15:05 +0000] "GET / HTTP/1.1" 200 5432 "-" "Chrome/120"
10.0.0.5 - - [15/Jan/2024:08:15:12 +0000] "PATCH /api/users/1 HTTP/1.1" 200 456 "-" "curl/7.68"
192.168.1.99 - - [15/Jan/2024:08:15:20 +0000] "GET /api/products HTTP/1.1" 200 8765 "-" "axios/1.0"
EOF
```

### 1.3 Générer un fichier CSV de données de ventes

```bash
cat > ~/atelier-02/data/ventes.csv << 'EOF'
id,produit,categorie,quantite,prix_unitaire,commercial,region
1,Laptop Pro 15,Informatique,3,1299.99,Martin,Ile-de-France
2,Souris ergonomique,Peripheriques,12,49.99,Dupont,PACA
3,Clavier mecanique,Peripheriques,8,89.99,Martin,Ile-de-France
4,Ecran 27 pouces,Informatique,5,399.99,Leroy,Bretagne
5,Laptop Pro 15,Informatique,2,1299.99,Dupont,PACA
6,Casque audio,Audio,15,129.99,Leroy,Bretagne
7,Webcam HD,Peripheriques,20,79.99,Martin,Ile-de-France
8,Disque SSD 1To,Stockage,10,149.99,Dupont,PACA
9,Switch reseau,Reseau,4,299.99,Bernard,Normandie
10,Imprimante laser,Impression,3,349.99,Leroy,Bretagne
11,Laptop Air,Informatique,7,999.99,Martin,Ile-de-France
12,Souris ergonomique,Peripheriques,5,49.99,Bernard,Normandie
13,Ecran 27 pouces,Informatique,3,399.99,Dupont,PACA
14,Casque audio,Audio,8,129.99,Martin,Ile-de-France
15,Disque SSD 1To,Stockage,15,149.99,Bernard,Normandie
16,Clavier mecanique,Peripheriques,4,89.99,Leroy,Bretagne
17,Webcam HD,Peripheriques,10,79.99,Dupont,PACA
18,Laptop Pro 15,Informatique,1,1299.99,Bernard,Normandie
19,Switch reseau,Reseau,2,299.99,Martin,Ile-de-France
20,Imprimante laser,Impression,6,349.99,Dupont,PACA
EOF
```

---

## Étape 2 : Analyser les logs d'accès

### 2.1 Compter les requêtes par code HTTP

Votre première tâche est d'obtenir une vue d'ensemble du trafic par
statut HTTP.

```bash
# Extraire le code de statut (6e champ) et compter les occurrences
awk '{print $9}' ~/atelier-02/logs/access.log \
    | sort \
    | uniq -c \
    | sort -rn
```

Le résultat doit ressembler à :

```
      9 200
      4 404
      3 500
      3 401
      2 403
      1 304
      1 301
      1 201
```

### 2.2 Identifier les erreurs 500

Les erreurs 500 indiquent un bug serveur. Quelles URLs les provoquent ?

```bash
grep ' 500 ' ~/atelier-02/logs/access.log \
    | awk '{print $7}' \
    | sort \
    | uniq -c \
    | sort -rn
```

Vous constatez que `/api/orders` génère plusieurs erreurs 500.
C'est une piste pour le débogage.

### 2.3 Détecter un comportement suspect

Regardez l'IP `10.0.0.22` : elle a fait trois tentatives de connexion
consécutives en échec (401). C'est un signe possible de brute-force.

```bash
# Combien de requêtes par IP ?
awk '{print $1}' ~/atelier-02/logs/access.log \
    | sort \
    | uniq -c \
    | sort -rn
```

```bash
# Toutes les requêtes de l'IP suspecte
grep '^10.0.0.22' ~/atelier-02/logs/access.log
```

```bash
# Compter les 401 de cette IP spécifiquement
grep '^10.0.0.22' ~/atelier-02/logs/access.log \
    | grep ' 401 ' \
    | wc -l
```

### 2.4 Produire un rapport et le sauvegarder

Redirigez votre analyse dans un fichier de rapport :

```bash
{
    echo "=== RAPPORT D'ANALYSE DES LOGS ==="
    echo "Date d'analyse : $(date)"
    echo ""
    echo "--- Répartition des codes HTTP ---"
    awk '{print $9}' ~/atelier-02/logs/access.log \
        | sort | uniq -c | sort -rn
    echo ""
    echo "--- URLs générant des erreurs 500 ---"
    grep ' 500 ' ~/atelier-02/logs/access.log \
        | awk '{print $7}' | sort | uniq -c
    echo ""
    echo "--- Top 5 IPs par volume de requêtes ---"
    awk '{print $1}' ~/atelier-02/logs/access.log \
        | sort | uniq -c | sort -rn | head -5
    echo ""
    echo "--- IPs avec 3 échecs d'authentification ou plus ---"
    grep ' 401 ' ~/atelier-02/logs/access.log \
        | awk '{print $1}' \
        | sort | uniq -c | sort -rn \
        | awk '$1 >= 3 {print $2, ":" , $1, "tentatives"}'
} | tee ~/atelier-02/rapports/rapport_logs.txt
```

<note>
L'opérateur `tee` est ici précieux : il affiche le résultat à l'écran
ET le sauvegarde dans un fichier simultanément. Idéal pour un rapport
que vous voulez voir et conserver.
</note>

---

## Étape 3 : Traiter le fichier CSV

### 3.1 Vue d'ensemble du fichier

```bash
# Afficher les en-têtes
head -1 ~/atelier-02/data/ventes.csv

# Compter les lignes de données (hors en-tête)
tail -n +2 ~/atelier-02/data/ventes.csv | wc -l
```

### 3.2 Extraire les données par commercial

Qui sont les commerciaux présents dans le fichier ?

```bash
# Extraire la colonne "commercial" (6e champ), trier et dédupliquer
cut -d',' -f6 ~/atelier-02/data/ventes.csv \
    | tail -n +2 \
    | sort \
    | uniq
```

Combien de ventes chaque commercial a-t-il réalisées ?

```bash
cut -d',' -f6 ~/atelier-02/data/ventes.csv \
    | tail -n +2 \
    | sort \
    | uniq -c \
    | sort -rn
```

### 3.3 Calculer le chiffre d'affaires par commercial avec awk

`awk` peut effectuer des calculs sur les colonnes. Le chiffre d'affaires
d'une ligne est `quantite * prix_unitaire` (colonnes 4 et 5).

```bash
# CA total par commercial
awk -F',' 'NR > 1 {
    ca[$6] += $4 * $5
}
END {
    for (commercial in ca) {
        printf "%-12s : %.2f EUR\n", commercial, ca[commercial]
    }
}' ~/atelier-02/data/ventes.csv | sort -t':' -k2 -rn
```

### 3.4 Filtrer les ventes supérieures à un seuil

Affichez toutes les lignes dont le montant total (quantite * prix) dépasse
1000 euros :

```bash
awk -F',' 'NR == 1 {print; next}
$4 * $5 > 1000 {print}' \
    ~/atelier-02/data/ventes.csv
```

### 3.5 Exporter un sous-ensemble de colonnes

Vous avez besoin d'un fichier simplifié avec seulement le produit, le
commercial et le total, pour un rapport externe.

```bash
awk -F',' 'NR == 1 {
    print "produit,commercial,total"
    next
}
{
    printf "%s,%s,%.2f\n", $2, $6, $4 * $5
}' ~/atelier-02/data/ventes.csv \
    > ~/atelier-02/rapports/ventes_simplifiees.csv

cat ~/atelier-02/rapports/ventes_simplifiees.csv
```

---

## Étape 4 : Manipuler du JSON avec jq

### 4.1 Créer un fichier JSON de test

Si vous n'avez pas accès à internet pour requêter une API, utilisez ce
fichier local :

```bash
cat > ~/atelier-02/data/utilisateurs.json << 'EOF'
{
  "total": 5,
  "utilisateurs": [
    {
      "id": 1,
      "nom": "Dubois",
      "prenom": "Alice",
      "email": "alice.dubois@exemple.fr",
      "role": "admin",
      "actif": true,
      "derniereConnexion": "2024-01-15T08:30:00Z"
    },
    {
      "id": 2,
      "nom": "Martin",
      "prenom": "Bob",
      "email": "bob.martin@exemple.fr",
      "role": "user",
      "actif": true,
      "derniereConnexion": "2024-01-14T17:22:00Z"
    },
    {
      "id": 3,
      "nom": "Leroy",
      "prenom": "Claire",
      "email": "claire.leroy@exemple.fr",
      "role": "user",
      "actif": false,
      "derniereConnexion": "2023-12-01T09:15:00Z"
    },
    {
      "id": 4,
      "nom": "Bernard",
      "prenom": "David",
      "email": "david.bernard@exemple.fr",
      "role": "moderateur",
      "actif": true,
      "derniereConnexion": "2024-01-15T11:05:00Z"
    },
    {
      "id": 5,
      "nom": "Petit",
      "prenom": "Emma",
      "email": "emma.petit@exemple.fr",
      "role": "user",
      "actif": false,
      "derniereConnexion": "2023-11-20T14:30:00Z"
    }
  ]
}
EOF
```

### 4.2 Requêtes jq de base

```bash
# Formater proprement le JSON (pretty print)
jq '.' ~/atelier-02/data/utilisateurs.json

# Extraire seulement le total
jq '.total' ~/atelier-02/data/utilisateurs.json

# Extraire le tableau d'utilisateurs
jq '.utilisateurs' ~/atelier-02/data/utilisateurs.json

# Extraire le premier utilisateur
jq '.utilisateurs[0]' ~/atelier-02/data/utilisateurs.json
```

### 4.3 Filtrer et transformer avec jq

```bash
# Lister tous les emails
jq '.utilisateurs[].email' ~/atelier-02/data/utilisateurs.json

# Lister uniquement les utilisateurs actifs
jq '.utilisateurs[] | select(.actif == true)' \
    ~/atelier-02/data/utilisateurs.json

# Extraire nom et email des utilisateurs actifs
jq '.utilisateurs[]
    | select(.actif == true)
    | {nom: .nom, email: .email}' \
    ~/atelier-02/data/utilisateurs.json

# Compter les utilisateurs actifs
jq '[.utilisateurs[] | select(.actif == true)] | length' \
    ~/atelier-02/data/utilisateurs.json

# Produire un tableau CSV nom,role
jq -r '.utilisateurs[] | "\(.prenom) \(.nom),\(.role)"' \
    ~/atelier-02/data/utilisateurs.json
```

<note>
L'option `-r` (raw output) de `jq` supprime les guillemets autour des
chaînes. Elle est essentielle quand vous voulez intégrer la sortie de
`jq` dans un pipeline avec d'autres commandes Unix.
</note>

### 4.4 Combiner jq avec d'autres commandes

```bash
# Trier les utilisateurs par nom et afficher nom + role
jq -r '.utilisateurs[] | "\(.nom) \(.role)"' \
    ~/atelier-02/data/utilisateurs.json \
    | sort

# Compter les utilisateurs par rôle
jq -r '.utilisateurs[].role' \
    ~/atelier-02/data/utilisateurs.json \
    | sort | uniq -c | sort -rn
```

---

## Étape 5 : Pipeline avancé — rapport complet

Produisez un rapport complet qui combine les analyses de logs et de données.

```bash
{
    echo "=========================================="
    echo "  RAPPORT QUOTIDIEN - $(date '+%d/%m/%Y')"
    echo "=========================================="
    echo ""
    echo "--- LOGS SERVEUR ---"
    echo "Total requêtes : $(wc -l < ~/atelier-02/logs/access.log)"
    echo "Erreurs 4xx : $(grep -c ' 4[0-9][0-9] ' \
        ~/atelier-02/logs/access.log)"
    echo "Erreurs 5xx : $(grep -c ' 5[0-9][0-9] ' \
        ~/atelier-02/logs/access.log)"
    echo ""
    echo "--- VENTES DU JOUR ---"
    echo "Nombre de transactions : $(tail -n +2 \
        ~/atelier-02/data/ventes.csv | wc -l)"
    echo "CA total :"
    awk -F',' 'NR > 1 {total += $4 * $5}
    END {printf "  %.2f EUR\n", total}' \
        ~/atelier-02/data/ventes.csv
    echo ""
    echo "--- UTILISATEURS ACTIFS ---"
    echo "Actifs : $(jq '[.utilisateurs[]
        | select(.actif==true)] | length' \
        ~/atelier-02/data/utilisateurs.json)"
    echo "Inactifs : $(jq '[.utilisateurs[]
        | select(.actif==false)] | length' \
        ~/atelier-02/data/utilisateurs.json)"
} | tee ~/atelier-02/rapports/rapport_quotidien.txt
```

## Correction de l'atelier {collapsible="true"}

### Points clés de cet atelier

**Compter les codes HTTP correctement** : le champ du code HTTP dans les
logs Nginx est en position 9 (`$9` pour `awk`). La syntaxe `awk '{print $9}'`
est préférable à `cut` car elle tolère les espaces variables.

**Éviter d'inclure l'en-tête CSV** : dans les fichiers CSV, utiliser
`tail -n +2` (afficher à partir de la ligne 2) ou le test `NR > 1` dans
`awk` pour sauter la ligne d'en-tête. C'est une erreur classique qui fausse
les comptages.

**jq et le mode raw** : toujours utiliser `-r` quand la sortie de `jq`
doit être traitée par une autre commande Unix. Sans ce flag, les guillemets
sont inclus dans le texte et brisent les traitements suivants.

**Le bloc `{}` avec `tee`** : regrouper plusieurs commandes dans un bloc
`{ cmd1; cmd2; cmd3; }` permet de rediriger ou de passer dans un pipe toutes
leurs sorties combinées en une seule opération.

## Conclusion de l'atelier

Les pipelines Unix sont une forme d'artisanat : chaque commande fait une
chose simple, et leur composition produit des analyses sophistiquées. Vous
avez ici combiné `awk`, `grep`, `sort`, `uniq`, `cut` et `jq` pour produire
des rapports qu'un développeur Python mettrait une heure à coder.

Cette approche est précieuse en situation d'urgence, quand vous n'avez pas
le temps d'écrire un script et que vous devez répondre à votre responsable
dans les dix prochaines minutes.
