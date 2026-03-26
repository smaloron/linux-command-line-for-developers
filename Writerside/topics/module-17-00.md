# Module 17 — Tâches planifiées

## Introduction

Imaginez que vous devez, chaque nuit à 2h00, sauvegarder la base de
données de production. Chaque semaine, nettoyer les fichiers de logs
qui s'accumulent. Chaque heure, vérifier que votre application répond
correctement. Le faire à la main, c'est humainement impossible :
vous dormez, vous avez d'autres choses à faire, et surtout, l'erreur
humaine guette à chaque répétition.

Les systèmes Unix ont résolu ce problème il y a des décennies avec un
outil d'une élégance remarquable : **cron**. Son nom vient du grec
*chronos*, le temps. Son rôle est simple : exécuter des commandes ou
des scripts à des moments précis, automatiquement, sans intervention
humaine. Vous définissez une fois ce que vous voulez faire et quand,
et le système s'en charge indéfiniment.

Les distributions Linux modernes ont enrichi cet héritage avec
**systemd**, qui introduit les timers, une alternative plus robuste
et plus lisible pour planifier des tâches. Les deux approches
coexistent et se complètent selon les besoins.

### Une analogie du quotidien

Pensez à votre réveil-matin. Vous le réglez une fois — disons,
7h30 du matin, tous les jours de la semaine — et il se déclenche
automatiquement. Vous n'avez pas besoin d'y penser. Mieux encore,
certains réveils modernes permettent des programmations complexes :
7h30 du lundi au vendredi, 9h00 le samedi, pas de sonnerie le
dimanche. Cron fonctionne exactement comme ça, mais pour les
commandes shell.

Maintenant imaginez que ce réveil puisse aussi déclencher d'autres
appareils : démarrer la cafetière, ouvrir les volets, allumer le
chauffage. C'est ce que vous faites avec cron et vos scripts : une
tâche planifiée peut orchestrer toute une chaîne d'opérations.

### Contexte professionnel

Dans votre vie de Concepteur Développeur d'Applications, vous
rencontrerez les tâches planifiées dans de nombreux contextes :

- Les **backups automatiques** de bases de données, qui doivent
  s'exécuter chaque nuit en dehors des heures de pointe
- La **rotation des logs**, pour éviter que les fichiers de journaux
  ne saturent le disque
- Les **health checks périodiques**, qui vérifient toutes les cinq
  minutes que l'application répond et envoient une alerte si ce
  n'est pas le cas
- Le **renouvellement automatique des certificats SSL** avec Certbot,
  qui s'exécute deux fois par jour pour détecter les certificats
  proches d'expiration
- La **génération de rapports** hebdomadaires ou mensuels
- Le **nettoyage de fichiers temporaires** et de caches obsolètes
- Les **synchronisations de données** entre systèmes distants

Maîtriser la planification de tâches, c'est transformer votre
serveur en un assistant autonome qui travaille pendant que vous
dormez.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Lire, écrire et interpréter une expression cron pour planifier
  une tâche à n'importe quelle fréquence
- Créer et gérer une crontab utilisateur avec `crontab -e`
- Capturer les sorties d'une tâche cron dans un fichier de log
- Créer un timer systemd et son service associé pour une planification
  avancée
- Mettre en place un script de backup automatique avec rotation
- Diagnostiquer une tâche planifiée qui ne s'exécute pas comme prévu
