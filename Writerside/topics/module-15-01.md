# Introduction à systemd

## Introduction

Quand vous appuyez sur le bouton de démarrage de votre serveur, que
se passe-t-il exactement avant que vous puissiez vous y connecter ?
Le noyau Linux se charge, détecte le matériel, puis passe la main à
un programme chargé de démarrer tous les services nécessaires au
fonctionnement du système. Ce programme, c'est le **processus d'init**,
et depuis une décennie, sur la quasi-totalité des distributions Linux
modernes, ce programme s'appelle **systemd**.

Comprendre systemd, c'est comprendre comment votre serveur s'organise :
quels programmes tournent en arrière-plan, dans quel ordre ils
démarrent, comment ils communiquent entre eux. C'est aussi comprendre
pourquoi une commande `systemctl` suffit là où il fallait autrefois
jongler avec des scripts dans `/etc/init.d`.

### Le processus d'init et PID 1

Sur tout système Linux, le premier processus lancé par le noyau reçoit
le numéro **1** (PID 1). Tous les autres processus sont ses descendants.
Ce processus est responsable de démarrer le reste du système, et s'il
venait à mourir, le système s'effondrerait avec lui.

Pendant longtemps, différents systèmes d'init se sont succédé :
SysVinit, Upstart, OpenRC. Chacun avait ses forces et ses limites.
Systemd est apparu en 2010 et a été progressivement adopté par
Debian, Ubuntu, Fedora, CentOS, et la plupart des grandes
distributions. Il est aujourd'hui le standard de fait.

```bash
# Vérifier que systemd est bien le processus 1
ps -p 1

# Résultat attendu :
#   PID TTY          TIME CMD
#     1 ?        00:00:05 systemd
```

Vous pouvez également vérifier la version de systemd installée :

```bash
systemctl --version
```

### Les unités systemd (units)

La force de systemd repose sur un concept central : les **unités**
(units). Une unité est un fichier de configuration décrivant une
ressource à gérer. Il en existe plusieurs types.

```
@startuml
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 13

rectangle "Types d'unités systemd" {
    rectangle ".service\nProgramme ou démon" as service #lightblue
    rectangle ".timer\nTâche planifiée" as timer #lightyellow
    rectangle ".socket\nSocket réseau ou IPC" as socket #lightgreen
    rectangle ".target\nGroupe d'unités" as target #lightsalmon
    rectangle ".mount\nPoint de montage" as mount #lavender
    rectangle ".path\nSurveillance de fichier" as path #lightcyan
}
@enduml
```

Dans ce module, nous nous concentrons sur les unités `.service`,
les plus courantes en développement. Voici leur rôle :

- **`.service`** : décrit un processus ou un démon. C'est ce type
  que vous utiliserez pour Nginx, PostgreSQL, votre application Node.js
- **`.timer`** : remplace les crons pour planifier des tâches
- **`.socket`** : activation par socket (le service ne démarre que
  quand une connexion arrive)
- **`.target`** : regroupe des unités (ex. `multi-user.target`
  regroupe tout ce qui doit tourner en mode multi-utilisateur)

### Où sont stockés les fichiers d'unités

Systemd cherche ses fichiers d'unités dans plusieurs emplacements,
par ordre de priorité :

```
@startuml
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 12

rectangle "/etc/systemd/system/" as etc #lightblue {
    note right : Priorité haute\nFichiers créés par l'administrateur\nModifications des services système
}
rectangle "/run/systemd/system/" as run #lightyellow {
    note right : Priorité moyenne\nFichiers temporaires (runtime)
}
rectangle "/lib/systemd/system/" as lib #lightgreen {
    note right : Priorité basse\nFichiers installés par les paquets
}

etc -down-> run : Surcharge possible
run -down-> lib : Surcharge possible
@enduml
```

En pratique, quand vous installez Nginx via `apt`, son fichier d'unité
arrive dans `/lib/systemd/system/nginx.service`. Si vous voulez
personnaliser son comportement, vous créez un fichier dans
`/etc/systemd/system/` qui prend la priorité.

```bash
# Lister tous les fichiers d'unités disponibles
systemctl list-unit-files --type=service

# Voir où est stocké le fichier d'un service
systemctl status nginx
# La ligne "Loaded:" indique le chemin du fichier d'unité
```

### Anatomie d'un fichier d'unité `.service`

Avant de plonger dans la gestion des services, il est utile de
comprendre à quoi ressemble un fichier d'unité. Prenons l'exemple
simplifié d'un service Nginx :

```ini
# /lib/systemd/system/nginx.service

[Unit]
# Description lisible par un humain
Description=A high performance web server and a reverse proxy server
# Ce service doit démarrer après le réseau
After=network.target

[Service]
# Type du service (forking = le processus crée un enfant)
Type=forking
# Chemin vers le fichier contenant le PID
PIDFile=/run/nginx.pid
# Commande pour démarrer le service
ExecStartPre=/usr/sbin/nginx -t -q -g 'daemon on; master_process on;'
ExecStart=/usr/sbin/nginx -g 'daemon on; master_process on;'
# Commande pour recharger la configuration
ExecReload=/bin/kill -s HUP $MAINPID
# Que faire si le service s'arrête ?
KillSignal=SIGQUIT
TimeoutStopSec=5
# Redémarrer automatiquement en cas d'échec
Restart=on-failure

[Install]
# Grouper dans la cible multi-utilisateur (démarrage normal)
WantedBy=multi-user.target
```

Ce fichier se compose de trois sections :

- **`[Unit]`** : métadonnées et dépendances (description, ordre de
  démarrage, conditions)
- **`[Service]`** : comportement du processus (commandes de démarrage,
  arrêt, rechargement, gestion des redémarrages)
- **`[Install]`** : configuration pour l'activation au démarrage

#### Exemple pratique {id="exemple-pratique-1"}

Examinons le fichier d'unité d'un service installé sur votre système :

```bash
# Afficher le fichier d'unité de SSH
systemctl cat sshd

# Ou, si le service s'appelle ssh sur votre distribution
systemctl cat ssh
```

Vous verrez la directive `ExecStart` qui donne la commande exacte
utilisée pour démarrer le démon SSH, les options de redémarrage
automatique, et les cibles dont dépend le service.

Pour aller plus loin, la commande suivante affiche toutes les
propriétés d'un service, y compris celles non présentes dans le
fichier d'unité (valeurs par défaut) :

```bash
systemctl show nginx
```

#### Exercice 1

Installez Nginx sur votre machine si ce n'est pas déjà fait
(`sudo apt install nginx`), puis explorez son fichier d'unité.

Répondez aux questions suivantes en utilisant `systemctl cat nginx`
et `systemctl show nginx` :

1. Quel est le type du service Nginx (`Type=`) ?
2. Quelle commande est exécutée avant le démarrage (`ExecStartPre`) ?
3. Dans quelle cible systemd Nginx est-il inclus (`WantedBy`) ?
4. Que se passe-t-il si Nginx s'arrête de manière inattendue
   (`Restart=`) ?

##### Correction exercice 1 {collapsible="true"}

Voici les réponses attendues pour Nginx sur Ubuntu/Debian :

**1. Type du service**

La directive `Type=forking` indique que Nginx fonctionne en mode
"forking" : le processus de démarrage lance un processus maître,
qui crée ensuite des processus enfants et se termine. C'est un
comportement classique des serveurs web traditionnels.

**2. Commande ExecStartPre**

```bash
ExecStartPre=/usr/sbin/nginx -t -q -g 'daemon on; master_process on;'
```

Cette commande exécute un test de configuration (`-t`) avant le
démarrage. Si la configuration est invalide, le service ne démarre
pas. C'est une excellente pratique à imiter dans vos propres services.

**3. Cible WantedBy**

```
WantedBy=multi-user.target
```

`multi-user.target` correspond au niveau de fonctionnement normal
du serveur (mode multi-utilisateur, sans interface graphique). C'est
la cible standard pour les services réseau.

**4. Directive Restart**

```
Restart=on-failure
```

Nginx redémarre automatiquement uniquement en cas d'échec
(code de retour non nul). Il ne redémarre pas si on l'arrête
volontairement avec `systemctl stop nginx`.

---

### Les états d'un service

Un service systemd peut se trouver dans différents états. Comprendre
ces états est essentiel pour diagnostiquer des problèmes.

```
@startuml
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 12

[*] --> inactive : Service installé

inactive --> activating : systemctl start
activating --> active : Démarrage réussi
activating --> failed : Erreur au démarrage
active --> deactivating : systemctl stop
deactivating --> inactive : Arrêt propre
active --> failed : Crash inattendu
failed --> inactive : systemctl reset-failed

note right of active : running\nwaiting\nexited
note right of failed : Le service a quitté\navec un code d'erreur
@enduml
```

Les états principaux que vous rencontrerez :

- **active (running)** : le service tourne normalement
- **active (exited)** : le service a terminé son exécution avec
  succès (commun pour les services de type `oneshot`)
- **inactive (dead)** : le service est arrêté
- **failed** : le service s'est arrêté avec une erreur
- **activating** : en cours de démarrage
- **deactivating** : en cours d'arrêt

#### Exercice 2

Sur votre système, identifiez un service dans chaque état suivant :

1. Un service en état `active (running)`
2. Un service en état `inactive (dead)`
3. Un service en état `failed` (si aucun n'est en échec, provoquez
   volontairement l'état `failed` en modifiant temporairement la
   commande d'un service de test)

Utilisez `systemctl list-units --type=service --all` pour voir
tous les services quelle que soit leur état.

##### Correction exercice 2 {collapsible="true"}

```bash
# Lister tous les services avec leur état
systemctl list-units --type=service --all

# Filtrer par état avec grep
systemctl list-units --type=service --all | grep running
systemctl list-units --type=service --all | grep inactive
systemctl list-units --type=service --all | grep failed
```

Pour provoquer un état `failed` sur un service de test :

```bash
# Créer un service de test minimal
sudo tee /etc/systemd/system/test-fail.service > /dev/null << 'EOF'
[Unit]
Description=Service de test pour provoquer un échec

[Service]
# Commande qui échoue intentionnellement
ExecStart=/bin/false
EOF

# Recharger systemd pour prendre en compte le nouveau fichier
sudo systemctl daemon-reload

# Tenter de démarrer le service (il va échouer)
sudo systemctl start test-fail.service

# Vérifier l'état
systemctl status test-fail.service

# Réinitialiser l'état d'échec
sudo systemctl reset-failed test-fail.service

# Nettoyer le service de test
sudo rm /etc/systemd/system/test-fail.service
sudo systemctl daemon-reload
```

Exemples typiques sur un serveur Ubuntu :

- **running** : `ssh.service`, `systemd-journald.service`,
  `networkd-dispatcher.service`
- **inactive** : `bluetooth.service` (si pas de matériel Bluetooth)
- **failed** : peut apparaître si un service a planté sans être
  redémarré depuis

---

## Exercice final

Vous prenez en charge le serveur d'un client qui héberge une
application web. Le client vous signale que son site est inaccessible
depuis le redémarrage du serveur d'hier soir. Vous vous connectez en
SSH et devez mener l'investigation.

**Contexte** : le serveur utilise Nginx comme serveur web et
PostgreSQL comme base de données. L'application est une API Node.js.

Rédigez la liste complète des commandes que vous exécuteriez pour :

1. Vérifier l'état de chaque composant (Nginx, PostgreSQL, et le
   service applicatif)
2. Identifier lequel ou lesquels ne sont pas en cours d'exécution
3. Comprendre pourquoi un service est en état `failed` en consultant
   les informations disponibles dans `systemctl status`
4. Comprendre la structure du fichier d'unité de Nginx pour savoir
   si un rechargement de configuration est possible sans redémarrage

### Correction exercice final {collapsible="true"}

```bash
# 1. Vérifier l'état de chaque composant
systemctl status nginx
systemctl status postgresql
# Le nom du service applicatif dépend de comment il a été configuré
# Exemple avec un service nommé "monapp"
systemctl status monapp

# Vue d'ensemble rapide de tous les services avec le mot "fail"
systemctl list-units --type=service --state=failed

# 2. Identifier les services arrêtés ou en échec
systemctl list-units --type=service --all | grep -E "failed|inactive"

# 3. Consulter les détails d'un service en échec
# La sortie de "status" inclut :
# - L'état actuel (Active:)
# - Le PID du processus (s'il tourne)
# - Les dernières lignes de logs
systemctl status nginx
# Chercher dans la sortie :
# Active: failed (Result: exit-code)
# Process: ... ExecStart=... (code=exited, status=1/FAILURE)
# Et les dernières lignes de logs qui indiquent l'erreur

# 4. Inspecter le fichier d'unité de Nginx
systemctl cat nginx

# La présence d'une directive ExecReload= indique qu'un rechargement
# est possible sans redémarrage complet :
# ExecReload=/bin/kill -s HUP $MAINPID
# Ce qui se traduit par :
systemctl reload nginx
# plutôt que :
systemctl restart nginx
```

**Analyse de la sortie `systemctl status`**

La commande `systemctl status nginx` produit une sortie structurée :

```
● nginx.service - A high performance web server and a reverse proxy server
     Loaded: loaded (/lib/systemd/system/nginx.service; enabled; ...)
     Active: failed (Result: exit-code) since Mon 2024-01-15 03:42:11 UTC
    Process: 1234 ExecStart=/usr/sbin/nginx ... (code=exited, status=1/FAILURE)

Jan 15 03:42:11 serveur nginx[1234]: nginx: [emerg] bind() to 0.0.0.0:80 failed
Jan 15 03:42:11 serveur nginx[1234]: nginx: configuration file test failed
```

Dans cet exemple fictif, Nginx ne peut pas se lier au port 80, ce
qui suggère soit qu'un autre processus occupe ce port, soit un
problème de permissions. La commande suivante permet de confirmer :

```bash
sudo ss -tlnp | grep :80
```

---

## Conclusion de la partie

Dans cette partie, vous avez découvert les fondations de systemd :
son rôle en tant que PID 1 et gestionnaire de l'ensemble des services
du système, le concept d'unités qui permet de décrire n'importe quelle
ressource gérée, et la structure des fichiers `.service` avec leurs
trois sections `[Unit]`, `[Service]` et `[Install]`.

Vous avez également vu les différents états qu'un service peut
traverser, de `inactive` à `active (running)` en passant par `failed`.
Cette compréhension des états est indispensable pour diagnostiquer
des problèmes en production.

Dans la partie suivante, vous passerez à la pratique : démarrer,
arrêter, activer des services, et surtout créer votre propre fichier
d'unité pour déployer une application.
