# Partie 1 — nano, l'éditeur accessible

## Introduction

Avez-vous déjà eu le réflexe d'ouvrir un fichier avec un outil et de
vous retrouver complètement bloqué, incapable même de fermer le
programme ? C'est l'expérience classique de quiconque ouvre `vim`
pour la première fois sans préparation. `nano` existe précisément
pour éviter cette frustration.

`nano` est l'équivalent du bloc-notes de Windows dans le monde du
terminal Linux. Ses commandes sont affichées en permanence en bas de
l'écran, sa prise en main est immédiate, et il ne nécessite aucune
connaissance préalable. C'est l'éditeur idéal pour les modifications
rapides, les fichiers de configuration et les situations où vous
avez besoin d'être opérationnel en trente secondes.

Dans cette partie, vous apprendrez à maîtriser `nano` pour les
tâches quotidiennes d'un développeur : modifier un fichier de
configuration, créer un script, rechercher et remplacer du texte.

### Découvrir l'interface de nano

`nano` est souvent présenté comme "l'éditeur pour les débutants",
mais ne vous y trompez pas : les développeurs expérimentés
l'utilisent quotidiennement pour les modifications rapides. Sa force
est précisément sa simplicité.

Ouvrir un fichier est aussi direct que possible :

```bash
# Ouvrir un fichier existant
nano fichier.txt

# Créer un nouveau fichier
nano nouveau-fichier.txt

# Ouvrir en lecture seule
nano -v fichier.txt

# Ouvrir avec la numérotation des lignes
nano -l fichier.txt

# Ouvrir à une ligne précise (utile pour les erreurs de log)
nano +42 fichier.txt
```

Dès l'ouverture, vous remarquerez la zone de contenu au centre et,
tout en bas, deux lignes de raccourcis. Le symbole `^` représente la
touche `Ctrl`. Ainsi, `^X` signifie `Ctrl+X`.

```
  GNU nano 6.2                  fichier.txt

Voici le contenu du fichier.
Vous pouvez écrire directement ici.
_

^G Aide    ^O Enregistrer  ^W Chercher  ^K Couper    ^T Vérif. ortho
^X Quitter ^R Insérer fich ^\ Remplacer ^U Coller    ^J Justifier
```

L'interface est volontairement minimaliste. Pas de menus, pas de
barres d'outils. Uniquement l'essentiel.

#### Exemple pratique — Ouvrir et modifier un fichier de configuration {id="exemple-pratique-1"}

Vous devez modifier le fichier `/etc/hosts` pour ajouter un alias
local de développement. Voici comment procéder :

```bash
# Ouverture avec les droits superutilisateur
sudo nano /etc/hosts
```

Une fois dans l'éditeur :

1. Utilisez les flèches ou `Ctrl+V` (page suivante) pour naviguer
2. Placez le curseur à la fin du fichier
3. Tapez votre nouvelle ligne : `127.0.0.1   monapp.local`
4. Sauvegardez avec `Ctrl+O`, confirmez avec `Entrée`
5. Quittez avec `Ctrl+X`

```
  GNU nano 6.2                  /etc/hosts

127.0.0.1   localhost
127.0.1.1   mymachine
::1         localhost ip6-localhost ip6-loopback

# Développement local
127.0.0.1   monapp.local
_

^G Aide    ^O Enregistrer  ^X Quitter
```

#### Exercice 1 — Créer un script simple

Créez un fichier `hello.sh` contenant un script Bash qui affiche
"Bonjour depuis nano !" et la date du jour. Rendez-le exécutable
et exécutez-le.

Vous devrez créer le fichier avec `nano`, écrire les deux lignes de
script nécessaires, sauvegarder et quitter, puis utiliser `chmod`
pour le rendre exécutable.

##### Correction exercice 1 {collapsible="true"}

Ouvrez le fichier avec `nano hello.sh`, puis saisissez :

```bash
#!/bin/bash
# Affiche un message de bienvenue et la date courante
echo "Bonjour depuis nano !"
echo "Nous sommes le : $(date)"
```

Séquence de touches :
- `Ctrl+O` puis `Entrée` pour sauvegarder
- `Ctrl+X` pour quitter

Ensuite, dans le terminal :

```bash
chmod +x hello.sh
./hello.sh
```

Résultat attendu :

```
Bonjour depuis nano !
Nous sommes le : jeu. 26 fév. 2026 14:23:45 CET
```

---

### Les raccourcis essentiels de nano

Connaître les raccourcis de `nano` sur le bout des doigts vous fera
gagner un temps précieux. Voici les opérations que vous effectuerez
le plus souvent.

**Navigation dans le fichier :**

```
Ctrl+A          Aller au début de la ligne courante
Ctrl+E          Aller à la fin de la ligne courante
Ctrl+Y          Page précédente
Ctrl+V          Page suivante
Ctrl+W          Chercher un texte (puis Entrée)
Ctrl+_          Aller à une ligne précise (ex: 42,10 = ligne 42 col 10)
Alt+\           Aller au début du fichier
Alt+/           Aller à la fin du fichier
```

**Édition :**

```
Ctrl+K          Couper la ligne entière (ou la sélection)
Ctrl+U          Coller le contenu coupé
Alt+6           Copier la ligne (sans couper)
Ctrl+\          Rechercher et remplacer
Ctrl+T          Vérification orthographique (si installée)
```

**Sélection de texte :**
Maintenez `Shift` et utilisez les flèches pour sélectionner du
texte. La sélection devient alors la cible de `Ctrl+K` (couper)
ou `Alt+6` (copier).

**Fichier :**

```
Ctrl+O          Sauvegarder (Write Out)
Ctrl+X          Quitter (propose de sauvegarder si non sauvegardé)
Ctrl+R          Insérer le contenu d'un autre fichier
```

**Aide :**

```
Ctrl+G          Afficher l'aide complète (q pour quitter l'aide)
```

#### Exemple pratique — Recherche et remplacement {id="exemple-pratique-2"}

Vous devez remplacer toutes les occurrences de `localhost` par
`127.0.0.1` dans un fichier de configuration :

```bash
nano config.conf
```

Séquence dans nano :
1. `Ctrl+\` pour ouvrir le remplacement
2. Tapez `localhost` → `Entrée`
3. Tapez `127.0.0.1` → `Entrée`
4. Nano demande : remplacer cette occurrence ? Tapez `A` pour
   tout remplacer (All), ou `Y` pour une par une

```
Chercher        : localhost
Remplacer par   : 127.0.0.1
Remplacer cette instance ? (O/N/^C) A
```

#### Exercice 2 — Modifier un fichier de configuration

Vous disposez d'un fichier `app.conf` avec le contenu suivant :

```
host=dev-server
port=3000
debug=true
db_host=dev-database
db_port=5432
```

Avec `nano`, effectuez les opérations suivantes :
- Remplacez `dev-server` par `production-server`
- Remplacez `dev-database` par `prod-database`
- Changez `debug=true` en `debug=false`
- Ajoutez une ligne `env=production` à la fin du fichier

##### Correction exercice 2 {collapsible="true"}

**Étape 1 — Créer le fichier initial**

```bash
nano app.conf
# Saisir le contenu, Ctrl+O, Entrée, Ctrl+X
```

**Étape 2 — Remplacer les valeurs avec Ctrl+\**

Pour chaque remplacement :
1. `Ctrl+\`
2. Saisir l'ancien texte, `Entrée`
3. Saisir le nouveau texte, `Entrée`
4. Taper `A` pour tout remplacer

Effectuez trois remplacements successifs.

**Étape 3 — Ajouter la ligne finale**

Utilisez `Alt+/` pour aller à la fin du fichier, puis tapez
`env=production` sur une nouvelle ligne.

**Résultat attendu :**

```
host=production-server
port=3000
debug=false
db_host=prod-database
db_port=5432
env=production
```

---

### Configuration de nano

`nano` est personnalisable via le fichier `~/.nanorc`. Cette
configuration vous permettra d'activer des fonctionnalités
pratiques désactivées par défaut.

```bash
# Ouvrir le fichier de configuration
nano ~/.nanorc
```

Voici une configuration recommandée pour le développement :

```bash
# Afficher les numéros de ligne
set linenumbers

# Activer la coloration syntaxique automatique
include "/usr/share/nano/*.nanorc"

# Indentation automatique
set autoindent

# Afficher le curseur en bas de l'écran
set constantshow

# Taille des tabulations (4 espaces)
set tabsize 4

# Convertir les tabulations en espaces
set tabstospaces

# Mémoriser la position du curseur entre deux ouvertures
set positionlog
```

Après modification, rechargez simplement `nano`. La configuration
est prise en compte à chaque ouverture.

#### Exercice 3 — Configurer nano

Créez ou modifiez votre fichier `~/.nanorc` pour activer :
- Les numéros de ligne
- La coloration syntaxique
- L'indentation automatique
- Une taille de tabulation de 2 espaces (souvent préféré en
  JavaScript et YAML)

Vérifiez ensuite que la configuration est bien appliquée en
ouvrant un fichier `.js` ou `.sh`.

##### Correction exercice 3 {collapsible="true"}

```bash
nano ~/.nanorc
```

Contenu du fichier :

```bash
# Afficher les numéros de ligne
set linenumbers

# Activer la coloration syntaxique
include "/usr/share/nano/*.nanorc"

# Indentation automatique (hérite du niveau de la ligne précédente)
set autoindent

# 2 espaces pour les projets JS/YAML
set tabsize 2
set tabstospaces

# Afficher position curseur en permanence
set constantshow

# Mémoriser la position entre les ouvertures
set positionlog
```

Pour vérifier, ouvrez un fichier JavaScript :

```bash
nano test.js
```

Les mots-clés JavaScript devraient apparaître en couleur, et les
numéros de ligne devraient s'afficher à gauche.

---

## Exercice final de la partie

Vous travaillez en tant que développeur junior dans une entreprise.
Votre responsable vous demande de préparer la configuration initiale
d'un nouveau serveur de staging. Sans accès graphique, vous devez
tout faire depuis le terminal avec `nano`.

**Tâche 1** : Créez un fichier `deploy.env` contenant les variables
d'environnement suivantes :

```
NODE_ENV=staging
PORT=8080
DATABASE_URL=postgres://user:pass@db-staging:5432/myapp
REDIS_URL=redis://redis-staging:6379
LOG_LEVEL=info
```

**Tâche 2** : Créez un fichier `README-staging.md` qui documente le
serveur : nom du serveur, environnement, ports utilisés, et une
note indiquant que ce fichier a été créé manuellement.

**Tâche 3** : Modifiez le fichier `deploy.env` pour remplacer
`staging` par `preprod` partout (dans les valeurs des variables),
sans toucher aux noms des variables.

**Tâche 4** : Vérifiez le contenu final des deux fichiers avec
`cat`.

### Correction exercice final {collapsible="true"}

**Tâche 1 — Créer deploy.env**

```bash
nano deploy.env
```

Contenu :

```bash
NODE_ENV=staging
PORT=8080
DATABASE_URL=postgres://user:pass@db-staging:5432/myapp
REDIS_URL=redis://redis-staging:6379
LOG_LEVEL=info
```

`Ctrl+O`, `Entrée`, `Ctrl+X`.

**Tâche 2 — Créer README-staging.md**

```bash
nano README-staging.md
```

Contenu :

```markdown
# Serveur Staging

## Informations générales

- Environnement : staging
- Serveur : db-staging / redis-staging
- Port applicatif : 8080

## Note

Ce fichier a été créé manuellement lors de la configuration
initiale du serveur, sans interface graphique.
```

`Ctrl+O`, `Entrée`, `Ctrl+X`.

**Tâche 3 — Remplacer staging par preprod**

```bash
nano deploy.env
```

- `Ctrl+\`
- Chercher : `staging` → `Entrée`
- Remplacer par : `preprod` → `Entrée`
- Taper `A` pour tout remplacer

Résultat :

```bash
NODE_ENV=preprod
PORT=8080
DATABASE_URL=postgres://user:pass@db-preprod:5432/myapp
REDIS_URL=redis://redis-preprod:6379
LOG_LEVEL=info
```

**Tâche 4 — Vérification**

```bash
cat deploy.env
cat README-staging.md
```

**Point d'attention** : la variable `NODE_ENV` a bien été modifiée
aussi. Si vous vouliez préserver certaines occurrences, il aurait
fallu utiliser `N` (non) au lieu de `A` pour remplacer au cas par
cas.

## Conclusion de la partie

`nano` est votre premier outil de confiance en ligne de commande.
Simple d'accès, disponible sur tous les systèmes Linux, il couvre
la grande majorité des besoins de modification rapide. Vous avez
appris à l'ouvrir, naviguer, éditer, rechercher, remplacer et le
configurer pour votre confort.

Retenez les cinq raccourcis fondamentaux : `Ctrl+O` pour
sauvegarder, `Ctrl+X` pour quitter, `Ctrl+W` pour rechercher,
`Ctrl+\` pour remplacer, et `Ctrl+K`/`Ctrl+U` pour couper et
coller. Ces cinq raccourcis vous permettront de traiter 90 % des
situations rencontrées dans votre carrière.

La partie suivante vous introduit à `vim`, un éditeur plus puissant
mais également plus exigeant, que vous rencontrerez inévitablement
sur les serveurs où `nano` n'est pas disponible.
