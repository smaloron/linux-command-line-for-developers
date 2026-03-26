# Partie 1 — Afficher le contenu des fichiers

## Introduction

Vous avez un fichier sous la main. Comment en lire le contenu ?
La réponse dépend de la situation : s'agit-il d'un fichier de deux
lignes ou d'un fichier de journal de 2 millions de lignes ? Voulez-
vous le lire en entier, seulement la fin, ou le surveiller en temps
réel pendant qu'il grandit ?

C'est un peu comme choisir comment consulter un livre : parfois on le
lit de la première à la dernière page, parfois on va directement à
la dernière page pour voir comment ça finit, et parfois on l'ouvre
à la page marquée d'un signet. Linux propose exactement ces modes de
lecture, avec les bons outils pour chaque situation.

Maîtriser ces commandes vous évitera de charger en mémoire un
fichier de 5 Go pour en lire les dix premières lignes — erreur
classique du débutant qui utilise `cat` sur tout.

### La commande `cat`

Avez-vous déjà voulu lire un fichier de configuration pour comprendre
comment un service est configuré ? C'est le cas d'usage parfait pour
`cat`.

`cat` (concatenate) affiche le contenu intégral d'un ou plusieurs
fichiers sur la sortie standard. Simple, directe, sans fioritures.
C'est la commande à utiliser pour les **fichiers courts** dont vous
voulez voir l'intégralité en un coup.

```bash
# Afficher un fichier de configuration
cat /etc/hosts

# Afficher plusieurs fichiers à la suite
cat fichier1.txt fichier2.txt

# Afficher avec numéros de ligne
cat -n script.sh

# Afficher en rendant les caractères non imprimables visibles
cat -A fichier.txt
```

`cat -A` est particulièrement utile pour détecter les fins de ligne
Windows (`\r\n`, affichées comme `^M$`) dans des fichiers qui posent
des problèmes de compatibilité — situation fréquente quand on travaille
en équipe sur Windows et Linux.

<warning>
Utiliser `cat` sur un fichier de logs de production (plusieurs
centaines de mégaoctets) va inonder votre terminal et bloquer votre
shell pendant de longues secondes. Préférez `less` dès que le fichier
dépasse quelques dizaines de lignes.
</warning>

#### Exemple pratique {id="exemple-pratique-1"}

Vous venez de créer un fichier `.env` pour votre application. Vous
voulez vérifier son contenu avant de démarrer le serveur.

```bash
# Vérifier rapidement un fichier .env
cat .env

# Sortie attendue :
# NODE_ENV=development
# PORT=3000
# DB_HOST=localhost
# DB_NAME=myapp
```

#### Exercice 1

Vous travaillez sur un projet Node.js. Affichez le contenu du fichier
`package.json` situé à la racine de votre projet, en faisant
apparaître les numéros de ligne. Quel est le numéro de la ligne
contenant la clé `"scripts"` ?

Cherchez également à afficher deux fichiers à la suite : `package.json`
puis `README.md`.

##### Correction exercice 1 {collapsible="true"}

```bash
# Afficher avec numéros de ligne
cat -n package.json

# Afficher deux fichiers à la suite
cat package.json README.md
```

Le numéro de ligne de `"scripts"` dépend de votre fichier. L'option
`-n` numérote toutes les lignes à partir de 1, ce qui vous permet de
localiser rapidement n'importe quelle section.

La concaténation de fichiers (`cat fichier1 fichier2`) affiche leur
contenu dans l'ordre indiqué, séparés simplement par leur contenu
respectif. C'est de là que vient le nom de la commande.

---

### La commande `less`

Avez-vous déjà eu à consulter un fichier de log de serveur web en
production ? Ces fichiers font souvent plusieurs mégaoctets. `less`
est votre meilleur ami : il vous permet de naviguer dans un fichier
volumineux **sans le charger entièrement en mémoire**.

Son nom est un jeu de mots : *less is more* (moins c'est plus),
allusion à la commande `more` qu'il remplace avantageusement. `less`
ne charge que la portion du fichier visible à l'écran, ce qui le rend
instantané même sur des fichiers gigantesques.

```bash
# Ouvrir un fichier avec less
less /var/log/syslog

# Ouvrir plusieurs fichiers
less fichier1.log fichier2.log
```

Une fois dans `less`, les raccourcis essentiels sont :

```
j ou Flèche bas  — Descendre d'une ligne
k ou Flèche haut — Monter d'une ligne
Espace           — Descendre d'une page
b                — Monter d'une page
g                — Aller au début du fichier
G                — Aller à la fin du fichier
/motif           — Rechercher en avant
?motif           — Rechercher en arrière
n                — Occurrence suivante
N                — Occurrence précédente
q                — Quitter
```

```bash
# Ouvrir un fichier et aller directement à la fin
less +G /var/log/nginx/access.log

# Ouvrir un fichier en surlignant un motif de recherche
less +/ERROR /var/log/app.log
```

#### Exemple pratique {id="exemple-pratique-2"}

Un utilisateur vous signale une erreur 500 sur votre application.
Vous voulez consulter les logs Nginx pour comprendre ce qui s'est
passé.

```bash
# Ouvrir le log d'accès Nginx
less /var/log/nginx/access.log

# Une fois dans less, rechercher les erreurs 500
/500

# Naviguer entre les occurrences avec n et N
```

#### Exercice 2

Ouvrez le fichier `/etc/passwd` avec `less`. Ce fichier contient la
liste des utilisateurs du système (un par ligne). Naviguez jusqu'à
la fin du fichier, puis revenez au début. Cherchez la ligne
correspondant à l'utilisateur `root`. Quelles informations y
trouve-t-on ?

##### Correction exercice 2 {collapsible="true"}

```bash
less /etc/passwd

# Dans less :
# G        → aller à la fin
# g        → revenir au début
# /root    → chercher "root"
# Entrée   → valider la recherche
```

La ligne `root` ressemble à :

```
root:x:0:0:root:/root:/bin/bash
```

Les champs séparés par `:` sont dans l'ordre : nom d'utilisateur,
mot de passe (x = stocké dans `/etc/shadow`), UID, GID, description,
répertoire personnel, shell par défaut.

---

### Les commandes `head` et `tail`

Voici une situation courante : vous voulez simplement voir les
premières ou les dernières lignes d'un fichier. Peut-être les
en-têtes d'un CSV pour comprendre sa structure, ou les derniers
messages d'un fichier de log.

`head` et `tail` sont faites pour ça. Elles ne lisent que la
portion demandée — ce qui les rend extrêmement rapides même sur
des fichiers volumineux.

```bash
# Afficher les 10 premières lignes (par défaut)
head fichier.csv

# Afficher les 20 premières lignes
head -n 20 fichier.csv

# Afficher les 5 dernières lignes
tail -n 5 /var/log/app.log

# Afficher tout sauf les 5 premières lignes
tail -n +6 fichier.csv
```

La syntaxe `tail -n +N` mérite une attention particulière : elle
signifie "afficher à partir de la ligne N". C'est utile pour sauter
l'en-tête d'un fichier CSV avant de le traiter.

#### Suivre un fichier en temps réel avec `tail -f`

`tail -f` (follow) est peut-être la variante la plus précieuse en
contexte professionnel. Elle maintient le fichier ouvert et affiche
les nouvelles lignes au fur et à mesure qu'elles sont écrites.
C'est l'outil de monitoring de logs par excellence.

```bash
# Suivre les logs en temps réel
tail -f /var/log/nginx/access.log

# Suivre plusieurs fichiers simultanément
tail -f /var/log/nginx/access.log /var/log/nginx/error.log

# Suivre en filtrant (combiné avec grep)
tail -f /var/log/app.log | grep "ERROR"
```

<tip>
`tail -f` reste actif jusqu'à ce que vous appuyiez sur `Ctrl+C`.
En combinaison avec `grep`, c'est un monitoring de logs en temps
réel basique mais très efficace pour le débogage.
</tip>

#### Exemple pratique {id="exemple-pratique-3"}

Vous déployez une nouvelle version de votre application et voulez
surveiller les logs en temps réel pour détecter d'éventuelles
erreurs au démarrage.

```bash
# Ouvrir un premier terminal — suivre les logs
tail -f /var/log/myapp/app.log

# Dans ce même terminal, les nouvelles lignes apparaissent
# automatiquement :
# [2024-03-15 10:23:01] INFO  Server starting on port 3000
# [2024-03-15 10:23:02] INFO  Database connected
# [2024-03-15 10:23:02] INFO  Server ready
```

#### Exercice 3

Vous recevez un fichier CSV de données clients (`clients.csv`) avec
une ligne d'en-tête. Vous voulez :

1. Voir les 3 premières lignes pour comprendre la structure
2. Voir les 5 dernières lignes pour vérifier les dernières entrées
3. Afficher le fichier en sautant la ligne d'en-tête (à partir de
   la ligne 2)

Écrivez les trois commandes correspondantes.

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Les 3 premières lignes (en-tête + 2 lignes de données)
head -n 3 clients.csv

# 2. Les 5 dernières lignes
tail -n 5 clients.csv

# 3. Tout le fichier sauf la première ligne
tail -n +2 clients.csv
```

La commande `tail -n +2` est particulièrement pratique pour le
traitement de fichiers CSV : elle vous permet de passer directement
le contenu (sans en-tête) à d'autres commandes de traitement comme
`awk` ou `sort`.

---

## Exercice final

Vous êtes développeur sur une application web. Le fichier de log
d'accès de votre serveur Nginx se trouve à
`/var/log/nginx/access.log`. Un collègue vous signale des lenteurs
depuis environ une heure.

Voici un extrait du format des lignes de ce log :

```
192.168.1.42 - - [15/Mar/2024:10:23:01 +0000] "GET /api/users HTTP/1.1" 200 1452
192.168.1.13 - - [15/Mar/2024:10:23:05 +0000] "POST /api/login HTTP/1.1" 500 0
```

En utilisant uniquement les commandes vues dans cette partie
(`cat`, `less`, `head`, `tail`), répondez aux questions suivantes :

1. Comment consulteriez-vous les 50 dernières lignes pour voir les
   requêtes récentes ?
2. Comment surveilleriez-vous les nouvelles requêtes en temps réel
   sans bloquer votre terminal sur un fichier trop volumineux ?
3. Comment ouvririez-vous le fichier complet de façon à pouvoir le
   parcourir et rechercher le mot "500" ?

Écrivez les trois commandes et expliquez brièvement pourquoi vous
avez choisi cette commande plutôt qu'une autre pour chaque cas.

### Correction exercice final {collapsible="true"}

```bash
# 1. Les 50 dernières lignes
tail -n 50 /var/log/nginx/access.log
```

Pourquoi `tail` et non `cat` ? Parce que le fichier peut être
volumineux. `tail -n 50` est instantané et ne lit que les dernières
lignes, quel que soit la taille du fichier.

```bash
# 2. Surveillance en temps réel
tail -f /var/log/nginx/access.log
```

`tail -f` est la seule commande qui maintient le fichier ouvert et
affiche les nouvelles lignes au fur et à mesure. `cat` afficherait
le fichier en entier une seule fois. `less` permet la navigation
mais ne suit pas les nouvelles entrées (sauf avec `less +F`).

```bash
# 3. Parcourir et rechercher
less /var/log/nginx/access.log
# Puis dans less :
# /500
```

`less` est le bon choix pour la navigation interactive dans un
fichier volumineux. Une fois ouvert, la recherche `/500` met en
surbrillance toutes les occurrences et permet de naviguer entre
elles avec `n` et `N`. `cat` afficherait tout d'un coup sans
possibilité de navigation ni de recherche.

## Conclusion de la partie

Dans cette partie, vous avez découvert les quatre outils essentiels
pour lire des fichiers en ligne de commande. La règle d'or est la
suivante : choisissez l'outil adapté à votre besoin.

`cat` pour les fichiers courts que vous voulez voir en entier,
`less` pour naviguer dans des fichiers volumineux de façon
interactive, `head` pour voir le début (en-têtes de CSV, premières
entrées de log), et `tail` pour voir la fin — ou surveiller un
fichier en temps réel avec l'option `-f`, l'outil de débogage en
production que vous utiliserez très régulièrement.

Ces commandes sont rarement utilisées seules : dans la partie
suivante, vous apprendrez à les combiner avec des outils d'analyse
pour extraire exactement l'information dont vous avez besoin.
