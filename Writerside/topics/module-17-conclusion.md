# Conclusion

## Récapitulatif du module

Ce module vous a accompagné dans la découverte de deux outils
complémentaires pour automatiser les tâches récurrentes sur un
serveur Linux.

**La partie 1** vous a présenté cron, le planificateur Unix classique.
Vous avez appris à lire et écrire des expressions cron (les cinq
champs minute/heure/jour/mois/semaine), à gérer votre crontab avec
`crontab -e`, et à capturer les sorties de vos tâches dans des
fichiers de logs. Les bonnes pratiques essentielles — chemins absolus,
variables d'environnement, commentaires, redirections — ont été
illustrées par des cas concrets de serveur de production.

**La partie 2** vous a introduit aux timers systemd, l'alternative
moderne qui s'intègre dans l'écosystème systemd. Vous avez créé des
paires service/timer, maîtrisé la syntaxe `OnCalendar`, et appris
à utiliser `journalctl` pour consulter l'historique d'exécution et
`systemctl list-timers` pour surveiller l'état de votre planification.
La directive `Persistent=true` garantit qu'aucune exécution n'est
perdue en cas de redémarrage serveur.

**Le TP** vous a permis d'assembler ces connaissances dans un scénario
réaliste : scripts de nettoyage, sauvegarde avec rotation, health
check périodique, et rotation de logs via systemd. C'est exactement
le type de configuration que vous rencontrerez sur les serveurs de
production dans votre carrière.

### Retour sur les objectifs

Les objectifs fixés en introduction sont tous couverts :

- Lire, écrire et interpréter une expression cron → partie 1,
  section "La syntaxe des expressions cron"
- Créer et gérer une crontab utilisateur → partie 1, section
  "Gérer la crontab avec `crontab`"
- Capturer les sorties d'une tâche cron → partie 1, section
  "Capturer les sorties d'une tâche cron"
- Créer un timer systemd → partie 2, sections "Créer un service"
  et "Créer le timer"
- Mettre en place une rotation de sauvegardes → TP, étape 2.2
- Diagnostiquer une tâche planifiée défaillante → partie 1 (logs
  cron), partie 2 (journalctl)

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Dans une expression cron, quelle syntaxe
représente "toutes les 10 minutes" ?

A. `10 * * * *`
B. `*/10 * * * *`
C. `0/10 * * * *`
D. `* */10 * * *`

---

**Question 2** : Vous créez un fichier timer systemd. Quelle
directive définit la planification calendaire ?

A. `ExecStart=`
B. `WantedBy=`
C. `OnCalendar=`
D. `After=`

---

**Question 3** : Dans une crontab, que fait la redirection
`>> /var/log/task.log 2>&1` ?

A. Écrase le fichier de log à chaque exécution et n'y enregistre
   que les erreurs
B. Ajoute la sortie standard au fichier de log et ignore les erreurs
C. Ajoute la sortie standard et les erreurs à la fin du fichier
   de log existant
D. Redirige les erreurs vers stdout et ignore le fichier de log

---

**Question 4** : Quelle commande affiche les timers systemd actifs
avec leur prochaine exécution prévue ?

A. `systemctl status timers`
B. `journalctl --timers`
C. `systemctl list-units --type=timer`
D. `systemctl list-timers`

---

**Question 5** : Vous avez configuré une tâche cron mais elle ne
s'exécute pas. Quelle est la cause la plus fréquente ?

A. Le daemon cron n'est pas installé sur les systèmes modernes
B. La commande utilise un chemin relatif ou une commande absente
   du PATH de cron
C. La crontab doit être redémarrée manuellement après modification
D. Les crontabs utilisateur ne fonctionnent que pour root

---

### Questions ouvertes

**Question 1** : Quelles sont les différences principales entre
cron et les timers systemd ? Dans quel cas choisiriez-vous l'un
plutôt que l'autre ?

**Question 2** : Vous mettez en place un script de backup qui
s'exécute chaque nuit via cron. Décrivez les étapes et les éléments
à inclure pour que ce backup soit fiable et maintenable en production.

**Question 3** : La directive `Persistent=true` dans un timer
systemd, qu'est-ce qu'elle fait concrètement et dans quels cas
est-elle utile ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **B**

`*/10 * * * *` signifie "toutes les 10 minutes" grâce à la notation
pas (`*/n`). La réponse A (`10 * * * *`) signifie "à la 10ème minute
de chaque heure" (donc une fois par heure, et non toutes les 10
minutes). La réponse C (`0/10`) n'est pas une syntaxe cron valide
sur tous les systèmes. La réponse D (`* */10 * * *`) signifie
"chaque minute des heures qui sont un multiple de 10".

#### Réponse 2 : **C**

`OnCalendar=` est la directive qui définit la planification calendaire
d'un timer systemd. `ExecStart=` appartient au fichier service et
indique la commande à exécuter. `WantedBy=` définit la cible
systemd (généralement `timers.target`). `After=` définit les
dépendances de démarrage.

#### Réponse 3 : **C**

`>> fichier` redirige stdout en ajout (sans écraser le fichier
existant). `2>&1` redirige stderr vers le même endroit que stdout,
c'est-à-dire le fichier. La combinaison `>> fichier 2>&1` ajoute
donc stdout ET stderr à la fin du fichier de log. C'est le pattern
recommandé pour les crontabs car il préserve l'historique et capture
toutes les sorties.

#### Réponse 4 : **D**

`systemctl list-timers` est la commande dédiée à l'affichage des
timers actifs avec leur prochaine et dernière exécution. La réponse
C (`systemctl list-units --type=timer`) fonctionne aussi mais affiche
moins d'informations. Les réponses A et B ne sont pas des commandes
valides.

#### Réponse 5 : **B**

Le problème le plus courant avec cron est l'utilisation de chemins
relatifs ou de commandes présentes dans le PATH de l'utilisateur
mais absentes du PATH minimal de cron (`/usr/local/sbin:/usr/local/bin:
/sbin:/bin:/usr/sbin:/usr/bin`). La solution est d'utiliser des
chemins absolus ou de définir la variable `PATH` en tête de crontab.

### Réponses aux questions ouvertes

#### Réponse 1

Cron et les timers systemd remplissent le même rôle, mais avec des
approches différentes. Cron utilise une syntaxe compacte en cinq
champs, est universel (présent sur tous les systèmes Unix/Linux), et
ne nécessite qu'une seule ligne de configuration. Ses limites sont
un environnement d'exécution minimal et des logs dispersés dans des
fichiers séparés.

Les timers systemd s'intègrent dans l'écosystème systemd : les logs
sont centralisés et accessibles via `journalctl`, `systemctl
list-timers` donne une vue d'ensemble immédiate, et `Persistent=true`
permet de rattraper les exécutions manquées. En revanche, ils
nécessitent deux fichiers de configuration (service + timer), ce qui
est plus verbeux.

En pratique : choisir cron pour les tâches simples sur n'importe quel
système Unix, et les timers systemd pour des tâches critiques sur
des serveurs modernes où la traçabilité et la robustesse priment.

#### Réponse 2

Pour un backup nocturne fiable en production, il faut soigner les
points suivants. Le script doit utiliser `set -euo pipefail` pour
s'arrêter dès la première erreur, horodater chaque message, et
retourner un code d'erreur non nul en cas d'échec. Il doit implémenter
une rotation pour ne pas saturer le disque (par exemple `find
BACKUP_DIR -mtime +7 -delete`). La crontab doit utiliser des chemins
absolus, définir `PATH` et `MAILTO=""`, et rediriger stdout et stderr
avec `>> log 2>&1`. Enfin, il faut tester le script manuellement
avant de le planifier, et vérifier régulièrement que les archives
créées sont bien présentes et non corrompues.

#### Réponse 3

Sans `Persistent=true`, si un timer devait s'exécuter à un moment
où le système était éteint (maintenance, panne), cette exécution est
simplement ignorée. Avec `Persistent=true`, systemd mémorise la
dernière exécution du timer dans un fichier horodaté. Au prochain
démarrage, si l'heure d'exécution prévue est déjà passée, le service
est déclenché immédiatement pour rattraper l'exécution manquée.

Cette directive est utile pour les tâches critiques dont une
exécution manquée aurait des conséquences : backup de base de données
(risque de perte de données si un backup saute), renouvellement de
certificats SSL (le certificat pourrait expirer), ou synchronisation
de données. Elle est inutile, voire indésirable, pour les heartbeats
et les health checks où rattraper une exécution manquée n'a pas de
sens.

---

## Conclusion du module

### Ce que vous avez appris

Vous êtes maintenant capable d'automatiser les tâches récurrentes
sur un serveur Linux. Vous savez décoder n'importe quelle expression
cron (ces cinq champs qui font peur au premier abord), écrire et
organiser une crontab propre et documentée, et capturer les sorties
pour un diagnostic facile.

Vous avez aussi découvert les timers systemd, qui représentent
l'avenir de la planification sur Linux : mieux intégrés, plus visibles,
plus robustes. La commande `systemctl list-timers` vous donnera
toujours une image claire de ce qui doit s'exécuter et quand.

Les objectifs fixés sont atteints : vous pouvez lire et écrire des
expressions cron, gérer des crontabs utilisateur, créer des paires
service/timer systemd, mettre en place une rotation de sauvegardes
et diagnostiquer une tâche défaillante.

### Aller plus loin

Si vous souhaitez approfondir ce sujet, plusieurs pistes s'offrent
à vous. **Logrotate** est l'outil standard pour la rotation des logs
sur Linux : plus puissant que la suppression manuelle, il compresse,
archive, et notifie les services de recharger leurs fichiers de log.
**Anacron** complète cron sur les machines qui ne tournent pas 24h/24
(postes de travail) : il exécute les tâches manquées au prochain
démarrage, comme `Persistent=true` de systemd. Côté monitoring,
**Healthchecks.io** ou **Uptime Kuma** permettent de surveiller vos
tâches cron en attendant un signal périodique ("dead man's switch").

### Conseils pour la pratique professionnelle

Documentez systématiquement vos tâches planifiées : une crontab
sans commentaires est un piège pour vos collègues (et pour vous
dans six mois). Testez toujours vos scripts manuellement avant de
les planifier, et simulez l'environnement minimal de cron avec
`env -i` pour éviter les mauvaises surprises. Mettez en place un
monitoring de vos tâches critiques : savoir qu'un backup a échoué
à 3h du matin, c'est mieux que de le découvrir lors d'un incident
de production. Enfin, vérifiez régulièrement que vos sauvegardes
sont réellement restaurables — une sauvegarde non testée n'est pas
une sauvegarde.

### Ressources complémentaires

- **crontab.guru** (https://crontab.guru/) : vérificateur visuel
  d'expressions cron indispensable
- **systemd.timer man page** : `man systemd.timer` — référence
  complète de la syntaxe des timers systemd
- **systemd-analyze** : `systemd-analyze calendar "expression"`
  pour valider vos expressions `OnCalendar`
- **logrotate** : `man logrotate` — la solution standard pour la
  rotation des logs applicatifs
- **Healthchecks.io** (https://healthchecks.io/) : monitoring de
  tâches cron avec alertes en cas d'exécution manquée

### Mot de fin

L'automatisation est l'une des compétences qui distingue un
développeur capable de livrer des applications en production d'un
développeur qui ne fait que les écrire. Un serveur qui se maintient
lui-même, qui sauvegarde ses données automatiquement et qui vous
alerte en cas de problème est un serveur serein. Vous venez d'acquérir
les outils pour construire ce type d'infrastructure. Ne sous-estimez
pas cette compétence : dans votre carrière, elle vous économisera
des nuits de stress et fera de vous un contributeur précieux pour
n'importe quelle équipe technique.
