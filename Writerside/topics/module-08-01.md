# Partie 1 — Qu'est-ce qu'un processus ?

## Introduction

Avant de pouvoir gérer des processus, il faut comprendre ce qu'ils sont.
Cette partie pose les fondations conceptuelles qui rendront le reste du
module limpide. Pas de mémorisation brute : vous allez construire un
modèle mental solide de la façon dont Linux exécute vos programmes.

Pensez à vos onglets de navigateur : chaque onglet est relativement
indépendant, il a son propre état, et si l'un plante, les autres
continuent de fonctionner. Les processus Linux suivent une logique
similaire : chaque programme en cours d'exécution est isolé, identifié,
et gérable indépendamment des autres.

---

### Définition et identité d'un processus

Qu'est-ce qui se passe réellement quand vous tapez une commande dans
votre terminal ?

Quand vous exécutez `node server.js`, le système ne lit pas simplement
le fichier et enchaîne les instructions. Il crée une instance d'exécution
isolée appelée **processus**. Ce processus est une entité vivante avec :

- Un espace mémoire propre (pile, tas, segments de code et de données)
- Des ressources allouées (descripteurs de fichiers, connexions réseau)
- Un état qui évolue dans le temps (en cours d'exécution, endormi,
  suspendu, terminé)

Chaque processus reçoit un **PID** (Process IDentifier), un entier
positif unique attribué par le noyau. Ce PID est votre poignée pour
interagir avec le processus : l'observer, lui envoyer des signaux, le
terminer.

```mermaid
graph TD
    A["Noyau Linux (Kernel)"] --> B["PID 1 : systemd"]
    B --> C["PID 512 : sshd"]
    B --> D["PID 1024 : bash"]
    D --> E["PID 2048 : node server.js"]
    D --> F["PID 2049 : vim fichier.js"]
    C --> G["PID 1100 : bash (session SSH)"]
    G --> H["PID 1200 : java -jar app.jar"]
```

#### Le PID 1 : le premier de tous

Au démarrage du système, le noyau crée un seul et unique processus :
le processus d'initialisation, **PID 1**. Sur les distributions modernes
(Ubuntu, Debian, Fedora), ce processus est `systemd`. Il est l'ancêtre
de tous les autres processus du système.

```bash
# Vérifier quel est le processus PID 1
ps -p 1 -o pid,comm,args

# Résultat typique :
#   PID COMMAND         COMMAND
#     1 systemd         /sbin/init
```

#### Exercice 1

Ouvrez un terminal et affichez le PID de votre shell courant, puis
le PID du processus qui l'a lancé. Expliquez la relation entre
ces deux processus. Comparez ensuite avec le PID de la commande que
vous venez de taper.

##### Correction exercice 1 {collapsible="true"}

Pour afficher le PID du shell courant, on utilise la variable
spéciale `$$`. Pour le processus parent, on utilise `$PPID` :

```bash
# PID du shell courant
echo "Mon PID : $$"

# PID du processus parent (PPID)
echo "Mon parent : $PPID"

# Vérifier ce qu'est le processus parent
ps -p $PPID -o pid,comm
```

Le shell (bash) a été lancé par un autre processus — typiquement
votre émulateur de terminal (gnome-terminal, konsole, etc.) ou
un démon SSH si vous êtes connecté à distance. C'est la relation
parent-enfant : le terminal est le parent, bash est l'enfant.

Quand vous tapez `echo $$`, bash lance un sous-processus pour
exécuter `echo`, qui hérite du PID de bash comme PPID. Vous pouvez
vérifier avec `echo $PPID` dans un sous-shell :

```bash
# Le PPID du sous-shell est le PID de bash
bash -c 'echo "Sous-shell PID: $$, Parent PID: $PPID"'
```

---

### Relation parent-enfant et héritage

Pourquoi ce modèle parent-enfant existe-t-il ? Et qu'est-ce que cela
change concrètement pour vous ?

Sous Linux, tout processus est créé par un autre processus via
l'appel système `fork()`. Le processus créateur devient le **parent**,
le nouveau processus est l'**enfant**. L'enfant hérite de nombreuses
caractéristiques du parent : variables d'environnement, descripteurs
de fichiers ouverts, répertoire courant.

Cette hiérarchie a des conséquences très pratiques :

**Héritage des variables d'environnement** : si vous définissez
`DATABASE_URL` dans votre terminal avant de lancer votre application,
ce processus enfant verra cette variable.

```bash
# Définir une variable dans le shell parent
export DATABASE_URL="postgresql://localhost:5432/mydb"

# Le processus enfant hérite de cette variable
node -e "console.log(process.env.DATABASE_URL)"
# Affiche : postgresql://localhost:5432/mydb
```

**Propagation à la fermeture** : quand vous fermez un terminal, les
processus enfants reçoivent un signal (SIGHUP) pour se terminer.
C'est pourquoi un serveur lancé dans un terminal s'arrête quand
vous fermez ce terminal — sauf précaution particulière.

```mermaid
graph TD
    A["Terminal (parent)"] -->|"fork()"| B["bash"]
    B -->|"fork() + exec()"| C["node server.js"]
    B -->|"fork() + exec()"| D["npm install"]
    C -->|"fork()"| E["Worker thread"]

    style A fill:#e8f4f8
    style B fill:#d4edda
    style C fill:#fff3cd
    style D fill:#fff3cd
    style E fill:#f8d7da
```

**Code de retour** : quand un processus enfant se termine, il renvoie
un code à son parent (0 = succès, autre valeur = erreur). C'est le
mécanisme sur lequel reposent `&&` et `||` dans vos scripts.

```bash
# Le code de retour du dernier processus
npm install && npm run build
# npm run build ne s'exécute que si npm install retourne 0
```

#### Exemple pratique {id="exemple-pratique-1"}

Voici comment observer la relation parent-enfant en temps réel :

```bash
# Afficher l'arborescence des processus avec pstree
pstree -p $$

# Ou avec ps, filtré sur votre session
ps --forest -o pid,ppid,comm -p $$ --ppid $$
```

Si `pstree` n'est pas installé :

```bash
sudo apt install psmisc
```

Résultat typique dans un terminal graphique :

```
bash(2345)---pstree(2890)
```

Et dans une session SSH avec un serveur Node lancé :

```
bash(1100)---node(1245)---node(1246)
                       `--node(1247)
```

#### Exercice 2

Lancez un serveur Node.js minimal en arrière-plan (ou tout autre
processus de votre choix), puis retrouvez son PID, son PPID, et
affichez l'arborescence depuis `systemd`. Identifiez toute la chaîne
parent-enfant jusqu'à votre processus.

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Créer un serveur HTTP minimal
cat > /tmp/server.js << 'EOF'
const http = require('http');
http.createServer((req, res) => {
    res.end('OK');
}).listen(9999, () => {
    console.log('Serveur PID:', process.pid);
});
EOF

# 2. Lancer en arrière-plan
node /tmp/server.js &
# Le shell affiche le PID : [1] 3456

# 3. Retrouver le PID
NODE_PID=$!
echo "PID du serveur : $NODE_PID"

# 4. Afficher le PPID
ps -p $NODE_PID -o pid,ppid,comm

# 5. Remonter la chaîne parent-enfant
# D'abord le PPID de node (= bash)
BASH_PID=$PPID
ps -p $BASH_PID -o pid,ppid,comm

# 6. Arborescence complète avec ps --forest
ps --forest -eo pid,ppid,comm | grep -A 5 "$$"

# 7. Nettoyer
kill $NODE_PID
```

La chaîne ressemble à :
`systemd (1)` → `gnome-terminal (800)` → `bash (1050)` → `node (3456)`

---

### Cycle de vie d'un processus

Un processus ne naît pas simplement et ne meurt pas brusquement. Il
passe par plusieurs états bien définis au cours de son existence.

Comprendre ces états vous aidera à interpréter ce que vous voyez dans
`top` ou `htop`, et à comprendre pourquoi un processus peut parfois
sembler "bloqué" sans consommer de CPU.

```mermaid
stateDiagram-v2
    [*] --> Créé : fork() / exec()
    Créé --> Prêt : allocation mémoire OK
    Prêt --> Exécution : ordonnanceur CPU
    Exécution --> Prêt : préemption / quantum épuisé
    Exécution --> Endormi : attente I/O, signal, ressource
    Endormi --> Prêt : événement reçu
    Exécution --> Zombie : exit()
    Zombie --> [*] : wait() du parent
    Exécution --> Stoppé : SIGSTOP / Ctrl+Z
    Stoppé --> Prêt : SIGCONT
```

Les états que vous rencontrerez dans `ps` :

- **R** (Running) : en cours d'exécution ou prêt à s'exécuter
- **S** (Sleeping) : endormi, attend un événement (interruptible)
- **D** (Disk sleep) : attend une opération I/O disque
  (non interruptible — ne peut pas être tué proprement)
- **T** (sTopped) : stoppé par un signal (Ctrl+Z)
- **Z** (Zombie) : terminé mais non "collecté" par son parent

**Le processus zombie** mérite une attention particulière. Quand un
processus se termine, il ne disparaît pas immédiatement : il passe en
état zombie et attend que son parent récupère son code de retour
(`wait()`). Si le parent ne le fait pas (bug ou parent mort), le
zombie reste dans la table des processus. Il ne consomme pas de CPU
ni de mémoire, mais occupe un slot dans la table. Des dizaines de
zombies peuvent signaler un bug dans votre application.

```bash
# Voir les processus zombies sur le système
ps aux | grep 'Z'

# Ou plus précisément
ps -eo pid,stat,comm | grep '^[0-9]* Z'
```

## Exercice final

Vous venez de rejoindre une équipe et on vous confie l'accès à un
serveur de staging. La première chose que vous faites est d'explorer
les processus en cours pour comprendre ce qui tourne sur la machine.

En utilisant uniquement les commandes vues dans cette partie, répondez
aux questions suivantes sans utiliser `top` ni `htop` (vous les
découvrirez dans la partie suivante) :

1. Quel est le PID de votre shell courant et celui de son parent ?
2. Combien de processus sont actuellement en cours d'exécution sur
   votre machine (tous états confondus) ?
3. Y a-t-il des processus zombies ? Si oui, lesquels ?
4. Quel est le processus dont le PID est le plus élevé en ce moment ?
5. Affichez l'arborescence complète depuis PID 1 sous forme textuelle.

### Correction exercice final {collapsible="true"}

```bash
# 1. PID du shell et de son parent
echo "Shell PID   : $$"
echo "Parent PID  : $PPID"
ps -p $PPID -o pid,comm

# 2. Nombre total de processus
ps aux | wc -l
# (soustraire 1 pour la ligne d'en-tête)

# Version précise :
ps aux --no-headers | wc -l

# 3. Processus zombies
ps -eo pid,stat,comm | awk '$2 ~ /Z/ {print}'

# 4. PID le plus élevé
# ps trie par ordre de création par défaut,
# le dernier = PID le plus récent/élevé
ps -eo pid --no-headers | sort -n | tail -1

# 5. Arborescence depuis PID 1
pstree -p 1
# ou avec ps :
ps --forest -eo pid,ppid,stat,comm
```

**Point d'attention sur la question 2** : le nombre affiché par
`ps aux | wc -l` inclut la ligne d'en-tête. Sur un système Ubuntu
fraîchement installé, vous pouvez avoir entre 150 et 300 processus.
Sur un serveur de production chargé, plusieurs centaines.

## Conclusion de la partie

Dans cette partie, vous avez construit le modèle mental fondamental
pour comprendre les processus Linux. Chaque programme en cours
d'exécution est un processus identifié par un PID unique, créé par
un processus parent et organisé en arborescence depuis le PID 1
(systemd). Les processus passent par des états précis — prêt,
en cours, endormi, stoppé, zombie — qui reflètent leur relation avec
le CPU, la mémoire et les événements du système.

Ces concepts ne sont pas abstraits : le modèle parent-enfant explique
pourquoi vos variables d'environnement sont visibles par vos
applications, pourquoi un terminal qui se ferme tue ses processus
enfants, et pourquoi `&&` fonctionne dans vos scripts de déploiement.
Dans la partie suivante, vous allez mettre ces connaissances en
pratique avec les outils qui vous permettent d'observer tout cela en
temps réel.
