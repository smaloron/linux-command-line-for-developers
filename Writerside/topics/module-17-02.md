# Partie 2 — Timers systemd

## Introduction

Vous venez de maîtriser cron, un outil fiable qui a fait ses preuves
pendant des décennies. Mais imaginez maintenant devoir répondre à
ces questions : "Est-ce que la tâche de backup s'est exécutée cette
nuit ?" ou "Depuis combien de temps le health check tourne-t-il ?"
Avec cron, vous devez aller fouiller dans des fichiers de logs
dispersés. Avec les **timers systemd**, ces informations sont
disponibles en une seule commande.

Sur les distributions Linux modernes (Ubuntu 16.04+, Debian 8+,
CentOS 7+), systemd est le gestionnaire de services par défaut. Il
gère non seulement les services qui tournent en permanence (comme
Nginx ou PostgreSQL), mais aussi les tâches ponctuelles grâce à ses
**timers**. Un timer systemd est en quelque sorte un cron évolué :
il bénéficie de la journalisation intégrée de systemd, d'une
meilleure gestion des erreurs, et d'une syntaxe plus lisible.

Pensez-y comme à la différence entre un post-it avec une heure
griffonnée dessus (cron) et un rendez-vous dans un agenda numérique
synchronisé (timer systemd) : l'information est au même endroit que
tout le reste, consultable et traçable.

### Architecture : service + timer

Contrairement à cron où une seule ligne suffit, un timer systemd
requiert **deux fichiers** distincts :

1. Un fichier **service** (`.service`) : il décrit *quoi* exécuter
2. Un fichier **timer** (`.timer`) : il décrit *quand* l'exécuter

```
┌──────────────────────────────────────────────────────────┐
│                      systemd                             │
│                                                          │
│  ┌─────────────────┐      active      ┌───────────────┐ │
│  │  backup.timer   │ ─────────────▶   │ backup.service│ │
│  │  (quand ?)      │   déclenche      │ (quoi ?)      │ │
│  │  OnCalendar=... │                  │ ExecStart=... │ │
│  └─────────────────┘                  └───────────────┘ │
│                                                          │
│  journalctl -u backup.service ← logs centralisés        │
└──────────────────────────────────────────────────────────┘
```

Les fichiers de configuration des unités systemd se trouvent dans
plusieurs répertoires selon leur portée :

```
/lib/systemd/system/      → unités fournies par les paquets
/etc/systemd/system/      → unités système personnalisées (root)
~/.config/systemd/user/   → unités de l'utilisateur courant
```

Pour vos tâches personnalisées, vous travaillerez dans
`/etc/systemd/system/`.

---

### Créer un service systemd pour une tâche

Avant d'écrire le timer, il faut créer le service qui décrit la
tâche à exécuter. Un service de type `oneshot` est conçu pour les
tâches qui s'exécutent, font leur travail, et se terminent (par
opposition aux services permanents comme un serveur web).

Voici la structure d'un fichier service minimal pour une tâche
planifiée :

```ini
# /etc/systemd/system/backup-db.service

[Unit]
# Description affichée dans systemctl status
Description=Sauvegarde quotidienne de la base de données
# Ce service ne démarre pas au boot (le timer s'en charge)
After=network.target

[Service]
# Type oneshot : la tâche démarre, fait son travail, se termine
Type=oneshot
# Utilisateur sous lequel s'exécute la commande
User=deploy
# Groupe
Group=deploy
# La commande à exécuter
ExecStart=/srv/scripts/backup-db.sh
# Répertoire de travail
WorkingDirectory=/srv/scripts
# Variables d'environnement si nécessaire
Environment="DB_HOST=localhost"
Environment="BACKUP_DIR=/var/backups/db"
```

La section `[Unit]` contient des métadonnées et des dépendances.
La section `[Service]` décrit comment exécuter la tâche. Notez
l'absence de section `[Install]` : ce service n'est pas activé
directement au démarrage, c'est le timer qui le déclenche.

---

### Créer le timer systemd

Le fichier timer porte le même nom que le service, avec l'extension
`.timer`. Il contient la configuration temporelle :

```ini
# /etc/systemd/system/backup-db.timer

[Unit]
Description=Déclencher la sauvegarde DB chaque nuit à 3h00
# Associe ce timer à son service
Requires=backup-db.service

[Timer]
# Planification calendaire (syntaxe OnCalendar)
OnCalendar=*-*-* 03:00:00
# Décaler aléatoirement jusqu'à 5 minutes pour éviter
# les pics de charge simultanés
RandomizedDelaySec=300
# Rattraper les exécutions manquées si le système
# était éteint
Persistent=true

[Install]
# Ce timer est géré par la cible multi-user
WantedBy=timers.target
```

La directive clé est `OnCalendar`, qui définit quand le timer se
déclenche.

#### La syntaxe OnCalendar

La syntaxe `OnCalendar` de systemd est plus lisible que les cinq
champs de cron. Elle suit le format :
`jour_semaine année-mois-jour heure:minute:seconde`

```ini
# Chaque jour à 3h00
OnCalendar=daily
OnCalendar=*-*-* 03:00:00

# Chaque heure (équivalents)
OnCalendar=hourly
OnCalendar=*-*-* *:00:00

# Chaque lundi à 9h00
OnCalendar=Mon *-*-* 09:00:00

# Le 1er de chaque mois à minuit
OnCalendar=*-*-01 00:00:00

# Toutes les 5 minutes
OnCalendar=*-*-* *:0/5:00

# Du lundi au vendredi à 8h30
OnCalendar=Mon..Fri *-*-* 08:30:00

# Mots-clés prédéfinis
OnCalendar=minutely    # Chaque minute
OnCalendar=hourly      # Chaque heure
OnCalendar=daily       # Chaque jour à minuit
OnCalendar=weekly      # Chaque lundi à minuit
OnCalendar=monthly     # Le 1er de chaque mois à minuit
OnCalendar=yearly      # Le 1er janvier à minuit
```

Il existe aussi des directives de déclenchement relatif, pour des
tâches qui s'exécutent *après* le démarrage du système plutôt qu'à
une heure précise :

```ini
# 5 minutes après le démarrage du système
OnBootSec=5min

# 10 minutes après l'activation du timer
OnActiveSec=10min

# 30 secondes après la dernière exécution du service
OnUnitActiveSec=30s
```

<tip>
Utilisez la commande suivante pour vérifier votre expression
<code>OnCalendar</code> avant de l'activer :

```bash
systemd-analyze calendar "Mon *-*-* 09:00:00"
```

Elle affiche les prochaines dates d'exécution et confirme
que la syntaxe est correcte.
</tip>

---

### Activer et gérer un timer

Une fois vos fichiers créés, quelques commandes suffisent pour mettre
le timer en service :

```bash
# Informer systemd des nouveaux fichiers (obligatoire après création
# ou modification)
sudo systemctl daemon-reload

# Activer le timer (le démarrer maintenant ET au prochain boot)
sudo systemctl enable --now backup-db.timer

# Vérifier l'état du timer
systemctl status backup-db.timer

# Lister tous les timers actifs
systemctl list-timers

# Déclencher manuellement le service (pour tester)
sudo systemctl start backup-db.service

# Consulter les logs du service
journalctl -u backup-db.service

# Suivre les logs en temps réel
journalctl -u backup-db.service -f

# Voir les dernières exécutions
journalctl -u backup-db.service --since "24 hours ago"

# Désactiver le timer
sudo systemctl disable --now backup-db.timer
```

La sortie de `systemctl list-timers` est particulièrement utile :
elle affiche pour chaque timer le temps restant avant la prochaine
exécution et l'heure de la dernière exécution :

```
NEXT                         LEFT          LAST                         PASSED
Sun 2025-01-05 03:00:00 CET  6h left       Sat 2025-01-04 03:00:00 CET  17h ago
```

#### Exemple pratique {id="exemple-pratique-3"}

Voici un exemple complet : un timer qui nettoie les sessions
expirées d'une application web toutes les heures.

**Étape 1 : le script**

```bash
#!/bin/bash
# /srv/scripts/clean-sessions.sh
# Nettoyage des sessions expirées (plus de 60 minutes)

set -euo pipefail

SESSION_DIR="/var/www/app/sessions"
LOG_PREFIX="[$(date '+%Y-%m-%d %H:%M:%S')]"

echo "${LOG_PREFIX} Début du nettoyage des sessions"
# Supprimer les fichiers non modifiés depuis plus de 60 minutes
count=$(find "${SESSION_DIR}" -type f -mmin +60 | wc -l)
find "${SESSION_DIR}" -type f -mmin +60 -delete
echo "${LOG_PREFIX} ${count} sessions supprimées"
```

**Étape 2 : le fichier service**

```ini
# /etc/systemd/system/clean-sessions.service
[Unit]
Description=Nettoyage des sessions web expirées
After=network.target

[Service]
Type=oneshot
User=www-data
Group=www-data
ExecStart=/srv/scripts/clean-sessions.sh
```

**Étape 3 : le fichier timer**

```ini
# /etc/systemd/system/clean-sessions.timer
[Unit]
Description=Nettoyage des sessions - toutes les heures
Requires=clean-sessions.service

[Timer]
OnCalendar=hourly
RandomizedDelaySec=120
Persistent=true

[Install]
WantedBy=timers.target
```

**Étape 4 : activation**

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now clean-sessions.timer
# Vérification
systemctl list-timers clean-sessions.timer
```

#### Exercice 3

Vous devez créer un timer systemd pour générer un rapport
hebdomadaire chaque lundi à 8h00. Le rapport est produit par le
script `/srv/scripts/weekly-report.sh`, qui doit s'exécuter en tant
qu'utilisateur `analytics` et groupe `analytics`.

Rédigez les deux fichiers nécessaires (`weekly-report.service` et
`weekly-report.timer`) et listez les commandes d'activation.

##### Correction exercice 3 {collapsible="true"}

**Fichier service :**

```ini
# /etc/systemd/system/weekly-report.service
[Unit]
Description=Génération du rapport hebdomadaire
After=network.target

[Service]
Type=oneshot
User=analytics
Group=analytics
ExecStart=/srv/scripts/weekly-report.sh
WorkingDirectory=/srv/scripts
```

**Fichier timer :**

```ini
# /etc/systemd/system/weekly-report.timer
[Unit]
Description=Rapport hebdomadaire - chaque lundi à 8h00
Requires=weekly-report.service

[Timer]
OnCalendar=Mon *-*-* 08:00:00
RandomizedDelaySec=60
Persistent=true

[Install]
WantedBy=timers.target
```

**Commandes d'activation :**

```bash
# Recharger la configuration systemd
sudo systemctl daemon-reload

# Activer et démarrer le timer
sudo systemctl enable --now weekly-report.timer

# Vérifier que le timer est bien actif
systemctl status weekly-report.timer

# Vérifier la prochaine exécution
systemctl list-timers weekly-report.timer

# Tester le service manuellement
sudo systemctl start weekly-report.service

# Consulter les logs
journalctl -u weekly-report.service --since "1 hour ago"
```

**Pourquoi `Persistent=true` ?** Si le système est éteint le lundi
matin à 8h00 (maintenance, panne), systemd rattrapera l'exécution
manquée dès le prochain démarrage. Sans cette option, le rapport
de la semaine serait tout simplement perdu.

---

### Cron ou timer systemd : lequel choisir ?

Les deux outils coexistent sur les systèmes Linux modernes. Voici
les critères pour faire le bon choix :

**Préférez cron quand :**

- La tâche est simple (une ligne de commande)
- Vous avez besoin d'une syntaxe universelle, portable sur
  tous les systèmes Unix (y compris macOS et BSD)
- Vous gérez des tâches dans le contexte d'un utilisateur
  non-root sans accès sudo
- Vous voulez une solution rapide à mettre en place

**Préférez les timers systemd quand :**

- Vous avez besoin de logs centralisés et consultables avec
  `journalctl`
- Vous voulez pouvoir consulter l'heure de la dernière
  exécution et la prochaine avec `systemctl list-timers`
- La tâche est complexe et déjà gérée comme un service systemd
- Vous avez besoin de `Persistent=true` pour rattraper les
  exécutions manquées
- Vous déployez sur des infrastructures modernes où systemd
  est la norme
- Vous voulez éviter les écueils liés au PATH de cron

---

## Exercice final

Vous travaillez sur un serveur de production qui héberge une
application Node.js. Le chef de projet vous demande de mettre en
place deux automatisations critiques via systemd :

**Automatisation 1 : cleanup des images uploadées**
Le script `/srv/app/scripts/cleanup-images.sh` supprime les images
temporaires de plus de 48h dans `/srv/app/uploads/tmp/`. Il doit
s'exécuter tous les jours à 4h00, en tant qu'utilisateur `nodeapp`,
groupe `nodeapp`. L'exécution manquée (si le serveur était éteint)
doit être rattrapée au prochain démarrage.

**Automatisation 2 : ping de monitoring**
Le script `/srv/app/scripts/heartbeat.sh` envoie un signal à votre
outil de monitoring externe (Uptime Kuma, Healthchecks.io, etc.),
permettant de détecter si votre application s'est arrêtée. Il doit
s'exécuter toutes les minutes.

Créez les quatre fichiers nécessaires (deux services, deux timers)
avec les commandes d'activation complètes.

### Correction exercice final {collapsible="true"}

**Automatisation 1 : cleanup-images**

```ini
# /etc/systemd/system/cleanup-images.service
[Unit]
Description=Nettoyage des images uploadées temporaires (>48h)
After=network.target

[Service]
Type=oneshot
User=nodeapp
Group=nodeapp
ExecStart=/srv/app/scripts/cleanup-images.sh
WorkingDirectory=/srv/app/scripts
```

```ini
# /etc/systemd/system/cleanup-images.timer
[Unit]
Description=Cleanup images - chaque nuit à 4h00
Requires=cleanup-images.service

[Timer]
OnCalendar=*-*-* 04:00:00
RandomizedDelaySec=300
Persistent=true

[Install]
WantedBy=timers.target
```

**Automatisation 2 : heartbeat**

```ini
# /etc/systemd/system/heartbeat.service
[Unit]
Description=Heartbeat vers le monitoring externe
After=network.target

[Service]
Type=oneshot
User=nodeapp
Group=nodeapp
ExecStart=/srv/app/scripts/heartbeat.sh
```

```ini
# /etc/systemd/system/heartbeat.timer
[Unit]
Description=Heartbeat monitoring - chaque minute
Requires=heartbeat.service

[Timer]
OnCalendar=minutely
Persistent=false

[Install]
WantedBy=timers.target
```

**Commandes d'activation :**

```bash
# Recharger systemd après ajout des fichiers
sudo systemctl daemon-reload

# Activer les deux timers
sudo systemctl enable --now cleanup-images.timer
sudo systemctl enable --now heartbeat.timer

# Vérifier l'état des deux timers
systemctl list-timers cleanup-images.timer heartbeat.timer

# Tester manuellement les services
sudo systemctl start cleanup-images.service
sudo systemctl start heartbeat.service

# Consulter les logs
journalctl -u cleanup-images.service -n 20
journalctl -u heartbeat.service -n 20
```

**Analyse des choix :**

- `Persistent=true` pour le cleanup : si le serveur est redémarré
  après 4h00, la tâche s'exécutera dès le boot pour récupérer
  l'exécution manquée.
- `Persistent=false` pour le heartbeat : il n'est pas utile de
  rattraper les heartbeats manqués. La prochaine exécution à la
  prochaine minute suffit.
- `RandomizedDelaySec=300` pour le cleanup (pas de délai pour
  le heartbeat) : ajouter un délai aléatoire de 0 à 5 minutes
  évite les pics de charge si plusieurs serveurs exécutent la même
  tâche en même temps.

## Conclusion de la partie

Les timers systemd apportent une couche de robustesse et de visibilité
que cron ne peut pas offrir nativement. Avec `journalctl`, vous avez
accès à l'historique complet des exécutions. Avec `systemctl
list-timers`, vous voyez d'un coup d'œil l'état de toute votre
planification. Et avec `Persistent=true`, vous ne perdez plus jamais
une exécution à cause d'un redémarrage serveur.

La distinction clé à retenir est architecturale : un timer systemd
sépare le *quand* (le fichier `.timer`) du *quoi* (le fichier
`.service`). Cette séparation permet aussi de déclencher le service
manuellement pour tester, indépendamment du timer. Vous disposez
maintenant de tous les outils pour automatiser fiablement vos tâches
de maintenance et d'exploitation.
