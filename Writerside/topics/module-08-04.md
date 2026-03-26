# Partie 4 — Signaux et arrêt des processus

## Introduction

Jusqu'ici, vous avez appris à lancer et déplacer des processus. Mais
comment communique-t-on avec eux ? Comment leur demande-t-on de s'arrêter,
de se recharger, ou de changer de comportement ? Linux utilise un
mécanisme élégant appelé les **signaux** : de brèves notifications
envoyées à un processus pour lui indiquer qu'un événement s'est produit.

Imaginez les signaux comme des panneaux de signalisation routière. Le
panneau "STOP" demande de s'arrêter immédiatement. Le panneau "priorité
à droite" demande de céder le passage. Certains conducteurs peuvent
ignorer certains panneaux (les signaux bloquables), mais pas tous : le
panneau "sens interdit" ne se discute pas (SIGKILL).

---

### Les signaux Linux

Qu'est-ce qu'un signal exactement, et combien en existe-t-il ?

Un signal est un entier positif envoyé par le noyau ou par un processus
à un autre processus. Le processus récepteur peut :

- Exécuter un **handler par défaut** (l'action prévue par le système)
- Exécuter un **handler personnalisé** (défini dans le code)
- **Ignorer** le signal (sauf SIGKILL et SIGSTOP)

Il existe 64 signaux numérotés sous Linux. Voici ceux que vous
rencontrerez au quotidien :

```bash
# Lister tous les signaux disponibles
kill -l

# Résultat (extrait) :
#  1) SIGHUP       2) SIGINT       3) SIGQUIT
#  9) SIGKILL     15) SIGTERM     18) SIGCONT
# 19) SIGSTOP     20) SIGTSTP
```

| Signal | Numéro | Déclencheur | Action par défaut | Bloquable |
|--------|--------|-------------|-------------------|-----------|
| SIGHUP | 1 | Fermeture terminal | Terminer | Oui |
| SIGINT | 2 | Ctrl+C | Terminer | Oui |
| SIGQUIT | 3 | Ctrl+\ | Terminer + core dump | Oui |
| SIGKILL | 9 | `kill -9` | Terminer (forcé) | **Non** |
| SIGTERM | 15 | `kill` (défaut) | Terminer | Oui |
| SIGCONT | 18 | `bg` / `fg` | Reprendre | Oui |
| SIGSTOP | 19 | Noyau | Suspendre | **Non** |
| SIGTSTP | 20 | Ctrl+Z | Suspendre | Oui |

```mermaid
graph TD
    A["Vous envoyez un signal"] --> B{Signal}
    B -->|"SIGTERM (15)"| C["Processus peut\nnettoyer et quitter"]
    B -->|"SIGKILL (9)"| D["Noyau arrête\nimmédiatement\n(irréversible)"]
    B -->|"SIGHUP (1)"| E["Recharger config\nou quitter"]
    B -->|"SIGSTOP (19)"| F["Suspendre\n(ne peut pas ignorer)"]
    B -->|"SIGCONT (18)"| G["Reprendre"]

    style D fill:#f8d7da
    style C fill:#d4edda
    style E fill:#fff3cd
```

---

### La commande `kill`

Malgré son nom évocateur, `kill` n'est pas uniquement destiné à
"tuer" des processus. Son rôle précis est **d'envoyer un signal à
un processus**. Par défaut, il envoie SIGTERM (15) — un signal
qui demande poliment au processus de se terminer.

```bash
# Envoyer SIGTERM (arrêt propre, défaut)
kill 1234
kill -15 1234
kill -TERM 1234
kill -SIGTERM 1234   # toutes ces syntaxes sont équivalentes

# Envoyer SIGKILL (arrêt forcé, dernier recours)
kill -9 1234
kill -KILL 1234

# Envoyer SIGHUP (rechargement de configuration)
kill -1 1234
kill -HUP 1234

# Envoyer SIGSTOP (suspendre)
kill -19 1234
kill -STOP 1234

# Tuer plusieurs processus à la fois
kill 1234 5678 9012

# Vérifier si un processus existe (signal 0 = pas d'envoi)
kill -0 1234
echo $?   # 0 = processus existe, 1 = n'existe pas
```

#### La différence SIGTERM / SIGKILL : une analogie

**SIGTERM** est comme dire à quelqu'un : "Il est l'heure de partir,
tu peux prendre tes affaires." Le programme peut faire son ménage :
fermer ses connexions base de données, vider ses buffers, écrire ses
logs, libérer ses ressources proprement.

**SIGKILL** est comme couper l'électricité. Le programme n'a aucune
chance de réagir. Le noyau récupère immédiatement toutes les ressources.
Le risque : corruption de fichiers, transactions interrompues,
connexions non fermées.

**Règle d'or** : toujours commencer par SIGTERM, attendre quelques
secondes, puis passer à SIGKILL si nécessaire.

```bash
# Bonne pratique : arrêt propre avec timeout
PID=1234

# Demander l'arrêt propre
kill -TERM $PID

# Attendre jusqu'à 10 secondes
for i in $(seq 1 10); do
    if ! kill -0 $PID 2>/dev/null; then
        echo "Processus terminé proprement"
        break
    fi
    sleep 1
done

# Si toujours actif, forcer l'arrêt
if kill -0 $PID 2>/dev/null; then
    echo "Timeout : arrêt forcé"
    kill -9 $PID
fi
```

#### Exemple pratique {id="exemple-pratique-4"}

Scénario : un serveur Node.js qui gère une connexion PostgreSQL.
Avec SIGTERM, il peut fermer proprement la connexion avant de
quitter. Avec SIGKILL, la connexion resterait ouverte côté serveur
jusqu'au timeout.

```bash
# Trouver le PID du serveur Node sur le port 3000
NODE_PID=$(lsof -ti :3000)
echo "Serveur PID : $NODE_PID"

# Arrêt propre
echo "Envoi de SIGTERM..."
kill -TERM "$NODE_PID"

# Attendre la fin
WAIT_TIME=0
while kill -0 "$NODE_PID" 2>/dev/null; do
    sleep 1
    WAIT_TIME=$((WAIT_TIME + 1))
    if [ $WAIT_TIME -ge 10 ]; then
        echo "Délai dépassé, arrêt forcé..."
        kill -9 "$NODE_PID"
        break
    fi
done

echo "Serveur arrêté en ${WAIT_TIME}s"
```

#### Exercice 1

Lancez `sleep 999` en arrière-plan. Récupérez son PID. Essayez les
opérations suivantes dans l'ordre :

1. Envoyez-lui SIGSTOP et vérifiez son état avec `ps`
2. Envoyez-lui SIGCONT et vérifiez que l'état change
3. Envoyez SIGTERM et vérifiez que le processus se termine
4. Relancez `sleep 999` et envoyez directement SIGKILL. Observez
   la différence de résultat avec SIGTERM.

##### Correction exercice 1 {collapsible="true"}

```bash
# Lancer le processus
sleep 999 &
SLEEP_PID=$!
echo "PID : $SLEEP_PID"

# Vérifier l'état initial
ps -p $SLEEP_PID -o pid,stat,comm
# Résultat : stat = S (sleeping)

# 1. Suspendre avec SIGSTOP
kill -STOP $SLEEP_PID
ps -p $SLEEP_PID -o pid,stat,comm
# Résultat : stat = T (stopped)

# 2. Reprendre avec SIGCONT
kill -CONT $SLEEP_PID
ps -p $SLEEP_PID -o pid,stat,comm
# Résultat : stat = S (sleeping, de nouveau)

# 3. Terminer avec SIGTERM
kill -TERM $SLEEP_PID
sleep 0.1
ps -p $SLEEP_PID -o pid,stat,comm 2>/dev/null || \
    echo "Processus terminé"
# sleep répond immédiatement à SIGTERM car il
# n'a pas de handler personnalisé

# 4. Recommencer avec SIGKILL
sleep 999 &
NEW_PID=$!

# La différence : SIGKILL ne peut pas être capturé
# Le résultat visible est similaire pour sleep,
# mais un serveur avec handlers verra la différence
kill -9 $NEW_PID
# Le shell affiche : [1]+ Killed    sleep 999
# Avec SIGTERM : [1]+ Terminated    sleep 999
```

**Observation** : pour un simple `sleep`, SIGTERM et SIGKILL ont
le même effet visible. La différence est cruciale pour les serveurs
d'applications qui ont du code de nettoyage à exécuter.

---

### Les commandes `killall` et `pkill`

Quand vous avez plusieurs instances d'un même processus, tuer chaque
PID individuellement devient fastidieux. `killall` et `pkill` permettent
de cibler des processus par leur nom.

```bash
# killall : tuer tous les processus portant exactement ce nom
killall node
killall -9 java          # forcer
killall -SIGHUP nginx    # recharger la config nginx

# pkill : plus flexible, supporte les expressions régulières
pkill node
pkill -9 "java"
pkill -f "node server.js"   # -f : cherche dans la ligne complète

# Différence entre pkill et killall :
# - killall cherche le nom exact du binaire
# - pkill -f cherche dans toute la commande (args inclus)
# Exemple :
# killall node → cible "node" mais pas "node_modules/.bin/webpack"
# pkill -f node → cible tout processus contenant "node"

# Envoyer un signal sans tuer (pour recharger)
pkill -HUP nginx    # Recharger la configuration Nginx
pkill -USR1 php-fpm  # Recharger les workers PHP-FPM

# Vérifier ce qui serait tué sans le faire (--echo)
pkill --echo --dry-run -f "node server"
```

#### Le signal SIGHUP : rechargement de configuration

SIGHUP a une signification particulière pour les démons et serveurs :
au lieu de terminer, ils rechargent leur fichier de configuration.
C'est le moyen standard de mettre à jour la configuration de Nginx,
PostgreSQL, ou SSH sans redémarrage.

```bash
# Recharger la configuration Nginx sans interruption de service
sudo kill -HUP $(pgrep nginx | head -1)
# ou plus simplement :
sudo pkill -HUP nginx
# ou encore mieux avec systemctl :
sudo systemctl reload nginx
```

---

### Le `trap` dans les scripts : gérer les signaux proprement

Dans vos scripts Bash, vous pouvez intercepter des signaux pour
exécuter du code de nettoyage avant de quitter. C'est la commande
`trap`.

```bash
# Syntaxe : trap 'commande' SIGNAL [SIGNAL...]
trap 'echo "Signal reçu, nettoyage..."' SIGTERM SIGINT
```

Un exemple réaliste : script qui crée des fichiers temporaires et
les nettoie même si on l'interrompt avec Ctrl+C :

```bash
#!/bin/bash
# script-avec-trap.sh

TEMP_FILE="/tmp/travail-$$"

# Fonction de nettoyage
cleanup() {
    echo "Nettoyage en cours..."
    rm -f "$TEMP_FILE"
    echo "Terminé proprement"
    exit 0
}

# Intercepter Ctrl+C (SIGINT) et kill (SIGTERM)
trap cleanup SIGINT SIGTERM

# Intercepter la sortie normale du script
trap cleanup EXIT

echo "Début du traitement (PID: $$)"
echo "Fichier temporaire : $TEMP_FILE"

# Créer un fichier temporaire
echo "données de travail" > "$TEMP_FILE"

# Simuler un traitement long
echo "Traitement en cours... (Ctrl+C pour interrompre)"
sleep 30

echo "Traitement terminé normalement"
```

```bash
# Tester l'interruption
./script-avec-trap.sh
# Appuyer Ctrl+C avant la fin
# → Le trap nettoie le fichier temporaire
```

#### Exemple pratique {id="exemple-pratique-4b"}

Un script de déploiement qui garantit le nettoyage en cas d'erreur :

```bash
#!/bin/bash
# deploy-safe.sh

set -euo pipefail

LOCKFILE="/tmp/deploy.lock"
LOG_FILE="/var/log/deploy-$(date +%Y%m%d-%H%M%S).log"

# Nettoyage en cas d'interruption
cleanup() {
    local exit_code=$?
    echo "Nettoyage du déploiement..." | tee -a "$LOG_FILE"
    rm -f "$LOCKFILE"
    if [ $exit_code -ne 0 ]; then
        echo "ÉCHEC du déploiement (code $exit_code)" | \
            tee -a "$LOG_FILE"
    fi
}

trap cleanup EXIT

# Vérifier qu'aucun déploiement n'est en cours
if [ -f "$LOCKFILE" ]; then
    echo "Un déploiement est déjà en cours"
    exit 1
fi

# Créer le lock
echo "$$" > "$LOCKFILE"

echo "Déploiement démarré (PID: $$)" | tee -a "$LOG_FILE"

# Étapes du déploiement...
echo "git pull..." | tee -a "$LOG_FILE"
# git pull origin main

echo "build..." | tee -a "$LOG_FILE"
# npm run build

echo "restart..." | tee -a "$LOG_FILE"
# sudo systemctl restart myapp

echo "Déploiement réussi" | tee -a "$LOG_FILE"
```

#### Exercice 2

Écrivez un script `worker.sh` qui :
1. Affiche son PID au démarrage
2. Tourne en boucle infinie, affichant "Travail en cours..." toutes
   les 2 secondes
3. Intercepte SIGTERM pour afficher "Arrêt propre reçu" et quitter
4. Intercepte SIGINT (Ctrl+C) pour afficher "Interruption utilisateur"
   et quitter
5. Intercepte SIGUSR1 pour afficher le nombre d'itérations effectuées
   sans quitter

Testez votre script en lui envoyant chaque signal depuis un autre terminal.

##### Correction exercice 2 {collapsible="true"}

```bash
#!/bin/bash
# worker.sh

ITERATIONS=0

# Handler pour SIGTERM
handle_term() {
    echo
    echo "SIGTERM reçu : arrêt propre après $ITERATIONS itération(s)"
    exit 0
}

# Handler pour SIGINT (Ctrl+C)
handle_int() {
    echo
    echo "SIGINT reçu : interruption après $ITERATIONS itération(s)"
    exit 0
}

# Handler pour SIGUSR1 : afficher stats sans quitter
handle_usr1() {
    echo "--- STATS : $ITERATIONS itération(s) effectuées ---"
}

trap handle_term SIGTERM
trap handle_int  SIGINT
trap handle_usr1 SIGUSR1

echo "Worker démarré (PID: $$)"
echo "Signaux disponibles :"
echo "  kill -TERM $$  → arrêt propre"
echo "  kill -USR1 $$  → afficher stats"
echo "  Ctrl+C         → interruption"
echo

while true; do
    ITERATIONS=$((ITERATIONS + 1))
    echo "Itération $ITERATIONS en cours..."
    sleep 2
done
```

```bash
# Terminal 1 : lancer le worker
./worker.sh

# Terminal 2 : interagir
WORKER_PID=$(pgrep -f worker.sh)

# Afficher les stats sans arrêter
kill -USR1 $WORKER_PID

# Arrêt propre
kill -TERM $WORKER_PID
```

---

### Cas d'usage CDA : diagnostiquer un port occupé

Voici le workflow complet pour diagnostiquer et résoudre le problème
classique "port déjà utilisé" :

```bash
#!/bin/bash
# free-port.sh - Libérer un port occupé proprement
# Usage : ./free-port.sh 3000

PORT="${1:?Usage: $0 <port>}"

echo "Recherche du processus sur le port $PORT..."

# Trouver le PID
PID=$(lsof -ti ":$PORT" 2>/dev/null || true)

if [ -z "$PID" ]; then
    echo "Aucun processus n'occupe le port $PORT"
    exit 0
fi

# Afficher des informations
echo "Processus trouvé :"
ps -p "$PID" -o pid,ppid,user,stat,comm,args

echo
read -p "Arrêter ce processus ? (o/N) : " CONFIRM
if [ "${CONFIRM,,}" != "o" ]; then
    echo "Annulé"
    exit 0
fi

# Arrêt propre d'abord
echo "Envoi de SIGTERM..."
kill -TERM "$PID"

# Attendre 5 secondes
for i in $(seq 1 5); do
    if ! kill -0 "$PID" 2>/dev/null; then
        echo "Processus terminé proprement"
        exit 0
    fi
    echo "  Attente... ($i/5)"
    sleep 1
done

# Forcer si nécessaire
echo "Timeout : envoi de SIGKILL..."
kill -9 "$PID"
echo "Processus terminé de force"
```

## Exercice final

Un serveur de production semble présenter des problèmes. Vous devez
diagnostiquer et résoudre chaque situation en utilisant les signaux
appropriés.

**Situation 1** : Nginx semble avoir chargé une ancienne configuration.
Le service tourne mais ne prend pas en compte la mise à jour du
`/etc/nginx/nginx.conf`. Comment lui demander de recharger sa config
sans interruption de service ?

**Situation 2** : Un processus Java consomme 95 % du CPU depuis 10
minutes. Vous voulez d'abord l'examiner (thread dump) puis décider
s'il faut l'arrêter. Quels signaux utiliser et dans quel ordre ?

**Situation 3** : Vous avez trois instances de `node worker.js`
qui tournent, lancées par différents utilisateurs. Vous devez
toutes les arrêter proprement, puis vérifier qu'elles sont bien
terminées.

Écrivez les commandes pour chaque situation.

### Correction exercice final {collapsible="true"}

```bash
# ===================================================
# Situation 1 : Recharger Nginx sans interruption
# ===================================================

# Méthode 1 : via systemctl (recommandée en production)
sudo systemctl reload nginx

# Méthode 2 : via SIGHUP directement au processus master
sudo kill -HUP "$(cat /var/run/nginx.pid)"
# ou
sudo pkill -HUP nginx

# Vérifier que la nouvelle config est active
nginx -t   # tester la config avant reload
sudo systemctl status nginx

# ===================================================
# Situation 2 : Thread dump Java puis décision
# ===================================================

# Trouver le PID du processus Java
JAVA_PID=$(pgrep -f "java worker" | head -1)
echo "PID Java : $JAVA_PID"

# Étape 1 : demander un thread dump (SIGQUIT sur JVM)
# SIGQUIT sur Java ne tue pas le processus, il affiche
# l'état de tous les threads dans stderr/stdout
kill -QUIT $JAVA_PID
# Ou : kill -3 $JAVA_PID (SIGQUIT = 3)

# Attendre quelques secondes et lire le dump dans les logs
sleep 2
tail -100 /var/log/myapp/app.log | grep -A 5 "Full thread dump"

# Étape 2 : si le processus doit être arrêté
# D'abord proprement
kill -TERM $JAVA_PID
sleep 10

# Puis en force si nécessaire
if kill -0 $JAVA_PID 2>/dev/null; then
    echo "Forçage de l'arrêt"
    kill -9 $JAVA_PID
fi

# ===================================================
# Situation 3 : Arrêter toutes les instances node
# ===================================================

# Voir qui fait tourner des instances node worker.js
ps aux | grep "node worker.js"

# Arrêt propre de toutes les instances par nom complet
pkill -TERM -f "node worker.js"

# Attendre et vérifier
sleep 5

# Vérifier combien restent
REMAINING=$(pgrep -c -f "node worker.js" || true)
echo "Instances restantes : $REMAINING"

# Forcer si nécessaire
if [ "$REMAINING" -gt 0 ]; then
    echo "Forçage..."
    pkill -9 -f "node worker.js"
fi

# Vérification finale
pgrep -f "node worker.js" || echo "Toutes les instances sont arrêtées"
```

**Point important sur la situation 2** : SIGQUIT (signal 3) a
un comportement spécial pour la JVM Java — il génère un thread dump
sans terminer le processus. C'est différent du comportement par défaut
de SIGQUIT sur les autres processus (qui terminerait avec core dump).
Cela illustre comment les processus peuvent redéfinir le comportement
des signaux.

## Conclusion de la partie

Vous comprenez maintenant le mécanisme de communication le plus
fondamental entre le système et ses processus : les signaux. SIGTERM
pour une demande d'arrêt poli, SIGKILL comme dernier recours
incontournable, SIGHUP pour recharger une configuration sans interruption
de service, `trap` pour écrire des scripts robustes qui nettoient leurs
ressources.

Ces connaissances vous permettront de gérer des situations que tout
développeur rencontre en production : processus bloqués, ports occupés,
services à recharger. Le module suivant vous donnera une vue d'ensemble
sur la gestion des services via systemd, qui automatise une grande
partie de ce travail pour les applications en production.
