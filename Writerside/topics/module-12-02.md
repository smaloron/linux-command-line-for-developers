# Partie 2 — Fichiers de configuration et personnalisation du shell

## Introduction

Avez-vous déjà remarqué que votre bureau d'ordinateur retrouve
exactement votre arrangement d'icônes à chaque connexion ? Que vos
favoris de navigateur sont toujours là ? Ces préférences sont sauvegardées
dans des fichiers de configuration sur votre disque. Le shell Linux
fonctionne de la même façon : à chaque ouverture de terminal, il
lit des fichiers de configuration qui définissent votre environnement
personnel, vos raccourcis et vos outils sur mesure.

Dans la partie précédente, vous avez vu comment définir des variables
d'environnement et modifier le PATH. Mais ces changements disparaissaient
à la fermeture du terminal. Dans cette partie, vous allez apprendre
à les rendre permanents en comprenant les fichiers de configuration
du shell. Vous créerez également vos propres alias et fonctions pour
automatiser les tâches répétitives de votre quotidien de développeur.

---

### Fichiers de configuration du shell

Chaque fois que vous ouvrez un terminal, bash ne part pas de zéro.
Il lit une série de fichiers de configuration dans un ordre précis,
comme un chef cuisinier qui consulte ses fiches recettes avant de
commencer à travailler. Comprendre quels fichiers sont lus, et quand,
vous permettra de savoir exactement où placer vos configurations.

#### Les différents types de shells

Avant d'aller plus loin, il faut distinguer deux types de shells :

```mermaid
graph TD
    OpenTerm["Vous ouvrez un terminal"]
    LoginShell["Shell de login<br/>Connexion SSH, su -, TTY"]
    InteractiveShell["Shell interactif non-login<br/>Terminal graphique, nouveau bash"]
    ScriptShell["Shell non-interactif<br/>Exécution d'un script .sh"]

    OpenTerm --> LoginShell
    OpenTerm --> InteractiveShell
    OpenTerm --> ScriptShell

    LoginShell --> |"Lit"| ProfileFiles["/etc/profile<br/>~/.bash_profile<br/>~/.profile"]
    InteractiveShell --> |"Lit"| BashrcFile["~/.bashrc"]
    ScriptShell --> |"Lit"| Rien["Aucun fichier<br/>(hérite de l'environnement parent)"]
```

En pratique, pour un développeur, la règle à retenir est simple :

- Vous vous connectez en SSH ou utilisez `su -` → shell de **login**
- Vous ouvrez un terminal dans votre interface graphique → shell
  **interactif non-login**

#### Les fichiers principaux

```bash
# Fichiers de configuration globaux (pour tous les utilisateurs)
/etc/profile           # Chargé par les shells de login
/etc/bash.bashrc       # Chargé par les shells interactifs (Debian/Ubuntu)
/etc/environment       # Variables d'environnement système (pas de scripts)

# Fichiers personnels (dans votre répertoire home)
~/.bashrc              # Shell interactif non-login : le plus utilisé
~/.bash_profile        # Shell de login (surpasse .profile si présent)
~/.profile             # Shell de login (compatible POSIX, tous shells)
~/.bash_logout         # Exécuté à la déconnexion d'un shell de login
```

#### Quel fichier modifier ?

La question que se pose tout développeur : "où dois-je mettre ma
configuration ?"

La réponse dans 95 % des cas : **`~/.bashrc`**.

Voici pourquoi : sur Ubuntu et la plupart des distributions modernes,
`~/.bash_profile` (ou `~/.profile`) appelle automatiquement `~/.bashrc`
si ce fichier existe. Ainsi, toute configuration dans `~/.bashrc`
est chargée quel que soit le type de shell.

```bash
# Contenu typique de ~/.bash_profile sur Ubuntu :
if [ -f ~/.bashrc ]; then
    . ~/.bashrc   # Charge .bashrc dans tous les cas
fi
```

<tip>
Règle mnémotechnique : **mettez tout dans `~/.bashrc`** et vous
n'aurez jamais de mauvaise surprise. Les développeurs expérimentés
n'utilisent les autres fichiers que dans des cas très spécifiques
(variables qui ne doivent exister que dans les shells de login, etc.).
</tip>

#### Lire et modifier ~/.bashrc

```bash
# Voir le contenu actuel de votre .bashrc
cat ~/.bashrc
less ~/.bashrc

# L'éditer
nano ~/.bashrc
# ou
vim ~/.bashrc
# ou depuis un IDE
code ~/.bashrc
```

Un `.bashrc` typique ressemble à ceci :

```bash
# ~/.bashrc : exécuté par bash pour les shells interactifs non-login

# Si le shell n'est pas interactif, ne rien faire
case $- in
    *i*) ;;
      *) return;;
esac

# Historique
HISTCONTROL=ignoreboth
HISTSIZE=1000
HISTFILESIZE=2000

# Activer la complétion avancée
if [ -f /usr/share/bash-completion/bash_completion ]; then
    . /usr/share/bash-completion/bash_completion
fi

# Ajouter ses propres configurations en bas du fichier
export PATH="$HOME/bin:$PATH"
export EDITOR="vim"
alias ll='ls -lah'
```

#### Recharger la configuration

Après avoir modifié `~/.bashrc`, les changements ne s'appliquent
pas immédiatement au terminal ouvert. Deux options :

```bash
# Option 1 : recharger le fichier dans le shell courant
source ~/.bashrc

# Option 2 : notation abrégée (équivalente)
. ~/.bashrc

# Option 3 : ouvrir un nouveau terminal (le plus propre)
# (nouvelle instance de bash qui relit tout depuis zéro)
```

#### Exemple pratique {id="exemple-pratique-3"}

Voici comment ajouter de façon permanente la configuration de
l'exercice final de la partie précédente :

```bash
# Ouvrir ~/.bashrc pour l'éditer
nano ~/.bashrc

# Ajouter à la fin du fichier :

# ── Configuration personnelle ──────────────────────────────────

# PATH : outils de développement
export PATH="$HOME/scripts/bin:$PATH"
export PATH="$PATH:$HOME/.nvm/versions/node/v20/bin"

# Éditeur par défaut
export EDITOR="nano"

# Langue et encodage
export LANG="fr_FR.UTF-8"

# Sauvegarder (Ctrl+O puis Ctrl+X avec nano)
# Recharger
source ~/.bashrc

# Vérifier que tout fonctionne
echo $EDITOR
which node
```

#### Exercice 3

Votre équipe utilise Go comme langage backend. Le SDK Go a été
installé dans `/usr/local/go`. Par convention, les projets Go placent
leurs binaires compilés dans `$HOME/go/bin`.

1. Ouvrez `~/.bashrc` et ajoutez les deux lignes nécessaires pour
   que `go`, et les binaires compilés, soient accessibles en
   permanence
2. Rechargez la configuration sans fermer le terminal
3. Vérifiez que `go version` fonctionne

##### Correction exercice 3 {collapsible="true"}

```bash
# Étape 1 : éditer ~/.bashrc
nano ~/.bashrc

# Ajouter à la fin :

# ── Go SDK ────────────────────────────────────────────────────
export GOPATH="$HOME/go"
export PATH="$PATH:/usr/local/go/bin"
export PATH="$PATH:$GOPATH/bin"

# Étape 2 : recharger
source ~/.bashrc

# Étape 3 : vérifier
go version
# go version go1.21.0 linux/amd64
which go
# /usr/local/go/bin/go

# Vérifier que les deux chemins sont bien dans PATH
echo $PATH | tr ':' '\n' | grep go
# /usr/local/go/bin
# /home/alice/go/bin
```

**Explication** : `GOPATH` est une variable conventionnelle que
l'écosystème Go utilise pour savoir où placer les packages et les
binaires. L'exporter rend cette convention disponible pour tous
les outils de l'écosystème.

---

### Alias et fonctions shell

Avez-vous compté combien de fois par jour vous tapez `git status`,
`docker ps`, ou `ls -lah` ? Ces commandes répétitives sont des
candidates parfaites pour être transformées en raccourcis. C'est
le rôle des alias et des fonctions shell.

Un **alias** est un raccourci simple : un mot court qui remplace
une commande plus longue. Une **fonction** est un alias capable
d'accepter des arguments et de contenir de la logique.

#### Créer des alias

```bash
# Syntaxe de base
alias nom='commande'

# Exemples pratiques pour un développeur
alias ll='ls -lah'
alias la='ls -A'
alias l='ls -CF'

# Navigation
alias ..='cd ..'
alias ...='cd ../..'
alias ....='cd ../../..'

# Git
alias gs='git status'
alias ga='git add'
alias gc='git commit -m'
alias gp='git push'
alias gl='git log --oneline --graph --decorate'
alias gd='git diff'

# Docker
alias dc='docker compose'
alias dcu='docker compose up -d'
alias dcd='docker compose down'
alias dps='docker ps'
alias dlog='docker logs -f'

# Sécurité : demander confirmation avant suppression
alias rm='rm -i'
alias cp='cp -i'
alias mv='mv -i'

# Grep avec couleurs et numéros de ligne
alias grep='grep --color=auto -n'
```

Vérifier et gérer les alias existants :

```bash
# Voir tous les alias définis
alias

# Voir la définition d'un alias précis
alias ll

# Supprimer un alias (pour la session courante)
unalias ll

# Désactiver temporairement un alias (utiliser le chemin complet)
\rm fichier    # Utilise /bin/rm, pas l'alias rm -i
command rm fichier  # Même effet
```

#### Créer des fonctions

Les alias sont limités : ils ne peuvent pas prendre d'arguments
ni contenir de logique conditionnelle. Pour cela, on utilise les
fonctions.

```bash
# Syntaxe d'une fonction shell
nom_fonction() {
    # Corps de la fonction
    # $1, $2... : arguments passés à la fonction
}

# Ou syntaxe alternative (avec le mot-clé function)
function nom_fonction() {
    # Corps de la fonction
}
```

Voici des fonctions utiles pour un développeur :

```bash
# Créer un répertoire et y entrer directement
mkcd() {
    mkdir -p "$1" && cd "$1"
}
# Utilisation : mkcd mon-nouveau-projet

# Extraire n'importe quelle archive selon son extension
extract() {
    if [ -f "$1" ]; then
        case "$1" in
            *.tar.gz)  tar -xzf "$1"  ;;
            *.tar.bz2) tar -xjf "$1"  ;;
            *.tar.xz)  tar -xJf "$1"  ;;
            *.zip)     unzip "$1"     ;;
            *.gz)      gunzip "$1"    ;;
            *.bz2)     bunzip2 "$1"   ;;
            *)
                echo "Format non reconnu : $1"
                return 1
                ;;
        esac
    else
        echo "Fichier introuvable : $1"
        return 1
    fi
}
# Utilisation : extract archive.tar.gz

# Trouver un processus et afficher son PID
findpid() {
    ps aux | grep "$1" | grep -v grep
}
# Utilisation : findpid node

# Créer un backup rapide d'un fichier
bak() {
    cp "$1" "$1.bak.$(date +%Y%m%d_%H%M%S)"
    echo "Sauvegarde : $1.bak.$(date +%Y%m%d_%H%M%S)"
}
# Utilisation : bak config.yml

# Afficher les ports en écoute
ports() {
    ss -tlnp | grep LISTEN
}
```

#### Persister alias et fonctions

Tout comme les variables d'environnement, les alias et fonctions
définis dans un terminal disparaissent à sa fermeture. Pour les
rendre permanents, ajoutez-les dans `~/.bashrc` :

```bash
# Éditer ~/.bashrc
nano ~/.bashrc

# Ajouter à la fin :

# ── Alias ─────────────────────────────────────────────────────

# Navigation
alias ll='ls -lah'
alias ..='cd ..'
alias ...='cd ../..'

# Git
alias gs='git status'
alias ga='git add'
alias gc='git commit -m'
alias gp='git push'
alias gl='git log --oneline --graph --decorate --all'

# Docker
alias dc='docker compose'
alias dcu='docker compose up -d'
alias dcd='docker compose down'
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'

# Sécurité
alias rm='rm -i'

# ── Fonctions ─────────────────────────────────────────────────

# Créer un répertoire et y entrer
mkcd() {
    mkdir -p "$1" && cd "$1"
}

# Afficher les ports en écoute
ports() {
    ss -tlnp | grep LISTEN
}
```

Pour les projets avec beaucoup de personnalisation, une bonne
pratique est de séparer les alias dans un fichier dédié :

```bash
# Dans ~/.bashrc, charger un fichier séparé si il existe
if [ -f ~/.bash_aliases ]; then
    . ~/.bash_aliases
fi

# Puis créer ~/.bash_aliases avec tous vos alias
# Cette approche garde ~/.bashrc propre et lisible
```

#### Exemple pratique {id="exemple-pratique-4"}

Voici une configuration complète et cohérente pour un développeur
Node.js/Docker :

```bash
# Contenu à ajouter dans ~/.bashrc

# ── Variables d'environnement ──────────────────────────────────
export EDITOR="nano"
export NODE_ENV="development"
export PATH="$HOME/bin:$PATH"
export PATH="$PATH:$HOME/.nvm/versions/node/v20/bin"

# ── Alias système ─────────────────────────────────────────────
alias ll='ls -lah --color=auto'
alias la='ls -A'
alias ..='cd ..'
alias ...='cd ../..'
alias grep='grep --color=auto'
alias rm='rm -i'

# ── Alias Git ─────────────────────────────────────────────────
alias gs='git status'
alias ga='git add -p'  # Mode interactif (meilleure pratique)
alias gc='git commit'
alias gp='git push'
alias gpl='git pull --rebase'
alias gl='git log --oneline --graph --decorate --all'
alias gb='git branch -a'
alias gco='git checkout'

# ── Alias Docker ──────────────────────────────────────────────
alias dc='docker compose'
alias dcu='docker compose up -d'
alias dcd='docker compose down'
alias dcr='docker compose restart'
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'

# ── Alias Node/NPM ────────────────────────────────────────────
alias ni='npm install'
alias nr='npm run'
alias ns='npm start'
alias nt='npm test'

# ── Fonctions ─────────────────────────────────────────────────

# Créer un répertoire et y entrer
mkcd() {
    mkdir -p "$1" && cd "$1"
}

# Initialiser un nouveau projet Node.js
initnode() {
    mkcd "$1"
    npm init -y
    git init
    echo "node_modules/" > .gitignore
    echo "*.env" >> .gitignore
    echo "# $1" > README.md
    echo "Projet $1 initialisé !"
}
# Utilisation : initnode mon-api
```

#### Exercice 4

Vous êtes développeur sur plusieurs projets Docker en même temps.
Créez les alias et fonctions suivants et ajoutez-les de façon
permanente dans votre `~/.bashrc` :

1. Un alias `dlog` qui affiche les logs du premier argument en
   mode "follow" (`docker logs -f <nom-du-conteneur>`)
2. Un alias `dsh` qui ouvre un shell bash dans le conteneur passé
   en argument (`docker exec -it <conteneur> bash`)
3. Une fonction `dclean` qui supprime tous les conteneurs arrêtés
   et les images non utilisées (en une seule commande)
4. Un alias `gitundo` qui annule le dernier commit sans perdre les
   modifications locales

##### Correction exercice 4 {collapsible="true"}

```bash
# Éditer ~/.bashrc
nano ~/.bashrc

# Ajouter à la fin :

# Logs d'un conteneur Docker en mode suivi
alias dlog='docker logs -f'
# Utilisation : dlog mon-conteneur

# Ouvrir un shell dans un conteneur
alias dsh='docker exec -it'
# Utilisation : dsh mon-conteneur bash

# Annuler le dernier commit sans perdre les modifs
alias gitundo='git reset --soft HEAD~1'
# Note : HEAD~1 recule d'un commit, --soft garde les fichiers modifiés

# Nettoyage Docker complet
dclean() {
    echo "Suppression des conteneurs arrêtés..."
    docker container prune -f
    echo "Suppression des images non utilisées..."
    docker image prune -f
    echo "Nettoyage terminé."
}

# Recharger
source ~/.bashrc

# Tester
alias | grep "dlog\|dsh\|gitundo"
type dclean
```

**Explication des choix** :
- `dlog` et `dsh` sont des alias car ils ne font que transmettre
  leurs arguments à une commande (c'est le comportement naturel
  des alias)
- `dclean` est une fonction car elle enchaîne plusieurs commandes
  et affiche des messages intermédiaires
- `gitundo` utilise `--soft` pour préserver le travail, ce qui
  est plus sûr que `--hard` qui efface les modifications

---

## Exercice final

Vous venez d'intégrer une startup en tant que développeur full-stack.
Votre poste de travail est un Ubuntu 22.04 fraîchement installé.
Vous devez configurer votre environnement de développement pour
travailler efficacement sur les projets de l'entreprise.

L'entreprise utilise les technologies suivantes :
- Node.js 20 installé via nvm dans `~/.nvm/versions/node/v20/bin`
- Python 3 avec pyenv dans `~/.pyenv/bin`
- Docker et Docker Compose
- Git avec une convention de branches stricte

**Travail demandé** : créez un `~/.bashrc` complet incluant :

1. Les variables d'environnement : `EDITOR=nano`, `NODE_ENV=development`,
   les deux PATH nécessaires (nvm et pyenv)
2. Au moins 6 alias utiles pour votre travail quotidien (git, docker,
   navigation)
3. Une fonction `newfeature` qui prend un nom de branche en argument,
   exécute `git checkout -b feature/<nom>` et affiche un message
   de confirmation
4. Une fonction `deploy_check` qui vérifie que les variables
   `NODE_ENV`, `DATABASE_URL` et `PORT` sont toutes définies
   avant de lancer le déploiement (affiche un message d'erreur
   pour chaque variable manquante)

### Correction exercice final {collapsible="true"}

```bash
# Contenu complet du ~/.bashrc à créer/compléter

# ── Variables d'environnement ──────────────────────────────────
export EDITOR="nano"
export NODE_ENV="development"

# NVM / Node.js
export PATH="$PATH:$HOME/.nvm/versions/node/v20/bin"

# Pyenv / Python
export PYENV_ROOT="$HOME/.pyenv"
export PATH="$PYENV_ROOT/bin:$PATH"

# ── Alias système ─────────────────────────────────────────────
alias ll='ls -lah --color=auto'
alias ..='cd ..'
alias ...='cd ../..'
alias rm='rm -i'
alias grep='grep --color=auto'

# ── Alias Git ─────────────────────────────────────────────────
alias gs='git status'
alias ga='git add -p'
alias gc='git commit'
alias gp='git push'
alias gpl='git pull --rebase'
alias gl='git log --oneline --graph --decorate --all'

# ── Alias Docker ──────────────────────────────────────────────
alias dc='docker compose'
alias dcu='docker compose up -d'
alias dcd='docker compose down'
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dlog='docker logs -f'

# ── Fonctions ─────────────────────────────────────────────────

# Créer une branche de fonctionnalité selon la convention
newfeature() {
    if [ -z "$1" ]; then
        echo "Erreur : précisez le nom de la fonctionnalité"
        echo "Utilisation : newfeature <nom>"
        return 1
    fi
    local branch_name="feature/$1"
    git checkout -b "$branch_name"
    echo "Branche créée et activée : $branch_name"
}
# Utilisation : newfeature ajout-authentification

# Vérifier l'environnement avant déploiement
deploy_check() {
    local ok=true

    # Vérifier chaque variable requise
    for var in NODE_ENV DATABASE_URL PORT; do
        if [ -z "${!var}" ]; then
            echo "Erreur : la variable $var n'est pas définie"
            ok=false
        else
            echo "OK : $var=${!var}"
        fi
    done

    if [ "$ok" = true ]; then
        echo ""
        echo "Toutes les variables sont présentes."
        echo "Le déploiement peut commencer."
        return 0
    else
        echo ""
        echo "Déploiement annulé : variables manquantes."
        return 1
    fi
}
```

**Points clés à retenir :**

- `${!var}` permet l'indirection : lire la variable dont le nom
  est contenu dans `$var`
- `-z` teste si une chaîne est vide
- `return 0` signale le succès, `return 1` l'échec (utilisé par
  `&&` et `||` pour enchaîner les commandes)
- La vérification des arguments (`[ -z "$1" ]`) rend les fonctions
  robustes et réutilisables

---

## Conclusion de la partie

Dans cette partie, vous avez appris à rendre vos configurations
permanentes en les plaçant dans `~/.bashrc`, le fichier de
configuration lu à chaque ouverture d'un terminal interactif. Vous
savez maintenant créer des alias pour raccourcir les commandes
fréquentes et des fonctions pour automatiser des séquences d'actions
plus complexes.

La maîtrise de ces outils est ce qui distingue un développeur
productif d'un développeur qui tape les mêmes commandes longues
des dizaines de fois par jour. Un bon `~/.bashrc` est un outil
vivant qui s'enrichit au fil de votre expérience.

Dans la partie suivante, vous allez aborder un sujet critique pour
tout projet professionnel : la gestion des fichiers `.env` et des
secrets, une compétence directement liée à la sécurité des applications.
