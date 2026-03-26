# Multiplexeurs de terminal

## Introduction

Vous êtes connecté en SSH sur un serveur de production pour déployer une
mise à jour. Vous lancez un build qui prend plusieurs minutes. Soudain,
votre connexion internet coupe pendant trente secondes. Quand vous vous
reconnectez, votre session SSH est terminée. Le build ? Interrompu. Vous
devez tout recommencer.

Ce scénario, tout développeur l'a vécu au moins une fois. Les multiplexeurs
de terminal existent précisément pour éliminer ce problème. Ils permettent
de créer des sessions persistantes sur un serveur, qui continuent de
fonctionner même quand vous vous déconnectez. Vous pouvez vous y rattacher
plus tard, exactement là où vous en étiez.

Mais les multiplexeurs font bien plus : ils permettent de diviser un seul
terminal en plusieurs panneaux, de gérer plusieurs fenêtres dans une même
session, et de passer de l'une à l'autre instantanément. C'est comme avoir
plusieurs moniteurs dans un seul terminal.

Pensez à un chef de projet qui jongle entre plusieurs écrans : emails,
planning, document en cours, messagerie instantanée. `tmux` vous offre
l'équivalent dans votre terminal : une fenêtre de logs, une de commandes,
une d'éditeur, toutes visibles en même temps.

### tmux — terminal multiplexer

`tmux` est le multiplexeur de terminal de référence. Il est présent dans
les dépôts de toutes les distributions Linux modernes et est adopté par
la quasi-totalité des équipes de développement et d'administration système.

#### Installation et premier démarrage

```bash
# Ubuntu / Debian
sudo apt install tmux

# Vérifier la version
tmux -V
```

#### Les concepts fondamentaux

`tmux` s'organise en trois niveaux :

```
Session
├── Fenêtre 0 (window)
│   ├── Panneau gauche (pane)
│   └── Panneau droit (pane)
├── Fenêtre 1
│   └── Panneau unique
└── Fenêtre 2
    ├── Panneau haut
    └── Panneau bas
```

La **session** est le conteneur principal. Elle persiste même quand vous
vous déconnectez. Une session peut contenir plusieurs **fenêtres** (comme
des onglets). Chaque fenêtre peut être divisée en plusieurs **panneaux**.

#### La touche préfixe

Toutes les commandes `tmux` sont précédées d'une **touche préfixe** : par
défaut `Ctrl+B`. Vous appuyez sur `Ctrl+B`, vous relâchez, puis vous
appuyez sur la touche de commande.

```
Ctrl+B, puis c    => créer une nouvelle fenêtre
Ctrl+B, puis d    => se détacher de la session
Ctrl+B, puis %    => diviser verticalement
```

#### Gestion des sessions

```bash
# Créer une nouvelle session nommée
tmux new -s monprojet

# Lister les sessions actives
tmux ls
# Sortie :
# monprojet: 1 windows (created Thu Jan 16 14:30:00 2025)
# staging:   2 windows (created Thu Jan 16 09:00:00 2025)

# Se rattacher à une session
tmux attach -t monprojet
# Ou raccourci :
tmux a -t monprojet

# Se rattacher à la dernière session
tmux attach

# Tuer une session
tmux kill-session -t monprojet
```

#### Raccourcis essentiels dans une session

**Gestion de session** :

| Raccourci | Action |
|-----------|--------|
| `Ctrl+B, d` | Se détacher (la session continue en arrière-plan) |
| `Ctrl+B, s` | Lister et naviguer entre les sessions |
| `Ctrl+B, $` | Renommer la session courante |

**Gestion des fenêtres** :

| Raccourci | Action |
|-----------|--------|
| `Ctrl+B, c` | Créer une nouvelle fenêtre |
| `Ctrl+B, n` | Fenêtre suivante |
| `Ctrl+B, p` | Fenêtre précédente |
| `Ctrl+B, 0-9` | Aller directement à la fenêtre N |
| `Ctrl+B, ,` | Renommer la fenêtre courante |
| `Ctrl+B, w` | Liste des fenêtres (navigation interactive) |
| `Ctrl+B, &` | Fermer la fenêtre courante |

**Gestion des panneaux** :

| Raccourci | Action |
|-----------|--------|
| `Ctrl+B, %` | Diviser verticalement (deux colonnes) |
| `Ctrl+B, "` | Diviser horizontalement (deux lignes) |
| `Ctrl+B, flèches` | Naviguer entre les panneaux |
| `Ctrl+B, z` | Zoom sur le panneau courant (basculer) |
| `Ctrl+B, x` | Fermer le panneau courant |
| `Ctrl+B, {` | Déplacer le panneau vers la gauche |
| `Ctrl+B, }` | Déplacer le panneau vers la droite |

#### Exemple pratique {id="exemple-pratique-3"}

Scénario typique : déployer une application tout en surveillant les logs.

```bash
# 1. Créer une session nommée pour le déploiement
tmux new -s deploy

# 2. Dans le panneau principal : lancer le build
npm run build

# 3. Diviser le terminal horizontalement (Ctrl+B, ")
# Dans le panneau du bas, surveiller les logs en temps réel
tail -f /var/log/nginx/access.log

# 4. Diviser le panneau du bas verticalement (Ctrl+B, %)
# Dans le troisième panneau, surveiller les processus
htop

# 5. Naviguer entre les panneaux avec Ctrl+B + flèches
# 6. Se détacher avec Ctrl+B, d
# La session continue même si vous fermez le terminal
```

Voici la disposition obtenue :

```
+----------------------------------+
|                                  |
|     npm run build en cours       |
|                                  |
+------------------+---------------+
| tail -f access.. |  htop         |
+------------------+---------------+
```

#### Exercice 3

Créez une session `tmux` nommée `exercice` et configurez-la pour simuler
un environnement de développement :

1. Créez la session
2. Renommez la première fenêtre en "editeur"
3. Créez une deuxième fenêtre nommée "serveur"
4. Dans la fenêtre "editeur", divisez le terminal en deux panneaux
   verticaux
5. Dans le panneau gauche, lancez `watch -n 1 date`
6. Naviguez vers le panneau droit et tapez quelques commandes
7. Détachez-vous de la session
8. Listez les sessions actives
9. Rattachez-vous à la session
10. Tuez la session proprement

##### Correction exercice 3 {collapsible="true"}

```bash
# Étape 1 : créer la session
tmux new -s exercice

# Étape 2 : renommer la fenêtre courante
# Ctrl+B, , puis taper "editeur" et Entrée

# Étape 3 : créer une nouvelle fenêtre
# Ctrl+B, c
# Puis la renommer : Ctrl+B, , puis "serveur" et Entrée

# Revenir à la fenêtre editeur
# Ctrl+B, 0

# Étape 4 : diviser verticalement
# Ctrl+B, %

# Étape 5 : dans le panneau gauche
watch -n 1 date

# Étape 6 : passer au panneau droit
# Ctrl+B, →
# Taper des commandes : ls, pwd, etc.

# Étape 7 : se détacher
# Ctrl+B, d

# Étape 8 : lister les sessions
tmux ls

# Étape 9 : se rattacher
tmux attach -t exercice

# Étape 10 : tuer la session
tmux kill-session -t exercice
```

---

### Configuration de tmux

Un fichier de configuration `~/.tmux.conf` permet de personnaliser
entièrement `tmux`. Voici une configuration minimale recommandée pour
les développeurs :

```bash
# Changer la touche préfixe pour Ctrl+A (plus ergonomique)
unbind C-b
set-option -g prefix C-a
bind-key C-a send-prefix

# Activer la souris (scroll, sélection de panneaux)
set -g mouse on

# Numérotation des fenêtres à partir de 1 (plus intuitif)
set -g base-index 1
setw -g pane-base-index 1

# Barre de statut : afficher session, fenêtres, heure
set -g status-right "%H:%M %d-%b-%y"
set -g status-left "[#S] "

# Historique étendu
set -g history-limit 50000

# Recharger la config sans redémarrer
bind r source-file ~/.tmux.conf \; \
    display-message "Config rechargée !"
```

Appliquer la configuration sans redémarrer `tmux` :

```bash
# Depuis l'intérieur de tmux, avec la touche préfixe + :
# Ctrl+B, :
# Puis taper :
source-file ~/.tmux.conf
```

#### Exercice 4

Écrivez un fichier `~/.tmux.conf` qui :

1. Change la touche préfixe de `Ctrl+B` à `Ctrl+A`
2. Active la souris
3. Numérote les fenêtres à partir de 1
4. Affiche l'heure courante dans la barre de statut
5. Ajoute un raccourci `Ctrl+A, r` pour recharger la configuration

##### Correction exercice 4 {collapsible="true"}

```bash
# ~/.tmux.conf

# Touche préfixe : Ctrl+A
unbind C-b
set-option -g prefix C-a
bind-key C-a send-prefix

# Activer la souris
set -g mouse on

# Numérotation à partir de 1
set -g base-index 1
setw -g pane-base-index 1

# Heure dans la barre de statut
set -g status-right " %H:%M "

# Raccourci pour recharger
bind r source-file ~/.tmux.conf \; \
    display-message "Config rechargée !"
```

**Pour appliquer** :

```bash
# Depuis un terminal (hors tmux ou en créant une nouvelle session)
tmux source-file ~/.tmux.conf

# Ou depuis l'intérieur d'une session tmux
# Avec le nouveau raccourci (Ctrl+A, r)
```

---

### screen — l'alternative historique

`screen` est l'ancêtre de `tmux`. Il est présent sur pratiquement tous
les systèmes Unix, y compris ceux où `tmux` n'est pas installé. Sa
connaissance est utile quand on intervient sur des serveurs anciens ou
minimalistes.

```bash
# Créer une session nommée
screen -S masession

# Se détacher
# Ctrl+A, d

# Lister les sessions
screen -ls

# Se rattacher
screen -r masession
```

L'interface est moins ergonomique que `tmux`, mais le principe est
identique. Dans la pratique, `tmux` est préféré pour tout nouveau projet.

---

## Exercice final

Vous administrez un serveur de staging. Vous devez réaliser plusieurs
tâches en parallèle et maintenir votre travail actif même en cas de
déconnexion.

**Contexte** : mise en place d'un environnement de travail complet avec
`tmux` pour administrer un serveur.

1. Créez une session `tmux` nommée `staging`
2. Organisez-la en trois fenêtres : "monitoring", "deploiement", "logs"
3. Dans "monitoring" : divisez en deux panneaux, `htop` à gauche,
   `watch -n 5 df -h` à droite
4. Dans "deploiement" : laissez un shell libre
5. Dans "logs" : lancez `tail -f /var/log/syslog`
   (ou tout autre fichier de log présent sur votre système)
6. Naviguez librement entre les fenêtres et panneaux
7. Détachez-vous
8. Rattachez-vous et vérifiez que tout est intact
9. Créez un `~/.tmux.conf` minimal qui facilite votre travail

### Correction exercice final {collapsible="true"}

```bash
# Étape 1 : créer la session
tmux new -s staging

# Étape 2 : renommer la première fenêtre
# Ctrl+B, , => "monitoring" => Entrée

# Créer la deuxième fenêtre
# Ctrl+B, c => Ctrl+B, , => "deploiement" => Entrée

# Créer la troisième fenêtre
# Ctrl+B, c => Ctrl+B, , => "logs" => Entrée

# Étape 3 : revenir à monitoring
# Ctrl+B, 1

# Diviser verticalement
# Ctrl+B, %

# Dans le panneau gauche :
htop

# Passer au panneau droit (Ctrl+B, →)
watch -n 5 df -h

# Étape 5 : aller dans la fenêtre logs
# Ctrl+B, 3
tail -f /var/log/syslog

# Étape 7 : se détacher
# Ctrl+B, d

# Étape 8 : vérifier et se rattacher
tmux ls
tmux attach -t staging
```

`~/.tmux.conf` minimal :

```bash
# ~/.tmux.conf
set -g mouse on
set -g base-index 1
setw -g pane-base-index 1
set -g history-limit 50000
set -g status-right " %H:%M "
bind r source-file ~/.tmux.conf \; \
    display-message "Rechargé"
```

## Conclusion de la partie

`tmux` est un investissement : quelques heures pour apprendre, des années
de bénéfices. La persistance des sessions est sa fonctionnalité la plus
importante pour le travail sur des serveurs distants. Plus jamais un build
interrompu, plus jamais un processus long perdu à cause d'une coupure
réseau.

La division en panneaux transforme un terminal en un poste de travail
complet. Avec un peu de pratique, vous naviguerez entre les fenêtres et
les panneaux aussi naturellement qu'entre les onglets d'un navigateur.

Prenez le temps de configurer votre `~/.tmux.conf` : c'est un fichier que
vous emporterez d'un serveur à l'autre, et qui reflètera vos habitudes de
travail.
