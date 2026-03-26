# Partie 2 — Visualiser les processus

## Introduction

Vous savez maintenant ce qu'est un processus. Il est temps d'apprendre
à les observer. Imaginez un contrôleur aérien : il ne pilote pas les
avions lui-même, mais il surveille tous les vols sur son radar, voit
leur position, leur altitude, leur vitesse, et intervient si quelque
chose ne va pas. Votre terminal est ce radar pour les processus de votre
système.

Linux met à votre disposition plusieurs outils complémentaires : `ps`
pour une photographie instantanée et scriptable, `top` pour un
monitoring temps réel, et `htop` pour une expérience interactive plus
riche. Chacun a ses forces ; un bon développeur sait lequel utiliser
selon la situation.

---

### La commande `ps` : la photographie des processus

Comment obtenir une liste précise des processus, filtrable et
intégrable dans des scripts ?

`ps` (Process Status) affiche une photographie de l'état des processus
à l'instant T. C'est un outil de choix pour les scripts et pour les
requêtes précises car sa sortie est stable et analysable avec `grep`,
`awk` ou `sort`.

`ps` supporte deux syntaxes d'options, ce qui peut prêter à confusion :

- **Syntaxe BSD** (sans tiret) : `ps aux`
- **Syntaxe Unix** (avec tiret) : `ps -ef`

```bash
# Syntaxe BSD : tous les processus, format étendu
ps aux

# Syntaxe Unix : tous les processus, format complet
ps -ef

# Colonnes de ps aux :
# USER  PID  %CPU  %MEM  VSZ   RSS   TTY  STAT  START  TIME  COMMAND
```

Décortiquons les colonnes importantes :

- **PID** : identifiant du processus
- **%CPU** : pourcentage CPU consommé (peut dépasser 100 % sur multi-core)
- **%MEM** : pourcentage de la RAM physique utilisée
- **VSZ** : taille virtuelle en Ko (mémoire allouée)
- **RSS** : Resident Set Size — mémoire réellement en RAM (en Ko)
- **STAT** : état du processus (R, S, D, T, Z)
- **START** : heure ou date de démarrage
- **TIME** : temps CPU total consommé
- **COMMAND** : commande avec ses arguments

```bash
# Afficher uniquement les processus de l'utilisateur courant
ps u

# Afficher un processus spécifique par PID
ps -p 1234 -o pid,ppid,stat,comm,args

# Afficher les processus triés par consommation CPU
ps aux --sort=-%cpu | head -10

# Afficher les processus triés par consommation mémoire
ps aux --sort=-%mem | head -10

# Rechercher un processus par nom
ps aux | grep node

# Afficher les enfants d'un processus (format arbre)
ps --forest -o pid,ppid,stat,comm -p 1024 --ppid 1024
```

#### Format personnalisé avec `-o`

L'option `-o` permet de choisir exactement les colonnes affichées.
C'est très utile dans les scripts :

```bash
# Format personnalisé : PID, nom, CPU, mémoire, état
ps -eo pid,comm,%cpu,%mem,stat --sort=-%cpu | head -20

# Trouver le PID d'un processus par son nom exactement
ps -C node -o pid=

# Afficher PID et commande pour un PID donné
ps -p 42 -o pid=,comm=
```

#### Exemple pratique {id="exemple-pratique-2"}

Scénario courant : votre application Node.js se plaint que le port
3000 est déjà occupé. Vous voulez savoir quel processus l'utilise
et obtenir son PID pour le terminer.

```bash
# Étape 1 : trouver le PID du processus sur le port 3000
# (méthode réseau — vue en détail dans le module réseau)
lsof -ti :3000

# Étape 2 : en avoir plus d'informations
PID=$(lsof -ti :3000)
ps -p $PID -o pid,ppid,user,stat,comm,args

# Étape 3 : vérifier si c'est bien notre application
ps -p $PID -o pid,comm,args
# Résultat : 2345 node  node server.js

# Étape 4 : mémoriser pour terminer plus tard
echo "Processus à terminer : $PID"
```

#### Exercice 1

En utilisant uniquement `ps` et ses options, répondez aux questions
suivantes sur votre système :

1. Combien de processus `bash` tournent en ce moment ?
2. Quel est le processus qui consomme le plus de mémoire RSS ?
3. Y a-t-il des processus dans l'état "D" (disk sleep) ?
4. Affichez uniquement le PID et le nom de tous les processus dont
   le parent est PID 1.

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Nombre de processus bash
ps aux | grep -c '[b]ash'
# Le pattern [b]ash évite que grep se compte lui-même

# Méthode plus propre :
pgrep -c bash

# 2. Processus consommant le plus de mémoire RSS
ps aux --sort=-rss | head -2 | tail -1
# (head -2 pour sauter l'en-tête, tail -1 pour le premier résultat)

# Format plus lisible :
ps -eo pid,comm,rss --sort=-rss | head -6

# 3. Processus en disk sleep (état D)
ps aux | awk '$8 ~ /D/ {print $0}'
# (La colonne 8 est STAT dans ps aux)

# 4. Enfants directs de PID 1
ps --ppid 1 -o pid,comm
```

**Astuce** : le pattern `[b]ash` dans grep est une technique classique
pour éviter que grep ne se retrouve dans ses propres résultats.
`grep bash` trouverait aussi le processus `grep bash`, alors que
`grep '[b]ash'` ne peut pas se trouver lui-même (le pattern entre
crochets ne correspond pas à la chaîne `[b]ash`).

---

### La commande `top` : le monitoring en temps réel

Comment surveiller l'évolution des ressources système dans le temps,
sans avoir à relancer `ps` en boucle ?

`top` affiche un tableau mis à jour toutes les 3 secondes (par défaut)
montrant les processus classés par consommation CPU décroissante.
C'est l'outil de diagnostic immédiat, disponible partout, sans
installation.

```bash
# Lancer top
top

# Lancer top avec un intervalle de rafraîchissement de 1 seconde
top -d 1

# Lancer top pour un utilisateur spécifique
top -u deploy

# Lancer top et quitter après 3 rafraîchissements (pour scripts)
top -b -n 3 | head -30
```

#### Lire l'en-tête de top

L'en-tête de `top` contient des informations système précieuses :

```
top - 14:32:15 up 3 days, 2:18,  2 users,  load average: 0.52, 0.48, 0.41
Tasks: 234 total,   1 running, 233 sleeping,   0 stopped,   0 zombie
%Cpu(s):  2.3 us,  0.8 sy,  0.0 ni, 96.5 id,  0.3 wa,  0.0 hi,  0.1 si
MiB Mem :  7856.4 total,   1234.2 free,   3421.8 used,   3200.4 buff/cache
MiB Swap:  2048.0 total,   2048.0 free,      0.0 used.   4200.6 avail Mem
```

- **load average** : charge moyenne sur 1, 5 et 15 minutes. Une valeur
  inférieure au nombre de cœurs CPU = pas de saturation
- **Tasks** : nombre total de processus par état
- **%Cpu(s)** :
  - `us` : processus utilisateur
  - `sy` : processus système (noyau)
  - `wa` : attente I/O disque (élevé = goulot d'étranglement disque)
  - `id` : idle (inactif) — devrait être élevé sur un système sain
- **MiB Mem / Swap** : utilisation mémoire. Si le swap est utilisé,
  votre système manque de RAM

#### Raccourcis clavier dans top

Pendant que `top` tourne, ces touches modifient son comportement :

| Touche | Action |
|--------|--------|
| `q` | Quitter |
| `h` | Afficher l'aide |
| `M` | Trier par utilisation mémoire |
| `P` | Trier par utilisation CPU (défaut) |
| `T` | Trier par temps CPU total |
| `k` | Tuer un processus (demande le PID) |
| `r` | Changer la priorité (renice) |
| `1` | Afficher chaque cœur CPU séparément |
| `u` | Filtrer par utilisateur |
| `f` | Gérer les colonnes affichées |
| `Espace` | Rafraîchir immédiatement |

#### Exercice 2

Lancez `top` et répondez aux questions suivantes sans quitter
l'interface :

1. Quelle est la charge moyenne sur les 5 dernières minutes ?
2. Quelle quantité de mémoire est disponible pour de nouveaux
   processus ?
3. Affichez les processus triés par consommation mémoire. Quel est
   le premier ?
4. Trouvez un moyen d'afficher les cœurs CPU individuellement.
   Combien en avez-vous ?

##### Correction exercice 2 {collapsible="true"}

```
1. Load average 5 min : ligne "top - HH:MM:SS up ... load average: X, [Y], Z"
   → C'est la deuxième valeur

2. Mémoire disponible : ligne "MiB Mem" → colonne "avail Mem"
   (différent de "free" : inclut la mémoire buffer/cache récupérable)

3. Trier par mémoire : appuyer sur M (majuscule)
   Le premier processus affiché est le plus gourmand en RAM

4. Afficher les cœurs individuels : appuyer sur 1
   Chaque ligne Cpu0, Cpu1... correspond à un cœur logique
```

**À noter** : "avail Mem" est plus pertinent que "free" pour savoir
si votre système peut lancer de nouveaux processus. Linux utilise
la mémoire "free" pour le cache disque (buff/cache), ce qui
améliore les performances. Cette mémoire est immédiatement
récupérable si un nouveau processus en a besoin.

---

### La commande `htop` : le monitoring interactif

`top` fait le travail, mais son interface est austère et ses raccourcis
peu intuitifs. `htop` est une alternative moderne, colorée et
entièrement interactive à la souris, disponible à l'installation sur
toutes les distributions.

```bash
# Installer htop si absent
sudo apt install htop

# Lancer htop
htop

# Lancer htop pour un utilisateur spécifique
htop -u deploy

# Lancer htop avec mise à jour toutes les secondes
htop -d 10  # -d exprimé en dixièmes de seconde
```

```mermaid
graph LR
    A["ps aux"] -->|"instantané, scriptable"| B["Analyse / scripts"]
    C["top"] -->|"temps réel, minimal"| D["Diagnostic rapide"]
    E["htop"] -->|"interactif, riche"| F["Exploration, action"]
```

#### Fonctionnalités clés de htop

- **Barres CPU et mémoire** colorées en haut (vert = user,
  bleu = kernel, orange = iowait)
- **Arborescence des processus** activable avec F5 (vue parent-enfant
  visuelle)
- **Recherche** avec F3 ou `/` : surligne les processus correspondants
- **Filtrage** avec F4 : n'affiche que les processus correspondants
- **Actions** directement sur les processus sélectionnés :
  - F9 : envoyer un signal (Kill menu)
  - F7 / F8 : modifier la priorité (nice)
- **Navigation** à la souris ou au clavier
- **Colonnes personnalisables** avec F2 → Columns

#### Raccourcis essentiels de htop

| Touche | Action |
|--------|--------|
| `F1` / `h` | Aide |
| `F2` | Configuration |
| `F3` / `/` | Rechercher un processus |
| `F4` | Filtrer (afficher seulement les matches) |
| `F5` | Basculer vue arbre / liste |
| `F6` | Choisir la colonne de tri |
| `F9` / `k` | Envoyer un signal au processus sélectionné |
| `F10` / `q` | Quitter |
| `Espace` | Marquer un processus |
| `U` | Démarquer tous |
| `t` | Basculer vue arborescence |
| `H` | Afficher/masquer les threads |

#### La commande `pgrep` : chercher un processus par nom

Quand vous avez juste besoin du PID d'un processus par son nom,
sans analyser la sortie complète de `ps` :

```bash
# Trouver le PID d'un processus par son nom
pgrep node

# Avec le nom du processus (-l)
pgrep -l node

# Tous les processus d'un utilisateur
pgrep -u deploy

# Processus dont le nom correspond exactement
pgrep -x bash

# Compter les processus correspondants
pgrep -c node
```

## Exercice final

Une alerte vous est remontée : votre serveur de staging est lent.
Vous vous connectez en SSH et devez établir un diagnostic complet
en moins de 5 minutes.

En utilisant `ps`, `top` (ou `htop`) et `pgrep`, produisez un
rapport de diagnostic qui répond à :

1. Quelle est la charge CPU moyenne sur les 15 dernières minutes ?
   Le système est-il saturé (comparer au nombre de cœurs) ?
2. Quels sont les 5 processus qui consomment le plus de CPU ?
   Et les 5 qui consomment le plus de mémoire ?
3. Y a-t-il des processus dans un état anormal (D ou Z) ?
4. Votre application (imaginons qu'elle s'appelle `myapp`) tourne-t-elle ?
   Depuis quand ?
5. Quelle est la mémoire totale disponible pour de nouveaux processus ?

Écrivez un mini-script `diagnostic.sh` qui produit ce rapport.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# diagnostic.sh - Rapport de diagnostic serveur

set -euo pipefail

echo "======================================"
echo "  RAPPORT DE DIAGNOSTIC SERVEUR"
echo "  $(date)"
echo "======================================"
echo

# 1. Charge CPU
echo "--- CHARGE SYSTÈME ---"
uptime
LOAD15=$(uptime | awk -F'load average:' '{print $2}' | \
    awk -F',' '{print $3}' | tr -d ' ')
CORES=$(nproc)
echo "Cœurs CPU : $CORES"
echo "Load 15min : $LOAD15"
echo

# 2. Top 5 processus CPU et mémoire
echo "--- TOP 5 PAR CPU ---"
ps aux --sort=-%cpu --no-headers | head -5 | \
    awk '{printf "PID %-6s CPU %-5s MEM %-5s %s\n", \
         $2, $3, $4, $11}'
echo

echo "--- TOP 5 PAR MÉMOIRE ---"
ps aux --sort=-%mem --no-headers | head -5 | \
    awk '{printf "PID %-6s CPU %-5s MEM %-5s %s\n", \
         $2, $3, $4, $11}'
echo

# 3. Processus anormaux
echo "--- ÉTATS ANORMAUX ---"
ZOMBIES=$(ps -eo stat= | grep -c 'Z' || true)
DISKWAIT=$(ps -eo stat= | grep -c 'D' || true)
echo "Zombies    : $ZOMBIES"
echo "Disk sleep : $DISKWAIT"
if [ "$ZOMBIES" -gt 0 ]; then
    echo "Détail zombies :"
    ps -eo pid,ppid,stat,comm | awk '$3 ~ /Z/'
fi
echo

# 4. Application myapp
echo "--- APPLICATION myapp ---"
if pgrep -x myapp > /dev/null 2>&1; then
    MYAPP_PID=$(pgrep -x myapp)
    ps -p "$MYAPP_PID" -o pid,stat,start,time,comm
else
    echo "ATTENTION : myapp ne tourne pas !"
fi
echo

# 5. Mémoire disponible
echo "--- MÉMOIRE ---"
free -h
echo

echo "======================================"
echo "  FIN DU RAPPORT"
echo "======================================"
```

```bash
# Rendre exécutable et lancer
chmod +x diagnostic.sh
./diagnostic.sh
```

**Interprétation de la charge** : si la valeur de load average sur
15 minutes dépasse le nombre de cœurs, votre système est saturé.
Par exemple, un load de 8.5 sur un serveur 4 cœurs signifie que
les processus attendent en moyenne 2 fois pour obtenir du CPU.

## Conclusion de la partie

Vous avez maintenant trois outils complémentaires pour observer les
processus Linux. `ps` est votre couteau suisse pour les scripts et les
requêtes précises : sa sortie structurée se prête à l'analyse par `awk`,
`grep` et `sort`. `top` vous donne une vue temps réel immédiate, sans
installation, présent sur tous les systèmes. `htop` offre une expérience
interactive plus riche pour l'exploration et l'action directe.

Ces outils ne servent pas uniquement à satisfaire votre curiosité :
ils sont votre premier réflexe face à un problème de performance.
Dans la partie suivante, vous allez apprendre à agir sur ces processus :
les lancer en arrière-plan, les suspendre, les reprendre, et les terminer
proprement.
