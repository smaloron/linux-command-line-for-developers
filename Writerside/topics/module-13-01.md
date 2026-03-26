# Partie 1 — Archivage et compression

## Introduction

Avez-vous déjà essayé d'envoyer un dossier entier par email ?
La plupart des services refusent d'envoyer des dossiers directement :
vous devez d'abord les "zipper". Sur Linux, le processus est identique,
mais avec des outils bien plus puissants et flexibles.

L'**archivage** consiste à regrouper plusieurs fichiers et répertoires
en un seul fichier, en préservant la structure, les permissions et
les métadonnées. La **compression** réduit la taille d'un fichier en
encodant son contenu de manière plus compacte. Ces deux opérations
sont souvent combinées, mais elles restent conceptuellement distinctes.

En pratique, vous rencontrerez ces besoins dans des contextes très
concrets : créer une sauvegarde avant une mise à jour risquée, préparer
un artifact de déploiement, ou distribuer le code source d'un projet.
Maîtriser ces outils, c'est gagner en autonomie et en rigueur dans
la gestion de vos environnements.

---

### La commande `tar` — l'archiveur universel

Vous devez déployer une nouvelle version de votre application sur
cinq serveurs. Copier chaque fichier un par un prendrait une éternité,
et vous risqueriez d'en oublier. La solution : créer une archive
unique contenant tout ce dont vous avez besoin.

`tar` (Tape ARchive) est l'outil standard sur Linux pour créer et
manipuler des archives. Son nom vient d'une époque où les sauvegardes
étaient stockées sur des bandes magnétiques. Aujourd'hui, il crée
des fichiers `.tar` sur disque.

La syntaxe de base de `tar` s'articule autour de quelques options
clés que vous utiliserez systématiquement :

- `-c` (create) : créer une nouvelle archive
- `-x` (extract) : extraire le contenu d'une archive
- `-t` (list) : lister le contenu sans extraire
- `-v` (verbose) : afficher les fichiers traités
- `-f` (file) : spécifier le nom du fichier archive
- `-z` : activer la compression gzip (extension `.tar.gz` ou `.tgz`)
- `-j` : activer la compression bzip2 (extension `.tar.bz2`)
- `-J` : activer la compression xz (extension `.tar.xz`)

```bash
# Créer une archive simple (sans compression)
tar -cvf archive.tar repertoire/

# Créer une archive avec compression gzip (la plus courante)
tar -czvf archive.tar.gz repertoire/

# Créer une archive avec compression bzip2 (meilleure compression)
tar -cjvf archive.tar.bz2 repertoire/

# Créer une archive avec compression xz (compression maximale)
tar -cJvf archive.tar.xz repertoire/

# Lister le contenu d'une archive sans l'extraire
tar -tvf archive.tar.gz

# Extraire dans le répertoire courant
tar -xzvf archive.tar.gz

# Extraire dans un répertoire spécifique
tar -xzvf archive.tar.gz -C /destination/

# Extraire un seul fichier de l'archive
tar -xzvf archive.tar.gz repertoire/config/app.conf
```

Un point important : `tar` préserve la structure des chemins. Si vous
archivez `./monprojet/`, l'extraction recréera `monprojet/` avec toute
son arborescence. Cela évite les mauvaises surprises lors de la
restauration.

```bash
# Archiver plusieurs répertoires et fichiers à la fois
tar -czvf backup.tar.gz src/ config/ README.md

# Exclure des fichiers ou dossiers de l'archive
tar -czvf projet.tar.gz monprojet/ \
    --exclude="monprojet/node_modules" \
    --exclude="monprojet/.git" \
    --exclude="*.log"

# Archiver uniquement les fichiers modifiés récemment
tar -czvf recent.tar.gz \
    --newer="2024-01-01" monprojet/
```

Le diagramme suivant illustre le flux d'archivage et d'extraction :

```mermaid
graph TD
    A[Répertoire source<br/>fichier1.txt<br/>fichier2.js<br/>config/] --> B[tar -czvf]
    B --> C[archive.tar.gz]
    C --> D[tar -xzvf]
    D --> E[Répertoire restauré<br/>fichier1.txt<br/>fichier2.js<br/>config/]

    style A fill:#e8f4f8
    style C fill:#ffd700
    style E fill:#e8f4f8
```

#### Exemple pratique — Sauvegarder un projet {id="exemple-pratique-1"}

Voici un scénario réaliste : vous êtes sur le point de faire une
refactorisation importante de votre projet. Vous voulez créer une
sauvegarde datée avant de commencer.

```bash
# Se placer dans le répertoire parent du projet
cd /home/deploy/applications

# Créer une sauvegarde datée avec le nom du projet
DATE=$(date +%Y%m%d-%H%M%S)
tar -czvf "monapp-backup-${DATE}.tar.gz" monapp/ \
    --exclude="monapp/node_modules" \
    --exclude="monapp/.git" \
    --exclude="monapp/dist"

# Vérifier que l'archive est correcte
tar -tvf "monapp-backup-${DATE}.tar.gz" | head -20

# Afficher la taille de l'archive
du -sh "monapp-backup-${DATE}.tar.gz"
```

Résultat attendu : vous disposez d'un fichier `.tar.gz` daté, léger
(sans `node_modules`), que vous pouvez stocker ou transférer.

#### Exercice 1

Vous travaillez sur un projet web dont la structure est la suivante :

```
webapp/
├── src/
│   ├── index.js
│   └── utils.js
├── public/
│   └── index.html
├── node_modules/    (lourd, à exclure)
├── .env             (sensible, à exclure)
├── package.json
└── README.md
```

Écrivez la commande `tar` qui :

1. Crée une archive compressée en gzip nommée `webapp-v1.0.tar.gz`
2. Inclut tout le projet sauf `node_modules/` et `.env`
3. Affiche les fichiers traités pendant l'archivage

##### Correction exercice 1 {collapsible="true"}

```bash
tar -czvf webapp-v1.0.tar.gz webapp/ \
    --exclude="webapp/node_modules" \
    --exclude="webapp/.env"
```

**Explications :**

- `-c` : crée une nouvelle archive
- `-z` : applique la compression gzip
- `-v` : affiche chaque fichier traité (verbose)
- `-f webapp-v1.0.tar.gz` : nomme l'archive
- `webapp/` : le répertoire source à archiver
- `--exclude` : exclut des chemins précis ; notez que le chemin doit
  commencer par le nom du répertoire source, exactement comme il
  apparaît dans la commande

Pour vérifier le contenu :

```bash
tar -tvf webapp-v1.0.tar.gz
```

Vous devriez voir les fichiers sans `node_modules` ni `.env`.

---

### Les outils de compression — `gzip`, `bzip2`, `xz`, `zip`

Vous avez un fichier de log de 500 Mo à archiver. Quel algorithme
de compression choisir ? Vitesse, taux de compression, compatibilité :
chaque outil a ses forces et ses cas d'usage.

Linux propose plusieurs algorithmes de compression. Chacun offre un
compromis différent entre vitesse et taux de compression :

**`gzip`** est le plus courant et le plus rapide. Il est disponible
sur tous les systèmes Unix, et son ratio vitesse/compression est
excellent pour un usage quotidien.

**`bzip2`** offre une meilleure compression que gzip, au prix d'une
vitesse inférieure. Il est utile quand la taille finale importe plus
que le temps de traitement.

**`xz`** est le plus efficace en compression, mais aussi le plus lent.
Il est utilisé pour les distributions de logiciels où chaque mégaoctet
compte.

**`zip`** est le format universel, compatible avec Windows, macOS et
Linux. Indispensable quand vous échangez des archives avec des
utilisateurs non-Linux.

```bash
# --- gzip ---
# Compresser un fichier (remplace l'original par fichier.gz)
gzip rapport.log

# Décompresser
gunzip rapport.log.gz

# Garder l'original lors de la compression
gzip -k rapport.log

# Voir le taux de compression
gzip -v rapport.log

# --- bzip2 ---
# Compresser (produit fichier.bz2)
bzip2 rapport.log

# Décompresser
bunzip2 rapport.log.bz2

# --- xz ---
# Compresser avec xz (produit fichier.xz)
xz rapport.log

# Décompresser
xz -d rapport.log.xz

# Niveau de compression (1=rapide, 9=maximum)
xz -9 rapport.log

# --- zip ---
# Créer une archive zip
zip archive.zip fichier1.txt fichier2.txt

# Archiver un répertoire entier
zip -r archive.zip repertoire/

# Extraire une archive zip
unzip archive.zip

# Extraire dans un répertoire spécifique
unzip archive.zip -d /destination/

# Lister le contenu
unzip -l archive.zip
```

Le tableau comparatif suivant vous aidera à choisir :

```mermaid
graph LR
    A{Quel format choisir ?} --> B{Compatibilité<br/>Windows/macOS ?}
    B -->|Oui| C[zip]
    B -->|Non| D{Priorité ?}
    D -->|Vitesse| E[gzip<br/>.tar.gz]
    D -->|Compression<br/>équilibrée| F[bzip2<br/>.tar.bz2]
    D -->|Compression<br/>maximale| G[xz<br/>.tar.xz]

    style C fill:#90EE90
    style E fill:#87CEEB
    style F fill:#DDA0DD
    style G fill:#F0E68C
```

#### Exemple pratique — Comparer les algorithmes {id="exemple-pratique-2"}

Pour illustrer concrètement les différences, voici comment mesurer
l'efficacité de chaque algorithme sur un même fichier :

```bash
# Générer un fichier de test de 50 Mo
dd if=/dev/urandom bs=1M count=50 | \
    base64 > test_data.txt

# Comparer les taux et temps de compression
echo "Taille originale :"
du -sh test_data.txt

echo "--- gzip ---"
time gzip -k test_data.txt
du -sh test_data.txt.gz

echo "--- bzip2 ---"
time bzip2 -k test_data.txt
du -sh test_data.txt.bz2

echo "--- xz ---"
time xz -k test_data.txt
du -sh test_data.txt.xz

# Nettoyage
rm test_data.txt test_data.txt.gz \
   test_data.txt.bz2 test_data.txt.xz
```

En pratique, pour des fichiers de code source ou de configuration,
gzip réduit typiquement la taille de 60 à 80 %. Le gain de bzip2 ou
xz sur gzip est souvent marginal pour ces types de données.

#### Exercice 2

Un fichier de log nginx nommé `access.log` fait 200 Mo. Vous devez :

1. Compresser ce fichier avec `gzip` en conservant l'original
2. Afficher le taux de compression obtenu
3. Vérifier que le fichier compressé peut être décompressé
   correctement
4. Écrire la commande pour décompresser sans supprimer l'archive

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Compresser en conservant l'original (-k = keep)
gzip -k access.log

# 2. Afficher le taux de compression (-v = verbose)
gzip -v access.log
# Exemple de sortie :
# access.log: 78.3% -- replaced with access.log.gz

# 3. Tester l'intégrité de l'archive (-t = test)
gzip -t access.log.gz
echo "Archive valide : $?"
# 0 = pas d'erreur, l'archive est intègre

# 4. Décompresser sans supprimer l'archive (-k = keep)
gunzip -k access.log.gz
```

**Point clé :** Par défaut, `gzip` et `gunzip` suppriment le fichier
d'origine. L'option `-k` (keep) change ce comportement. Utilisez
toujours `-t` pour vérifier l'intégrité d'une archive avant de
supprimer l'original, surtout dans un contexte de backup.

---

### Inspecter et extraire partiellement une archive

Il arrive souvent qu'on ait besoin de récupérer un seul fichier dans
une archive sans tout extraire. Une archive de 2 Go pour récupérer
un seul fichier de configuration : ce serait inefficace de tout
décompresser.

```bash
# Lister le contenu d'une archive tar.gz
tar -tvf archive.tar.gz

# Rechercher un fichier spécifique dans l'archive
tar -tvf archive.tar.gz | grep "config"

# Extraire uniquement un fichier précis
tar -xzvf archive.tar.gz chemin/dans/archive/config.json

# Extraire tous les fichiers d'un répertoire précis
tar -xzvf archive.tar.gz monapp/src/

# Pour zip : extraire un seul fichier
unzip archive.zip config/app.conf
```

---

## Exercice final de partie

### Contexte

Vous êtes développeur dans une startup. Chaque soir, un script de
sauvegarde doit être exécuté pour archiver les données importantes
du serveur de production. Votre tech lead vous demande de préparer
ce script manuellement pour en comprendre chaque étape.

### Consigne

L'arborescence du serveur est la suivante :

```
/var/www/
├── myapp/
│   ├── src/
│   ├── config/
│   │   ├── app.conf
│   │   └── database.conf
│   ├── node_modules/
│   └── logs/
│       ├── access.log
│       └── error.log
└── static/
    ├── images/
    └── css/
```

Vous devez :

1. Créer une archive compressée (gzip) de `/var/www/myapp/` en
   excluant `node_modules/` et les fichiers `.log`
2. Nommer l'archive avec la date du jour au format `myapp-YYYYMMDD.tar.gz`
3. Lister le contenu de l'archive créée pour vérification
4. Afficher la taille de l'archive finale
5. Créer une seconde archive de `/var/www/static/` au format `.zip`
   pour partage avec l'équipe design (Windows)

Écrivez toutes les commandes nécessaires, avec des commentaires
expliquant chaque étape.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# Script de sauvegarde manuelle - production

# 1. Construire le nom de l'archive avec la date du jour
DATE=$(date +%Y%m%d)
ARCHIVE_NAME="myapp-${DATE}.tar.gz"

echo "=== Création de la sauvegarde : ${ARCHIVE_NAME} ==="

# 2. Créer l'archive compressée en excluant node_modules et les logs
tar -czvf "${ARCHIVE_NAME}" /var/www/myapp/ \
    --exclude="/var/www/myapp/node_modules" \
    --exclude="*.log"

# 3. Lister le contenu pour vérification
echo ""
echo "=== Contenu de l'archive ==="
tar -tvf "${ARCHIVE_NAME}"

# 4. Afficher la taille de l'archive
echo ""
echo "=== Taille de l'archive ==="
du -sh "${ARCHIVE_NAME}"

# 5. Créer l'archive ZIP pour l'équipe design
echo ""
echo "=== Création de l'archive ZIP pour l'équipe design ==="
zip -r "static-${DATE}.zip" /var/www/static/

echo ""
echo "=== Récapitulatif des archives créées ==="
ls -lh "${ARCHIVE_NAME}" "static-${DATE}.zip"
```

**Points d'attention :**

- Les chemins dans `--exclude` doivent correspondre exactement au
  chemin tel qu'il sera stocké dans l'archive. Quand on archive
  `/var/www/myapp/`, les fichiers sont stockés avec ce chemin complet.
  Testez toujours avec `tar -tvf` après création.

- `*.log` dans `--exclude` fonctionne comme un pattern global : il
  exclut tout fichier se terminant par `.log` quel que soit son
  emplacement dans l'arborescence.

- Pour les scripts de production, ajoutez toujours un `set -e` en
  début de script pour qu'il s'arrête en cas d'erreur.

---

## Conclusion de la partie

Vous maîtrisez maintenant les fondamentaux de l'archivage et de la
compression sous Linux. `tar` est votre couteau suisse pour regrouper
des arborescences entières en un seul fichier, tandis que `gzip`,
`bzip2`, `xz` et `zip` vous offrent des niveaux de compression adaptés
à chaque situation.

La règle d'or : utilisez `gzip` pour la vitesse au quotidien,
`bzip2` ou `xz` pour les distributions et sauvegardes de long terme,
et `zip` dès que vous interagissez avec des utilisateurs Windows.

Dans la partie suivante, vous apprendrez à transférer ces archives
vers des serveurs distants de manière sécurisée et efficace, en
combinant ces outils avec `scp` et `rsync`.
