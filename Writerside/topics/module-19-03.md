# Surveillance et monitoring

## Introduction

Un médecin urgentiste, avant de diagnostiquer et d'agir, commence toujours
par prendre les constantes du patient : tension, pouls, température,
saturation. Il ne pose pas de question aléatoire sur le passé médical avant
d'avoir ces données en main.

Quand un serveur pose problème — application lente, service qui refuse de
démarrer, disque plein — la démarche est identique. Avant de tenter quoi
que ce soit, vous devez lire les constantes de votre système : charge CPU,
mémoire disponible, espace disque, processus en cours. Sans ces
informations, vous travaillez à l'aveugle.

Cette partie vous présente les outils de surveillance du terminal. Certains
donnent une photo instantanée du système. D'autres permettent de surveiller
en continu. D'autres encore mesurent les performances d'une commande
spécifique. Ensemble, ils constituent votre tableau de bord d'urgentiste.

### Surveiller en temps réel avec watch

Avez-vous déjà eu besoin de surveiller l'évolution d'une situation au fil
du temps ? Par exemple, observer la progression d'un déploiement Docker,
surveiller l'espace disque pendant une copie volumineuse, ou vérifier si un
service vient bien de démarrer ?

`watch` exécute une commande à intervalles réguliers et affiche sa sortie
en rafraîchissant l'écran. C'est une façon simple de transformer n'importe
quelle commande en outil de monitoring temps réel.

#### Syntaxe et options essentielles

```bash
# Syntaxe de base : exécuter toutes les 2 secondes (défaut)
watch commande

# Changer l'intervalle (en secondes)
watch -n 5 commande       # toutes les 5 secondes
watch -n 0.5 commande     # toutes les 0.5 secondes

# Mettre en surbrillance les changements
watch -d commande

# Quitter dès que la commande retourne un code non-nul
watch -e commande
```

#### Exemples concrets

```bash
# Surveiller les conteneurs Docker
watch -n 2 docker ps

# Surveiller l'espace disque pendant une copie
watch -n 1 df -h

# Surveiller les connexions réseau actives
watch -n 2 ss -tnp

# Surveiller les processus liés à node
watch -n 1 "ps aux | grep node | grep -v grep"

# Surveiller un fichier de log (alternative à tail -f)
watch -n 1 "tail -n 20 /var/log/nginx/error.log"

# Vérifier qu'un service est démarré
watch -n 2 "systemctl is-active nginx && echo OK"
```

L'option `-d` (differences) est particulièrement utile : les valeurs qui
ont changé depuis le dernier rafraîchissement apparaissent en surbrillance,
vous permettant de repérer immédiatement les évolutions.

#### Exemple pratique {id="exemple-pratique-5"}

Surveiller l'avancement d'un déploiement Docker Compose :

```bash
# Terminal 1 : lancer le déploiement
docker compose up -d

# Terminal 2 (ou panneau tmux) : surveiller les conteneurs
watch -n 1 -d "docker ps --format \
    'table {{.Names}}\t{{.Status}}\t{{.Ports}}'"
```

La sortie se rafraîchit chaque seconde et met en surbrillance les
changements d'état (starting → running, etc.).

#### Exercice 5

Utilisez `watch` pour observer l'évolution de votre système :

1. Lancez `watch -n 2 -d free -h` et observez la mémoire disponible
2. Dans un autre terminal, lancez une commande gourmande comme
   `find / -name "*.log" 2>/dev/null` et observez les changements
3. Interrompez `watch` avec `Ctrl+C`

##### Correction exercice 5 {collapsible="true"}

```bash
# Terminal 1 : surveillance mémoire
watch -n 2 -d free -h

# Terminal 2 : commande gourmande
find / -name "*.log" 2>/dev/null

# Pour quitter watch
# Ctrl+C
```

**Observations attendues** :
- La mémoire "used" augmente légèrement pendant la commande `find`
- L'option `-d` met en surbrillance les valeurs modifiées
- `free -h` affiche les valeurs en Mo/Go pour une lecture facile
- `2>/dev/null` dans la commande `find` supprime les erreurs
  "Permission denied" qui polluent la sortie

---

### Mesurer les performances avec time

Vous optimisez un script qui tourne chaque nuit. Comment savoir si vos
modifications l'ont vraiment accéléré ? La commande `time` mesure le temps
d'exécution de n'importe quelle commande.

#### Comprendre la sortie de time

```bash
time find /usr -name "*.so" > /dev/null
```

```
real    0m1.842s
user    0m0.234s
sys     0m1.347s
```

Trois valeurs sont affichées :

- **real** : le temps total écoulé "à la montre" (wall clock time). C'est
  la durée que vous avez réellement attendue.
- **user** : le temps CPU consommé en mode utilisateur (calculs de votre
  programme).
- **sys** : le temps CPU consommé par le noyau (appels système : I/O,
  réseau, etc.).

La somme `user + sys` représente le temps CPU total. Si cette somme est
inférieure à `real`, le programme a passé du temps à attendre (I/O, réseau,
processus externe).

#### Exemples d'analyse

```bash
# Comparer deux méthodes de recherche
time grep -r "TODO" /var/www/html 2>/dev/null
# real    0m3.241s

time rg "TODO" /var/www/html 2>/dev/null
# real    0m0.187s
# ripgrep est ~17x plus rapide dans cet exemple

# Mesurer le temps de build
time npm run build

# Mesurer le temps d'un script
time ./mon_script.sh
```

```bash
# Comprendre un goulot d'étranglement
time tar -czf backup.tar.gz /var/log/nginx/

# real    0m45.000s
# user    0m2.000s
# sys     0m3.000s
# => user+sys = 5s, real = 45s => goulot I/O (lecture/écriture disque)
```

Si `real >> user + sys`, le programme attend principalement des
entrées/sorties (disque ou réseau). Si `user + sys ≈ real`, le programme
est limité par le CPU.

#### Exercice 6

Comparez les performances de deux approches pour lister les fichiers
`.log` dans `/var/log` :

```bash
# Approche 1
time find /var/log -name "*.log" 2>/dev/null

# Approche 2
time ls /var/log/*.log 2>/dev/null
```

Analysez la différence : quelle approche est plus rapide et pourquoi ?

##### Correction exercice 6 {collapsible="true"}

```bash
# Approche 1 : find avec parcours récursif
time find /var/log -name "*.log" 2>/dev/null
# real    0m0.015s   (environ)

# Approche 2 : ls avec glob
time ls /var/log/*.log 2>/dev/null
# real    0m0.004s   (environ)
```

**Analyse** :
- `ls *.log` est généralement plus rapide car le shell développe le
  glob avant d'appeler `ls`, et ne parcourt que le répertoire courant
- `find` est plus puissant (récursif, critères multiples) mais plus
  lent sur les grandes arborescences
- Pour une simple liste de fichiers dans un répertoire : préférez le
  glob ou `ls`
- Pour une recherche récursive ou avec des critères : utilisez `find`

**Piège** : si aucun fichier ne correspond à `*.log`, le shell échoue
avec "No such file or directory". `find` retourne simplement rien.

---

### État du système : free, uptime et vmstat

#### Mémoire avec free

```bash
# Afficher la mémoire en format lisible
free -h
```

```
               total        used        free      shared  buff/cache   available
Mem:           7.7Gi       2.1Gi       3.2Gi       156Mi       2.4Gi       5.2Gi
Swap:          2.0Gi          0B       2.0Gi
```

Les colonnes importantes :

- **used** : mémoire actuellement utilisée par les programmes
- **available** : mémoire réellement disponible pour de nouvelles
  applications (inclut la mémoire libérable du cache)
- **buff/cache** : mémoire utilisée pour le cache disque (Linux la récupère
  si nécessaire)

```bash
# Rafraîchissement périodique (toutes les 2 secondes, 5 fois)
free -h -s 2 -c 5

# Afficher en mégaoctets
free -m

# Afficher en gigaoctets
free -g
```

**Piège courant** : ne pas s'alarmer si `free` est faible et `buff/cache`
est élevé. Linux utilise la mémoire libre comme cache disque (c'est prévu).
La colonne pertinente est `available`, pas `free`.

#### Charge système avec uptime

```bash
uptime
```

```
14:32:15 up 15 days, 3:42,  2 users,  load average: 0.52, 0.48, 0.61
```

La sortie indique :

- L'heure courante
- Le temps depuis le démarrage
- Le nombre d'utilisateurs connectés
- La **charge moyenne** sur 1, 5 et 15 minutes

La charge moyenne représente le nombre moyen de processus en attente
d'exécution CPU. Sur un serveur avec 4 cœurs :

- `load average: 1.50` → système peu chargé (37.5% d'utilisation)
- `load average: 4.00` → système pleinement chargé (100%)
- `load average: 8.00` → système surchargé (files d'attente)

```bash
# Connaître le nombre de cœurs pour interpréter la charge
nproc
# ou
grep -c "processor" /proc/cpuinfo
```

#### Statistiques système avec vmstat

`vmstat` offre une vue synthétique du CPU, de la mémoire, des I/O et des
échanges disque :

```bash
# Instantané
vmstat

# Mise à jour toutes les 2 secondes
vmstat 2

# Mise à jour toutes les 2 secondes, 10 fois
vmstat 2 10
```

```
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0 3276800 102400 2400000   0    0     0    12  245  512  8  2 89  1  0
```

Colonnes clés :

- `r` : processus en cours d'exécution (si > nproc : surcharge CPU)
- `b` : processus bloqués en attente I/O
- `si`/`so` : swap in/swap out (si > 0 : manque de RAM)
- `us`/`sy` : % CPU utilisateur et système
- `wa` : % CPU en attente d'I/O (si élevé : goulot disque ou réseau)
- `id` : % CPU inactif

```bash
# Surveiller les I/O disque spécifiquement
iostat -x 2
```

#### Exemple pratique {id="exemple-pratique-6"}

Diagnostic d'un serveur lent — démarche complète :

```bash
# 1. Charge globale
uptime
# load average: 7.80, 6.20, 4.10 => serveur sous charge

# 2. Combien de coeurs ?
nproc
# 4 => charge de 7.80 pour 4 coeurs = surchargé

# 3. Qui consomme le CPU ?
# Ouvrir htop et trier par CPU (touche P dans htop)
htop

# 4. Mémoire disponible ?
free -h
# available: 200Mi => très peu de mémoire

# 5. Est-ce que le swap est utilisé ?
vmstat 1 5
# si: 450, so: 220 => échange swap actif, mémoire insuffisante

# Diagnostic : surcharge mémoire et CPU, probablement une fuite
# mémoire ou un processus en boucle
```

---

## Exercice final

Vous recevez une alerte : un serveur web répond lentement. Vous devez
établir un diagnostic rapide.

**Contexte** : vous êtes connecté en SSH sur le serveur. Réalisez un
diagnostic complet en utilisant les outils de cette partie.

1. Affichez la charge du système et interprétez les valeurs (serveur
   4 cœurs)
2. Vérifiez la mémoire disponible et identifiez si le swap est actif
3. Lancez `vmstat 2 5` et analysez les colonnes `us`, `sy`, `wa`, `id`
4. Configurez un `watch` pour surveiller en continu les métriques clés
5. Mesurez avec `time` combien de temps prend la résolution DNS de
   `google.com` (commande : `dig google.com`)
6. Rédigez un "rapport de diagnostic" synthétique en 5-10 lignes
   expliquant ce que vous avez observé et ce que vous recommandez

### Correction exercice final {collapsible="true"}

```bash
# Étape 1 : charge système
uptime
# Interprétation : load average / nproc
# Ex: load=6.5 / nproc=4 => serveur à 162%, surchargé
nproc

# Étape 2 : mémoire et swap
free -h
# Si "available" < 200Mi => alerte mémoire
# Si "Swap used" > 0 => swap actif => problème RAM

# Étape 3 : vmstat
vmstat 2 5
# us > 70 => CPU utilisateur surchargé (code applicatif)
# sy > 30 => CPU noyau surchargé (I/O, réseau)
# wa > 20 => attente I/O => goulot disque
# si/so > 0 => swap actif => manque de RAM

# Étape 4 : surveillance continue avec watch
watch -n 2 -d "free -h && echo '---' && uptime"

# Étape 5 : mesure DNS
time dig google.com > /dev/null
# Si real > 1s => problème DNS ou réseau

# Étape 6 : rapport de diagnostic (exemple)
# === Rapport de diagnostic ===
# Charge : 6.5 pour 4 cœurs (162% => surchargé)
# Mémoire : 180Mi disponibles, swap actif (si=450/so=220)
# vmstat : wa=35% => goulot I/O disque probable
# DNS : 0.8s => normal
# Recommandation :
#   - Identifier le processus consommateur avec htop
#   - Vérifier les logs d'application pour erreurs/boucles
#   - Envisager l'ajout de RAM ou réduction du cache applicatif
```

## Conclusion de la partie

Les outils de monitoring forment votre kit de diagnostic. `watch` est
votre observation continue, `time` est votre chronomètre, et `free`,
`uptime`, `vmstat` sont vos instruments de mesure des constantes vitales
du système.

Ces outils sont légers, disponibles sur tous les systèmes, et ne
nécessitent aucune installation. Avant d'installer un système de monitoring
complet (Prometheus, Grafana), la maîtrise de ces commandes basiques vous
permettra de résoudre rapidement la grande majorité des incidents.

Développez le réflexe de commencer tout diagnostic par `uptime`, `free -h`
et `vmstat`. Ces trois commandes vous donnent 80% des informations
nécessaires pour orienter la suite de votre investigation.
