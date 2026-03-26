# Partie 1 — cron, le planificateur Unix

## Introduction

Avez-vous déjà réalisé que certaines tâches de maintenance sur un
serveur doivent se répéter avec une précision d'horloger, sans que
personne ne soit là pour appuyer sur un bouton ? C'est exactement la
mission de **cron**, l'un des outils les plus anciens et les plus
fiables de l'écosystème Unix.

Cron est un démon (un processus qui tourne en arrière-plan) qui
se réveille chaque minute, consulte une liste de tâches planifiées
et exécute celles dont le moment est venu. Cette liste s'appelle
la **crontab** (contraction de *cron table*).

L'analogie parfaite est celle d'un agenda électronique ultra-précis.
Vous inscrivez vos rendez-vous une fois (avec la récurrence voulue),
et l'agenda vous envoie des rappels — ou plutôt, exécute des actions
— automatiquement. La différence avec votre agenda personnel, c'est
que cron peut gérer des récurrences très fines : toutes les cinq
minutes, le deuxième mardi du mois, ou uniquement les jours ouvrables.

### La syntaxe des expressions cron

Lorsque vous configurez une tâche planifiée dans cron, vous devez lui
indiquer *quand* elle doit s'exécuter. Cette information est encodée
dans une **expression cron**, composée de cinq champs séparés par des
espaces, suivis de la commande à exécuter.

```
┌─────────── minute (0–59)
│ ┌─────────── heure (0–23)
│ │ ┌─────────── jour du mois (1–31)
│ │ │ ┌─────────── mois (1–12)
│ │ │ │ ┌─────────── jour de la semaine (0–7, 0 et 7 = dimanche)
│ │ │ │ │
* * * * * commande_a_executer
```

Chaque champ peut contenir :

- `*` : n'importe quelle valeur ("chaque minute", "chaque heure"…)
- Un nombre : une valeur précise (`30` = à 30 minutes)
- `*/n` : un pas (`*/5` = toutes les 5 unités)
- `a-b` : une plage (`1-5` = de lundi à vendredi)
- `a,b,c` : une liste de valeurs (`1,15,30` = à 1h, 15h et 30h)

Voici quelques expressions pour illustrer la logique :

```
# Chaque minute
* * * * * commande

# Tous les jours à 2h30
30 2 * * * commande

# Toutes les 15 minutes
*/15 * * * * commande

# Chaque lundi à 9h00
0 9 * * 1 commande

# Le 1er de chaque mois à minuit
0 0 1 * * commande

# Du lundi au vendredi à 8h et 18h
0 8,18 * * 1-5 commande
```

<note>
L'outil en ligne <strong>crontab.guru</strong>
(https://crontab.guru/) permet de visualiser et vérifier
n'importe quelle expression cron en langage naturel.
Indispensable pour éviter les erreurs.
</note>

#### Exemple pratique {id="exemple-pratique-1"}

Supposons que vous vouliez sauvegarder votre base de données chaque
nuit à 3h15. Vous connaissez le script à exécuter. Voici comment
construire l'expression cron pas à pas :

- Minute : 15
- Heure : 3
- Jour du mois : `*` (tous les jours)
- Mois : `*` (tous les mois)
- Jour de la semaine : `*` (tous les jours)

Ce qui donne :

```
15 3 * * * /home/deploy/scripts/backup-db.sh
```

#### Exercice 1

Vous devez planifier les tâches suivantes. Écrivez l'expression cron
correspondant à chacune :

1. Nettoyer les fichiers temporaires toutes les heures, pile à la
   minute zéro
2. Générer un rapport chaque vendredi à 17h45
3. Vérifier la connectivité réseau toutes les 5 minutes
4. Exécuter une synchronisation de fichiers le 1er et le 15 de
   chaque mois à 4h00

##### Correction exercice 1 {collapsible="true"}

Voici les expressions cron correspondantes :

**1. Nettoyage toutes les heures à minute zéro**

```
# Minute 0, chaque heure, chaque jour
0 * * * * /home/user/scripts/clean-tmp.sh
```

Le `0` en première position signifie "à la 0ème minute", c'est-à-dire
pile à l'heure ronde. L'étoile en deuxième position signifie "chaque
heure".

**2. Rapport chaque vendredi à 17h45**

```
# Minute 45, heure 17, n'importe quel jour du mois, n'importe quel
# mois, vendredi (5)
45 17 * * 5 /home/user/scripts/generate-report.sh
```

Le jour de la semaine `5` correspond au vendredi (0 = dimanche,
1 = lundi, …, 5 = vendredi, 6 = samedi).

**3. Vérification toutes les 5 minutes**

```
# Toutes les 5 minutes
*/5 * * * * /home/user/scripts/check-connectivity.sh
```

La notation `*/5` signifie "toutes les 5 unités", ici toutes les
5 minutes.

**4. Synchronisation le 1er et le 15 à 4h00**

```
# Minute 0, heure 4, jours 1 et 15, tous les mois
0 4 1,15 * * /home/user/scripts/sync-files.sh
```

La virgule dans le champ du jour du mois permet de lister plusieurs
valeurs.

---

### Gérer la crontab avec `crontab`

La commande `crontab` est votre interface principale pour créer et
gérer vos tâches planifiées. Chaque utilisateur du système dispose de
sa propre crontab, stockée dans `/var/spool/cron/crontabs/`.

```bash
# Éditer la crontab de l'utilisateur courant
crontab -e

# Afficher la crontab sans l'éditer
crontab -l

# Supprimer toute la crontab (attention, irréversible !)
crontab -r

# Éditer la crontab d'un autre utilisateur (nécessite root)
sudo crontab -u www-data -e
```

Lorsque vous lancez `crontab -e` pour la première fois, le système
vous demande de choisir un éditeur (généralement nano par défaut).
Après votre sélection, un fichier temporaire s'ouvre avec quelques
lignes de commentaires explicatifs. Ajoutez vos tâches à la suite,
sauvegardez et quittez : cron rechargera automatiquement la
configuration.

La crontab système se trouve dans `/etc/crontab` et dans le répertoire
`/etc/cron.d/`. Les administrateurs y ajoutent des tâches qui
s'exécutent en tant qu'utilisateur spécifique. Sa syntaxe comporte un
champ supplémentaire (l'utilisateur) entre les cinq champs temporels
et la commande :

```
# Syntaxe de /etc/crontab :
# min heure jour mois semaine utilisateur commande
0 2 * * * root /usr/local/bin/backup-system.sh
```

Il existe aussi des répertoires spéciaux qui simplifient encore les
choses :

```
/etc/cron.hourly/    → scripts exécutés chaque heure
/etc/cron.daily/     → scripts exécutés chaque jour
/etc/cron.weekly/    → scripts exécutés chaque semaine
/etc/cron.monthly/   → scripts exécutés chaque mois
```

Pour utiliser ces répertoires, il suffit de déposer un script
exécutable (sans extension `.sh`) dans le répertoire correspondant.
Pas de syntaxe cron à maîtriser, c'est la solution la plus simple
pour des tâches aux fréquences standards.

```bash
# Exemple : rendre un script de nettoyage quotidien
sudo cp clean-logs.sh /etc/cron.daily/clean-logs
sudo chmod +x /etc/cron.daily/clean-logs
```

#### Exemple pratique {id="exemple-pratique-2"}

Voici une crontab typique pour un serveur d'application en production.
Elle illustre plusieurs patterns courants :

```
# Crontab de l'utilisateur deploy
# Éditer avec : crontab -e

# Variables d'environnement
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=""

# Sauvegarde de la base de données chaque nuit à 2h00
0 2 * * * /home/deploy/scripts/backup-db.sh \
    >> /var/log/backup-db.log 2>&1

# Nettoyage des fichiers de session expirés toutes les heures
0 * * * * find /var/www/app/sessions -mmin +60 -delete \
    >> /var/log/clean-sessions.log 2>&1

# Health check toutes les 5 minutes
*/5 * * * * /home/deploy/scripts/health-check.sh \
    >> /var/log/health-check.log 2>&1

# Rapport hebdomadaire chaque lundi à 8h00
0 8 * * 1 /home/deploy/scripts/weekly-report.sh \
    >> /var/log/reports.log 2>&1
```

<tip>
La variable <code>MAILTO=""</code> désactive l'envoi d'emails par
cron (il essaie d'envoyer un email avec la sortie de chaque commande
par défaut). Il vaut mieux capturer les sorties dans des fichiers
de logs comme montré ci-dessus.
</tip>

---

### Capturer les sorties d'une tâche cron

Un problème courant avec cron : comment savoir si une tâche s'est
bien exécutée, et si elle a produit des erreurs ? Par défaut, si la
commande produit une sortie, cron essaie de l'envoyer par email à
l'utilisateur — ce qui échoue souvent sur un serveur sans serveur
mail configuré.

La bonne pratique est de rediriger explicitement les sorties vers
des fichiers de logs :

```bash
# Rediriger stdout et stderr dans le même fichier
0 2 * * * /scripts/backup.sh >> /var/log/backup.log 2>&1

# Utiliser tee pour voir la sortie ET l'écrire dans un log
0 2 * * * /scripts/backup.sh 2>&1 | tee -a /var/log/backup.log

# Ignorer toutes les sorties (déconseillé en production)
0 2 * * * /scripts/backup.sh > /dev/null 2>&1

# Horodater chaque exécution dans le log
0 2 * * * echo "=== $(date) ===" >> /var/log/backup.log && \
    /scripts/backup.sh >> /var/log/backup.log 2>&1
```

Pour diagnostiquer une tâche cron qui ne semble pas fonctionner,
vous pouvez aussi consulter les logs du daemon cron lui-même :

```bash
# Logs du daemon cron (selon la distribution)
sudo journalctl -u cron
sudo tail -f /var/log/syslog | grep cron
sudo tail -f /var/log/cron.log
```

<warning>
Une erreur très fréquente avec cron : une commande qui fonctionne
parfaitement dans votre terminal échoue dans cron. La raison est
que cron utilise un environnement minimal. La variable
<code>PATH</code> est réduite et ne contient pas
<code>/usr/local/bin</code>. Utilisez toujours des chemins absolus
dans vos crontabs, ou définissez la variable <code>PATH</code> en
début de crontab.
</warning>

#### Exercice 2

Vous gérez un serveur web. Voici les tâches à automatiser :

1. Votre script `/home/admin/scripts/renew-certs.sh` doit s'exécuter
   deux fois par jour (à 4h00 et à 16h00) pour tenter le renouvellement
   des certificats SSL. Sa sortie doit être enregistrée dans
   `/var/log/certbot.log`.

2. Votre script `/home/admin/scripts/clean-uploads.sh` supprime les
   fichiers uploadés temporaires de plus de 24h. Il doit tourner
   chaque nuit à 1h30. Les erreurs éventuelles doivent être visibles
   dans le log.

Rédigez la crontab complète avec les bonnes redirections.

##### Correction exercice 2 {collapsible="true"}

```
# Crontab de admin - serveur web
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=""

# Renouvellement des certificats SSL à 4h et 16h
0 4,16 * * * /home/admin/scripts/renew-certs.sh \
    >> /var/log/certbot.log 2>&1

# Nettoyage des uploads temporaires à 1h30
30 1 * * * /home/admin/scripts/clean-uploads.sh \
    >> /var/log/clean-uploads.log 2>&1
```

**Points importants de cette correction :**

- Les variables `SHELL` et `PATH` garantissent un environnement
  cohérent pour les scripts.
- `MAILTO=""` évite les tentatives d'envoi d'email.
- `0 4,16 * * *` utilise la notation virgule pour exécuter à 4h00
  et à 16h00.
- `>> fichier 2>&1` redirige stdout (ajout) ET stderr dans le même
  fichier de log.
- Notez le caractère `\` pour couper les longues lignes de façon
  lisible dans la crontab.

---

### Environnement et bonnes pratiques

Quelques règles à suivre pour des crontabs maintenables et fiables :

**Toujours utiliser des chemins absolus**

```bash
# Mauvais : dépend du PATH de cron
0 2 * * * backup.sh

# Bien : chemin absolu
0 2 * * * /home/deploy/scripts/backup.sh
```

**Tester vos scripts avant de les planifier**

```bash
# Tester en simulant l'environnement minimal de cron
env -i SHELL=/bin/bash PATH=/usr/local/sbin:/usr/local/bin:/sbin:\
/bin:/usr/sbin:/usr/bin bash /home/deploy/scripts/backup.sh
```

**Éviter les chevauchements pour les tâches longues**

Si une tâche prend plus de temps que prévu, elle peut chevaucher
la prochaine exécution. Utilisez `flock` pour éviter ce problème :

```bash
# Verrou exclusif : n'exécute pas si déjà en cours
*/5 * * * * flock -n /tmp/healthcheck.lock \
    /home/deploy/scripts/health-check.sh
```

**Documenter sa crontab avec des commentaires**

```bash
# Les commentaires commencent par #
# Décrivez chaque tâche : quoi, pourquoi, qui contacter si problème

# Backup DB - Contact : dba@exemple.fr en cas de problème
0 2 * * * /scripts/backup-db.sh >> /var/log/backup-db.log 2>&1
```

---

## Exercice final

Vous êtes développeur sur une application web de gestion de
commandes. Votre équipe vous demande de mettre en place l'ensemble
des tâches planifiées pour le serveur de production. Voici le cahier
des charges :

1. **Backup quotidien** : le script `/srv/scripts/backup-db.sh`
   doit s'exécuter chaque nuit à 3h00. Les logs doivent aller dans
   `/var/log/backups/db-backup.log`.

2. **Nettoyage hebdomadaire** : le script `/srv/scripts/clean-old-orders.sh`
   archive les commandes de plus de 2 ans. Il doit tourner chaque
   dimanche à 2h00.

3. **Health check** : le script `/srv/scripts/check-app.sh` vérifie
   que l'application répond sur le port 3000. Il doit s'exécuter
   toutes les 2 minutes. Ses sorties vont dans
   `/var/log/health-check.log`.

4. **Rapport mensuel** : le script `/srv/scripts/monthly-report.sh`
   génère des statistiques de commandes. Il doit s'exécuter le
   premier jour de chaque mois à 7h30.

5. **Rotation des logs** : le script `/srv/scripts/rotate-logs.sh`
   compresse et archive les logs. Il doit tourner chaque jour à
   23h50 pour archiver la journée avant minuit.

Rédigez la crontab complète, correctement commentée, avec les
redirections appropriées et les variables d'environnement nécessaires.

### Correction exercice final {collapsible="true"}

```
# Crontab de l'utilisateur deploy — serveur de production
# Application de gestion de commandes
# Dernière mise à jour : configuration initiale
#
# En cas de problème : contacter l'équipe ops

# Environnement
SHELL=/bin/bash
PATH=/usr/local/sbin:/usr/local/bin:/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=""

# ─────────────────────────────────────────────────────────────
# BACKUPS
# ─────────────────────────────────────────────────────────────

# Backup de la base de données - chaque nuit à 3h00
# Contact : dba@exemple.fr
0 3 * * * /srv/scripts/backup-db.sh \
    >> /var/log/backups/db-backup.log 2>&1

# ─────────────────────────────────────────────────────────────
# MAINTENANCE
# ─────────────────────────────────────────────────────────────

# Archivage des commandes anciennes - chaque dimanche à 2h00
0 2 * * 0 /srv/scripts/clean-old-orders.sh \
    >> /var/log/clean-old-orders.log 2>&1

# Rotation des logs - chaque jour à 23h50
50 23 * * * /srv/scripts/rotate-logs.sh \
    >> /var/log/rotate-logs.log 2>&1

# ─────────────────────────────────────────────────────────────
# MONITORING
# ─────────────────────────────────────────────────────────────

# Health check de l'application - toutes les 2 minutes
*/2 * * * * flock -n /tmp/healthcheck.lock \
    /srv/scripts/check-app.sh >> /var/log/health-check.log 2>&1

# ─────────────────────────────────────────────────────────────
# RAPPORTS
# ─────────────────────────────────────────────────────────────

# Rapport mensuel - le 1er de chaque mois à 7h30
30 7 1 * * /srv/scripts/monthly-report.sh \
    >> /var/log/reports/monthly.log 2>&1
```

**Analyse de la solution :**

- Les commentaires de section (`# ───`) organisent visuellement la
  crontab : indispensable dès qu'on dépasse trois ou quatre tâches.
- Le `flock` sur le health check évite d'accumuler des processus si
  l'application met du temps à répondre. Avec une exécution toutes
  les 2 minutes, un timeout de 90 secondes pourrait provoquer un
  chevauchement sans cette protection.
- Le backup à 3h00 (et non 2h00) est volontaire : on laisse une
  fenêtre après minuit pour que d'éventuelles tâches du système
  se terminent, et on évite 2h00 qui est souvent choisi par défaut
  et peut créer de la concurrence sur des serveurs partagés.
- La rotation des logs à 23h50 plutôt qu'à minuit garantit que
  les logs de la journée sont archivés avant que d'autres processus
  ne commencent à écrire les logs du lendemain.

## Conclusion de la partie

Cron est un outil d'une remarquable simplicité : cinq champs, une
commande, et votre tâche s'exécute automatiquement aux moments
voulus. Vous avez appris à déchiffrer et construire des expressions
cron, à gérer votre crontab avec `crontab -e`, et à capturer
correctement les sorties pour un diagnostic facile.

Les bonnes pratiques retenues sont les suivantes : toujours utiliser
des chemins absolus, définir les variables d'environnement en tête
de crontab, rediriger stdout et stderr dans des fichiers de logs,
et commenter abondamment chaque tâche. Ces habitudes vous éviteront
de nombreuses heures de débogage. Dans la partie suivante, vous
découvrirez les timers systemd, une alternative moderne qui offre
des fonctionnalités supplémentaires tout en s'intégrant mieux
dans l'écosystème des systèmes Linux actuels.
