# TP : Sécuriser un serveur de déploiement

## Introduction

### Contexte du TP

Vous venez d'être recruté comme développeur junior dans une agence web.
Votre premier client est une PME qui vient de vous confier le
redéveloppement de son site e-commerce. L'ancien prestataire a livré le
code, mais le serveur de production est dans un état préoccupant : la
connexion SSH se fait encore en root avec un mot de passe, aucun
certificat SSL n'est en place (le site est accessible en HTTP), le
pare-feu n'est pas configuré, et les mises à jour système n'ont pas
été appliquées depuis plusieurs mois.

Votre responsable technique vous demande de sécuriser ce serveur avant
de reprendre le déploiement de la nouvelle version. Vous avez accès
à un serveur Ubuntu 22.04 avec :
- L'accès root initial (via SSH avec mot de passe)
- Nginx déjà installé, servant l'ancienne version du site
- Une application Node.js sur le port 3000 (non exposée publiquement
  pour l'instant)
- Le nom de domaine `boutique-exemple.fr` pointant vers ce serveur

Ce TP vous guide à travers toutes les étapes de sécurisation, de la
création des comptes utilisateurs jusqu'à la mise en place du HTTPS.

### Objectifs du TP

- Appliquer le principe du moindre privilège en créant un compte de
  déploiement dédié.
- Configurer l'authentification SSH par clé et désactiver les méthodes
  d'authentification non sécurisées.
- Mettre en place un pare-feu ufw adapté à l'architecture de l'application.
- Obtenir et configurer un certificat SSL/TLS avec Certbot.
- Configurer Nginx comme reverse proxy HTTPS vers l'application Node.js.
- Écrire un script de vérification de l'état de sécurité du serveur.

### Durée estimée

3 à 4 heures

### Prérequis techniques

- Un serveur Ubuntu 22.04 accessible en SSH (VPS, VM locale ou Vagrant)
- Un nom de domaine pointant vers ce serveur (ou utilisation de
  l'adresse IP directement pour les parties sans SSL)
- OpenSSH installé sur votre machine locale
- Connaissances des modules 7 (permissions), 9 (utilisateurs),
  10 (réseau SSH), 15 (services systemd) et 18 parties 1 et 2

---

## Étape 1 : Audit initial et état des lieux

Avant de modifier quoi que ce soit, vous allez documenter l'état actuel
du serveur. Cette bonne pratique permet de comprendre ce qui existe et
d'évaluer les risques.

### 1.1 Connexion initiale

```bash
# Connexion SSH avec le compte root fourni par l'hébergeur
ssh root@votre-serveur-ip
```

Une fois connecté, prenez note de la version d'Ubuntu :

```bash
lsb_release -a
```

### 1.2 Audit de sécurité de l'existant

Exécutez et notez les résultats de chaque commande. Ces informations
vous permettront de mesurer l'amélioration à la fin du TP.

```bash
# Utilisateurs avec un shell valide (potentiels comptes actifs)
grep -v nologin /etc/passwd | grep -v false

# Groupes et membres
cat /etc/group | grep -v "^#"

# Services actifs (surface d'attaque actuelle)
systemctl list-units --type=service --state=active

# Ports en écoute sur toutes les interfaces
ss -tlnp

# État du pare-feu
ufw status

# Dernières connexions SSH réussies
last -n 20

# Tentatives de connexion échouées (signe d'attaques en cours)
grep "Failed password" /var/log/auth.log | tail -20

# Vérifier si des mises à jour sont disponibles
apt update -qq && apt list --upgradable 2>/dev/null | wc -l
```

**Questions de réflexion :**
- Combien de ports sont exposés sur l'interface publique (0.0.0.0) ?
- Y a-t-il des tentatives de connexion SSH en cours dans les logs ?
- Combien de mises à jour sont disponibles ?

---

## Étape 2 : Création des comptes et gestion des droits

Dans cette étape, vous allez créer le compte de déploiement qui
sera utilisé au quotidien, puis configurer les droits sudo
de façon restrictive.

### 2.1 Créer le compte de déploiement

```bash
# Créer l'utilisateur deploy
adduser deploy
# Choisir un mot de passe fort (>12 caractères, mixte)

# Ajouter au groupe sudo
usermod -aG sudo deploy

# Vérifier
id deploy
```

### 2.2 Configurer sudo de façon restrictive

L'utilisateur deploy n'a besoin de sudo que pour des opérations précises.
Créez un fichier sudoers dédié :

```bash
visudo -f /etc/sudoers.d/deploy
```

Saisissez les règles suivantes dans l'éditeur :

```
# deploy peut gérer nginx et les services app sans mot de passe
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl start nginx
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl stop nginx
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl reload nginx
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl start app
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl stop app
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart app
```

```bash
# Vérifier que le fichier est syntaxiquement correct
visudo -c -f /etc/sudoers.d/deploy
```

### 2.3 Tester le compte deploy

Depuis un **nouveau terminal** (ne fermez pas la session root) :

```bash
# Connexion avec le nouveau compte
ssh deploy@votre-serveur-ip
# Saisir le mot de passe

# Tester sudo
sudo systemctl status nginx
# Doit fonctionner sans erreur d'autorisation

# Tester qu'on ne peut pas tout faire
sudo apt install vim
# Doit demander le mot de passe ET échouer (non dans sudoers)
```

---

## Étape 3 : Sécurisation SSH

Cette étape est critique. Lisez-la entièrement avant de commencer,
et gardez votre session root ouverte jusqu'à la fin des tests.

### 3.1 Générer et déployer une clé SSH

**Sur votre machine locale** (nouveau terminal, pas sur le serveur) :

```bash
# Générer une paire de clés dédiée à ce serveur
ssh-keygen -t ed25519 -C "deploy-boutique" \
    -f ~/.ssh/id_ed25519_boutique

# Copier la clé publique vers le compte deploy
ssh-copy-id -i ~/.ssh/id_ed25519_boutique.pub \
    deploy@votre-serveur-ip
```

**Tester la connexion par clé :**

```bash
ssh -i ~/.ssh/id_ed25519_boutique deploy@votre-serveur-ip
# La connexion doit s'établir SANS demander de mot de passe
```

### 3.2 Durcir la configuration SSH

Revenez sur le serveur (session root ou deploy) :

```bash
# Sauvegarder la configuration originale
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.original

# Modifier la configuration
sudo nano /etc/ssh/sshd_config
```

Modifiez ou ajoutez ces directives :

```
PermitRootLogin no
PasswordAuthentication no
ChallengeResponseAuthentication no
PubkeyAuthentication yes
AuthorizedKeysFile .ssh/authorized_keys
MaxAuthTries 3
LoginGraceTime 20
```

```bash
# Valider la syntaxe
sudo sshd -t
# Aucune sortie = configuration valide

# Redémarrer SSH
sudo systemctl restart sshd
```

### 3.3 Vérification finale SSH

Depuis votre machine locale, dans un **nouveau terminal** :

```bash
# Test 1 : connexion par clé (doit réussir)
ssh -i ~/.ssh/id_ed25519_boutique deploy@votre-serveur-ip

# Test 2 : connexion root (doit échouer)
ssh root@votre-serveur-ip
# Attendu : Permission denied (publickey)

# Test 3 : connexion avec mot de passe (doit échouer)
ssh -o PubkeyAuthentication=no deploy@votre-serveur-ip
# Attendu : Permission denied (publickey)
```

Configurez votre fichier SSH local pour simplifier les connexions :

```bash
nano ~/.ssh/config
```

```
Host boutique-prod
    HostName votre-serveur-ip
    User deploy
    IdentityFile ~/.ssh/id_ed25519_boutique
    ServerAliveInterval 60
```

```bash
# Tester le raccourci
ssh boutique-prod
```

---

## Étape 4 : Pare-feu ufw

### 4.1 Configuration du pare-feu

Votre serveur héberge :
- Nginx (ports 80 et 443)
- L'application Node.js (port 3000 — interne uniquement)
- SSH (port 22)

```bash
# Réinitialiser ufw
sudo ufw --force reset

# Politiques par défaut
sudo ufw default deny incoming
sudo ufw default allow outgoing

# IMPORTANT : SSH en premier pour ne pas se couper la connexion
sudo ufw allow 22/tcp

# Trafic web
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Activer
sudo ufw enable

# Vérifier
sudo ufw status verbose
```

### 4.2 Vérifier l'isolation du port 3000

```bash
# Confirmer que le port 3000 n'est PAS dans les règles ufw
sudo ufw status | grep 3000
# Aucune sortie attendue

# Vérifier que Node.js n'écoute que sur localhost
sudo ss -tlnp | grep 3000
# Attendu : 127.0.0.1:3000 (et non 0.0.0.0:3000)
```

Si Node.js écoute sur `0.0.0.0:3000`, c'est un problème de
configuration applicative à corriger indépendamment d'ufw. L'application
doit être démarrée avec `HOST=127.0.0.1` ou l'équivalent dans son
framework.

---

## Étape 5 : HTTPS avec Certbot

### 5.1 Configuration Nginx préliminaire

Avant d'obtenir le certificat, Nginx doit reconnaître votre domaine :

```bash
sudo nano /etc/nginx/sites-available/boutique
```

```nginx
server {
    listen 80;
    server_name boutique-exemple.fr www.boutique-exemple.fr;

    root /var/www/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
# Activer et vérifier
sudo ln -sf /etc/nginx/sites-available/boutique \
    /etc/nginx/sites-enabled/boutique

# Désactiver la config par défaut si elle existe
sudo rm -f /etc/nginx/sites-enabled/default

sudo nginx -t
sudo systemctl reload nginx

# Tester l'accès HTTP
curl -I http://boutique-exemple.fr
# Attendu : HTTP/1.1 200 OK
```

### 5.2 Obtenir le certificat Let's Encrypt

```bash
# Installer Certbot
sudo snap install --classic certbot
sudo ln -sf /snap/bin/certbot /usr/bin/certbot

# Obtenir le certificat
sudo certbot --nginx \
    -d boutique-exemple.fr \
    -d www.boutique-exemple.fr

# Suivre les instructions interactives :
# - Saisir votre e-mail
# - Accepter les CGU
```

### 5.3 Configurer Nginx comme reverse proxy HTTPS

Une fois le certificat obtenu, modifiez la configuration pour faire
pointer le trafic HTTPS vers l'application Node.js :

```bash
sudo nano /etc/nginx/sites-available/boutique
```

Remplacez le contenu par :

```nginx
# Redirection HTTP → HTTPS
server {
    listen 80;
    server_name boutique-exemple.fr www.boutique-exemple.fr;
    return 301 https://$host$request_uri;
}

# Serveur HTTPS principal
server {
    listen 443 ssl;
    server_name boutique-exemple.fr www.boutique-exemple.fr;

    ssl_certificate
        /etc/letsencrypt/live/boutique-exemple.fr/fullchain.pem;
    ssl_certificate_key
        /etc/letsencrypt/live/boutique-exemple.fr/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # En-têtes de sécurité
    add_header Strict-Transport-Security
        "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    # Reverse proxy vers Node.js
    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For
            $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx

# Vérifier le HTTPS
curl -I https://boutique-exemple.fr
# Attendu : HTTP/2 200
```

### 5.4 Vérifier le renouvellement automatique

```bash
# État du timer Certbot
sudo systemctl status snap.certbot.renew.timer

# Simulation de renouvellement
sudo certbot renew --dry-run
# Attendu : "All simulated renewals succeeded"
```

---

## Étape 6 : Script de vérification de sécurité

Créez un script qui vérifie l'état de sécurité du serveur et
peut être utilisé comme outil de monitoring ou exécuté après
chaque modification.

```bash
nano /home/deploy/scripts/security-check.sh
```

```bash
#!/bin/bash
# security-check.sh
# Vérifie l'état de sécurité du serveur
# Usage : bash security-check.sh

set -uo pipefail

ERREURS=0
AVERTISSEMENTS=0

ok()   { echo "[OK]   $1"; }
warn() { echo "[WARN] $1"; AVERTISSEMENTS=$((AVERTISSEMENTS + 1)); }
fail() { echo "[FAIL] $1"; ERREURS=$((ERREURS + 1)); }

echo "======================================"
echo "  Vérification de sécurité du serveur"
echo "  $(date '+%Y-%m-%d %H:%M:%S')"
echo "======================================"
echo ""

# --- SSH ---
echo "-- Configuration SSH --"

ROOT_LOGIN=$(grep "^PermitRootLogin" \
    /etc/ssh/sshd_config | awk '{print $2}')
if [[ "$ROOT_LOGIN" == "no" ]]; then
    ok "PermitRootLogin est désactivé"
else
    fail "PermitRootLogin = $ROOT_LOGIN (devrait être 'no')"
fi

PASS_AUTH=$(grep "^PasswordAuthentication" \
    /etc/ssh/sshd_config | awk '{print $2}')
if [[ "$PASS_AUTH" == "no" ]]; then
    ok "Authentification par mot de passe SSH désactivée"
else
    fail "PasswordAuthentication = $PASS_AUTH (devrait être 'no')"
fi

echo ""

# --- Pare-feu ---
echo "-- Pare-feu ufw --"

UFW_STATUS=$(sudo ufw status | head -1)
if echo "$UFW_STATUS" | grep -q "active"; then
    ok "ufw est actif"
else
    fail "ufw est inactif"
fi

if sudo ufw status | grep -q "22/tcp.*ALLOW"; then
    ok "SSH (port 22) est autorisé"
else
    warn "Port SSH non trouvé dans les règles ufw"
fi

if sudo ufw status | grep -q "443/tcp.*ALLOW"; then
    ok "HTTPS (port 443) est autorisé"
else
    warn "Port HTTPS non trouvé dans les règles ufw"
fi

# Vérifier qu'aucun port de base de données n'est exposé
for PORT in 3306 5432 6379 27017; do
    if sudo ufw status | grep -q "${PORT}.*ALLOW IN.*Anywhere$"; then
        fail "Port $PORT exposé publiquement (base de données ?)"
    else
        ok "Port $PORT non exposé publiquement"
    fi
done

echo ""

# --- Certificats SSL ---
echo "-- Certificats SSL --"

if command -v certbot &>/dev/null; then
    ok "Certbot est installé"

    CERT_INFO=$(sudo certbot certificates 2>/dev/null)
    if echo "$CERT_INFO" | grep -q "VALID"; then
        ok "Certificat(s) valide(s) trouvé(s)"

        # Vérifier l'expiration
        JOURS=$(echo "$CERT_INFO" \
            | grep "VALID" \
            | grep -oP '\d+(?= day)' \
            | head -1)
        if [[ -n "$JOURS" && "$JOURS" -gt 14 ]]; then
            ok "Certificat valide encore $JOURS jour(s)"
        else
            warn "Certificat expire bientôt : $JOURS jour(s)"
        fi
    else
        fail "Aucun certificat valide trouvé"
    fi

    if sudo systemctl is-active --quiet \
            snap.certbot.renew.timer; then
        ok "Renouvellement automatique actif (timer systemd)"
    else
        warn "Timer de renouvellement Certbot inactif"
    fi
else
    warn "Certbot non installé"
fi

echo ""

# --- Mises à jour ---
echo "-- Mises à jour système --"

MAJ=$(apt list --upgradable 2>/dev/null | grep -c upgradable)
if [[ "$MAJ" -eq 0 ]]; then
    ok "Système à jour"
elif [[ "$MAJ" -lt 10 ]]; then
    warn "$MAJ mise(s) à jour disponible(s)"
else
    fail "$MAJ mises à jour disponibles (dont potentiellement sécurité)"
fi

echo ""

# --- Résumé ---
echo "======================================"
echo "  Résumé : $ERREURS erreur(s), $AVERTISSEMENTS avertissement(s)"
echo "======================================"

if [[ $ERREURS -gt 0 ]]; then
    exit 1
else
    exit 0
fi
```

```bash
chmod +x /home/deploy/scripts/security-check.sh

# Exécuter
bash /home/deploy/scripts/security-check.sh
```

---

## Correction du TP {collapsible="true"}

### Résultats attendus à chaque étape

**Étape 1 — Audit initial :**

Avant la sécurisation, vous devriez observer :
- `ss -tlnp` montre le port 22 sur `0.0.0.0:22` (SSH accessible en mot de passe)
- `ufw status` retourne "Status: inactive"
- La commande `last` peut montrer des connexions root récentes
- `grep "Failed password" /var/log/auth.log` peut retourner des centaines de lignes (bots)

**Étape 2 — Comptes :**

```bash
# Vérification : deploy appartient bien au groupe sudo
id deploy
# Attendu : uid=1001(deploy) gid=1001(deploy) groups=...,27(sudo)

# Vérification sudoers
sudo -l -U deploy
# Doit lister uniquement les commandes systemctl autorisées
```

**Étape 3 — SSH :**

```bash
# Tentative de connexion root
ssh root@votre-serveur
# Attendu : "Permission denied (publickey)"
# et non "Permission denied (publickey,password)"
# La différence : avec (publickey) seul, les mots de passe sont désactivés

# Vérification dans auth.log après une tentative
grep "authentication failure" /var/log/auth.log | tail -5
```

**Étape 4 — Pare-feu :**

```bash
# État final attendu
sudo ufw status numbered
# Status: active
# [ 1] 22/tcp      ALLOW IN   Anywhere
# [ 2] 80/tcp      ALLOW IN   Anywhere
# [ 3] 443/tcp     ALLOW IN   Anywhere

# Aucune règle pour 3000, 5432, 3306, 6379
```

**Étape 5 — HTTPS :**

```bash
# Vérification du grade SSL (si domaine public)
# Testez sur : https://www.ssllabs.com/ssltest/
# Un grade A est attendu avec la config Certbot par défaut

# Test local
curl -vI https://boutique-exemple.fr 2>&1 | grep -E \
    "SSL connection|cipher|protocol|HTTP/"
```

**Étape 6 — Script de vérification :**

Sur un serveur correctement configuré, le script doit retourner
0 erreur et 0 avertissement :

```
======================================
  Vérification de sécurité du serveur
  2025-03-15 14:30:00
======================================

-- Configuration SSH --
[OK]   PermitRootLogin est désactivé
[OK]   Authentification par mot de passe SSH désactivée

-- Pare-feu ufw --
[OK]   ufw est actif
[OK]   SSH (port 22) est autorisé
[OK]   HTTPS (port 443) est autorisé
[OK]   Port 3306 non exposé publiquement
[OK]   Port 5432 non exposé publiquement
[OK]   Port 6379 non exposé publiquement
[OK]   Port 27017 non exposé publiquement

-- Certificats SSL --
[OK]   Certbot est installé
[OK]   Certificat(s) valide(s) trouvé(s)
[OK]   Certificat valide encore 87 jour(s)
[OK]   Renouvellement automatique actif (timer systemd)

-- Mises à jour système --
[OK]   Système à jour

======================================
  Résumé : 0 erreur(s), 0 avertissement(s)
======================================
```

### Points communs d'erreur

**SSH ne répond plus après la modification de sshd_config :**
Restaurez la configuration originale depuis la session root ouverte :
```bash
sudo cp /etc/ssh/sshd_config.original /etc/ssh/sshd_config
sudo systemctl restart sshd
```

**Certbot échoue avec "Connection refused" :**
Le port 80 n'est pas ouvert dans ufw. Ajoutez la règle et relancez :
```bash
sudo ufw allow 80/tcp
sudo certbot --nginx -d boutique-exemple.fr
```

**Node.js écoute sur 0.0.0.0:3000 malgré ufw :**
ufw bloque l'accès depuis l'extérieur, mais il est préférable de
configurer l'application pour n'écouter que sur localhost. Dans
Node.js : `app.listen(3000, '127.0.0.1', ...)`. Avec une variable
d'environnement : `HOST=127.0.0.1 node server.js`.
