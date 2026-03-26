# Conclusion

## Récapitulatif du module

Ce module vous a accompagné dans la transformation de votre rapport au
terminal. Vous êtes parti d'un shell fonctionnel mais sous-exploité, et
vous disposez maintenant d'un environnement de travail professionnel,
configuré pour votre efficacité personnelle.

**Partie 1 — Historique et complétion** : vous avez vu que le shell
conserve une trace de toutes vos commandes et propose des outils puissants
pour les retrouver. `Ctrl+R` est le raccourci le plus productif du terminal,
et la configuration de l'historique (`HISTSIZE`, `HISTCONTROL`, `histappend`)
garantit que rien n'est perdu. La complétion par tabulation, enrichie par
`bash-completion`, élimine les fautes de frappe et accélère la saisie des
commandes complexes.

**Partie 2 — Multiplexeurs de terminal** : `tmux` résout deux problèmes
fondamentaux du travail sur des serveurs distants — la persistance des
sessions et la gestion de plusieurs contextes simultanément. La session
nommée, la division en panneaux, et surtout la commande `Ctrl+B, d` (se
détacher) et `tmux attach` (se rattacher) forment le cœur d'un flux de
travail professionnel en SSH.

**Partie 3 — Surveillance et monitoring** : avant d'agir, observer.
`watch` transforme n'importe quelle commande en outil de monitoring.
`time` mesure objectivement les performances. `uptime`, `free`, `vmstat`
donnent les constantes vitales du système en quelques secondes. Ces outils
constituent votre kit de premier diagnostic face à un incident.

**Partie 4 — Outils modernes** : `ripgrep`, `fd`, `bat` et `fzf` ne
remplacent pas les classiques dans votre mémoire, mais les supplantent
dans votre usage quotidien. `rg` est plus rapide que `grep`, `fd` plus
ergonomique que `find`, `bat` plus lisible que `cat`, et `fzf` transforme
n'importe quelle liste en interface de sélection interactive.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande permet de rechercher interactivement
dans l'historique Bash ?

A. `history --search`
B. `grep history`
C. `Ctrl+R`
D. `find ~/.bash_history`

---

**Question 2** : Dans tmux, comment se détache-t-on d'une session tout en
la laissant active en arrière-plan ?

A. `Ctrl+B, q`
B. `Ctrl+B, d`
C. `exit`
D. `Ctrl+B, s`

---

**Question 3** : Quelle variable d'environnement Bash contrôle le nombre
de commandes conservées dans l'historique en mémoire ?

A. `HISTORY_SIZE`
B. `BASH_HISTORY`
C. `HISTLEN`
D. `HISTSIZE`

---

**Question 4** : Quelle commande affiche la charge moyenne du système
sur 1, 5 et 15 minutes ?

A. `load`
B. `cpu-info`
C. `uptime`
D. `vmstat --load`

---

**Question 5** : Quelle option de `rg` (ripgrep) permet d'afficher
uniquement les noms de fichiers contenant une correspondance, sans
afficher les lignes ?

A. `rg --files`
B. `rg -l`
C. `rg --names-only`
D. `rg -f`

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre `real`, `user` et `sys`
dans la sortie de la commande `time`. Dans quel cas `real` peut-il être
beaucoup plus grand que `user + sys` ?

**Question 2** : Vous devez configurer un nouvel environnement de
développement Linux. Listez les étapes de configuration du shell et de
`tmux` que vous effectueriez, en justifiant chaque choix.

**Question 3** : Un collègue dit "je préfère `grep` à `ripgrep` parce que
`grep` est disponible sur tous les systèmes". Comment répondriez-vous, et
quand est-il pertinent d'utiliser l'un ou l'autre ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`Ctrl+R` ouvre la recherche inversée interactive (reverse incremental
search) dans l'historique Bash. La recherche s'affine à chaque lettre
tapée. `Ctrl+R` à nouveau remonte aux occurrences plus anciennes.
`Entrée` exécute, les flèches permettent d'éditer avant d'exécuter.

#### Réponse 2 : **B**

`Ctrl+B, d` (detach) est la commande fondamentale de `tmux`. La session
continue de fonctionner en arrière-plan : les processus restent actifs,
les fenêtres et panneaux sont préservés. `tmux attach -t nom` permet de
se rattacher. `exit` fermerait le shell courant (et la session si c'est
le dernier shell). `Ctrl+B, s` liste les sessions sans se détacher.

#### Réponse 3 : **D**

`HISTSIZE` contrôle le nombre de commandes conservées en mémoire pendant
la session courante. `HISTFILESIZE` contrôle le nombre de lignes dans le
fichier `~/.bash_history`. Les deux doivent être configurés : un
`HISTSIZE` élevé sans `HISTFILESIZE` adéquat perdrait des commandes à
la fermeture du terminal.

#### Réponse 4 : **C**

`uptime` affiche la charge moyenne sur 1, 5 et 15 minutes. Pour
interpréter ces valeurs, il faut les diviser par le nombre de cœurs
CPU (obtenu avec `nproc`). Une charge de 4.0 sur un serveur 4 cœurs
signifie 100% d'utilisation, ce qui n'est pas nécessairement critique
selon la durée et le type de charge.

#### Réponse 5 : **B**

`rg -l` (ou `--files-with-matches`) affiche uniquement les noms des
fichiers contenant au moins une correspondance. C'est l'équivalent de
`grep -l`. L'option `--files` (sans motif) liste tous les fichiers que
`rg` considérerait pour la recherche. Ces deux options sont distinctes
et souvent confondues.

---

### Réponses aux questions ouvertes

#### Réponse 1

`real` est le temps total "à la montre" — ce que vous attendez réellement.
`user` est le temps CPU passé en espace utilisateur (calculs de votre
programme). `sys` est le temps CPU passé en mode noyau (appels système
pour les I/O, la mémoire, le réseau).

`real` est bien plus grand que `user + sys` quand le programme passe
la majorité de son temps à *attendre* : attente d'une réponse réseau,
attente que le disque lise des données, attente qu'un processus enfant
termine. Dans ces cas, le CPU est libre mais le programme est bloqué.
Exemple : `time curl https://api.example.com` — si l'API répond en 2
secondes, `real` sera de 2s mais `user + sys` sera de quelques
millisecondes (le CPU ne fait presque rien pendant l'attente réseau).

#### Réponse 2

Voici une démarche professionnelle pour configurer un nouvel environnement :

```bash
# 1. Configurer l'historique (jamais perdre de commandes)
export HISTSIZE=10000
export HISTCONTROL=ignoreboth
shopt -s histappend

# 2. Installer tmux et le configurer
sudo apt install tmux
# Créer ~/.tmux.conf avec mouse=on, prefix=Ctrl+A,
# base-index=1

# 3. Installer les outils modernes
sudo apt install bat ripgrep fd-find fzf

# 4. Créer les alias usuels dans ~/.bashrc
alias ll='ls -lah'
alias gs='git status'
alias dc='docker compose'

# 5. Activer bash-completion
sudo apt install bash-completion

# 6. Intégrer fzf
source /usr/share/doc/fzf/examples/key-bindings.bash
```

Chaque choix est justifié par un bénéfice concret : l'historique évite
de perdre des commandes utiles, `tmux` maintient les sessions SSH, les
outils modernes réduisent le temps passé sur des tâches répétitives.

#### Réponse 3

Votre collègue a partiellement raison : `grep` est universel et sera
toujours disponible. C'est un argument valide pour les scripts destinés à
tourner sur des machines arbitraires (scripts de déploiement, CI/CD
générique) où l'on ne peut pas supposer que `ripgrep` est installé.

Cependant, dans un contexte de développement quotidien sur sa propre
machine, `ripgrep` est objectivement supérieur : il est 10 à 100 fois plus
rapide sur les grandes bases de code, respecte `.gitignore` par défaut,
gère mieux les encodages, et produit une sortie plus lisible. Pour toute
recherche interactive dans un dépôt de code, `rg` est le bon outil.

La bonne pratique est d'utiliser `grep` dans les scripts portables, et
`rg` pour le travail interactif.

---

## Conclusion du module

### Ce que vous avez appris

Au terme de ce module, vous maîtrisez les outils qui distinguent un
développeur efficace d'un développeur fonctionnel. Vous avez appris à
exploiter pleinement l'historique du shell avec `Ctrl+R` et une
configuration adaptée. Vous savez créer et gérer des sessions `tmux`
persistantes pour travailler sereinement sur des serveurs distants.
Vous avez les outils pour surveiller un système en temps réel (`watch`,
`time`, `free`, `vmstat`, `uptime`) et établir un diagnostic rapide.
Enfin, vous connaissez les alternatives modernes aux classiques Unix et
savez quand les préférer.

**Reprise des objectifs du module** :

- Naviguer efficacement dans l'historique → couvert en partie 1 :
  `Ctrl+R`, configuration de `HISTSIZE`, `HISTCONTROL`
- Configurer et utiliser `tmux` → couvert en partie 2 : sessions,
  fenêtres, panneaux, `~/.tmux.conf`
- Surveiller un système en temps réel → couvert en partie 3 : `watch`,
  `free`, `uptime`, `vmstat`
- Mesurer les performances → couvert en partie 3 : `time` et interprétation
  de `real`, `user`, `sys`
- Utiliser les outils modernes → couvert en partie 4 : `bat`, `rg`, `fd`,
  `fzf`, `zoxide`, `eza`
- Intégrer dans le flux de travail → couvert dans le TP : script de setup,
  alias, fonctions

### Aller plus loin

Si ce module vous a donné le goût d'optimiser votre environnement de
travail, plusieurs pistes s'offrent à vous. Zsh avec Oh My Zsh (ou la
configuration manuelle via Prezto) offre des fonctionnalités encore plus
poussées que Bash. Neovim, configuré avec des plugins modernes, transforme
votre éditeur terminal en un IDE complet. Starship est un prompt universel
très personnalisable. Chezmoi permet de gérer vos dotfiles (`.bashrc`,
`.tmux.conf`, etc.) comme un dépôt Git, synchronisé sur toutes vos
machines.

### Conseils pour la pratique professionnelle

Le piège classique de ce type de module est de passer plus de temps à
configurer son environnement qu'à travailler. Évitez la configuration
perpétuelle. Partez des bases présentées ici, utilisez-les jusqu'à les
maîtriser, puis ajoutez des personnalisations au fur et à mesure que vous
identifiez de vrais besoins.

Versionez vos dotfiles dans un dépôt Git privé dès le début. Vous
changerez de machine, travaillerez sur des serveurs, accompagnerez des
collègues : avoir votre configuration sous contrôle de version vous évitera
de repartir de zéro à chaque fois.

Enfin, partagez vos découvertes avec votre équipe. Un alias ou une fonction
utile que vous créez peut faire gagner du temps à toute l'équipe. La
culture de la productivité au terminal se transmet par l'exemple.

### Ressources complémentaires

- **The Art of Command Line** — guide concis et pratique sur l'usage
  efficace du terminal :
  [github.com/jlevy/the-art-of-command-line](https://github.com/jlevy/the-art-of-command-line)
- **tmux : productive mouse-free development** — livre de Brian P. Hogan,
  référence sur `tmux`
- **fzf** — documentation officielle avec exemples avancés :
  [github.com/junegunn/fzf](https://github.com/junegunn/fzf)
- **ripgrep** — guide d'utilisation avancée :
  [github.com/BurntSushi/ripgrep/blob/master/GUIDE.md](https://github.com/BurntSushi/ripgrep/blob/master/GUIDE.md)
- **Explainshell** — décomposer et comprendre n'importe quelle commande :
  [explainshell.com](https://explainshell.com)
- **dotfiles.github.io** — ressources pour gérer ses fichiers de
  configuration : [dotfiles.github.io](https://dotfiles.github.io)

### Mot de fin

La maîtrise du terminal n'est pas une destination, c'est un chemin. Chaque
semaine au contact du terminal vous apporte un nouveau raccourci découvert,
une nouvelle astuce absorbée, un geste devenu automatique. Ce module vous
a donné les clés, la pratique quotidienne fera le reste. Utilisez ces
outils chaque jour, et dans quelques mois, vous serez ce développeur que
vos collègues regarderont travailler en se demandant comment vous trouvez
tout si vite.
