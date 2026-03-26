# Partie 3 — Choisir le bon éditeur

## Introduction

Vous connaissez maintenant `nano` et `vim`. Mais dans votre
quotidien de développeur, ces deux outils ne sont pas les seuls
que vous utiliserez. La question n'est pas "quel éditeur est le
meilleur ?" mais "quel éditeur est le plus adapté à cette
situation précise ?"

Pensez à un artisan ébéniste. Il possède un marteau, une scie
sauteuse, un rabot et une ponceuse. Il ne choisit pas son outil
préféré pour toutes les tâches : il choisit le bon outil au bon
moment. Utiliser une scie sauteuse pour enfoncer un clou serait
aussi absurde qu'utiliser `vim` pour écrire une application entière
depuis zéro, ou `nano` pour refactoriser un projet de 200 fichiers.

Cette partie vous donne les clés pour prendre cette décision
rapidement et avec confiance, et vous présente `vi` (l'ancêtre de
`vim`) ainsi que l'intégration de VS Code dans le terminal.

### vi — L'ancêtre toujours présent

`vi` est l'ancêtre direct de `vim`. Son nom signifie simplement
"visual editor". Il a été créé en 1976 et est resté pratiquement
inchangé depuis. C'est pourquoi il est présent sur absolument tous
les systèmes Unix et Linux, même les plus anciens ou les plus
minimalistes.

Pourquoi vous en parler si `vim` est disponible ? Parce que vous
rencontrerez des systèmes où seul `vi` est installé : un ancien
serveur de production, un système embarqué, un conteneur Docker
ultra-minimal, un routeur ou un switch réseau accessible en SSH.

**La bonne nouvelle** : sur la quasi-totalité des systèmes modernes,
la commande `vi` lance en réalité `vim` (ou une version compatible).
Vous pouvez vérifier avec :

```bash
# Vérifier ce que lance réellement la commande vi
which vi
ls -la $(which vi)

# Sur Ubuntu/Debian, vi est souvent un lien vers vim.tiny
# vim.tiny est vim sans les fonctionnalités avancées
```

Sur les systèmes vraiment anciens ou minimalistes, `vi` se
comportera comme `vim` en mode de base. Les commandes que vous
avez apprises dans la partie précédente (modes Normal/Insertion,
`:wq`, `:q!`, `/recherche`) fonctionneront de manière identique.

**Différences entre vi et vim :**

```
vi        vim
-------   ------------------------------------------
Absent    Coloration syntaxique
Absent    Annulation multiple (une seule annulation)
Absent    Plug-ins
Absent    Fractionnement de l'écran
Absent    Nombreuses extensions de commandes
Limité    Complétion automatique
```

Pour une utilisation de dépannage ou de modification rapide, `vi`
suffit. Pour le développement au quotidien, `vim` est indispensable.

#### Exercice 1 — Identifier l'éditeur disponible

Sur votre système, identifiez quelle version de `vi`/`vim` est
disponible et vers quoi elle pointe.

```bash
# À exécuter dans votre terminal
which vi
which vim
vi --version | head -5
vim --version | head -5
type vi
type vim
```

Que concluez-vous sur les versions disponibles sur votre système ?

##### Correction exercice 1 {collapsible="true"}

Les résultats typiques sur Ubuntu :

```bash
$ which vi
/usr/bin/vi

$ ls -la /usr/bin/vi
lrwxrwxrwx 1 root root 23 jan 15 10:00 /usr/bin/vi ->
/etc/alternatives/vi

$ vi --version | head -3
VIM - Vi IMproved 8.2 (2019 Dec 12, compiled Mar 08 2024)
Included patches: 1-579
Modified by team+vim@tracker.debian.org

$ type vi
vi est /usr/bin/vi
```

Sur la plupart des Ubuntu modernes, `vi` est un alias vers `vim` ou
`vim.basic`. Sur Alpine Linux (utilisé dans Docker) :

```bash
$ which vi
/usr/bin/vi
$ vi --version | head -1
BusyBox v1.35.0 (2022-11-19 10:13:10 UTC) multi-call binary
```

Dans ce cas, `vi` est fourni par BusyBox, une implémentation
ultra-légère avec des fonctionnalités réduites. Les commandes de
base fonctionnent, mais pas les fonctionnalités avancées de `vim`.

---

### Ouvrir VS Code depuis le terminal

VS Code est probablement votre éditeur principal pour le
développement. Bonne nouvelle : il s'intègre parfaitement au
terminal grâce à la commande `code`.

Une fois VS Code installé et la commande `code` disponible dans
votre PATH, vous pouvez :

```bash
# Ouvrir le répertoire courant dans VS Code
code .

# Ouvrir un fichier spécifique
code fichier.txt

# Ouvrir VS Code et aller à la ligne 42 du fichier
code -g fichier.txt:42

# Ouvrir un dossier précis
code /chemin/vers/projet

# Ouvrir en mode comparaison (diff)
code -d fichier1.txt fichier2.txt

# Ajouter un dossier à l'espace de travail ouvert
code -a /autre/dossier
```

**Ajouter la commande `code` au PATH si elle est absente :**

Sous macOS, ouvrez VS Code, puis : `Cmd+Shift+P` → "Shell Command:
Install 'code' command in PATH".

Sous Linux avec VS Code installé via `.deb` ou `snap`, la commande
`code` est généralement disponible automatiquement.

Vérification :

```bash
which code
code --version
```

#### Exemple pratique — Flux de travail terminal + VS Code {id="exemple-pratique-vscode-1"}

Voici un flux de travail typique d'un développeur CDA qui combine
le terminal et VS Code :

```bash
# 1. Cloner le dépôt depuis le terminal
git clone https://github.com/monorg/monprojet.git
cd monprojet

# 2. Ouvrir le projet dans VS Code pour développer
code .

# 3. Plus tard, en SSH sur le serveur de staging :
#    modifier un fichier de config rapidement avec nano
ssh user@staging-server
nano /etc/nginx/conf.d/monapp.conf
sudo systemctl reload nginx

# 4. En cas de problème urgent sur le serveur :
#    corriger directement avec vim
vim /var/www/app/config/database.yml
```

Ce flux illustre la complémentarité des outils : VS Code pour le
développement en local, nano ou vim pour les interventions rapides
en production.

#### Exercice 2 — Intégration code + terminal

Si VS Code est installé sur votre machine :

1. Naviguez vers un répertoire de projet existant dans le terminal
2. Ouvrez-le dans VS Code avec `code .`
3. Depuis le terminal intégré de VS Code (`` Ctrl+` ``), créez un
   fichier avec `touch test-integration.txt`
4. Observez que le fichier apparaît immédiatement dans l'explorateur
   de fichiers de VS Code
5. Modifiez ce fichier avec `nano` dans le terminal intégré
6. Observez que VS Code détecte la modification externe

##### Correction exercice 2 {collapsible="true"}

```bash
# Dans votre terminal système
mkdir ~/test-vscode && cd ~/test-vscode
code .
```

Dans le terminal intégré de VS Code (`` Ctrl+` ``) :

```bash
touch test-integration.txt
nano test-integration.txt
# Tapez du texte, Ctrl+O, Entrée, Ctrl+X
```

VS Code affiche une notification "Le fichier a été modifié en dehors
de l'éditeur". Cliquez sur "Comparer" ou "Accepter" pour prendre en
compte les modifications.

Ce comportement illustre que le terminal et VS Code partagent le
même système de fichiers : chaque modification dans l'un est
immédiatement visible dans l'autre.

---

### Choisir le bon éditeur selon le contexte

Voici un guide de décision pratique pour choisir votre éditeur
selon la situation :

```mermaid
flowchart TD
    A[Besoin d'éditer un fichier] --> B{Où êtes-vous ?}

    B -->|Machine locale avec GUI| C{Quel type de tâche ?}
    B -->|Serveur distant SSH| D{nano disponible ?}
    B -->|Conteneur Docker| E{Quel outil installé ?}

    C -->|Développement actif| F[VS Code ou IDE]
    C -->|Modification rapide| G[nano ou VS Code]

    D -->|Oui| H[nano]
    D -->|Non| I{vim disponible ?}
    I -->|Oui| J[vim]
    I -->|Non| K[vi]

    E -->|nano/vim| L[Utiliser l'outil dispo]
    E -->|Aucun| M[apt/apk install nano]
```

**Résumé des usages :**

```
Situation                          Éditeur recommandé
---------------------------------  --------------------
Développement actif en local       VS Code / IDE
Modification rapide en local       nano
Serveur distant, nano disponible   nano
Serveur distant, seul vim/vi       vim
Conteneur minimal (Alpine)         vi (BusyBox)
Revue de diff depuis terminal      vim (commande :diff)
Modification de config en urgence  nano (plus sûr)
Scripting Bash complexe            VS Code ou vim
```

#### Exercice 3 — Choisir l'outil adapté

Pour chacun des scénarios suivants, indiquez quel éditeur vous
utiliseriez et justifiez votre choix en une phrase :

1. Vous devez ajouter une variable d'environnement dans le fichier
   `.env` d'un serveur de production auquel vous accédez en SSH
2. Vous développez une nouvelle fonctionnalité dans un projet Node.js
   en local sur votre machine
3. Vous êtes dans un conteneur Alpine Docker et devez modifier un
   fichier de configuration Nginx minimal
4. Vous devez rechercher et remplacer un nom de variable dans 50
   fichiers d'un projet en local

##### Correction exercice 3 {collapsible="true"}

**Scénario 1** : `nano` — modification unique et rapide sur serveur
distant, nano est simple et sans risque d'erreur de mode.

**Scénario 2** : VS Code — développement actif, vous bénéficiez de
l'autocomplétion, du débogueur, des extensions et de l'intégration
Git.

**Scénario 3** : `vi` (fourni par BusyBox) — sur Alpine, c'est
souvent le seul éditeur disponible sans installation supplémentaire.
Si le conteneur a accès à internet : `apk add nano`.

**Scénario 4** : VS Code avec la fonctionnalité "Rechercher et
remplacer dans les fichiers" (`Ctrl+Shift+H`), ou depuis le terminal
avec `sed -i 's/ancienne/nouvelle/g' **/*.js`. Un éditeur graphique
est bien plus adapté pour ce type d'opération en masse sur de
nombreux fichiers.

---

## Exercice final de la partie

Vous devez configurer un outil de ligne de commande pour choisir
et utiliser intelligemment vos éditeurs. Créez un script
`mon-editeur.sh` qui :

1. Accepte un chemin de fichier en argument
2. Vérifie si le fichier existe
3. Si le fichier a l'extension `.json` ou `.js` ou `.ts`, l'ouvre
   avec `code` si la commande est disponible, sinon `vim`
4. Si le fichier a l'extension `.conf` ou `.env` ou `.yml`, l'ouvre
   avec `nano` si disponible, sinon `vim`
5. Pour tout autre type de fichier, l'ouvre avec `nano`
6. Si aucun argument n'est fourni, affiche un message d'utilisation

Rendez le script exécutable et testez-le avec différents types de
fichiers.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# Ouvre un fichier dans l'éditeur le plus adapté selon son type
# Usage : ./mon-editeur.sh <chemin-du-fichier>

set -euo pipefail

# Vérifier qu'un argument est fourni
if [ $# -eq 0 ]; then
    echo "Usage : $0 <chemin-du-fichier>"
    echo "Ouvre le fichier dans l'éditeur adapté à son type."
    exit 1
fi

FICHIER="$1"
EXTENSION="${FICHIER##*.}"

# Vérifier que le fichier existe (ou proposer de le créer)
if [ ! -e "$FICHIER" ]; then
    echo "Le fichier '$FICHIER' n'existe pas."
    read -r -p "Voulez-vous le créer ? (o/n) : " reponse
    if [ "$reponse" != "o" ]; then
        exit 0
    fi
fi

# Choisir l'éditeur selon l'extension
case "$EXTENSION" in
    js|ts|json)
        # Fichiers de développement : VS Code de préférence
        if command -v code > /dev/null 2>&1; then
            echo "Ouverture avec VS Code..."
            code "$FICHIER"
        else
            echo "VS Code absent, ouverture avec vim..."
            vim "$FICHIER"
        fi
        ;;
    conf|env|yml|yaml|ini|cfg)
        # Fichiers de configuration : nano de préférence
        if command -v nano > /dev/null 2>&1; then
            echo "Ouverture avec nano..."
            nano "$FICHIER"
        else
            echo "nano absent, ouverture avec vim..."
            vim "$FICHIER"
        fi
        ;;
    *)
        # Cas par défaut : nano
        echo "Ouverture avec nano..."
        nano "$FICHIER"
        ;;
esac
```

Rendre exécutable et tester :

```bash
chmod +x mon-editeur.sh

# Test avec différents types de fichiers
./mon-editeur.sh config.yml
./mon-editeur.sh app.js
./mon-editeur.sh script.sh
./mon-editeur.sh
```

**Points clés du script** :

- `command -v code > /dev/null 2>&1` vérifie si une commande est
  disponible sans afficher d'erreur si elle est absente
- `${FICHIER##*.}` extrait l'extension du nom de fichier
- `case/esac` est plus adapté qu'une série de `if/elif` pour tester
  plusieurs valeurs possibles d'une même variable

## Conclusion de la partie

Vous disposez maintenant d'une vision claire des outils disponibles
et de leur complémentarité. `nano` pour les modifications rapides et
sûres, `vim` pour la puissance et l'omniprésence, `vi` comme filet
de sécurité ultime, et VS Code pour le développement confortable en
local.

La maîtrise des éditeurs en ligne de commande n'est pas une fin en
soi : c'est un moyen d'être opérationnel dans n'importe quelle
situation. Un développeur qui sait s'adapter à son environnement,
qu'il soit équipé d'une machine puissante ou d'un simple accès SSH,
est un développeur qui rassure son équipe et ses clients.

La prochaine étape est le TP, qui vous plongera dans un scénario
réaliste combinant tous les éditeurs vus dans ce module.
