# Conclusion — Module 5

## Récapitulatif du module

Ce module vous a accompagné dans la découverte et la maîtrise des
éditeurs de texte en ligne de commande, une compétence fondamentale
pour tout développeur travaillant dans un environnement Linux.

Vous avez progressé de l'éditeur le plus accessible (`nano`) à
l'éditeur le plus universel (`vim`), en passant par les stratégies
de choix d'outil selon le contexte.

**Ce que couvre ce module et où le retrouver :**

La **Partie 1 — nano** vous a montré comment créer, modifier et
sauvegarder des fichiers de manière simple et fiable. Vous y avez
appris les raccourcis essentiels, la configuration via `~/.nanorc`
et la recherche/remplacement.

La **Partie 2 — vim** vous a introduit à la logique des modes et
aux commandes de navigation, d'édition et de substitution. Le
fichier `~/.vimrc` minimal vous permet désormais d'utiliser `vim`
dans des conditions confortables.

La **Partie 3 — Choisir le bon éditeur** vous a donné les critères
de décision pour choisir rapidement et avec confiance entre `nano`,
`vim`, `vi` et VS Code selon votre contexte.

Le **TP** vous a mis en situation réaliste : configuration d'un
serveur de staging en SSH, en combinant les trois outils de manière
complémentaire.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Dans `nano`, quel raccourci permet de sauvegarder
le fichier en cours d'édition ?

A. `Ctrl+S`
B. `Ctrl+W`
C. `Ctrl+O`
D. `Ctrl+X`

---

**Question 2** : Vous ouvrez `vim` par erreur et vous vous retrouvez
en mode Normal avec du texte s'affichant bizarrement. Que faites-vous
en premier pour retrouver une situation normale ?

A. Fermer le terminal et en ouvrir un nouveau
B. Appuyer sur `Echap` plusieurs fois, puis taper `:q!`
C. Appuyer sur `Ctrl+C` puis taper `:quit`
D. Taper `exit` puis `Entrée`

---

**Question 3** : Dans `vim`, quelle commande remplace toutes les
occurrences de "dev" par "prod" dans l'ensemble du fichier ?

A. `:%s/dev/prod`
B. `/dev/prod/g`
C. `:s/dev/prod/g`
D. `:%s/dev/prod/g`

---

**Question 4** : Vous êtes connecté en SSH sur un conteneur Alpine
Linux minimal. Vous devez modifier un fichier de configuration.
Quelle commande allez-vous utiliser en premier pour savoir quel
éditeur est disponible ?

A. `nano --version`
B. `which nano vim vi`
C. `ls /usr/bin/editors`
D. `apt list --installed | grep editor`

---

**Question 5** : Dans `vim`, en mode Normal, quelle combinaison de
touches copie 3 lignes consécutives à partir du curseur ?

A. `3cc`
B. `copy 3`
C. `3yy`
D. `y3`

---

### Questions ouvertes

**Question 1** : Expliquez la différence fondamentale de
fonctionnement entre `nano` et `vim`. Pourquoi cette différence
est-elle source de confusion pour les nouveaux utilisateurs de
`vim` ?

---

**Question 2** : Dans quel contexte professionnel concret un
développeur CDA sera-t-il obligé d'utiliser un éditeur en ligne
de commande plutôt que VS Code ? Donnez au moins deux exemples.

---

**Question 3** : Vous devez modifier un fichier de configuration
sur un serveur distant. Que vérifiez-vous en premier, et comment
choisissez-vous votre éditeur ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`Ctrl+O` est le raccourci "Write Out" de nano, qui sauvegarde le
fichier. Nano demande ensuite de confirmer le nom du fichier (appuyez
sur `Entrée` pour confirmer). `Ctrl+X` est pour quitter (et propose
de sauvegarder si des modifications existent). `Ctrl+S` n'existe
pas dans nano. `Ctrl+W` est la recherche.

#### Réponse 2 : **B**

`Echap` ramène toujours en mode Normal depuis n'importe quel autre
mode. C'est la touche de "sécurité" de vim. Une fois en mode Normal,
`:q!` permet de quitter sans sauvegarder (le `!` force la sortie
même avec des modifications non sauvegardées). `Ctrl+C` interrompt
une commande en cours mais ne quitte pas vim. `exit` est une commande
du shell, pas de vim.

#### Réponse 3 : **D**

`:%s/dev/prod/g` est la syntaxe complète : `%` signifie "sur tout
le fichier", `s` est la commande de substitution, et `g` (global)
remplace toutes les occurrences de chaque ligne. Sans `%`, la
substitution ne s'applique qu'à la ligne courante. Sans `g`, seule
la première occurrence de chaque ligne est remplacée.

#### Réponse 4 : **B**

`which nano vim vi` vérifie en une seule commande la disponibilité
des trois éditeurs courants. Si la commande retourne un chemin, elle
est disponible. Sur Alpine, `apt` n'est pas disponible (c'est `apk`),
ce qui élimine la réponse D. Il n'existe pas de commande
`ls /usr/bin/editors`.

#### Réponse 5 : **C**

En vim, `yy` copie (yank) la ligne courante. Préfixé par un nombre,
`3yy` copie 3 lignes à partir du curseur. Après `3yy`, la commande
`p` colle les 3 lignes après la ligne courante. `3cc` changerait
(supprimerait et passerait en mode Insertion) 3 lignes. `copy` n'est
pas une commande vim valide en mode Normal.

### Réponses aux questions ouvertes

#### Réponse 1

`nano` fonctionne avec un seul mode : ce que vous tapez s'insère
dans le texte, comme dans un traitement de texte classique. Les
commandes sont accessibles avec `Ctrl+lettre`.

`vim` fonctionne avec plusieurs modes distincts. En mode Normal
(le mode par défaut à l'ouverture), chaque touche est une commande :
`j` descend d'une ligne, `dd` supprime la ligne, etc. Il faut
explicitement passer en mode Insertion (avec `i`, `a`, `o`...) pour
saisir du texte, puis revenir en mode Normal avec `Echap`.

La confusion vient du fait que les nouveaux utilisateurs présument
que `vim` fonctionne comme `nano` : ils tapent des lettres et se
retrouvent à exécuter des commandes au lieu d'écrire du texte. La
solution : toujours commencer par appuyer sur `i` pour entrer en
mode Insertion, et sur `Echap` pour en sortir.

#### Réponse 2

Deux situations fréquentes pour un développeur CDA :

Premièrement, la connexion SSH à un serveur de production ou de
staging. Dans ce contexte, VS Code nécessite soit une extension
"Remote SSH" (qui n'est pas toujours autorisée ou disponible), soit
un bureau graphique (absent sur un serveur). L'éditeur en ligne de
commande est le seul outil disponible pour modifier un fichier de
configuration, corriger une variable d'environnement ou éditer un
fichier systemd.

Deuxièmement, le travail à l'intérieur d'un conteneur Docker en
cours d'exécution. Lorsqu'un conteneur pose problème, un développeur
peut s'y connecter avec `docker exec -it <id> bash` pour investiguer
et effectuer des corrections temporaires. L'interface est un terminal
brut, sans accès à VS Code.

#### Réponse 3

La première étape est de vérifier les éditeurs disponibles avec
`which nano vim vi`. En parallèle, vérifiez vos droits sur le
fichier avec `ls -la fichier` : si vous n'avez pas les droits
d'écriture, vous devrez utiliser `sudo` quel que soit l'éditeur.

Pour le choix : si `nano` est disponible et que la modification est
simple (changer une valeur, ajouter une ligne), choisissez `nano`.
Si la modification implique des remplacements multiples ou des
patterns complexes (corriger plusieurs erreurs dans un script,
renommer une variable partout), `vim` et sa commande `:%s` seront
plus efficaces. Si ni l'un ni l'autre n'est disponible, `vi` fera
l'affaire avec les commandes de base `:wq`, `:q!` et `/recherche`.

---

## Conclusion du module

### Ce que vous avez appris

Vous maîtrisez désormais les deux éditeurs en ligne de commande
indispensables pour un développeur CDA :

Avec `nano`, vous savez créer et modifier des fichiers de manière
simple et sécurisée, utiliser les raccourcis de navigation, de
copier-coller et de recherche/remplacement, et configurer
l'éditeur via `~/.nanorc`. Vous êtes opérationnel immédiatement
sur n'importe quel serveur Linux.

Avec `vim`, vous comprenez la logique des modes (Normal, Insertion,
Commande) et savez naviguer sans les flèches, éditer avec les
commandes de base, effectuer des substitutions puissantes avec
`:%s`, et configurer l'éditeur via `~/.vimrc`. Vous ne resterez
plus bloqué dans `vim`.

Vous savez aussi identifier l'éditeur disponible sur un système,
choisir l'outil adapté selon le contexte, et intégrer VS Code
dans votre flux de travail terminal.

Les objectifs du module ont été atteints : vous êtes capable
d'utiliser `nano` pour les modifications rapides (Partie 1), de
naviguer et d'éditer dans `vim` (Partie 2), et de choisir l'éditeur
adapté à chaque situation (Partie 3). Le TP a consolidé ces
compétences dans un scénario professionnel réaliste.

### Aller plus loin

Si `vim` vous a intrigué, explorez `vimtutor` (tapez-le dans votre
terminal : c'est un tutoriel interactif de 30 minutes). Vous pouvez
ensuite vous intéresser aux plugins via `vim-plug` ou `Vundle`, qui
transforment `vim` en IDE complet. Neovim (`nvim`) est une version
moderne de `vim` très populaire dans la communauté des développeurs.

Pour aller encore plus loin dans la maîtrise du terminal, `tmux`
(module 19) vous permettra de gérer plusieurs panneaux et sessions
simultanément, ce qui se combine parfaitement avec un éditeur en
ligne de commande.

### Conseils pour la pratique professionnelle

Forcez-vous à utiliser `nano` ou `vim` pour vos modifications de
configuration, même en local quand VS Code est disponible. Cela
ancre les réflexes avant que vous en ayez besoin en situation
d'urgence sur un serveur de production.

Gardez une copie de votre `~/.vimrc` et `~/.nanorc` dans un dépôt
Git (appelé "dotfiles" dans la communauté). Ainsi, sur tout nouveau
serveur, vous pourrez reconfigurer votre environnement en quelques
secondes avec un simple `git clone`.

En production, préférez toujours `nano` pour les modifications
simples : le risque d'erreur est plus faible qu'avec `vim` si vous
n'êtes pas parfaitement à l'aise. Réservez `vim` pour les tâches
qui justifient sa puissance.

### Ressources complémentaires

- **vimtutor** : tapez `vimtutor` dans votre terminal. Tutoriel
  interactif officiel, inclus dans l'installation de `vim`. 30
  minutes pour les bases solides.

- **OpenVim** : [openvim.com](https://openvim.com) — tutoriel vim
  interactif dans le navigateur, sans installation.

- **Vim Adventures** : [vim-adventures.com](https://vim-adventures.com)
  — apprendre vim à travers un jeu de type RPG. Original et efficace
  pour mémoriser les commandes de navigation.

- **Documentation nano** : `man nano` dans votre terminal, ou la
  page officielle [nano-editor.org](https://www.nano-editor.org).

- **Dotfiles sur GitHub** : recherchez "dotfiles" sur GitHub pour
  vous inspirer de la configuration vim et bash d'autres développeurs.

- **Vim Cheat Sheet** : [vim.rtorr.com](https://vim.rtorr.com) —
  aide-mémoire complet et visuel des commandes vim.

### Mot de fin

Maîtriser les éditeurs en ligne de commande vous distinguera des
développeurs qui paniquent au premier accès SSH sans interface
graphique. Ce n'est pas la compétence la plus glamour du métier,
mais c'est celle qui vous rendra indispensable au moment précis
où un serveur de production ne répond plus à 3h du matin.

Vous avez fait le plus difficile : dépasser la courbe d'apprentissage.
La suite n'est que de la pratique. Bonne route !
