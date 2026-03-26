# Partie 3 — sudo, élévation de privilèges et sécurité

## Introduction

Imaginez que vous soyez en train de déboguer une application en
production à 2h du matin. Vous devez relire un fichier de
configuration dans `/etc/nginx/sites-enabled`, redémarrer un service,
puis consulter des logs système. Tout cela nécessite des droits
administrateur. Mais vous n'êtes pas root, et c'est une très bonne
chose.

Pensez à la banque : pour accéder au coffre-fort, il ne suffit pas
d'être employé de banque. Il faut faire une demande formelle, être
identifié, et la transaction est enregistrée dans un registre. Si
quelque chose se passe mal, on sait exactement qui a ouvert le coffre
et quand.

`sudo` (Substitute User DO) est ce registre. Il permet d'exécuter
des commandes avec des droits élevés de façon **contrôlée, traçable
et réversible**. C'est l'un des mécanismes de sécurité les plus
importants de Linux, et comprendre son fonctionnement est une
compétence clé pour tout développeur qui touche à de l'administration
système.

---

### Comprendre `sudo`

#### Comment `sudo` fonctionne

Quand vous tapez `sudo commande`, voici ce qui se passe :

```mermaid
sequenceDiagram
    participant U as Utilisateur (alice)
    participant S as sudo
    participant SF as /etc/sudoers
    participant K as Noyau Linux
    participant L as /var/log/auth.log

    U->>S: sudo apt install nginx
    S->>U: Mot de passe de alice ?
    U->>S: ****
    S->>SF: alice est-elle autorisée à exécuter apt ?
    SF->>S: Oui, alice est dans le groupe sudo
    S->>L: alice a exécuté apt install nginx (succès)
    S->>K: Exécuter apt install nginx en tant que root
    K->>U: Installation terminée
```

Trois points essentiels de ce diagramme :

1. `sudo` demande le **mot de passe de l'utilisateur**, pas celui
   de root. C'est la différence avec `su root`.
2. `sudo` **vérifie les autorisations** dans `/etc/sudoers` avant
   d'exécuter quoi que ce soit.
3. `sudo` **enregistre chaque action** dans les logs système.

#### Les usages courants de `sudo`

```bash
# Exécuter une commande en tant que root
sudo apt update

# Exécuter une commande en tant qu'un autre utilisateur
sudo -u postgres psql

# Ouvrir un shell root (à éviter au quotidien)
sudo -i

# Relancer la dernière commande avec sudo
sudo !!

# Vérifier ses propres droits sudo
sudo -l

# Exécuter plusieurs commandes avec une seule authentification
sudo bash -c "apt update && apt upgrade -y"
```

#### Le cache de session

Après avoir saisi votre mot de passe, `sudo` mémorise votre
authentification pendant 15 minutes (par défaut). Dans ce délai,
les `sudo` suivants ne demandent plus de mot de passe. Pour
réinitialiser ce cache :

```bash
# Invalider le cache sudo
sudo -k
```

#### `sudo !!` : une astuce indispensable

Combien de fois avez-vous tapé une longue commande pour voir tomber
`Permission denied`, réalisant que vous avez oublié `sudo` ?

```bash
apt install htop
# E: Could not open lock file ... Permission denied

sudo !!
# Equivalent à : sudo apt install htop
```

`!!` est un raccourci shell qui représente la dernière commande
exécutée. Combiné à `sudo`, il relance cette commande avec les
droits administrateur.

#### Exemple pratique {id="exemple-pratique-4"}

Voici des cas d'usage réels que vous rencontrerez régulièrement :

```bash
# Consulter les logs système (réservés à root)
sudo tail -f /var/log/auth.log
sudo journalctl -u nginx -f

# Gérer les services
sudo systemctl restart nginx
sudo systemctl status postgresql

# Modifier des fichiers de configuration
sudo nano /etc/nginx/sites-enabled/myapp

# Installer des paquets
sudo apt install -y certbot python3-certbot-nginx

# Vider le cache DNS
sudo systemd-resolve --flush-caches

# Consulter les connexions réseau actives
sudo ss -tlnp

# Créer un fichier dans un répertoire système
sudo touch /etc/myapp/config.json
sudo chown myapp:myapp /etc/myapp/config.json
```

#### Exercice 1

En utilisant uniquement `sudo`, effectuez les opérations suivantes
et expliquez pourquoi chacune nécessite des droits élevés :

1. Affichez les 20 dernières lignes de `/var/log/auth.log`.
2. Listez tous les ports TCP en écoute avec le processus associé.
3. Affichez le contenu de `/etc/shadow` (lecture seule, sans le
   modifier).
4. Vérifiez vos droits sudo actuels.
5. Invalidez le cache sudo et vérifiez qu'on vous redemande un
   mot de passe.

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Logs d'authentification
# Nécessite sudo car /var/log/auth.log contient des données
# sensibles (tentatives de connexion, IP, noms d'utilisateurs)
sudo tail -20 /var/log/auth.log

# 2. Ports en écoute avec processus associé
# ss -p nécessite sudo pour voir les processus des autres
# utilisateurs et les processus système
sudo ss -tlnp

# 3. Contenu de /etc/shadow
# /etc/shadow stocke les hashs des mots de passe,
# accessible uniquement par root pour des raisons de sécurité
sudo cat /etc/shadow

# 4. Vérification des droits sudo
# Affiche les règles de /etc/sudoers qui s'appliquent
# à l'utilisateur courant
sudo -l

# 5. Invalider le cache puis tester
sudo -k
sudo whoami
# On vous demandera à nouveau votre mot de passe
```

---

### Configurer `sudo` : le fichier `/etc/sudoers`

#### Lire et modifier `/etc/sudoers`

Le fichier `/etc/sudoers` définit qui peut utiliser `sudo` et pour
quelles commandes. Sa syntaxe est stricte : une erreur peut
verrouiller l'accès administrateur au système.

<warning>
Ne modifiez JAMAIS `/etc/sudoers` avec un éditeur ordinaire (`nano`,
`vim`, `cat >`). Utilisez exclusivement `visudo`, qui valide la
syntaxe avant de sauvegarder. Une erreur dans ce fichier peut
rendre le système impossible à administrer.
</warning>

```bash
# La seule façon correcte de modifier sudoers
sudo visudo
```

Par défaut, `visudo` utilise `nano` sur Ubuntu. Vous pouvez changer
l'éditeur :

```bash
EDITOR=vim sudo visudo
```

#### La syntaxe de `/etc/sudoers`

```
# Syntaxe générale :
# qui  ou=(en_tant_que)  commandes

# Exemples :
alice   ALL=(ALL:ALL) ALL
# alice peut exécuter toutes les commandes en tant que
# n'importe quel utilisateur, depuis n'importe quel hôte

%sudo   ALL=(ALL:ALL) ALL
# Le groupe sudo peut tout faire (% = groupe)

%developers ALL=(ALL) /usr/bin/systemctl restart nginx
# Les membres de developers peuvent relancer nginx uniquement
```

Décortiquons la règle `alice ALL=(ALL:ALL) ALL` :

```
alice           : l'utilisateur concerné
ALL             : depuis n'importe quel hôte (utile pour /etc/sudoers partagé)
=(ALL:ALL)      : peut exécuter en tant que n'importe quel user:group
ALL             : peut exécuter n'importe quelle commande
```

#### Exemples de règles réelles

```
# Accès complet sans mot de passe (utile pour un agent CI/CD)
deploy  ALL=(ALL) NOPASSWD: ALL

# Relancer seulement nginx, avec mot de passe
alice   ALL=(ALL) /usr/bin/systemctl restart nginx

# Gérer les services sans mot de passe (agent de monitoring)
monitor ALL=(ALL) NOPASSWD: /usr/bin/systemctl status *

# Installer des paquets sans mot de passe
%deployers ALL=(ALL) NOPASSWD: /usr/bin/apt install *,
                               /usr/bin/apt remove *

# Interdire explicitement une commande (negate avec !)
%developers ALL=(ALL) ALL, !/usr/bin/su, !/usr/bin/sudo
```

#### Les fichiers dans `/etc/sudoers.d/`

Plutôt que de modifier `/etc/sudoers` directement, bonne pratique :
créer des fichiers dans le répertoire `/etc/sudoers.d/`. Ils sont
inclus automatiquement et peuvent être supprimés sans toucher au
fichier principal.

```bash
# Créer une règle pour l'agent de déploiement
sudo visudo -f /etc/sudoers.d/deploy-agent
```

```
# /etc/sudoers.d/deploy-agent
# Permet à l'utilisateur 'deploy' de gérer les services
# et de lire les logs sans mot de passe
deploy ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart *,
                            /usr/bin/systemctl stop *,
                            /usr/bin/systemctl start *,
                            /usr/bin/journalctl *
```

```bash
# Vérifier que la syntaxe est correcte
sudo visudo -c -f /etc/sudoers.d/deploy-agent

# Vérifier les droits résultants pour deploy
sudo -l -U deploy
```

```mermaid
graph TD
    A["/etc/sudoers\nConfiguration principale"] --> E["Règles de base\n%sudo ALL=(ALL:ALL) ALL"]
    B["/etc/sudoers.d/"] --> C["deploy-agent\nRègles pour le CI/CD"]
    B --> D["monitoring\nRègles pour les outils de surveillance"]
    E --> F["sudo valide les deux"]
    C --> F
    D --> F
    F --> G["Autorisation accordée\nou refusée"]
```

#### Exemple pratique {id="exemple-pratique-5"}

Configuration d'un agent de déploiement CI/CD :

```bash
# Créer le compte de service
sudo useradd \
    --system \
    --no-create-home \
    --shell /bin/bash \
    --comment "Agent CI/CD GitLab" \
    gitlab-runner

# Créer la règle sudo spécifique
sudo bash -c 'cat > /etc/sudoers.d/gitlab-runner << EOF
# Agent GitLab Runner - permissions de déploiement
# Peut gérer les services applicatifs
gitlab-runner ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart myapp,
                                   /usr/bin/systemctl stop myapp,
                                   /usr/bin/systemctl start myapp,
                                   /usr/bin/systemctl status myapp

# Peut copier des fichiers dans le répertoire de déploiement
gitlab-runner ALL=(ALL) NOPASSWD: /usr/bin/rsync,
                                   /usr/bin/cp

# Peut relire la configuration Nginx
gitlab-runner ALL=(ALL) NOPASSWD: /usr/sbin/nginx -t,
                                   /usr/sbin/nginx -s reload
EOF'

# Valider la syntaxe
sudo visudo -c -f /etc/sudoers.d/gitlab-runner

# Vérifier les droits
sudo -l -U gitlab-runner
```

#### Exercice 2

Vous configurez un serveur sur lequel plusieurs profils d'accès
doivent coexister :

1. Les membres du groupe `ops` doivent pouvoir gérer tous les
   services systemctl et consulter tous les journaux, mais sans
   pouvoir modifier le système (pas d'`apt`, pas de créations
   d'utilisateurs).
2. L'utilisateur `deploy-bot` doit pouvoir relancer uniquement
   les services `nginx`, `myapp` et `redis`, sans mot de passe.
3. L'utilisateur `monitoring` doit pouvoir exécuter `systemctl status`
   sur n'importe quel service, sans mot de passe, mais rien d'autre.

Créez les fichiers dans `/etc/sudoers.d/` correspondants.

##### Correction exercice 2 {collapsible="true"}

```bash
# Règles pour le groupe ops
sudo bash -c 'cat > /etc/sudoers.d/ops-team << EOF
# Groupe ops : gestion des services et logs
# Commandes autorisées avec mot de passe
%ops ALL=(ALL) /usr/bin/systemctl start *,
               /usr/bin/systemctl stop *,
               /usr/bin/systemctl restart *,
               /usr/bin/systemctl reload *,
               /usr/bin/systemctl status *,
               /usr/bin/systemctl enable *,
               /usr/bin/systemctl disable *,
               /usr/bin/journalctl *
EOF'

# Règles pour l'agent de déploiement
sudo bash -c 'cat > /etc/sudoers.d/deploy-bot << EOF
# Agent de déploiement automatisé
# NOPASSWD pour l automatisation CI/CD
deploy-bot ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx,
                                /usr/bin/systemctl stop nginx,
                                /usr/bin/systemctl start nginx,
                                /usr/bin/systemctl restart myapp,
                                /usr/bin/systemctl stop myapp,
                                /usr/bin/systemctl start myapp,
                                /usr/bin/systemctl restart redis,
                                /usr/bin/systemctl stop redis,
                                /usr/bin/systemctl start redis
EOF'

# Règles pour le compte de monitoring
sudo bash -c 'cat > /etc/sudoers.d/monitoring << EOF
# Compte de monitoring - lecture seule des services
monitoring ALL=(ALL) NOPASSWD: /usr/bin/systemctl status *
EOF'

# Valider tous les fichiers
sudo visudo -c -f /etc/sudoers.d/ops-team
sudo visudo -c -f /etc/sudoers.d/deploy-bot
sudo visudo -c -f /etc/sudoers.d/monitoring

# Vérifier les droits de chaque profil
sudo -l -U deploy-bot
sudo -l -U monitoring
```

**Pourquoi utiliser `/etc/sudoers.d/` plutôt que `/etc/sudoers`
directement ?**

Utiliser des fichiers séparés dans `/etc/sudoers.d/` offre plusieurs
avantages : on peut supprimer les droits d'un profil sans toucher
au reste de la configuration, la lisibilité est meilleure, et en
cas d'erreur dans un fichier, seul ce fichier est impacté (à
condition que la directive `#includedir` soit présente dans
`/etc/sudoers`, ce qui est le cas par défaut sur Ubuntu/Debian).

---

### Pourquoi ne pas travailler en root au quotidien

C'est tentant. Travailler en root, c'est ne jamais voir `Permission
denied`. Plus besoin de `sudo`. Toutes les portes sont ouvertes. Et
c'est exactement pour ça que c'est dangereux.

#### Les risques concrets

**L'erreur irréparable** : un `rm -rf /tmp/monrepertoire` mal
tappé qui devient `rm -rf / tmp/monrepertoire` (espace malencontreux)
supprime tout le système. En tant qu'utilisateur normal, vous n'avez
pas les droits de supprimer `/bin` ou `/etc`. En tant que root,
vous pouvez tout détruire en une commande.

**Les malwares et failles** : si une application que vous exécutez
en root est compromise (faille dans une dépendance npm, script
malveillant), l'attaquant obtient les droits root sur toute la
machine. Exécuter les applications avec des comptes à droits limités
contient les dommages en cas de compromission.

**L'absence de traçabilité** : quand plusieurs personnes se
connectent en root, impossible de savoir qui a fait quoi. Avec
`sudo`, chaque action est associée à un utilisateur nominal dans
les logs.

**Les erreurs de configuration** : de nombreux outils refusent
de s'exécuter en root pour votre protection (npm par exemple
affiche des avertissements). D'autres se comportent différemment
et peuvent créer des fichiers appartenant à root, causant des
problèmes de permissions par la suite.

#### Les bonnes pratiques

```bash
# Ne JAMAIS faire ça sur un serveur de production
sudo su -         # Session root interactive permanente
sudo -i           # Idem

# Préférer sudo commande par commande
sudo apt install nginx
sudo systemctl restart nginx

# Si on a vraiment besoin de plusieurs commandes root d'affilée
# on peut utiliser un sous-shell limité dans le temps
sudo bash << 'EOF'
apt install nginx
systemctl enable nginx
systemctl start nginx
echo "Installation terminée"
EOF
```

#### Les logs `sudo` : votre meilleur allié

Chaque commande `sudo` est enregistrée dans `/var/log/auth.log`
(Debian/Ubuntu) :

```bash
sudo grep sudo /var/log/auth.log | tail -20
```

```
Mar 15 14:23:01 srv-web sudo: alice : TTY=pts/0 ;
    PWD=/home/alice ; USER=root ;
    COMMAND=/usr/bin/systemctl restart nginx

Mar 15 14:35:12 srv-web sudo: bob : TTY=pts/1 ;
    PWD=/home/bob ; USER=root ;
    COMMAND=/usr/bin/apt install htop

Mar 15 14:42:33 srv-web sudo: unknown_user : auth could not
    identify password for [unknown_user]
```

Ces logs vous permettent d'auditer qui a fait quoi et quand,
de détecter des tentatives d'accès non autorisées, et de
reconstituer une chronologie en cas d'incident.

#### Exemple pratique {id="exemple-pratique-6"}

Script d'audit des usages sudo récents :

```bash
#!/bin/bash
# audit_sudo.sh - Résumé des actions sudo récentes

set -euo pipefail

LOG_FILE="/var/log/auth.log"
DAYS=7

echo "=== Audit sudo des $DAYS derniers jours ==="
echo ""

# Actions sudo réussies
echo "--- Commandes exécutées avec sudo ---"
sudo grep "sudo:" "$LOG_FILE" | \
    grep "COMMAND=" | \
    grep -v "pam_unix" | \
    awk '{
        # Extraire date, utilisateur et commande
        date=$1" "$2" "$3
        user=$6
        # Trouver COMMAND=
        for(i=1;i<=NF;i++) {
            if($i ~ /^COMMAND=/) {
                cmd=substr($i, 9)
            }
        }
        printf "[%s] %s -> %s\n", date, user, cmd
    }' | tail -20

echo ""

# Tentatives échouées
echo "--- Tentatives échouées ---"
sudo grep "sudo:" "$LOG_FILE" | \
    grep "incorrect password\|3 incorrect" | \
    tail -10

echo ""
echo "Fin du rapport."
```

---

## Exercice final

Vous prenez en charge la sécurité d'un serveur de staging. Votre
mission est de remplacer la configuration actuelle où tout le monde
utilise le même compte root par un système propre avec des droits
bien délimités.

**Situation initiale** : trois développeurs (`devA`, `devB`, `devC`)
et un agent de déploiement (`ci-runner`) se connectent tous en root.

**Configuration cible** :

- `devA` est le lead technique. Il peut utiliser sudo pour tout
  faire, avec mot de passe.
- `devB` et `devC` peuvent uniquement gérer les services systemctl
  et consulter les journaux.
- `ci-runner` peut redémarrer les services `nginx`, `myapp` et
  lancer des commandes `docker compose`, sans mot de passe.
- Personne ne doit pouvoir se connecter directement en root par SSH
  (configuration Nginx à modifier).
- Ajoutez les commandes pour vérifier que la configuration est
  correcte sans la tester "en vrai" (audit à sec).

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# secure_server.sh - Migration vers des droits contrôlés
set -euo pipefail

# ====================================================
# 1. Créer les comptes utilisateurs
# ====================================================

for user in devA devB devC; do
    sudo useradd \
        --create-home \
        --shell /bin/bash \
        --comment "Développeur $user" \
        "$user" 2>/dev/null || echo "$user existe déjà"
    # Forcer le changement de mot de passe
    sudo passwd --expire "$user"
done

# Compte CI/CD
sudo useradd \
    --system \
    --create-home \
    --shell /bin/bash \
    --comment "Agent CI/CD" \
    ci-runner 2>/dev/null || echo "ci-runner existe déjà"

# ====================================================
# 2. Configurer les droits sudo
# ====================================================

# devA : accès complet (lead technique)
sudo bash -c 'cat > /etc/sudoers.d/devA << EOF
# devA - Lead technique, accès complet
devA ALL=(ALL:ALL) ALL
EOF'

# devB et devC : gestion des services uniquement
sudo bash -c 'cat > /etc/sudoers.d/dev-restricted << EOF
# Développeurs avec accès restreint
devB ALL=(ALL) /usr/bin/systemctl start *,\
               /usr/bin/systemctl stop *,\
               /usr/bin/systemctl restart *,\
               /usr/bin/systemctl status *,\
               /usr/bin/journalctl *
devC ALL=(ALL) /usr/bin/systemctl start *,\
               /usr/bin/systemctl stop *,\
               /usr/bin/systemctl restart *,\
               /usr/bin/systemctl status *,\
               /usr/bin/journalctl *
EOF'

# ci-runner : déploiement automatisé
sudo bash -c 'cat > /etc/sudoers.d/ci-runner << EOF
# Agent CI/CD - pas de mot de passe pour l automatisation
ci-runner ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx,\
                               /usr/bin/systemctl start nginx,\
                               /usr/bin/systemctl stop nginx,\
                               /usr/bin/systemctl restart myapp,\
                               /usr/bin/systemctl start myapp,\
                               /usr/bin/systemctl stop myapp,\
                               /usr/bin/docker compose *
EOF'

# ====================================================
# 3. Désactiver la connexion SSH en root
# ====================================================
SSHD_CONFIG="/etc/ssh/sshd_config"

# Sauvegarder la configuration
sudo cp "$SSHD_CONFIG" "${SSHD_CONFIG}.bak"

# Modifier la directive PermitRootLogin
sudo sed -i \
    's/^#\?PermitRootLogin.*/PermitRootLogin no/' \
    "$SSHD_CONFIG"

# Appliquer sans couper les sessions SSH actives
sudo systemctl reload sshd

# ====================================================
# 4. Vérification à sec (dry-run)
# ====================================================
echo ""
echo "=== Vérification de la configuration ==="

echo "--- Validation sudoers ---"
sudo visudo -c

echo ""
echo "--- Droits de chaque utilisateur ---"
for user in devA devB devC ci-runner; do
    echo "=== $user ==="
    sudo -l -U "$user" 2>/dev/null | grep -E "may run|NOPASSWD" | head -5
done

echo ""
echo "--- Configuration SSH ---"
grep "PermitRootLogin" /etc/ssh/sshd_config

echo ""
echo "=== Configuration sécurisée avec succès ==="
```

**Points clés de sécurité** :

La désactivation de `PermitRootLogin` est cruciale : même si
quelqu'un obtient le mot de passe root, il ne peut pas se connecter
directement en SSH. Il doit d'abord se connecter avec un compte
utilisateur, ce qui crée une trace supplémentaire.

L'utilisation de `NOPASSWD` pour `ci-runner` est acceptable car
c'est un compte de service (pas un humain) et ses droits sont
strictement limités à quelques commandes précises. C'est beaucoup
plus sûr que de donner le mot de passe root à un script d'automatisation.

## Conclusion de la partie

`sudo` est bien plus qu'un simple raccourci pour exécuter des
commandes en root. C'est un système de contrôle d'accès complet
qui vous permet de définir finement qui peut faire quoi, d'assurer
la traçabilité de toutes les actions privilégiées, et de respecter
le principe du moindre privilège — chaque entité (utilisateur,
service, script) ne dispose que des droits strictement nécessaires
à son rôle.

En combinant les trois parties de ce module — comprendre les
identités, gérer les utilisateurs et les groupes, contrôler les
élévations de privilèges — vous avez acquis les fondamentaux de
l'administration Linux orientée sécurité. Ces compétences vous
accompagneront dans chaque déploiement, chaque configuration de
serveur et chaque mise en place de pipeline CI/CD.
