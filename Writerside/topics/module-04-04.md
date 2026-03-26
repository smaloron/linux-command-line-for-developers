# Partie 4 — Transformer le contenu

## Introduction

Vous savez lire, compter, chercher. Il manque une dernière dimension :
**transformer**. Modifier un fichier de configuration en remplaçant
un paramètre, extraire des colonnes spécifiques d'un fichier CSV,
reformater des données JSON provenant d'une API... Ce sont des tâches
quotidiennes de développeur que vous pouvez accomplir entièrement
en ligne de commande.

Imaginez un artisan qui façonne la matière. `sed` est le ciseau : il
taille, supprime, remplace avec précision chirurgicale. `awk` est
le tour à bois : il traite chaque pièce selon des règles programmées.
`jq` est la lime fine : il sculpte le JSON avec élégance.

Ces trois outils couvrent la grande majorité des transformations de
texte que vous rencontrerez. Ensemble, ils font de vous un artisan
du texte capable de remodeler n'importe quelle donnée textuelle.

### La commande `sed`

Vous devez modifier un paramètre dans un fichier de configuration
déployé sur un serveur, sans ouvrir d'éditeur. Ou remplacer une
URL dans 200 fichiers en une seule commande. `sed` (stream editor)
est fait pour ça.

`sed` lit un flux ligne par ligne, applique des transformations selon
des règles, et produit le résultat. Par défaut, il affiche le résultat
sur la sortie standard sans modifier le fichier original.

#### Substitution — l'opération fondamentale

```bash
# Syntaxe : sed 's/ancien/nouveau/flags' fichier
# s = substitute, g = global (toutes les occurrences)

# Remplacer la première occurrence par ligne
sed 's/http/https/' urls.txt

# Remplacer toutes les occurrences par ligne (flag g)
sed 's/localhost/production.example.com/g' config.yml

# Insensible à la casse (flag i)
sed 's/error/ERROR/gi' log.txt

# Afficher uniquement les lignes modifiées (flag -n et p)
sed -n 's/localhost/prod/gp' config.yml
```

#### Modification en place avec `-i`

```bash
# Modifier le fichier directement (SANS sauvegarde)
sed -i 's/version: 1.0/version: 2.0/' package.json

# Modifier avec sauvegarde de l'original (extension .bak)
sed -i.bak 's/version: 1.0/version: 2.0/' package.json
# Crée package.json (modifié) et package.json.bak (original)
```

<warning>
`sed -i` modifie le fichier de façon irréversible (sauf si vous
créez une sauvegarde). Testez toujours sans `-i` d'abord pour
vérifier que votre substitution est correcte, puis ajoutez `-i`
une fois satisfait du résultat.
</warning>

#### Suppression de lignes

```bash
# Supprimer les lignes contenant un motif
sed '/^#/d' config.txt          # Supprimer les commentaires

# Supprimer les lignes vides
sed '/^$/d' fichier.txt

# Supprimer les commentaires ET les lignes vides
sed '/^#/d; /^$/d' config.txt

# Supprimer une plage de lignes (lignes 1 à 5)
sed '1,5d' fichier.txt

# Supprimer la première ligne (en-tête CSV)
sed '1d' data.csv
```

#### Autres opérations utiles

```bash
# Insérer une ligne avant chaque correspondance
sed '/pattern/i\Ligne insérée avant' fichier.txt

# Ajouter une ligne après chaque correspondance
sed '/pattern/a\Ligne ajoutée après' fichier.txt

# Afficher uniquement les lignes de 10 à 20
sed -n '10,20p' fichier.txt

# Afficher la ligne 42
sed -n '42p' fichier.txt
```

#### Exemple pratique {id="exemple-pratique-10"}

Vous déployez une application depuis un environnement de
développement vers la production. Votre fichier `docker-compose.yml`
contient des URLs pointant vers `localhost`. Vous devez les
remplacer par le nom du serveur de production.

```bash
# Vérifier d'abord ce qui sera remplacé
grep "localhost" docker-compose.yml

# Simuler la substitution (sans -i)
sed 's/localhost/api.production.com/g' docker-compose.yml

# Appliquer la modification avec sauvegarde
sed -i.bak 's/localhost/api.production.com/g' \
    docker-compose.yml

# Vérifier le résultat
grep "api.production.com" docker-compose.yml
```

#### Exercice 1

Vous avez un fichier `config.env` contenant des variables
d'environnement pour le développement :

```bash
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp_dev
DB_USER=dev_user
APP_ENV=development
APP_DEBUG=true
```

En utilisant `sed`, produisez un fichier `config.prod.env` adapté
à la production :
- Remplacer `localhost` par `db.prod.internal`
- Remplacer `myapp_dev` par `myapp_prod`
- Remplacer `development` par `production`
- Remplacer `true` par `false` pour `APP_DEBUG`

Ne modifiez pas le fichier original.

##### Correction exercice 1 {collapsible="true"}

```bash
# Appliquer les 4 substitutions en une seule commande
sed 's/localhost/db.prod.internal/g
     s/myapp_dev/myapp_prod/g
     s/development/production/g
     s/APP_DEBUG=true/APP_DEBUG=false/' \
    config.env > config.prod.env

# Vérifier le résultat
cat config.prod.env
```

On peut aussi enchaîner avec des points-virgules sur une seule
ligne :

```bash
sed 's/localhost/db.prod.internal/g; \
     s/myapp_dev/myapp_prod/g; \
     s/development/production/g; \
     s/APP_DEBUG=true/APP_DEBUG=false/' \
    config.env > config.prod.env
```

La redirection `>` envoie la sortie dans un nouveau fichier sans
modifier l'original. C'est la façon sûre de travailler avec `sed`.

---

### La commande `awk`

`awk` est un langage de traitement de texte complet, nommé d'après
ses créateurs (Aho, Weinberger, Kernighan). Là où `cut` extrait des
colonnes de façon fixe, `awk` vous permet d'écrire de vraies
conditions et calculs.

Avez-vous déjà eu à analyser un fichier CSV pour en calculer des
statistiques ? Ou à générer un rapport à partir de données
tabulaires ? C'est le domaine d'`awk`.

```bash
# Syntaxe : awk 'règle { action }' fichier
# $1, $2... = champs, $0 = ligne entière, NR = numéro de ligne
# $NF = dernier champ, FS = séparateur de champs

# Afficher la première colonne
awk '{print $1}' fichier.txt

# Afficher les colonnes 1 et 3
awk '{print $1, $3}' fichier.txt

# Changer le séparateur (CSV)
awk -F',' '{print $2}' data.csv

# Afficher avec un format personnalisé
awk -F',' '{print "Nom: " $1 " | Email: " $3}' clients.csv

# Afficher le numéro de ligne
awk '{print NR": "$0}' fichier.txt
```

#### Filtrer avec des conditions

```bash
# Afficher les lignes dont le 3e champ est supérieur à 100
awk '$3 > 100 {print $1, $3}' fichier.txt

# Afficher les lignes contenant "ERROR"
awk '/ERROR/ {print}' app.log

# Combiner une regex et une condition
awk '/ERROR/ && $5 > 500 {print $0}' access.log

# Afficher uniquement les lignes paires
awk 'NR % 2 == 0 {print}' fichier.txt

# Sauter l'en-tête (ligne 1)
awk 'NR > 1 {print $2, $4}' data.csv
```

#### Calculs et agrégations

```bash
# Sommer une colonne
awk '{sum += $2} END {print "Total:", sum}' fichier.txt

# Calculer la moyenne
awk '{sum += $2; count++} END {print "Moyenne:", sum/count}' \
    fichier.txt

# Trouver le maximum
awk 'BEGIN {max=0} $2 > max {max=$2} END {print "Max:", max}' \
    fichier.txt

# Compter les lignes correspondant à un motif
awk '/ERROR/ {count++} END {print count " erreurs"}' app.log
```

Le bloc `BEGIN {}` s'exécute avant la lecture du fichier,
`END {}` après. C'est là qu'on initialise les variables et
qu'on affiche les résultats finaux.

```mermaid
flowchart TD
    A[BEGIN] --> B[Lecture ligne 1]
    B --> C{Condition ?}
    C -->|Vrai| D[Action]
    C -->|Faux| E[Ligne suivante]
    D --> E
    E --> F{Fin du fichier ?}
    F -->|Non| B
    F -->|Oui| G[END]
```

#### Exemple pratique {id="exemple-pratique-11"}

Vous analysez un fichier de ventes `ventes.csv` avec les colonnes
`produit,categorie,quantite,prix_unitaire`. Vous voulez calculer
le chiffre d'affaires par catégorie.

```bash
# Contenu de ventes.csv :
# produit,categorie,quantite,prix_unitaire
# t-shirt,vetements,150,19.90
# casquette,accessoires,42,24.90
# hoodie,vetements,87,49.90
# ceinture,accessoires,34,29.90

# Calculer le CA total par catégorie
awk -F',' 'NR > 1 {
    ca[$2] += $3 * $4
}
END {
    for (cat in ca)
        printf "%-15s %.2f EUR\n", cat, ca[cat]
}' ventes.csv

# Résultat :
# vetements       6332.30 EUR
# accessoires     2063.40 EUR
```

#### Exercice 2

Vous avez un fichier de logs d'accès `access.log` au format Apache :

```
IP - - [DATE] "METHODE ENDPOINT HTTP" CODE TAILLE
192.168.1.1 - - [15/Mar/2024] "GET /api/users HTTP/1.1" 200 1452
192.168.1.2 - - [15/Mar/2024] "POST /api/login HTTP/1.1" 500 0
192.168.1.1 - - [15/Mar/2024] "GET /api/products HTTP/1.1" 200 892
192.168.1.3 - - [15/Mar/2024] "GET /api/users HTTP/1.1" 404 0
```

En utilisant `awk` :

1. Affichez uniquement les IP et le code HTTP de chaque ligne
2. Calculez la taille totale des réponses envoyées (dernier champ)
3. Comptez le nombre de réponses par code HTTP

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. IP (champ 1) et code HTTP (champ 9)
awk '{print $1, $9}' access.log

# 2. Somme de la taille des réponses (champ 10)
awk '{sum += $10} END {print "Total:", sum, "octets"}' \
    access.log

# 3. Réponses par code HTTP
awk '{codes[$9]++}
END {
    for (code in codes)
        print code":", codes[code], "réponse(s)"
}' access.log

# Résultat de la question 3 :
# 200: 2 réponse(s)
# 500: 1 réponse(s)
# 404: 1 réponse(s)
```

---

### La commande `jq`

Le monde du développement moderne est le monde du JSON. Chaque API
REST renvoie du JSON. Chaque fichier de configuration moderne est
en JSON. `jq` est le couteau suisse pour manipuler ces données en
ligne de commande.

`jq` est un processeur JSON léger. Il permet de filtrer, transformer
et reformater du JSON avec une syntaxe dédiée.

```bash
# Installer jq si nécessaire
apt install jq

# Formater (pretty print) un JSON compact
echo '{"name":"Alice","age":30}' | jq '.'

# Extraire un champ
echo '{"name":"Alice","age":30}' | jq '.name'
# Résultat : "Alice"

# Extraire sans les guillemets
echo '{"name":"Alice"}' | jq -r '.name'
# Résultat : Alice

# Accéder à un tableau
echo '{"users":[{"name":"Alice"},{"name":"Bob"}]}' | \
    jq '.users'

# Itérer sur un tableau
echo '{"users":[{"name":"Alice"},{"name":"Bob"}]}' | \
    jq '.users[]'

# Extraire un champ de chaque élément d'un tableau
echo '{"users":[{"name":"Alice"},{"name":"Bob"}]}' | \
    jq '.users[].name'
```

#### Filtres et transformations avancées

```bash
# Filtrer les objets selon une condition
echo '[{"name":"Alice","age":30},{"name":"Bob","age":17}]' | \
    jq '.[] | select(.age >= 18)'

# Transformer la structure (créer un nouvel objet)
echo '[{"name":"Alice","email":"alice@ex.com","age":30}]' | \
    jq '.[] | {nom: .name, contact: .email}'

# Compter les éléments d'un tableau
jq '.users | length' data.json

# Trier un tableau
jq '.users | sort_by(.name)' data.json

# Extraire des valeurs en CSV
jq -r '.users[] | [.name, .email] | @csv' data.json
```

#### Cas d'usage avec `curl`

La combinaison `curl | jq` est particulièrement puissante pour
interroger des API REST depuis le terminal.

```bash
# Interroger une API publique et formater la réponse
curl -s https://api.github.com/users/torvalds | jq '.'

# Extraire un champ spécifique
curl -s https://api.github.com/users/torvalds | \
    jq '.public_repos'

# Lister les dépôts publics d'un utilisateur GitHub
curl -s https://api.github.com/users/torvalds/repos | \
    jq '.[].name'

# Extraire nom et date de création pour chaque dépôt
curl -s https://api.github.com/users/torvalds/repos | \
    jq -r '.[] | [.name, .created_at] | @csv'
```

#### Exemple pratique {id="exemple-pratique-12"}

Vous développez un script de déploiement qui doit lire la version
de votre application depuis `package.json` et le port depuis
`config.json`.

```bash
# Lire la version depuis package.json
VERSION=$(jq -r '.version' package.json)
echo "Déploiement de la version : $VERSION"

# Lire le port depuis config.json
PORT=$(jq -r '.server.port' config.json)
echo "Port d'écoute : $PORT"

# Extraire tous les scripts disponibles
jq -r '.scripts | keys[]' package.json
```

#### Exercice 3

Vous avez une réponse d'API stockée dans `users.json` :

```json
{
  "total": 3,
  "users": [
    {"id": 1, "name": "Alice", "role": "admin",
     "active": true},
    {"id": 2, "name": "Bob", "role": "user",
     "active": false},
    {"id": 3, "name": "Charlie", "role": "admin",
     "active": true}
  ]
}
```

Écrivez les commandes `jq` pour :

1. Afficher le nombre total d'utilisateurs
2. Lister les noms de tous les utilisateurs
3. Afficher uniquement les administrateurs actifs

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Nombre total d'utilisateurs
jq '.total' users.json
# Ou : jq '.users | length' users.json

# 2. Noms de tous les utilisateurs
jq -r '.users[].name' users.json
# Résultat :
# Alice
# Bob
# Charlie

# 3. Administrateurs actifs
jq '.users[] | select(.role == "admin" and .active == true)' \
    users.json
# Résultat :
# { "id": 1, "name": "Alice", "role": "admin", "active": true }
# { "id": 3, "name": "Charlie", "role": "admin", "active": true }
```

---

## Exercice final

Vous êtes développeur dans une équipe qui maintient plusieurs
microservices. Vous avez reçu un dump de configuration en JSON
(`services.json`) et des logs de déploiement (`deploy.log`).

**Contenu de `services.json`** :

```json
{
  "services": [
    {"name": "api-gateway", "version": "2.1.0",
     "port": 8080, "env": "production"},
    {"name": "user-service", "version": "1.5.2",
     "port": 8081, "env": "production"},
    {"name": "payment-service", "version": "1.5.2",
     "port": 8082, "env": "staging"},
    {"name": "notification-service", "version": "3.0.0",
     "port": 8083, "env": "production"}
  ]
}
```

**Extrait de `deploy.log`** :

```
[2024-03-15 09:00:01] INFO  Deploying api-gateway v2.1.0
[2024-03-15 09:00:45] OK    api-gateway deployed successfully
[2024-03-15 09:01:00] INFO  Deploying user-service v1.5.2
[2024-03-15 09:02:15] ERROR user-service deployment failed: timeout
[2024-03-15 09:02:30] INFO  Retrying user-service v1.5.2
[2024-03-15 09:03:45] OK    user-service deployed successfully
```

Répondez aux questions suivantes :

1. Avec `jq` : listez les services en production avec leur nom
   et leur version (format : `nom: version`)
2. Avec `sed` : dans `deploy.log`, remplacez tous les `ERROR` par
   `ERREUR` et `OK` par `SUCCÈS` pour produire un log en français
3. Avec `awk` : comptez le nombre de lignes `ERROR` et `OK` dans
   le fichier de log

### Correction exercice final {collapsible="true"}

```bash
# 1. Services en production avec nom et version
jq -r '.services[]
    | select(.env == "production")
    | "\(.name): \(.version)"' services.json
# Résultat :
# api-gateway: 2.1.0
# user-service: 1.5.2
# notification-service: 3.0.0

# 2. Traduction du log en français
sed 's/\] ERROR /\] ERREUR /g; s/\] OK /\] SUCCÈS /g' \
    deploy.log > deploy_fr.log

# Vérification
cat deploy_fr.log

# 3. Comptage par statut avec awk
awk '/\] ERROR / {errors++}
     /\] OK /    {successes++}
END {
    print "Erreurs:", errors
    print "Succès:", successes
}' deploy.log
# Résultat :
# Erreurs: 1
# Succès: 2
```

Pour la question 1, la syntaxe `"\(.name): \(.version)"` est
une interpolation de chaîne dans `jq` : les expressions entre `\()`
sont évaluées et insérées dans la chaîne.

Pour la question 2, le `\]` dans le motif sed correspond à un
crochet fermant littéral (le `\` est nécessaire pour échapper le
caractère spécial).

## Conclusion de la partie

Vous maîtrisez maintenant les trois outils de transformation de
texte les plus utilisés en Linux.

`sed` excelle pour les substitutions et suppressions rapides dans
des fichiers, notamment pour adapter des configurations entre
environnements. `awk` est votre allié pour les opérations sur des
données tabulaires : extraction de colonnes, filtrage conditionnel,
agrégations et calculs. `jq` est indispensable dès que vous
travaillez avec des API REST ou des fichiers de configuration JSON.

Ces trois outils partagent une philosophie commune : ils transforment
un flux de données sans état (ligne par ligne), ce qui les rend
composables dans des pipelines. C'est cette composabilité qui fait
la force de la ligne de commande Unix — et votre force en tant que
développeur.
