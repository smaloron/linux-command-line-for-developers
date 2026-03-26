# Outils modernes — alternatives aux classiques

## Introduction

Pendant trente ans, les outils Unix classiques — `grep`, `find`, `cat`,
`ls` — ont été les compagnons fidèles de tout développeur et administrateur
système. Ils sont fiables, universels, et seront toujours présents sur
n'importe quel système Linux. Il faut les connaître.

Mais l'écosystème open source ne s'est pas arrêté là. Depuis une quinzaine
d'années, une nouvelle génération d'outils est apparue. Écrits en Rust, en
Go, ou dans d'autres langages modernes, ils reprennent les mêmes concepts
que leurs prédécesseurs en les améliorant radicalement : vitesse, lisibilité,
ergonomie. Certains sont devenus des standards de facto dans les équipes de
développement.

Imaginez un couteau de cuisine classique et un couteau de chef japonais.
Les deux découpent des légumes. Mais le second est plus précis, plus rapide,
plus agréable à utiliser. Vous n'allez pas jeter le premier, mais vous
utiliserez le second pour tout ce qui compte. Les outils présentés dans
cette partie sont les couteaux de chef de votre terminal.

Cette partie ne cherche pas à remplacer les classiques dans votre tête —
vous avez déjà les fondations. Elle vous présente les alternatives modernes
que vous gagnerez à adopter dans votre flux de travail quotidien.

### bat — un cat avec des superpouvoirs

`grep` sur un fichier de configuration pour comprendre ce qu'il fait. Vous
tapez `cat /etc/nginx/nginx.conf`. Ce qui s'affiche ressemble à un bloc de
texte monochrome, difficile à lire. `bat` résout ce problème.

`bat` est un remplacement de `cat` qui ajoute la coloration syntaxique,
les numéros de ligne, l'intégration Git et la pagination automatique.

#### Installation

```bash
# Ubuntu / Debian
sudo apt install bat

# Note : la commande peut s'appeler batcat sur Ubuntu
# Créer un alias si nécessaire
which batcat && alias bat='batcat'
```

#### Utilisation

```bash
# Afficher un fichier avec coloration syntaxique
bat fichier.js

# Afficher plusieurs fichiers
bat fichier1.py fichier2.py

# Afficher avec numéros de ligne
bat -n fichier.sh

# Désactiver la pagination (comme cat)
bat --pager=never fichier.conf

# Afficher seulement certaines lignes
bat -r 10:25 fichier.js    # lignes 10 à 25

# Intégration dans un pipe (mode plain automatique)
cat fichier.json | bat -l json

# Forcer la langue de coloration
bat -l yaml docker-compose.yml
```

Ce que `bat` affiche en plus de `cat` :

- Coloration syntaxique selon le type de fichier
- Numéros de ligne
- Flèches Git indiquant les lignes modifiées, ajoutées ou supprimées
- Entête avec le nom du fichier et la grille

#### Exemple pratique {id="exemple-pratique-7"}

```bash
# Avec cat : bloc monochrome illisible
cat /etc/nginx/nginx.conf

# Avec bat : coloration nginx, numéros de ligne, modifications Git
bat /etc/nginx/nginx.conf

# Intégration utile : voir les logs avec coloration
tail -f /var/log/nginx/error.log | bat --pager=never -l log
```

---

### ripgrep (rg) — grep à vitesse industrielle

`grep` est un outil fondamental que vous utilisez quotidiennement. Mais sur
une grande base de code — 10 000 fichiers TypeScript, par exemple — il peut
prendre plusieurs secondes, voire dizaines de secondes. `ripgrep` (commande
`rg`) est sa réincarnation moderne.

`rg` est entre 10 et 100 fois plus rapide que `grep`, respecte `.gitignore`
par défaut, gère les fichiers binaires intelligemment, et affiche les
résultats avec coloration.

#### Installation

```bash
# Ubuntu / Debian
sudo apt install ripgrep

# Vérifier
rg --version
```

#### Utilisation comparée

```bash
# grep classique : chercher "TODO" récursivement
grep -r "TODO" src/ --include="*.ts"

# ripgrep : équivalent, plus rapide et plus lisible
rg "TODO" src/

# Recherche insensible à la casse
rg -i "error" logs/

# Afficher uniquement les noms de fichiers
rg -l "console.log" src/

# Recherche avec contexte (3 lignes avant et après)
rg -C 3 "throw new Error"

# Recherche par type de fichier
rg "import" -t js
rg "SELECT" -t sql

# Exclure des répertoires
rg "TODO" --glob '!node_modules' --glob '!dist'

# Recherche avec expression régulière
rg "https?://[^\s]+" --only-matching fichier.md
```

#### Comparaison de performances

```bash
# Sur un dépôt de 50 000 fichiers :
time grep -r "getUserById" . --include="*.ts" 2>/dev/null
# real    0m18.340s

time rg "getUserById" --type ts
# real    0m0.312s
```

La différence vient de plusieurs optimisations : `rg` utilise le
parallélisme, ignore les fichiers listés dans `.gitignore`, et emploie
des algorithmes de recherche de chaînes plus efficaces.

#### Exercice 7

Dans un répertoire de projet (ou dans `/usr/share/doc` si vous n'en avez
pas sous la main), cherchez :

1. Tous les fichiers contenant le mot "configuration" avec `grep -r`
2. La même recherche avec `rg`
3. Comparez les temps avec `time`
4. Cherchez les fichiers contenant une URL (pattern `http`) avec `rg`
5. Affichez le contexte (2 lignes avant/après) pour le premier résultat

##### Correction exercice 7 {collapsible="true"}

```bash
# Étape 1 : grep classique
time grep -r "configuration" /usr/share/doc 2>/dev/null > /dev/null

# Étape 2 : ripgrep
time rg "configuration" /usr/share/doc 2>/dev/null > /dev/null

# Étape 3 : la différence devrait être notable

# Étape 4 : rechercher des URLs
rg "https?://" /usr/share/doc --only-matching 2>/dev/null | head -20

# Étape 5 : contexte autour du premier résultat
rg -C 2 "https?://" /usr/share/doc 2>/dev/null | head -30
```

**Points d'attention** :
- `rg` ignore automatiquement les fichiers binaires, ce que `grep` ne fait
  pas sans l'option `--text` ou `--binary-files`
- La coloration de `rg` facilite la lecture des résultats
- `--only-matching` n'affiche que la partie correspondante au motif,
  pas la ligne entière

---

### fd — find moderne et ergonomique

`find` est puissant mais sa syntaxe est verbieuse. Pour chercher les
fichiers `.js` dans le répertoire courant, il faut `find . -name "*.js"`.
`fd` propose une syntaxe plus intuitive et de meilleures performances.

#### Installation

```bash
# Ubuntu / Debian
sudo apt install fd-find

# La commande s'appelle fdfind sur Ubuntu, créer un alias
alias fd='fdfind'
```

#### Comparaison de syntaxe

```bash
# Chercher des fichiers .js
find . -name "*.js"          # find classique
fd "\.js$"                   # fd (regex)
fd -e js                     # fd (extension)

# Chercher uniquement les répertoires
find . -type d -name "test"
fd -t d test

# Chercher par taille
find . -size +1M
fd -S +1M

# Chercher et exécuter
find . -name "*.log" -exec rm {} +
fd -e log -x rm {}

# Exclure des répertoires
find . -name "*.ts" -not -path "*/node_modules/*"
fd -e ts --exclude node_modules
```

#### Avantages de fd

- Respecte `.gitignore` par défaut
- Coloration de la sortie
- Syntaxe plus courte et lisible
- Plus rapide que `find` dans la plupart des cas
- Expressions régulières par défaut (pas des globs)

```bash
# Exemples pratiques
# Trouver tous les fichiers de test
fd "\.test\.(js|ts)$"

# Trouver et lister les fichiers récemment modifiés
fd -e py --changed-within 2d

# Trouver les fichiers cachés
fd -H "\.env"
```

---

### fzf — recherche floue interactive

`fzf` est peut-être l'outil qui transforme le plus radicalement
l'expérience du terminal. C'est un **filtre interactif à recherche floue**
(fuzzy finder) : il prend n'importe quelle liste en entrée et vous permet
de la filtrer en tapant quelques caractères, avec sélection en temps réel.

#### Installation

```bash
# Ubuntu / Debian
sudo apt install fzf

# Activer l'intégration shell (recommandé)
# Ajouter dans ~/.bashrc :
source /usr/share/doc/fzf/examples/key-bindings.bash
source /usr/share/doc/fzf/examples/completion.bash
```

#### Utilisation de base

```bash
# Recherche floue dans la liste des fichiers du répertoire courant
fzf

# Recherche floue et exécuter une commande sur le fichier sélectionné
vim $(fzf)

# Recherche floue dans l'historique (remplace Ctrl+R)
history | fzf

# Recherche floue dans les processus
ps aux | fzf
```

#### Intégrations clés

L'intégration shell de `fzf` ajoute des raccourcis puissants :

- `Ctrl+R` : recherche floue dans l'historique (remplace la recherche
  basique)
- `Ctrl+T` : sélectionner un fichier avec fuzzy search
- `Alt+C` : changer de répertoire avec fuzzy search

```bash
# Naviguer rapidement dans un projet profond
# Alt+C => taper quelques lettres du répertoire cible
# Sélectionner avec Entrée => cd automatique

# Ouvrir un fichier dans vim
# Ctrl+T => taper quelques lettres du nom du fichier
# Entrée => le chemin est inséré dans la ligne de commande
vim        # Ctrl+T => sélectionner => vim /chemin/vers/fichier.py
```

#### Cas d'usage avancés

```bash
# Tuer un processus interactivement
kill $(ps aux | fzf | awk '{print $2}')

# Sélectionner une branche Git et basculer dessus
git checkout $(git branch | fzf)

# Sélectionner un conteneur Docker et voir ses logs
docker logs $(docker ps | fzf | awk '{print $1}')

# Sélectionner un fichier et le copier dans le presse-papier
cat $(fzf) | xclip -selection clipboard

# Preview du fichier pendant la recherche
fzf --preview 'bat --color=always {}'
```

#### Exemple pratique {id="exemple-pratique-8"}

Flux de travail dans un grand projet :

```bash
# Ouvrir n'importe quel fichier du projet en 3 frappes
vim $(fd -e ts | fzf --preview 'bat --color=always {}')

# Retrouver une commande passée
# Ctrl+R => taper "docker run" => sélectionner => Entrée
# La commande est insérée et prête à être modifiée

# Naviguer vers un répertoire profond
# Alt+C => taper "contr" => sélectionner "src/controllers" => Entrée
```

---

### Autres outils à connaître

#### zoxide — remplacement de cd intelligent

`zoxide` apprend vos répertoires fréquents et vous permet d'y accéder
avec quelques lettres, sans chemin complet.

```bash
# Installation
sudo apt install zoxide

# Activer dans ~/.bashrc
eval "$(zoxide init bash)"

# Utilisation : z remplace cd
z projets          # aller dans le répertoire correspondant le plus
                   # probable (selon l'historique)
z mon app          # aller dans un répertoire contenant "mon" et "app"
zi                 # sélection interactive avec fzf
```

#### eza — remplacement de ls

`eza` (anciennement `exa`) améliore `ls` avec la coloration, les icônes
optionnelles, l'affichage Git, et une meilleure lisibilité.

```bash
# Installation
sudo apt install eza

# Utilisation
eza                        # équivalent ls
eza -l                     # équivalent ls -l
eza -la                    # équivalent ls -la
eza --tree -L 2            # arborescence, profondeur 2
eza -l --git               # afficher le statut Git des fichiers
```

#### tldr — man pages simplifiées

`tldr` affiche des exemples concrets pour les commandes courantes, sans
la verbosité des pages `man`.

```bash
# Installation
sudo apt install tldr
tldr --update   # mettre à jour la base de données

# Utilisation
tldr tar        # exemples des usages les plus courants de tar
tldr curl       # exemples curl
tldr git        # exemples git
tldr rsync      # exemples rsync
```

#### delta — meilleur affichage des diffs Git

`delta` améliore l'affichage des diffs `git diff` avec la coloration
syntaxique, la numérotation des lignes, et une présentation plus lisible.

```bash
# Installation
sudo apt install git-delta

# Configurer Git pour utiliser delta
git config --global core.pager delta
git config --global interactive.diffFilter "delta --color-only"
git config --global delta.navigate true
git config --global delta.side-by-side true
```

---

## Exercice final

Vous rejoignez un nouveau projet. Vous devez explorer rapidement une base
de code que vous ne connaissez pas et effectuer plusieurs opérations de
maintenance.

**Contexte** : vous avez cloné un dépôt sur votre machine. Utilisez les
outils modernes de cette partie pour les tâches suivantes.

1. Avec `fd`, listez tous les fichiers de configuration (`*.yml`,
   `*.yaml`, `*.env`, `*.json`) en excluant `node_modules`
2. Avec `rg`, cherchez tous les `console.log` restants dans le code
   source TypeScript et affichez le contexte (2 lignes)
3. Avec `bat`, affichez le contenu du `package.json` avec coloration
4. Avec `fzf` combiné à `rg`, créez une commande interactive pour
   trouver et afficher n'importe quel fichier contenant "TODO"
5. Avec `time`, comparez les performances de `find` vs `fd` pour lister
   tous les fichiers `.ts`

### Correction exercice final {collapsible="true"}

```bash
# Étape 1 : fichiers de configuration
fd -e yml -e yaml -e json -e env . \
    --exclude node_modules \
    --exclude dist

# Étape 2 : console.log avec contexte
rg -C 2 "console\.log" --type ts

# Étape 3 : afficher package.json
bat package.json

# Étape 4 : trouver les TODO interactivement
# Créer l'alias ou la fonction suivante (à mettre dans ~/.bashrc) :
todo_find() {
    local file
    file=$(rg -l "TODO" --type ts | \
        fzf --preview 'rg -n "TODO" {}')
    if [ -n "$file" ]; then
        bat "$file"
    fi
}
# Utilisation :
todo_find

# Étape 5 : comparaison de performances
time find . -name "*.ts" -not -path "*/node_modules/*" \
    > /dev/null 2>&1

time fd -e ts --exclude node_modules \
    > /dev/null 2>&1
```

**Bilan** : ces outils ne remplacent pas la connaissance des classiques —
ils la complètent. Dans un environnement inconnu ou minimal, vous
utiliserez `grep`, `find`, `cat`. Dans votre environnement de travail
quotidien, les alternatives modernes vous feront gagner en confort et
en efficacité.

## Conclusion de la partie

Les outils modernes comme `ripgrep`, `fd`, `fzf` et `bat` ne sont pas de
simples gadgets. Ce sont des outils professionnels adoptés par des milliers
d'équipes de développement dans le monde entier.

Leur adoption est progressive : commencez par `bat` (plug-and-play) et
`rg` (drop-in replacement de `grep`). Puis investissez du temps dans
`fzf` — la courbe d'apprentissage est légèrement plus longue, mais
le gain de productivité est remarquable.

Gardez en tête que les classiques restent indispensables. Ils sont
disponibles partout, dans tout conteneur Docker, sur tout serveur. Les
outils modernes sont pour votre machine de développement. Les deux ensemble
forment la boîte à outils complète d'un développeur efficace.
