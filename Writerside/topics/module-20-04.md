# Atelier 4 — Réseau et SSH

## Introduction

Votre entreprise vient de louer un serveur VPS pour héberger une nouvelle
application. Vous êtes chargé de la première connexion, de la configuration
de l'accès SSH sécurisé, et de valider que les services réseau tournent
correctement. Vous devrez également tester l'API de l'application et
transférer les fichiers de configuration depuis votre poste de travail.

Dans un second temps, un collègue signale qu'il ne peut pas se connecter
à la base de données depuis son poste. Vous devrez diagnostiquer si le
problème vient du réseau, des ports, ou de la configuration du service.

Cet atelier couvre les tâches réseau les plus courantes dans le quotidien
d'un développeur qui travaille avec des serveurs : SSH, tests d'API, et
diagnostic réseau.

### Objectifs de l'atelier

- Configurer une paire de clés SSH et une connexion sans mot de passe
- Créer un fichier de configuration SSH avec plusieurs hôtes
- Tester des endpoints REST avec `curl` (GET, POST, PUT, DELETE)
- Diagnostiquer des problèmes de connectivité réseau
- Transférer des fichiers avec `scp` et `rsync`

### Durée estimée

2 heures

### Prérequis techniques

- Maîtrise du module 10 (Réseau)
- `curl` installé (présent par défaut sur la plupart des distributions)
- Accès à un second serveur Linux pour les parties SSH (ou utiliser deux
  terminaux sur la même machine avec deux comptes différents)
- Alternative : utiliser `ssh localhost` si vous n'avez pas de second serveur

---

## Étape 1 : Configurer l'accès SSH par clés

### 1.1 Générer une paire de clés SSH

Si vous n'avez pas encore de clé SSH, créez-en une maintenant.

```bash
# Générer une paire de clés Ed25519 (algorithme recommandé)
ssh-keygen -t ed25519 -C "votre.email@exemple.fr"

# Suivez les invites :
# - Chemin : appuyez Entrée pour le chemin par défaut (~/.ssh/id_ed25519)
# - Passphrase : choisissez une passphrase robuste

# Vérifier les clés créées
ls -la ~/.ssh/
```

Vous devez voir deux fichiers :
- `id_ed25519` : clé privée (ne jamais partager, permissions 600)
- `id_ed25519.pub` : clé publique (à déposer sur les serveurs)

```bash
# Vérifier les permissions de la clé privée
ls -la ~/.ssh/id_ed25519
# Doit afficher : -rw------- (600)

# Si les permissions sont incorrectes
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

### 1.2 Déposer la clé publique sur le serveur

```bash
# Méthode recommandée avec ssh-copy-id
ssh-copy-id -i ~/.ssh/id_ed25519.pub utilisateur@adresse-serveur

# Alternative manuelle si ssh-copy-id n'est pas disponible
cat ~/.ssh/id_ed25519.pub | ssh utilisateur@adresse-serveur \
    "mkdir -p ~/.ssh && chmod 700 ~/.ssh && \
    cat >> ~/.ssh/authorized_keys && \
    chmod 600 ~/.ssh/authorized_keys"
```

### 1.3 Tester la connexion par clé

```bash
# Connexion sans mot de passe
ssh utilisateur@adresse-serveur

# Si cela fonctionne, vous êtes connecté grâce à votre clé.
# Tapez 'exit' pour revenir sur votre machine locale.
```

<warning>
Si la connexion échoue, activez le mode verbose pour diagnostiquer :
`ssh -vvv utilisateur@adresse-serveur`. La sortie détaillée vous
indique à quelle étape le problème survient.
</warning>

---

## Étape 2 : Créer un fichier de configuration SSH

Taper `ssh utilisateur@192.168.1.100 -p 2222` à chaque fois est fastidieux
et source d'erreurs. Le fichier `~/.ssh/config` permet de définir des alias.

### 2.1 Créer le fichier de configuration

```bash
# Créer ou éditer le fichier de configuration SSH
nano ~/.ssh/config
```

Ajoutez le contenu suivant (adaptez les valeurs à votre contexte) :

```
# Serveur de staging
Host staging
    HostName 192.168.1.100
    User deploy
    Port 22
    IdentityFile ~/.ssh/id_ed25519
    ServerAliveInterval 60

# Serveur de production (exemple)
Host prod
    HostName 10.0.0.50
    User admin
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_prod
    ServerAliveInterval 60

# Configuration par défaut pour tous les hôtes
Host *
    AddKeysToAgent yes
    IdentitiesOnly yes
```

```bash
# Sécuriser le fichier de configuration
chmod 600 ~/.ssh/config

# Tester avec l'alias
ssh staging
# Équivaut à : ssh -i ~/.ssh/id_ed25519 -p 22 deploy@192.168.1.100
```

### 2.2 Créer un tunnel SSH

Un tunnel SSH permet d'accéder à un service distant comme s'il était local.
Cas typique : accéder à une base de données PostgreSQL sur un serveur distant
sans l'exposer sur internet.

```bash
# Créer un tunnel : le port local 5433 redirige vers
# le port 5432 du serveur distant
ssh -L 5433:localhost:5432 staging -N &

# Vérifier que le tunnel est actif
ss -tlnp | grep 5433

# Depuis votre poste, connectez-vous comme si la BDD était locale :
# psql -h localhost -p 5433 -U postgres
# ou : psql -h 127.0.0.1 -p 5433 -U postgres

# Fermer le tunnel quand vous avez terminé
kill %1
```

---

## Étape 3 : Tester des API REST avec curl

### 3.1 Mettre en place un serveur de test local

Pour cet exercice, nous allons utiliser une API publique de test.
Si vous n'avez pas accès à internet, la section 3.5 propose une
alternative locale.

```bash
# API publique httpbin.org : renvoie des informations sur vos requêtes
# Requête GET simple
curl https://httpbin.org/get
```

### 3.2 Requêtes GET

```bash
# GET simple avec affichage propre
curl -s https://httpbin.org/get | jq '.'

# GET avec paramètres de query string
curl -s "https://httpbin.org/get?page=1&limit=10" | jq '.'

# GET en affichant les en-têtes de réponse
curl -I https://httpbin.org/get

# GET avec suivi des redirections
curl -L https://httpbin.org/redirect/3

# GET en sauvegardant la réponse dans un fichier
curl -s https://httpbin.org/get -o /tmp/reponse_api.json
```

### 3.3 Requêtes POST

```bash
# POST avec un corps JSON
curl -s -X POST https://httpbin.org/post \
    -H "Content-Type: application/json" \
    -d '{"nom": "Alice", "role": "dev", "actif": true}' \
    | jq '.json'

# POST avec authentification par token
curl -s -X POST https://httpbin.org/post \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer mon-token-secret" \
    -d '{"action": "deploy", "env": "staging"}' \
    | jq '.'
```

### 3.4 Requêtes PUT et DELETE

```bash
# PUT pour modifier une ressource
curl -s -X PUT https://httpbin.org/put \
    -H "Content-Type: application/json" \
    -d '{"id": 42, "statut": "actif"}' \
    | jq '.json'

# DELETE
curl -s -X DELETE https://httpbin.org/delete \
    -H "Authorization: Bearer mon-token-secret" \
    | jq '.headers'
```

### 3.5 Alternative locale avec un serveur JSON simple

Si vous n'avez pas accès à internet, vous pouvez simuler une API locale
avec `nc` (netcat) pour les tests basiques, ou installer `json-server`.

```bash
# Créer un fichier JSON de données
cat > /tmp/db.json << 'EOF'
{
  "users": [
    {"id": 1, "name": "Alice", "role": "admin"},
    {"id": 2, "name": "Bob", "role": "user"}
  ]
}
EOF

# Option : utiliser Python comme serveur HTTP simple
# (Python 3 est présent sur la plupart des distributions)
cd /tmp && python3 -m http.server 8080 &

# Tester
curl http://localhost:8080/db.json | jq '.users'

# Arrêter le serveur
kill %1
```

### 3.6 Construire un script de test d'API

```bash
cat > ~/atelier-04/test_api.sh << 'EOF'
#!/bin/bash

BASE_URL="https://httpbin.org"
PASS=0
FAIL=0

# Fonction de test
check() {
    local description="$1"
    local url="$2"
    local expected_code="$3"

    actual_code=$(curl -s -o /dev/null -w "%{http_code}" "$url")

    if [ "$actual_code" = "$expected_code" ]; then
        echo "[OK] $description (HTTP $actual_code)"
        ((PASS++))
    else
        echo "[FAIL] $description"
        echo "     Attendu: $expected_code, Obtenu: $actual_code"
        ((FAIL++))
    fi
}

echo "=== Tests API ==="
check "GET /get" "$BASE_URL/get" "200"
check "GET /status/404" "$BASE_URL/status/404" "404"
check "GET /status/500" "$BASE_URL/status/500" "500"
check "POST /post" "$BASE_URL/post" "200"

echo ""
echo "Résultat : $PASS réussites, $FAIL échecs"
EOF

chmod +x ~/atelier-04/test_api.sh
mkdir -p ~/atelier-04
chmod +x ~/atelier-04/test_api.sh 2>/dev/null || true
bash ~/atelier-04/test_api.sh
```

---

## Étape 4 : Transférer des fichiers

### 4.1 Transfert avec scp

```bash
# Créer des fichiers de test locaux
mkdir -p ~/atelier-04/configs
echo "server_port=8080" > ~/atelier-04/configs/app.conf
echo "db_host=localhost" >> ~/atelier-04/configs/app.conf

# Copier un fichier vers le serveur distant
scp ~/atelier-04/configs/app.conf staging:/tmp/

# Copier un répertoire entier
scp -r ~/atelier-04/configs/ staging:/tmp/configs-backup/

# Copier depuis le serveur vers votre machine
scp staging:/var/log/syslog /tmp/syslog-distant.log
```

### 4.2 Synchronisation avec rsync

`rsync` est préférable à `scp` pour les transferts répétés car il ne
copie que les différences.

```bash
# Synchroniser un répertoire local vers le serveur
rsync -avz ~/atelier-04/configs/ staging:/srv/app/config/

# Options utilisées :
# -a : archive (préserve permissions, dates, liens symboliques)
# -v : verbose
# -z : compression pendant le transfert

# Synchronisation avec suppression des fichiers absents côté source
rsync -avz --delete ~/atelier-04/configs/ staging:/srv/app/config/

# Dry run : voir ce qui serait transféré sans le faire
rsync -avz --dry-run ~/atelier-04/configs/ staging:/srv/app/config/

# Exclure certains fichiers
rsync -avz \
    --exclude="*.log" \
    --exclude="node_modules/" \
    ~/mon-projet/ staging:/srv/app/
```

---

## Étape 5 : Diagnostiquer un problème réseau

### 5.1 Vérifier la connectivité de base

Suivez cette démarche en couches quand une connexion échoue :

```bash
# Couche 1 : Est-ce que la machine est joignable ?
ping -c 4 192.168.1.100

# Couche 2 : Le port est-il ouvert ?
nc -zv 192.168.1.100 5432
# -z : scan sans envoyer de données
# -v : verbose

# Couche 3 : Quel processus écoute sur ce port ?
sudo ss -tlnp | grep 5432

# Couche 4 : Y a-t-il un pare-feu qui bloque ?
sudo ufw status  # Ubuntu
# ou : sudo iptables -L -n
```

### 5.2 Identifier un processus qui occupe un port

```bash
# Quel processus utilise le port 3000 ?
sudo lsof -i :3000

# Ou avec ss
sudo ss -tlnp | grep :3000
```

### 5.3 Tester une connexion TCP sans curl

```bash
# Tester si un service web répond (sans curl)
nc -zv localhost 80

# Envoyer une requête HTTP brute avec nc
echo -e "GET / HTTP/1.0\r\nHost: localhost\r\n\r\n" \
    | nc localhost 80

# Tester un port SMTP
nc -zv smtp.exemple.fr 587
```

### 5.4 Vérifier la résolution DNS

```bash
# Résoudre un nom de domaine
dig api.exemple.fr

# Résolution simple
host api.exemple.fr

# Vérifier quel serveur DNS est utilisé
cat /etc/resolv.conf
```

## Correction de l'atelier {collapsible="true"}

### Points de vigilance

**Clés SSH et permissions** : le répertoire `~/.ssh` doit avoir les
permissions `700`, les fichiers de clés privées `600`, les clés publiques
`644`, et le fichier `authorized_keys` `600`. Des permissions trop ouvertes
font que SSH refuse silencieusement de les utiliser.

**curl et codes de retour** : `curl` retourne le code 0 même si le serveur
répond avec un HTTP 404 ou 500. Utilisez `-f` (`--fail`) pour que `curl`
retourne un code d'erreur non nul en cas de réponse HTTP erreur, ce qui
est essentiel dans les scripts.

**rsync et le slash final** : `rsync -av src/ dest/` copie le contenu de
`src` dans `dest`. Sans le slash final sur la source (`rsync -av src dest/`),
rsync crée un sous-répertoire `src` à l'intérieur de `dest`. Ce comportement
est source d'erreurs fréquentes.

## Conclusion de l'atelier

Savoir se déplacer entre machines via SSH, tester rapidement une API avec
`curl`, et diagnostiquer méthodiquement un problème de connectivité sont des
compétences quotidiennes. Un développeur qui maîtrise ces outils peut
travailler sur n'importe quel serveur distant aussi efficacement que sur sa
machine locale.
