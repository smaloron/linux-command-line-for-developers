# Partie 1 — Variables d'environnement et la variable PATH

## Introduction

Avez-vous déjà demandé à quelqu'un où se trouve la salle de réunion
et obtenu comme réponse "au bout du couloir à gauche, puis à droite" ?
Ces indications n'ont de sens que parce que vous connaissez votre
point de départ. Le shell fonctionne de manière identique : pour
exécuter un programme, il a besoin de savoir où chercher. C'est le
rôle des variables d'environnement, et en particulier de `PATH`.

Dans cette partie, vous allez découvrir ce que sont les variables
d'environnement, comment les manipuler, et maîtriser la variable
`PATH` qui est au cœur du fonctionnement quotidien du shell. Vous
comprendrez pourquoi un programme "introuvable" finit toujours par
être une question de configuration d'environnement.

---

### Variables d'environnement : les fondamentaux

Chaque développeur a un jour tapé une commande pour obtenir en
réponse `command not found`, ou lancé une application qui affichait
"Database connection failed" alors que la base était pourtant
démarrée. Dans neuf cas sur dix, la cause est une variable
d'environnement mal configurée ou absente.

Une **variable d'environnement** est une paire clé-valeur stockée
dans la mémoire du processus shell. Elle est accessible par le
shell lui-même et par tous les processus qu'il lance. Pensez-y
comme à un registre de post-it collés sur votre écran : chaque
post-it a un nom et une valeur, et tous les programmes que vous
lancez depuis ce terminal peuvent les lire.

#### Afficher les variables d'environnement

Pour voir toutes les variables disponibles dans votre session
actuelle, utilisez `env` ou `printenv` :

```bash
# Afficher toutes les variables d'environnement
env

# Afficher toutes les variables (avec printenv)
printenv

# Afficher la valeur d'une variable précise
echo $HOME
echo $USER
echo $SHELL

# Afficher avec printenv (sans le $ devant le nom)
printenv HOME
printenv PATH
```

Les variables les plus importantes que vous rencontrerez sont :

```bash
# Répertoire personnel de l'utilisateur courant
echo $HOME       # Ex : /home/alice

# Nom de l'utilisateur courant
echo $USER       # Ex : alice

# Shell actif
echo $SHELL      # Ex : /bin/bash

# Langue et encodage du système
echo $LANG       # Ex : fr_FR.UTF-8

# Éditeur de texte par défaut
echo $EDITOR     # Ex : vim ou nano

# Terminal utilisé
echo $TERM       # Ex : xterm-256color

# Répertoire courant
echo $PWD        # Ex : /home/alice/projet

# Répertoire précédent
echo $OLDPWD     # Ex : /home/alice
```

#### Créer et modifier des variables

Pour définir une variable disponible uniquement dans le shell
courant, utilisez simplement le signe `=` :

```bash
# Définir une variable locale (non exportée)
message="Bonjour le monde"
echo $message    # Affiche : Bonjour le monde

# Attention : pas d'espaces autour du =
# Ceci est incorrect :
# message = "Bonjour"  → erreur : command not found
```

Mais cette variable n'est visible que dans le shell courant.
Si vous lancez un script ou un sous-processus, il ne la verra pas.
Pour la rendre disponible aux processus enfants, vous devez
l'**exporter** :

```bash
# Exporter une variable pour la rendre disponible
# aux processus enfants
export MA_VARIABLE="valeur"

# On peut aussi définir et exporter en une seule ligne
export DATABASE_URL="postgresql://localhost/madb"
export NODE_ENV="development"
export PORT="3000"

# Vérifier qu'une variable est bien définie
echo $DATABASE_URL
printenv DATABASE_URL
```

Voici un diagramme qui illustre la portée des variables :

```mermaid
graph TD
    Shell["Shell (bash)"]
    Locale["Variable locale<br/>message='bonjour'<br/>(non exportée)"]
    Exportee["Variable exportée<br/>export API_KEY='abc123'"]
    Script["Script lancé<br/>./mon_script.sh"]
    Sous["Sous-processus<br/>node app.js"]

    Shell --> Locale
    Shell --> Exportee
    Shell --> Script
    Shell --> Sous

    Locale -. "Invisible" .-> Script
    Locale -. "Invisible" .-> Sous
    Exportee -- "Visible" --> Script
    Exportee -- "Visible" --> Sous
```

#### Définir une variable pour une seule commande

Il est parfois utile de passer une variable uniquement le temps
d'une commande, sans modifier l'environnement global :

```bash
# Syntaxe : VARIABLE=valeur commande
NODE_ENV=production node server.js

# Plusieurs variables possibles
DEBUG=true PORT=8080 node server.js

# La variable n'existe plus après la commande
echo $NODE_ENV   # Vide (si non défini avant)
```

Cette technique est très utilisée dans les pipelines CI/CD et les
scripts de déploiement pour basculer entre environnements.

#### Supprimer une variable

```bash
# Supprimer une variable de l'environnement
unset MA_VARIABLE

# Vérifier qu'elle est bien supprimée
echo $MA_VARIABLE  # N'affiche rien
```

#### Exemple pratique {id="exemple-pratique-1"}

Voici un scénario typique : configurer l'environnement d'une
application Node.js en développement.

```bash
# Définir les variables pour une session de développement
export NODE_ENV="development"
export PORT="3000"
export DATABASE_URL="postgresql://localhost:5432/dev_db"
export API_KEY="clé-de-test-non-sensible"
export LOG_LEVEL="debug"

# Vérifier la configuration
echo "Environnement : $NODE_ENV"
echo "Port : $PORT"
echo "Base de données : $DATABASE_URL"

# Lancer l'application (elle lira ces variables)
node server.js
```

Dans l'application Node.js, ces variables sont accessibles via
`process.env` :

```javascript
// server.js
const port = process.env.PORT || 3000;
const env = process.env.NODE_ENV || 'development';
const dbUrl = process.env.DATABASE_URL;

console.log(`Démarrage en mode ${env} sur le port ${port}`);
```

#### Exercice 1

Vous devez préparer l'environnement pour lancer une application
Python Flask. L'application attend les variables suivantes :
`FLASK_ENV` (valeur : `development`), `FLASK_PORT` (valeur : `5000`),
et `SECRET_KEY` (une chaîne de votre choix).

1. Définissez ces trois variables en les exportant
2. Affichez-les avec `printenv` pour vérifier
3. Définissez une quatrième variable `TEMP_VAR` sans l'exporter,
   puis vérifiez qu'elle apparaît avec `echo` mais pas avec
   `printenv` pour un sous-shell

##### Correction exercice 1 {collapsible="true"}

```bash
# Étape 1 : définir et exporter les variables
export FLASK_ENV="development"
export FLASK_PORT="5000"
export SECRET_KEY="ma-cle-secrete-de-dev"

# Étape 2 : vérifier avec printenv
printenv FLASK_ENV
printenv FLASK_PORT
printenv SECRET_KEY

# On peut aussi tout voir d'un coup avec env et grep
env | grep FLASK

# Étape 3 : variable non exportée
TEMP_VAR="je suis locale"

# Visible dans le shell courant
echo $TEMP_VAR           # Affiche : je suis locale

# Invisible via printenv (non dans l'environnement)
printenv TEMP_VAR        # N'affiche rien

# Pour prouver qu'elle n'est pas exportée, lancer un sous-shell
bash -c 'echo $TEMP_VAR' # Affiche rien (le sous-shell ne la voit pas)
bash -c 'echo $FLASK_ENV' # Affiche : development (exportée)
```

La différence clé : `export` copie la variable dans
l'environnement transmis aux processus enfants. Sans `export`,
la variable reste locale au shell courant.

---

### La variable PATH : le guide du shell

Si vous deviez expliquer une seule variable d'environnement à un
développeur débutant, ce serait `PATH`. Comprendre `PATH`, c'est
comprendre pourquoi certaines commandes fonctionnent et d'autres
non, et c'est savoir résoudre la majorité des problèmes d'"outil
introuvable".

Imaginez une bibliothèque avec des milliers de livres répartis dans
plusieurs salles. Quand vous cherchez un titre, la bibliothécaire
vérifie les salles dans un ordre précis : salle A, puis salle B,
puis salle C. Elle s'arrête à la première salle où elle trouve le
livre. Si le livre n'est dans aucune salle de sa liste, elle dit
"introuvable". `PATH` fonctionne exactement ainsi.

#### Comprendre PATH

`PATH` est une liste de répertoires séparés par des `:`. Quand vous
tapez une commande, le shell parcourt ces répertoires de gauche à
droite et s'arrête au premier endroit où il trouve un fichier
exécutable portant ce nom.

```bash
# Afficher le PATH actuel
echo $PATH

# Exemple de sortie typique :
# /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
```

Voici comment le shell résout une commande :

```mermaid
graph TD
    Saisie["Vous tapez : git status"]
    Check1["Cherche git dans<br/>/usr/local/sbin"]
    Check2["Cherche git dans<br/>/usr/local/bin"]
    Check3["Cherche git dans<br/>/usr/bin"]
    Found["Trouvé !/usr/bin/git<br/>Exécution"]
    NotFound["command not found: git"]

    Saisie --> Check1
    Check1 -- "Pas trouvé" --> Check2
    Check2 -- "Pas trouvé" --> Check3
    Check3 -- "Trouvé !" --> Found
    Check3 -- "Pas trouvé (fin de PATH)" --> NotFound
```

```bash
# Vérifier où se trouve un exécutable
which git
# Résultat : /usr/bin/git

which node
# Résultat : /home/alice/.nvm/versions/node/v20/bin/node
# (si nvm est configuré correctement dans PATH)

# Si la commande est introuvable
which mon-outil
# Résultat : rien (ou "mon-outil not found")
```

#### Ajouter un répertoire au PATH

Lorsque vous installez un outil dans un répertoire non standard,
vous devez ajouter ce répertoire au `PATH` :

```bash
# Ajouter un répertoire à la fin du PATH
# (vérifié en dernier — priorité basse)
export PATH="$PATH:/nouveau/chemin"

# Ajouter un répertoire au début du PATH
# (vérifié en premier — priorité haute)
export PATH="/nouveau/chemin:$PATH"

# Exemples réels :
# Ajouter les binaires Go
export PATH="$PATH:/usr/local/go/bin"

# Ajouter les binaires NVM Node
export PATH="$PATH:$HOME/.nvm/versions/node/v20/bin"

# Ajouter les scripts locaux du projet
export PATH="$PATH:./node_modules/.bin"
```

<warning>
Attention à toujours inclure `$PATH` dans la nouvelle valeur.
Si vous écrivez simplement `export PATH="/nouveau/chemin"`, vous
écrasez le PATH existant et perdez l'accès à toutes les commandes
système !
</warning>

#### L'ordre de priorité dans PATH

L'ordre des répertoires dans `PATH` a de l'importance. Si deux
versions d'un même programme existent dans des répertoires
différents, c'est la première trouvée qui est utilisée.

```bash
# Cas courant avec Python : plusieurs versions installées
which python3
# /usr/bin/python3 (version système)

# Après avoir activé un environnement virtuel :
source mon_venv/bin/activate
which python3
# /home/alice/mon_projet/mon_venv/bin/python3
# (le venv s'est ajouté en tête de PATH)

echo $PATH
# /home/alice/mon_projet/mon_venv/bin:/usr/bin:/bin:...
# ↑ venv en premier, donc prioritaire
```

#### Exemple pratique {id="exemple-pratique-2"}

Configuration d'un environnement de développement complet avec
plusieurs outils installés hors gestionnaire de paquets :

```bash
# Situation : développeur qui a installé :
# - Go dans /usr/local/go
# - NVM avec Node 20
# - Un dossier de scripts personnels dans ~/bin

# Vérifier le PATH actuel
echo $PATH

# Ajouter Go
export PATH="$PATH:/usr/local/go/bin"

# Ajouter Node via NVM
export PATH="$PATH:$HOME/.nvm/versions/node/v20/bin"

# Ajouter les scripts personnels
export PATH="$HOME/bin:$PATH"  # En tête pour priorité max

# Vérifier que tout est accessible
which go      # /usr/local/go/bin/go
which node    # /home/alice/.nvm/versions/node/v20/bin/node
which npm     # /home/alice/.nvm/versions/node/v20/bin/npm

# Afficher le PATH résultant (formaté pour lisibilité)
echo $PATH | tr ':' '\n'
```

La commande `tr ':' '\n'` remplace les `:` par des retours à la
ligne pour lire le PATH plus facilement.

#### Exercice 2

Vous venez d'installer Java SDK dans `/opt/java/jdk-21/bin` et
vous avez un dossier de scripts de déploiement dans `~/deploy/bin`.
Vous voulez que vos scripts aient priorité sur les outils système,
mais que Java soit cherché après les outils système habituels.

Écrivez la commande pour configurer correctement votre PATH.
Vérifiez ensuite que `java` est accessible avec `which`.

##### Correction exercice 2 {collapsible="true"}

```bash
# Scripts de déploiement : en tête (priorité haute)
# Java : à la fin (après les outils système)
export PATH="$HOME/deploy/bin:$PATH:/opt/java/jdk-21/bin"

# Vérification
which java
# Résultat : /opt/java/jdk-21/bin/java

# Vérifier l'ordre complet
echo $PATH | tr ':' '\n'
# Résultat attendu (ordre) :
# /home/alice/deploy/bin    ← priorité haute (scripts perso)
# /usr/local/sbin           ← outils système habituels
# /usr/local/bin
# /usr/sbin
# /usr/bin
# /sbin
# /bin
# /opt/java/jdk-21/bin      ← Java en dernier (priorité basse)

# Note : ces modifications disparaissent à la fermeture
# du terminal. Pour les rendre permanentes, il faut les
# ajouter dans ~/.bashrc (module suivant).
```

**Point important** : les modifications apportées avec `export`
dans un terminal sont **temporaires**. Elles disparaissent quand
vous fermez ce terminal. Pour les rendre permanentes, vous devrez
les placer dans les fichiers de configuration du shell, que vous
allez découvrir dans la partie suivante.

---

## Exercice final

Vous travaillez sur un projet d'API REST développé en Node.js.
L'application utilise les variables d'environnement suivantes pour
sa configuration :

- `NODE_ENV` : environnement (`development`)
- `PORT` : port d'écoute (`4000`)
- `DATABASE_URL` : URL de connexion PostgreSQL
  (`postgresql://localhost:5432/todoapi`)
- `JWT_SECRET` : clé de signature des tokens (`dev-secret-key`)
- `LOG_LEVEL` : niveau de verbosité des logs (`debug`)

Vous avez également installé Node.js 20 via nvm dans
`~/.nvm/versions/node/v20/bin` et vous avez des scripts utilitaires
dans `~/scripts/bin`.

**Travail demandé :**

1. Configurez toutes les variables d'environnement nécessaires
2. Vérifiez leur présence avec `env | grep` de manière à voir
   uniquement les variables de votre application
3. Ajustez le PATH pour accéder à Node.js et à vos scripts,
   avec vos scripts en priorité sur Node.js
4. Affichez le PATH reformaté (un répertoire par ligne) et
   vérifiez avec `which node` et `which npm`
5. Simulez le passage en environnement de production en redéfinissant
   `NODE_ENV` en `production` et `LOG_LEVEL` en `warn`
   pour une seule commande (sans modifier l'environnement permanent)

### Correction exercice final {collapsible="true"}

```bash
# ── Étape 1 : variables de l'application ──────────────────────
export NODE_ENV="development"
export PORT="4000"
export DATABASE_URL="postgresql://localhost:5432/todoapi"
export JWT_SECRET="dev-secret-key"
export LOG_LEVEL="debug"

# ── Étape 2 : vérifier les variables ──────────────────────────
# Toutes les variables de l'appli contiennent un mot commun
# On filtre sur les noms connus
env | grep -E "^(NODE_ENV|PORT|DATABASE_URL|JWT_SECRET|LOG_LEVEL)="

# Résultat attendu :
# NODE_ENV=development
# PORT=4000
# DATABASE_URL=postgresql://localhost:5432/todoapi
# JWT_SECRET=dev-secret-key
# LOG_LEVEL=debug

# ── Étape 3 : configuration du PATH ───────────────────────────
# Scripts perso en tête (priorité haute), Node.js à la fin
export PATH="$HOME/scripts/bin:$PATH:$HOME/.nvm/versions/node/v20/bin"

# ── Étape 4 : vérification du PATH ────────────────────────────
# Affichage lisible
echo $PATH | tr ':' '\n'

# Vérification des outils
which node
# /home/alice/.nvm/versions/node/v20/bin/node
which npm
# /home/alice/.nvm/versions/node/v20/bin/npm

# ── Étape 5 : override pour une seule commande ────────────────
# Les variables en préfixe écrasent temporairement les exportées
NODE_ENV=production LOG_LEVEL=warn node server.js

# Après cette commande, les variables sont revenues à leurs
# valeurs d'origine
echo $NODE_ENV    # development (inchangé)
echo $LOG_LEVEL   # debug (inchangé)
```

**Ce qu'il faut retenir :**

- `export` rend une variable visible aux processus enfants
- `VAR=val commande` est un override ponctuel, non permanent
- Le PATH est parcouru de gauche à droite : premier trouvé gagne
- Ces modifications sont temporaires et disparaissent à la
  fermeture du terminal

---

## Conclusion de la partie

Dans cette partie, vous avez découvert les fondements du système
de variables d'environnement sous Linux. Vous savez désormais
distinguer une variable locale d'une variable exportée, lire et
modifier les variables existantes, et comprendre le rôle crucial
de `PATH` dans la résolution des commandes.

La variable `PATH` est sans doute la plus importante de toutes :
elle conditionne l'accès à tous les outils que vous utilisez au
quotidien. Savoir la lire et la modifier correctement vous permettra
de configurer de nouveaux environnements de développement sans
jamais être bloqué par un "command not found" inexpliqué.

Ces modifications restent cependant temporaires. Dans la partie
suivante, vous allez apprendre à les rendre permanentes en les
inscrivant dans les fichiers de configuration du shell.
