# Partie 1 — Créer, copier, déplacer et supprimer

## Introduction

Vous disposez d'un bureau. Pour travailler efficacement, vous avez besoin
de créer des dossiers pour ranger vos projets, de prendre des photocopies
de documents importants, de déplacer des dossiers d'une armoire à une
autre, et parfois de jeter ce qui ne sert plus à la déchiqueteuse.
Ces quatre opérations fondamentales — créer, copier, déplacer, supprimer
— sont le quotidien de la gestion de fichiers sous Linux.

Ce qui change par rapport au bureau physique, c'est la puissance des
outils à votre disposition. Créer cinquante sous-répertoires organisés
hiérarchiquement prend deux secondes. Copier dix mille fichiers en
conservant leurs métadonnées, c'est une option de commande. Et la grande
particularité du terminal : la suppression est définitive. Pas de
corbeille. Pas de "annuler". C'est pourquoi vous apprendrez ici non
seulement comment faire ces opérations, mais comment les faire en
sécurité.

### Créer des fichiers et des répertoires

Avez-vous déjà dû créer manuellement une dizaine de répertoires pour
structurer un nouveau projet ? `src`, `tests`, `docs`, `config`,
`scripts`, `assets`... Et pour chacun, vous ouvrez le gestionnaire de
fichiers, vous faites clic droit, nouveau dossier, vous tapez le nom.
Six fois. Puis vous recommencez pour les sous-répertoires.

Avec le terminal, c'est une seule commande.

#### La commande `mkdir`

`mkdir` (make directory) crée un ou plusieurs répertoires. Dans sa forme
la plus simple, elle prend un nom de répertoire en argument.

```bash
# Créer un répertoire simple
mkdir mon-projet

# Créer plusieurs répertoires en une seule commande
mkdir src tests docs config

# Créer une hiérarchie complète avec -p (parents)
# Sans -p, si src/ n'existe pas, la commande échoue
mkdir -p src/components tests/unit docs/api
```

L'option `-p` est particulièrement utile : elle crée tous les répertoires
intermédiaires manquants sans produire d'erreur si le répertoire existe
déjà. C'est l'option que vous utiliserez presque toujours dans vos
scripts.

L'expansion des accolades (que vous découvrirez en détail dans la
partie 3) se combine magnifiquement avec `mkdir` pour créer des
structures complexes en une seule commande :

```bash
# Créer toute la structure d'un projet en une ligne
mkdir -p projet/{src/{components,services,utils},\
tests/{unit,integration},docs,config,.github/workflows}
```

Cette commande crée instantanément l'arborescence suivante :

```
projet/
├── src/
│   ├── components/
│   ├── services/
│   └── utils/
├── tests/
│   ├── unit/
│   └── integration/
├── docs/
├── config/
└── .github/
    └── workflows/
```

#### La commande `touch`

`touch` a un usage primaire surprenant : elle est conçue pour mettre à
jour les dates d'accès et de modification d'un fichier. Mais sa
conséquence secondaire la rend indispensable : si le fichier n'existe
pas, elle le crée vide.

```bash
# Créer un fichier vide
touch README.md

# Créer plusieurs fichiers en une fois
touch .gitignore .env.example Makefile

# Mettre à jour la date de modification (fichier existant)
touch fichier-existant.txt
```

<note>
En développement, `touch` sert principalement à créer des fichiers
vides — des placeholders, des fichiers de configuration vides à remplir
plus tard, ou des fichiers que des outils s'attendent à trouver.
</note>

#### Exemple pratique {id="exemple-pratique-creer"}

Initialisons la structure complète d'un projet Node.js :

```bash
# Créer le répertoire du projet et s'y placer
mkdir my-api && cd my-api

# Créer toute la structure
mkdir -p src/{routes,controllers,models,middleware,utils} \
         tests/{unit,integration,fixtures}               \
         config                                          \
         docs

# Créer les fichiers de base
touch src/index.js                    \
      src/routes/index.js             \
      config/default.json             \
      .gitignore                      \
      .env.example                    \
      README.md                       \
      package.json

# Vérifier la structure créée
tree -L 3
```

#### Exercice 1

Vous démarrez un projet Python pour une API REST. Créez en une seule
séquence de commandes la structure suivante :

```
todo-api/
├── app/
│   ├── routes/
│   ├── models/
│   └── services/
├── tests/
├── migrations/
├── requirements.txt
└── README.md
```

Vérifiez ensuite votre résultat avec `tree`.

##### Correction exercice 1 {collapsible="true"}

```bash
# Créer la structure de répertoires avec -p pour les imbriqués
mkdir -p todo-api/app/{routes,models,services} \
         todo-api/tests                         \
         todo-api/migrations

# Créer les fichiers à la racine du projet
touch todo-api/requirements.txt todo-api/README.md

# Vérifier
tree todo-api
```

Vous auriez aussi pu vous déplacer dans le répertoire d'abord :

```bash
mkdir todo-api
cd todo-api
mkdir -p app/{routes,models,services} tests migrations
touch requirements.txt README.md
tree
```

Les deux approches sont correctes. En pratique, la seconde est plus
lisible quand la structure est complexe.

---

### Copier des fichiers et des répertoires

Vous avez une configuration Nginx qui fonctionne en développement et
vous voulez en créer une variante pour la production, en gardant
l'originale intacte. Vous avez un fichier `.env.example` que vous voulez
copier en `.env` pour commencer à le remplir. Vous voulez sauvegarder
un répertoire entier avant d'y faire des modifications risquées.

Dans tous ces cas, la commande `cp` (copy) est votre alliée.

#### La commande `cp`

```bash
# Copier un fichier
cp source.txt destination.txt

# Copier un fichier dans un répertoire (garde le même nom)
cp config.json backup/

# Copier en renommant
cp .env.example .env

# Copier un répertoire entier (-r pour récursif)
cp -r src/ src-backup/

# Options utiles
cp -i source.txt dest.txt   # -i : demande confirmation si dest existe
cp -v source.txt dest.txt   # -v : verbose, affiche ce qui est copié
cp -p source.txt dest.txt   # -p : préserve permissions et dates
cp -a source/ dest/         # -a : archive (équivalent -rp + liens)
```

L'option `-r` (ou `--recursive`) est obligatoire pour copier des
répertoires. Sans elle, `cp` refusera de copier un répertoire.

L'option `-a` est la plus complète : elle copie récursivement, préserve
tous les attributs (permissions, propriétaire, dates) et conserve les
liens symboliques. C'est celle à utiliser pour les sauvegardes.

```bash
# Sauvegarde complète d'un répertoire de config avant modification
cp -a /etc/nginx/ /etc/nginx.backup/

# Copier plusieurs fichiers dans un répertoire
cp *.js dist/
cp config.dev.json config.prod.json config/
```

<warning>
Si le fichier de destination existe déjà, `cp` l'écrase sans prévenir
par défaut. Utilisez `-i` (interactive) pour qu'il demande une
confirmation. C'est une bonne habitude à prendre quand vous n'êtes pas
sûr de l'état de la destination.
</warning>

#### Exemple pratique {id="exemple-pratique-copier"}

Scénario réaliste : vous préparez un déploiement et devez copier les
artefacts de build vers un répertoire de distribution.

```bash
# Créer un répertoire de release avec horodatage
RELEASE_DIR="releases/$(date +%Y%m%d-%H%M%S)"
mkdir -p "$RELEASE_DIR"

# Copier les fichiers de build en préservant les attributs
cp -av dist/ "$RELEASE_DIR/"

# Copier les fichiers de configuration
cp -i config/production.json "$RELEASE_DIR/config.json"

echo "Release copiée dans $RELEASE_DIR"
```

#### Exercice 2

Vous avez un répertoire `templates/` contenant des fichiers de
configuration : `nginx.conf`, `supervisor.conf` et `cron.template`.
Vous devez :

1. Copier `nginx.conf` vers `/tmp/nginx.conf` en vous assurant de ne
   pas écraser un fichier existant
2. Copier tout le répertoire `templates/` vers `templates-backup/`
   en préservant les permissions et les dates

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Copie avec confirmation (-i) en cas d'existence
# Simulation : on crée d'abord le fichier source
mkdir -p templates
touch templates/nginx.conf templates/supervisor.conf \
      templates/cron.template

cp -i templates/nginx.conf /tmp/nginx.conf

# 2. Copie complète du répertoire avec préservation des attributs
cp -a templates/ templates-backup/

# Vérifier
ls -la templates-backup/
```

L'option `-a` est équivalente à `-rp --preserve=all` : elle copie
récursivement, préserve les permissions, les dates de modification et
les liens symboliques. C'est l'option de référence pour les sauvegardes.

---

### Déplacer et renommer des fichiers

Si `cp` est la photocopieuse, `mv` (move) est le déménageur. Il déplace
un fichier ou un répertoire d'un endroit à un autre. Et comme renommer
un fichier revient à le "déplacer" vers le même endroit avec un nouveau
nom, `mv` sert aussi à renommer.

#### La commande `mv`

```bash
# Renommer un fichier (même répertoire, nouveau nom)
mv ancien-nom.txt nouveau-nom.txt

# Déplacer un fichier dans un répertoire
mv rapport.pdf docs/

# Déplacer et renommer en même temps
mv draft-v2.md docs/rapport-final.md

# Déplacer un répertoire entier
mv src/ app/src/

# Options utiles
mv -i source dest   # demande confirmation si dest existe
mv -v source dest   # verbose

# Déplacer plusieurs fichiers dans un répertoire
mv *.log logs/
mv config.dev.json config.prod.json config/
```

Contrairement à `cp`, `mv` n'a pas besoin de `-r` pour les répertoires :
il déplace simplement l'entrée dans le système de fichiers, ce qui
fonctionne pour les fichiers comme pour les répertoires.

<note>
Sur le même système de fichiers, `mv` est instantané car il ne fait que
modifier les métadonnées (l'inode reste le même). Sur des systèmes de
fichiers différents (par exemple de `/home` vers `/mnt/external`), `mv`
doit copier puis supprimer, ce qui prend du temps proportionnel à la
taille.
</note>

#### Renommage en masse avec `rename`

Quand vous avez cent fichiers à renommer selon un pattern, `mv` en boucle
fonctionne mais la commande `rename` est plus élégante. Elle utilise des
expressions régulières Perl.

```bash
# Changer l'extension de tous les fichiers .txt en .md
rename 's/\.txt$/.md/' *.txt

# Mettre en minuscules
rename 's/[A-Z]/lc($&)/ge' *.txt

# Remplacer des espaces par des underscores
rename 's/ /_/g' *.txt
```

<warning>
Il existe deux versions de `rename` avec des syntaxes différentes.
La version Perl (montée ci-dessus) est celle d'Ubuntu/Debian.
Sur CentOS/RHEL, la syntaxe est différente. Vérifiez avec
`rename --version` ou `man rename`.
</warning>

#### Exemple pratique {id="exemple-pratique-mv"}

Scénario : vous récupérez des fichiers de logs exportés avec des noms
contenant des espaces et des majuscules, et vous devez les normaliser.

```bash
# Situation initiale : fichiers mal nommés
ls
# Application Log 2024-01.txt
# Application Log 2024-02.txt
# Error Report Jan.txt

# Remplacer les espaces par des tirets
rename 's/ /-/g' *.txt

# Mettre tout en minuscules
rename 'y/A-Z/a-z/' *.txt

# Résultat
ls
# application-log-2024-01.txt
# application-log-2024-02.txt
# error-report-jan.txt
```

---

### Supprimer des fichiers et des répertoires

<warning>
La suppression en ligne de commande Linux est définitive. Il n'y a
pas de corbeille, pas de "Ctrl+Z", pas de récupération possible dans
la plupart des cas. Prenez l'habitude de vérifier ce que vous allez
supprimer avant d'appuyer sur Entrée.
</warning>

La commande `rm` (remove) supprime des fichiers. La commande `rmdir`
supprime des répertoires vides.

#### La commande `rm`

```bash
# Supprimer un fichier
rm fichier.txt

# Supprimer plusieurs fichiers
rm fichier1.txt fichier2.txt fichier3.txt

# Supprimer avec confirmation pour chaque fichier (-i)
rm -i *.log

# Supprimer récursivement un répertoire et son contenu (-r)
rm -r ancien-projet/

# Forcer la suppression sans confirmation (-f)
# Utile dans les scripts pour éviter les erreurs sur fichiers inexistants
rm -f fichier-peut-etre-inexistant.tmp

# Combinaison la plus dangereuse : -rf
# A utiliser avec une EXTREME prudence
rm -rf build/
```

La combinaison `-rf` est puissante et dangereuse. Elle supprime
récursivement et sans aucune confirmation. C'est ce que vous utiliserez
pour nettoyer un répertoire `build/` ou `node_modules/` dans un script,
mais jamais à la légère en interactif.

#### La commande `rmdir`

`rmdir` ne supprime que les répertoires vides. C'est une protection
supplémentaire : si le répertoire contient encore des fichiers, la
commande échoue sans rien supprimer.

```bash
# Supprimer un répertoire vide
rmdir ancien-dossier/

# Supprimer une hiérarchie de répertoires vides
rmdir -p parent/enfant/petit-enfant/
```

#### Bonnes pratiques de suppression

Voici les réflexes à développer pour ne jamais avoir de mauvaise
surprise :

```bash
# 1. Lister avant de supprimer
ls *.log
# Vérifier que la liste est correcte
rm *.log

# 2. Utiliser -i pour une confirmation interactive
rm -i *.tmp

# 3. Tester avec echo avant d'agir
echo rm -r dossier-a-supprimer/
# Si la commande affichée est correcte, relancer sans echo

# 4. Pour rm -rf, vérifier le chemin absolu
echo "Suppression de : $(pwd)/build/"
rm -rf build/
```

<tip>
Une technique professionnelle : dans vos scripts, utilisez toujours
`rm -rf` sur des chemins définis par des variables, et vérifiez que
la variable n'est pas vide avant d'agir. Un `rm -rf $DIR/` où `DIR`
est vide devient `rm -rf /` — la catastrophe absolue.

```bash
# DANGEREUX si DIR est vide
rm -rf "$DIR/"

# SECURISE
if [ -n "$DIR" ] && [ -d "$DIR" ]; then
    rm -rf "$DIR/"
fi
```
</tip>

#### Exemple pratique {id="exemple-pratique-rm"}

Script de nettoyage d'un projet après un build :

```bash
#!/bin/bash
# Nettoyer les artefacts de build avec sécurité

set -euo pipefail

PROJECT_DIR="$(pwd)"

# Vérification de sécurité
if [ -z "$PROJECT_DIR" ]; then
    echo "Erreur : répertoire de projet indéfini" >&2
    exit 1
fi

echo "Nettoyage du projet dans : $PROJECT_DIR"

# Supprimer les répertoires de build connus
for dir in build dist .cache coverage; do
    if [ -d "$PROJECT_DIR/$dir" ]; then
        echo "Suppression de $dir/"
        rm -rf "$PROJECT_DIR/$dir"
    fi
done

# Supprimer les fichiers temporaires avec confirmation
find "$PROJECT_DIR" -name "*.tmp" -o -name "*.log" | \
    while read -r f; do
        rm -v "$f"
    done

echo "Nettoyage terminé."
```

#### Exercice 3

Vous avez travaillé sur un projet et vous devez nettoyer l'environnement
après un déploiement. Effectuez les opérations suivantes :

1. Créez (pour la simulation) les fichiers et répertoires suivants :
   `build/`, `dist/`, `rapport.log`, `debug.log`, `session.tmp`
2. Supprimez `rapport.log` avec une demande de confirmation
3. Supprimez `session.tmp` sans confirmation
4. Supprimez le répertoire `build/` et tout son contenu
5. Tentez de supprimer `dist/` avec `rmdir` — observez le comportement

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Créer les éléments de simulation
mkdir -p build/assets dist
touch rapport.log debug.log session.tmp
touch build/app.js build/assets/style.css
touch dist/bundle.min.js

# 2. Suppression avec confirmation
rm -i rapport.log
# Le shell demande : remove 'rapport.log'? -> taper y puis Entrée

# 3. Suppression sans confirmation
rm session.tmp

# 4. Suppression récursive du répertoire build/
rm -r build/

# 5. Tentative avec rmdir sur un répertoire non vide
rmdir dist/
# Résultat : rmdir: failed to remove 'dist/': Directory not empty
# rmdir refuse car dist/ contient bundle.min.js

# Pour supprimer dist/, il faut utiliser rm -r
rm -r dist/
```

L'échec de `rmdir` est un comportement de sécurité précieux : il vous
protège de supprimer accidentellement un répertoire qui contient encore
des fichiers importants.

---

## Exercice final

Vous êtes développeur dans une équipe qui maintient plusieurs
microservices. On vous demande de préparer l'environnement de
développement local pour un nouveau développeur qui rejoint l'équipe.

Écrivez une séquence de commandes qui effectue les opérations suivantes :

1. Crée la structure de répertoires du workspace :

```
workspace/
├── services/
│   ├── api-gateway/
│   ├── auth-service/
│   └── notification-service/
├── shared/
│   ├── libs/
│   └── configs/
└── scripts/
```

2. Pour chaque service, crée les fichiers suivants :
   `.env.example`, `README.md`, `Dockerfile`

3. Copie un fichier `shared/configs/base.env` (que vous créerez) dans
   chaque service sous le nom `.env`

4. Déplace le fichier `shared/configs/base.env` vers
   `shared/configs/base.env.template`

5. Supprime les fichiers `Dockerfile` des services `auth-service` et
   `notification-service` (avec confirmation)

### Correction exercice final {collapsible="true"}

```bash
# 1. Créer la structure de répertoires
mkdir -p workspace/services/{api-gateway,auth-service,\
notification-service} \
         workspace/shared/{libs,configs} \
         workspace/scripts

cd workspace

# 2. Créer les fichiers dans chaque service
for service in services/api-gateway \
               services/auth-service \
               services/notification-service; do
    touch "$service/.env.example" \
          "$service/README.md"    \
          "$service/Dockerfile"
done

# 3. Créer le fichier de config de base
cat > shared/configs/base.env << 'EOF'
NODE_ENV=development
LOG_LEVEL=debug
DB_HOST=localhost
DB_PORT=5432
EOF

# Copier base.env dans chaque service sous le nom .env
for service in services/api-gateway \
               services/auth-service \
               services/notification-service; do
    cp shared/configs/base.env "$service/.env"
done

# 4. Renommer base.env en base.env.template
mv shared/configs/base.env shared/configs/base.env.template

# 5. Supprimer les Dockerfile de auth et notification avec confirmation
rm -i services/auth-service/Dockerfile \
      services/notification-service/Dockerfile

# Vérifier le résultat
tree workspace/
```

Ce script illustre plusieurs points importants : la boucle `for` pour
éviter de répéter les mêmes opérations, la substitution de commandes
avec `$()`, et l'utilisation d'un here document (`<< 'EOF'`) pour créer
un fichier avec du contenu.

## Conclusion de la partie

Vous maîtrisez maintenant les quatre opérations fondamentales de la
gestion de fichiers sous Linux. La commande `mkdir -p` avec l'expansion
des accolades vous permet de créer des structures de projet complexes en
une ligne. La commande `cp` avec ses options vous offre un contrôle
précis sur la façon dont les fichiers sont copiés. La commande `mv` sert
aussi bien à déplacer qu'à renommer, et son équivalent `rename` gère
les renommages en masse. Enfin, `rm` et `rmdir` suppriment des fichiers
et répertoires, avec la règle d'or : toujours vérifier avant d'agir,
car la suppression est définitive.

Ces commandes sont la base sur laquelle vous construirez des scripts
plus complexes. Dans la partie suivante, vous découvrirez les liens
symboliques — un mécanisme puissant pour partager des fichiers sans les
dupliquer — et la commande `find`, qui vous permettra de localiser et
d'agir sur des fichiers selon des critères précis dans des arborescences
complexes.
