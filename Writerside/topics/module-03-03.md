# Partie 3 — Le globbing : sélectionner des fichiers par pattern

## Introduction

Imaginez que vous devez distribuer des enveloppes dans un immeuble.
Vous pourriez frapper à chaque porte et demander qui habite là, ou bien
utiliser la liste des boîtes aux lettres pour cibler directement tous
les appartements du 3e étage, ou tous les noms commençant par "D". Le
globbing, c'est cette capacité à cibler des ensembles de fichiers en
décrivant leur forme plutôt qu'en les nommant un par un.

Le terme "globbing" vient de "global" — l'idée de sélectionner globalement
un ensemble de fichiers correspondant à un pattern. C'est le shell
lui-même qui effectue cette expansion, avant même d'appeler la commande.
Quand vous tapez `ls *.txt`, le shell remplace `*.txt` par la liste de
tous les fichiers correspondants, puis passe cette liste à `ls`. La
commande `ls` ne voit jamais le `*` — elle reçoit directement la liste
des fichiers.

Cette distinction est importante : le globbing s'applique à n'importe
quelle commande sans configuration particulière. `cp *.json backup/`,
`rm *.tmp`, `grep -l TODO src/**/*.py` — dans tous ces cas, c'est le
shell qui fait le travail de sélection.

### Les wildcards de base

#### L'astérisque `*`

L'astérisque correspond à n'importe quelle séquence de caractères
(y compris une séquence vide), sauf les fichiers cachés et le
séparateur de chemin `/`.

```bash
# Tous les fichiers .txt dans le répertoire courant
ls *.txt

# Tous les fichiers commençant par "rapport"
ls rapport*

# Tous les fichiers contenant "config" dans leur nom
ls *config*

# Tous les fichiers sans extension
ls *.*    # avec extension
ls !(*.*) # sans extension (avec extglob activé)

# Dans des sous-répertoires
cp src/*.js dist/       # tous les .js de src/ vers dist/
rm logs/*.log           # tous les .log dans logs/
```

<warning>
L'astérisque ne développe PAS les fichiers cachés (ceux dont le nom
commence par `.`). Pour inclure les fichiers cachés, utilisez `.*`
ou activez l'option `dotglob` du shell (`shopt -s dotglob` sous bash).

```bash
ls *           # ne liste PAS .env, .gitignore, etc.
ls .* *        # liste tous les fichiers, cachés inclus
ls -a          # option de ls pour voir les fichiers cachés
```
</warning>

#### Le point d'interrogation `?`

Le `?` correspond à exactement un caractère quelconque.

```bash
# Tous les fichiers dont le nom est exactement un caractère suivi de .txt
ls ?.txt
# Correspond à : a.txt, b.txt, 1.txt, mais pas ab.txt

# Fichiers avec un numéro de version sur un seul chiffre
ls app_v?.js
# Correspond à : app_v1.js, app_v2.js, mais pas app_v10.js

# Combinaison avec *
ls test?.*.py
# Correspond à : test1.unit.py, test2.integration.py, etc.
```

#### Les classes de caractères `[...]`

Les crochets permettent de spécifier un ensemble de caractères acceptés
pour une position dans le nom.

```bash
# Un caractère parmi a, b ou c
ls [abc]*.txt
# Correspond à : apple.txt, banana.txt, cat.txt

# Une plage de caractères (ordre ASCII)
ls [a-z]*.py     # commence par une lettre minuscule
ls [A-Z]*.java   # commence par une majuscule
ls [0-9]*.log    # commence par un chiffre

# Combiner des plages
ls [a-zA-Z]*.sh  # commence par n'importe quelle lettre

# Négation avec ^ : tout SAUF les caractères listés
ls [^0-9]*.txt   # ne commence PAS par un chiffre

# Exemple pratique : fichiers de config numérotés
ls config[0-9][0-9].yml
# Correspond à : config01.yml, config42.yml, mais pas config.yml
```

#### L'expansion des accolades `{...}` {id="expansion-accolades"}

Les accolades ne sont pas à proprement parler du globbing (elles
s'appliquent même si les fichiers n'existent pas), mais elles font
partie de l'arsenal de sélection du shell. Elles génèrent des
combinaisons de chaînes.

```bash
# Lister des alternatives séparées par des virgules
echo file.{js,ts,jsx,tsx}
# Affiche : file.js file.ts file.jsx file.tsx

# Copier vers plusieurs destinations
cp config.json {backup,archive}/

# Créer plusieurs fichiers en une commande
touch test_{unit,integration,e2e}.py

# Créer une structure de répertoires
mkdir -p projet/{src/{app,lib,test},docs,scripts}

# Séquences numériques
echo rapport_{01..12}.pdf
# Affiche : rapport_01.pdf rapport_02.pdf ... rapport_12.pdf

touch session_{001..100}.log

# Séquences alphabétiques
echo {a..z}.conf

# Combinaison avec d'autres patterns
cp src/{components,services}/**/*.{ts,tsx} dist/
```

### Patterns avancés avec `extglob`

Bash supporte des patterns étendus, activables avec `shopt -s extglob`.
Ces patterns sont plus expressifs et proches des expressions régulières.

```bash
# Activer les patterns étendus
shopt -s extglob

# ?(pattern) : zéro ou une occurrence
ls file?(s).txt       # file.txt ou files.txt

# *(pattern) : zéro ou plusieurs occurrences
ls *(backup).conf     # .conf, backup.conf, backupbackup.conf

# +(pattern) : une ou plusieurs occurrences
ls +(src|lib)*.js     # src.js, lib.js, srcsrc.js, srclib.js...

# @(pattern) : exactement une occurrence (comme les alternatives)
ls @(test|spec)_*.py  # test_xxx.py ou spec_xxx.py

# !(pattern) : tout sauf ce pattern
ls !(node_modules|.git)     # tout sauf ces deux
ls !(*.min).js               # .js mais pas les .min.js
```

### Le globstar `**`

Avec `shopt -s globstar` activé, `**` correspond à n'importe quel chemin,
y compris sur plusieurs niveaux de répertoires.

```bash
# Activer le globstar
shopt -s globstar

# Tous les fichiers .js dans tous les sous-répertoires
ls **/*.js

# Tous les fichiers de test
ls **/test_*.py
ls **/*_test.go

# Tous les fichiers README
ls **/README.md

# Copier tous les .ts dans un répertoire de destination
cp **/*.ts dist/

# Compter tous les fichiers Python du projet
ls **/*.py | wc -l
```

<note>
Le `**` de bash (`shopt -s globstar`) est différent du `**` utilisé
par `find`. Dans les scripts de production, `find` est souvent préférable
car son comportement est plus prévisible et contrôlable (notamment pour
éviter de suivre les liens symboliques ou traverser des frontières de
systèmes de fichiers).
</note>

#### Exemple pratique {id="exemple-pratique-globbing"}

Scénario : un projet front-end avec de nombreux types de fichiers à gérer.

```bash
# Activer les options utiles
shopt -s globstar extglob

# Lister tous les fichiers source (sans les minifiés et les maps)
ls src/**/*.!(min.js|js.map)

# Copier tous les assets (images, fonts) vers le dossier de build
cp -r public/**/*.{png,jpg,svg,woff,woff2} build/assets/

# Supprimer tous les fichiers générés automatiquement
rm **/*.{pyc,pyo,pycache}
rm -rf **/__pycache__/

# Formatter tous les fichiers TypeScript (avec un formateur)
prettier --write **/*.{ts,tsx}

# Lancer les tests sur tous les fichiers de spec
jest **/!(node_modules)/**/*.spec.ts

# Chercher les TODO dans tous les fichiers source
grep -rn "TODO\|FIXME" src/**/*.{ts,tsx,js,jsx}
```

#### Exercice 1

Vous avez un répertoire de logs avec la structure suivante :

```
logs/
├── app-2024-01-15.log
├── app-2024-01-16.log
├── app-2024-02-01.log
├── error-2024-01-15.log
├── error-2024-01-16.log
├── access-2024-01-15.log
├── debug.log
└── app.log.gz
```

Écrivez les commandes globbing pour :

1. Lister uniquement les fichiers de log d'application (commençant
   par `app-`) avec une date dans leur nom
2. Lister tous les fichiers de log de janvier 2024
3. Lister tous les fichiers sauf le `.gz` et le `debug.log`

##### Correction exercice 1 {collapsible="true"}

```bash
# Simulation de l'environnement
mkdir -p /tmp/logs
touch /tmp/logs/app-2024-01-15.log   \
      /tmp/logs/app-2024-01-16.log   \
      /tmp/logs/app-2024-02-01.log   \
      /tmp/logs/error-2024-01-15.log \
      /tmp/logs/error-2024-01-16.log \
      /tmp/logs/access-2024-01-15.log \
      /tmp/logs/debug.log             \
      /tmp/logs/app.log.gz
cd /tmp/logs

# 1. Fichiers app- avec une date (format app-YYYY-MM-DD.log)
ls app-[0-9][0-9][0-9][0-9]-[0-9][0-9]-[0-9][0-9].log

# 2. Tous les logs de janvier 2024 (pattern : *-2024-01-*.log)
ls *-2024-01-*.log

# 3. Tous sauf .gz et debug.log (avec extglob)
shopt -s extglob
ls !(*.gz|debug.log)

# Alternative sans extglob : deux commandes find
find . -name "*.log" \
       -not -name "*.gz" \
       -not -name "debug.log"
```

---

### Bonnes pratiques et pièges courants

#### Tester avant d'agir

La règle d'or du globbing : toujours vérifier ce que le pattern sélectionne
avant d'effectuer une opération destructrice.

```bash
# Mauvaise approche : supprimer directement
rm -rf *.bak          # Dangereux si vous êtes dans le mauvais répertoire

# Bonne approche : lister d'abord
ls *.bak              # Vérifier ce qui sera supprimé
rm -rf *.bak          # Agir en connaissance de cause

# Encore mieux : echo rm
echo rm -rf *.bak     # Voir la commande sans l'exécuter
rm -rf *.bak          # Exécuter seulement si correct
```

#### Le cas du répertoire vide (null glob)

Par défaut, si un pattern ne correspond à aucun fichier, bash passe
le pattern littéral à la commande (ce qui peut provoquer des erreurs).

```bash
# Si aucun .txt n'existe, bash passe "*.txt" littéralement à ls
ls *.txt
# ls: cannot access '*.txt': No such file or directory

# Solution : activer nullglob pour ignorer les patterns sans correspondance
shopt -s nullglob
ls *.txt   # Ne produit aucune erreur si aucun fichier ne correspond

# Pour vérifier avant d'agir
files=(*.log)   # Tableau des fichiers correspondants
if [ ${#files[@]} -gt 0 ]; then
    rm "${files[@]}"
fi
```

#### Protéger les patterns pour `find` et autres commandes

```bash
# MAUVAIS : le shell développe *.js avant de passer à find
find . -name *.js

# BON : les guillemets transmettent le pattern à find
find . -name "*.js"

# De même avec grep
grep -r "pattern" *.txt        # OK : le shell liste les .txt du dossier courant
grep -r "pattern" --include="*.txt" .  # Différent : grep cherche dans tous les .txt
```

#### Exercice 2

Vous avez un projet avec des fichiers épars et devez organiser votre
espace de travail. Effectuez les opérations suivantes en utilisant le
globbing :

1. Créez les fichiers de simulation suivants dans un répertoire temporaire :
   `main.py`, `utils.py`, `test_main.py`, `test_utils.py`,
   `config.json`, `config.dev.json`, `config.prod.json`,
   `README.md`, `.gitignore`, `requirements.txt`

2. Listez uniquement les fichiers de test (commençant par `test_`)

3. Listez tous les fichiers de configuration JSON

4. Copiez tous les fichiers Python (`.py`) dans un sous-répertoire `src/`

5. Copiez tous les fichiers de config JSON dans un sous-répertoire
   `config/`

6. Affichez le nombre de fichiers Markdown dans le répertoire

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Créer l'environnement de simulation
mkdir -p /tmp/projet-test
cd /tmp/projet-test
touch main.py utils.py test_main.py test_utils.py \
      config.json config.dev.json config.prod.json \
      README.md .gitignore requirements.txt

# 2. Lister les fichiers de test
ls test_*.py

# 3. Lister les configs JSON
ls *.json
# ou plus précis :
ls config*.json

# 4. Copier les .py dans src/
mkdir -p src
cp *.py src/

# 5. Copier les configs JSON dans config/
mkdir -p config
cp *.json config/

# 6. Compter les fichiers Markdown
ls *.md | wc -l
# Résultat attendu : 1 (README.md)

# Vérifier le résultat final
echo "=== Structure finale ==="
ls -la
echo ""
echo "=== Contenu de src/ ==="
ls src/
echo ""
echo "=== Contenu de config/ ==="
ls config/
```

---

## Exercice final

Vous êtes responsable du nettoyage et de la réorganisation d'un projet
hérité. Le projet contient un mélange de fichiers sources, de fichiers
générés automatiquement, de logs et de sauvegardes accumulées au fil
des mois.

Vous devez :

1. Créer la simulation du projet avec la structure et les fichiers
   fournis ci-dessous
2. Archiver tous les fichiers de sauvegarde (`*.bak`, `*~`, `*.old`)
   dans un répertoire `archive/`
3. Supprimer tous les fichiers temporaires et générés
   (`*.pyc`, `*.tmp`, `__pycache__/`)
4. Organiser les logs : copier les logs de janvier (`*-01-*.log`) dans
   `logs/janvier/` et les logs de février dans `logs/fevrier/`
5. Compter le nombre de fichiers source Python (`.py`, hors tests et
   hors `__pycache__`)

**Fichiers à créer pour la simulation** :

```
app.py, utils.py, app.pyc, utils.pyc
app.py.bak, utils.py~, config.old
app.log, server-2024-01-10.log, server-2024-01-25.log
server-2024-02-05.log, server-2024-02-18.log
data.tmp, session.tmp
test_app.py, test_utils.py
__pycache__/  (répertoire)
```

### Correction exercice final {collapsible="true"}

```bash
# === CRÉATION DE L'ENVIRONNEMENT ===
mkdir -p /tmp/projet-herite/__pycache__
cd /tmp/projet-herite

touch app.py utils.py app.pyc utils.pyc   \
      app.py.bak utils.py~ config.old     \
      app.log                              \
      server-2024-01-10.log               \
      server-2024-01-25.log               \
      server-2024-02-05.log               \
      server-2024-02-18.log               \
      data.tmp session.tmp                \
      test_app.py test_utils.py

echo "Contenu initial :"
ls -la

echo ""
echo "=== DÉBUT DU NETTOYAGE ==="

# 1. Archiver les sauvegardes
mkdir -p archive

# Fichiers .bak
if ls *.bak 2>/dev/null | grep -q .; then
    cp *.bak archive/
    rm *.bak
fi

# Fichiers se terminant par ~
for f in *~; do
    [ -f "$f" ] && mv -v "$f" archive/
done

# Fichiers .old
if ls *.old 2>/dev/null | grep -q .; then
    mv -v *.old archive/
fi

echo "Archive créée :"
ls archive/

# 2. Supprimer les fichiers temporaires et générés
rm -v *.pyc *.tmp 2>/dev/null || true
rm -rf __pycache__/
echo "Fichiers temporaires supprimés."

# 3. Organiser les logs
mkdir -p logs/janvier logs/fevrier

# Logs de janvier (pattern : *-2024-01-*.log)
if ls *-2024-01-*.log 2>/dev/null | grep -q .; then
    cp *-2024-01-*.log logs/janvier/
    rm *-2024-01-*.log
fi

# Logs de février (pattern : *-2024-02-*.log)
if ls *-2024-02-*.log 2>/dev/null | grep -q .; then
    cp *-2024-02-*.log logs/fevrier/
    rm *-2024-02-*.log
fi

echo "Logs organisés :"
ls logs/janvier/ logs/fevrier/

# 4. Compter les fichiers source Python (hors tests)
echo ""
echo "=== Fichiers source Python (hors tests) ==="
python_count=$(ls [^t]*.py 2>/dev/null | grep -v "^test_" | wc -l)
echo "Nombre : $python_count"

# Méthode plus robuste
count=0
for f in *.py; do
    [[ "$f" == test_* ]] && continue
    [[ -f "$f" ]] && ((count++))
done
echo "Fichiers Python source : $count"

echo ""
echo "=== Structure finale ==="
ls -la
```

## Conclusion de la partie

Le globbing est l'une des fonctionnalités les plus productives du shell.
Maîtriser les wildcards (`*`, `?`, `[...]`) et l'expansion des accolades
(`{}`) vous permet de travailler sur des dizaines ou des centaines de
fichiers avec la même facilité que sur un seul. Les patterns avancés
(`**`, `extglob`) offrent encore plus de précision quand le besoin
s'en fait sentir.

La règle d'or reste la même : listez toujours avant d'agir. Un `ls *.tmp`
avant un `rm *.tmp`, un `echo mv` avant un vrai `mv`. Cette prudence
vous évitera des catastrophes irréversibles.

Vous avez maintenant en main tous les outils fondamentaux de la gestion
de fichiers sous Linux. Dans le TP qui conclut ce module, vous mettrez
en pratique l'ensemble de ces compétences dans un scénario réaliste de
préparation d'environnement de déploiement.
