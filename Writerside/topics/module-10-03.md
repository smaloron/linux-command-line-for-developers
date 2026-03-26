# SSH — Secure Shell

## Introduction

Avant SSH, administrer un serveur distant signifiait soit se déplacer
physiquement devant la machine, soit utiliser des protocoles comme Telnet
qui envoyaient tout — y compris les mots de passe — en clair sur le
réseau. N'importe qui avec un outil de capture de paquets pouvait lire
vos identifiants. En 1995, Tatu Ylönen, un chercheur finlandais, a
développé SSH après qu'un collègue a vu ses mots de passe volés sur le
réseau de son université. Aujourd'hui, SSH est le standard universel
pour l'accès distant sécurisé.

Pensez à SSH comme un tunnel blindé entre votre machine et un serveur
distant. Tout ce qui passe dans ce tunnel est chiffré : vos commandes,
les sorties, les fichiers transférés. Même si quelqu'un intercepte les
paquets réseau, il ne voit que du bruit aléatoire.

Pour un CDA, SSH n'est pas optionnel — c'est le moyen par lequel vous
déployez vos applications, administrez vos serveurs, accédez aux bases
de données de production, et collaborez avec votre équipe sur des
environnements partagés.

### Connexion SSH et authentification

La connexion SSH la plus simple ressemble à ceci :

```bash
# Connexion à un serveur distant
ssh utilisateur@serveur.example.com

# Connexion avec un port non standard (par défaut : 22)
ssh -p 2222 utilisateur@serveur.example.com

# Connexion avec une clé privée spécifique
ssh -i ~/.ssh/ma-cle utilisateur@serveur.example.com
```

Il existe deux méthodes d'authentification principales :

**Authentification par mot de passe** : le serveur demande votre mot de
passe. Simple mais moins sécurisé — vulnérable aux attaques par force
brute.

**Authentification par clé SSH** : vous créez une paire de clés (privée
+ publique). La clé publique est déposée sur le serveur. Lors de la
connexion, le serveur vous envoie un défi chiffré avec votre clé
publique, et seule votre clé privée peut le déchiffrer. Pas de mot de
passe à intercepter.

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur SSH

    C->>S: Connexion TCP (port 22)
    S-->>C: Échange de clés (Diffie-Hellman)
    Note over C,S: Canal chiffré établi
    C->>S: "Je suis alice, voici ma clé publique"
    S->>S: alice@authorized_keys contient cette clé ?
    S->>C: Challenge chiffré avec la clé publique
    C->>C: Déchiffrement avec clé privée
    C->>S: Réponse au challenge
    S-->>C: Authentification réussie
```

### Créer et gérer des clés SSH

```bash
# Générer une paire de clés ED25519 (algorithme recommandé en 2024)
ssh-keygen -t ed25519 -C "alice@monentreprise.com"

# Ou RSA 4096 bits pour compatibilité maximale
ssh-keygen -t rsa -b 4096 -C "alice@monentreprise.com"
```

Lors de la génération, vous pouvez (et devriez) définir une phrase de
passe (passphrase). Elle chiffre votre clé privée sur disque — même si
quelqu'un vole votre fichier `id_ed25519`, il ne peut pas l'utiliser
sans la phrase de passe.

```
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/alice/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase): [entrez une phrase de passe]
Enter same passphrase again:
Your identification has been saved in /home/alice/.ssh/id_ed25519
Your public key has been saved in /home/alice/.ssh/id_ed25519.pub
```

```bash
# Vos clés sont maintenant dans :
ls -la ~/.ssh/
# id_ed25519     <- clé PRIVÉE (ne jamais partager !)
# id_ed25519.pub <- clé publique (à distribuer sur les serveurs)
```

```bash
# Copier la clé publique sur un serveur (méthode recommandée)
ssh-copy-id -i ~/.ssh/id_ed25519.pub utilisateur@serveur.example.com

# Ce que ssh-copy-id fait en coulisses :
cat ~/.ssh/id_ed25519.pub | \
  ssh utilisateur@serveur.example.com \
  "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && \
   chmod 600 ~/.ssh/authorized_keys"

# Vérifier que la connexion par clé fonctionne
ssh utilisateur@serveur.example.com
# Ne doit plus demander de mot de passe
```

```bash
# Gérer le ssh-agent pour ne pas retaper la passphrase
eval "$(ssh-agent -s)"           # démarrer l'agent
ssh-add ~/.ssh/id_ed25519        # ajouter la clé (demande la passphrase)
ssh-add -l                       # lister les clés chargées
```

> **Warning** : votre clé privée (`id_ed25519`) doit avoir les
> permissions `600`. Si elle est lisible par d'autres utilisateurs, SSH
> refusera de l'utiliser. Vérifiez avec `ls -la ~/.ssh/`.

#### Exemple pratique {id="exemple-pratique-ssh"}

Mise en place d'un accès SSH sécurisé pour déployer une application :

```bash
# Sur votre machine de développement :
# Générer une clé dédiée au déploiement
ssh-keygen -t ed25519 -C "deploy@monapp.com" -f ~/.ssh/id_deploy

# Copier la clé sur le serveur de production
ssh-copy-id -i ~/.ssh/id_deploy.pub deploy@prod.monapp.com

# Tester la connexion
ssh -i ~/.ssh/id_deploy deploy@prod.monapp.com "echo 'Connexion OK'"

# Configurer l'agent pour l'intégrer dans le pipeline CI/CD
# (les clés privées dans CI/CD sont stockées comme variables secrètes)
```

#### Exercice 1

Vous intégrez un nouveau développeur dans l'équipe. Il doit avoir accès
au serveur de staging (`staging.monapp.com`) mais pas à la production.
Il vous envoie sa clé publique par email :
`ssh-ed25519 AAAAC3NzaC1lZ... thomas@laptop.local`

Rédigez la procédure complète pour lui donner accès au serveur de
staging uniquement, en expliquant chaque étape et en précisant les
bonnes pratiques de permissions.

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Se connecter au serveur de staging
ssh admin@staging.monapp.com

# 2. Créer un compte utilisateur pour Thomas (si nécessaire)
sudo useradd -m -s /bin/bash thomas
sudo passwd thomas   # ou utiliser un mot de passe temporaire

# 3. Préparer le répertoire SSH pour Thomas
sudo mkdir -p /home/thomas/.ssh

# 4. Ajouter sa clé publique dans authorized_keys
# (copier la clé reçue par email)
echo "ssh-ed25519 AAAAC3NzaC1lZ... thomas@laptop.local" | \
  sudo tee /home/thomas/.ssh/authorized_keys

# 5. Appliquer les bonnes permissions (critique !)
# SSH REFUSERA de fonctionner si les permissions sont trop ouvertes
sudo chown -R thomas:thomas /home/thomas/.ssh
sudo chmod 700 /home/thomas/.ssh
sudo chmod 600 /home/thomas/.ssh/authorized_keys

# 6. Tester depuis la machine de Thomas
# (Thomas doit lancer cette commande de son côté)
ssh thomas@staging.monapp.com

# 7. Optionnel : restreindre les commandes autorisées dans authorized_keys
# On peut préfixer une entrée avec des options :
echo 'command="/usr/bin/rsync --server ..." ssh-ed25519 AAAA...' | \
  sudo tee /home/thomas/.ssh/authorized_keys
```

La hiérarchie de permissions SSH est stricte et intentionnelle :
- `~/.ssh/` : `700` (rwx------) — seul le propriétaire peut y accéder
- `~/.ssh/authorized_keys` : `600` (rw-------) — seul le propriétaire
  peut lire/écrire

Si ces permissions sont trop ouvertes, SSH refuse l'authentification
par clé pour des raisons de sécurité.

---

### Fichier de configuration SSH

Taper `ssh -i ~/.ssh/id_deploy -p 2222 deploy@prod-server.monapp.com`
à chaque fois est fastidieux. Le fichier `~/.ssh/config` permet de
créer des alias et de centraliser la configuration de vos connexions.

```bash
# Créer/éditer le fichier de configuration
nano ~/.ssh/config
chmod 600 ~/.ssh/config   # permissions obligatoires
```

```
# Serveur de production
Host prod
    HostName prod-server.monapp.com
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_deploy
    ForwardAgent no

# Serveur de staging
Host staging
    HostName staging.monapp.com
    User deploy
    Port 22
    IdentityFile ~/.ssh/id_deploy

# Serveur de base de données (accès via jump host)
Host db-prod
    HostName 10.0.1.50
    User dbadmin
    ProxyJump prod
    IdentityFile ~/.ssh/id_deploy

# Configuration globale (s'applique à tous les hosts)
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    AddKeysToAgent yes
```

Avec cette configuration :

```bash
# Au lieu de :
ssh -i ~/.ssh/id_deploy -p 2222 deploy@prod-server.monapp.com

# Vous tapez simplement :
ssh prod

# Et pour le serveur de BDD (via jump host automatique) :
ssh db-prod
```

Options utiles dans `~/.ssh/config` :

```
# Multiplexage de connexions (réutiliser une connexion existante)
Host *
    ControlMaster auto
    ControlPath ~/.ssh/sockets/%r@%h-%p
    ControlPersist 600

# Compression (utile sur les connexions lentes)
Host *
    Compression yes
```

> **Tip** : créez le répertoire pour les sockets de multiplexage avec
> `mkdir -p ~/.ssh/sockets`. Le multiplexage accélère considérablement
> les déploiements qui ouvrent plusieurs connexions SSH successives.

#### Exercice 2

Votre infrastructure comprend :
- Un bastion (jump host) : `bastion.moninfra.com`, port `22`, user
  `jump`, clé `~/.ssh/id_bastion`
- Trois serveurs d'application internes (accessibles uniquement via le
  bastion) : `app-1` à `app-3`, IP `10.0.2.1` à `10.0.2.3`, user
  `appuser`, port `22`, clé `~/.ssh/id_app`
- Un serveur de BDD : `10.0.3.10`, user `dbadmin`, port `5432` est la
  BDD mais SSH sur port `22`, clé `~/.ssh/id_db`

Écrivez le fichier `~/.ssh/config` complet pour accéder à tous ces
serveurs avec des alias courts (`bastion`, `app-1`, `app-2`, `app-3`,
`db`).

##### Correction exercice 2 {collapsible="true"}

```
# ~/.ssh/config

# Jump host (bastion)
Host bastion
    HostName bastion.moninfra.com
    User jump
    Port 22
    IdentityFile ~/.ssh/id_bastion
    ServerAliveInterval 30

# Serveurs applicatifs (accessibles via le bastion)
Host app-1
    HostName 10.0.2.1
    User appuser
    Port 22
    IdentityFile ~/.ssh/id_app
    ProxyJump bastion

Host app-2
    HostName 10.0.2.2
    User appuser
    Port 22
    IdentityFile ~/.ssh/id_app
    ProxyJump bastion

Host app-3
    HostName 10.0.2.3
    User appuser
    Port 22
    IdentityFile ~/.ssh/id_app
    ProxyJump bastion

# Ou en version condensée avec wildcard
# Host app-*
#     User appuser
#     Port 22
#     IdentityFile ~/.ssh/id_app
#     ProxyJump bastion
# Host app-1
#     HostName 10.0.2.1
# Host app-2
#     HostName 10.0.2.2
# Host app-3
#     HostName 10.0.2.3

# Serveur de base de données (via le bastion)
Host db
    HostName 10.0.3.10
    User dbadmin
    Port 22
    IdentityFile ~/.ssh/id_db
    ProxyJump bastion

# Configuration globale
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
    AddKeysToAgent yes
    ControlMaster auto
    ControlPath ~/.ssh/sockets/%r@%h-%p
    ControlPersist 600
```

```bash
# Test de la configuration
ssh -G app-1   # affiche la configuration résolue pour app-1

# Test de connexion
ssh bastion     # connexion directe au bastion
ssh app-1       # connexion via bastion automatiquement
ssh db          # connexion BDD via bastion
```

L'utilisation de `ProxyJump` est la méthode moderne (SSH 7.3+) pour
passer par un jump host. L'ancienne méthode utilisait
`ProxyCommand ssh -W %h:%p bastion`, que vous pouvez encore rencontrer
dans de la documentation.

---

### Transfert de fichiers : `scp` et `rsync`

#### Copie sécurisée avec `scp`

`scp` (Secure Copy Protocol) permet de copier des fichiers entre
machines via SSH. Sa syntaxe ressemble à `cp` :

```bash
# Copier un fichier local vers un serveur distant
scp fichier.txt deploy@prod.monapp.com:/home/deploy/

# Copier en utilisant un alias SSH
scp fichier.txt prod:/home/deploy/

# Copier un répertoire entier (-r)
scp -r ./dist/ deploy@prod.monapp.com:/var/www/app/

# Copier depuis un serveur vers votre machine
scp deploy@prod.monapp.com:/var/log/app.log ./logs/

# Copier entre deux serveurs distants
scp prod:/var/log/app.log staging:/tmp/app.log
```

#### Synchronisation intelligente avec `rsync`

`rsync` est beaucoup plus puissant que `scp` pour les transferts
importants : il ne transfère que les différences entre source et
destination. Si vous redéployez une application de 500 Mo mais que
seuls 3 fichiers ont changé, `rsync` ne transfère que ces 3 fichiers.

```bash
# Synchroniser un répertoire local vers un serveur
rsync -avz ./dist/ deploy@prod.monapp.com:/var/www/app/

# Décryptage des options :
# -a : archive (préserve permissions, timestamps, symlinks, etc.)
# -v : verbose
# -z : compression pendant le transfert

# Afficher la progression
rsync -avz --progress ./dist/ deploy@prod.monapp.com:/var/www/app/

# Supprimer les fichiers absents de la source (synchronisation totale)
rsync -avz --delete ./dist/ deploy@prod.monapp.com:/var/www/app/

# Exclure des fichiers
rsync -avz --exclude='node_modules' --exclude='.git' \
  ./ deploy@prod.monapp.com:/home/deploy/app/

# Simulation (dry run) : voir ce qui serait transféré sans l'exécuter
rsync -avz --dry-run ./dist/ deploy@prod.monapp.com:/var/www/app/

# Utiliser un alias SSH et une clé spécifique
rsync -avz -e "ssh -i ~/.ssh/id_deploy" \
  ./dist/ deploy@prod.monapp.com:/var/www/app/
```

`rsync` est idéal pour les déploiements car il minimise la bande
passante et le temps de transfert. Un premier déploiement peut prendre
plusieurs minutes ; les déploiements suivants prennent souvent quelques
secondes.

---

### Tunnel SSH : redirection de port

Le tunnel SSH est l'une des fonctionnalités les plus puissantes de SSH.
Il permet de "faire passer" le trafic d'un port local vers un service
distant via le tunnel SSH, et vice versa. C'est indispensable pour
accéder à des services internes non exposés publiquement.

```bash
# Tunnel local (local port forwarding)
# Rendre accessible db.interne:5432 sur localhost:5432
ssh -L 5432:db.interne.com:5432 deploy@bastion.monapp.com

# Maintenant vous pouvez vous connecter à PostgreSQL depuis votre machine :
psql -h localhost -p 5432 -U alice -d mabase

# En mode background (-N : ne pas exécuter de commande, -f : background)
ssh -f -N -L 5432:db.interne.com:5432 deploy@bastion.monapp.com
```

```mermaid
graph LR
    A[Votre machine<br/>localhost:5432] -->|SSH Tunnel| B[Bastion<br/>SSH]
    B -->|Réseau interne| C[PostgreSQL<br/>db.interne:5432]
```

Cas d'usage concrets :

```bash
# Accéder à une interface d'administration Redis en local
ssh -L 6379:10.0.1.50:6379 prod

# Accéder à pgAdmin distant sur localhost
ssh -L 8080:pgadmin.interne:80 prod

# Déboguer une application sur un port non exposé
ssh -L 3000:localhost:3000 prod
# Puis ouvrir http://localhost:3000 dans votre navigateur

# Tunnel inverse (remote port forwarding)
# Exposer votre localhost:3000 sur le serveur distant port 8080
ssh -R 8080:localhost:3000 prod
```

> **Tip** : pour les accès fréquents aux bases de données internes,
> ajoutez le tunnel dans votre `~/.ssh/config` :
>
> ```
> Host db-tunnel
>     HostName bastion.monapp.com
>     User deploy
>     LocalForward 5432 db.interne:5432
>     LocalForward 6379 redis.interne:6379
> ```
>
> Puis `ssh -N db-tunnel` pour ouvrir tous les tunnels en une commande.

## Exercice final

Votre équipe adopte une nouvelle pratique : les déploiements se font
via SSH avec `rsync` plutôt qu'un `git pull` directement sur le
serveur (pour des raisons de sécurité : le serveur de production n'a
pas accès à Git).

La configuration de votre infrastructure :
- Serveur de production : alias `prod` dans `~/.ssh/config`
- Répertoire de build local : `./dist/`
- Répertoire de déploiement distant : `/var/www/monapp/`
- L'application tourne sous forme de service systemd `monapp`
- Après déploiement, il faut recharger le service

Écrivez un script `deploy.sh` complet qui :
1. Build le projet (`npm run build`)
2. Crée une sauvegarde de la version courante sur le serveur
3. Synchronise les fichiers avec `rsync` (dry-run d'abord, puis
   confirmation manuelle, puis déploiement réel)
4. Redémarre le service sur le serveur
5. Vérifie que le service est bien démarré
6. En cas d'échec, propose de revenir à la sauvegarde

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# deploy.sh — Script de déploiement via SSH + rsync

set -euo pipefail

# Configuration
REMOTE="prod"
REMOTE_DIR="/var/www/monapp"
BACKUP_DIR="/var/www/backups/monapp"
LOCAL_BUILD="./dist"
SERVICE_NAME="monapp"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

echo "=== Déploiement de monapp (${TIMESTAMP}) ==="

# Étape 1 : Build local
echo ""
echo "--- Étape 1 : Build ---"
npm run build
echo "Build terminé : $(du -sh "${LOCAL_BUILD}" | cut -f1)"

# Étape 2 : Sauvegarde de la version courante
echo ""
echo "--- Étape 2 : Sauvegarde de la version courante ---"
ssh "${REMOTE}" "
    mkdir -p '${BACKUP_DIR}'
    if [ -d '${REMOTE_DIR}' ]; then
        cp -a '${REMOTE_DIR}' '${BACKUP_DIR}/${TIMESTAMP}'
        echo 'Sauvegarde créée : ${BACKUP_DIR}/${TIMESTAMP}'
    else
        echo 'Pas de version précédente à sauvegarder'
    fi
"

# Étape 3 : Simulation rsync
echo ""
echo "--- Étape 3 : Simulation du transfert (dry-run) ---"
rsync -avz --dry-run --delete \
    --exclude='.git' \
    --exclude='*.log' \
    "${LOCAL_BUILD}/" \
    "${REMOTE}:${REMOTE_DIR}/"

echo ""
read -p "Confirmer le déploiement ? [y/N] " confirm
if [[ "${confirm}" != "y" && "${confirm}" != "Y" ]]; then
    echo "Déploiement annulé."
    exit 0
fi

# Étape 4 : Déploiement réel
echo ""
echo "--- Étape 4 : Transfert des fichiers ---"
rsync -avz --delete --progress \
    --exclude='.git' \
    --exclude='*.log' \
    "${LOCAL_BUILD}/" \
    "${REMOTE}:${REMOTE_DIR}/"

echo "Transfert terminé."

# Étape 5 : Redémarrage du service
echo ""
echo "--- Étape 5 : Redémarrage du service ---"
ssh "${REMOTE}" "sudo systemctl restart '${SERVICE_NAME}'"

# Étape 6 : Vérification
echo ""
echo "--- Étape 6 : Vérification ---"
sleep 3   # laisser le service démarrer

SERVICE_STATUS=$(ssh "${REMOTE}" \
    "systemctl is-active '${SERVICE_NAME}'" 2>/dev/null || echo "failed")

if [ "${SERVICE_STATUS}" = "active" ]; then
    echo "[OK] Service ${SERVICE_NAME} actif."
    echo "Déploiement réussi !"
else
    echo "[ECHEC] Service ${SERVICE_NAME} en état : ${SERVICE_STATUS}"
    echo ""
    echo "Pour voir les logs : ssh ${REMOTE} 'journalctl -u ${SERVICE_NAME} -n 50'"
    echo ""
    read -p "Revenir à la sauvegarde ${TIMESTAMP} ? [y/N] " rollback
    if [[ "${rollback}" = "y" || "${rollback}" = "Y" ]]; then
        echo "Rollback en cours..."
        ssh "${REMOTE}" "
            rm -rf '${REMOTE_DIR}'
            cp -a '${BACKUP_DIR}/${TIMESTAMP}' '${REMOTE_DIR}'
            sudo systemctl restart '${SERVICE_NAME}'
        "
        echo "Rollback effectué."
    fi
    exit 1
fi
```

Ce script suit le principe de "déploiement progressif et réversible" :
on sauvegarde avant de modifier, on montre ce qui va changer avant de
le faire, et on fournit un mécanisme de retour arrière. Ces pratiques
sont attendues dans un contexte professionnel.

## Conclusion de la partie

SSH est bien plus qu'un simple outil de connexion distante. La gestion
des clés vous permet d'authentifier de façon sécurisée des dizaines
de serveurs sans mot de passe. Le fichier de configuration transforme
des commandes longues et complexes en alias simples. `rsync` via SSH
permet des déploiements efficaces et partiels. Les tunnels SSH vous
donnent accès à des services internes sans les exposer à Internet.

Maîtriser SSH, c'est maîtriser l'accès à votre infrastructure. C'est
aussi la première chose que vous configurez en arrivant sur un nouveau
projet — et la dernière chose que vous révoquez quand vous en partez.
