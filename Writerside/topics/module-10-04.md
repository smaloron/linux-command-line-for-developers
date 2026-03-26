# Pare-feu avec ufw

## Introduction

Vous venez de déployer votre application sur un serveur. Elle tourne,
les services sont en place, tout fonctionne. Mais le serveur est
accessible depuis n'importe où dans le monde, sur n'importe quel port.
N'importe qui peut tenter de se connecter à votre base de données, à
vos services internes, ou de sonder votre serveur pour chercher des
vulnérabilités. Sans pare-feu, votre serveur est une maison sans portes.

Imaginez un gardien à l'entrée d'un bâtiment. Sa règle est simple :
laisser passer uniquement les personnes invitées. Tout le monde d'autre
est refusé. Un pare-feu fonctionne de la même façon : il examine chaque
paquet réseau qui arrive et décide, selon des règles que vous avez
définies, si ce paquet est autorisé à passer ou doit être rejeté.

`iptables` est l'outil de pare-feu natif de Linux, très puissant mais
avec une syntaxe complexe. `ufw` (Uncomplicated Firewall) est une
interface simplifiée autour d'`iptables`, spécialement conçue pour
rendre la gestion du pare-feu accessible. C'est l'outil que vous
utiliserez sur Ubuntu et Debian.

### Principes fondamentaux du pare-feu

Avant de configurer `ufw`, il est important de comprendre la philosophie
qui doit guider la configuration d'un pare-feu de serveur.

**Principe du moindre privilège** : par défaut, tout est bloqué. On
ouvre ensuite uniquement les ports nécessaires au fonctionnement du
serveur. Pas question d'ouvrir un port "au cas où" — chaque port ouvert
est une surface d'attaque potentielle.

Pour un serveur web typique, la règle est simple :
- Port 22 (SSH) : ouvert pour l'administration
- Port 80 (HTTP) : ouvert pour le trafic web
- Port 443 (HTTPS) : ouvert pour le trafic web chiffré
- Tout le reste : fermé

Les services comme PostgreSQL, Redis, ou votre application Node.js
n'ont pas besoin d'être exposés directement — Nginx joue le rôle de
point d'entrée unique.

```mermaid
graph TD
    Internet[Internet] -->|Port 443| Firewall{Pare-feu ufw}
    Internet -->|Port 80| Firewall
    Internet -->|Port 22| Firewall
    Internet -->|Autres ports| Firewall

    Firewall -->|Autorisé| Nginx[Nginx :443/:80]
    Firewall -->|Autorisé| SSH[sshd :22]
    Firewall -->|Bloqué| Blocked[( )]

    Nginx -->|Interne| App[App Node.js :3000]
    Nginx -->|Interne| API[API Python :8000]
    App -->|Interne| DB[(PostgreSQL :5432)]
    App -->|Interne| Cache[(Redis :6379)]
```

### Configurer ufw

```bash
# Vérifier l'état du pare-feu
sudo ufw status

# Si inactif :
Status: inactive

# Si actif :
Status: active

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
```

> **Warning** : avant d'activer le pare-feu, assurez-vous d'autoriser
> SSH. Si vous activez `ufw` sans règle pour le port 22, vous serez
> bloqué hors du serveur !

```bash
# Séquence d'activation sécurisée

# 1. Définir la politique par défaut (tout bloquer par défaut)
sudo ufw default deny incoming
sudo ufw default allow outgoing

# 2. Autoriser SSH AVANT d'activer (critique !)
sudo ufw allow 22/tcp
# Ou avec le nom du service :
sudo ufw allow ssh

# 3. Autoriser le trafic web
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# 4. Activer le pare-feu
sudo ufw enable

# Confirmer avec 'y' quand demandé

# 5. Vérifier
sudo ufw status verbose
```

```bash
# Autres règles courantes
# Autoriser depuis une IP spécifique uniquement
sudo ufw allow from 10.0.0.0/24 to any port 5432

# Autoriser un plage de ports
sudo ufw allow 8000:8080/tcp

# Refuser explicitement (utile pour documenter une décision)
sudo ufw deny 3306

# Supprimer une règle
sudo ufw status numbered   # voir les règles numérotées
sudo ufw delete 3           # supprimer la règle numéro 3

# Ou par description
sudo ufw delete allow 8080/tcp

# Recharger après modification
sudo ufw reload

# Désactiver temporairement (pour du débogage)
sudo ufw disable
```

Profils d'application : `ufw` connaît certains services par nom :

```bash
# Lister les profils disponibles
sudo ufw app list

# Afficher les détails d'un profil
sudo ufw app info "Nginx Full"

# Utiliser un profil
sudo ufw allow "Nginx Full"   # HTTP + HTTPS
sudo ufw allow "Nginx HTTP"   # HTTP seulement
```

#### Exemple pratique {id="exemple-pratique-ufw"}

Configuration complète d'un serveur web hébergeant une application
web avec SSH, HTTP, HTTPS, et accès restreint à PostgreSQL depuis un
serveur de backup :

```bash
# Réinitialiser ufw (environnement de travail propre)
sudo ufw --force reset

# Politique par défaut
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH (avec restriction optionnelle par IP)
# Restreindre SSH à l'IP de votre bureau est une bonne pratique
# sudo ufw allow from 203.0.113.10 to any port 22
sudo ufw allow 22/tcp

# Trafic web public
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# PostgreSQL uniquement depuis le serveur de backup
sudo ufw allow from 10.0.2.50 to any port 5432

# Activer
sudo ufw enable

# Vérification finale
sudo ufw status verbose
```

#### Exercice 1

Votre serveur héberge :
- Une API REST (Nginx → port 443)
- Un service SSH pour l'administration
- Une interface d'administration interne sur le port `8080`, accessible
  uniquement depuis le réseau d'entreprise (`192.168.10.0/24`)
- MySQL sur le port `3306`, accessible uniquement depuis deux serveurs
  d'application (`10.0.1.10` et `10.0.1.11`)

Écrivez les commandes `ufw` complètes pour configurer ce pare-feu, de
la politique par défaut à l'activation.

##### Correction exercice 1 {collapsible="true"}

```bash
# Politique par défaut
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH (accessible publiquement pour l'administration distante)
sudo ufw allow 22/tcp

# API REST via Nginx
sudo ufw allow 443/tcp
sudo ufw allow 80/tcp   # redirection HTTP vers HTTPS

# Interface d'administration : réseau interne uniquement
sudo ufw allow from 192.168.10.0/24 to any port 8080

# MySQL : uniquement les deux serveurs applicatifs
sudo ufw allow from 10.0.1.10 to any port 3306
sudo ufw allow from 10.0.1.11 to any port 3306

# Activation
sudo ufw enable

# Vérification
sudo ufw status numbered
```

Résultat attendu de `sudo ufw status` :

```
To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
443/tcp                    ALLOW IN    Anywhere
80/tcp                     ALLOW IN    Anywhere
8080                       ALLOW IN    192.168.10.0/24
3306                       ALLOW IN    10.0.1.10
3306                       ALLOW IN    10.0.1.11
```

L'ordre des règles a de l'importance dans un pare-feu. `ufw` les
évalue de haut en bas et s'arrête à la première règle qui correspond.
Dans notre cas, l'ordre n'est pas critique car les règles ne se
chevauchent pas, mais c'est une bonne habitude d'en être conscient.

---

### Surveiller les tentatives de connexion

Un pare-feu bloque les connexions non autorisées, mais il peut aussi
les journaliser pour vous alerter en cas d'activité suspecte.

```bash
# Activer la journalisation
sudo ufw logging on

# Niveaux de journalisation : low, medium, high, full
sudo ufw logging medium

# Les logs apparaissent dans :
sudo tail -f /var/log/ufw.log

# Ou via journalctl
sudo journalctl -f | grep UFW
```

Un exemple de log typique quand une connexion est bloquée :

```
[UFW BLOCK] IN=eth0 OUT= MAC=... SRC=45.83.91.205 DST=10.0.1.5
PROTO=TCP DPT=22 WINDOW=64240 ...
```

`SRC` est l'adresse IP source, `DPT` est le port de destination.
Si vous voyez beaucoup de tentatives bloquées sur le port 22, un bot
essaie de se connecter par force brute. C'est parfaitement normal sur
Internet — la bonne pratique est de configurer `fail2ban` pour bannir
automatiquement les IPs suspectes.

```bash
# Installation de fail2ban (protection automatique contre le brute-force)
sudo apt install fail2ban

# Configuration basique (protège SSH par défaut)
sudo systemctl enable fail2ban
sudo systemctl start fail2ban

# Voir les IPs bannies
sudo fail2ban-client status sshd
```

## Exercice final

Vous êtes responsable de la sécurisation d'un nouveau serveur de
production. Le serveur hébergera une application web full-stack avec
l'architecture suivante :

- Nginx (reverse proxy) sur les ports `80` et `443`
- API Node.js sur le port `3000` (interne uniquement)
- PostgreSQL sur le port `5432` (interne uniquement)
- Redis sur le port `6379` (interne uniquement)
- SSH sur le port `22`

Contraintes supplémentaires :
- L'équipe DevOps accède au serveur depuis le réseau VPN `10.8.0.0/24`
- Un second serveur de monitoring à l'IP `10.0.5.20` doit pouvoir lire
  les métriques via le port `9090` (Prometheus)
- Tous les accès SSH depuis Internet (hors VPN) doivent être bloqués

Rédigez :
1. Le fichier de configuration `ufw` complet (toutes les commandes)
2. Un script `audit-firewall.sh` qui vérifie que les règles appliquées
   correspondent à la politique attendue et affiche une alerte si ce
   n'est pas le cas

### Correction exercice final {collapsible="true"}

**1. Configuration ufw :**

```bash
#!/bin/bash
# setup-firewall.sh — Configuration initiale du pare-feu

set -euo pipefail

echo "Configuration du pare-feu ufw..."

# Réinitialisation propre
ufw --force reset

# Politiques par défaut
ufw default deny incoming
ufw default allow outgoing

# SSH : uniquement depuis le VPN DevOps
ufw allow from 10.8.0.0/24 to any port 22 proto tcp

# Trafic web public via Nginx
ufw allow 80/tcp
ufw allow 443/tcp

# Métriques Prometheus : serveur de monitoring uniquement
ufw allow from 10.0.5.20 to any port 9090 proto tcp

# Activer
ufw --force enable

echo "Pare-feu configuré."
ufw status verbose
```

**2. Script d'audit :**

```bash
#!/bin/bash
# audit-firewall.sh — Audit de la configuration pare-feu

FAILURES=0

# Vérifier qu'une règle existe dans ufw
check_rule() {
    local description="$1"
    local rule_pattern="$2"

    if sudo ufw status | grep -q "${rule_pattern}"; then
        echo "[OK] ${description}"
    else
        echo "[ALERTE] Règle manquante : ${description}"
        FAILURES=$((FAILURES + 1))
    fi
}

# Vérifier qu'un port public n'est PAS accessible
check_not_public() {
    local description="$1"
    local port="$2"

    # Si le port apparaît avec "Anywhere" dans ufw status, il est public
    if sudo ufw status | grep "^${port}" | grep -q "Anywhere$"; then
        echo "[ALERTE] ${description} (port ${port}) exposé publiquement !"
        FAILURES=$((FAILURES + 1))
    else
        echo "[OK] ${description} (port ${port}) non exposé publiquement"
    fi
}

echo "=== Audit du pare-feu ==="
echo "Date : $(date)"
echo ""

# Vérifier que ufw est actif
if ! sudo ufw status | grep -q "Status: active"; then
    echo "[ALERTE CRITIQUE] Le pare-feu ufw est INACTIF !"
    exit 1
fi
echo "[OK] ufw est actif"
echo ""

echo "--- Règles d'accès autorisées ---"
check_rule "HTTP public (port 80)" "80.*ALLOW IN.*Anywhere"
check_rule "HTTPS public (port 443)" "443.*ALLOW IN.*Anywhere"
check_rule "SSH depuis VPN" "22.*ALLOW IN.*10.8.0"
check_rule "Prometheus depuis monitoring" "9090.*ALLOW IN.*10.0.5.20"

echo ""
echo "--- Ports internes non exposés ---"
check_not_public "API Node.js" "3000"
check_not_public "PostgreSQL" "5432"
check_not_public "Redis" "6379"

echo ""
echo "--- SSH non exposé publiquement ---"
if sudo ufw status | grep "^22" | grep -q "Anywhere$"; then
    echo "[ALERTE] SSH est exposé publiquement (doit être VPN uniquement)"
    FAILURES=$((FAILURES + 1))
else
    echo "[OK] SSH accessible uniquement depuis le VPN"
fi

echo ""
echo "=== Résumé ==="
if [ "${FAILURES}" -eq 0 ]; then
    echo "Audit réussi. Configuration conforme à la politique."
    exit 0
else
    echo "${FAILURES} non-conformité(s) détectée(s)."
    exit 1
fi
```

Ce type de script d'audit peut être exécuté via `cron` ou dans un
pipeline CI/CD pour détecter toute dérive de configuration. C'est une
pratique de sécurité connue sous le nom de "compliance as code".

## Conclusion de la partie

Le pare-feu est la dernière couche de défense que nous couvrons dans
ce module réseau. `ufw` rend la gestion du pare-feu accessible sans
sacrifier la rigueur : politique de refus par défaut, ouverture
explicite des ports nécessaires, restrictions par IP pour les services
sensibles.

La règle d'or reste la même : exposez le minimum. Nginx est le gardien
de votre application — c'est lui qui parle à Internet. Vos services
internes (BDD, cache, API) ne doivent jamais être directement joignables
depuis l'extérieur. Cette architecture "défense en profondeur" signifie
qu'un attaquant qui trouverait une faille dans votre application n'aurait
pas directement accès à votre base de données.
