# Bonnes pratiques de sécurité

## Introduction

Avez-vous déjà laissé votre voiture démarrée devant une boulangerie
"juste deux minutes" ? Ou utilisé le même mot de passe sur dix sites
différents parce que c'était plus pratique ? Ces décisions semblent
anodines jusqu'au moment où elles ne le sont plus. La sécurité d'un
serveur repose sur les mêmes arbitrages : chaque raccourci pris au nom
de la commodité est une porte entrouverte pour un attaquant.

Cette partie couvre les pratiques fondamentales que tout développeur
doit maîtriser avant de mettre un serveur en production. Elles sont
simples à appliquer, mais leur impact est considérable : la grande
majorité des intrusions réussies exploitent non pas des vulnérabilités
techniques sophistiquées, mais des négligences de configuration que
vous allez apprendre à éliminer.

---

### Travailler sans root : le principe du moindre privilège

Pourquoi votre compte utilisateur au bureau n'a-t-il pas les droits
pour installer des logiciels sur les postes de vos collègues ? Parce
que votre entreprise applique le principe du moindre privilège : chaque
personne (ou programme) ne dispose que des droits strictement nécessaires
à sa tâche. Sur un serveur Linux, ce principe s'applique avec la même
rigueur.

Le compte `root` est le seul utilisateur qui peut tout faire sur un
système Linux : modifier n'importe quel fichier, tuer n'importe quel
processus, supprimer le système entier d'une seule commande. Travailler
en root au quotidien signifie qu'une erreur de frappe, un script mal
écrit ou une commande exécutée dans le mauvais répertoire peut avoir des
conséquences irréversibles. Pire encore, si un attaquant prend le contrôle
de votre session, il obtient immédiatement tous les droits.

La bonne pratique est de créer un utilisateur normal pour les tâches
courantes, et d'utiliser `sudo` uniquement pour les opérations qui
nécessitent réellement des droits administrateur.

**Créer un utilisateur avec droits sudo :**

```bash
# Créer un nouvel utilisateur
adduser deploy

# Ajouter l'utilisateur au groupe sudo
usermod -aG sudo deploy

# Vérifier les groupes de l'utilisateur
id deploy
# Résultat attendu : uid=1001(deploy) gid=1001(deploy)
#   groupes=1001(deploy),27(sudo)

# Tester que sudo fonctionne
su - deploy
sudo whoami
# Résultat attendu : root
```

**Diagramme : principe du moindre privilège**

```mermaid
graph TD
    U[Utilisateur deploy] -->|commande normale| S[Shell bash]
    S -->|exécution directe| P[Processus utilisateur]
    U -->|sudo commande| V{Vérification<br/>sudoers}
    V -->|autorisé| R[Exécution root]
    V -->|refusé| E[Erreur d'accès]
    R -->|journalisé dans<br/>/var/log/auth.log| J[Journal d'audit]

    style R fill:#f96,stroke:#c33
    style E fill:#f66,stroke:#c00
    style J fill:#9cf,stroke:#369
```

**Limiter sudo à certaines commandes :**

Dans certains contextes de déploiement, vous pouvez restreindre un
utilisateur à n'exécuter que des commandes précises avec sudo. Cela
se configure dans `/etc/sudoers` avec `visudo` :

```bash
# Ouvrir le fichier sudoers de façon sécurisée
visudo

# Ajouter à la fin du fichier :
# L'utilisateur deploy peut redémarrer nginx sans mot de passe
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl reload nginx
```

<warning>
Ne modifiez jamais /etc/sudoers directement avec un éditeur classique.
Utilisez toujours visudo, qui valide la syntaxe avant d'enregistrer.
Un fichier sudoers corrompu peut vous empêcher d'obtenir des droits
administrateur sur votre propre serveur.
</warning>

#### Exemple pratique {id="exemple-pratique-root"}

Vous venez de louer un VPS chez un hébergeur. Par défaut, la connexion
SSH se fait en root. Voici la procédure complète pour créer un compte
sécurisé et désactiver root.

```bash
# Connecté en root sur le nouveau serveur
ssh root@votre-serveur

# 1. Créer l'utilisateur de déploiement
adduser deploy
# Entrer un mot de passe fort quand demandé

# 2. Lui donner les droits sudo
usermod -aG sudo deploy

# 3. Tester la connexion avec le nouvel utilisateur
# Depuis votre machine locale (dans un autre terminal) :
ssh deploy@votre-serveur
sudo apt update
# Si cette commande fonctionne, la configuration est correcte
```

#### Exercice 1

Vous travaillez sur un serveur Ubuntu partagé entre trois développeurs :
`alice`, `bob` et `charlie`. Alice est responsable des déploiements,
Bob peut redémarrer les services mais pas installer de paquets, Charlie
n'a besoin d'aucun droit particulier.

Décrivez les commandes à exécuter pour créer ces trois utilisateurs avec
les bons groupes, et proposez une entrée sudoers pour Bob qui lui permette
uniquement de gérer les services systemctl (start, stop, restart) sans
mot de passe.

##### Correction exercice 1 {collapsible="true"}

Voici la solution complète :

```bash
# Créer les trois utilisateurs
adduser alice
adduser bob
adduser charlie

# Alice a les droits sudo complets
usermod -aG sudo alice

# Bob et Charlie n'ont pas de droits particuliers
# (aucune action supplémentaire nécessaire)

# Configurer sudo pour Bob
visudo
```

Entrez la règle suivante dans visudo :

```bash
# Bob peut gérer les services systemctl sans mot de passe
bob ALL=(ALL) NOPASSWD: /usr/bin/systemctl start *
bob ALL=(ALL) NOPASSWD: /usr/bin/systemctl stop *
bob ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart *
```

**Explication :** L'astérisque `*` après le nom de la commande est un
wildcard qui accepte n'importe quel nom de service. Cela couvre
`systemctl restart nginx`, `systemctl stop postgresql`, etc. Bob
ne peut pas utiliser `apt install` ni modifier des fichiers système
car ces commandes ne sont pas listées.

**Point d'attention :** La syntaxe `NOPASSWD` est pratique pour
l'automatisation (scripts de déploiement), mais elle signifie qu'un
attaquant qui prend le contrôle de la session de Bob peut exécuter
ces commandes sans connaître son mot de passe.

---

### Sécuriser SSH : la porte d'entrée de votre serveur

SSH est le protocole qui vous permet de vous connecter à votre serveur
depuis n'importe où. C'est aussi l'une des cibles favorites des attaquants
automatisés. Des milliers de robots parcourent l'internet en permanence,
essayant des combinaisons login/mot de passe sur les serveurs qui
exposent le port 22. On appelle ces attaques des "attaques par force
brute".

Il y a deux grandes stratégies pour se protéger : utiliser des clés SSH
(qui rendent la force brute inutile) et durcir la configuration du
démon SSH pour éliminer les options risquées.

**L'authentification par clé SSH**

Une clé SSH fonctionne comme un badge électronique : vous possédez la
partie privée (votre badge), et le serveur conserve la partie publique
(le lecteur de badge). Seul quelqu'un qui possède la clé privée peut
s'authentifier, et il est mathématiquement impossible de retrouver la
clé privée à partir de la clé publique.

```bash
# Sur votre machine locale : générer une paire de clés
# Ed25519 est l'algorithme recommandé en 2024
ssh-keygen -t ed25519 -C "deploy@mon-projet"
# Accepter le chemin par défaut (~/.ssh/id_ed25519)
# Saisir une passphrase (fortement recommandé)

# Résultat : deux fichiers créés
# ~/.ssh/id_ed25519     → clé privée (NE JAMAIS partager)
# ~/.ssh/id_ed25519.pub → clé publique (à copier sur le serveur)

# Copier la clé publique sur le serveur
ssh-copy-id -i ~/.ssh/id_ed25519.pub deploy@votre-serveur

# Tester la connexion par clé
ssh deploy@votre-serveur
# La connexion doit s'établir sans demander de mot de passe
# (sauf si vous avez configuré une passphrase sur la clé)
```

**Vérifier manuellement (sans ssh-copy-id) :**

```bash
# Sur le serveur, vérifier que la clé est bien présente
cat ~/.ssh/authorized_keys
# Vous devriez voir votre clé publique (commence par "ssh-ed25519")

# Permissions correctes obligatoires
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

**Durcir la configuration SSH**

Le fichier de configuration du démon SSH est `/etc/ssh/sshd_config`.
Voici les directives les plus importantes à modifier :

```bash
# Éditer la configuration SSH
sudo nano /etc/ssh/sshd_config
```

Les paramètres à vérifier et modifier :

```bash
# Désactiver la connexion root directe en SSH
PermitRootLogin no

# Désactiver l'authentification par mot de passe
# (uniquement APRÈS avoir configuré les clés SSH !)
PasswordAuthentication no

# Désactiver l'authentification par challenge-response
ChallengeResponseAuthentication no

# Optionnel : changer le port par défaut (obscurcissement)
# Réduit le bruit des robots automatisés
Port 2222

# Optionnel : limiter SSH à certains utilisateurs
AllowUsers deploy alice
```

```bash
# Après modification, vérifier la syntaxe
sudo sshd -t
# Aucune sortie = configuration valide

# Redémarrer le service SSH
sudo systemctl restart sshd

# IMPORTANT : tester dans un nouveau terminal AVANT de fermer
# la session actuelle
ssh deploy@votre-serveur
```

<warning>
Ne fermez pas votre session SSH actuelle avant d'avoir vérifié que
vous pouvez ouvrir une nouvelle connexion avec la nouvelle
configuration. Si vous vous trompez et que SSH ne répond plus,
vous n'aurez plus accès à votre serveur à distance. Gardez toujours
une session ouverte pendant les tests.
</warning>

**Diagramme : comparaison authentification mot de passe vs clé**

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Serveur SSH

    Note over C,S: Authentification par mot de passe (risquée)
    C->>S: Je veux me connecter en tant que deploy
    S->>C: Entrez votre mot de passe
    C->>S: "MonMotDePasse123"
    Note over S: Vérification en base locale
    S->>C: Connexion acceptée

    Note over C,S: Authentification par clé (recommandée)
    C->>S: Je veux me connecter (voici ma clé publique)
    S->>C: Défi chiffré avec ta clé publique
    Note over C: Déchiffre avec la clé privée
    C->>S: Réponse prouvant la possession de la clé privée
    S->>C: Connexion acceptée (aucun mot de passe transmis)
```

#### Exemple pratique {id="exemple-pratique-ssh"}

Configurer le fichier `~/.ssh/config` sur votre machine locale pour
simplifier les connexions à plusieurs serveurs :

```bash
# Éditer ou créer ~/.ssh/config
nano ~/.ssh/config
```

```bash
# Serveur de production
Host prod
    HostName 203.0.113.10
    User deploy
    Port 2222
    IdentityFile ~/.ssh/id_ed25519_prod

# Serveur de staging
Host staging
    HostName 203.0.113.20
    User deploy
    Port 22
    IdentityFile ~/.ssh/id_ed25519_staging

# Valeurs par défaut pour tous les serveurs
Host *
    ServerAliveInterval 60
    ServerAliveCountMax 3
```

```bash
# Avec cette configuration, au lieu de :
ssh -i ~/.ssh/id_ed25519_prod -p 2222 deploy@203.0.113.10

# Vous pouvez simplement taper :
ssh prod

# Et pour transférer des fichiers :
scp mon-fichier.tar.gz prod:/var/www/app/
```

#### Exercice 2

Votre équipe utilise un serveur de staging accessible en SSH. Actuellement,
l'authentification par mot de passe est activée et le compte root peut se
connecter. Vous avez découvert dans les logs que le serveur subit des
centaines de tentatives de connexion par force brute chaque heure.

Listez dans l'ordre les étapes à suivre pour sécuriser cet accès SSH,
en précisant pour chaque étape les risques si elle est omise ou réalisée
dans le mauvais ordre.

##### Correction exercice 2 {collapsible="true"}

L'ordre des étapes est crucial : une erreur de séquençage peut vous
empêcher définitivement d'accéder au serveur.

**Étape 1 — Générer et déployer les clés SSH (avant toute modification)**

```bash
# Sur votre machine locale
ssh-keygen -t ed25519 -C "staging-acces"
ssh-copy-id deploy@staging-server
```

Risque si omis : si vous désactivez les mots de passe avant d'avoir
les clés en place, vous ne pouvez plus vous connecter.

**Étape 2 — Vérifier que la connexion par clé fonctionne**

```bash
# Depuis un nouveau terminal (sans fermer le précédent)
ssh deploy@staging-server
# Doit fonctionner sans mot de passe
```

Risque si omis : vous pensez avoir configuré les clés correctement,
mais peut-être un problème de permissions ou de chemin empêche la
connexion.

**Étape 3 — Modifier sshd_config**

```bash
sudo nano /etc/ssh/sshd_config
# PermitRootLogin no
# PasswordAuthentication no
```

**Étape 4 — Valider et redémarrer SSH**

```bash
sudo sshd -t
sudo systemctl restart sshd
```

**Étape 5 — Tester depuis un troisième terminal**

```bash
# Nouvelle connexion pour s'assurer que tout fonctionne
ssh deploy@staging-server
# Tenter une connexion root (doit échouer)
ssh root@staging-server
```

**Résultat attendu :** les tentatives de force brute continuent
d'arriver (les robots ne savent pas que vous avez changé la
configuration), mais elles échouent toutes car l'authentification
par mot de passe est désactivée.

---

### Pare-feu avec ufw

Un serveur Linux sans pare-feu expose tous ses ports à l'internet
entier. C'est comme installer une porte blindée à votre appartement
mais laisser toutes les fenêtres grandes ouvertes. Le pare-feu décide
quels ports sont accessibles depuis l'extérieur.

`ufw` (Uncomplicated Firewall) est l'interface simplifiée d'iptables,
le pare-feu du noyau Linux. Son nom résume bien sa philosophie : rendre
la configuration du pare-feu accessible sans formation approfondie.

**Commandes essentielles :**

```bash
# Vérifier l'état du pare-feu
sudo ufw status
# Résultat possible : "Status: inactive" ou "Status: active"

sudo ufw status verbose
# Affiche les règles détaillées

# Activer ufw
# ATTENTION : faites cela après avoir autorisé SSH !
sudo ufw enable

# Désactiver ufw (temporairement, pour des tests)
sudo ufw disable
```

**Règles fondamentales :**

```bash
# Autoriser SSH (indispensable AVANT d'activer ufw)
sudo ufw allow ssh
# Équivalent à : sudo ufw allow 22/tcp

# Si vous avez changé le port SSH
sudo ufw allow 2222/tcp

# Autoriser HTTP et HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
# Ou plus court :
sudo ufw allow 'Nginx Full'   # si nginx est installé

# Autoriser un port spécifique pour une application
sudo ufw allow 3000/tcp   # application Node.js en dev

# Refuser un port
sudo ufw deny 8080/tcp

# Supprimer une règle
sudo ufw delete allow 3000/tcp
```

**Configuration typique pour un serveur web :**

```bash
# Réinitialiser ufw à une configuration vierge
sudo ufw --force reset

# Politique par défaut : tout refuser en entrée, autoriser en sortie
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Autoriser SSH (TOUJOURS en premier)
sudo ufw allow ssh

# Autoriser le trafic web
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Activer le pare-feu
sudo ufw enable

# Vérifier le résultat
sudo ufw status numbered
```

Le résultat de `sudo ufw status numbered` devrait ressembler à :

```
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 443/tcp                    ALLOW IN    Anywhere
[ 4] 22/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 5] 80/tcp (v6)                ALLOW IN    Anywhere (v6)
[ 6] 443/tcp (v6)               ALLOW IN    Anywhere (v6)
```

**Restreindre par adresse IP source :**

```bash
# Autoriser l'accès à la base de données uniquement
# depuis l'IP du serveur applicatif
sudo ufw allow from 10.0.0.5 to any port 5432

# Autoriser SSH uniquement depuis votre bureau
sudo ufw allow from 203.0.113.50 to any port 22
sudo ufw deny 22/tcp   # refuser SSH depuis partout ailleurs
```

**Diagramme : pare-feu ufw en action**

```mermaid
graph LR
    I[Internet] -->|Port 22| F{ufw}
    I -->|Port 80| F
    I -->|Port 443| F
    I -->|Port 3306| F
    I -->|Port 5432| F

    F -->|ALLOW| SSH[Service SSH :22]
    F -->|ALLOW| HTTP[Nginx :80]
    F -->|ALLOW| HTTPS[Nginx :443]
    F -->|DENY| DB1[MySQL :3306]
    F -->|DENY| DB2[PostgreSQL :5432]

    style F fill:#ffd,stroke:#aa0
    style DB1 fill:#fdd,stroke:#a00
    style DB2 fill:#fdd,stroke:#a00
    style SSH fill:#dfd,stroke:#0a0
    style HTTP fill:#dfd,stroke:#0a0
    style HTTPS fill:#dfd,stroke:#0a0
```

#### Exemple pratique {id="exemple-pratique-ufw"}

Configuration complète pour un serveur hébergeant une application
Node.js avec Nginx comme reverse proxy et PostgreSQL :

```bash
# Partir d'une config propre
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH : toujours en premier !
sudo ufw allow 2222/tcp    # port SSH personnalisé

# Trafic web public
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# PostgreSQL : uniquement depuis le localhost
# (pas besoin de règle ufw, pg écoute sur 127.0.0.1 par défaut)

# Node.js : uniquement accessible via Nginx (pas depuis l'extérieur)
# Le port 3000 n'est pas ouvert dans ufw

# Activer
sudo ufw enable
sudo ufw status verbose
```

Dans cette configuration, Node.js écoute sur `localhost:3000` et
n'est pas accessible directement depuis l'internet. Nginx reçoit
les requêtes sur le port 443, puis les transmet en interne à Node.js.

#### Exercice 3

Votre serveur héberge les services suivants :
- Nginx (reverse proxy sur les ports 80 et 443)
- Une API Java Spring Boot sur le port 8080 (accès interne uniquement)
- PostgreSQL sur le port 5432 (accès depuis le serveur de BDD distant
  `10.0.1.50` uniquement)
- Un serveur Redis sur le port 6379 (accès interne uniquement)
- SSH sur le port 22

Écrivez la séquence complète de commandes ufw pour configurer le
pare-feu de ce serveur.

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Réinitialiser et définir les politiques par défaut
sudo ufw --force reset
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. SSH en premier (indispensable !)
sudo ufw allow 22/tcp

# 3. Trafic web public via Nginx
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# 4. PostgreSQL depuis le serveur de BDD uniquement
sudo ufw allow from 10.0.1.50 to any port 5432

# 5. Spring Boot (port 8080) et Redis (port 6379) : PAS de règle ufw
# Ces services écoutent sur localhost et ne sont jamais
# exposés directement à l'extérieur.

# 6. Activer le pare-feu
sudo ufw enable

# 7. Vérifier
sudo ufw status numbered
```

**Résultat attendu :**

```
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    Anywhere
[ 2] 80/tcp                     ALLOW IN    Anywhere
[ 3] 443/tcp                    ALLOW IN    Anywhere
[ 4] 5432/tcp                   ALLOW IN    10.0.1.50
```

**Explication :** Les ports 8080 et 6379 ne sont pas dans la liste
des règles. Cela signifie que toute tentative de connexion depuis
l'extérieur sur ces ports sera silencieusement rejetée par la règle
`default deny incoming`. En revanche, les processus qui tournent
sur le serveur lui-même peuvent communiquer sur ces ports via
`localhost` sans passer par ufw.

---

### Maintenir le système à jour

Les mises à jour de sécurité corrigent des failles découvertes dans
les logiciels. Un système non mis à jour est un système dont toutes
les failles connues restent exploitables. La bonne pratique est de
mettre à jour régulièrement, idéalement de façon automatique pour
les correctifs de sécurité.

**Mises à jour manuelles :**

```bash
# Mettre à jour la liste des paquets disponibles
sudo apt update

# Appliquer les mises à jour disponibles
sudo apt upgrade -y

# Mettre à jour un paquet spécifique
sudo apt install --only-upgrade nginx

# Voir les mises à jour de sécurité disponibles
apt list --upgradable 2>/dev/null | grep -i security

# Supprimer les paquets inutiles (libèrent de l'espace et réduisent
# la surface d'attaque)
sudo apt autoremove -y
```

**Mises à jour automatiques de sécurité :**

```bash
# Installer le paquet de mises à jour automatiques
sudo apt install unattended-upgrades -y

# Configurer les mises à jour automatiques
sudo dpkg-reconfigure -plow unattended-upgrades

# Vérifier la configuration
cat /etc/apt/apt.conf.d/20auto-upgrades
```

Le fichier `/etc/apt/apt.conf.d/20auto-upgrades` devrait contenir :

```
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

**Vérifier les redémarrages requis :**

Certaines mises à jour (notamment du noyau Linux) nécessitent un
redémarrage pour être effectives.

```bash
# Vérifier si un redémarrage est nécessaire
ls /var/run/reboot-required 2>/dev/null && echo "Redémarrage requis"

# Voir quels paquets nécessitent le redémarrage
cat /var/run/reboot-required.pkgs 2>/dev/null
```

---

## Exercice final

Vous venez d'obtenir un nouveau VPS Ubuntu 22.04 pour héberger
l'application web de votre client. Vous recevez les accès root par
e-mail depuis l'hébergeur. L'application est une API Node.js (port 3000)
servie par Nginx (ports 80 et 443), avec une base PostgreSQL (port 5432)
accessible uniquement depuis le serveur applicatif lui-même.

Rédigez un script Bash `secure-server.sh` qui automatise la sécurisation
initiale du serveur. Le script doit :

1. Créer un utilisateur `deploy` avec les droits sudo.
2. Copier une clé SSH publique (passée en argument du script) dans les
   `authorized_keys` de cet utilisateur.
3. Configurer SSH (désactiver root et authentification par mot de passe).
4. Configurer ufw avec les règles adaptées à ce serveur.
5. Lancer les mises à jour de sécurité.
6. Afficher un récapitulatif des actions effectuées.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# secure-server.sh
# Sécurisation initiale d'un serveur Ubuntu
# Usage : sudo ./secure-server.sh <chemin-cle-publique>
# Exemple : sudo ./secure-server.sh /root/.ssh/deploy.pub

set -euo pipefail

# --- Variables ---
NEW_USER="deploy"
SSH_KEY_FILE="${1:-}"
SSH_PORT=22

# --- Fonctions utilitaires ---
log() {
    echo "[$(date '+%H:%M:%S')] $1"
}

check_root() {
    if [[ $EUID -ne 0 ]]; then
        echo "Ce script doit être exécuté en root."
        exit 1
    fi
}

check_arg() {
    if [[ -z "$SSH_KEY_FILE" ]]; then
        echo "Usage : $0 <chemin-vers-cle-publique>"
        echo "Exemple : $0 /root/.ssh/id_ed25519.pub"
        exit 1
    fi

    if [[ ! -f "$SSH_KEY_FILE" ]]; then
        echo "Fichier de clé introuvable : $SSH_KEY_FILE"
        exit 1
    fi
}

# --- Étape 1 : Créer l'utilisateur deploy ---
setup_user() {
    log "Création de l'utilisateur $NEW_USER..."

    if id "$NEW_USER" &>/dev/null; then
        log "L'utilisateur $NEW_USER existe déjà."
    else
        adduser --disabled-password --gecos "" "$NEW_USER"
        log "Utilisateur $NEW_USER créé."
    fi

    # Ajouter au groupe sudo
    usermod -aG sudo "$NEW_USER"

    # Permettre sudo sans mot de passe pour les déploiements
    echo "$NEW_USER ALL=(ALL) NOPASSWD: /usr/bin/systemctl" \
        > /etc/sudoers.d/"$NEW_USER"
    chmod 440 /etc/sudoers.d/"$NEW_USER"

    log "Droits sudo configurés pour $NEW_USER."
}

# --- Étape 2 : Configurer la clé SSH ---
setup_ssh_key() {
    log "Installation de la clé SSH..."

    local ssh_dir="/home/$NEW_USER/.ssh"
    local auth_keys="$ssh_dir/authorized_keys"

    mkdir -p "$ssh_dir"
    cp "$SSH_KEY_FILE" "$auth_keys"
    chmod 700 "$ssh_dir"
    chmod 600 "$auth_keys"
    chown -R "$NEW_USER:$NEW_USER" "$ssh_dir"

    log "Clé SSH installée dans $auth_keys."
}

# --- Étape 3 : Durcir SSH ---
harden_ssh() {
    log "Configuration de SSH..."

    # Sauvegarder la configuration originale
    cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

    # Modifier les directives importantes
    sed -i 's/^#\?PermitRootLogin.*/PermitRootLogin no/' \
        /etc/ssh/sshd_config
    sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/' \
        /etc/ssh/sshd_config
    sed -i \
        's/^#\?ChallengeResponseAuthentication.*/\
ChallengeResponseAuthentication no/' \
        /etc/ssh/sshd_config

    # Valider la configuration avant de redémarrer
    if sshd -t; then
        systemctl restart sshd
        log "SSH sécurisé et redémarré."
    else
        log "Erreur dans la configuration SSH. Restauration..."
        cp /etc/ssh/sshd_config.bak /etc/ssh/sshd_config
        exit 1
    fi
}

# --- Étape 4 : Configurer ufw ---
setup_firewall() {
    log "Configuration du pare-feu ufw..."

    # S'assurer que ufw est installé
    apt-get install -y ufw -qq

    # Réinitialiser et définir les politiques
    ufw --force reset
    ufw default deny incoming
    ufw default allow outgoing

    # SSH en premier
    ufw allow "$SSH_PORT"/tcp

    # Trafic web
    ufw allow 80/tcp
    ufw allow 443/tcp

    # Activer sans confirmation interactive
    ufw --force enable

    log "Pare-feu activé."
}

# --- Étape 5 : Mises à jour de sécurité ---
update_system() {
    log "Mise à jour du système..."

    apt-get update -qq
    apt-get upgrade -y -qq
    apt-get install -y unattended-upgrades -qq
    dpkg-reconfigure -plow unattended-upgrades <<< "yes"
    apt-get autoremove -y -qq

    log "Système mis à jour."
}

# --- Récapitulatif ---
print_summary() {
    echo ""
    echo "============================================="
    echo "  Sécurisation initiale terminée"
    echo "============================================="
    echo "  Utilisateur créé  : $NEW_USER (groupe sudo)"
    echo "  Clé SSH           : installée"
    echo "  SSH root          : désactivé"
    echo "  Auth. mot de passe: désactivée"
    echo "  Pare-feu ufw      : actif (SSH, 80, 443)"
    echo "  Mises à jour      : appliquées"
    echo ""
    echo "  PROCHAINE ETAPE : testez la connexion SSH"
    echo "  depuis un autre terminal AVANT de fermer"
    echo "  cette session :"
    echo "  ssh $NEW_USER@\$(hostname -I | awk '{print \$1}')"
    echo "============================================="
}

# --- Point d'entrée ---
check_root
check_arg
setup_user
setup_ssh_key
harden_ssh
setup_firewall
update_system
print_summary
```

**Pour l'utiliser :**

```bash
# Générer une clé SSH sur votre machine locale
ssh-keygen -t ed25519 -C "deploy-prod"

# Copier la clé publique sur le serveur root
scp ~/.ssh/id_ed25519.pub root@votre-serveur:/root/deploy.pub

# Exécuter le script
ssh root@votre-serveur
chmod +x secure-server.sh
sudo ./secure-server.sh /root/deploy.pub

# Tester dans un autre terminal AVANT de fermer la session root
ssh -i ~/.ssh/id_ed25519 deploy@votre-serveur
```

---

## Conclusion de la partie

Cette partie a posé les fondations de la sécurité d'un serveur Linux.
Le principe directeur est simple : réduire la surface d'attaque. Moins
il y a de portes d'entrée possibles, moins un attaquant a de chances de
trouver une faille exploitable.

Les trois couches que vous venez de configurer — gestion des utilisateurs,
durcissement SSH, pare-feu — constituent le minimum absolu avant de
mettre un serveur en production. Dans la partie suivante, vous allez
compléter ce dispositif en ajoutant la dernière couche essentielle : le
chiffrement des communications entre vos utilisateurs et votre application
grâce aux certificats SSL/TLS.
