# Certificats SSL/TLS

## Introduction

Avez-vous déjà remarqué le petit cadenas dans la barre d'adresse de
votre navigateur ? Ce symbole signifie que la connexion entre votre
navigateur et le serveur est chiffrée. Sans ce chiffrement, tout ce
que vous envoyez — vos identifiants, vos données personnelles, vos
messages — transite sur le réseau en clair, lisible par quiconque
écouterait les communications.

Pendant longtemps, obtenir un certificat SSL/TLS coûtait plusieurs
centaines d'euros par an et nécessitait des démarches administratives
compliquées. Depuis 2016, Let's Encrypt a révolutionné le domaine en
proposant des certificats gratuits, automatisés et reconnus par tous
les navigateurs. Il n'y a plus aucune excuse pour déployer une
application sans HTTPS.

Cette partie vous explique comment les certificats fonctionnent, comment
en obtenir un avec Certbot, et comment les configurer sur Nginx.

---

### Comprendre SSL/TLS et les certificats

Comment votre navigateur sait-il qu'il parle bien au vrai site de votre
banque et non à un imposteur ? C'est le problème fondamental que résolvent
les certificats SSL/TLS.

**Le système de confiance**

TLS (Transport Layer Security, successeur de SSL) repose sur une
infrastructure de confiance hiérarchique. Des organisations appelées
"Autorités de Certification" (CA, Certificate Authority) délivrent
des certificats après avoir vérifié l'identité du demandeur. Votre
navigateur contient une liste de CA de confiance. Si votre site présente
un certificat signé par l'une de ces CA, le navigateur fait confiance
à votre identité.

Let's Encrypt est une CA à but non lucratif, reconnue par tous les
navigateurs modernes. Elle délivre des certificats gratuits et automatisés,
valables 90 jours (ce qui force un renouvellement régulier, rendant les
certificats révoqués rapidement obsolètes).

**Ce que garantit un certificat HTTPS :**

```mermaid
sequenceDiagram
    participant N as Navigateur
    participant S as Serveur
    participant CA as Let's Encrypt

    Note over CA: Autorité de certification
    Note over S: Possède un certificat signé par Let's Encrypt

    N->>S: Connexion HTTPS (TLS Handshake)
    S->>N: Voici mon certificat
    N->>CA: Ce certificat est-il valide ?
    CA->>N: Oui, je l'ai signé le [date]
    Note over N: Vérifie la date d'expiration,<br/>le nom de domaine
    N->>S: Connexion sécurisée établie
    Note over N,S: Tout le trafic est maintenant chiffré
```

**Vocabulaire essentiel :**

```
Certificat SSL/TLS :
  Fichier contenant la clé publique du serveur + informations
  d'identité (domaine, organisation) + signature de la CA.

Clé privée :
  Fichier à garder secret sur le serveur. Ne doit JAMAIS être
  partagé ni commité dans Git.

CSR (Certificate Signing Request) :
  Demande de certificat envoyée à la CA. Contient la clé publique
  et les informations du domaine. Certbot gère cela automatiquement.

Chaîne de certification :
  Votre certificat + les certificats intermédiaires qui relient
  votre certificat à la CA racine connue du navigateur.
```

**Comprendre la validation de domaine**

Let's Encrypt vérifie que vous contrôlez bien le domaine pour lequel
vous demandez un certificat. Il utilise deux méthodes principales :

```
Validation HTTP (--webroot ou --nginx) :
  Let's Encrypt place un fichier sur votre serveur web dans un
  répertoire spécifique. Let's Encrypt essaie ensuite d'accéder
  à ce fichier via HTTP. Si ça fonctionne, vous contrôlez le domaine.

  Exemple : http://monsite.fr/.well-known/acme-challenge/TOKEN

Validation DNS :
  Vous ajoutez un enregistrement TXT dans votre zone DNS.
  Plus complexe, mais permet les certificats wildcard (*.monsite.fr).
```

#### Exemple pratique {id="exemple-pratique-tls-concepts"}

Inspecter un certificat existant pour comprendre sa structure :

```bash
# Voir le certificat d'un site quelconque
echo | openssl s_client -connect example.com:443 2>/dev/null \
    | openssl x509 -text -noout | grep -E \
    "Subject:|Issuer:|Not Before:|Not After:|DNS:"
```

Résultat type :

```
        Issuer: C=US, O=Let's Encrypt, CN=R10
        Validity
            Not Before: Jan  1 12:00:00 2025 GMT
            Not After : Apr  1 12:00:00 2025 GMT
        Subject: CN=example.com
        DNS:example.com, DNS:www.example.com
```

On voit que le certificat est émis par Let's Encrypt (`R10` est
l'intermédiaire de Let's Encrypt), valable 90 jours, et couvre les
domaines `example.com` et `www.example.com`.

---

### Obtenir un certificat avec Certbot

Certbot est l'outil officiel de l'Electronic Frontier Foundation (EFF)
pour automatiser l'obtention et le renouvellement des certificats Let's
Encrypt. Il s'intègre directement avec Nginx et Apache.

**Prérequis indispensables :**
- Un nom de domaine pointant vers votre serveur (enregistrement DNS A).
- Le port 80 accessible depuis internet (pour la validation de domaine).
- Nginx installé et configuré avec un virtual host pour votre domaine.

**Installation de Certbot :**

```bash
# Installer snap (si pas déjà présent)
sudo apt install -y snapd

# Installer Certbot via snap (méthode recommandée par l'EFF)
sudo snap install --classic certbot

# Créer le lien symbolique pour la commande certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot

# Vérifier l'installation
certbot --version
# Résultat attendu : certbot 2.x.x
```

**Configuration Nginx préalable**

Avant de lancer Certbot, Nginx doit être configuré pour votre domaine.
Voici une configuration minimale pour un domaine :

```nginx
# /etc/nginx/sites-available/monapp
server {
    listen 80;
    server_name monapp.fr www.monapp.fr;

    root /var/www/monapp;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
# Activer le site
sudo ln -s /etc/nginx/sites-available/monapp \
    /etc/nginx/sites-enabled/

# Vérifier la syntaxe
sudo nginx -t

# Recharger Nginx
sudo systemctl reload nginx
```

**Obtenir le certificat :**

```bash
# Mode automatique : Certbot modifie lui-même la config Nginx
# et gère la validation de domaine
sudo certbot --nginx -d monapp.fr -d www.monapp.fr

# Certbot pose quelques questions :
# - Votre e-mail (pour les alertes d'expiration)
# - Acceptation des conditions d'utilisation
# - Partage de l'e-mail avec l'EFF (optionnel)
```

Après exécution, Certbot a modifié votre configuration Nginx pour
activer HTTPS et rediriger HTTP vers HTTPS. Voici ce que la
configuration ressemble après la modification automatique :

```nginx
# /etc/nginx/sites-available/monapp (après Certbot)
server {
    listen 80;
    server_name monapp.fr www.monapp.fr;

    # Redirection HTTP vers HTTPS (ajouté par Certbot)
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name monapp.fr www.monapp.fr;

    # Chemins des certificats (ajoutés par Certbot)
    ssl_certificate /etc/letsencrypt/live/monapp.fr/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/monapp.fr/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    root /var/www/monapp;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

**Structure des fichiers générés par Certbot :**

```
/etc/letsencrypt/
├── live/
│   └── monapp.fr/
│       ├── cert.pem         → Votre certificat uniquement
│       ├── chain.pem        → Certificats intermédiaires
│       ├── fullchain.pem    → cert.pem + chain.pem (à utiliser)
│       └── privkey.pem      → Clé privée (protégée, accès root)
├── archive/
│   └── monapp.fr/           → Historique des certificats
└── renewal/
    └── monapp.fr.conf       → Config de renouvellement automatique
```

<warning>
Le fichier privkey.pem ne doit jamais être copié dans un dépôt Git,
même privé. Ne l'incluez jamais dans une archive ou un backup non
chiffré. Seul le processus Nginx en a besoin.
</warning>

**Configurer Nginx comme reverse proxy HTTPS**

Dans le cas d'une application Node.js ou d'une API, Nginx joue le
rôle de reverse proxy : il reçoit les requêtes HTTPS et les transmet
à l'application en HTTP local.

```nginx
# /etc/nginx/sites-available/api
server {
    listen 80;
    server_name api.monapp.fr;
    # Redirection HTTPS (géré par Certbot)
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name api.monapp.fr;

    ssl_certificate /etc/letsencrypt/live/api.monapp.fr/fullchain.pem;
    ssl_certificate_key \
        /etc/letsencrypt/live/api.monapp.fr/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # En-têtes de sécurité
    add_header Strict-Transport-Security \
        "max-age=31536000; includeSubDomains" always;
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        # Transmission à l'application Node.js locale
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;

        # En-têtes pour que l'application connaisse
        # l'IP et le protocole d'origine
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        # Support des WebSockets si nécessaire
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_cache_bypass $http_upgrade;
    }
}
```

```bash
# Appliquer la configuration
sudo nginx -t && sudo systemctl reload nginx
```

**Diagramme : architecture HTTPS avec Nginx reverse proxy**

```mermaid
graph TD
    U[Utilisateur<br/>navigateur] -->|HTTPS :443| N[Nginx]
    U -->|HTTP :80 → redirect 301| N
    N -->|HTTP :3000<br/>réseau local| A[Application<br/>Node.js]
    N -->|lit| C[/etc/letsencrypt/<br/>certificats]
    A -->|connexion locale| D[PostgreSQL<br/>:5432]

    style U fill:#ddf,stroke:#66a
    style N fill:#ffd,stroke:#aa0
    style A fill:#dfd,stroke:#0a0
    style C fill:#fdd,stroke:#a00
    style D fill:#eee,stroke:#999
```

#### Exemple pratique {id="exemple-pratique-certbot"}

Vérifier l'état de vos certificats et simuler un renouvellement :

```bash
# Lister tous les certificats gérés par Certbot
sudo certbot certificates

# Résultat type :
# Found the following certs:
#   Certificate Name: monapp.fr
#     Domains: monapp.fr www.monapp.fr
#     Expiry Date: 2025-04-01 (VALID: 89 days)
#     Certificate Path: /etc/letsencrypt/live/monapp.fr/fullchain.pem
#     Private Key Path: /etc/letsencrypt/live/monapp.fr/privkey.pem

# Simuler un renouvellement (dry-run) sans toucher aux certificats
sudo certbot renew --dry-run

# Résultat attendu :
# Congratulations, all simulated renewals succeeded:
#   /etc/letsencrypt/live/monapp.fr/fullchain.pem (success)
```

#### Exercice 1

Vous avez un serveur avec les domaines `monportfolio.fr` et
`www.monportfolio.fr` qui pointent vers votre serveur. Nginx est
installé mais n'a pas encore de configuration pour ce domaine.

Écrivez dans l'ordre toutes les commandes nécessaires pour :
1. Créer et activer la configuration Nginx pour votre domaine.
2. Obtenir un certificat Let's Encrypt pour les deux domaines.
3. Vérifier que le certificat est bien installé.

##### Correction exercice 1 {collapsible="true"}

**Étape 1 — Configuration Nginx initiale**

```bash
# Créer la configuration du site
sudo nano /etc/nginx/sites-available/portfolio
```

```nginx
server {
    listen 80;
    server_name monportfolio.fr www.monportfolio.fr;

    root /var/www/portfolio;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
# Créer le répertoire web
sudo mkdir -p /var/www/portfolio
echo "<h1>Portfolio</h1>" | sudo tee /var/www/portfolio/index.html

# Activer le site
sudo ln -s /etc/nginx/sites-available/portfolio \
    /etc/nginx/sites-enabled/

# Vérifier et recharger Nginx
sudo nginx -t
sudo systemctl reload nginx
```

**Étape 2 — Obtenir le certificat**

```bash
sudo certbot --nginx \
    -d monportfolio.fr \
    -d www.monportfolio.fr
```

**Étape 3 — Vérifications**

```bash
# Lister les certificats
sudo certbot certificates

# Tester le renouvellement
sudo certbot renew --dry-run

# Vérifier que HTTPS répond
curl -I https://monportfolio.fr
# En-tête attendu : HTTP/2 200

# Vérifier la redirection HTTP → HTTPS
curl -I http://monportfolio.fr
# En-tête attendu : HTTP/1.1 301 Moved Permanently
# Location: https://monportfolio.fr/
```

---

### Renouvellement automatique des certificats

Les certificats Let's Encrypt expirent après 90 jours. Certbot installe
automatiquement un timer systemd (ou une tâche cron) qui renouvelle les
certificats deux fois par jour. Cette fréquence est volontairement haute :
le renouvellement n'est effectif que si le certificat expire dans moins
de 30 jours, mais des vérifications fréquentes garantissent qu'on ne
passe jamais à côté.

**Vérifier que le renouvellement automatique est en place :**

```bash
# Via systemd (méthode moderne)
sudo systemctl status snap.certbot.renew.timer
# Doit être "active (waiting)"

sudo systemctl list-timers | grep certbot
# Montre la prochaine exécution

# Via cron (méthode alternative)
sudo crontab -l | grep certbot
# Ou
cat /etc/cron.d/certbot 2>/dev/null
```

**Tester le renouvellement automatique :**

```bash
# Simulation complète
sudo certbot renew --dry-run

# Si tout va bien :
# Congratulations, all simulated renewals succeeded
```

**Que se passe-t-il lors d'un renouvellement ?**

```mermaid
sequenceDiagram
    participant T as Timer systemd<br/>(2x par jour)
    participant C as Certbot
    participant LE as Let's Encrypt
    participant N as Nginx

    T->>C: Déclencher la vérification
    C->>C: Certificat expire dans < 30 jours ?

    alt Renouvellement nécessaire
        C->>LE: Demande de nouveau certificat
        LE->>C: Défi de validation
        C->>LE: Réponse au défi
        LE->>C: Nouveau certificat émis
        C->>C: Enregistrer dans /etc/letsencrypt/live/
        C->>N: sudo systemctl reload nginx
        Note over N: Charge les nouveaux certificats<br/>sans interrompre les connexions
    else Renouvellement non nécessaire
        C->>C: Aucune action
    end
```

**Hooks de déploiement**

Certbot permet d'exécuter des scripts avant et après le renouvellement.
C'est utile pour notifier d'autres services ou effectuer des actions
spécifiques.

```bash
# Les hooks sont des scripts placés dans ces répertoires :
ls /etc/letsencrypt/renewal-hooks/
# pre/    → exécutés avant le renouvellement
# deploy/ → exécutés après un renouvellement réussi
# post/   → exécutés après la tentative (succès ou échec)
```

```bash
# Créer un hook de déploiement pour recharger Nginx
sudo nano /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

```bash
#!/bin/bash
# Recharger Nginx après renouvellement du certificat
systemctl reload nginx
```

```bash
sudo chmod +x \
    /etc/letsencrypt/renewal-hooks/deploy/reload-nginx.sh
```

**Tester manuellement le renouvellement d'un certificat spécifique :**

```bash
# Forcer le renouvellement même si le certificat n'expire
# pas encore (utile pour les tests)
sudo certbot renew --force-renewal --cert-name monapp.fr

# Révoquer un certificat (en cas de compromission de la clé privée)
sudo certbot revoke --cert-path \
    /etc/letsencrypt/live/monapp.fr/cert.pem
```

<note>
Évitez d'utiliser --force-renewal en production sans raison valable.
Let's Encrypt impose des limites de taux (5 certificats pour le même
domaine par semaine). L'utiliser trop souvent peut vous bloquer
temporairement.
</note>

**Surveiller l'expiration des certificats :**

Même avec le renouvellement automatique, il est judicieux de surveiller
l'expiration. Voici un script de monitoring simple :

```bash
#!/bin/bash
# check-cert.sh
# Vérifie l'expiration d'un certificat et alerte si < 14 jours
# Usage : ./check-cert.sh monapp.fr

DOMAIN="${1:-}"
SEUIL_JOURS=14

if [[ -z "$DOMAIN" ]]; then
    echo "Usage : $0 <domaine>"
    exit 1
fi

# Obtenir la date d'expiration via openssl
EXPIRY=$(echo | openssl s_client \
    -connect "${DOMAIN}:443" \
    -servername "$DOMAIN" 2>/dev/null \
    | openssl x509 -noout -enddate 2>/dev/null \
    | cut -d= -f2)

if [[ -z "$EXPIRY" ]]; then
    echo "ERREUR: Impossible de vérifier le certificat de $DOMAIN"
    exit 2
fi

# Calculer le nombre de jours restants
EXPIRY_EPOCH=$(date -d "$EXPIRY" +%s)
NOW_EPOCH=$(date +%s)
JOURS_RESTANTS=$(( (EXPIRY_EPOCH - NOW_EPOCH) / 86400 ))

echo "Certificat $DOMAIN expire dans $JOURS_RESTANTS jours ($EXPIRY)"

if [[ $JOURS_RESTANTS -lt $SEUIL_JOURS ]]; then
    echo "ALERTE: Moins de $SEUIL_JOURS jours avant expiration !"
    exit 1
fi
```

```bash
# Utilisation
chmod +x check-cert.sh
./check-cert.sh monapp.fr

# Intégrer dans une crontab pour une alerte hebdomadaire
# 0 8 * * 1 /home/deploy/scripts/check-cert.sh monapp.fr \
#   | mail -s "État certificat SSL" admin@monapp.fr
```

#### Exercice 2

Vous gérez un serveur qui héberge trois applications :
- `www.monapp.fr` (site vitrine statique)
- `api.monapp.fr` (API Node.js sur le port 3000)
- `admin.monapp.fr` (interface d'administration sur le port 4000,
  accessible uniquement depuis l'IP `89.200.50.10`)

Pour chaque domaine, vous avez déjà obtenu un certificat Certbot.
Rédigez les blocs de configuration Nginx complets pour ces trois
serveurs, en incluant les redirections HTTP → HTTPS et les bonnes
pratiques de sécurité.

##### Correction exercice 2 {collapsible="true"}

```nginx
# /etc/nginx/sites-available/monapp-complet

# =========================================
# Site vitrine : www.monapp.fr
# =========================================
server {
    listen 80;
    server_name monapp.fr www.monapp.fr;
    return 301 https://www.monapp.fr$request_uri;
}

server {
    listen 443 ssl;
    server_name monapp.fr;
    ssl_certificate \
        /etc/letsencrypt/live/monapp.fr/fullchain.pem;
    ssl_certificate_key \
        /etc/letsencrypt/live/monapp.fr/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # Canonicaliser vers www
    return 301 https://www.monapp.fr$request_uri;
}

server {
    listen 443 ssl;
    server_name www.monapp.fr;

    ssl_certificate \
        /etc/letsencrypt/live/monapp.fr/fullchain.pem;
    ssl_certificate_key \
        /etc/letsencrypt/live/monapp.fr/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    add_header Strict-Transport-Security \
        "max-age=31536000; includeSubDomains" always;

    root /var/www/monapp;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}

# =========================================
# API Node.js : api.monapp.fr
# =========================================
server {
    listen 80;
    server_name api.monapp.fr;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name api.monapp.fr;

    ssl_certificate \
        /etc/letsencrypt/live/api.monapp.fr/fullchain.pem;
    ssl_certificate_key \
        /etc/letsencrypt/live/api.monapp.fr/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    add_header Strict-Transport-Security \
        "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For \
            $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}

# =========================================
# Admin : admin.monapp.fr (accès restreint)
# =========================================
server {
    listen 80;
    server_name admin.monapp.fr;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    server_name admin.monapp.fr;

    ssl_certificate \
        /etc/letsencrypt/live/admin.monapp.fr/fullchain.pem;
    ssl_certificate_key \
        /etc/letsencrypt/live/admin.monapp.fr/privkey.pem;
    include /etc/letsencrypt/options-ssl-nginx.conf;
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

    # Restriction par IP
    allow 89.200.50.10;
    deny all;

    add_header Strict-Transport-Security \
        "max-age=31536000" always;

    location / {
        proxy_pass http://localhost:4000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For \
            $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

**Points importants de cette configuration :**

La directive `allow 89.200.50.10; deny all;` dans le bloc `server`
applique le filtrage à toutes les `location` du domaine, y compris
les requêtes HTTPS. Même si quelqu'un accède au domaine depuis une
autre IP, Nginx répond avec une erreur 403.

La redirection de `monapp.fr` vers `www.monapp.fr` permet de ne
gérer qu'une seule URL canonique, ce qui est important pour le
référencement et la cohérence des liens.

---

## Exercice final

Vous prenez en charge le serveur d'un client qui a un problème de
sécurité : son certificat SSL a expiré il y a 3 jours (le renouvellement
automatique a échoué car le port 80 était bloqué par ufw). En plus de
ça, vous découvrez que l'application est accessible en HTTP non chiffré
sur le port 8080 directement depuis internet.

Rédigez un plan d'intervention en commandes Bash commentées pour :
1. Diagnostiquer l'état actuel (certificats, pare-feu, Nginx).
2. Corriger le pare-feu pour permettre le renouvellement.
3. Renouveler le certificat.
4. Vérifier et corriger la configuration Nginx pour fermer le port 8080
   public et n'exposer l'application que via HTTPS.
5. S'assurer que le renouvellement automatique fonctionnera à l'avenir.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# intervention-ssl.sh
# Plan d'intervention commenté pour corriger un certificat expiré

# =====================================================
# PHASE 1 : DIAGNOSTIC
# =====================================================

echo "=== ÉTAT DES CERTIFICATS ==="
# Lister tous les certificats et leurs dates d'expiration
sudo certbot certificates

echo ""
echo "=== ÉTAT DU PARE-FEU ==="
# Vérifier les règles ufw
sudo ufw status numbered

echo ""
echo "=== ÉTAT DE NGINX ==="
# Vérifier que Nginx fonctionne
sudo systemctl status nginx --no-pager
# Vérifier la syntaxe de la configuration
sudo nginx -t

echo ""
echo "=== PORTS EN ÉCOUTE ==="
# Identifier tous les ports exposés
sudo ss -tlnp
# Chercher spécifiquement le port 8080
sudo ss -tlnp | grep 8080

echo ""
echo "=== TEST CONNECTIVITÉ HTTPS ==="
# Tester si HTTPS répond (va échouer avec un certificat expiré)
curl -k -I https://localhost 2>&1 | head -5
# Le -k ignore les erreurs de certificat pour le diagnostic

# =====================================================
# PHASE 2 : CORRIGER LE PARE-FEU
# =====================================================

echo ""
echo "=== CORRECTION PARE-FEU ==="
# Autoriser le port 80 pour la validation Let's Encrypt
# C'est indispensable : Certbot doit pouvoir répondre au défi HTTP
sudo ufw allow 80/tcp
sudo ufw status | grep 80

# Le port 8080 ne doit PAS être autorisé dans ufw
# Si une règle existe pour 8080, la supprimer
sudo ufw delete allow 8080/tcp 2>/dev/null || true

# =====================================================
# PHASE 3 : RENOUVELER LE CERTIFICAT
# =====================================================

echo ""
echo "=== RENOUVELLEMENT DU CERTIFICAT ==="
# D'abord une simulation pour s'assurer que ça va fonctionner
sudo certbot renew --dry-run
# Si dry-run passe, forcer le renouvellement car le certificat
# est déjà expiré (le check de 30 jours ne s'applique plus)
sudo certbot renew --force-renewal

# Vérifier que les nouveaux certificats sont en place
sudo certbot certificates

# Recharger Nginx avec les nouveaux certificats
sudo systemctl reload nginx

# =====================================================
# PHASE 4 : CORRIGER LA CONFIGURATION NGINX
# =====================================================

echo ""
echo "=== VÉRIFICATION CONFIGURATION NGINX ==="
# Chercher les configurations qui exposent le port 8080
grep -r "listen 8080" /etc/nginx/sites-enabled/

# Si trouvé, éditer le fichier concerné pour supprimer
# ou commenter le bloc qui écoute sur 8080
# Exemple : si le fichier est /etc/nginx/sites-enabled/monapp
# sudo nano /etc/nginx/sites-enabled/monapp
# Chercher "listen 8080" et supprimer ce bloc server

# S'assurer que l'application interne n'est accessible
# qu'en interne (proxy_pass vers localhost:8080 depuis le
# bloc HTTPS, sans exposer 8080 directement)

# Vérifier la config après modification
sudo nginx -t
sudo systemctl reload nginx

# =====================================================
# PHASE 5 : VÉRIFIER LE RENOUVELLEMENT AUTOMATIQUE
# =====================================================

echo ""
echo "=== RENOUVELLEMENT AUTOMATIQUE ==="
# Vérifier que le timer systemd de Certbot est actif
sudo systemctl status snap.certbot.renew.timer --no-pager

# Activer le timer s'il est inactif
sudo systemctl enable --now snap.certbot.renew.timer

# Simulation finale pour confirmer que tout est en ordre
sudo certbot renew --dry-run

echo ""
echo "=== RÉSUMÉ FINAL ==="
echo "Certificats :"
sudo certbot certificates | grep -E "Name:|Expiry"
echo ""
echo "Pare-feu :"
sudo ufw status numbered
echo ""
echo "Ports en écoute :"
sudo ss -tlnp | grep -E ':80|:443|:8080'
```

**Points clés de l'intervention :**

La cause racine du problème est l'absence du port 80 dans ufw. La
validation de domaine HTTP de Let's Encrypt nécessite que le port 80
soit accessible depuis internet, même si tout le trafic applicatif
passe ensuite par HTTPS (port 443).

Concernant le port 8080 public : il ne doit pas apparaître dans
`ufw status`. S'il y avait une règle `ufw allow 8080`, il faut la
supprimer. L'application peut tout à fait écouter sur `localhost:8080`
— ce qui est correct pour un reverse proxy — mais ce port ne doit pas
être accessible depuis internet. C'est Nginx qui fait le pont entre
le port 443 public et le port 8080 interne.

---

## Conclusion de la partie

HTTPS n'est plus une option depuis que les navigateurs modernes affichent
des avertissements de sécurité sur les sites non chiffrés, et que
Google pénalise le référencement des sites HTTP. Let's Encrypt et Certbot
ont supprimé les deux obstacles historiques à son adoption : le coût et
la complexité.

Ce que vous venez d'apprendre — obtenir un certificat, configurer Nginx
comme reverse proxy HTTPS, mettre en place le renouvellement automatique —
est suffisant pour déployer des applications web dans des conditions
conformes aux standards professionnels actuels.

La sécurité est un domaine en évolution constante. Les pratiques vues
dans ce module constituent un socle solide, mais il existe de nombreuses
améliorations possibles : les en-têtes de sécurité HTTP avancés (CSP,
HSTS preloading), la rotation automatique des clés SSH, les outils de
détection d'intrusion comme Fail2ban, ou les audits réguliers de
configuration. Ces sujets feront l'objet de votre propre approfondissement
au fil de votre pratique professionnelle.
