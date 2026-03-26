# Partie 3 — Rechercher dans le contenu

## Introduction

Trouver une aiguille dans une botte de foin. C'est exactement ce
que font `grep` et les expressions régulières, mais avec une
efficacité redoutable : rechercher un motif précis dans des
milliers de fichiers en quelques secondes.

Imaginez un enquêteur qui doit retrouver toutes les mentions d'un
suspect dans des milliers de documents. Il ne les parcourt pas un à
un — il a un outil de recherche qui fait ça pour lui, en quelques
secondes. `grep` est cet outil pour le texte.

Dans votre quotidien de développeur, vous rechercherez des patterns
dans le code source (`grep -r "TODO" src/`), des erreurs dans des
logs (`grep "ERROR" app.log`), des configurations dans des fichiers
système (`grep "Port" /etc/ssh/sshd_config`). `grep` sera
systématiquement présent dans vos pipelines.

### La commande `grep`

`grep` (Global Regular Expression Print) recherche un motif dans
un fichier ou l'entrée standard et affiche les lignes qui
correspondent. C'est l'un des outils les plus utilisés de tout
l'écosystème Unix.

```bash
# Rechercher un mot dans un fichier
grep "erreur" app.log

# Recherche insensible à la casse
grep -i "erreur" app.log

# Afficher les numéros de ligne
grep -n "erreur" app.log

# Recherche récursive dans un répertoire
grep -r "TODO" src/

# Recherche récursive avec numéros de ligne
grep -rn "TODO" src/

# Afficher uniquement les noms des fichiers contenant le motif
grep -rl "TODO" src/

# Compter les occurrences
grep -c "erreur" app.log

# Inverser la recherche (lignes NE contenant PAS le motif)
grep -v "DEBUG" app.log

# Afficher N lignes de contexte autour de la correspondance
grep -A 3 "ERROR" app.log    # 3 lignes après
grep -B 2 "ERROR" app.log    # 2 lignes avant
grep -C 2 "ERROR" app.log    # 2 lignes avant ET après
```

#### Exemple pratique {id="exemple-pratique-8"}

Vous développez une application TypeScript et vous voulez trouver
tous les fichiers contenant des `console.log` oubliés avant une
mise en production.

```bash
# Trouver les console.log dans les fichiers TypeScript
grep -rn "console.log" --include="*.ts" src/

# Sortie :
# src/auth/login.ts:42:    console.log('User logged in:', userId);
# src/api/users.ts:18:    console.log('Fetching user', id);
# src/utils/helpers.ts:7: console.log('Debug:', data);
```

```bash
# Variante : ne pas chercher dans les tests
grep -rn "console.log" --include="*.ts" \
    --exclude-dir="__tests__" src/
```

#### Exercice 1

Vous avez un fichier de configuration Nginx
(`/etc/nginx/nginx.conf`). Vous voulez :

1. Trouver toutes les lignes contenant le mot "server"
2. Trouver les mêmes lignes avec leurs numéros
3. Compter combien de fois le mot "proxy" apparaît
4. Afficher les lignes ne contenant pas de commentaire
   (les commentaires commencent par `#`)

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Lignes contenant "server"
grep "server" /etc/nginx/nginx.conf

# 2. Avec numéros de ligne
grep -n "server" /etc/nginx/nginx.conf

# 3. Compter les occurrences de "proxy"
grep -c "proxy" /etc/nginx/nginx.conf

# 4. Lignes sans commentaire
grep -v "^#" /etc/nginx/nginx.conf
```

Pour la question 4, le `^` dans `"^#"` signifie "commence par" —
c'est votre première rencontre avec les expressions régulières, que
nous allons maintenant approfondir.

---

### Introduction aux expressions régulières

Les expressions régulières (regex) sont un langage de description
de motifs. Elles permettent de décrire des recherches complexes que
l'on ne pourrait pas exprimer avec un simple mot.

Imaginez que vous cherchez non pas "le mot exact ERROR" mais "toute
ligne qui commence par une date en format AAAA-MM-JJ suivie du mot
ERROR". Les regex vous permettent d'exprimer ça.

Voici les métacaractères fondamentaux :

```
.       Un caractère quelconque (sauf saut de ligne)
*       Le caractère précédent, 0 fois ou plus
+       Le caractère précédent, 1 fois ou plus (avec -E)
?       Le caractère précédent, 0 ou 1 fois (avec -E)
^       Début de ligne
$       Fin de ligne
[abc]   Un caractère parmi a, b ou c
[^abc]  Un caractère qui n'est PAS a, b ou c
[0-9]   Un chiffre
[a-z]   Une lettre minuscule
[a-zA-Z] Une lettre (minuscule ou majuscule)
\d      Un chiffre (avec -P pour PCRE)
\w      Un caractère de mot (lettre, chiffre, _) (avec -P)
\s      Un espace blanc (avec -P)
(a|b)   a ou b (avec -E)
```

<note>
`grep` de base utilise les expressions régulières basiques (BRE).
Pour les regex étendues (avec `+`, `?`, `|`, `()`), utilisez
`grep -E` (ou son alias `egrep`). Pour les regex Perl complètes
(avec `\d`, `\w`), utilisez `grep -P`.
</note>

```bash
# Lignes commençant par un chiffre
grep "^[0-9]" fichier.txt

# Lignes se terminant par un point-virgule
grep ";$" fichier.js

# Lignes vides
grep "^$" fichier.txt

# Lignes non vides
grep -v "^$" fichier.txt

# Trouver des adresses email (pattern simplifié)
grep -E "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}" \
    fichier.txt

# Trouver des lignes avec exactement un espace entre deux mots
grep -E "^[a-z]+ [a-z]+$" fichier.txt

# Trouver des codes HTTP 4xx ou 5xx dans un log
grep -E " [45][0-9]{2} " access.log
```

Le diagramme suivant illustre comment une regex correspond à une
chaîne :

```mermaid
flowchart LR
    A["[2024]-[03]-[15]"] --> B["^[0-9]{4}-[0-9]{2}-[0-9]{2}$"]
    B --> C{Correspond ?}
    C -->|Oui| D["Ligne sélectionnée"]
    C -->|Non| E["Ligne ignorée"]

    style D fill:#d4edda
    style E fill:#f8d7da
```

#### Exemple pratique {id="exemple-pratique-9"}

Vous analysez un fichier de logs d'application. Vous voulez extraire
uniquement les lignes qui correspondent à des erreurs critiques, dont
vous savez qu'elles ont le format `[CRITICAL]` ou `[ERROR]` suivi
du code d'erreur entre parenthèses.

```bash
# Lignes contenant [CRITICAL] ou [ERROR]
grep -E "\[(CRITICAL|ERROR)\]" app.log

# Erreurs avec un code numérique entre parenthèses
grep -E "\[(CRITICAL|ERROR)\] \([0-9]+\)" app.log

# Compter par niveau de sévérité
grep -c "\[CRITICAL\]" app.log
grep -c "\[ERROR\]" app.log
```

#### Exercice 2

Vous avez un fichier `contacts.txt` contenant des lignes au format
libre avec des informations de contacts mélangées. Vous voulez
extraire :

1. Toutes les lignes contenant une adresse email
2. Toutes les lignes contenant un numéro de téléphone français
   (format : 0X XX XX XX XX)
3. Toutes les lignes commençant par "M." ou "Mme"

Écrivez les trois commandes `grep -E` correspondantes.

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Lignes avec une adresse email (pattern simplifié)
grep -E "[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-z]{2,}" \
    contacts.txt

# 2. Numéro de téléphone français (0X XX XX XX XX)
grep -E "0[0-9]( [0-9]{2}){4}" contacts.txt

# 3. Lignes commençant par M. ou Mme
grep -E "^M(me|\.)" contacts.txt
```

Les expressions régulières peuvent être intimidantes au début. La
bonne approche est de les construire progressivement :
commencez par le pattern le plus simple, testez-le, puis
affinez-le. `grep -E "0[0-9]"` d'abord, puis ajoutez les groupes
de chiffres.

---

### Recherche dans les fichiers de code avec `grep`

En tant que développeur, `grep` devient votre outil de navigation
dans le code source. Voici les patterns les plus utiles au quotidien.

```bash
# Trouver tous les TODOs et FIXMEs dans le projet
grep -rn "TODO\|FIXME" --include="*.{js,ts,py}" src/

# Trouver les imports d'un module spécifique
grep -rn "from 'express'" --include="*.ts" .

# Trouver les définitions de fonctions en Python
grep -n "^def " script.py

# Trouver les classes en TypeScript
grep -n "^class " --include="*.ts" -r src/

# Trouver les appels à console.error (mais pas console.log)
grep -rn "console\.error" --include="*.js" src/

# Chercher une variable et ses utilisations
grep -rn "\bmonVariable\b" src/
```

Le `\b` dans `\bmonVariable\b` est une "frontière de mot" : il
s'assure que vous trouvez `monVariable` mais pas `maMonVariable` ni
`monVariableTemp`. Très utile pour éviter les faux positifs lors
de recherches dans du code.

```bash
# Exclure les répertoires node_modules et .git
grep -rn "pattern" --exclude-dir={node_modules,.git} .

# Chercher dans des extensions spécifiques
grep -rn "pattern" --include="*.{ts,tsx}" .

# Afficher uniquement les noms de fichiers avec le nombre
# de correspondances
grep -rc "TODO" --include="*.ts" src/ | grep -v ":0$"
```

#### Exercice 3

Vous travaillez sur un projet TypeScript. Vous voulez faire un
"audit" du code avant une mise en production. Écrivez les commandes
`grep` permettant de :

1. Lister tous les fichiers `.ts` contenant des `console.log`
2. Trouver toutes les variables déclarées avec `var` (déconseillé
   en TypeScript moderne, il faut utiliser `const` ou `let`)
3. Compter le nombre total de `TODO` dans tout le projet (dossier
   `src/`, fichiers `.ts` uniquement)

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Fichiers contenant des console.log
grep -rl "console\.log" --include="*.ts" src/

# 2. Déclarations var (en début de ligne, avec indentation possible)
grep -rn "^\s*var " --include="*.ts" src/

# 3. Compter les TODO
grep -rc "TODO" --include="*.ts" src/ \
    | cut -d':' -f2 \
    | paste -sd+ \
    | bc
```

Pour la question 3, le pipeline est intéressant : `grep -rc` affiche
`fichier:nombre` pour chaque fichier. `cut -d':' -f2` extrait les
nombres. `paste -sd+` les joint avec `+`. `bc` fait l'addition.
Alternativement, `grep -rn "TODO" --include="*.ts" src/ | wc -l`
est plus simple et tout aussi correct.

---

## Exercice final

Vous êtes développeur dans une équipe qui vous a confié la tâche
d'analyser la qualité d'un dépôt legacy avant migration. Le dépôt
contient des fichiers `.js` dans `src/` et des fichiers de log dans
`logs/`.

Construisez les commandes répondant aux besoins suivants :

1. **Inventaire des dettes techniques** : trouvez tous les fichiers
   `.js` contenant `TODO`, `FIXME` ou `HACK`. Affichez le nom du
   fichier, le numéro de ligne et la ligne en question.

2. **Analyse des erreurs en production** : le fichier `logs/prod.log`
   contient des lignes au format
   `[2024-03-15 10:23:01] [LEVEL] message`.
   Extrayez uniquement les lignes de niveau `ERROR` ou `CRITICAL`
   de la dernière semaine (supposons que les dates commencent par
   `[2024-03-1` pour simplifier).

3. **Détection de credentials oubliés** : cherchez dans tous les
   fichiers `.js` et `.ts` des lignes contenant `password`, `secret`
   ou `apikey` (insensible à la casse), en excluant les fichiers
   de test (`.test.js`, `.spec.ts`).

### Correction exercice final {collapsible="true"}

```bash
# 1. Dettes techniques
grep -rn -E "TODO|FIXME|HACK" --include="*.js" src/

# 2. Erreurs et critiques de la dernière semaine
grep -E "\[2024-03-1[0-9]" logs/prod.log \
    | grep -E "\[(ERROR|CRITICAL)\]"

# 3. Détection de credentials potentiels
grep -rni -E "password|secret|apikey" \
    --include="*.js" \
    --include="*.ts" \
    --exclude="*.test.js" \
    --exclude="*.spec.ts" \
    src/
```

Pour la question 2, on chaîne deux `grep` : le premier filtre par
date, le second filtre par niveau. On aurait pu écrire la regex en
une seule commande :

```bash
grep -E "\[2024-03-1[0-9].+\[(ERROR|CRITICAL)\]" logs/prod.log
```

Pour la question 3, l'option `-i` rend la recherche insensible à
la casse, ce qui permet de capturer `password`, `PASSWORD`,
`Password` et toutes les variantes.

## Conclusion de la partie

`grep` est devenu l'un de vos outils les plus polyvalents. La
maîtrise des expressions régulières de base — `^`, `$`, `.`, `*`,
`+`, `[]`, `|` — vous permet de décrire des motifs précis que vous
ne pourriez pas exprimer autrement.

Ce qui rend `grep` vraiment puissant, c'est son intégration dans
les pipelines : `tail -f logs/app.log | grep "ERROR"` pour un
monitoring en temps réel, ou `grep -r "pattern" src/ | wc -l` pour
compter des occurrences à travers tout un projet. Dans la partie
suivante, vous apprendrez à transformer le texte avec `sed`, `awk`
et `jq` — et à modifier des fichiers directement depuis la ligne
de commande.
