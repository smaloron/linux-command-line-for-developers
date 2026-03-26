# Ports et connexions

## Introduction

Votre équipe vous appelle : une nouvelle version de l'API vient d'être
déployée, mais le serveur refuse de démarrer. Le message d'erreur est
laconique : `Error: listen EADDRINUSE: address already in use :::3000`.
Le port 3000 est déjà occupé — mais par quoi ? Et comment libérer ce
port sans redémarrer toute la machine ?

Imaginez un immeuble de bureaux. Chaque bureau a un numéro de porte
(le port), et derrière chaque porte il peut y avoir un service en activité
(un processus). Pour savoir qui occupe le bureau 3000, vous regardez le
tableau d'affichage à l'entrée — c'est exactement ce que font `ss` et
`lsof`. Si le bureau est occupé par la mauvaise personne, vous la
déplacez (en tuant le processus). Si le bureau est vide mais verrouillé,
vous cherchez pourquoi.

Comprendre les ports et les connexions est indispensable pour déployer
des applications, détecter des conflits de services, et diagnostiquer
des problèmes de communication entre microservices.

### Inspecter les connexions avec `ss`

`ss` (Socket Statistics) est le successeur moderne de `netstat`. Il
affiche l'état des connexions réseau : quels ports sont ouverts, quelles
connexions sont établies, quel processus est responsable de quoi.

```bash
# Afficher toutes les connexions TCP en écoute avec le processus associé
ss -tlnp
```

Décryptage des options :
- `-t` : TCP uniquement (sinon inclut aussi les sockets Unix, etc.)
- `-l` : sockets en écoute uniquement (listening)
- `-n` : format numérique (ne résout pas les noms de service)
- `-p` : afficher le processus associé (nécessite souvent `sudo`)

```
State   Recv-Q  Send-Q  Local Address:Port  Peer Address:Port  Process
LISTEN  0       128     0.0.0.0:22          0.0.0.0:*          users:(("sshd",pid=1234,fd=3))
LISTEN  0       511     127.0.0.1:5432      0.0.0.0:*          users:(("postgres",pid=2345,fd=5))
LISTEN  0       511     0.0.0.0:3000        0.0.0.0:*          users:(("node",pid=3456,fd=18))
LISTEN  0       511     0.0.0.0:80          0.0.0.0:*          users:(("nginx",pid=4567,fd=6))
```

Lecture de ce tableau :
- `0.0.0.0:22` : SSH écoute sur toutes les interfaces sur le port 22
- `127.0.0.1:5432` : PostgreSQL n'écoute que sur localhost (pas exposé
  à l'extérieur)
- `0.0.0.0:3000` : votre app Node.js écoute sur toutes les interfaces

```bash
# Toutes les connexions (pas seulement en écoute)
ss -tnp

# Inclure UDP
ss -tulnp

# Connexions établies uniquement
ss -tnp state established

# Filtrer par port
ss -tnp 'sport = :3000'
ss -tnp 'dport = :443'

# Avec sudo pour voir tous les processus (y compris root)
sudo ss -tlnp
```

Exemple de lecture d'une connexion établie :

```
State       Recv-Q  Send-Q  Local Address:Port   Peer Address:Port  Process
ESTAB       0       0       10.0.1.5:43210       10.0.1.10:5432     users:(("node",pid=3456))
```

Ceci signifie : le processus `node` (PID 3456) a une connexion établie
depuis `10.0.1.5:43210` (port éphémère côté client) vers
`10.0.1.10:5432` (PostgreSQL sur le serveur de BDD).

#### Exemple pratique {id="exemple-pratique-ss"}

Scénario classique : "EADDRINUSE: le port 8080 est déjà utilisé".

```bash
# Trouver quel processus occupe le port 8080
sudo ss -tlnp | grep ':8080'

# Ou avec un filtre ss natif
sudo ss -tlnp 'sport = :8080'

# Si c'est un processus à arrêter proprement
kill -TERM <PID>

# Si le processus ne répond pas
kill -9 <PID>

# Vérifier que le port est libéré
ss -tlnp | grep ':8080'   # ne doit rien afficher
```

#### Exercice 1

En consultant la sortie de `ss -tlnp` sur votre serveur, vous obtenez :

```
LISTEN  0  128  0.0.0.0:22     0.0.0.0:*  users:(("sshd",pid=812))
LISTEN  0  511  0.0.0.0:80     0.0.0.0:*  users:(("nginx",pid=1024))
LISTEN  0  511  0.0.0.0:443    0.0.0.0:*  users:(("nginx",pid=1024))
LISTEN  0  511  127.0.0.1:3000 0.0.0.0:*  users:(("node",pid=2048))
LISTEN  0  511  127.0.0.1:6379 0.0.0.0:*  users:(("redis-server",pid=3096))
LISTEN  0  128  127.0.0.1:5432 0.0.0.0:*  users:(("postgres",pid=4012))
```

Répondez aux questions suivantes en analysant uniquement cette sortie :

1. Quels services sont accessibles depuis Internet (depuis l'extérieur) ?
2. Quels services sont accessibles uniquement depuis la machine locale ?
3. Si vous tentez de vous connecter à PostgreSQL depuis votre machine
   de développement avec `psql -h prod.monapp.com -p 5432`, que
   va-t-il se passer et pourquoi ?

##### Correction exercice 1 {collapsible="true"}

**1. Services accessibles depuis Internet :**
- Port 22 (SSH) — `sshd` écoute sur `0.0.0.0:22` (toutes interfaces)
- Port 80 (HTTP) — `nginx` écoute sur `0.0.0.0:80`
- Port 443 (HTTPS) — `nginx` écoute sur `0.0.0.0:443`

`0.0.0.0` signifie "toutes les interfaces réseau", donc la machine
accepte des connexions de l'extérieur sur ces ports (si le pare-feu
le permet).

**2. Services accessibles uniquement en local :**
- Port 3000 — application Node.js sur `127.0.0.1:3000`
- Port 6379 — Redis sur `127.0.0.1:6379`
- Port 5432 — PostgreSQL sur `127.0.0.1:5432`

`127.0.0.1` (loopback) signifie que seuls les processus tournant sur
la même machine peuvent se connecter. C'est une excellente pratique de
sécurité : les services backend ne sont pas exposés directement.

**3. Connexion PostgreSQL distante :**
La connexion depuis votre machine échouera avec une erreur de type
"connection refused" ou timeout. PostgreSQL écoute sur `127.0.0.1`,
donc il refuse toutes les connexions extérieures au niveau réseau,
indépendamment de la configuration PostgreSQL elle-même.

Pour accéder à cette base de données depuis l'extérieur, il faudrait
soit créer un tunnel SSH (la bonne pratique), soit reconfigurer
PostgreSQL pour écouter sur `0.0.0.0` et sécuriser l'accès par
pare-feu et authentification.

---

### Identifier l'utilisateur d'un port avec `lsof`

`lsof` (List Open Files) liste tous les fichiers ouverts par les
processus — et en Linux, tout est fichier, y compris les sockets réseau.
C'est un outil plus polyvalent que `ss`, particulièrement utile pour
lier un port à un processus de manière non ambiguë.

```bash
# Quel processus utilise le port 3000 ?
sudo lsof -i :3000

# Résultat typique
COMMAND  PID   USER  FD   TYPE  DEVICE SIZE/OFF NODE NAME
node    3456  alice  18u  IPv4  12345  0t0      TCP *:3000 (LISTEN)

# Voir toutes les connexions réseau d'un processus (par nom)
sudo lsof -i -p $(pgrep node)

# Voir tous les fichiers ouverts par un PID
sudo lsof -p 3456

# Voir tous les processus qui ont un fichier ouvert
sudo lsof /var/log/app.log

# Connexions réseau d'un utilisateur spécifique
sudo lsof -i -u alice
```

`lsof` est particulièrement utile pour :
- Trouver exactement quel processus bloque un port avant de déployer
- Identifier les connexions réseau d'une application suspecte
- Savoir si un processus a des fichiers de log ouverts (avant de les
  faire tourner avec `logrotate`)

---

### Tester des ports avec `nc` (netcat)

`netcat` est l'outil couteau suisse des connexions réseau bas niveau.
Il établit des connexions TCP ou UDP brutes, sans protocole applicatif
par-dessus. C'est l'équivalent d'un multimètre pour les réseaux.

```bash
# Tester si un port est ouvert (mode scan)
nc -zv 192.168.1.50 5432
# -z : scan sans envoyer de données
# -v : verbose

# Résultat si le port est ouvert :
Connection to 192.168.1.50 5432 port [tcp/postgresql] succeeded!

# Résultat si le port est fermé :
nc: connect to 192.168.1.50 port 5432 (tcp) failed: Connection refused

# Tester plusieurs ports en une fois
nc -zv 192.168.1.50 80 443 3000 5432

# Avec timeout (utile dans les scripts)
nc -zv -w 3 192.168.1.50 5432
# -w 3 : timeout de 3 secondes

# Tester UDP
nc -zvu 192.168.1.50 53
```

`nc` comme outil de diagnostic de script :

```bash
#!/bin/bash
# Attendre qu'un service soit disponible avant de continuer
HOST="db.monapp.local"
PORT=5432
MAX_WAIT=30
ELAPSED=0

echo "Attente de ${HOST}:${PORT}..."

while ! nc -zv -w 1 "${HOST}" "${PORT}" 2>/dev/null; do
    if [ "${ELAPSED}" -ge "${MAX_WAIT}" ]; then
        echo "Timeout : ${HOST}:${PORT} inaccessible après ${MAX_WAIT}s"
        exit 1
    fi
    sleep 1
    ELAPSED=$((ELAPSED + 1))
done

echo "Service disponible après ${ELAPSED}s"
```

Ce pattern est très courant dans les scripts de démarrage Docker
(`entrypoint.sh`) pour attendre que la base de données soit prête avant
de démarrer l'application.

#### Exercice 2

Vous avez un script de déploiement qui démarre une application et doit
ensuite vérifier que l'application a bien démarré avant de passer à
l'étape suivante.

Écrivez une fonction bash `wait_for_service` qui :
- Prend en paramètre un hôte, un port, et un timeout en secondes
- Attend que le port soit accessible (en testant toutes les secondes)
- Affiche la progression à chaque tentative
- Retourne 0 si le service est accessible dans le délai, 1 sinon

##### Correction exercice 2 {collapsible="true"}

```bash
#!/bin/bash
# wait_for_service.sh

wait_for_service() {
    local host="$1"
    local port="$2"
    local timeout="${3:-30}"  # 30 secondes par défaut
    local elapsed=0

    echo "Attente de ${host}:${port} (timeout : ${timeout}s)..."

    while ! nc -z -w 1 "${host}" "${port}" 2>/dev/null; do
        if [ "${elapsed}" -ge "${timeout}" ]; then
            echo "Echec : ${host}:${port} inaccessible après ${timeout}s"
            return 1
        fi

        elapsed=$((elapsed + 1))
        echo "  Tentative ${elapsed}/${timeout}..."
        sleep 1
    done

    echo "Succès : ${host}:${port} accessible après ${elapsed}s"
    return 0
}

# Exemple d'utilisation dans un script de déploiement
wait_for_service "db.monapp.local" 5432 60 || exit 1
wait_for_service "redis.monapp.local" 6379 30 || exit 1

echo "Tous les services sont prêts. Démarrage de l'application..."
./start-app.sh
```

La valeur par défaut `${3:-30}` est une bonne pratique : si l'appelant
n'indique pas de timeout, on utilise 30 secondes. Cela rend la fonction
réutilisable sans avoir à toujours préciser tous les arguments.

---

### La commande `netstat` (référence historique)

`netstat` est l'ancêtre de `ss`. Bien qu'il soit obsolète sur les
systèmes modernes (remplacé par `ss`), vous le rencontrerez encore dans
de la documentation ancienne et sur certains systèmes plus vieux.

```bash
# Equivalent de ss -tlnp
netstat -tlnp

# Toutes les connexions
netstat -anp

# Statistiques par protocole
netstat -s
```

Sur Ubuntu récent, `netstat` peut nécessiter d'installer `net-tools` :

```bash
sudo apt install net-tools
```

> **Note** : sur les nouveaux systèmes, préférez toujours `ss`. Il est
> plus rapide, plus précis, et maintenu activement.

## Exercice final

Vous êtes en charge du déploiement d'une stack applicative sur un
nouveau serveur. La stack comprend :
- Une API Node.js sur le port `3000` (accessible uniquement en local)
- Nginx comme reverse proxy (ports `80` et `443`, accessibles depuis
  l'extérieur)
- PostgreSQL sur le port `5432` (accessible uniquement en local)
- Redis sur le port `6379` (accessible uniquement en local)

Écrivez un script `check-stack.sh` qui :

1. Vérifie que chaque service écoute sur le bon port avec la bonne
   interface (locale ou publique)
2. Vérifie qu'aucun port inattendu n'est ouvert sur les interfaces
   publiques
3. Affiche un rapport formaté avec `[OK]` / `[ALERTE]` pour chaque
   vérification
4. Retourne un code de sortie non nul si une anomalie est détectée

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# check-stack.sh — Vérification des ports de la stack

FAILURES=0

# Vérifier qu'un service écoute sur une interface et un port précis
check_listening() {
    local description="$1"
    local expected_addr="$2"   # ex: "127.0.0.1:3000" ou "0.0.0.0:80"
    local port="${expected_addr##*:}"

    # Chercher dans la liste des sockets en écoute
    if ss -tlnp | grep -q "${expected_addr}"; then
        echo "[OK] ${description} écoute sur ${expected_addr}"
    else
        echo "[ALERTE] ${description} n'écoute PAS sur ${expected_addr}"
        FAILURES=$((FAILURES + 1))

        # Informations supplémentaires pour le diagnostic
        local actual
        actual=$(ss -tlnp | grep ":${port}" || echo "aucun")
        echo "       Ports ${port} détectés : ${actual}"
    fi
}

# Vérifier qu'un port n'est PAS exposé publiquement
check_not_public() {
    local description="$1"
    local port="$2"

    # Un port exposé sur 0.0.0.0 ou l'IP publique est "public"
    if ss -tlnp | grep ":${port}" | grep -q "0\.0\.0\.0"; then
        echo "[ALERTE] ${description} (port ${port}) est exposé"
        echo "         publiquement. Risque de sécurité !"
        FAILURES=$((FAILURES + 1))
    else
        echo "[OK] ${description} (port ${port}) non exposé publiquement"
    fi
}

echo "=== Vérification de la stack applicative ==="
echo "$(date)"
echo ""

echo "--- Services applicatifs ---"
check_listening "API Node.js" "127.0.0.1:3000"
check_listening "Nginx HTTP" "0.0.0.0:80"
check_listening "Nginx HTTPS" "0.0.0.0:443"
check_listening "PostgreSQL" "127.0.0.1:5432"
check_listening "Redis" "127.0.0.1:6379"

echo ""
echo "--- Vérification sécurité (ports non exposés) ---"
check_not_public "API Node.js" 3000
check_not_public "PostgreSQL" 5432
check_not_public "Redis" 6379

echo ""
echo "=== Résumé ==="
if [ "${FAILURES}" -eq 0 ]; then
    echo "Stack conforme. Tous les services écoutent correctement."
    exit 0
else
    echo "${FAILURES} anomalie(s) détectée(s). Vérification nécessaire."
    exit 1
fi
```

Ce script peut être intégré dans un pipeline CI/CD pour vérifier l'état
d'un serveur après déploiement, ou exécuté via cron pour une
surveillance continue. La fonction `check_not_public` est
particulièrement utile : exposer accidentellement Redis ou PostgreSQL
sur une interface publique est une erreur de sécurité fréquente et
catastrophique.

## Conclusion de la partie

Savoir inspecter les ports et les connexions est une compétence de
diagnostic essentielle. `ss` pour une vue rapide de ce qui écoute et
comment, `lsof` pour relier un socket à un processus précis, `nc` pour
tester l'accessibilité d'un service sans aucun client installé.

Ces outils forment votre première ligne de défense lors d'un incident :
avant de chercher un bug dans le code, vérifiez que le service écoute
bien sur le bon port, avec la bonne interface, et qu'aucun autre
processus n'est venu lui voler sa place.
