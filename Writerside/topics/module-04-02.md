# Partie 2 — Compter et analyser le contenu

## Introduction

Lire un fichier, c'est bien. En extraire des informations utiles,
c'est mieux. Combien de lignes contient ce fichier CSV ? Quelles
sont les adresses IP qui reviennent le plus souvent dans ce log ?
Quels sont les doublons dans cette liste d'emails ?

Ces questions se posent quotidiennement lorsqu'on travaille avec
des données textuelles. Et Linux dispose d'une boîte à outils
remarquable pour y répondre en quelques secondes.

Imaginez un bibliothécaire qui doit analyser un catalogue de
50 000 livres. Il ne va pas les parcourir un par un : il va utiliser
des outils de comptage, de tri et de déduplication. C'est exactement
ce que font `wc`, `sort`, `uniq`, `cut` et leurs compagnons — mais
sur des fichiers texte et en un seul appel de commande.

### La commande `wc`

Avez-vous déjà eu besoin de savoir combien de lignes contient un
fichier avant de le traiter ? `wc` (word count) vous répond en une
fraction de seconde.

`wc` compte les lignes, les mots et les caractères d'un fichier (ou
de l'entrée standard). C'est simple, précis, et utile dans de
nombreux contextes : vérifier la taille d'un export, compter des
résultats de recherche, valider qu'un fichier n'est pas vide.

```bash
# Tout afficher : lignes, mots, octets
wc fichier.txt

# Compter uniquement les lignes
wc -l fichier.txt

# Compter uniquement les mots
wc -w fichier.txt

# Compter uniquement les caractères (octets)
wc -c fichier.txt

# Compter les lignes de plusieurs fichiers
wc -l *.log
```

La sortie de `wc` sans option ressemble à :

```
  1234   8765  52340 fichier.txt
  ^^^^   ^^^^  ^^^^^
lignes  mots  octets
```

#### Exemple pratique {id="exemple-pratique-4"}

Vous avez exporté une liste d'utilisateurs depuis votre base de
données. Vous voulez vérifier combien d'utilisateurs sont dans
le fichier avant de procéder à un traitement en masse.

```bash
# Compter les lignes (en soustrayant 1 pour l'en-tête)
wc -l users_export.csv
# Sortie : 10001 users_export.csv
# Donc 10 000 utilisateurs (10001 - 1 ligne d'en-tête)

# Compter via un pipe pour obtenir uniquement le nombre
cat users_export.csv | wc -l
# Sortie : 10001
```

#### Exercice 1

Vous disposez d'un répertoire contenant plusieurs fichiers de logs
(`app.log`, `error.log`, `access.log`). Vous voulez :

1. Savoir combien de lignes contient chaque fichier individuellement
2. Obtenir le total cumulé de toutes les lignes
3. Compter combien de mots contient votre `README.md`

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Lignes par fichier
wc -l app.log error.log access.log

# Ou avec un glob
wc -l *.log
# Sortie :
#   1234 app.log
#   456 error.log
#   8901 access.log
#  10591 total

# 2. wc avec plusieurs fichiers affiche automatiquement le total
# La dernière ligne "total" est ajoutée par wc

# 3. Compter les mots du README
wc -w README.md
```

La commande `wc -l *.log` affiche automatiquement un total sur la
dernière ligne — comportement très pratique quand on travaille
avec plusieurs fichiers.

---

### La commande `sort`

Comment trieriez-vous une liste de 10 000 noms par ordre alphabétique
sans outil ? Ce serait un travail de titan. `sort` le fait en
quelques millisecondes.

`sort` trie les lignes d'un fichier (ou de l'entrée standard) selon
différents critères. C'est un outil fondamental dans les pipelines
de traitement de données.

```bash
# Tri alphabétique (par défaut)
sort noms.txt

# Tri numérique
sort -n tailles.txt

# Tri inversé
sort -r noms.txt

# Tri numérique inversé (pour avoir le plus grand en premier)
sort -rn scores.txt

# Tri par le deuxième champ (colonnes séparées par espace)
sort -k2 fichier.txt

# Tri par le deuxième champ avec séparateur virgule (CSV)
sort -t',' -k2 data.csv

# Supprimer les doublons pendant le tri
sort -u noms.txt

# Tri insensible à la casse
sort -f noms.txt
```

<note>

`sort` trie les nombres en mode **texte** par défaut : "10" vient
avant "9" car "1" < "9" alphabétiquement. Pour trier numériquement,
utilisez toujours l'option `-n`.

</note>

#### Exemple pratique {id="exemple-pratique-5"}

Vous avez un fichier CSV de ventes avec les colonnes
`produit,quantite,prix`. Vous voulez trier par quantité vendue
pour identifier les produits les plus populaires.

```bash
# Contenu de ventes.csv :
# t-shirt,150,19.90
# casquette,42,24.90
# hoodie,87,49.90
# chaussettes,320,8.90

# Tri par quantité (2e colonne), ordre décroissant
sort -t',' -k2 -rn ventes.csv

# Résultat :
# chaussettes,320,8.90
# t-shirt,150,19.90
# hoodie,87,49.90
# casquette,42,24.90
```

#### Exercice 2

Vous avez un fichier `ips.txt` contenant des adresses IP (une par
ligne) ayant accédé à votre serveur. Certaines apparaissent
plusieurs fois.

```
192.168.1.1
10.0.0.5
192.168.1.1
172.16.0.1
10.0.0.5
10.0.0.5
```

Triez ces adresses IP par ordre alphabétique, puis obtenez une liste
sans doublons.

##### Correction exercice 2 {collapsible="true"}

```bash
# Tri alphabétique
sort ips.txt
# Résultat :
# 10.0.0.5
# 10.0.0.5
# 10.0.0.5
# 172.16.0.1
# 192.168.1.1
# 192.168.1.1

# Tri sans doublons
sort -u ips.txt
# Résultat :
# 10.0.0.5
# 172.16.0.1
# 192.168.1.1
```

Remarque : le tri d'adresses IP en mode texte fonctionne ici car
les octets ont des longueurs similaires, mais pour un tri
véritablement correct d'adresses IP, il faudrait des outils plus
spécialisés.

---

### La commande `uniq`

`sort -u` supprime les doublons, certes. Mais `uniq` va plus loin :
elle peut aussi **compter** les occurrences. C'est là que ça devient
vraiment intéressant pour analyser des données.

`uniq` opère sur des lignes **consécutives** identiques. C'est
pourquoi elle est presque toujours précédée de `sort` dans un
pipeline.

```bash
# Supprimer les doublons consécutifs
uniq fichier.txt

# Afficher avec le compte d'occurrences
uniq -c fichier.txt

# Afficher uniquement les doublons
uniq -d fichier.txt

# Afficher uniquement les lignes uniques (sans doublons)
uniq -u fichier.txt

# Combinaison classique : trier, compter, retrier par fréquence
sort fichier.txt | uniq -c | sort -rn
```

La combinaison `sort | uniq -c | sort -rn` est l'un des pipelines
les plus utilisés en analyse de logs : elle donne le "top des
occurrences" de n'importe quelle liste.

#### Exemple pratique {id="exemple-pratique-6"}

Vous analysez les logs d'accès de votre application pour trouver
quelles URLs sont les plus consultées.

```bash
# Extraire les URLs depuis le log (champ 7)
# puis compter et trier par fréquence
cut -d' ' -f7 access.log | sort | uniq -c | sort -rn | head -10

# Résultat attendu (top 10 des URLs les plus visitées) :
#   8452 /api/users
#   6123 /api/products
#   4891 /
#   2341 /api/login
#    892 /about
```

#### Exercice 3

Reprenez le fichier `ips.txt` de l'exercice précédent. Construisez
un pipeline qui :

1. Trie les adresses IP
2. Compte les occurrences de chaque adresse
3. Trie le résultat par nombre d'occurrences décroissant

Vous devez obtenir en premier l'adresse IP qui a fait le plus de
requêtes.

##### Correction exercice 3 {collapsible="true"}

```bash
sort ips.txt | uniq -c | sort -rn
```

Résultat avec notre fichier exemple :

```
      3 10.0.0.5
      2 192.168.1.1
      1 172.16.0.1
```

Ce pipeline en trois étapes est un classique de l'analyse de logs :
`sort` regroupe les lignes identiques (nécessaire pour `uniq`),
`uniq -c` préfixe chaque ligne par son nombre d'occurrences, et
le dernier `sort -rn` trie numériquement en ordre décroissant pour
mettre les valeurs les plus fréquentes en premier.

---

### La commande `cut`

Vos fichiers CSV ou les sorties de commandes ont souvent plusieurs
colonnes. Vous n'en avez besoin que d'une ou deux. `cut` extrait
précisément les colonnes que vous voulez.

```bash
# Extraire le premier champ (délimiteur tabulation par défaut)
cut -f1 fichier.tsv

# Extraire les champs 1 et 3 d'un CSV
cut -d',' -f1,3 data.csv

# Extraire les champs 1 à 3
cut -d',' -f1-3 data.csv

# Extraire les caractères 1 à 10 de chaque ligne
cut -c1-10 fichier.txt
```

```bash
# Exemple concret : extraire les noms d'utilisateurs depuis /etc/passwd
# Format : nom:x:uid:gid:description:home:shell
cut -d':' -f1 /etc/passwd

# Extraire nom et shell par défaut (champs 1 et 7)
cut -d':' -f1,7 /etc/passwd
```

#### Exemple pratique {id="exemple-pratique-7"}

Vous avez un export CSV de votre base de données clients :

```
id,nom,email,ville,date_inscription
1,Alice Martin,alice@example.com,Paris,2023-01-15
2,Bob Dupont,bob@example.com,Lyon,2023-02-20
```

Vous voulez extraire uniquement les emails pour envoyer une
newsletter.

```bash
# Extraire le champ email (3e colonne) en ignorant l'en-tête
tail -n +2 clients.csv | cut -d',' -f3

# Résultat :
# alice@example.com
# bob@example.com
```

---

### La commande `tr`

`tr` (translate) transforme des caractères un à un. Elle est idéale
pour des substitutions simples ou des suppressions de caractères.

```bash
# Convertir en majuscules
echo "bonjour monde" | tr 'a-z' 'A-Z'
# Résultat : BONJOUR MONDE

# Convertir en minuscules
echo "BONJOUR MONDE" | tr 'A-Z' 'a-z'

# Supprimer des caractères (option -d)
echo "bon-jour-monde" | tr -d '-'
# Résultat : bonjourmonde

# Supprimer les retours chariot Windows (\r)
tr -d '\r' < fichier_windows.txt > fichier_unix.txt

# Remplacer les espaces par des underscores
echo "mon fichier.txt" | tr ' ' '_'
# Résultat : mon_fichier.txt

# Compresser les espaces répétés (option -s)
echo "un    mot    test" | tr -s ' '
# Résultat : un mot test
```

<tip>
La suppression des `\r` (retours chariot Windows) avec
`tr -d '\r'` est une opération très courante quand on reçoit des
fichiers créés sous Windows. Ces caractères invisibles peuvent
provoquer des erreurs mystérieuses dans les scripts shell.
</tip>

---

## Exercice final

Vous travaillez comme développeur backend dans une startup. Votre
responsable technique vous demande d'analyser les logs d'accès de
l'API pour préparer un rapport de performance.

Le fichier `api_access.log` a le format suivant (champs séparés par
des espaces) :

```
DATE HEURE IP METHODE ENDPOINT CODE_HTTP DUREE_MS
2024-03-15 10:23:01 192.168.1.42 GET /api/users 200 145
2024-03-15 10:23:05 192.168.1.13 POST /api/login 500 892
2024-03-15 10:23:07 10.0.0.5 GET /api/products 200 67
2024-03-15 10:23:08 192.168.1.42 GET /api/users 200 132
2024-03-15 10:23:10 172.16.0.1 GET /api/users 404 12
```

En utilisant les commandes de cette partie, construisez les
pipelines permettant de répondre à ces questions :

1. Combien de lignes contient le fichier (hors en-tête) ?
2. Quels endpoints sont appelés ? (liste sans doublons, triée)
3. Quel endpoint est le plus appelé ? (avec le nombre d'appels)
4. Quels codes HTTP différents apparaissent dans le fichier ?

### Correction exercice final {collapsible="true"}

```bash
# 1. Nombre de lignes de données (hors en-tête)
tail -n +2 api_access.log | wc -l

# 2. Liste des endpoints sans doublons
cut -d' ' -f5 api_access.log | sort -u

# 3. Endpoint le plus appelé
cut -d' ' -f5 api_access.log | sort | uniq -c | sort -rn | head -1
# Résultat : 3 /api/users

# 4. Codes HTTP différents
cut -d' ' -f6 api_access.log | sort -u
# Résultat :
# 200
# 404
# 500
```

Pour la question 3, détaillons le pipeline :
- `cut -d' ' -f5` extrait le 5e champ (endpoint) de chaque ligne
- `sort` regroupe les lignes identiques (prérequis pour `uniq`)
- `uniq -c` compte les occurrences et préfixe chaque ligne
- `sort -rn` trie numériquement en ordre décroissant
- `head -1` ne garde que la première ligne (l'endpoint le plus fréquent)

## Conclusion de la partie

Vous disposez maintenant d'un arsenal complet pour analyser des
fichiers texte structurés. `wc` pour compter, `sort` pour ordonner,
`uniq` pour dédupliquer et comptabiliser, `cut` pour extraire des
colonnes, `tr` pour transformer des caractères.

Le véritable apprentissage de cette partie, c'est la composition :
ces outils s'associent via des pipes pour former des pipelines
d'analyse qui répondent à des questions précises sur des données
réelles. Dans la partie suivante, vous ajouterez à cette boîte à
outils la recherche par motif avec `grep` — l'outil qui vous
permettra de filtrer les lignes selon leur contenu.
