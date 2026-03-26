# Conclusion du module 4

Ce module vous a emmené au coeur de l'une des compétences les plus
valorisées pour un développeur travaillant en environnement Linux :
la capacité à lire, analyser et transformer des données textuelles
directement depuis le terminal, sans interface graphique, sans IDE.

Vous avez parcouru quatre grandes familles d'outils, chacune
correspondant à une étape naturelle du traitement de données.

Dans la **Partie 1**, vous avez appris à lire des fichiers de façon
intelligente. `cat` pour les fichiers courts, `less` pour la
navigation interactive dans des fichiers volumineux, `head` et `tail`
pour accéder rapidement aux premières ou dernières lignes — et
surtout `tail -f` pour suivre des logs en temps réel, un réflexe
que vous utiliserez dès votre première mise en production.

La **Partie 2** vous a donné les outils d'analyse quantitative :
`wc` pour compter, `sort` pour ordonner, `uniq` pour dédupliquer et
comptabiliser, `cut` pour extraire des colonnes, `tr` pour transformer
des caractères. Vous avez vu comment le pipeline
`sort | uniq -c | sort -rn` devient un analyseur de fréquences
redoutablement efficace.

La **Partie 3** a introduit `grep` et les expressions régulières.
Chercher un motif simple ou complexe dans des milliers de fichiers,
filtrer par contexte, compter des occurrences, naviguer dans du
code source — `grep -rn` est devenu un réflexe de développeur.

Enfin, la **Partie 4** vous a donné les outils de transformation :
`sed` pour les substitutions et modifications en place, `awk` pour
le traitement tabulaire et les agrégations, `jq` pour le JSON. Vous
pouvez désormais adapter un fichier de configuration d'un
environnement à un autre en une seule commande.

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Vous voulez afficher les 20 dernières lignes d'un
fichier de log et surveiller les nouvelles lignes en temps réel.
Quelle commande utilisez-vous ?

A. `cat -20 -f fichier.log`
B. `tail -n 20 -f fichier.log`
C. `less -n 20 +F fichier.log`
D. `head -f -20 fichier.log`

---

**Question 2** : Quelle commande permet de compter le nombre de
lignes contenant le mot "ERROR" dans un fichier `app.log` ?

A. `wc -l "ERROR" app.log`
B. `grep -l "ERROR" app.log`
C. `grep -c "ERROR" app.log`
D. `count "ERROR" app.log`

---

**Question 3** : Vous avez un fichier CSV avec les colonnes
`id,nom,email,ville`. Quelle commande extrait uniquement les emails
(3e colonne) ?

A. `cut -c3 fichier.csv`
B. `awk '{print $3}' fichier.csv`
C. `cut -d',' -f3 fichier.csv`
D. `grep -f3 fichier.csv`

---

**Question 4** : Vous voulez remplacer toutes les occurrences de
`localhost` par `prod.server.com` dans un fichier `config.yml`
**sans modifier le fichier original**. Quelle commande est correcte ?

A. `sed -i 's/localhost/prod.server.com/g' config.yml`
B. `sed 's/localhost/prod.server.com/g' config.yml`
C. `sed 's/localhost/prod.server.com/' config.yml`
D. `replace config.yml localhost prod.server.com`

---

**Question 5** : Quel pipeline produit la liste des adresses IP
les plus fréquentes (du plus fréquent au moins fréquent) depuis
un fichier dont le premier champ est une adresse IP ?

A. `cut -d' ' -f1 access.log | uniq -c | sort -rn`
B. `cut -d' ' -f1 access.log | sort | uniq -c | sort -rn`
C. `sort access.log | cut -d' ' -f1 | uniq -c`
D. `awk '{print $1}' access.log | sort -rn | uniq`

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre `grep -v "^#"`
et `grep "^[^#]"`. Ces deux commandes produisent-elles le même
résultat ? Dans quel cas diffèrent-elles ?

**Question 2** : Vous avez un fichier `data.csv` de 500 000 lignes
avec une ligne d'en-tête. Décrivez le pipeline de commandes qui
permet d'obtenir la liste des valeurs uniques du 3e champ, triées
par ordre alphabétique, en ignorant l'en-tête.

**Question 3** : Dans quel cas préférez-vous `awk` à `cut` pour
extraire des colonnes d'un fichier ? Donnez un exemple concret.

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

`tail -n 20 -f fichier.log` est la commande correcte. L'option
`-n 20` affiche les 20 dernières lignes, et `-f` (follow) maintient
le fichier ouvert pour afficher les nouvelles lignes au fur et
à mesure. Les options peuvent s'écrire aussi `tail -20f fichier.log`.
`less +F` permet aussi de suivre un fichier, mais n'a pas d'option
pour limiter les lignes initiales de la même façon.

#### Réponse 2 : **C**

`grep -c "ERROR" app.log` compte le nombre de lignes contenant
"ERROR". L'option `-c` (count) affiche uniquement le compte.
`grep -l` affiche les noms de fichiers (utile avec plusieurs
fichiers), pas le compte. `wc -l` compte les lignes, mais ne filtre
pas — il faudrait `grep "ERROR" app.log | wc -l` pour obtenir le
même résultat qu'avec `-c`.

#### Réponse 3 : **C**

`cut -d',' -f3 fichier.csv` est correcte : `-d','` définit la
virgule comme séparateur de champs, et `-f3` extrait le 3e champ.
`cut -c3` extrait le 3e caractère de chaque ligne, pas le 3e
champ. `awk '{print $3}'` fonctionne avec des séparateurs
d'espaces, pas des virgules — il faudrait `awk -F',' '{print $3}'`.

#### Réponse 4 : **B**

`sed 's/localhost/prod.server.com/g' config.yml` affiche le
résultat sur la sortie standard sans modifier le fichier.
La réponse A avec `-i` modifie le fichier en place — ce n'est
pas ce que demande la question. La réponse C sans le flag `g`
ne remplacerait que la première occurrence par ligne.

#### Réponse 5 : **B**

`cut -d' ' -f1 access.log | sort | uniq -c | sort -rn` est le
pipeline correct. L'étape `sort` avant `uniq -c` est indispensable
car `uniq` ne traite que les doublons **consécutifs**. Sans tri
préalable, des adresses IP identiques mais non adjacentes seraient
comptées séparément. La réponse A est incorrecte pour cette raison.

### Réponses aux questions ouvertes

#### Réponse 1

`grep -v "^#"` affiche toutes les lignes qui **ne commencent pas
par `#`**. `grep "^[^#]"` affiche toutes les lignes qui
**commencent par un caractère qui n'est pas `#`**.

Ces deux commandes diffèrent pour les **lignes vides** : une ligne
vide ne commence par aucun caractère, donc `grep "^[^#]"` ne la
sélectionne pas (il n'y a pas de premier caractère à vérifier).
En revanche, `grep -v "^#"` la sélectionne car elle ne commence
pas par `#`.

En pratique, pour filtrer les commentaires et lignes vides d'un
fichier de configuration, on utilise souvent :

```bash
grep -v "^#" config.txt | grep -v "^$"
# ou en une seule commande :
grep -vE "^#|^$" config.txt
```

#### Réponse 2

```bash
tail -n +2 data.csv | cut -d',' -f3 | sort -u
```

Détail du pipeline : `tail -n +2` saute la ligne d'en-tête en
affichant à partir de la ligne 2. `cut -d',' -f3` extrait le
3e champ (séparateur virgule). `sort -u` trie alphabétiquement
et supprime les doublons simultanément.

Une alternative équivalente utilisant `sort` puis `uniq` :

```bash
tail -n +2 data.csv | cut -d',' -f3 | sort | uniq
```

#### Réponse 3

On préfère `awk` à `cut` dans trois situations principales.

D'abord quand le séparateur est multiple ou variable (espaces
multiples) : `awk '{print $3}'` gère naturellement les séparateurs
d'espaces multiples, là où `cut` exige un séparateur unique et fixe.

Ensuite quand on a besoin d'une condition : `awk '$4 > 100 {print $2}'`
n'affiche le 2e champ que si le 4e est supérieur à 100. `cut` ne
propose pas de filtrage conditionnel.

Enfin quand on veut calculer : `awk '{sum += $3} END {print sum}'`
permet des agrégations que `cut` ne peut pas faire.

Exemple concret : avec un log d'accès Nginx, afficher les URLs des
requêtes dont le temps de réponse (dernier champ) dépasse 1000ms :

```bash
awk '$NF > 1000 {print $7}' access.log
```

`cut` ne pourrait pas exprimer cette condition.

---

## Conclusion du module

### Ce que vous avez appris

Ce module vous a transmis un ensemble cohérent de compétences
pour travailler avec des fichiers texte en ligne de commande.

Vous savez choisir le bon outil de lecture selon la situation :
`cat` pour les fichiers courts, `less` pour la navigation
interactive, `head`/`tail` pour accéder à des parties précises,
et `tail -f` pour le monitoring en temps réel.

Vous maîtrisez l'analyse quantitative avec `wc`, `sort`, `uniq`,
`cut` et `tr`, et vous savez les composer en pipelines pour
extraire des statistiques pertinentes de n'importe quel fichier
tabulaire.

Vous pouvez rechercher des motifs avec `grep` et des expressions
régulières de base, filtrer par contexte, compter des occurrences
et naviguer dans du code source de façon efficace.

Enfin, vous êtes capable de transformer des fichiers avec `sed`
pour des substitutions et nettoyages, de traiter des données
tabulaires avec `awk` pour des agrégations et calculs, et de
manipuler du JSON avec `jq` pour interagir avec des API et des
fichiers de configuration modernes.

### Aller plus loin

Les regex sont un univers en elles-mêmes. Les expressions abordées
ici sont les bases (BRE/ERE). Pour aller plus loin, explorez les
regex PCRE avec `grep -P` ou l'outil `ripgrep` (`rg`) qui les
supporte nativement et est bien plus rapide sur les grands projets.

`awk` est un véritable langage de programmation. Ce que vous avez
vu ici en est la surface. Le livre "The AWK Programming Language"
(disponible gratuitement en ligne) est la référence si vous voulez
exploiter son plein potentiel.

Pour `jq`, la documentation officielle sur [jqlang.org](https://jqlang.org/)
est très bien faite et propose un playground en ligne pour tester
vos filtres.

### Conseils pour la pratique professionnelle

Prenez l'habitude de **tester avant d'agir** : avec `sed`, simulez
toujours sans `-i` avant d'appliquer la modification. Avec
des pipelines complexes, construisez-les progressivement en
vérifiant le résultat à chaque étape.

**Documentez vos pipelines** utiles. Un alias ou une petite
fonction dans votre `~/.bashrc` pour le pipeline `sort | uniq -c | sort -rn`
vous fera gagner un temps précieux.

Apprenez à utiliser `Ctrl+R` dans votre terminal : la recherche
inversée dans l'historique vous permettra de retrouver en quelques
secondes ces pipelines complexes que vous avez construits.

### Ressources complémentaires

- [explainshell.com](https://explainshell.com/) — décompose n'importe
  quelle commande shell en expliquant chaque option
- [regexr.com](https://regexr.com/) — éditeur et testeur de regex
  interactif avec documentation intégrée
- [jqlang.org/jq/manual](https://jqlang.org/jq/manual/) — référence
  complète de `jq` avec exemples
- [learnbyexample.github.io](https://learnbyexample.github.io/learn_gnugrep_ripgrep/)
  — guide complet sur `grep` et ses variantes modernes
- Livre "The AWK Programming Language" de Aho, Weinberger, Kernighan
  (disponible gratuitement en ligne)

### Mot de fin

Vous venez de franchir un cap important. Les outils de ce module
sont ceux que les développeurs et administrateurs système expérimentés
utilisent au quotidien depuis des décennies — et pour une bonne
raison : ils sont fiables, rapides et universellement disponibles
sur tout système Unix.

La prochaine fois que vous serez face à un fichier de log de
plusieurs millions de lignes à analyser en urgence, ou face à un
fichier de configuration à adapter pour un nouveau déploiement,
vous saurez exactement quoi faire. Et vous le ferez en quelques
secondes.
