# Gestion des services avec systemctl

## Introduction

Vous venez de comprendre ce qu'est systemd et comment sont structurés
les fichiers d'unités. Il est maintenant temps de passer à l'action.
La commande `systemctl` est votre tableau de bord central pour
tout ce qui concerne les services : démarrer, arrêter, redémarrer,
activer au démarrage, ou même créer vos propres services.

Pensez à `systemctl` comme à un chef d'orchestre. Il ne joue pas
lui-même la musique (il ne fait pas tourner les applications), mais
il coordonne quand chaque musicien entre en scène, peut demander
à un musicien de faire une pause ou de reprendre, et s'assure que
si un musicien manque à l'appel, un remplaçant est trouvé. Maîtriser
`systemctl`, c'est devenir ce chef d'orchestre sur votre serveur.

### Les commandes essentielles de systemctl

La syntaxe générale de `systemctl` est toujours la même :

```bash
systemctl [OPTIONS] COMMANDE [NOM_DU_SERVICE]
```

Voici les commandes que vous utiliserez au quotidien :

```
@startuml
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 12
skinparam rectangleBorderColor #888888

rectangle "Cycle de vie d'un service" {
    rectangle "start" as start #lightblue
    rectangle "stop" as stop #lightsalmon
    rectangle "restart" as restart #lightyellow
    rectangle "reload" as reload #lightgreen
    rectangle "status" as status #lavender

    start -right-> stop : service actif
    stop -right-> start : service inactif
    restart -up-> stop
    restart -down-> start
    reload --> reload : config rechargée\nsans interruption
}
@enduml
```

Regardons chaque commande en détail.

#### Surveiller l'état d'un service

```bash
# Afficher l'état complet d'un service
systemctl status nginx

# Résultat type :
# ● nginx.service - A high performance web server
#      Loaded: loaded (/lib/systemd/system/nginx.service; enabled;
#              vendor preset: enabled)
#      Active: active (running) since Mon 2024-01-15 10:00:00 UTC;
#              2h 30min ago
#        Docs: man:nginx(8)
#     Process: 1234 ExecStartPre=... (code=exited, status=0/SUCCESS)
#    Main PID: 1235 (nginx)
#       Tasks: 3 (limit: 4638)
#      Memory: 5.4M
#         CPU: 51ms
#      CGroup: /system.slice/nginx.service
#              ├─1235 nginx: master process ...
#              └─1236 nginx: worker process

# Les dernières lignes de logs du service apparaissent ensuite
```

La ligne `Active:` est la première chose à regarder. Elle vous dit
immédiatement si le service fonctionne, depuis combien de temps,
ou pourquoi il a échoué.

#### Démarrer, arrêter, redémarrer

```bash
# Démarrer un service (session courante uniquement)
sudo systemctl start nginx

# Arrêter un service
sudo systemctl stop nginx

# Redémarrer un service (stop puis start)
sudo systemctl restart nginx

# Recharger la configuration sans interruption
# (uniquement si le service le supporte)
sudo systemctl reload nginx

# Recharger si possible, redémarrer sinon
sudo systemctl reload-or-restart nginx
```

<note>
La différence entre `restart` et `reload` est importante en
production. Un `restart` coupe brièvement les connexions en cours,
tandis qu'un `reload` envoie un signal au processus pour qu'il
relise sa configuration sans s'arrêter. Nginx, PostgreSQL et
de nombreux autres services supportent le `reload`.
</note>

#### Activer et désactiver le démarrage automatique

```bash
# Activer le démarrage automatique au boot
sudo systemctl enable nginx

# Désactiver le démarrage automatique
sudo systemctl disable nginx

# Activer ET démarrer immédiatement
sudo systemctl enable --now nginx

# Désactiver ET arrêter immédiatement
sudo systemctl disable --now nginx

# Vérifier si un service est activé au démarrage
systemctl is-enabled nginx
# Retourne: enabled, disabled, static, masked...
```

#### Exercice 1

Installez le serveur web Nginx (`sudo apt install nginx`), puis :

1. Vérifiez son état avec `systemctl status`. Est-il démarré
   automatiquement après l'installation ?
2. Arrêtez Nginx avec `systemctl stop`, puis vérifiez à nouveau
   l'état.
3. Redémarrez Nginx. Confirmez qu'il répond en accédant à
   `http://localhost` depuis le serveur (`curl http://localhost`).
4. Vérifiez si Nginx est configuré pour démarrer au boot avec
   `systemctl is-enabled`.

##### Correction exercice 1 {collapsible="true"}

```bash
# Installation
sudo apt install nginx

# 1. Vérifier l'état initial
systemctl status nginx
# Nginx démarre automatiquement après installation sur Ubuntu
# Active: active (running)

# Vérifier s'il est activé au démarrage
systemctl is-enabled nginx
# Résultat : enabled

# 2. Arrêter le service
sudo systemctl stop nginx
systemctl status nginx
# Active: inactive (dead)

# 3. Redémarrer et tester
sudo systemctl start nginx
curl -s -o /dev/null -w "%{http_code}" http://localhost
# Résultat : 200 (la page d'accueil par défaut de Nginx)

# Alternative plus lisible
curl http://localhost | head -5
# Affiche le début de la page HTML de Nginx

# 4. Statut d'activation
systemctl is-enabled nginx
# enabled : Nginx démarrera automatiquement au prochain boot
```

Sur Ubuntu, `apt install nginx` active et démarre le service
automatiquement. Ce comportement est configurable via les scripts
de post-installation des paquets.

---

### Créer un service systemd personnalisé

C'est la compétence la plus précieuse de ce module pour un CDA.
Savoir créer un service systemd vous permet de déployer n'importe
quelle application comme un service professionnel, avec démarrage
automatique et supervision.

Prenons l'exemple d'une application Node.js simple. Supposons que
vous avez un script `/opt/monapp/server.js` que vous lancez
normalement avec `node /opt/monapp/server.js`. Voici comment en
faire un service systemd.

**Étape 1 : Préparer l'application**

```bash
# Créer la structure de l'application
sudo mkdir -p /opt/monapp

# Créer un serveur HTTP minimal pour l'exemple
sudo tee /opt/monapp/server.js > /dev/null << 'EOF'
const http = require('http');

const PORT = process.env.PORT || 3000;

const server = http.createServer((req, res) => {
    res.writeHead(200, {'Content-Type': 'text/plain'});
    res.end('Application opérationnelle\n');
});

server.listen(PORT, () => {
    console.log(`Serveur démarré sur le port ${PORT}`);
});
EOF

# Créer un utilisateur dédié pour faire tourner l'application
# (bonne pratique de sécurité : ne pas tourner en root)
sudo useradd --system --no-create-home --shell /bin/false nodeapp
sudo chown -R nodeapp:nodeapp /opt/monapp
```

**Étape 2 : Créer le fichier d'unité**

```bash
sudo nano /etc/systemd/system/monapp.service
```

```ini
[Unit]
# Description claire du service
Description=Mon Application Node.js
# Documenter si possible
Documentation=https://github.com/monorg/monapp
# Démarrer après le réseau et d'éventuelles dépendances
After=network.target
# Si l'application dépend de PostgreSQL, démarrer après lui
# After=network.target postgresql.service

[Service]
# Utilisateur sous lequel tourner (jamais root en production)
User=nodeapp
Group=nodeapp
# Répertoire de travail
WorkingDirectory=/opt/monapp
# Variables d'environnement
Environment=NODE_ENV=production
Environment=PORT=3000
# Chemin absolu vers le binaire, suivi des arguments
ExecStart=/usr/bin/node /opt/monapp/server.js
# Redémarrer automatiquement en cas d'échec
Restart=on-failure
# Attendre 5 secondes avant de retenter
RestartSec=5
# Nombre maximal de tentatives de redémarrage en 10 secondes
StartLimitBurst=3
StartLimitInterval=10

[Install]
# Activer dans la cible multi-utilisateur (démarrage standard)
WantedBy=multi-user.target
```

**Étape 3 : Activer et démarrer**

```bash
# Informer systemd du nouveau fichier
sudo systemctl daemon-reload

# Activer le service au démarrage
sudo systemctl enable monapp

# Démarrer le service maintenant
sudo systemctl start monapp

# Vérifier que tout se passe bien
systemctl status monapp

# Tester l'application
curl http://localhost:3000
```

```
@startuml
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 12

actor Administrateur
participant "systemctl" as ctl
participant "systemd" as sd
participant "monapp.service" as app

Administrateur -> ctl : daemon-reload
ctl -> sd : Relire les fichiers d'unités

Administrateur -> ctl : enable monapp
ctl -> sd : Créer le lien symbolique\ndans multi-user.target

Administrateur -> ctl : start monapp
ctl -> sd : Démarrer l'unité monapp
sd -> app : fork/exec node server.js
app --> sd : PID 4567 (running)
sd --> ctl : Démarrage réussi
ctl --> Administrateur : (retour sans erreur)
@enduml
```

#### Exemple pratique {id="exemple-pratique-2"}

Un pattern très courant est de charger des variables d'environnement
depuis un fichier `.env` plutôt que de les mettre dans le fichier
d'unité. Voici comment procéder :

```bash
# Créer le fichier d'environnement
sudo tee /opt/monapp/.env > /dev/null << 'EOF'
NODE_ENV=production
PORT=3000
DATABASE_URL=postgresql://user:pass@localhost/madb
SECRET_KEY=cle_secrete_a_changer
EOF

# Restreindre les permissions (données sensibles !)
sudo chown nodeapp:nodeapp /opt/monapp/.env
sudo chmod 600 /opt/monapp/.env
```

Dans le fichier d'unité, remplacez les lignes `Environment=` par :

```ini
[Service]
# Charger les variables depuis un fichier (une par ligne, format KEY=VALUE)
EnvironmentFile=/opt/monapp/.env
```

<warning>
Ne commitez jamais votre fichier `.env` contenant des secrets dans
Git. Ajoutez-le à `.gitignore`. Sur le serveur, ce fichier doit
appartenir à l'utilisateur du service avec des permissions `600`.
</warning>

#### Exercice 2

Créez un service systemd pour un script Bash qui écrit la date
et l'heure courante dans un fichier de log toutes les fois qu'il
est lancé.

1. Créez le script `/opt/healthcheck/run.sh` qui ajoute
   `$(date): healthcheck OK` au fichier `/var/log/healthcheck.log`
2. Créez le fichier d'unité `/etc/systemd/system/healthcheck.service`
3. Activez et démarrez le service
4. Vérifiez que le fichier de log a bien été créé

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Créer le répertoire et le script
sudo mkdir -p /opt/healthcheck

sudo tee /opt/healthcheck/run.sh > /dev/null << 'EOF'
#!/bin/bash
# Script de health check minimaliste
LOG_FILE="/var/log/healthcheck.log"

echo "$(date '+%Y-%m-%d %H:%M:%S'): healthcheck OK" >> "$LOG_FILE"
echo "Dernier check effectué à $(date '+%H:%M:%S')"
EOF

# Rendre le script exécutable
sudo chmod +x /opt/healthcheck/run.sh
```

```ini
# 2. Fichier d'unité /etc/systemd/system/healthcheck.service

[Unit]
Description=Health check de l'application
After=network.target

[Service]
Type=oneshot
# Type oneshot : le processus s'arrête après exécution
# C'est le type adapté pour les scripts à exécution unique
ExecStart=/opt/healthcheck/run.sh
# Créer le fichier de log avec les bonnes permissions
StandardOutput=append:/var/log/healthcheck.log
StandardError=append:/var/log/healthcheck.log

[Install]
WantedBy=multi-user.target
```

```bash
# 3. Activer et démarrer
sudo systemctl daemon-reload
sudo systemctl enable healthcheck
sudo systemctl start healthcheck

# 4. Vérifier le résultat
cat /var/log/healthcheck.log
# 2024-01-15 10:30:45: healthcheck OK

# L'état sera "active (exited)" car c'est un service oneshot
systemctl status healthcheck
# Active: active (exited)
```

---

### Gérer plusieurs services et diagnostiquer

En situation réelle, vous aurez souvent à gérer plusieurs services
et à identifier rapidement celui qui pose problème.

```bash
# Lister tous les services actifs
systemctl list-units --type=service

# Lister tous les services, quel que soit leur état
systemctl list-units --type=service --all

# Lister uniquement les services en échec
systemctl list-units --type=service --state=failed

# Voir quels services démarrent au boot
systemctl list-unit-files --type=service --state=enabled

# Redémarrer tous les services en échec en une commande
systemctl list-units --type=service --state=failed \
    --no-legend | awk '{print $1}' \
    | xargs -r sudo systemctl restart
```

Pour analyser les dépendances entre services :

```bash
# Voir les services dont dépend un service
systemctl list-dependencies nginx

# Voir les services qui dépendent d'un service
systemctl list-dependencies --reverse nginx
```

#### Exercice 3

Diagnostiquez pourquoi un service fictif ne démarre pas. Créez
volontairement un service cassé, puis identifiez et corrigez
le problème.

1. Créez `/etc/systemd/system/broken.service` avec une commande
   `ExecStart` qui pointe vers un binaire inexistant
   (`ExecStart=/usr/bin/inexistant`)
2. Rechargez systemd et tentez de démarrer le service
3. Utilisez `systemctl status` pour lire le message d'erreur
4. Corrigez le fichier d'unité (remplacez par `/bin/echo "OK"`)
5. Rechargez, redémarrez, et confirmez que le service fonctionne

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Créer le service cassé
sudo tee /etc/systemd/system/broken.service > /dev/null << 'EOF'
[Unit]
Description=Service de test cassé

[Service]
ExecStart=/usr/bin/inexistant
EOF

# 2. Recharger et tenter de démarrer
sudo systemctl daemon-reload
sudo systemctl start broken.service
# Cette commande retourne une erreur immédiatement
```

```bash
# 3. Analyser l'erreur
systemctl status broken.service

# Sortie typique :
# × broken.service - Service de test cassé
#      Loaded: loaded (/etc/systemd/system/broken.service; static)
#      Active: failed (Result: exit-code)
#     Process: 5678 ExecStart=/usr/bin/inexistant
#              (code=exited, status=203/EXEC)
#
# systemd[1]: broken.service: Failed to execute ...
# systemd[1]: broken.service: Failed with result 'exit-code'.

# Le code status=203/EXEC indique que l'exécutable n'a pas pu
# être lancé (introuvable ou permissions insuffisantes)
```

```bash
# 4. Corriger le fichier d'unité
sudo sed -i 's|ExecStart=/usr/bin/inexistant|ExecStart=/bin/echo OK|' \
    /etc/systemd/system/broken.service

# Réinitialiser l'état d'échec avant de retenter
sudo systemctl reset-failed broken.service

# 5. Recharger et redémarrer
sudo systemctl daemon-reload
sudo systemctl start broken.service
systemctl status broken.service
# Active: active (exited) : le service a tourné avec succès

# Nettoyage
sudo systemctl disable broken.service
sudo rm /etc/systemd/system/broken.service
sudo systemctl daemon-reload
```

**Codes d'erreur courants dans `systemctl status`**

- `status=1/FAILURE` : le programme s'est terminé avec un code
  d'erreur non nul (erreur applicative)
- `status=203/EXEC` : l'exécutable n'a pas pu être lancé
  (introuvable, permissions manquantes)
- `status=217/USER` : l'utilisateur spécifié dans `User=` n'existe
  pas
- `status=226/NAMESPACE` : erreur de configuration des espaces de
  nommage

---

## Exercice final

Vous devez déployer une API REST en Node.js sur un serveur de
production. L'application se trouve dans `/opt/api-meteo/` et
se lance avec `node index.js`. Elle nécessite plusieurs variables
d'environnement (`API_KEY`, `PORT=8080`, `NODE_ENV=production`) et
dépend d'une connexion réseau.

Votre mission :

1. Créer un utilisateur système dédié `apiuser` sans shell de
   connexion
2. Créer le fichier d'environnement `/opt/api-meteo/.env` avec les
   variables nécessaires et les permissions appropriées
3. Créer le fichier d'unité `api-meteo.service` respectant les
   bonnes pratiques (utilisateur dédié, répertoire de travail,
   redémarrage automatique, limite de tentatives)
4. Activer le service et le démarrer
5. Simuler un crash en tuant le processus avec `kill -9` et
   vérifier que systemd le redémarre automatiquement

### Correction exercice final {collapsible="true"}

```bash
# 1. Créer l'utilisateur système dédié
sudo useradd \
    --system \
    --no-create-home \
    --shell /bin/false \
    apiuser

# Préparer le répertoire (en simulant l'application)
sudo mkdir -p /opt/api-meteo
sudo tee /opt/api-meteo/index.js > /dev/null << 'EOF'
const http = require('http');
const PORT = process.env.PORT || 8080;
const server = http.createServer((req, res) => {
    res.writeHead(200);
    res.end(JSON.stringify({ status: 'OK', env: process.env.NODE_ENV }));
});
server.listen(PORT, () => console.log(`Serveur sur ${PORT}`));
EOF

sudo chown -R apiuser:apiuser /opt/api-meteo
```

```bash
# 2. Créer le fichier d'environnement
sudo tee /opt/api-meteo/.env > /dev/null << 'EOF'
API_KEY=cle_api_a_remplacer
PORT=8080
NODE_ENV=production
EOF

# Sécuriser le fichier
sudo chown apiuser:apiuser /opt/api-meteo/.env
sudo chmod 600 /opt/api-meteo/.env
```

```ini
# 3. Fichier d'unité /etc/systemd/system/api-meteo.service

[Unit]
Description=API Météo Node.js
Documentation=https://github.com/monorg/api-meteo
After=network.target
Wants=network-online.target

[Service]
Type=simple
User=apiuser
Group=apiuser
WorkingDirectory=/opt/api-meteo
EnvironmentFile=/opt/api-meteo/.env
ExecStart=/usr/bin/node /opt/api-meteo/index.js

# Redémarrage automatique
Restart=on-failure
RestartSec=5

# Limite : pas plus de 3 redémarrages en 60 secondes
StartLimitBurst=3
StartLimitInterval=60

# Sécurité renforcée
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
# 4. Activer et démarrer
sudo systemctl daemon-reload
sudo systemctl enable api-meteo
sudo systemctl start api-meteo

# Vérifier
systemctl status api-meteo
curl http://localhost:8080

# 5. Simuler un crash
# Récupérer le PID du processus
PID=$(systemctl show api-meteo --property=MainPID --value)
echo "PID actuel : $PID"

# Tuer brutalement le processus
sudo kill -9 "$PID"

# Attendre quelques secondes et vérifier que systemd a redémarré
sleep 6
systemctl status api-meteo
# Le PID devrait être différent et le service à nouveau "running"
```

---

## Conclusion de la partie

Vous maîtrisez maintenant l'essentiel de la gestion des services
avec `systemctl`. Vous savez démarrer, arrêter, redémarrer et
recharger des services, les activer ou désactiver au démarrage, et
créer vos propres fichiers d'unités pour déployer des applications.

Les points clés à retenir : toujours exécuter `daemon-reload` après
avoir modifié un fichier d'unité, distinguer `restart` (interruption
de service) de `reload` (rechargement sans interruption), et ne jamais
faire tourner un service en `root` en production.

Dans la partie suivante, vous apprendrez à consulter et filtrer les
journaux système avec `journalctl`, outil indispensable pour
diagnostiquer les problèmes sur un serveur.
