# Conclusion

Ce module vous a guidé à travers l'un des outils les plus
incontournables de l'administration Linux moderne : systemd et
ses commandes associées. Vous êtes partis de la compréhension
des fondations (qu'est-ce que PID 1, qu'est-ce qu'une unité) pour
arriver à la création de services personnalisés et à l'analyse
de journaux en production. Voyons comment les différentes parties
du module vous ont permis d'atteindre les objectifs annoncés.

L'objectif "expliquer le rôle de systemd" a été couvert dans la
**partie 1**, avec la notion de PID 1, les types d'unités, et
l'anatomie d'un fichier `.service`. L'objectif "utiliser systemctl
pour gérer les services" a été traité en profondeur dans la
**partie 2**, de `systemctl start` à la création complète d'un
fichier d'unité avec utilisateur dédié et fichier d'environnement.
L'objectif "consulter et filtrer les journaux avec journalctl" a
été l'objet de toute la **partie 3**, du filtrage simple par service
à l'export en JSON pour analyse. Enfin, le **TP** a réuni tous ces
objectifs dans un scénario de déploiement professionnel réaliste.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle est la commande correcte pour activer un
service au démarrage du système ET le démarrer immédiatement ?

A. `systemctl start --boot nginx`
B. `systemctl enable nginx && systemctl start nginx`
C. `systemctl enable --now nginx`
D. `systemctl activate nginx`

---

**Question 2** : Dans un fichier d'unité systemd, dans quelle
section doit-on placer la directive `ExecStart=` ?

A. `[Unit]`
B. `[Install]`
C. `[Start]`
D. `[Service]`

---

**Question 3** : Quelle commande permet de suivre les logs d'un
service en temps réel, à la manière de `tail -f` ?

A. `journalctl -u monservice --watch`
B. `journalctl -u monservice -f`
C. `journalctl -u monservice -r`
D. `journalctl -u monservice --live`

---

**Question 4** : Vous modifiez le fichier
`/etc/systemd/system/monapp.service`. Quelle commande devez-vous
exécuter avant de redémarrer le service pour que la modification
soit prise en compte ?

A. `systemctl reload monapp`
B. `systemctl refresh`
C. `systemctl daemon-reload`
D. Aucune, systemd détecte automatiquement les changements

---

**Question 5** : Un service est en état `failed`. Vous avez corrigé
le problème. Quelle commande permet de réinitialiser cet état
d'échec avant de redémarrer le service ?

A. `systemctl clear-failed monapp`
B. `systemctl reset-failed monapp`
C. `systemctl unfail monapp`
D. `systemctl force-start monapp`

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre `systemctl restart`
et `systemctl reload` pour un service comme Nginx. Dans quel cas
préférez-vous l'un ou l'autre en production ?

**Question 2** : Quelles sont les bonnes pratiques de sécurité
à respecter lors de la création d'un fichier d'unité systemd pour
une application web en production ? Citez au moins trois directives
ou pratiques importantes.

**Question 3** : Vous êtes réveillé à 3h du matin par une alerte :
votre API Node.js ne répond plus. Décrivez les commandes `journalctl`
que vous utiliseriez pour diagnostiquer le problème, dans l'ordre
où vous les exécuteriez.

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`systemctl enable --now nginx` est la forme compacte qui combine
l'activation au démarrage (création du lien symbolique dans la cible
`multi-user.target`) et le démarrage immédiat du service. La réponse
B est techniquement correcte mais verbeuse. Les réponses A et D ne
sont pas des syntaxes valides de `systemctl`.

#### Réponse 2 : **D**

La section `[Service]` contient tout ce qui concerne le comportement
du processus : commandes de démarrage (`ExecStart`), d'arrêt
(`ExecStop`), de rechargement (`ExecReload`), l'utilisateur sous
lequel tourner (`User`), le répertoire de travail
(`WorkingDirectory`), etc. La section `[Unit]` contient les
métadonnées et dépendances, `[Install]` la configuration d'activation.

#### Réponse 3 : **B**

`journalctl -u monservice -f` suit les logs en temps réel. L'option
`-f` est l'équivalent de `tail -f` pour le journal systemd. Elle
est indispensable pour observer ce qui se passe pendant le démarrage
d'un service ou lors du diagnostic d'une panne intermittente.

#### Réponse 4 : **C**

`systemctl daemon-reload` est obligatoire après toute modification
d'un fichier d'unité. Sans cette commande, systemd continue d'utiliser
la version en mémoire de l'ancienne configuration. Cette erreur est
très courante : on modifie le fichier, on redémarre le service,
et les changements ne sont pas appliqués. Toujours penser à
`daemon-reload` avant de `restart`.

#### Réponse 5 : **B**

`systemctl reset-failed monapp` efface l'état d'échec enregistré
par systemd. Cet état persiste même après correction du problème
pour vous permettre de l'analyser. Sans `reset-failed`, le compteur
`StartLimitBurst` peut empêcher systemd de redémarrer le service
si la limite de tentatives a été atteinte.

---

### Réponses aux questions ouvertes

#### Réponse 1

`systemctl restart` effectue un arrêt puis un démarrage complet
du service. Pendant l'arrêt, toutes les connexions en cours sont
coupées, ce qui peut provoquer des erreurs temporaires visibles
des utilisateurs. `systemctl reload` envoie un signal au processus
(généralement `SIGHUP`) pour qu'il relise sa configuration sans
s'arrêter, sans interrompre les connexions actives.

En production, on préfère `reload` dès que le service le supporte :
Nginx, Apache, PostgreSQL, et de nombreux autres serveurs supportent
le rechargement à chaud. On utilise `restart` uniquement quand un
rechargement n'est pas possible (mise à jour du binaire, changement
de configuration nécessitant un redémarrage complet). La commande
`reload-or-restart` permet d'automatiser ce choix.

#### Réponse 2

Les bonnes pratiques essentielles pour un fichier d'unité en
production sont les suivantes.

Premièrement, utiliser un utilisateur dédié sans shell avec
`User=nomutilisateur` et `Group=nomgroupe`, en ayant créé cet
utilisateur avec `useradd --system --no-create-home --shell /bin/false`.
Ne jamais laisser `User=root` ou omettre la directive.

Deuxièmement, stocker les variables d'environnement sensibles dans
un fichier `.env` séparé référencé via `EnvironmentFile=` plutôt
que directement dans le fichier d'unité (qui est lisible par tous).
Ce fichier doit avoir des permissions `600` et appartenir à
l'utilisateur du service.

Troisièmement, configurer un redémarrage automatique avec
`Restart=on-failure`, `RestartSec=5`, et une limite raisonnable
(`StartLimitBurst=5`, `StartLimitInterval=60`) pour éviter
une boucle infinie de redémarrages.

D'autres directives utiles : `NoNewPrivileges=true` interdit au
processus d'élever ses privilèges, `PrivateTmp=true` lui donne un
répertoire `/tmp` isolé.

#### Réponse 3

Voici l'ordre d'investigation recommandé :

```bash
# 1. Vérifier l'état immédiat du service
systemctl status api-monapp

# 2. Voir les logs récents (les 50 dernières lignes)
journalctl -u api-monapp -n 50 --no-pager

# 3. Chercher les erreurs des dernières heures
journalctl -u api-monapp --since "3 hours ago" -p err

# 4. Si le service dépend de Nginx ou d'une base de données,
#    vérifier leur état aussi
systemctl status nginx postgresql

# 5. Voir les logs croisés pour corréler les événements
journalctl -u api-monapp -u nginx --since "1 hour ago"

# 6. Si un crash est confirmé, chercher dans le démarrage
#    précédent ce qui s'est passé juste avant
journalctl -u api-monapp -b -1 -p err
```

---

## Conclusion du module

### Ce que vous avez appris

Vous avez acquis une compréhension solide de systemd, le système
qui orchestre tous les services de votre serveur Linux. Vous savez
maintenant que systemd est bien plus qu'un simple "lanceur de
programmes" : c'est un gestionnaire de dépendances, un superviseur
de processus, et un agrégateur de journaux.

Sur le plan pratique, vous êtes capable d'utiliser `systemctl`
pour l'ensemble du cycle de vie d'un service (démarrer, arrêter,
recharger, activer au démarrage), de lire et comprendre la sortie
de `systemctl status`, et de créer vos propres fichiers d'unités
pour déployer des applications Node.js ou tout autre type
d'application.

Avec `journalctl`, vous savez naviguer dans les journaux système,
les filtrer par service, par période et par niveau de priorité,
et les consulter en temps réel lors d'un diagnostic de panne.
Vous avez aussi appris à analyser les journaux des démarrages
précédents, ce qui est précieux pour comprendre les incidents
survenus la nuit.

Le TP vous a permis de réunir tout cela dans un scénario réaliste :
déployer une API Node.js avec un utilisateur dédié, un fichier
d'environnement sécurisé, Nginx en reverse proxy, et un script de
supervision automatisé.

### Aller plus loin

Si vous souhaitez approfondir vos connaissances sur systemd, voici
quelques pistes. Les **timers systemd** (unités `.timer`) sont une
alternative moderne aux crons, abordée dans le module 17, avec une
meilleure intégration au journal et plus de flexibilité. Les
**cgroups et la limitation des ressources** permettent d'attribuer
des quotas CPU et mémoire à chaque service via des directives comme
`CPUQuota=` et `MemoryMax=`. La **security hardening** de systemd
(directives `ProtectSystem=`, `ProtectHome=`, `ReadOnlyPaths=`)
permet de limiter l'accès des services au système de fichiers.
Enfin, **socket activation** est un mécanisme avancé où le service
ne démarre que lorsqu'une connexion arrive, permettant d'optimiser
le démarrage du système.

### Conseils pour la pratique professionnelle

En production, prenez l'habitude d'activer `set -euo pipefail` dans
vos scripts de déploiement et de toujours vérifier l'état d'un
service après chaque opération avec `systemctl status`. Documentez
vos fichiers d'unités avec des commentaires dans la section `[Unit]`
(`Description=`, `Documentation=`) : vos collègues vous en seront
reconnaissants. Avant de modifier la configuration d'un service en
production, ayez toujours un plan de rollback. Et n'oubliez jamais :
`daemon-reload` avant `restart`, c'est le réflexe qui vous évitera
de vous demander pendant dix minutes pourquoi votre modification
ne prend pas effet.

### Ressources complémentaires

- **Documentation officielle systemd** : [systemd.io](https://systemd.io/)
  — référence complète des directives et comportements
- **man systemd.service** : `man systemd.service` dans votre terminal,
  liste exhaustive de toutes les directives disponibles dans les
  fichiers d'unités
- **Freedesktop systemd** :
  [freedesktop.org/wiki/Software/systemd](https://www.freedesktop.org/wiki/Software/systemd/)
  — documentation technique approfondie
- **DigitalOcean tutorials** : nombreux guides pratiques sur la
  création de services systemd pour Node.js, Python, Go, etc.
  Recherchez "systemd service node.js digitalocean"
- **systemd-analyze** : outil intégré pour analyser le temps de
  démarrage du système (`systemd-analyze blame` pour voir quels
  services ralentissent le boot)

### Mot de fin

Vous venez de franchir une étape importante. Savoir déployer et
superviser des services avec systemd, c'est la différence entre
un développeur qui livre du code et un développeur qui livre des
applications opérationnelles. Dans de nombreuses équipes, cette
compétence est partagée entre développeurs et ops — la maîtriser
vous rend plus autonome et plus précieux. Continuez à pratiquer
sur des machines virtuelles ou des serveurs de test, et n'hésitez
pas à explorer les man pages : `man systemctl`, `man journalctl`,
`man systemd.service`. Elles sont plus lisibles qu'il n'y paraît.
