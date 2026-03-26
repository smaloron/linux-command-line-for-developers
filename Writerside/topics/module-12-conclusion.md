# Conclusion du Module 12

## Récapitulatif

Ce module vous a conduit à travers les trois grandes dimensions de
la configuration du shell Linux : les variables d'environnement qui
paramètrent l'exécution des programmes, les fichiers de configuration
qui rendent ces paramètres persistants d'une session à l'autre, et
les fichiers `.env` qui permettent de gérer la configuration des
applications de façon propre et sécurisée.

### Retour sur les objectifs

**Lire, créer et modifier des variables d'environnement** — couvert
dans la Partie 1. Vous savez désormais utiliser `export`, `echo`,
`printenv` et `env` pour manipuler les variables de votre session.
Vous maîtrisez la distinction entre variable locale et variable
exportée, et vous savez passer une variable à une seule commande
sans modifier l'environnement global.

**Comprendre et étendre la variable PATH** — couvert dans la Partie 1.
Vous comprenez le mécanisme de résolution des commandes et vous
savez ajouter des répertoires au PATH sans écraser les chemins
existants. Vous pouvez diagnostiquer un "command not found" en
analysant le PATH.

**Identifier les fichiers de configuration et savoir lequel modifier**
— couvert dans la Partie 2. Vous connaissez la différence entre
`~/.bashrc`, `~/.bash_profile` et `~/.profile`, et vous savez
que `~/.bashrc` est le fichier de référence pour votre configuration
personnelle. Vous savez recharger la configuration sans fermer le
terminal avec `source ~/.bashrc`.

**Créer et gérer des alias et des fonctions** — couvert dans la
Partie 2. Vous avez créé des raccourcis pour Git, Docker et la
navigation, et vous savez écrire des fonctions shell acceptant
des arguments pour automatiser des séquences répétitives.

**Utiliser les fichiers .env de façon propre et sécurisée** — couvert
dans la Partie 3. Vous savez créer un fichier `.env` correctement
structuré, le charger dans votre shell, maintenir un `.env.example`
documenté pour l'équipe, et respecter les règles absolues de sécurité
autour des secrets.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande rend une variable visible
par les processus enfants lancés depuis le shell courant ?

A. `set MA_VAR="valeur"`
B. `declare MA_VAR="valeur"`
C. `export MA_VAR="valeur"`
D. `source MA_VAR="valeur"`

---

**Question 2** : Vous avez ajouté un répertoire au PATH dans
votre `~/.bashrc`. Vous ouvrez un nouveau terminal et tapez
une commande qui utilise cet ajout. Que se passe-t-il ?

A. La commande échoue car le terminal ne recharge pas `.bashrc`
B. La commande fonctionne car `.bashrc` est relu à chaque nouveau
   terminal interactif
C. La commande fonctionne uniquement si vous avez fait
   `source ~/.bashrc` manuellement dans l'ancien terminal
D. Le terminal affiche une erreur de syntaxe dans `.bashrc`

---

**Question 3** : Parmi les instructions suivantes, laquelle
représente un risque de sécurité ?

A. Créer un fichier `.env.example` avec des valeurs vides
B. Ajouter `.env` dans `.gitignore` avant le premier commit
C. Commiter un fichier `.env` contenant une clé API de test
D. Charger le `.env` avec `set -a && source .env && set +a`

---

**Question 4** : Vous avez défini l'alias `alias rm='rm -i'`
dans votre `~/.bashrc`. Pour une seule commande, vous voulez
utiliser `rm` sans confirmation. Comment faire ?

A. `unalias rm` puis exécuter la commande
B. `\rm fichier` ou `command rm fichier`
C. `rm --no-alias fichier`
D. `export rm=''` avant la commande

---

**Question 5** : Quelle commande affiche le contenu du PATH
en mettant chaque répertoire sur une ligne séparée ?

A. `echo $PATH | split ':'`
B. `printenv PATH --split`
C. `echo $PATH | tr ':' '\n'`
D. `env PATH --format=lines`

---

### Questions ouvertes

**Question 1** : Expliquez pourquoi il est préférable de placer
`/mon/outil/bin` à la fin du PATH plutôt qu'au début pour un outil
qui ne devrait remplacer aucune commande système.

**Question 2** : Un développeur dit : "J'ai mis mes alias dans
`~/.bash_profile` mais ils ne fonctionnent pas quand j'ouvre un
terminal dans mon interface graphique." Expliquez le problème et
comment le résoudre.

**Question 3** : Décrivez la procédure complète à suivre si vous
vous rendez compte que vous avez commité par erreur un fichier
`.env` contenant de vraies clés API dans un dépôt GitHub public.

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`export MA_VAR="valeur"` copie la variable dans l'environnement
transmis aux processus enfants. Sans `export`, la variable reste
locale au shell courant et invisible pour tout programme lancé
depuis ce shell. Les options A et B définissent des variables
locales, et `source` sert à charger un fichier, pas à définir
une variable.

#### Réponse 2 : **B**

`~/.bashrc` est relu automatiquement par chaque nouveau shell
interactif non-login (c'est-à-dire chaque nouveau terminal ouvert
dans une interface graphique). Nul besoin de faire quoi que ce
soit manuellement : ouvrir un nouveau terminal suffit à bénéficier
des changements dans `.bashrc`.

#### Réponse 3 : **C**

Commiter un fichier `.env` dans un dépôt Git est une erreur de
sécurité, même si les valeurs semblent anodines ("de test"). Une
fois dans l'historique Git, le fichier y reste même si on le
supprime ensuite. Si le dépôt devient public ou est partagé, les
clés sont exposées. Les options A, B et D sont des bonnes pratiques.

#### Réponse 4 : **B**

Le préfixe `\` désactive les alias et appelle directement le
binaire. `command rm fichier` produit le même effet. L'option A
(`unalias rm`) est trop radicale car elle supprime définitivement
l'alias pour toute la session. L'option C n'existe pas.

#### Réponse 5 : **C**

`echo $PATH | tr ':' '\n'` utilise la commande `tr` pour
remplacer tous les caractères `:` par des retours à la ligne `\n`,
ce qui affiche chaque répertoire sur sa propre ligne. C'est une
technique très utilisée pour inspecter le PATH. Les autres options
n'existent pas ou ont une syntaxe incorrecte.

---

### Réponses aux questions ouvertes

#### Réponse 1

Le PATH est parcouru de gauche (début) à droite (fin). Si un outil
est placé au début du PATH et qu'il a le même nom qu'une commande
système, il la masque. Par exemple, si vous installez un script
nommé `ls` dans `/mon/outil/bin` et ajoutez ce répertoire en tête
de PATH, votre script remplace la commande `ls` système pour tous
vos appels.

En ajoutant le nouveau répertoire à la fin (`export PATH="$PATH:/mon/outil/bin"`),
les outils système restent prioritaires. Le nouvel outil n'est
appelé que si aucun outil système du même nom n'existe, ce qui
est le comportement attendu pour un outil additionnel.

#### Réponse 2

Le problème vient de la distinction entre shell de login et shell
interactif non-login. `~/.bash_profile` n'est lu que lors d'un
shell de login (connexion SSH, `su -`, TTY). Un terminal ouvert
dans une interface graphique démarre un shell **interactif
non-login**, qui lit `~/.bashrc` mais pas `~/.bash_profile`.

Solution : déplacer les alias dans `~/.bashrc`, ou ajouter dans
`~/.bash_profile` la ligne suivante pour qu'il charge `.bashrc` :

```bash
[ -f ~/.bashrc ] && source ~/.bashrc
```

Cette dernière approche est celle qu'Ubuntu adopte par défaut,
ce qui explique pourquoi la règle pratique est "tout mettre dans
`~/.bashrc`".

#### Réponse 3

Procédure à suivre en urgence :

1. **Révoquer immédiatement les clés exposées** sur les plateformes
   correspondantes (AWS Console, dashboard Stripe, etc.). Ne pas
   attendre : des bots scannent GitHub en temps réel.

2. **Retirer le fichier du suivi Git** sans le supprimer du disque :
   ```bash
   git rm --cached .env
   echo ".env" >> .gitignore
   git add .gitignore
   git commit -m "fix : retrait .env du suivi Git"
   git push
   ```

3. **Nettoyer l'historique Git** pour effacer le commit fautif.
   Utiliser `git-filter-repo` (outil recommandé par GitHub) ou
   BFG Repo-Cleaner. Cette étape force-push sur toutes les branches
   et invalide l'historique pour les collaborateurs.

4. **Prévenir l'équipe** que l'historique a été réécrit et qu'ils
   doivent re-cloner le dépôt.

5. **Régénérer de nouvelles clés** et les configurer correctement
   dans les environnements via des variables d'environnement injectées
   par le système d'hébergement (jamais dans un fichier `.env` commité).

---

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis une compréhension solide
du système de configuration de l'environnement Linux, compétence
transversale qui s'applique à chaque projet de développement.

Vous maîtrisez le cycle complet de la configuration du shell :
définir des variables avec `export`, comprendre le rôle de `PATH`
dans la résolution des commandes, persister ces configurations dans
`~/.bashrc`, et les recharger avec `source`. Vous savez créer des
alias et des fonctions qui font gagner du temps au quotidien et
réduisent les erreurs de frappe.

Sur le plan de la sécurité, vous appliquez désormais les bonnes
pratiques professionnelles : séparation de la configuration et
du code via les fichiers `.env`, maintien d'un `.env.example`
documenté pour l'équipe, et exclusion systématique des secrets
du contrôle de version.

### Récapitulatif des objectifs du module

Vous êtes capable de :

- Lire, créer et modifier des variables d'environnement — maîtrisé
  en Partie 1 avec `export`, `echo $VAR`, `printenv`
- Comprendre et étendre `PATH` — maîtrisé en Partie 1 avec
  `export PATH="$PATH:/nouveau/chemin"`
- Identifier le bon fichier de configuration à modifier — maîtrisé
  en Partie 2 avec `~/.bashrc` comme référence principale
- Créer des alias et fonctions personnalisés — maîtrisé en Partie 2
  avec `alias` et les fonctions bash
- Gérer les fichiers `.env` de façon propre et sécurisée — maîtrisé
  en Partie 3 avec `.env`, `.env.example` et les règles de sécurité

### Aller plus loin

Pour approfondir ces sujets, vous pouvez explorer :

- **Oh My Zsh** et **Zsh** : shell alternatif très populaire chez
  les développeurs, avec des thèmes, des plugins et une auto-complétion
  avancée. Adopté par macOS depuis Catalina.
- **direnv** : outil de chargement automatique de `.env` par
  répertoire, indispensable pour jongler entre plusieurs projets
  aux configurations différentes.
- **Starship** : prompt shell hautement personnalisable compatible
  avec bash, zsh, fish et d'autres, qui affiche des informations
  contextuelles (branche Git, version Node/Python, etc.)
- **Les gestionnaires de secrets** : HashiCorp Vault, AWS Secrets
  Manager, Doppler — pour les environnements de production où les
  fichiers `.env` ne suffisent plus.
- **Twelve-Factor App** (12factor.net) : manifeste de bonnes
  pratiques pour les applications modernes, dont la gestion de la
  configuration est la règle numéro 3.

### Conseils pour la pratique professionnelle

Adoptez dès maintenant ces réflexes qui deviendront naturels :

Créez votre `.gitignore` avant votre premier commit, jamais après.
Une règle ajoutée après qu'un fichier a déjà été commité n'efface
pas l'historique : le fichier reste visible dans les anciens commits.

Traitez chaque secret comme s'il était déjà exposé. Utilisez des
clés différentes pour chaque environnement, régénérez régulièrement
les clés de production, et n'envoyez jamais de secret par email
ou messagerie instantanée.

Faites de votre `~/.bashrc` un outil vivant. Chaque fois que vous
vous surprenez à taper la même commande longue plusieurs fois dans
la semaine, créez un alias. Au fil des mois, votre environnement
deviendra un outil taillé sur mesure qui amplifie votre productivité.

### Ressources complémentaires

- **Bash Reference Manual** (gnu.org/software/bash/manual) :
  référence officielle et complète du shell bash
- **explainshell.com** : décompose n'importe quelle commande bash
  en expliquant chaque option et argument
- **ShellCheck** (shellcheck.net) : outil d'analyse statique pour
  détecter les erreurs dans vos scripts bash avant de les exécuter
- **Twelve-Factor App** (12factor.net) : les 12 principes des
  applications modernes, dont la gestion de configuration
- **direnv** (direnv.net) : documentation officielle de l'outil
  de chargement automatique de `.env`
- **The Art of Command Line** (github.com/jlevy/the-art-of-command-line) :
  guide complet et pragmatique de la ligne de commande

### Mot de fin

La ligne de commande Linux est un outil qui récompense
l'investissement. Les premières semaines, tout semble laborieux.
Puis vient le moment où votre `~/.bashrc` est suffisamment riche,
où vos alias sont suffisamment naturels, où vous comprenez
immédiatement pourquoi un outil "n'est pas trouvé" — et vous
réalisez que vous avancez deux fois plus vite qu'avant.

Ce module vous a donné les fondations. La pratique quotidienne
fera le reste. Chaque problème de configuration résolu est une
compétence gagnée. Continuez à explorer.
