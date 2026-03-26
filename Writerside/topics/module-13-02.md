# Partie 2 — Transfert de fichiers

## Introduction

Vous venez de créer une archive de sauvegarde de votre application.
Elle est sur votre machine locale. Elle doit se retrouver sur un
serveur de production à Paris, une machine de staging à Amsterdam,
et un serveur de backup en Allemagne. Comment procéder de manière
sûre, rapide et automatisable ?

Le transfert de fichiers entre machines est une opération centrale
du travail de développeur ou d'administrateur. Que ce soit pour
déployer du code, récupérer des logs, synchroniser deux environnements
ou télécharger une dépendance, vous avez besoin d'outils fiables et
sécurisés.

Linux vous offre trois approches complémentaires : `scp` pour les
transferts ponctuels simples via SSH, `rsync` pour la synchronisation
intelligente et incrémentale de répertoires, et `curl`/`wget` pour
télécharger des ressources depuis le web. Ces outils se combinent
naturellement avec `tar` pour former des workflows de déploiement
complets.

---

### `scp` — Copie sécurisée via SSH

Votre collègue vous demande d'envoyer un fichier de configuration
sur le serveur de staging. Pas de FTP, pas d'interface web : une
seule commande, et c'est fait. C'est la promesse de `scp`.

`scp` (Secure Copy Protocol) transfère des fichiers entre machines
via le protocole SSH. Tout est chiffré, et il utilise la même
authentification que SSH (mots de passe ou clés). C'est l'outil
idéal pour les transferts ponctuels.

La syntaxe de `scp` ressemble à celle de `cp`, avec en plus l'adresse
distante au format `user@host:chemin` :

```bash
# Envoyer un fichier local vers un serveur distant
scp fichier.tar.gz user@192.168.1.100:/home/user/

# Envoyer vers un chemin absolu précis
scp config.json deploy@mon-serveur.com:/etc/myapp/config.json

# Récupérer un fichier depuis un serveur distant
scp user@192.168.1.100:/var/log/nginx/error.log ./logs/

# Copier un répertoire entier (-r = recursif)
scp -r ./monprojet/ user@serveur:/home/deploy/

# Utiliser un port SSH non standard (-P majuscule !)
scp -P 2222 fichier.txt user@serveur:/destination/

# Utiliser une clé SSH spécifique
scp -i ~/.ssh/id_deploy app.tar.gz deploy@prod:/tmp/

# Afficher la progression du transfert (-v = verbose)
scp -v gros-fichier.tar.gz user@serveur:/backup/

# Limiter la bande passante utilisée (en Kbit/s)
scp -l 1024 backup.tar.gz user@serveur:/backup/
```

<note>
Attention à la majuscule pour le port : `scp -P 2222` (majuscule),
alors que `ssh -p 2222` (minuscule). C'est une source fréquente
d'erreur.
</note>

```mermaid
sequenceDiagram
    participant L as Machine locale
    participant S as Serveur distant

    L->>S: Connexion SSH (authentification)
    S-->>L: Connexion établie
    L->>S: scp fichier.tar.gz user@serveur:/dest/
    S-->>L: Confirmation de réception
    Note over L,S: Transfert chiffré via SSH
```

#### Exemple pratique — Déploiement d'une archive {id="exemple-pratique-3"}

Voici un workflow de déploiement typique utilisant `tar` et `scp` :

```bash
# 1. Créer l'archive de l'application en local
tar -czvf app-v2.1.tar.gz ./monapp/ \
    --exclude="monapp/node_modules" \
    --exclude="monapp/.env"

# 2. Transférer l'archive sur le serveur
scp app-v2.1.tar.gz deploy@prod.example.com:/tmp/

# 3. Se connecter au serveur et extraire
ssh deploy@prod.example.com << 'EOF'
    cd /var/www
    # Sauvegarder la version précédente
    mv monapp monapp-previous
    # Extraire la nouvelle version
    tar -xzvf /tmp/app-v2.1.tar.gz
    # Nettoyer
    rm /tmp/app-v2.1.tar.gz
    echo "Déploiement terminé"
EOF
```

Ce pattern est robuste et traçable : vous savez exactement ce qui
a été transféré et quand.

#### Exercice 3

Vous devez récupérer les fichiers de log du serveur de production
pour les analyser en local. Les logs sont dans `/var/log/nginx/`
sur le serveur `logs.example.com`, accessible avec l'utilisateur
`admin` et la clé `~/.ssh/id_prod` sur le port `2222`.

Écrivez la commande `scp` pour récupérer le répertoire complet des
logs dans un sous-dossier `./logs-prod/` sur votre machine.

##### Correction exercice 3 {collapsible="true"}

```bash
# Créer le répertoire de destination localement
mkdir -p ./logs-prod

# Copier le répertoire complet depuis le serveur
scp -r -P 2222 -i ~/.ssh/id_prod \
    admin@logs.example.com:/var/log/nginx/ \
    ./logs-prod/
```

**Explications :**

- `-r` : copie récursive (obligatoire pour un répertoire)
- `-P 2222` : port SSH non standard (majuscule !)
- `-i ~/.ssh/id_prod` : chemin vers la clé privée à utiliser
- `admin@logs.example.com:/var/log/nginx/` : source distante
- `./logs-prod/` : destination locale

Si la clé est déjà configurée dans `~/.ssh/config` via un bloc
`Host`, vous pouvez simplifier :

```
# Dans ~/.ssh/config
Host prod-logs
    HostName logs.example.com
    User admin
    Port 2222
    IdentityFile ~/.ssh/id_prod
```

```bash
# Commande simplifiée grâce au fichier de config SSH
scp -r prod-logs:/var/log/nginx/ ./logs-prod/
```

---

### `rsync` — Synchronisation intelligente

`scp` envoie toujours l'intégralité des fichiers. Mais si vous devez
synchroniser un répertoire de 10 Go qui change de 50 Mo chaque jour,
retransférer 10 Go quotidiennement est gâchis. `rsync` ne transfère
que ce qui a changé.

`rsync` (Remote Sync) est un outil de synchronisation de fichiers qui
analyse les différences entre source et destination avant de transférer.
Il ne transfère que les blocs modifiés, ce qui en fait un outil
redoutablement efficace pour les sauvegardes incrémentales et les
déploiements répétés.

Sa syntaxe est proche de `scp`, avec quelques options incontournables :

- `-a` (archive) : préserve permissions, dates, liens symboliques,
  propriétaires — à utiliser presque systématiquement
- `-v` (verbose) : affiche les fichiers transférés
- `-z` : compresse les données pendant le transfert
- `--progress` : affiche la progression pour chaque fichier
- `--delete` : supprime à la destination les fichiers absents de
  la source (synchronisation miroir)
- `--exclude` : exclure des fichiers ou patterns
- `--dry-run` / `-n` : simulation sans aucune modification

```bash
# Synchroniser un répertoire local vers un serveur distant
rsync -avz ./monprojet/ deploy@serveur:/var/www/monprojet/

# Simulation avant exécution (toujours recommandé la 1ère fois)
rsync -avzn ./monprojet/ deploy@serveur:/var/www/monprojet/

# Avec affichage de la progression
rsync -avz --progress ./monprojet/ deploy@serveur:/var/www/

# Synchronisation miroir : supprime les fichiers en trop
# sur la destination
rsync -avz --delete ./monprojet/ deploy@serveur:/var/www/monprojet/

# Exclure des répertoires et patterns
rsync -avz \
    --exclude="node_modules/" \
    --exclude=".git/" \
    --exclude="*.log" \
    ./monprojet/ deploy@serveur:/var/www/monprojet/

# Récupérer des fichiers depuis un serveur (sens inverse)
rsync -avz deploy@serveur:/var/www/monprojet/ ./backup-local/

# Utiliser un port SSH non standard
rsync -avz -e "ssh -p 2222" ./source/ user@serveur:/destination/

# Utiliser une clé SSH spécifique
rsync -avz -e "ssh -i ~/.ssh/id_deploy" \
    ./source/ deploy@serveur:/destination/
```

<warning>
Faites attention aux slashes finaux avec `rsync`. `rsync source/
dest/` synchronise le **contenu** de `source/` dans `dest/`. Mais
`rsync source dest/` crée un sous-répertoire `source/` dans `dest/`.
Ce comportement est intentionnel mais source de confusion fréquente.
</warning>

```mermaid
graph TD
    subgraph Local
        A[monprojet/\nsrc/\nconfig/\n.git/ exclu\nnode_modules/ exclu]
    end
    subgraph Remote [Serveur distant]
        B[/var/www/monprojet/\nsrc/\nconfig/\nfichiers_obsoletes/ supprimés]
    end
    A -->|"rsync -avz --delete --exclude=.git --exclude=node_modules"| B
    C[Réseau] -.->|Seuls les fichiers modifiés| B

    style A fill:#e8f4f8
    style B fill:#e8f4f8
```

#### Exemple pratique — Sauvegarde incrémentale {id="exemple-pratique-4"}

Un usage courant de `rsync` : une sauvegarde quotidienne intelligente
qui conserve un historique horodaté grâce à `--link-dest`. Cette
technique crée des sauvegardes complètes apparentes, mais ne stocke
que les différences (via des liens physiques).

```bash
#!/bin/bash
# Sauvegarde incrémentale avec historique

SERVEUR="backup@backup.example.com"
SOURCE="/var/www/monapp/"
DEST="/backup/monapp"
DATE=$(date +%Y%m%d-%H%M%S)

# Référence à la dernière sauvegarde (pour --link-dest)
LAST="${DEST}/latest"

# Créer la nouvelle sauvegarde
rsync -avz --progress \
    --link-dest="${LAST}" \
    "${SOURCE}" \
    "${SERVEUR}:${DEST}/${DATE}/"

# Mettre à jour le lien symbolique 'latest'
ssh "${SERVEUR}" \
    "ln -snf ${DEST}/${DATE} ${LAST}"

echo "Sauvegarde ${DATE} terminée"
```

Résultat : chaque jour, vous avez une sauvegarde complète apparente,
mais l'espace disque utilisé ne correspond qu'aux fichiers modifiés.

#### Exercice 4

Vous maintenez un site statique. Le répertoire local est `./site/`
et il doit être synchronisé vers `/var/www/html/` sur le serveur
`web.example.com` (utilisateur `www-data`, port 22).

Les conditions :
- Exclure `.git/`, `.DS_Store` et les fichiers `.tmp`
- Supprimer du serveur les fichiers qui n'existent plus en local
- Faire d'abord une simulation avant le transfert réel
- Afficher la progression pendant le transfert

Écrivez les deux commandes (simulation puis transfert réel).

##### Correction exercice 4 {collapsible="true"}

```bash
# 1. Simulation (--dry-run ou -n) : aucune modification effectuée
rsync -avz --delete \
    --exclude=".git/" \
    --exclude=".DS_Store" \
    --exclude="*.tmp" \
    --dry-run \
    ./site/ www-data@web.example.com:/var/www/html/

# 2. Transfert réel avec progression
rsync -avz --delete --progress \
    --exclude=".git/" \
    --exclude=".DS_Store" \
    --exclude="*.tmp" \
    ./site/ www-data@web.example.com:/var/www/html/
```

**Explications :**

- `--delete` : essentiel pour avoir un miroir exact — sans cette
  option, les fichiers supprimés localement resteraient sur le serveur
- `--dry-run` : permet de valider visuellement ce qui sera fait avant
  de lancer le vrai transfert. Prenez l'habitude de toujours faire
  un dry-run sur un nouveau déploiement.
- L'ordre des options n'a pas d'importance, mais regrouper les
  `--exclude` ensemble améliore la lisibilité

Pour automatiser ce déploiement dans un script, ajoutez la gestion
d'erreur :

```bash
#!/bin/bash
set -euo pipefail

rsync -avz --delete --progress \
    --exclude=".git/" \
    --exclude=".DS_Store" \
    --exclude="*.tmp" \
    ./site/ www-data@web.example.com:/var/www/html/ \
    && echo "Déploiement réussi" \
    || echo "ERREUR lors du déploiement"
```

---

### `curl` et `wget` — Téléchargement HTTP/HTTPS

Vous devez installer une version spécifique de Node.js sur un
serveur sans accès au gestionnaire de paquets. Ou récupérer le
résultat d'une API REST dans un script de déploiement. `curl` et
`wget` sont vos alliés.

**`curl`** est un outil de transfert de données supportant de nombreux
protocoles (HTTP, HTTPS, FTP, SFTP...). Il est particulièrement
puissant pour interagir avec des APIs et récupérer des ressources
web. **`wget`** est plus simple et orienté téléchargement de fichiers,
avec un support natif des téléchargements récursifs.

```bash
# --- curl ---
# Télécharger un fichier
curl -O https://example.com/fichier.tar.gz

# Télécharger avec un nom personnalisé
curl -o mon-nom.tar.gz https://example.com/fichier.tar.gz

# Afficher seulement la progression
curl --progress-bar -O https://example.com/gros-fichier.tar.gz

# Requête GET silencieuse (pratique dans les scripts)
curl -s https://api.example.com/status

# Suivre les redirections HTTP
curl -L https://short.url/abc

# Télécharger et décompresser à la volée
curl -sL https://example.com/archive.tar.gz | \
    tar -xzf - -C /destination/

# Reprendre un téléchargement interrompu
curl -C - -O https://example.com/gros-fichier.iso

# --- wget ---
# Téléchargement simple
wget https://example.com/fichier.tar.gz

# Télécharger en arrière-plan
wget -b https://example.com/gros-fichier.iso

# Réessayer automatiquement en cas d'échec (utile en script)
wget --tries=5 https://example.com/fichier.tar.gz

# Téléchargement récursif d'un site (prudence !)
wget -r -l 2 https://example.com/docs/

# Télécharger une liste d'URLs depuis un fichier
wget -i urls.txt
```

Une technique particulièrement utile en déploiement : télécharger
et extraire une archive en une seule commande, sans créer de fichier
intermédiaire :

```bash
# Installer Node.js depuis les binaires officiels
NODE_VERSION="20.11.0"
curl -sL \
    "https://nodejs.org/dist/v${NODE_VERSION}/node-v${NODE_VERSION}-linux-x64.tar.gz" \
    | tar -xz -C /usr/local \
      --strip-components=1

# Vérifier l'installation
node --version
```

L'option `--strip-components=1` de `tar` supprime le premier niveau
de l'arborescence lors de l'extraction, ce qui est pratique quand
les archives incluent un répertoire racine superflu.

#### Exemple pratique — Script d'installation {id="exemple-pratique-5"}

Voici un exemple de script qui télécharge et installe un outil
binaire (ici `jq`) de manière robuste :

```bash
#!/bin/bash
# Installer la dernière version de jq

JQ_VERSION="1.7.1"
INSTALL_DIR="/usr/local/bin"
JQ_URL="https://github.com/jqlang/jq/releases/download"
JQ_URL="${JQ_URL}/jq-${JQ_VERSION}/jq-linux-amd64"

echo "Téléchargement de jq ${JQ_VERSION}..."

# Télécharger avec gestion d'erreur
if curl -fsSL -o "${INSTALL_DIR}/jq" "${JQ_URL}"; then
    chmod +x "${INSTALL_DIR}/jq"
    echo "jq installé avec succès : $(jq --version)"
else
    echo "Erreur lors du téléchargement" >&2
    exit 1
fi
```

Les options `-fsSL` de `curl` sont très courantes dans les scripts :
`-f` retourne un code d'erreur en cas d'échec HTTP, `-s` supprime
la progression, `-S` affiche quand même les erreurs, `-L` suit les
redirections.

#### Exercice 5

Vous devez écrire un script qui vérifie qu'une API est disponible
avant de procéder à un déploiement. L'API expose un endpoint de
health check sur `https://api.example.com/health` qui retourne
`{"status":"ok"}` si tout va bien.

Écrivez la commande `curl` qui :
1. Interroge l'endpoint silencieusement
2. Extrait la valeur du champ `status` avec `jq`
3. Retourne un code d'erreur si l'API n'est pas disponible

##### Correction exercice 5 {collapsible="true"}

```bash
# Commande complète avec gestion du code de retour
STATUS=$(curl -sf https://api.example.com/health | jq -r '.status')

if [ "${STATUS}" = "ok" ]; then
    echo "API disponible, déploiement autorisé"
else
    echo "API indisponible ou réponse inattendue : ${STATUS}" >&2
    exit 1
fi
```

**Explications :**

- `-s` : mode silencieux (pas de barre de progression)
- `-f` : `curl` retourne un code d'erreur si HTTP >= 400 (sans `-f`,
  `curl` retourne 0 même sur une erreur 404 ou 500)
- `jq -r '.status'` : extrait la valeur de la clé `status` en texte
  brut (`-r` = raw, sans guillemets)
- Le `if` compare le résultat à `"ok"` et agit en conséquence

Pour un usage dans un pipeline CI/CD, vous pouvez aussi utiliser
une approche plus compacte :

```bash
# Version inline avec timeout
curl -sf --max-time 5 https://api.example.com/health \
    | jq -e '.status == "ok"' > /dev/null \
    || { echo "API indisponible" >&2; exit 1; }
```

---

## Exercice final de partie

### Contexte

Vous êtes développeur dans une agence web. Vous devez mettre en place
un script de déploiement semi-automatisé pour une application Node.js.
Le projet est sur votre machine locale, et il faut le déployer sur
deux serveurs : un serveur de staging et un serveur de production.

### Consigne

Votre architecture est la suivante :

- Répertoire local du projet : `~/projects/webapp/`
- Serveur staging : `staging@staging.agence.fr` (port 22)
- Serveur production : `deploy@prod.agence.fr` (clé `~/.ssh/id_prod`)
- Répertoire distant : `/var/www/webapp/`
- Fichiers à exclure : `.git/`, `node_modules/`, `.env`, `*.test.js`

Écrivez un script `deploy.sh` qui :

1. Fait un dry-run de la synchronisation vers staging et demande
   confirmation avant de continuer
2. Déploie vers staging avec `rsync` et affiche la progression
3. Vérifie que l'application répond sur
   `https://staging.agence.fr/health` avec `curl` (format JSON
   `{"status":"ok"}`)
4. Si le staging est OK, déploie vers production
5. Affiche un message de succès ou d'échec à chaque étape

Votre script doit être robuste (`set -euo pipefail`) et lisible.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# Script de déploiement webapp - staging puis production
set -euo pipefail

# --- Configuration ---
LOCAL_SRC="${HOME}/projects/webapp/"
STAGING_HOST="staging@staging.agence.fr"
PROD_HOST="deploy@prod.agence.fr"
REMOTE_DEST="/var/www/webapp/"
STAGING_URL="https://staging.agence.fr/health"
PROD_KEY="${HOME}/.ssh/id_prod"

# Options rsync communes
RSYNC_OPTS="-avz --progress --delete \
    --exclude='.git/' \
    --exclude='node_modules/' \
    --exclude='.env' \
    --exclude='*.test.js'"

# --- Fonctions ---
log() {
    echo "[$(date '+%H:%M:%S')] $*"
}

check_health() {
    local url="$1"
    local env_name="$2"
    log "Vérification de santé : ${url}"
    STATUS=$(curl -sf --max-time 10 "${url}" | jq -r '.status')
    if [ "${STATUS}" = "ok" ]; then
        log "OK - ${env_name} répond correctement"
    else
        log "ERREUR - ${env_name} ne répond pas comme attendu"
        exit 1
    fi
}

# --- Étape 1 : Dry-run staging ---
log "=== Simulation du déploiement sur staging ==="
# shellcheck disable=SC2086
rsync ${RSYNC_OPTS} --dry-run \
    "${LOCAL_SRC}" "${STAGING_HOST}:${REMOTE_DEST}"

echo ""
read -rp "Confirmer le déploiement sur staging ? [o/N] " CONFIRM
if [ "${CONFIRM}" != "o" ]; then
    log "Déploiement annulé"
    exit 0
fi

# --- Étape 2 : Déploiement staging ---
log "=== Déploiement sur staging ==="
# shellcheck disable=SC2086
rsync ${RSYNC_OPTS} \
    "${LOCAL_SRC}" "${STAGING_HOST}:${REMOTE_DEST}"
log "Déploiement staging terminé"

# --- Étape 3 : Vérification staging ---
log "=== Vérification du staging ==="
sleep 5  # Laisser le temps à l'application de démarrer
check_health "${STAGING_URL}" "Staging"

# --- Étape 4 : Déploiement production ---
log "=== Déploiement sur production ==="
# shellcheck disable=SC2086
rsync ${RSYNC_OPTS} \
    -e "ssh -i ${PROD_KEY}" \
    "${LOCAL_SRC}" "${PROD_HOST}:${REMOTE_DEST}"
log "Déploiement production terminé"

log "=== Déploiement complet réussi ==="
```

**Points d'attention :**

- `set -euo pipefail` en début de script : `-e` arrête sur erreur,
  `-u` erreur sur variable non définie, `-o pipefail` propage les
  erreurs dans les pipes.
- La variable `RSYNC_OPTS` avec des options séparées peut poser des
  problèmes de parsing avec les espaces. Pour un script de production,
  préférez un tableau bash : `RSYNC_OPTS=("-avz" "--progress" ...)`
  et invoquez avec `rsync "${RSYNC_OPTS[@]}"`.
- `sleep 5` après le déploiement laisse le temps à l'application
  Node.js de redémarrer. En production, vous utiliseriez plutôt une
  boucle de retry avec `curl --retry`.

---

## Conclusion de la partie

Vous disposez maintenant d'une boîte à outils complète pour le
transfert de fichiers. `scp` pour les copies ponctuelles simples,
`rsync` pour les synchronisations intelligentes et répétées, `curl`
et `wget` pour interagir avec le web et les APIs.

Ces trois outils, combinés avec `tar` et les notions de scripting
bash, vous permettent de construire des pipelines de déploiement
solides et automatisables. Dans le monde professionnel, `rsync` est
souvent le coeur des scripts de déploiement, tandis que `curl` est
indispensable pour valider l'état des services après chaque opération.

La prochaine étape logique est d'intégrer ces commandes dans des
scripts bash complets avec gestion d'erreurs, logs et notifications
— ce que vous mettrez en pratique dans le TP de ce module.
