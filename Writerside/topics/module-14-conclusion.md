# Conclusion du module 14 — Scripting Bash

## Récapitulatif du module

Ce module vous a accompagné pas à pas dans la maîtrise du
scripting Bash, depuis la création d'un premier fichier exécutable
jusqu'à l'écriture de scripts de production robustes.

Dans la **partie 1** (Bases et variables), vous avez découvert
la structure d'un script professionnel — shebang, commentaires,
en-tête — et la manipulation des variables : déclaration,
guillemets, substitution de commandes avec `$()`, variables
spéciales (`$1`, `$#`, `$@`, `$?`) et arithmétique entière.

Dans la **partie 2** (Structures de contrôle et boucles), vous
avez ajouté l'intelligence à vos scripts : les tests sur les
fichiers, les chaînes et les nombres avec `if/elif/else`, les
branchements multiples avec `case`, et la répétition avec `for`,
`while` et `until`. La combinaison de ces structures vous permet
de traiter des collections de fichiers avec des règles adaptées
à chaque cas.

Dans la **partie 3** (Fonctions et gestion des erreurs), vous
avez appris à organiser vos scripts en fonctions nommées,
réutilisables et testables, avec des variables `local`, des
codes de retour explicites et la capture de la sortie via `$()`.
La gestion des erreurs avec `set -euo pipefail` et `trap` vous
donne un filet de sécurité professionnel qui transforme un script
fragile en outil de production fiable.

Le **TP** vous a permis de consolider l'ensemble en construisant
un vrai système d'automatisation : une librairie commune, un
script de déploiement avec rollback, une sauvegarde avec rotation
et un monitoring planifiable par cron.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle est la signification de `$?` dans un
script Bash ?

A. Le PID du processus en cours
B. Le code de retour de la dernière commande exécutée
C. Le nombre d'arguments passés au script
D. Le nom du script en cours d'exécution

---

**Question 2** : Parmi ces en-têtes, lequel est recommandé pour
un script Bash de production ?

A. `#!/bin/sh -e`
B. `#!/usr/bin/env bash`
C. `#!/bin/bash` suivi de `set -euo pipefail`
D. `#!/bin/bash` seul suffit toujours

---

**Question 3** : Quelle est la différence entre `[ ]` et `[[ ]]`
pour les tests en Bash ?

A. Il n'y a aucune différence fonctionnelle
B. `[[ ]]` est une extension Bash supportant globbing, regex
   et opérateurs `&&`/`||` sans guillemets obligatoires
C. `[ ]` est réservé aux tests numériques, `[[ ]]` aux chaînes
D. `[[ ]]` ne fonctionne que sous Zsh, pas sous Bash

---

**Question 4** : Quelle commande permet de lire un fichier
ligne par ligne de façon sûre, même avec des lignes contenant
des espaces ou des caractères spéciaux ?

A. `for ligne in $(cat fichier)`
B. `cat fichier | for ligne`
C. `while IFS= read -r ligne; do ...; done < fichier`
D. `readlines fichier | while ligne`

---

**Question 5** : Dans une fonction Bash, à quoi sert le
mot-clé `local` ?

A. À exporter la variable vers l'environnement système
B. À déclarer une variable visible uniquement dans la fonction,
   évitant d'écraser les variables globales du même nom
C. À rendre la variable accessible par tous les scripts
D. À déclarer une constante non modifiable

---

### Questions ouvertes

**Question 1** : Expliquez ce que fait exactement l'instruction
`trap 'on_error $LINENO' ERR` et pourquoi elle est utile dans un
script de production.

**Question 2** : Pourquoi est-il déconseillé d'utiliser
`for ligne in $(cat fichier.txt)` pour parcourir les lignes
d'un fichier ? Quelle est la syntaxe recommandée et pour quelle
raison ?

**Question 3** : Dans quel cas choisiriez-vous `set -u` mais
PAS `set -e` dans un script ? Donnez un exemple concret tiré
des parties du module.

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

`$?` contient le code de retour de la dernière commande exécutée.
Par convention, 0 signifie succès et toute valeur non-nulle
signifie une erreur. Cette variable est écrasée après chaque
commande, donc si vous en avez besoin, capturez-la immédiatement :
`code=$?`. Les autres options correspondent à `$$` (PID), `$#`
(nombre d'arguments) et `$0` (nom du script).

#### Réponse 2 : **C**

La combinaison `#!/bin/bash` + `set -euo pipefail` est l'en-tête
recommandée pour tout script de production. `set -e` arrête le
script à la première erreur, `set -u` lève une erreur sur les
variables non définies, et `set -o pipefail` propage les erreurs
dans les pipes. `#!/bin/sh -e` utilise sh (pas bash) et manque
les options `-u` et `pipefail`. `#!/usr/bin/env bash` est parfois
utilisé pour la portabilité mais sans `set` reste insuffisant.

#### Réponse 3 : **B**

`[[ ]]` est une extension Bash (non POSIX) qui apporte plusieurs
avantages sur `[ ]` : support du globbing (`[[ "$f" == *.pdf ]]`),
des expressions régulières (`[[ "$s" =~ ^[0-9]+ ]]`), et des
opérateurs logiques `&&`/`||` directement à l'intérieur des
crochets sans risque de mauvaise interprétation. Les variables
n'ont pas besoin d'être entre guillemets dans `[[ ]]` pour éviter
les erreurs liées aux espaces, bien que ce soit une bonne pratique.

#### Réponse 4 : **C**

`while IFS= read -r ligne; do ...; done < fichier` est la forme
recommandée. `IFS=` empêche la suppression des espaces en début
et fin de ligne. L'option `-r` empêche l'interprétation des
backslashes. La redirection `< fichier` est plus efficace qu'un
pipe car elle évite de créer un sous-shell. La forme
`for ligne in $(cat fichier)` découpe sur les espaces et les
sauts de ligne, cassant les lignes qui contiennent des espaces.

#### Réponse 5 : **B**

`local` déclare une variable dont la portée est limitée à la
fonction courante et à ses fonctions enfants. Sans `local`, toute
variable définie dans une fonction est globale et peut écraser
une variable du même nom définie dans le script principal —
source de bugs difficiles à tracer. Par convention, toutes les
variables internes d'une fonction doivent être déclarées avec
`local`, sauf si l'intention explicite est de modifier une
variable globale.

---

### Réponses aux questions ouvertes

#### Réponse 1

`trap 'on_error $LINENO' ERR` installe un gestionnaire de signal
qui s'exécute automatiquement chaque fois qu'une commande retourne
un code d'erreur non-nul (combiné avec `set -e`). `ERR` est le
signal envoyé lors d'une erreur. `$LINENO` est une variable
spéciale Bash contenant le numéro de la ligne en cours d'exécution
au moment où le trap se déclenche.

En pratique, cela signifie que si n'importe quelle commande de
votre script échoue, la fonction `on_error` est automatiquement
appelée avec le numéro de ligne. Cela vous donne une localisation
précise de l'erreur dans les logs — indispensable pour déboguer
un script qui s'exécute la nuit via cron et dont vous lisez les
logs le lendemain matin.

#### Réponse 2

La forme `for ligne in $(cat fichier.txt)` présente deux problèmes
majeurs. Premièrement, la substitution `$(cat fichier)` découpe
le résultat sur tous les caractères d'`IFS` (par défaut : espace,
tabulation, saut de ligne). Une ligne comme `hello world` sera
donc traitée comme deux éléments séparés, cassant le traitement
ligne par ligne. Deuxièmement, cette forme charge tout le fichier
en mémoire d'un coup, ce qui pose problème pour les grands
fichiers.

La syntaxe recommandée est :

```bash
while IFS= read -r ligne; do
    echo "$ligne"
done < fichier.txt
```

`IFS=` désactive le découpage par espaces. `-r` empêche
l'interprétation des backslashes. Le fichier est lu en streaming,
ligne par ligne, sans chargement complet en mémoire.

#### Réponse 3

On choisit `set -u` sans `set -e` quand le script doit continuer
son exécution même en cas d'erreur sur certaines opérations, mais
qu'on veut quand même être protégé contre les variables non
définies. Le cas concret dans ce module est le script de monitoring
(`monitor.sh`).

Ce script doit vérifier tous les services, qu'ils répondent ou
non. Si on utilisait `set -e`, la première vérification qui échoue
(par exemple, un port fermé) arrêterait le script, et on ne saurait
rien de l'état des services suivants. On utilise donc `set -uo pipefail`
mais pas `-e`, et on gère manuellement chaque erreur avec `|| true`
après chaque appel de fonction de vérification.

---

## Conclusion du module

### Ce que vous avez appris

En parcourant ce module, vous avez acquis l'ensemble des
compétences fondamentales du scripting Bash professionnel.

Vous savez créer des scripts structurés et lisibles, avec un
shebang approprié, des commentaires utiles et une organisation
en sections. Vous maîtrisez les variables — locales, exportées,
spéciales — et savez éviter les pièges classiques des guillemets
et des espaces dans les noms de fichiers.

Vous pouvez écrire des scripts qui prennent des décisions grâce
aux tests sur les fichiers, les chaînes et les nombres, et qui
traitent des collections de données grâce aux boucles `for` et
`while`. Vous savez organiser la logique en fonctions réutilisables
avec des codes de retour explicites.

Surtout, vous savez rendre un script robuste avec `set -euo
pipefail`, `trap` et une gestion systématique des erreurs — la
différence entre un script jetable et un outil de production
qu'une équipe peut déployer avec confiance.

### Aller plus loin

Le scripting Bash ouvre la porte à de nombreuses spécialisations.
Le domaine du **DevOps** repose largement sur des scripts
d'automatisation pour les pipelines CI/CD, les déploiements et
la gestion de configuration. Les outils comme **Ansible** (qui
s'appuie sur des modules Python mais dont les playbooks exécutent
souvent des scripts shell), **Terraform** (dont les provisioners
peuvent appeler des scripts Bash) et **Docker** (dont les
Dockerfiles incluent des commandes shell) supposent tous une
bonne maîtrise du shell.

Pour progresser en Bash, explorez les tableaux associatifs
(Bash 4+), les coprocessus, le parsing avancé avec `getopts`
pour les options en ligne de commande, et les tests unitaires
avec des frameworks comme `bats` (Bash Automated Testing System).

### Conseils pour la pratique professionnelle

Adoptez systématiquement l'en-tête `set -euo pipefail` et la
structure `main() { ... }; main "$@"` dès le premier script que
vous écrivez, même pour quelque chose de simple. Ces habitudes
s'installent vite et coûtent peu ; les reprendre après coup sur
un script existant coûte beaucoup plus cher.

Versionnez vos scripts dans Git, exactement comme vous versionnez
votre code applicatif. Un script de déploiement ou de sauvegarde
est du code, avec son historique et ses revues de code. Documentez
le `Usage` en haut de chaque script : vous remercierez votre
passé dans six mois.

Testez vos scripts sur un environnement de staging avant de les
lancer en production. Simulez des erreurs volontaires pour vérifier
que les `trap` et les vérifications fonctionnent comme prévu.

### Ressources complémentaires

- **ShellCheck** (shellcheck.net) : analyseur statique de scripts
  Bash qui détecte les erreurs courantes avant l'exécution —
  intégrez-le à votre éditeur dès maintenant

- **Bash Reference Manual** (gnu.org/software/bash/manual) :
  la référence officielle, exhaustive et bien structurée

- **Google Shell Style Guide** (google.github.io/styleguide/shellguide)
  : guide de style largement adopté dans l'industrie

- **BATS — Bash Automated Testing System** (github.com/bats-core) :
  framework de tests unitaires pour scripts Bash

- **Explainshell** (explainshell.com) : décompose n'importe quelle
  commande ou script complexe pour en expliquer chaque partie

### Mot de fin

L'automatisation est l'une des compétences les plus valorisées
en entreprise. Chaque heure investie à écrire un bon script est
une heure économisée chaque semaine, chaque mois, chaque année.
Vous avez maintenant les outils pour transformer des tâches
répétitives en processus fiables. Mettez-les en pratique dès
votre prochain projet — c'est en scriptant régulièrement que
ces réflexes deviennent naturels. Bonne automatisation !
