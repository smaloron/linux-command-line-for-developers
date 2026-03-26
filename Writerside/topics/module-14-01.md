# Partie 1 — Bases du scripting et variables

## Introduction

Avez-vous déjà souhaité pouvoir "enregistrer" ce que vous tapez
dans votre terminal pour le rejouer plus tard ? C'est exactement
ce que fait un script Bash. Cette première partie pose les bases
indispensables : comment créer un script, comment il s'exécute,
et comment stocker et manipuler des informations grâce aux
variables.

Pensez à un script comme à un mode d'emploi écrit pour votre
shell. Chaque ligne est une instruction. Le shell les lit dans
l'ordre, les exécute et réagit au résultat. La différence entre
taper des commandes une à une et écrire un script, c'est la même
différence qu'entre conduire en lisant un plan papier à chaque
carrefour et avoir programmé un GPS qui connaît tout l'itinéraire
d'avance.

Dans un contexte professionnel, maîtriser la création et la
structure d'un script vous permettra de livrer des outils
d'automatisation maintenables par toute votre équipe — et pas
seulement par vous.

---

### Anatomie d'un script Bash

Toute aventure commence par une question fondamentale : comment
le système sait-il qu'un fichier texte est un script Bash et
non un document quelconque ?

Imaginez que vous trouvez une feuille de papier avec des
instructions. Sans en-tête, vous ne savez pas si ce sont des
instructions en français, en anglais ou en code. La première
ligne d'un script Bash joue ce rôle d'en-tête : elle indique
au système quel interpréteur utiliser.

**Le shebang : la ligne magique**

La toute première ligne d'un script Bash doit être le shebang
(contraction de "sharp" `#` et "bang" `!`) :

```bash
#!/bin/bash
```

Cette ligne indique au système d'exploitation : "Pour exécuter
ce fichier, utilise l'interpréteur situé à `/bin/bash`." Sans
cette ligne, le système ne saurait pas comment interpréter le
contenu du fichier.

Voici la structure minimale d'un script professionnel :

```bash
#!/bin/bash
# =============================================================
# nom_du_script.sh
# Description : Ce que fait le script en une phrase
# Auteur      : Votre Nom
# Date        : 2024-01-15
# Usage       : ./nom_du_script.sh [argument1] [argument2]
# =============================================================

# Les commandes commencent ici
echo "Bonjour depuis mon premier script !"
```

**Rendre le script exécutable**

Un script nouvellement créé n'est pas exécutable par défaut.
Vous devez le rendre exécutable avec `chmod` :

```bash
# Créer le script
touch mon_script.sh

# Le rendre exécutable
chmod +x mon_script.sh

# L'exécuter
./mon_script.sh
```

L'alternative sans `chmod` est d'appeler explicitement Bash :

```bash
bash mon_script.sh
```

Cette seconde méthode fonctionne même sans permission d'exécution,
mais la première est la convention professionnelle.

**Les commentaires**

En Bash, tout ce qui suit un `#` (hors shebang) est un
commentaire et n'est pas exécuté. Les commentaires sont
essentiels pour la maintenance :

```bash
#!/bin/bash

# Ce script vérifie l'espace disque disponible
# et affiche une alerte si l'utilisation dépasse 80 %

# Seuil d'alerte (en pourcentage)
THRESHOLD=80

# Récupérer l'utilisation du disque racine
usage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')
```

**Les modes d'exécution**

Il existe plusieurs façons d'exécuter un script, avec des
comportements différents :

```bash
# Exécuter dans un sous-shell (le plus courant)
./script.sh

# Exécuter dans le shell courant (les variables et cd
# affectent le shell parent)
source script.sh
. script.sh

# Exécuter avec un shell spécifique
bash script.sh
sh script.sh
```

La différence entre `./script.sh` et `source script.sh` est
importante : la première commande lance un sous-shell distinct.
Les variables définies dans le script n'affectent pas votre
shell courant. La seconde exécute le script dans votre shell
actuel, ce qui est utile pour les scripts qui modifient
l'environnement (comme `~/.bashrc`).

```mermaid
sequenceDiagram
    participant U as Utilisateur
    participant S as Shell courant
    participant SS as Sous-shell
    U->>S: ./script.sh
    S->>SS: Lance un sous-shell
    SS->>SS: Exécute les commandes
    SS->>S: Retourne le code de sortie
    Note over S: Variables du script non visibles
    U->>S: source script.sh
    S->>S: Exécute dans le shell courant
    Note over S: Variables du script visibles
```

#### Exemple pratique {id="exemple-pratique-1"}

Créons un premier script fonctionnel qui affiche des informations
sur le système :

```bash
#!/bin/bash
# system_info.sh
# Affiche les informations de base du système

echo "=== Informations système ==="
echo "Hôte      : $(hostname)"
echo "Utilisateur: $(whoami)"
echo "Date      : $(date '+%d/%m/%Y %H:%M')"
echo "Répertoire: $(pwd)"
echo ""
echo "=== Ressources ==="
echo "Mémoire disponible :"
free -h | grep Mem
echo ""
echo "Espace disque :"
df -h / | tail -1
```

Exécution :

```bash
chmod +x system_info.sh
./system_info.sh
```

Résultat attendu :

```
=== Informations système ===
Hôte      : mon-serveur
Utilisateur: deploy
Date      : 15/01/2024 14:32
Répertoire: /home/deploy

=== Ressources ===
Mémoire disponible :
Mem:           7,7Gi       2,1Gi       4,2Gi       ...
Espace disque :
/dev/sda1       20G    8,2G     11G  44% /
```

#### Exercice 1

Créez un script `hello_world.sh` qui :

- Affiche "Bonjour [nom de l'utilisateur connecté] !" en utilisant
  la commande appropriée pour récupérer le nom automatiquement
- Affiche la date et l'heure actuelles dans le format
  `Nous sommes le DD/MM/YYYY, il est HH:MM`
- Affiche le nombre de fichiers présents dans le répertoire courant
  (sans les sous-répertoires)

Rendez-le exécutable et testez-le.

##### Correction exercice 1 {collapsible="true"}

```bash
#!/bin/bash
# hello_world.sh
# Premier script d'affichage d'informations contextuelles

# Récupérer le nom de l'utilisateur avec la commande whoami
user=$(whoami)

# Afficher le message de bienvenue
echo "Bonjour ${user} !"

# Afficher la date formatée
echo "Nous sommes le $(date '+%d/%m/%Y'), il est $(date '+%H:%M')"

# Compter les fichiers (type f = fichier, maxdepth 1 = non récursif)
file_count=$(find . -maxdepth 1 -type f | wc -l)
echo "Fichiers dans le répertoire courant : ${file_count}"
```

**Points clés de la correction :**

- `$(commande)` capture la sortie d'une commande dans une variable
- `${user}` est équivalent à `$user` mais plus explicite et sûr
  quand la variable est suivie de caractères collés
- `find . -maxdepth 1 -type f` liste uniquement les fichiers du
  répertoire courant, sans descendre dans les sous-répertoires
- `wc -l` compte le nombre de lignes, donc de fichiers listés

---

### Les variables

Voici une deuxième question fondamentale : comment mémoriser une
information pour la réutiliser plus loin dans le script ? Un
script qui calcule quelque chose une fois pour l'afficher
immédiatement ne vaut guère mieux qu'une commande simple. La
puissance vient de la capacité à stocker des valeurs
intermédiaires et à les manipuler.

Les variables Bash fonctionnent exactement comme des boîtes
étiquetées dans lesquelles vous rangez des valeurs. La différence
avec les langages compilés : en Bash, toutes les variables sont
des chaînes de caractères par défaut.

**Déclarer et utiliser une variable**

La syntaxe est stricte : pas d'espaces autour du signe `=` :

```bash
# Correct
nom="Alice"
age=30
chemin="/var/log/app"

# INCORRECT — provoque une erreur
nom = "Alice"    # Bash cherche une commande nommée "nom"
age= 30          # age prend la valeur vide, puis 30 est une commande
```

Pour utiliser la valeur d'une variable, préfixez son nom avec
`$` :

```bash
nom="Alice"
echo "Bonjour $nom"           # Bonjour Alice
echo "Bonjour ${nom}!"        # Bonjour Alice! (syntaxe recommandée)
echo "Nom : ${nom}, Age : ${age}"
```

**Les guillemets : simple vs double**

Le choix des guillemets a un impact majeur en Bash :

```bash
prenom="Alice"

# Guillemets doubles : interpolation des variables
echo "Bonjour $prenom"        # Bonjour Alice

# Guillemets simples : chaîne littérale, aucune interpolation
echo 'Bonjour $prenom'        # Bonjour $prenom

# Sans guillemets : dangereux si la variable contient des espaces
fichier="mon fichier.txt"
cat $fichier      # Erreur : cherche "mon" ET "fichier.txt"
cat "$fichier"    # Correct : traite la valeur comme un seul argument
```

La règle d'or : **toujours mettre les variables entre guillemets
doubles** pour éviter les erreurs liées aux espaces et aux
caractères spéciaux.

**Substitution de commandes**

Vous pouvez stocker la sortie d'une commande dans une variable
avec `$()` :

```bash
# Capturer la date du jour
today=$(date '+%Y-%m-%d')
echo "Sauvegarde du $today"

# Capturer le nombre de lignes d'un fichier
line_count=$(wc -l < /var/log/app.log)
echo "Le fichier contient $line_count lignes"

# Utiliser directement dans une chaîne
backup_dir="backup-$(date '+%Y%m%d_%H%M%S')"
mkdir -p "$backup_dir"
```

**Les variables spéciales**

Bash fournit des variables pré-définies particulièrement utiles
dans les scripts :

```bash
#!/bin/bash
# demo_variables_speciales.sh

echo "Nom du script    : $0"
echo "Premier argument : $1"
echo "Deuxième argument: $2"
echo "Tous les arguments: $@"
echo "Nombre d'arguments: $#"
echo "PID du script    : $$"
echo "Code retour précédent: $?"
```

Exécution : `./demo_variables_speciales.sh alpha beta gamma`

```
Nom du script    : ./demo_variables_speciales.sh
Premier argument : alpha
Deuxième argument: beta
Tous les arguments: alpha beta gamma
Nombre d'arguments: 3
PID du script    : 12345
Code retour précédent: 0
```

**Variables d'environnement et `export`**

Une variable définie dans un script est locale à ce script.
Pour la rendre visible dans les processus enfants, utilisez
`export` :

```bash
# Variable locale (visible uniquement dans ce script)
local_var="je suis local"

# Variable exportée (visible dans les sous-processus)
export APP_ENV="production"
export DATABASE_URL="postgresql://user:pass@localhost/mydb"

# Définir pour une seule commande
NODE_ENV=production node app.js
```

**Arithmétique**

Bash ne fait pas d'arithmétique par défaut sur les variables.
Pour calculer, utilisez `$(( ))` :

```bash
a=10
b=3

echo $((a + b))   # 13
echo $((a - b))   # 7
echo $((a * b))   # 30
echo $((a / b))   # 3 (division entière)
echo $((a % b))   # 1 (modulo)

# Incrémenter une variable
compteur=0
((compteur++))
((compteur += 5))
echo "$compteur"  # 6
```

Pour les calculs avec des décimales, utilisez `bc` :

```bash
resultat=$(echo "scale=2; 10 / 3" | bc)
echo "$resultat"  # 3.33
```

#### Exemple pratique {id="exemple-pratique-2"}

Un script qui génère un répertoire de sauvegarde horodaté et
résume ce qu'il a créé :

```bash
#!/bin/bash
# create_backup_dir.sh
# Crée un répertoire de sauvegarde avec métadonnées

# Configuration
APP_NAME="mon-application"
BACKUP_ROOT="/var/backups"
TIMESTAMP=$(date '+%Y%m%d_%H%M%S')
BACKUP_DIR="${BACKUP_ROOT}/${APP_NAME}/${TIMESTAMP}"

# Créer le répertoire
mkdir -p "$BACKUP_DIR"

# Écrire un fichier de métadonnées
cat > "${BACKUP_DIR}/metadata.txt" << EOF
Application : ${APP_NAME}
Date        : $(date '+%d/%m/%Y %H:%M:%S')
Serveur     : $(hostname)
Utilisateur : $(whoami)
Répertoire  : ${BACKUP_DIR}
EOF

echo "Sauvegarde initialisée dans : ${BACKUP_DIR}"
echo "Métadonnées créées."
```

#### Exercice 2

Écrivez un script `disk_report.sh` qui accepte un chemin de
répertoire en premier argument (`$1`) et affiche :

- Le chemin analysé
- L'espace total occupé par ce répertoire (commande `du`)
- Le nombre de fichiers qu'il contient (avec `find`)
- La date de la dernière modification du répertoire

Si aucun argument n'est fourni, le script utilise le répertoire
courant (`.`) par défaut.

##### Correction exercice 2 {collapsible="true"}

```bash
#!/bin/bash
# disk_report.sh
# Rapport d'utilisation d'un répertoire

# Utiliser l'argument fourni ou le répertoire courant par défaut
target_dir="${1:-.}"

echo "=== Rapport pour : ${target_dir} ==="
echo ""

# Espace total occupé
disk_usage=$(du -sh "$target_dir" 2>/dev/null | cut -f1)
echo "Espace occupé    : ${disk_usage}"

# Nombre de fichiers (type f pour éviter de compter les répertoires)
file_count=$(find "$target_dir" -type f 2>/dev/null | wc -l)
echo "Nombre de fichiers: ${file_count}"

# Nombre de répertoires
dir_count=$(find "$target_dir" -type d 2>/dev/null | wc -l)
echo "Nombre de dossiers: $((dir_count - 1))"

# Date de dernière modification
last_modified=$(stat -c '%y' "$target_dir" 2>/dev/null | cut -d'.' -f1)
echo "Dernière modif.  : ${last_modified}"
```

**Points clés de la correction :**

- `${1:-.}` : syntaxe de valeur par défaut — utilise `$1` s'il
  est défini et non vide, sinon utilise `.`
- `2>/dev/null` : supprime les messages d'erreur pour les fichiers
  inaccessibles
- `$((dir_count - 1))` : on soustrait 1 car `find` compte le
  répertoire lui-même

---

## Exercice final de partie

Vous travaillez en tant que développeur dans une startup. L'équipe
utilise un serveur partagé et chaque développeur a son propre
répertoire de projet dans `/home/[utilisateur]/projets/`.

Écrivez un script `init_project.sh` qui automatise la création
d'un nouveau projet. Le script prend le nom du projet en argument
(`$1`) et doit :

1. Vérifier qu'un argument a bien été fourni. Si non, afficher
   un message d'usage et quitter
2. Créer la structure de répertoires suivante dans `~/projets/` :
   ```
   [nom-projet]/
   ├── src/
   ├── tests/
   ├── docs/
   ├── config/
   └── scripts/
   ```
3. Créer un fichier `README.md` à la racine du projet avec :
   - Le nom du projet
   - L'auteur (nom de l'utilisateur connecté)
   - La date de création
   - Une section "Description" vide
4. Créer un fichier `.gitignore` minimal contenant `.env`, `node_modules/`
   et `__pycache__/`
5. Afficher un récapitulatif de ce qui a été créé

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# init_project.sh
# Initialise la structure d'un nouveau projet

# Vérifier qu'un argument est fourni
if [ -z "$1" ]; then
    echo "Usage : $0 <nom-du-projet>"
    echo "Exemple : $0 mon-api-rest"
    exit 1
fi

PROJECT_NAME="$1"
PROJECTS_ROOT="${HOME}/projets"
PROJECT_DIR="${PROJECTS_ROOT}/${PROJECT_NAME}"
AUTHOR=$(whoami)
CREATION_DATE=$(date '+%d/%m/%Y')

# Vérifier si le projet existe déjà
if [ -d "$PROJECT_DIR" ]; then
    echo "Erreur : Le projet '${PROJECT_NAME}' existe déjà."
    echo "Chemin : ${PROJECT_DIR}"
    exit 1
fi

echo "Création du projet '${PROJECT_NAME}'..."

# Créer la structure de répertoires
mkdir -p "${PROJECT_DIR}"/{src,tests,docs,config,scripts}

# Créer le README.md
cat > "${PROJECT_DIR}/README.md" << EOF
# ${PROJECT_NAME}

**Auteur** : ${AUTHOR}
**Date de création** : ${CREATION_DATE}

## Description

<!-- Décrivez votre projet ici -->

## Installation

\`\`\`bash
# Instructions d'installation à compléter
\`\`\`

## Usage

\`\`\`bash
# Exemples d'utilisation à compléter
\`\`\`
EOF

# Créer le .gitignore
cat > "${PROJECT_DIR}/.gitignore" << EOF
# Variables d'environnement — NE JAMAIS COMMITER
.env
.env.local
.env.*.local

# Dépendances
node_modules/
__pycache__/
*.pyc
venv/

# Builds
dist/
build/
*.class
EOF

# Afficher le récapitulatif
echo ""
echo "=== Projet créé avec succès ==="
echo "Nom       : ${PROJECT_NAME}"
echo "Chemin    : ${PROJECT_DIR}"
echo "Auteur    : ${AUTHOR}"
echo "Date      : ${CREATION_DATE}"
echo ""
echo "Structure créée :"
tree "${PROJECT_DIR}" 2>/dev/null || find "${PROJECT_DIR}" | sed 's|[^/]*/|  |g'
```

**Points clés de la correction :**

- `[ -z "$1" ]` teste si `$1` est vide (zero length)
- `[ -d "$PROJECT_DIR" ]` vérifie l'existence d'un répertoire
- `<< EOF ... EOF` est un "here document" permettant d'écrire
  du contenu multiligne dans un fichier avec interpolation
- `exit 1` quitte le script avec un code d'erreur (convention :
  0 = succès, autre = erreur)
- `tree ... || find ...` : utilise `tree` si disponible, sinon
  `find` comme alternative

---

## Conclusion de la partie

Vous avez posé les fondations du scripting Bash. Vous savez
désormais créer un script structuré avec son shebang et ses
commentaires, le rendre exécutable et le lancer. Vous maîtrisez
les variables : déclaration, guillemets, substitution de commandes,
variables spéciales (`$1`, `$#`, `$@`, `$?`) et arithmétique
entière.

Ces bases sont essentielles car toutes les notions suivantes —
conditions, boucles, fonctions — s'appuient sur elles. Un script
bien organisé dès le départ, avec des noms de variables clairs
et des commentaires pertinents, sera maintenable dans six mois
par vous-même ou par un collègue.

Dans la partie suivante, vous allez donner à vos scripts leur
véritable intelligence : la capacité de prendre des décisions
et de répéter des actions grâce aux structures de contrôle.
