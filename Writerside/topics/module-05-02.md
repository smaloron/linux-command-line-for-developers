# Partie 2 — vim, l'éditeur omniprésent

## Introduction

Il existe une blague dans le monde des développeurs : "Comment
sort-on de vim ?" La réponse classique ? "On ne sait pas, c'est
pour ça qu'il y a autant de processus vim actifs sur les serveurs
de production."

Cette blague résume l'expérience de nombreux développeurs qui ont
ouvert `vim` par erreur ou par nécessité et ne savaient pas quoi
faire. Pourtant, `vim` est l'éditeur présent sur absolument tous
les systèmes Linux, souvent installé par défaut, et parfois le seul
disponible. Sur un serveur minimal, un conteneur Alpine, ou un
système embarqué, `vim` (ou son ancêtre `vi`) sera là.

Imaginez un pilote de ligne. Il a un cockpit ultramoderne avec
écrans tactiles et automatismes. Mais il sait aussi piloter aux
instruments, en manuel, dans les conditions les plus difficiles.
Cette compétence fondamentale ne disparaît pas avec la technologie.
Maîtriser `vim` en mode basique, c'est votre pilotage aux
instruments.

Dans cette partie, vous apprendrez à naviguer dans `vim`, à passer
d'un mode à l'autre, à éditer, sauvegarder et quitter. Vous
découvrirez aussi quelques fonctionnalités qui font de `vim` un
outil puissant pour les développeurs qui souhaitent aller plus loin.

### Comprendre les modes de vim

`vim` est fondamentalement différent des autres éditeurs. Là où
`nano` est toujours en mode "saisie de texte", `vim` fonctionne
avec des modes distincts. C'est la notion la plus importante à
comprendre, et la source de toute la confusion chez les débutants.

Pensez à un outil multifonction (comme un couteau suisse). Selon
la position du sélecteur, l'outil fait quelque chose de différent :
couper, ouvrir, visser. `vim` fonctionne de la même façon.

Les trois modes principaux sont :

```
Mode Normal     Mode par défaut — chaque touche est une commande
Mode Insertion  Saisie de texte — fonctionne comme un éditeur classique
Mode Commande   Saisir des commandes complexes (:w, :q, :s, etc.)
```

Le diagramme suivant illustre les transitions entre les modes :



![CleanShot 2026-03-26 at 14.05.27@2x.png](CleanShot 2026-03-26 at 14.05.27@2x.png)

<!--
```mermaid
stateDiagram-v2
    direction LR
    [*] --> Normal : Ouverture de vim

    Normal --> Insertion : i, a, o, O, I, A
    Insertion --> Normal : Echap

    Normal --> Commande : touche deux-points
    Commande --> Normal : Entrée ou Echap

    Normal --> Visuel : v, V, Ctrl+V
    Visuel --> Normal : Echap

    Normal --> [*] : ꞉q, ꞉wq, ZZ
```

La règle d'or : **si vous êtes perdu dans vim, appuyez sur `Echap`
plusieurs fois**. Vous reviendrez toujours en mode Normal.

#### Exemple pratique — Premiers pas dans vim {id="exemple-pratique-vim-1"}

Ouvrons vim et effectuons une modification simple :

```bash
vim test.txt
```
-->

Vous vous retrouvez en mode Normal. Voici la séquence pour écrire
du texte :

1. Appuyez sur `i` → vous passez en mode Insertion (le bas de
   l'écran affiche `-- INSÉRER --` ou `-- INSERT --`)
2. Tapez : `Bonjour depuis vim !`
3. Appuyez sur `Echap` → retour en mode Normal
4. Tapez `:w` puis `Entrée` → sauvegarde
5. Tapez `:q` puis `Entrée` → quitter

Ou en une seule commande : `:wq` pour sauvegarder et quitter.

```
Bonjour depuis vim !
~
~
~
:wq
```

Les `~` représentent les lignes vides du fichier. Elles n'ont aucun
contenu.

#### Exercice 1 — Entrer et sortir de vim

Effectuez les actions suivantes :
1. Ouvrez vim avec `vim exercice.txt`
2. Passez en mode Insertion avec `i`
3. Écrivez trois lignes de texte au choix
4. Revenez en mode Normal avec `Echap`
5. Sauvegardez avec `:w`
6. Quittez avec `:q`

Ensuite, rouvrez le fichier et quittez sans sauvegarder en
utilisant `:q!`.

##### Correction exercice 1 {collapsible="true"}

```bash
vim exercice.txt
```

Séquence de touches :
- `i` → mode Insertion
- Taper le texte sur 3 lignes (avec `Entrée` pour les sauts)
- `Echap` → mode Normal
- `:w` puis `Entrée` → sauvegarde
- `:q` puis `Entrée` → quitter

Pour rouvrir et quitter sans sauvegarder :

```bash
vim exercice.txt
```

- `Echap` (pour s'assurer d'être en mode Normal)
- `:q!` puis `Entrée`

Le `!` force l'action même si des modifications non sauvegardées
existent. Vim ne vous demandera pas de confirmation.

---

### Navigation en mode Normal

En mode Normal, chaque touche du clavier déclenche une action. La
navigation est l'une des forces de `vim` : une fois maîtrisée, elle
est plus rapide que n'importe quel éditeur graphique car vous ne
quittez jamais le clavier.

**Navigation caractère par caractère :**

```
h   Se déplacer à gauche (← )
j   Se déplacer vers le bas (↓)
k   Se déplacer vers le haut (↑)
l   Se déplacer à droite (→)
```

Ces quatre touches sont votre boussole. Elles correspondent à la
position des doigts en home row sur un clavier QWERTY. Sur un
clavier AZERTY, vous pouvez aussi utiliser les flèches directement.

**Navigation par mots et lignes :**

```
w       Mot suivant (début)
b       Mot précédent (début)
e       Fin du mot courant
0       Début de la ligne
^       Premier caractère non-blanc de la ligne
$       Fin de la ligne
```

**Navigation dans le fichier :**

```
gg      Début du fichier
G       Fin du fichier
42G     Aller à la ligne 42
Ctrl+F  Page suivante (Forward)
Ctrl+B  Page précédente (Backward)
H       Haut de l'écran visible (High)
M       Milieu de l'écran visible (Middle)
L       Bas de l'écran visible (Low)
```

**Recherche :**

```
/motif  Chercher vers l'avant
?motif  Chercher vers l'arrière
n       Occurrence suivante
N       Occurrence précédente
*       Chercher le mot sous le curseur (vers l'avant)
#       Chercher le mot sous le curseur (vers l'arrière)
```

**Un multiplicateur puissant :** en mode Normal, vous pouvez
préfixer presque toutes les commandes par un nombre. `5j` descend
de 5 lignes, `3w` avance de 3 mots, `10k` remonte de 10 lignes.
C'est l'une des caractéristiques qui rendent `vim` si efficace.

#### Exercice 2 — Navigation dans vim

Créez un fichier de test avec `seq 1 30 > numbers.txt` (génère un
fichier avec les nombres de 1 à 30, un par ligne), puis ouvrez-le
avec `vim`.

Entraînez-vous à :
1. Aller à la dernière ligne avec `G`
2. Revenir au début avec `gg`
3. Aller à la ligne 15 avec `15G`
4. Chercher le nombre `7` avec `/7`
5. Naviguer vers les occurrences suivantes avec `n`

##### Correction exercice 2 {collapsible="true"}

```bash
# Créer le fichier de test
seq 1 30 > numbers.txt

# Ouvrir dans vim
vim numbers.txt
```

Séquence en mode Normal :
- `G` → curseur sur la ligne 30
- `gg` → curseur sur la ligne 1
- `15G` → curseur sur la ligne 15 (affiche "15")
- `/7` puis `Entrée` → trouve "7" (mais aussi "17", "27")
- `n` → occurrence suivante
- `N` → occurrence précédente

**Note** : la recherche `/7` trouve toutes les occurrences
contenant "7", pas seulement la valeur exacte "7". Pour chercher
exactement "7", utilisez `/^7$` (début de ligne, "7", fin de ligne).

---

### Éditer en mode Insertion et Normal

Entrer dans le mode Insertion depuis le mode Normal peut se faire
de plusieurs façons, chacune positionnant le curseur différemment :

```
i   Insérer avant le curseur
a   Insérer après le curseur (Append)
I   Insérer au début de la ligne
A   Insérer à la fin de la ligne
o   Ouvrir une nouvelle ligne EN DESSOUS (Open)
O   Ouvrir une nouvelle ligne AU-DESSUS
s   Supprimer le caractère sous le curseur et passer en Insertion
```

**Opérations d'édition en mode Normal :**

Ces commandes ne nécessitent pas de passer en mode Insertion. Elles
agissent directement sur le texte :

```
x       Supprimer le caractère sous le curseur (Delete)
dd      Supprimer la ligne entière
D       Supprimer du curseur jusqu'à la fin de la ligne
dw      Supprimer jusqu'au mot suivant
d$      Supprimer jusqu'à la fin de la ligne
d0      Supprimer jusqu'au début de la ligne
yy      Copier la ligne entière (Yank)
yw      Copier jusqu'au mot suivant
p       Coller après le curseur (Put)
P       Coller avant le curseur
u       Annuler (Undo) — peut être répété
Ctrl+R  Refaire (Redo)
r       Remplacer un seul caractère (puis saisir le nouveau)
.       Répéter la dernière commande (très puissant)
```

**La puissance des modificateurs :** comme pour la navigation, vous
pouvez combiner un nombre avec ces commandes. `3dd` supprime 3
lignes, `2yy` copie 2 lignes, `5x` supprime 5 caractères.

#### Exemple pratique — Édition efficace {id="exemple-pratique-vim-2"}

Voici un scénario réaliste : vous devez corriger un fichier de
configuration qui contient des erreurs :

```bash
vim config.ini
```

Contenu initial (avec erreurs) :

```ini
[database]
hostt=localhost
portt=5432
naaaame=myapp

[server]
porttt=8080
```

Correction en mode Normal :
- Positionnez le curseur sur "hostt", tapez `e` pour aller à la
  fin du mot → curseur sur le dernier "t"
- `x` pour supprimer ce "t" en trop
- Pour "portt" : utilisez `/portt` puis `n` pour trouver chaque
  occurrence, et `x` pour supprimer le "t" en trop
- Pour "naaaame" : `r` permet de remplacer, mais ici il faut
  supprimer plusieurs caractères : `4x` supprime les 4 "a" en trop
  d'un coup

```
[database]
host=localhost
port=5432
name=myapp

[server]
port=8080
```

#### Exercice 3 — Édition d'un fichier

Créez un fichier `erreurs.txt` avec `nano` contenant :

```
Ligne un aveve une erreur.
Ligne deux sans erreur.
Ligne trois aveve une autre erreur.
Ligne quatre sans erreur.
Ligne cinq aveve une erreur.
```

Puis ouvrez-le dans `vim` et corrigez les fautes "aveve" en "avec"
en utilisant uniquement le mode Normal (sans passer en Insertion).
Utilisez les commandes de suppression de caractères.

##### Correction exercice 3 {collapsible="true"}

Le mot "aveve" contient un "v" et un "e" en trop. Pour corriger :

**Méthode 1 — Suppression de caractères :**

- Cherchez `/aveve` puis `Entrée`
- Placez le curseur sur le premier "v" en trop (3ème caractère)
- `2x` pour supprimer "ve" (2 caractères)
- `n` pour l'occurrence suivante, répétez `2x`

**Méthode 2 — Commande de substitution (mode Commande) :**

```
:%s/aveve/avec/g
```

Cette commande est plus efficace pour plusieurs occurrences :
- `%` : sur tout le fichier
- `s` : substituer
- `/aveve/avec/` : remplacer "aveve" par "avec"
- `g` : toutes les occurrences de chaque ligne (global)

Sauvegardez avec `:wq`.

**Point pédagogique** : pour les remplacements multiples, la
commande `:s` est bien plus efficace que la correction manuelle.
C'est l'une des raisons pour lesquelles `vim` est si puissant pour
des tâches d'édition en masse.

---

### Les commandes essentielles (mode Commande)

Le mode Commande, accessible avec `:` depuis le mode Normal, offre
des opérations puissantes sur l'ensemble du fichier.

**Fichier :**

```
:w              Sauvegarder
:w nom.txt      Sauvegarder sous un autre nom
:q              Quitter
:q!             Quitter sans sauvegarder (forcer)
:wq             Sauvegarder et quitter
:wq!            Sauvegarder et quitter (forcer)
ZZ              Sauvegarder et quitter (mode Normal, sans :)
```

**Substitution (rechercher-remplacer) :**

```
:s/ancien/nouveau/      Remplacer la 1ère occur. de la ligne courante
:s/ancien/nouveau/g     Remplacer toutes les occur. de la ligne courante
:%s/ancien/nouveau/g    Remplacer dans tout le fichier
:%s/ancien/nouveau/gc   Remplacer avec confirmation pour chaque occur.
:5,15s/ancien/nouveau/g Remplacer entre les lignes 5 et 15
```

**Affichage et navigation :**

```
:set number         Afficher les numéros de ligne
:set nonumber       Masquer les numéros de ligne
:set hlsearch       Surligner les résultats de recherche
:nohlsearch         Désactiver le surlignage temporairement
:syntax on          Activer la coloration syntaxique
:42                 Aller à la ligne 42
```

**Opérations sur les lignes :**

```
:d          Supprimer la ligne courante
:5,10d      Supprimer les lignes 5 à 10
:5,10y      Copier les lignes 5 à 10
```

#### Exercice 4 — Substitution avancée

Vous disposez d'un fichier `urls.txt` contenant une liste d'URLs
de développement :

```
http://dev.monapp.com/api/users
http://dev.monapp.com/api/products
http://dev.monapp.com/api/orders
http://dev.monapp.com/admin
```

Avec une seule commande de substitution dans `vim`, transformez
toutes ces URLs pour pointer vers `prod.monapp.com` au lieu de
`dev.monapp.com`, et remplacez `http` par `https`.

##### Correction exercice 4 {collapsible="true"}

Deux commandes suffisent depuis le mode Commande :

```
:%s/dev\.monapp\.com/prod.monapp.com/g
:%s/http:/https:/g
```

Note : dans la première commande, les points sont échappés avec
`\.` car en expression régulière, `.` signifie "n'importe quel
caractère". L'échapper garantit de ne remplacer que les vrais
points.

Résultat :

```
https://prod.monapp.com/api/users
https://prod.monapp.com/api/products
https://prod.monapp.com/api/orders
https://prod.monapp.com/admin
```

Il est aussi possible de combiner les deux opérations en une seule
commande plus complexe, mais deux commandes successives sont plus
lisibles et moins risquées.

---

### Configuration minimale de vim pour le développement

`vim` est configurable via le fichier `~/.vimrc`. Cette
configuration personnalise `vim` à votre démarrage. Voici une
configuration minimale et commentée, adaptée à un développeur CDA :

```vim
" === Configuration vim pour le développement ===
" Les lignes commençant par " sont des commentaires

" Activer la détection du type de fichier
filetype on
filetype plugin on
filetype indent on

" Coloration syntaxique
syntax enable

" Numérotation des lignes
set number

" Numérotation relative (utile pour les mouvements : 5j, 3k)
" set relativenumber

" Indentation
set tabstop=4        " Taille d'une tabulation
set shiftwidth=4     " Taille d'une indentation automatique
set expandtab        " Convertir les tabulations en espaces
set autoindent       " Hériter de l'indentation de la ligne précédente
set smartindent      " Indentation intelligente pour le code

" Recherche
set ignorecase       " Insensible à la casse par défaut
set smartcase        " Sensible si la recherche contient des majuscules
set hlsearch         " Surligner les résultats
set incsearch        " Recherche en temps réel (pendant la frappe)

" Interface
set ruler            " Afficher la position du curseur
set showmatch        " Surligner la parenthèse/accolade correspondante
set showcmd          " Afficher la commande en cours de frappe
set wildmenu         " Complétion améliorée en mode Commande
set laststatus=2     " Toujours afficher la barre de statut

" Encodage
set encoding=utf-8

" Ne pas créer de fichiers de sauvegarde (optionnel)
" set nobackup
" set noswapfile

" Rendre Echap plus réactif
set timeoutlen=1000
set ttimeoutlen=50
```

Pour appliquer cette configuration sans relancer `vim` :

```
:source ~/.vimrc
```

#### Exemple pratique — Installer et tester la configuration {id="exemple-pratique-vim-3"}

```bash
# Créer ou éditer le fichier de configuration
vim ~/.vimrc
```

Passez en mode Insertion avec `i`, collez la configuration ci-dessus
(Ctrl+Shift+V dans la plupart des terminaux), puis `Echap`, `:wq`.

Vérification :

```bash
vim test.py
```

Vous devriez voir :
- Les numéros de ligne à gauche
- La coloration syntaxique Python
- La barre de statut en bas indiquant la position du curseur

---

## Exercice final de la partie

Votre équipe utilise un script `deploy.sh` dont le contenu comporte
plusieurs problèmes à corriger. Vous devez effectuer toutes les
modifications uniquement avec `vim`, sans utiliser `nano` ni aucun
autre éditeur.

Créez d'abord ce fichier avec `echo` ou `cat` :

```bash
cat > deploy.sh << 'EOF'
#!/bin/bash
# Script de deploiement - VERSION : 1.0.0
# AUTEUR : dev@example.com

ENVIRONNEMENT="STAGING"
PORT="3000"
APP_DIR="/var/www/app"
LOG_FILE="/var/log/deploy.log"

echo "Debut du déploiement sur $ENVIRONNEMENT"

cd $APP_DIR
git pull originn main
npm installll
npm run buildd

systemctl restartt monapp
echo "Deploiement terminé"
EOF
```

Avec `vim`, effectuez les corrections suivantes :
1. Remplacez `STAGING` par `PRODUCTION` dans la variable
   `ENVIRONNEMENT`
2. Corrigez les fautes de frappe : `originn` → `origin`,
   `installll` → `install`, `buildd` → `build`, `restartt` →
   `restart`
3. Ajoutez `echo "$(date) - Déploiement terminé" >> $LOG_FILE`
   comme dernière ligne avant `EOF`
4. Sauvegardez et quittez

### Correction exercice final {collapsible="true"}

```bash
vim deploy.sh
```

**Correction 1 — Substitution de STAGING :**

```
:%s/STAGING/PRODUCTION/g
```

**Correction 2 — Fautes de frappe (quatre substitutions) :**

```
:%s/originn/origin/g
:%s/installll/install/g
:%s/buildd/build/g
:%s/restartt/restart/g
```

Ou en une seule séquence plus rapide avec `/originn` puis `cw`
(change word) + saisie + `Echap` pour chaque mot.

**Correction 3 — Ajouter la ligne finale :**

- `G` pour aller à la dernière ligne
- `o` pour ouvrir une nouvelle ligne en dessous et passer en
  Insertion
- Tapez : `echo "$(date) - Déploiement terminé" >> $LOG_FILE`
- `Echap`

**Sauvegarde :**

```
:wq
```

**Résultat final :**

```bash
#!/bin/bash
# Script de deploiement - VERSION : 1.0.0
# AUTEUR : dev@example.com

ENVIRONNEMENT="PRODUCTION"
PORT="3000"
APP_DIR="/var/www/app"
LOG_FILE="/var/log/deploy.log"

echo "Debut du déploiement sur $ENVIRONNEMENT"

cd $APP_DIR
git pull origin main
npm install
npm run build

systemctl restart monapp
echo "Deploiement terminé"
echo "$(date) - Déploiement terminé" >> $LOG_FILE
```

## Conclusion de la partie

`vim` n'est pas l'éditeur le plus intuitif, mais c'est l'un des
plus universellement disponibles et des plus puissants une fois
maîtrisé. Vous avez appris l'essentiel : comprendre les modes,
naviguer sans les flèches, éditer avec les commandes en mode Normal
et effectuer des substitutions avancées en mode Commande.

Retenez ces trois règles d'or :
- Si vous êtes bloqué, `Echap` plusieurs fois ramène en mode Normal
- `:q!` quitte sans sauvegarder, toujours
- `:wq` sauvegarde et quitte

Avec `vimtutor` (tapez `vimtutor` dans votre terminal), vous
accéderez à un tutoriel interactif intégré d'environ 30 minutes qui
consolide toutes ces notions de manière progressive. C'est la
meilleure façon de gagner en autonomie.
