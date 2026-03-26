# Historique et complétion

## Introduction

Imaginez un pianiste qui, à chaque répétition, recommencerait ses gammes
depuis le début, sans jamais tirer parti de ce qu'il a déjà joué. Personne
ne travaillerait ainsi. Et pourtant, beaucoup de développeurs retapent
intégralement des commandes qu'ils ont déjà saisies des dizaines de fois.

Le shell conserve un historique de toutes vos commandes. Il propose une
complétion automatique pour les commandes, les fichiers et les options. Ce
sont des fonctionnalités fondamentales que la majorité des utilisateurs
sous-exploitent. Cette partie vous montre comment en tirer le meilleur
parti pour transformer votre façon de travailler au terminal.

L'objectif n'est pas de mémoriser de nouveaux raccourcis, mais de
comprendre la logique derrière ces mécanismes pour les adopter
naturellement, comme un pianiste finit par ne plus penser aux notes qu'il
joue.

### L'historique des commandes

Avez-vous déjà cherché une commande que vous aviez tapée il y a quelques
jours ? Vous souvenez-vous vaguement qu'elle commençait par `docker` et
impliquait un nom de réseau, mais les détails vous échappent. Plutôt que
de chercher dans vos notes ou de tout reconstituer, le shell garde une
trace de tout ce que vous avez saisi.

Bash stocke l'historique de vos commandes dans le fichier `~/.bash_history`.
Il est chargé en mémoire à l'ouverture d'un terminal, et les nouvelles
commandes y sont ajoutées à la fermeture de la session.

#### Consulter et rechercher dans l'historique

La commande `history` affiche la liste numérotée de toutes vos commandes
passées :

```bash
history
```

```
  485  git status
  486  git add .
  487  git commit -m "fix: correction de l'authentification"
  488  git push origin main
  489  docker compose up -d
  490  docker compose logs -f api
```

Chaque commande est précédée de son numéro. Vous pouvez relancer
directement une commande par son numéro :

```bash
# Relancer la commande numéro 489
!489
```

Mais la vraie puissance vient de la recherche. La notation `!` permet
de retrouver et relancer des commandes par leur début :

```bash
# Relancer la dernière commande commençant par "docker"
!docker

# Relancer la dernière commande commençant par "git commit"
!git commit
```

Pour filtrer l'historique, combinez `history` avec `grep` :

```bash
# Retrouver toutes les commandes liées à docker
history | grep docker

# Retrouver toutes les commandes liées à un port
history | grep "3000"
```

#### La recherche inversée : Ctrl+R

C'est l'outil le plus puissant et le plus sous-utilisé du terminal.
`Ctrl+R` ouvre une recherche interactive dans l'historique. À mesure que
vous tapez, le shell affiche la commande la plus récente correspondant à
votre saisie.

```bash
# Appuyez sur Ctrl+R
# Le prompt change :
(reverse-i-search)`':
# Tapez "docker run"
(reverse-i-search)`docker run': docker run -d -p 8080:80 --name nginx nginx
```

Naviguer dans les résultats :

- Appuyez à nouveau sur `Ctrl+R` pour remonter aux occurrences plus
  anciennes
- `Ctrl+S` pour redescendre (si votre terminal le supporte)
- `Entrée` pour exécuter la commande trouvée
- `Ctrl+G` ou `Echap` pour annuler la recherche
- Flèches gauche/droite pour éditer la commande avant de l'exécuter

#### Exemple pratique {id="exemple-pratique-1"}

Scénario : vous avez déployé une stack Docker il y a deux jours avec une
commande complexe. Vous devez la relancer.

```bash
# Appuyez sur Ctrl+R et tapez les premiers mots dont vous vous souvenez
# Exemple de frappe : "compose up"
(reverse-i-search)`compose up': docker compose -f docker-compose.prod.yml \
    up -d --build --remove-orphans
```

En deux frappes, vous retrouvez la commande exacte, prête à être exécutée
ou modifiée.

#### Exercice 1

Ouvrez un terminal et tapez une dizaine de commandes variées (`ls`, `pwd`,
`echo "bonjour"`, `date`, `whoami`, etc.). Ensuite :

1. Affichez les 5 dernières commandes de votre historique
2. Retrouvez la commande `echo` avec `Ctrl+R`
3. Retrouvez toutes les commandes contenant "date" avec `history | grep`
4. Relancez la commande `echo` par son numéro dans l'historique

##### Correction exercice 1 {collapsible="true"}

```bash
# Afficher les 5 dernières commandes
history 5

# Retrouver echo avec Ctrl+R
# Appuyer sur Ctrl+R, puis taper "echo"

# Filtrer l'historique
history | grep "date"

# Relancer par numéro (exemple avec le numéro 42)
!42
```

**Points importants** :
- `history N` affiche les N dernières commandes (et non les N premières)
- La recherche `Ctrl+R` est interactive : chaque lettre affine le résultat
- `!42` exécute immédiatement, sans confirmation : vérifiez le numéro avant
- `!42:p` affiche la commande sans l'exécuter (pratique pour vérifier)

---

### Raccourcis clavier essentiels

Le terminal propose des raccourcis qui permettent d'éditer une commande
sans retaper depuis le début. Ces raccourcis sont inspirés de l'éditeur
Emacs et fonctionnent dans la grande majorité des terminaux.

#### Déplacement dans la ligne

| Raccourci | Action |
|-----------|--------|
| `Ctrl+A` | Aller au début de la ligne |
| `Ctrl+E` | Aller à la fin de la ligne |
| `Alt+B` | Reculer d'un mot |
| `Alt+F` | Avancer d'un mot |
| `Ctrl+← / →` | Déplacement mot par mot (selon le terminal) |

#### Édition de la ligne

| Raccourci | Action |
|-----------|--------|
| `Ctrl+U` | Supprimer du curseur jusqu'au début de ligne |
| `Ctrl+K` | Supprimer du curseur jusqu'à la fin de ligne |
| `Ctrl+W` | Supprimer le mot à gauche du curseur |
| `Alt+D` | Supprimer le mot à droite du curseur |
| `Ctrl+Y` | Coller le texte précédemment supprimé |
| `Ctrl+_` | Annuler la dernière modification |

#### Arguments de la commande précédente

```bash
# Créer un répertoire
mkdir -p /var/log/monapp/debug

# Aller dans le répertoire qu'on vient de créer
# Alt+. insère le dernier argument de la commande précédente
cd     # puis Alt+. => cd /var/log/monapp/debug

# Equivalent avec $!
cd "$!"
```

```bash
# Exemple : créer un fichier puis l'éditer
touch /etc/nginx/conf.d/monapp.conf
nano !$    # !$ = dernier argument => nano /etc/nginx/conf.d/monapp.conf
```

#### Relancer avec sudo

Un grand classique : vous exécutez une commande et obtenez
`Permission denied`. Plutôt que de retaper toute la commande :

```bash
# Commande initiale (oubli du sudo)
apt install nginx
# Permission denied

# Relancer avec sudo grâce à !!
sudo !!
# Équivalent à : sudo apt install nginx
```

#### Exercice 2

Tapez la commande suivante et entraînez-vous à la modifier avec les
raccourcis uniquement (sans les flèches) :

```bash
echo "Bonjour le monde depuis le terminal Linux"
```

1. Allez au début de la ligne (`Ctrl+A`)
2. Revenez à la fin (`Ctrl+E`)
3. Supprimez le dernier mot (`Ctrl+W`)
4. Supprimez tout depuis le curseur jusqu'au début (`Ctrl+U`)

##### Correction exercice 2 {collapsible="true"}

Il n'y a pas de code à produire pour cet exercice — c'est de la pratique
gestuelle. Voici les étapes commentées :

- `Ctrl+A` : le curseur saute au `e` de `echo`
- `Ctrl+E` : le curseur revient après le guillemet fermant
- `Ctrl+W` : supprime `Linux"` (le dernier "mot", séparateur = espace)
- `Ctrl+U` : efface tout ce qui précède le curseur

**Astuce** : ces raccourcis fonctionnent aussi dans de nombreux champs
texte des navigateurs et dans la plupart des outils de terminal. Les
apprendre une fois vous servira partout.

---

### La complétion automatique (Tab)

La touche Tab déclenche la complétion automatique. C'est l'une des
fonctionnalités les plus efficaces du shell pour éviter les fautes de
frappe et accélérer la saisie.

#### Complétion de base

```bash
# Compléter un nom de commande
sys    # Tab => systemctl

# Compléter un chemin
ls /etc/ngi    # Tab => ls /etc/nginx/

# Si plusieurs possibilités, Tab Tab les affiche toutes
ls /etc/n      # Tab Tab =>
# nginx/
# nftables.conf
# nsswitch.conf
# ntp.conf
```

#### Complétion contextuelle

Avec le paquet `bash-completion`, la complétion devient intelligente :
elle connaît les options et arguments valides de chaque commande.

```bash
# Installer bash-completion (Ubuntu/Debian)
sudo apt install bash-completion

# Activer dans ~/.bashrc si pas déjà fait
source /etc/bash_completion
```

Une fois installé :

```bash
# Complétion des branches Git
git checkout f    # Tab => affiche les branches commençant par "f"

# Complétion des images Docker
docker run ngi    # Tab => nginx, nginx:alpine, etc.

# Complétion des services systemctl
systemctl start ngi    # Tab => nginx.service

# Complétion des options
git commit --    # Tab Tab => liste toutes les options disponibles
```

#### Exemple pratique {id="exemple-pratique-2"}

Utilisation de la complétion dans un flux de travail réel :

```bash
# Naviguer rapidement dans une arborescence profonde
cd /va    # Tab
cd /var/
cd /var/lo    # Tab
cd /var/log/
cd /var/log/ngi    # Tab
cd /var/log/nginx/

# Résultat : navigation en 6 frappes supplémentaires (a, Tab, lo, Tab,
# ngi, Tab) au lieu de 13 caractères complets
```

---

### Configurer l'historique

Par défaut, Bash conserve 500 commandes en mémoire et 500 dans le fichier.
Pour un usage professionnel, ces valeurs sont trop faibles. Voici une
configuration recommandée à ajouter dans `~/.bashrc` :

```bash
# Taille de l'historique en mémoire
export HISTSIZE=10000

# Taille du fichier d'historique
export HISTFILESIZE=20000

# Ignorer les doublons et les commandes commençant par un espace
export HISTCONTROL=ignoreboth

# Ajouter à l'historique au lieu d'écraser
shopt -s histappend

# Format de date dans l'historique (optionnel, utile pour le debug)
export HISTTIMEFORMAT="%Y-%m-%d %H:%M:%S "
```

Avec `HISTCONTROL=ignoreboth` :
- `ignoredups` : ne pas enregistrer les doublons consécutifs
- `ignorespace` : ne pas enregistrer les commandes commençant par un espace
  (pratique pour les commandes sensibles)

```bash
#  Ma commande sensible n'ira pas dans l'historique
 export TOKEN="ma-cle-secrete"
```

---

## Exercice final

Vous travaillez sur un projet Node.js déployé sur un serveur. Vous devez
réaliser une série d'opérations courantes de manière productive.

**Contexte** : vous avez accès à un terminal et vous devez démontrer votre
maîtrise de l'historique et de la complétion.

Réalisez les opérations suivantes en utilisant au maximum les raccourcis
et l'historique, en évitant de retaper intégralement les commandes :

1. Tapez la commande `mkdir -p ~/projets/demo/src && cd ~/projets/demo`
2. Créez un fichier `index.js` avec `touch`
3. Retournez dans votre répertoire home avec `cd ~`
4. Retournez dans `~/projets/demo` en utilisant `cd -`
5. Retrouvez la commande `mkdir` de l'étape 1 avec `Ctrl+R` et
   changez `demo` en `demo2` avec les raccourcis clavier uniquement
6. Configurez votre historique pour conserver 10 000 commandes et
   ignorer les doublons (dans `~/.bashrc`)

### Correction exercice final {collapsible="true"}

```bash
# Étape 1
mkdir -p ~/projets/demo/src && cd ~/projets/demo

# Étape 2
touch index.js

# Étape 3
cd ~

# Étape 4
cd -

# Étape 5 :
# Ctrl+R, taper "mkdir"
# Quand la commande apparaît, appuyer sur la flèche gauche
# Utiliser Alt+B pour reculer mot par mot jusqu'à "demo"
# Ctrl+W pour supprimer "demo"
# Taper "demo2"
# Entrée

# Étape 6 : ajouter dans ~/.bashrc
cat >> ~/.bashrc << 'EOF'
export HISTSIZE=10000
export HISTFILESIZE=20000
export HISTCONTROL=ignoreboth
shopt -s histappend
EOF

source ~/.bashrc
```

**Ce qu'il faut retenir** :
- `cd -` est le retour arrière de la navigation (indispensable)
- `Ctrl+R` + édition est souvent plus rapide que de retaper
- La configuration de l'historique se fait une fois et profite toujours

## Conclusion de la partie

L'historique et la complétion sont les fondations de la productivité au
terminal. Ces fonctionnalités existent depuis les origines de Bash et
restent parmi les plus efficaces, à condition d'être utilisées
consciemment.

`Ctrl+R` mérite d'être réflexe : dès que vous cherchez une commande
passée, c'est le premier geste à faire. Les raccourcis d'édition (`Ctrl+A`,
`Ctrl+E`, `Ctrl+W`, `Ctrl+U`) permettent de modifier une commande sans
jamais quitter le clavier pour la souris.

La complétion automatique, enrichie par `bash-completion`, transforme la
saisie des commandes complexes en une expérience fluide. Enfin, une bonne
configuration de l'historique garantit que rien n'est perdu et que les
commandes sensibles restent hors de portée des regards indiscrets.
