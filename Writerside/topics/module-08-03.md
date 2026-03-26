# Partie 3 — Gérer les processus

## Introduction

Observer les processus, c'est bien. Les contrôler, c'est mieux. Dans
cette partie, vous allez apprendre à orchestrer vos processus comme
un chef d'orchestre : lancer une tâche longue en arrière-plan pendant
que vous continuez à travailler, suspendre et reprendre un processus,
détacher un processus de votre terminal pour qu'il survive à la
fermeture de la session.

Pensez à un musicien qui doit simultanément diriger son groupe (premier
plan) et enregistrer une piste d'accompagnement (arrière-plan). Les deux
tâches coexistent, et le musicien peut passer d'une à l'autre selon
ses besoins. Linux offre exactement ce mécanisme pour vos processus.

---

### Premier plan et arrière-plan

Pourquoi voulez-vous lancer un processus en arrière-plan ? Parce que
certaines tâches sont longues — un `npm install`, une migration de base
de données, un build Docker — et vous ne voulez pas bloquer votre
terminal pendant toute leur durée.

Par défaut, quand vous lancez une commande, elle s'exécute en
**premier plan** (foreground) : votre shell est bloqué jusqu'à ce
qu'elle se termine. Vous ne pouvez rien taper pendant ce temps.

```bash
# Commande en premier plan (bloque le terminal)
npm install

# Pendant ce temps... vous attendez.
```

Pour lancer une commande en **arrière-plan** (background), ajoutez
`&` à la fin :

```bash
# Commande en arrière-plan (ne bloque pas le terminal)
npm install &
# Le shell affiche : [1] 3456
# [1] = numéro de job, 3456 = PID

# Vous pouvez continuer à taper d'autres commandes
echo "Je travaille pendant que npm installe"
```

Le shell affiche deux informations importantes :
- `[1]` : le **numéro de job** — identifiant local au shell
- `3456` : le **PID** — identifiant global dans le système

```bash
# Lancer plusieurs processus en arrière-plan
npm install &
gradle build &
docker pull nginx &

# Les trois s'exécutent en parallèle
```

#### Capturer le PID d'un processus lancé en arrière-plan

La variable `$!` contient toujours le PID du dernier processus
lancé en arrière-plan. C'est indispensable dans les scripts :

```bash
# Lancer et mémoriser le PID
npm run dev &
DEV_PID=$!
echo "Serveur de dev lancé avec PID : $DEV_PID"

# Vérifier qu'il tourne encore
sleep 2
if kill -0 $DEV_PID 2>/dev/null; then
    echo "Serveur toujours actif"
else
    echo "Le serveur s'est arrêté !"
fi
```

#### Exemple pratique {id="exemple-pratique-3"}

Voici un workflow typique de développement avec processus en
arrière-plan :

```bash
# 1. Lancer la base de données en arrière-plan
docker run -d -p 5432:5432 --name pg postgres:15
# (-d = detached mode, pas besoin de & pour Docker)

# 2. Attendre qu'elle soit prête, puis lancer le backend
sleep 3 && npm run dev &
BACKEND_PID=$!
echo "Backend PID : $BACKEND_PID"

# 3. Dans le même terminal, lancer le frontend
npm run dev:client &
FRONTEND_PID=$!
echo "Frontend PID : $FRONTEND_PID"

# 4. Ouvrir les logs
# (on les verra dans la section redirections)
```

#### Exercice 1

Lancez trois commandes en arrière-plan (par exemple `sleep 30`,
`sleep 60`, `sleep 90`). Mémorisez leur PID avec `$!` dans des
variables nommées. Vérifiez qu'ils tournent avec `ps`. Identifiez
lequel a le PID le plus élevé.

##### Correction exercice 1 {collapsible="true"}

```bash
# Lancer trois processus en arrière-plan
sleep 30 &
PID1=$!

sleep 60 &
PID2=$!

sleep 90 &
PID3=$!

echo "PID sleep 30 : $PID1"
echo "PID sleep 60 : $PID2"
echo "PID sleep 90 : $PID3"

# Vérifier avec ps
ps -p $PID1,$PID2,$PID3 -o pid,stat,comm,args

# Le PID le plus élevé (généralement le dernier lancé)
echo "PID le plus élevé : $(echo "$PID1 $PID2 $PID3" | \
    tr ' ' '\n' | sort -n | tail -1)"

# Nettoyer
kill $PID1 $PID2 $PID3
```

---

### La commande `jobs` : gérer les tâches du shell

Linux distingue les **PIDs** (identifiants globaux, visibles par
tous) et les **jobs** (identifiants locaux au shell courant).
La commande `jobs` vous montre les tâches gérées par votre shell
en cours.

```bash
# Afficher les jobs du shell courant
jobs

# Résultat typique :
# [1]   Running    sleep 100 &
# [2]-  Running    npm install &
# [3]+  Stopped    vim fichier.js
```

La colonne de statut indique :
- `Running` : s'exécute en arrière-plan
- `Stopped` : suspendu (via Ctrl+Z)
- `Done` : terminé avec succès
- `Terminated` : terminé suite à un signal

Le `+` indique le job "courant" (le dernier manipulé), le `-` indique
le précédent. Ces marqueurs servent pour `fg` et `bg` sans argument.

```bash
# Afficher avec les PIDs
jobs -l

# Résultat :
# [1]  2345 Running    sleep 100 &
# [2]- 2346 Running    npm install &
# [3]+ 2347 Stopped    vim fichier.js
```

---

### Suspendre, reprendre et basculer entre premier et arrière-plan

Voici les commandes pour déplacer les processus entre les plans :

```bash
# Suspendre le processus en premier plan
Ctrl+Z
# Résultat : [1]+  Stopped    commande

# Reprendre le dernier job suspendu en arrière-plan
bg

# Reprendre un job spécifique en arrière-plan (par numéro de job)
bg %2

# Ramener le dernier job en premier plan
fg

# Ramener un job spécifique en premier plan
fg %1

# Ramener un job en premier plan par PID
fg %2345

# Tuer un job par son numéro
kill %3
```

#### Workflow typique : vim → background → retour

```bash
# Vous éditez un fichier avec vim
vim server.js

# Vous devez tester rapidement quelque chose
# Ctrl+Z pour suspendre vim
^Z
# [1]+  Stopped    vim server.js

# Tester votre commande
node server.js

# Revenir à vim
fg
# Reprend là où vous en étiez
```

Ce workflow est très courant quand on travaille dans un terminal
unique sans multiplexeur. `Ctrl+Z` + `fg` remplace l'ouverture d'un
nouvel onglet.

```mermaid
graph LR
    A["Commande lancée"] -->|"&"| B["Arrière-plan\n(Running)"]
    A -->|"Ctrl+Z"| C["Suspendu\n(Stopped)"]
    B -->|"fg"| D["Premier plan\n(Foreground)"]
    C -->|"bg"| B
    C -->|"fg"| D
    D -->|"Ctrl+Z"| C
    D -->|"&& (dans script)"| B
```

#### Exercice 2

Reproduisez le scénario suivant :

1. Lancez `top` en premier plan
2. Suspendez-le avec Ctrl+Z
3. Lancez `sleep 200` en arrière-plan
4. Affichez la liste des jobs
5. Ramenez `top` en premier plan
6. Quittez `top` avec `q`
7. Terminez le `sleep` sans l'amener en premier plan

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Lancer top en premier plan
top
# → top s'affiche

# 2. Suspendre (Ctrl+Z dans le terminal)
# ^Z
# [1]+  Stopped    top

# 3. Lancer sleep en arrière-plan
sleep 200 &
# [2] 4567

# 4. Afficher les jobs
jobs
# [1]+  Stopped    top
# [2]-  Running    sleep 200 &

# 5. Ramener top en premier plan
fg %1
# top reprend l'affichage

# 6. Quitter top
# → appuyer q dans top

# 7. Terminer sleep sans le ramener en premier plan
kill %2
# [2]+  Terminated    sleep 200
```

---

### Détacher un processus du terminal avec `nohup`

`nohup` résout un problème crucial : par défaut, quand votre terminal
se ferme (ou que votre connexion SSH se coupe), tous les processus
enfants reçoivent un signal SIGHUP et se terminent. Pour un serveur
de développement ou un processus de déploiement, c'est catastrophique.

`nohup` ("no hangup") protège un processus contre ce signal :

```bash
# Lancer un processus qui survive à la fermeture du terminal
nohup node server.js &

# nohup redirige automatiquement stdout et stderr vers nohup.out
# si la sortie n'est pas déjà redirigée

# Mieux : rediriger soi-même les sorties
nohup node server.js > /var/log/myapp.log 2>&1 &
echo "Serveur lancé, PID : $!"
```

Pour retrouver un processus lancé avec nohup après reconnexion :

```bash
# Par son nom
pgrep -l node

# Ou avec ps
ps aux | grep node

# Pour le terminer proprement
pkill -f "node server.js"
```

#### `disown` : détacher un processus déjà lancé

Vous avez lancé un processus sans `nohup` et vous réalisez que vous
devez fermer le terminal ? `disown` détache a posteriori un job
de la liste des jobs du shell :

```bash
# Processus déjà lancé en arrière-plan
npm run build &

# Oups, je dois fermer le terminal
# Retirer le job de la liste du shell
disown %1

# Ou avec le PID directement
disown 5678

# Vérifier qu'il n'est plus dans jobs
jobs  # Ne l'affiche plus
# Le processus continuera même si le terminal se ferme
```

#### Exemple pratique {id="exemple-pratique-3b"}

Script de déploiement qui lance l'application en arrière-plan
et log correctement :

```bash
#!/bin/bash
# deploy.sh

APP_DIR="/opt/myapp"
LOG_DIR="/var/log/myapp"
LOG_FILE="$LOG_DIR/app-$(date +%Y%m%d-%H%M%S).log"

# S'assurer que le répertoire de logs existe
mkdir -p "$LOG_DIR"

# Arrêter l'ancienne instance si elle tourne
OLD_PID=$(pgrep -f "node server.js" || true)
if [ -n "$OLD_PID" ]; then
    echo "Arrêt de l'ancienne instance (PID: $OLD_PID)"
    kill "$OLD_PID"
    sleep 2
fi

# Lancer la nouvelle instance
cd "$APP_DIR"
nohup node server.js >> "$LOG_FILE" 2>&1 &
NEW_PID=$!

echo "Nouvelle instance lancée (PID: $NEW_PID)"
echo "Logs : $LOG_FILE"

# Vérifier qu'elle a bien démarré
sleep 3
if kill -0 "$NEW_PID" 2>/dev/null; then
    echo "Démarrage réussi"
else
    echo "ERREUR : le processus s'est arrêté"
    echo "Dernières lignes de log :"
    tail -20 "$LOG_FILE"
    exit 1
fi
```

## Exercice final

Vous devez mettre en place un environnement de développement complet
depuis votre terminal, en gérant plusieurs processus simultanément.

**Contexte** : une application full-stack avec un backend Node.js,
un watcher de compilation TypeScript, et une base de données PostgreSQL
en Docker.

Écrivez un script `start-dev.sh` qui :

1. Lance PostgreSQL via Docker en arrière-plan et attend qu'il soit
   prêt (utilisez `docker compose up -d` ou simulez avec `sleep`)
2. Lance le compilateur TypeScript en mode watch en arrière-plan,
   avec ses logs redirigés vers `logs/tsc.log`
3. Lance le serveur Node.js en arrière-plan, avec ses logs redirigés
   vers `logs/server.log`
4. Affiche un résumé avec les PIDs de chaque processus
5. Écrit les PIDs dans un fichier `.pids` pour pouvoir les arrêter
   facilement plus tard

Écrivez également un script `stop-dev.sh` qui lit le fichier `.pids`
et arrête tous les processus proprement.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# start-dev.sh

set -euo pipefail

LOG_DIR="./logs"
PID_FILE="./.pids"

mkdir -p "$LOG_DIR"

echo "Démarrage de l'environnement de développement..."

# 1. Base de données (Docker)
echo "[1/3] Démarrage de PostgreSQL..."
docker compose up -d db 2>/dev/null || \
    echo "  (Docker non disponible, simulation)"
# Attendre que Postgres accepte les connexions
sleep 2
echo "  PostgreSQL prêt"

# 2. Compilateur TypeScript en watch
echo "[2/3] Démarrage du watcher TypeScript..."
# Simulation : dans un vrai projet, ce serait :
# npx tsc --watch > "$LOG_DIR/tsc.log" 2>&1 &
sleep 3600 &   # Simulation
TSC_PID=$!
echo "  TypeScript watcher PID : $TSC_PID"

# 3. Serveur Node.js
echo "[3/3] Démarrage du serveur Node.js..."
# Dans un vrai projet :
# node dist/server.js > "$LOG_DIR/server.log" 2>&1 &
sleep 3600 &   # Simulation
SERVER_PID=$!
echo "  Serveur Node.js PID : $SERVER_PID"

# 4. Résumé
echo
echo "=============================="
echo "  Environnement démarré"
echo "=============================="
echo "TypeScript watcher : PID $TSC_PID"
echo "Serveur Node.js    : PID $SERVER_PID"
echo "Logs disponibles   : $LOG_DIR/"
echo

# 5. Sauvegarder les PIDs
cat > "$PID_FILE" << EOF
TSC_PID=$TSC_PID
SERVER_PID=$SERVER_PID
EOF

echo "PIDs sauvegardés dans $PID_FILE"
echo "Pour arrêter : ./stop-dev.sh"
```

```bash
#!/bin/bash
# stop-dev.sh

set -euo pipefail

PID_FILE="./.pids"

if [ ! -f "$PID_FILE" ]; then
    echo "Fichier $PID_FILE introuvable."
    echo "L'environnement est-il démarré ?"
    exit 1
fi

# Charger les PIDs
# shellcheck source=/dev/null
source "$PID_FILE"

echo "Arrêt de l'environnement de développement..."

# Arrêter chaque processus proprement
for VAR_NAME in TSC_PID SERVER_PID; do
    PID="${!VAR_NAME}"
    if kill -0 "$PID" 2>/dev/null; then
        echo "Arrêt $VAR_NAME (PID: $PID)..."
        kill "$PID"
    else
        echo "$VAR_NAME (PID: $PID) déjà arrêté"
    fi
done

# Arrêter Docker si utilisé
docker compose stop db 2>/dev/null || true

# Nettoyer
rm -f "$PID_FILE"
echo "Environnement arrêté."
```

```bash
# Rendre les scripts exécutables
chmod +x start-dev.sh stop-dev.sh

# Utilisation
./start-dev.sh
./stop-dev.sh
```

## Conclusion de la partie

Vous maîtrisez maintenant les mécanismes de contrôle des processus
en temps réel. L'opérateur `&`, `Ctrl+Z`, `fg`, `bg` et `jobs` vous
permettent d'orchestrer plusieurs tâches dans un terminal unique.
`nohup` et `disown` vous donnent le contrôle sur la durée de vie des
processus au-delà de votre session.

Ces compétences sont le socle de tout script de déploiement sérieux.
Dans la partie suivante, vous allez apprendre à communiquer avec les
processus via les signaux — le mécanisme qui vous permettra de les
terminer proprement, de recharger leur configuration sans redémarrage,
et de comprendre ce qui se passe quand vous appuyez sur Ctrl+C.
