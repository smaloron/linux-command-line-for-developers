# Module 15 – Services et systemd

## Introduction

Imaginez que vous venez de déployer votre application web sur un
serveur Linux. Vous avez lancé votre serveur Node.js, tout fonctionne
parfaitement... jusqu'au redémarrage du serveur. Votre application
ne se relance pas automatiquement. Vous devez vous connecter en SSH,
retrouver la commande de démarrage, relancer le processus. Et si le
serveur redémarre à 3h du matin après une mise à jour de sécurité
automatique ? C'est un scénario que tout développeur déployant en
production finit par vivre, et qui aurait pu être évité.

La gestion des services est l'une des compétences les plus concrètes
et les plus immédiatement utiles d'un CDA travaillant sur un serveur
Linux. Derrière le mot "service" se cache une réalité simple : un
programme qui tourne en arrière-plan, démarre avec le système,
redémarre en cas de plantage, et dont on peut consulter l'état à tout
moment.

### Une analogie du quotidien

Pensez aux services d'une grande ville : l'alimentation en eau,
l'électricité, la collecte des ordures. Ces services partagent des
caractéristiques communes. Ils démarrent automatiquement, fonctionnent
en arrière-plan sans que vous ayez à les déclencher manuellement,
et des équipes de supervision peuvent consulter leur état, les
redémarrer en cas de panne, ou les arrêter pour maintenance. Vous ne
savez pas exactement comment l'eau arrive dans votre robinet, mais
vous pouvez vérifier si la distribution est active, la suspendre
temporairement et la reprendre.

Systemd joue exactement ce rôle de "superviseur municipal" pour votre
serveur. Il démarre les services dans le bon ordre au démarrage,
les surveille, les redémarre s'ils tombent, et centralise tous les
journaux dans un endroit unique.

### Contexte professionnel

Dans un environnement professionnel, les applications déployées sur
des serveurs Linux s'appuient presque toujours sur systemd pour
être gérées. Nginx, PostgreSQL, Redis, Docker, une API Node.js ou
une application Java Spring Boot : tous peuvent être configurés comme
des services systemd. Connaître systemd, c'est être autonome sur un
serveur de production : savoir démarrer et arrêter des services,
diagnostiquer une panne, consulter les logs, et configurer une
application pour qu'elle survive aux redémarrages.

Ce module vous donnera les bases solides pour travailler avec systemd
au quotidien, comprendre les journaux système, et créer vos propres
fichiers d'unité pour déployer vos applications.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Expliquer le rôle de systemd comme système d'initialisation et
  gestionnaire de services sur Linux
- Utiliser les commandes `systemctl` pour démarrer, arrêter,
  redémarrer et surveiller des services
- Activer et désactiver des services au démarrage du système
- Consulter et filtrer les journaux système avec `journalctl`
- Créer un fichier d'unité systemd pour déployer une application
  personnalisée
- Diagnostiquer un service qui ne démarre pas à partir de ses logs
