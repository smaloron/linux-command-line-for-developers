# Le shell : votre interprète de commandes

## Introduction

Quand vous ouvrez un terminal et que vous tapez une commande, que
se passe-t-il exactement ? Qui reçoit votre saisie ? Qui l'interprète ?
Qui en transmet le résultat à l'écran ?

L'acteur central de cette interaction, c'est le shell. Comprendre
ce qu'est un shell, comment il fonctionne et comment lui parler
correctement est la compétence la plus fondamentale de ce cours.
Tout le reste — les commandes, les scripts, les pipes, les redirections
— repose sur cette compréhension.

Imaginez un bureau de traduction diplomatique. Vous parlez votre
langue maternelle ; le gouvernement étranger, lui, ne comprend que
la sienne. Le traducteur, assis entre vous deux, reçoit vos demandes,
les reformule dans le bon langage, les transmet et vous rapporte la
réponse. Le shell joue exactement ce rôle : il prend vos commandes
en langage humain (ou presque), les traduit en instructions que le
noyau Linux comprend, et vous retourne le résultat.

### Qu'est-ce qu'un shell ?

Avez-vous déjà pensé à ce qui se passe entre le moment où vous
appuyez sur Entrée et celui où le résultat s'affiche à l'écran ?

Le **noyau Linux** (le kernel) est le cœur du système d'exploitation :
il gère le matériel, la mémoire, les processus, les fichiers. Mais
il ne parle pas à l'utilisateur directement. Il a besoin d'un
intermédiaire.

Le **shell** est cet intermédiaire. C'est un programme qui :
- lit votre saisie au clavier
- interprète les commandes que vous tapez
- demande au noyau d'exécuter les opérations correspondantes
- affiche le résultat à l'écran

Le schéma ci-dessous représente cette architecture en couches :

```mermaid
graph TD
    U["Utilisateur (vous)"]
    T["Terminal (émulateur)"]
    S["Shell (bash, zsh...)"]
    K["Noyau Linux (kernel)"]
    H["Matériel (CPU, disque, réseau...)"]

    U -->|"frappe une commande"| T
    T -->|"transmet la saisie"| S
    S -->|"appels système"| K
    K -->|"accès matériel"| H
    H -->|"résultat"| K
    K -->|"retour"| S
    S -->|"affiche le résultat"| T
    T -->|"affiche à l'écran"| U
```

Le terminal est simplement l'application graphique qui affiche les
caractères à l'écran et capture la saisie clavier. Le vrai travail
est effectué par le shell.

#### Les shells courants

Il existe plusieurs shells pour Linux. Ils partagent les mêmes
concepts de base, mais diffèrent par leur syntaxe avancée, leur
configuration et leurs fonctionnalités.

**Bash (Bourne Again SHell)** est le shell le plus répandu. Il est
installé par défaut sur Ubuntu, Debian et la plupart des serveurs
Linux. C'est le shell de référence de ce cours. Les scripts que vous
écrirez commenceront presque toujours par `#!/bin/bash`.

**Zsh (Z Shell)** est le shell par défaut sur macOS depuis Catalina.
Il est compatible avec Bash et offre des fonctionnalités supplémentaires :
auto-correction, complétion avancée, thèmes (via Oh My Zsh). De
nombreux développeurs l'utilisent sur leur poste local.

**sh** est le shell POSIX de base, le plus universel. Il est présent
partout, même sur les systèmes minimalistes comme Alpine Linux dans
les conteneurs. Il est moins puissant que Bash mais garantit une
portabilité maximale.

**Fish (Friendly Interactive Shell)** est conçu pour l'interactivité :
suggestions automatiques, coloration syntaxique en temps réel. Très
agréable à utiliser, mais sa syntaxe diffère de Bash.

Pour vérifier quel shell vous utilisez :

```bash
# Afficher le shell courant
echo $SHELL

# Afficher le shell du processus en cours
echo $0

# Lister les shells disponibles sur le système
cat /etc/shells
```

<note>
Dans ce cours, tous les exemples et exercices sont écrits pour
**Bash**, qui est le standard de facto pour les scripts d'automatisation
et les serveurs Linux. Si vous utilisez Zsh sur macOS, la
quasi-totalité des commandes fonctionnent à l'identique.
</note>

#### Exemple pratique {id="exemple-pratique-3"}

Voici comment identifier rapidement votre environnement shell :

```bash
# Quelle version de bash est installée ?
bash --version
# Attendu : GNU bash, version 5.x.x (...)

# Quel est le shell par défaut de l'utilisateur courant ?
grep "^$(whoami)" /etc/passwd | cut -d: -f7
# Affiche le chemin vers le shell configuré dans /etc/passwd
# Exemple : /bin/bash

# Passer temporairement à un autre shell (retour avec exit)
zsh
# puis
exit
```

#### Exercice 1

Vous travaillez sur un serveur mutualisé avec plusieurs collègues.
Certains utilisent Bash, d'autres Zsh. Vous devez écrire un script
d'initialisation qui doit fonctionner sur les deux shells.

Sans avoir à choisir entre les deux, quelle ligne devez-vous placer
en première ligne de votre script pour garantir qu'il s'exécute
toujours avec `sh` (le shell POSIX le plus universel) ?

Expliquez également la différence entre taper `bash` dans le
terminal et écrire `#!/bin/bash` en première ligne d'un fichier.

##### Correction exercice 1 {collapsible="true"}

La première ligne à écrire pour garantir l'exécution avec `sh` :

```bash
#!/bin/sh
```

Cette ligne s'appelle le **shebang** (ou hashbang). Elle indique au
système quel interpréteur utiliser pour exécuter le fichier. Sans
cette ligne, le système utilisera le shell de l'utilisateur courant,
ce qui peut varier d'un poste à l'autre.

Différence entre `bash` dans le terminal et `#!/bin/bash` dans un
fichier :

- Taper `bash` dans le terminal **lance une nouvelle instance** de
  Bash en tant que sous-shell interactif. Vous pouvez alors taper
  des commandes manuellement. `exit` vous ramène au shell précédent.

- Écrire `#!/bin/bash` en première ligne d'un fichier est une
  **directive au système d'exploitation**. Quand vous exécutez le
  fichier avec `./script.sh`, le système lit cette ligne et utilise
  `/bin/bash` pour interpréter tout le reste du fichier, sans que
  vous ayez à le spécifier manuellement.

---

### Anatomie du prompt

Avant même de taper votre première commande, le terminal vous
affiche une ligne d'information : le prompt. Savez-vous lire ce
qu'il vous dit ?

Le prompt est un indicateur contextuel. Il vous donne, en un coup
d'œil, des informations essentielles sur votre session courante.
Comprendre le prompt, c'est savoir où vous êtes, qui vous êtes, et
avec quels privilèges vous opérez — avant même d'avoir tapé quoi
que ce soit.

Un prompt Bash typique ressemble à ceci :

```
alice@mon-serveur:~/projets$
```

Décomposons-le :

```
alice       @ mon-serveur  :  ~/projets    $
  |               |              |          |
utilisateur    hostname     répertoire    niveau
courant       (nom machine)  courant    de privilège
```

Chaque élément a une signification précise :

- **`alice`** : le nom de l'utilisateur connecté. Revient à la
  question "qui suis-je ?"
- **`mon-serveur`** : le nom de la machine (hostname). Crucial pour
  savoir sur quel système vous opérez, surtout quand vous êtes
  connecté à plusieurs serveurs via SSH simultanément.
- **`~/projets`** : le répertoire courant. `~` est un alias pour le
  répertoire personnel de l'utilisateur (`/home/alice` dans cet
  exemple).
- **`$`** : le signe dollar indique que vous êtes un utilisateur
  normal. Si ce signe est remplacé par un **`#`**, vous avez les
  privilèges root (administrateur).

<warning>
Lorsque le prompt affiche `#`, vous avez les droits administrateur.
Une commande erronée peut endommager le système entier, sans
possibilité d'annulation. Travaillez en root uniquement quand
c'est indispensable, et avec une attention redoublée.
</warning>

```mermaid
graph LR
    A["utilisateur@hostname:répertoire$"]
    B["alice@serveur:/home/alice$"]
    C["root@serveur:/root#"]
    A --> B
    A --> C
```

Le prompt peut être personnalisé via la variable `PS1`. Par exemple,
certains développeurs y ajoutent la branche Git courante ou l'heure.
Nous verrons cela dans le module sur la configuration du shell.

#### Exemple pratique {id="exemple-pratique-4"}

Exercez-vous à lire les prompts suivants et identifiez pour chacun :
l'utilisateur, la machine, le répertoire et le niveau de privilège.

```
# Prompt 1
deploy@prod-server-01:/var/www/app$

# Prompt 2
root@docker-container:/tmp#

# Prompt 3
bob@laptop:~$
```

Réponses :

- **Prompt 1** : utilisateur `deploy`, machine `prod-server-01`,
  répertoire `/var/www/app`, utilisateur normal (`$`)
- **Prompt 2** : utilisateur `root`, machine `docker-container`,
  répertoire `/tmp`, administrateur (`#`)
- **Prompt 3** : utilisateur `bob`, machine `laptop`, répertoire
  personnel (`~`), utilisateur normal (`$`)

---

### Syntaxe générale d'une commande

Comment parle-t-on au shell ? Il existe une grammaire, simple mais
stricte, que toutes les commandes Linux respectent.

Imaginez la phrase : "Déplacez, lentement, les cartons de la pièce
A vers la pièce B." Elle suit la structure sujet-verbe-complément.
Les commandes Linux suivent une structure similaire :
`commande [options] [arguments]`.

La syntaxe générale est la suivante :

```
commande [options] [arguments]
    |         |          |
  l'action   comment   sur quoi
             l'action   agir
```

**La commande** est le programme à exécuter. C'est toujours le
premier mot.

**Les options** modifient le comportement de la commande. Elles
commencent par un tiret :
- **Options courtes** : un tiret suivi d'une lettre (`-l`, `-a`,
  `-h`). Elles peuvent souvent être combinées (`-la`, `-lah`).
- **Options longues** : deux tirets suivis d'un mot (`--help`,
  `--version`, `--recursive`). Plus lisibles, mais non combinables.

**Les arguments** désignent sur quoi la commande agit : un fichier,
un répertoire, une URL, un nom de processus, etc.

Voici des exemples concrets :

```bash
# Lister le contenu d'un répertoire en détail
ls -l /home
# commande: ls
# option courte: -l (format long)
# argument: /home (le répertoire à lister)

# Copier un fichier avec confirmation
cp -i source.txt destination.txt
# commande: cp
# option courte: -i (interactif, demande confirmation)
# arguments: source.txt et destination.txt

# Chercher récursivement un motif dans des fichiers
grep --recursive --ignore-case "erreur" /var/log/
# commande: grep
# options longues: --recursive et --ignore-case
# arguments: "erreur" (motif) et /var/log/ (répertoire)

# Plusieurs options courtes combinées
ls -lah /var/log
# commande: ls
# options: -l (long), -a (tous les fichiers), -h (tailles lisibles)
# argument: /var/log
```

#### La sensibilité à la casse

Linux distingue les majuscules des minuscules partout : dans les
noms de commandes, les noms de fichiers, les options, les noms
d'utilisateurs.

```bash
# Ces trois commandes sont différentes :
ls        # commande valide
LS        # commande introuvable (erreur)
Ls        # commande introuvable (erreur)

# Ces deux fichiers sont différents :
README.md
readme.md
# Les deux peuvent exister dans le même répertoire !

# Ces deux options sont différentes :
ls -l     # format long (lowercase L)
ls -L     # suivre les liens symboliques (uppercase L)
```

C'est une source fréquente d'erreurs pour les développeurs venant
de Windows (insensible à la casse) ou macOS (partiellement
insensible par défaut).

#### Exemple pratique {id="exemple-pratique-5"}

Analysez les commandes suivantes et identifiez pour chacune la
commande, les options et les arguments :

```bash
# Commande 1
mkdir -p projets/mon-app/src

# Commande 2
rm -rf /tmp/cache

# Commande 3
find . -name "*.log" -type f

# Commande 4
curl --silent --output data.json https://api.exemple.com/data
```

Analyse :

```
Commande 1 : mkdir
  - option  : -p (créer les répertoires parents si nécessaires)
  - argument: projets/mon-app/src (chemin à créer)

Commande 2 : rm
  - options : -r (récursif) et -f (forcer, sans confirmation)
  - argument: /tmp/cache (cible à supprimer)

Commande 3 : find
  - argument: . (chercher dans le répertoire courant)
  - options : -name "*.log" (filtrer par nom) et -type f (fichiers
    uniquement)

Commande 4 : curl
  - options longues: --silent (pas d'affichage de progression)
    et --output data.json (sauvegarder dans un fichier)
  - argument: https://api.exemple.com/data (URL à récupérer)
```

#### Exercice 2

Voici une liste de tâches à réaliser. Pour chacune, écrivez la
commande correspondante en utilisant la syntaxe correcte. Ne vous
préoccupez pas de la signification exacte de chaque commande pour
l'instant — concentrez-vous sur la structure `commande [options]
[arguments]`.

1. Lister le contenu de `/etc` avec les détails et les tailles
   lisibles (options `-l` et `-h`)
2. Créer un répertoire `monprojet` avec tous ses parents si
   nécessaire (option `-p`)
3. Copier `fichier.txt` vers `/tmp/` avec une confirmation (option
   `-i`)
4. Supprimer récursivement un répertoire `ancienprojet` (option
   `-r`)

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Lister /etc avec détails et tailles lisibles
ls -lh /etc
# Ou en combinant les options autrement :
ls -l -h /etc

# 2. Créer monprojet avec les parents si nécessaire
mkdir -p monprojet

# 3. Copier avec confirmation
cp -i fichier.txt /tmp/

# 4. Supprimer récursivement
rm -r ancienprojet
```

**Points d'attention :**

Pour la commande 1, `-lh` et `-l -h` sont équivalents. Les options
courtes peuvent être combinées après un seul tiret.

Pour la commande 4, notez que l'option `-f` (forcer) n'a pas été
demandée. L'utilisation de `-r` seul demandera une confirmation pour
les fichiers protégés en écriture, ce qui est plus sûr. L'ajout
de `-f` supprime toute demande de confirmation — à utiliser avec
précaution.

---

## Exercice final

Vous intégrez une équipe et devez configurer votre poste Linux pour
un nouveau projet. Votre responsable vous envoie les instructions
suivantes (rédigées en langage naturel). Traduisez chacune en
commande Linux en expliquant votre raisonnance.

1. "Vérifie quel shell tu utilises par défaut."
2. "Regarde les détails complets de ton répertoire personnel, y
   compris les fichiers cachés, avec des tailles lisibles."
3. "Crée la structure de répertoires `projets/webapp/src` en une
   seule commande, même si les répertoires parents n'existent pas."
4. "Affiche qui tu es sur cette machine et le nom de la machine."
5. "Vérifie la version de Bash installée."

### Correction exercice final {collapsible="true"}

```bash
# 1. Vérifier le shell par défaut
echo $SHELL
# Affiche le chemin du shell configuré pour l'utilisateur,
# par exemple /bin/bash ou /usr/bin/zsh.

# 2. Lister le répertoire personnel avec détails, fichiers cachés
# et tailles lisibles
ls -lah ~
# -l : format long (permissions, taille, date)
# -a : tous les fichiers, y compris les fichiers cachés (.)
# -h : tailles en format humain (Ko, Mo, Go)
# ~ : le répertoire personnel

# 3. Créer la structure de répertoires en une commande
mkdir -p projets/webapp/src
# -p : crée les répertoires parents manquants
# Sans -p, la commande échouerait si projets/ n'existe pas encore.

# 4. Afficher l'utilisateur et le nom de la machine
whoami
hostname
# whoami : affiche le nom de l'utilisateur courant
# hostname : affiche le nom de la machine
# On peut aussi tout afficher d'un coup :
echo "$(whoami)@$(hostname)"

# 5. Vérifier la version de Bash
bash --version
# Affiche : GNU bash, version 5.x.x (...)
```

**Remarque sur la commande 4** : l'utilisation de `echo` avec la
substitution de commandes `$()` montre une fonctionnalité puissante
du shell : capturer la sortie d'une commande pour l'injecter dans
une autre. Ce mécanisme sera approfondi dans le module sur les
redirections.

---

## Conclusion de la partie

Vous maîtrisez maintenant les fondamentaux du shell : son rôle
d'intermédiaire entre vous et le noyau Linux, les différents shells
disponibles, la lecture du prompt, et la syntaxe universelle des
commandes.

La structure `commande [options] [arguments]` est la grammaire de
base de toute interaction avec Linux. Chaque commande que vous
apprendrez dans ce cours respecte cette structure. Quand vous serez
face à une commande inconnue, vous saurez la décomposer et en
comprendre les éléments.

La prochaine partie vous donnera un outil indispensable : savoir
comment obtenir de l'aide sur n'importe quelle commande, directement
depuis le terminal, sans avoir à ouvrir un navigateur.
