# TP : Administration des accès d'un serveur de déploiement

## Introduction

### Contexte du TP

Vous venez d'être recruté dans une startup en pleine croissance en
tant que développeur avec des responsabilités DevOps. L'équipe
technique compte cinq personnes et la société a récemment acquis
un VPS (Virtual Private Server) pour héberger ses applications.

Le problème : jusqu'à présent, tout le monde se connectait avec
le même compte root partagé. Le mot de passe était noté dans un
fichier Notion "accessible à tous". La dernière semaine, une mauvaise
manipulation a supprimé des fichiers de logs importants. Personne
ne sait qui a fait quoi.

Le directeur technique vous confie la mission de remettre de l'ordre.
Voici la configuration cible à mettre en place :

**L'équipe :**

- `alice` — Lead développeuse, responsable de la sécurité du serveur
- `bob` — Développeur backend
- `carol` — Développeuse frontend
- `ci_runner` — Agent de déploiement automatique (pas un humain)
- `www-app` — Compte de service pour l'application web

**Les applications :**

- `/var/www/blog` — Blog public (accessible à `bob`, `carol`,
  `ci_runner`, `www-app`)
- `/var/www/api` — API backend sensible (accessible uniquement à
  `bob`, `ci_runner`, `www-app`)

**Les services à gérer :**

- Nginx (reverse proxy)
- Une application Node.js appelée `myapp`

### Objectifs du TP

1. Créer et configurer les comptes utilisateurs et groupes selon
   le cahier des charges
2. Mettre en place les répertoires applicatifs avec les bonnes
   permissions
3. Configurer `sudo` avec des droits granulaires par profil
4. Sécuriser l'accès SSH en désactivant la connexion root directe
5. Produire un rapport d'audit automatisé de la configuration

### Durée estimée

2 à 3 heures

### Prérequis techniques

- Un système Linux (Ubuntu 20.04 ou 22.04 recommandé)
- Accès à un compte avec droits sudo
- Modules 7, 8 et 9 (parties 1, 2 et 3) du cours terminés
- Connaissances de base en scripting Bash (module 14)

---

## Étape 1 : Analyse et préparation

### 1.1 État des lieux du système

Avant de modifier quoi que ce soit, documentez l'état initial.
Créez un fichier `rapport_initial.txt` contenant :

```bash
# Créer le répertoire de travail pour ce TP
mkdir -p ~/tp-module09
cd ~/tp-module09

# Produire le rapport initial
{
    echo "=== RAPPORT INITIAL - $(date) ==="
    echo ""
    echo "--- Utilisateurs humains (UID >= 1000) ---"
    awk -F: '$3 >= 1000 && $3 < 65534 {
        print $1, "uid="$3, "shell="$7
    }' /etc/passwd

    echo ""
    echo "--- Groupes existants ---"
    cut -d: -f1,3 /etc/group | sort -t: -k2 -n

    echo ""
    echo "--- Utilisateurs connectés ---"
    w

    echo ""
    echo "--- Droits sudo actuels ---"
    sudo cat /etc/sudoers | grep -v "^#" | grep -v "^$"

} > rapport_initial.txt

cat rapport_initial.txt
```

### 1.2 Conception de la matrice des accès

Avant d'exécuter des commandes, complétez ce tableau sur papier ou
dans un fichier texte. Cela vous évitera des erreurs lors de la
mise en place.

Créez un fichier `matrice_acces.txt` décrivant :

- Les groupes que vous allez créer et leur rôle
- Quel utilisateur appartient à quel groupe
- Quels droits sudo vous allez accorder à chaque profil
- Les permissions des répertoires applicatifs

Voici un exemple de structure attendue :

```
GROUPES :
- blog-team    : alice, bob, carol, ci_runner, www-app
- api-team     : alice, bob, ci_runner, www-app
- deployers    : alice, ci_runner

SUDO :
- alice        : accès complet (sudoers)
- bob, carol   : systemctl status/logs uniquement
- ci_runner    : restart nginx, myapp sans mot de passe
- www-app      : aucun droit sudo
```

---

## Étape 2 : Création des utilisateurs et groupes

### 2.1 Créer les groupes

Créez tous les groupes nécessaires selon votre matrice d'accès.
Utilisez des GID explicites pour faciliter la reproductibilité
(par exemple : 2001 pour blog-team, 2002 pour api-team, etc.).

Vérifiez chaque création avec `grep` dans `/etc/group`.

### 2.2 Créer les comptes utilisateurs

Créez les cinq comptes en respectant ces règles :

- `alice`, `bob`, `carol` : comptes humains avec home et shell bash
- `ci_runner` : compte de service système avec shell bash
  (il a besoin de bash pour exécuter des scripts)
- `www-app` : compte de service avec `/usr/sbin/nologin`
  (il tourne en arrière-plan, jamais de connexion interactive)

Pour chaque compte humain, définissez un mot de passe temporaire
et forcez son renouvellement à la première connexion.

### 2.3 Assigner les groupes

Ajoutez chaque utilisateur aux bons groupes selon votre matrice.
N'oubliez pas l'option `-a` avec `-G` pour ne pas écraser les
groupes existants.

Vérifiez avec `id nom_utilisateur` pour chaque compte.

---

## Étape 3 : Configuration des répertoires applicatifs

### 3.1 Créer la structure de répertoires

```bash
# Structure à créer
/var/www/
├── blog/
│   ├── public/     # Fichiers statiques publics
│   └── logs/       # Logs du blog (écriture www-app uniquement)
└── api/
    ├── src/        # Code source
    └── logs/       # Logs de l'API (écriture www-app uniquement)
```

### 3.2 Configurer les permissions

Appliquez les règles suivantes :

- Le répertoire `blog` et ses sous-dossiers doivent être accessibles
  à tous les membres de `blog-team` en lecture et écriture
- Le répertoire `api` et ses sous-dossiers ne doivent être
  accessibles qu'aux membres de `api-team`
- Les répertoires `logs` ne doivent être accessibles en écriture
  qu'à `www-app`, mais lisibles par les membres de l'équipe
- Activez le setgid sur les répertoires partagés pour garantir
  l'héritage de groupe

### 3.3 Vérifier les permissions

Pour chaque répertoire, vérifiez avec `ls -la` que les permissions
correspondent aux règles. Simulez la création d'un fichier avec
différents utilisateurs pour confirmer le comportement :

```bash
# Test avec l'utilisateur bob
sudo -u bob touch /var/www/blog/public/test.txt
ls -la /var/www/blog/public/

# Tester qu'un accès non autorisé échoue
sudo -u carol touch /var/www/api/src/test.txt  # Doit échouer
```

---

## Étape 4 : Configuration de sudo

### 4.1 Règles pour alice (lead technique)

`alice` doit avoir un accès complet à sudo. Créez un fichier
`/etc/sudoers.d/alice-admin`.

### 4.2 Règles pour bob et carol (développeurs)

`bob` et `carol` doivent pouvoir :

- Consulter le statut de tous les services systemctl
- Lire les journaux avec journalctl
- Rien d'autre

Créez un fichier `/etc/sudoers.d/dev-readonly`.

### 4.3 Règles pour ci_runner (agent CI/CD)

`ci_runner` doit pouvoir, **sans mot de passe** :

- Démarrer, arrêter, relancer `nginx` et `myapp`
- Tester la configuration Nginx (`nginx -t`)
- Recharger Nginx (`nginx -s reload`)
- Exécuter `docker compose up`, `docker compose down`,
  `docker compose pull`

Créez un fichier `/etc/sudoers.d/ci-runner`.

### 4.4 Validation de la configuration

```bash
# Valider tous les fichiers sudoers
sudo visudo -c

# Vérifier les droits de chaque profil
for user in alice bob carol ci_runner; do
    echo "=== $user ==="
    sudo -l -U "$user"
    echo ""
done
```

---

## Étape 5 : Sécurisation SSH et rapport final

### 5.1 Désactiver la connexion SSH en root

Modifiez `/etc/ssh/sshd_config` pour interdire la connexion directe
en tant que root. Rechargez le service SSH.

<warning>
Assurez-vous qu'au moins un compte avec droits sudo est opérationnel
avant de désactiver la connexion root SSH. Autrement, vous risquez
de vous retrouver sans accès administrateur au serveur.
</warning>

```bash
# Vérifier la configuration avant de recharger
sudo sshd -t

# Recharger (sans couper les connexions actives)
sudo systemctl reload sshd

# Vérifier la directive
grep "PermitRootLogin" /etc/ssh/sshd_config
```

### 5.2 Produire le rapport final

Créez un script `audit_final.sh` qui génère un rapport complet :

```bash
#!/bin/bash
# audit_final.sh - Rapport de configuration post-setup

set -euo pipefail

OUTPUT="rapport_final_$(date +%Y%m%d_%H%M%S).txt"

{
    echo "=== RAPPORT D'AUDIT - $(date) ==="
    echo ""

    echo "--- Utilisateurs créés ---"
    # À compléter : afficher les utilisateurs alice, bob, carol,
    # ci_runner, www-app avec leur UID et shell

    echo ""
    echo "--- Groupes et membres ---"
    # À compléter : afficher le contenu des groupes blog-team,
    # api-team

    echo ""
    echo "--- Permissions des répertoires ---"
    # À compléter : ls -la de /var/www/blog et /var/www/api

    echo ""
    echo "--- Configuration sudo ---"
    # À compléter : résumé des droits de chaque utilisateur

    echo ""
    echo "--- Configuration SSH ---"
    # À compléter : vérifier PermitRootLogin

} | tee "$OUTPUT"

echo ""
echo "Rapport sauvegardé dans $OUTPUT"
```

Complétez et exécutez ce script.

---

## Correction du TP {collapsible="true"}

### Étape 1 — État des lieux

```bash
mkdir -p ~/tp-module09
cd ~/tp-module09

{
    echo "=== RAPPORT INITIAL - $(date) ==="
    echo ""
    echo "--- Utilisateurs humains (UID >= 1000) ---"
    awk -F: '$3 >= 1000 && $3 < 65534 {
        print $1, "uid="$3, "shell="$7
    }' /etc/passwd

    echo ""
    echo "--- Groupes existants ---"
    cut -d: -f1,3 /etc/group | sort -t: -k2 -n

    echo ""
    echo "--- Utilisateurs connectés ---"
    w

    echo ""
    echo "--- Droits sudo actuels (fichier principal) ---"
    sudo grep -v "^#\|^$" /etc/sudoers

} > rapport_initial.txt

cat rapport_initial.txt
```

### Étape 2 — Utilisateurs et groupes

```bash
#!/bin/bash
# setup_users_groups.sh
set -euo pipefail

# --- Création des groupes ---
sudo groupadd --gid 2001 blog-team 2>/dev/null || \
    echo "blog-team existe déjà"

sudo groupadd --gid 2002 api-team 2>/dev/null || \
    echo "api-team existe déjà"

echo "Groupes créés."
grep -E "^(blog-team|api-team):" /etc/group

# --- Création des utilisateurs humains ---
for user in alice bob carol; do
    sudo useradd \
        --create-home \
        --shell /bin/bash \
        --comment "Développeur $user" \
        "$user" 2>/dev/null || echo "$user existe déjà"

    # Mot de passe temporaire (à remplacer en vrai)
    echo "$user:TempPass2024!" | sudo chpasswd

    # Forcer le changement à la première connexion
    sudo passwd --expire "$user"
done

# --- Agent CI/CD ---
sudo useradd \
    --system \
    --create-home \
    --home-dir /opt/ci_runner \
    --shell /bin/bash \
    --comment "Agent CI/CD" \
    ci_runner 2>/dev/null || echo "ci_runner existe déjà"

# --- Compte de service web ---
sudo useradd \
    --system \
    --no-create-home \
    --shell /usr/sbin/nologin \
    --comment "Service application web" \
    www-app 2>/dev/null || echo "www-app existe déjà"

# --- Assignation des groupes ---
# alice : accès aux deux applications + groupe sudo
sudo usermod -aG blog-team,api-team,sudo alice

# bob : backend uniquement
sudo usermod -aG blog-team,api-team bob

# carol : frontend = blog uniquement
sudo usermod -aG blog-team carol

# ci_runner : les deux applications (déploiement)
sudo usermod -aG blog-team,api-team ci_runner

# www-app : les deux applications (service)
sudo usermod -aG blog-team,api-team www-app

# --- Vérification ---
echo ""
echo "=== Vérification des identités ==="
for user in alice bob carol ci_runner www-app; do
    echo -n "$user : "
    id "$user"
done
```

### Étape 3 — Répertoires applicatifs

```bash
#!/bin/bash
# setup_directories.sh
set -euo pipefail

# --- Création de la structure ---
sudo mkdir -p /var/www/blog/{public,logs}
sudo mkdir -p /var/www/api/{src,logs}

# --- Répertoire blog ---
# Propriétaire : www-app, groupe : blog-team
sudo chown www-app:blog-team /var/www/blog
sudo chown www-app:blog-team /var/www/blog/public
sudo chmod 2775 /var/www/blog         # rwxrwsr-x
sudo chmod 2775 /var/www/blog/public  # rwxrwsr-x

# Logs : www-app écrit, blog-team lit
sudo chown www-app:blog-team /var/www/blog/logs
sudo chmod 2750 /var/www/blog/logs    # rwxr-s--- 

# --- Répertoire api ---
# Propriétaire : www-app, groupe : api-team
sudo chown www-app:api-team /var/www/api
sudo chown www-app:api-team /var/www/api/src
sudo chmod 2770 /var/www/api          # rwxrws---
sudo chmod 2770 /var/www/api/src      # rwxrws---

# Logs api : www-app écrit, api-team lit
sudo chown www-app:api-team /var/www/api/logs
sudo chmod 2750 /var/www/api/logs     # rwxr-s---

# --- Vérification ---
echo "=== Permissions des répertoires ==="
ls -la /var/www/
ls -la /var/www/blog/
ls -la /var/www/api/

# --- Tests d'accès ---
echo ""
echo "=== Tests d'accès ==="

# bob peut écrire dans blog (blog-team)
if sudo -u bob touch /var/www/blog/public/test_bob.txt 2>/dev/null; then
    echo "OK: bob peut écrire dans /var/www/blog/public"
    ls -la /var/www/blog/public/test_bob.txt
else
    echo "ERREUR: bob ne peut pas écrire dans /var/www/blog/public"
fi

# carol ne peut pas écrire dans api (pas dans api-team)
if sudo -u carol touch /var/www/api/src/test_carol.txt 2>/dev/null; then
    echo "ERREUR: carol ne devrait pas pouvoir écrire dans api/src"
else
    echo "OK: carol ne peut pas écrire dans /var/www/api/src"
fi

# Nettoyage des fichiers de test
sudo rm -f /var/www/blog/public/test_bob.txt
```

### Étape 4 — Configuration sudo

```bash
# alice : accès complet
sudo bash -c 'cat > /etc/sudoers.d/alice-admin << EOF
# alice - Lead technique, accès administrateur complet
alice ALL=(ALL:ALL) ALL
EOF'

# bob et carol : lecture des services et logs
sudo bash -c 'cat > /etc/sudoers.d/dev-readonly << EOF
# Développeurs - consultation des services uniquement
bob   ALL=(ALL) /usr/bin/systemctl status *,\
                /usr/bin/journalctl *
carol ALL=(ALL) /usr/bin/systemctl status *,\
                /usr/bin/journalctl *
EOF'

# ci_runner : déploiement sans mot de passe
sudo bash -c 'cat > /etc/sudoers.d/ci-runner << EOF
# Agent CI/CD - droits de déploiement sans mot de passe
ci_runner ALL=(ALL) NOPASSWD: /usr/bin/systemctl start nginx,\
                               /usr/bin/systemctl stop nginx,\
                               /usr/bin/systemctl restart nginx,\
                               /usr/bin/systemctl start myapp,\
                               /usr/bin/systemctl stop myapp,\
                               /usr/bin/systemctl restart myapp,\
                               /usr/sbin/nginx -t,\
                               /usr/sbin/nginx -s reload,\
                               /usr/bin/docker compose up *,\
                               /usr/bin/docker compose down *,\
                               /usr/bin/docker compose pull *
EOF'

# Valider la configuration complète
sudo visudo -c
echo "Configuration sudo validée."

# Vérifier les droits de chaque utilisateur
for user in alice bob carol ci_runner www-app; do
    echo ""
    echo "=== Droits sudo de $user ==="
    sudo -l -U "$user" 2>/dev/null | grep -E "may run|NOPASSWD|User" | head -8
done
```

### Étape 5 — Sécurisation SSH et rapport

```bash
# Sauvegarder la configuration SSH
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak

# Désactiver la connexion root
sudo sed -i \
    's/^#\?PermitRootLogin.*/PermitRootLogin no/' \
    /etc/ssh/sshd_config

# Vérifier la syntaxe avant d'appliquer
sudo sshd -t && echo "Configuration SSH valide"

# Recharger sans couper les connexions actives
sudo systemctl reload sshd

# Script de rapport final
cat > ~/tp-module09/audit_final.sh << 'SCRIPT'
#!/bin/bash
set -euo pipefail

OUTPUT="rapport_final_$(date +%Y%m%d_%H%M%S).txt"

{
    echo "=== RAPPORT D'AUDIT FINAL - $(date) ==="
    echo ""

    echo "--- Utilisateurs créés ---"
    for user in alice bob carol ci_runner www-app; do
        printf "%-12s " "$user"
        id "$user" 2>/dev/null || echo "ABSENT"
    done

    echo ""
    echo "--- Groupes et membres ---"
    for group in blog-team api-team; do
        echo "$group :"
        grep "^$group:" /etc/group || echo "  (groupe absent)"
    done

    echo ""
    echo "--- Permissions des répertoires ---"
    ls -la /var/www/ 2>/dev/null || echo "/var/www absent"
    echo ""
    ls -la /var/www/blog/ 2>/dev/null || echo "/var/www/blog absent"
    echo ""
    ls -la /var/www/api/ 2>/dev/null || echo "/var/www/api absent"

    echo ""
    echo "--- Configuration sudo ---"
    for user in alice bob carol ci_runner; do
        echo "  $user :"
        sudo -l -U "$user" 2>/dev/null | \
            grep -E "NOPASSWD|may run" | \
            head -3 | \
            sed 's/^/    /'
    done

    echo ""
    echo "--- Configuration SSH ---"
    grep "PermitRootLogin" /etc/ssh/sshd_config
    echo "Statut SSH : $(systemctl is-active sshd)"

} | tee "$OUTPUT"

echo ""
echo "Rapport sauvegardé dans $OUTPUT"
SCRIPT

chmod +x ~/tp-module09/audit_final.sh
~/tp-module09/audit_final.sh
```

**Ce que ce TP vous a appris :**

Vous avez mis en place une architecture de sécurité complète sur un
serveur Linux : du modèle utilisateur/groupe pour cloisonner les
accès aux fichiers, jusqu'à la configuration granulaire de sudo pour
contrôler les droits d'administration, en passant par la sécurisation
SSH. C'est exactement la démarche à adopter lors de la mise en
production d'une nouvelle application ou lors d'un audit de sécurité.

La clé de cette approche est le **principe du moindre privilège** :
chaque entité dispose uniquement des droits dont elle a besoin pour
remplir son rôle, ni plus. Ce principe réduit drastiquement la
surface d'attaque et limite les dommages en cas de compromission.
