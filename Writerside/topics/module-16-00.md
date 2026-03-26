# Module 16 — Stockage et espace disque

## Introduction

Votre application fonctionne parfaitement depuis des semaines, puis un matin
vous recevez une alerte : le serveur ne répond plus. Vous vous connectez en SSH,
lancez une commande... et rien ne se passe. Les logs ne s'écrivent plus, la
base de données refuse les insertions, Nginx retourne des erreurs 500. Le
diagnostic tombe rapidement : le disque est plein.

Ce scénario, tout développeur ou administrateur Linux l'a vécu ou le vivra. Il
suffit de quelques semaines de logs non purgés, d'une série de builds Docker
accumulés ou d'un dump de base de données oublié pour saturer complètement un
système de fichiers. Et contrairement à une panne réseau ou à un bug
applicatif, un disque plein a des conséquences immédiates et brutales : plus
rien n'écrit, plus rien ne fonctionne.

Comprendre comment surveiller l'espace disque, identifier les coupables et
réagir efficacement fait partie des compétences fondamentales d'un Concepteur
Développeur d'Applications. Que vous déployiez vos applications sur un VPS,
dans un conteneur ou sur une infrastructure cloud, vous serez confronté à ces
problématiques.

### Quand le disque devient votre ennemi

Imaginez votre serveur comme un bureau de travail. Au début, tout est rangé,
les dossiers sont bien organisés, il y a de la place partout. Mais au fil du
temps, les rapports s'accumulent sur le bureau, les corbeilles ne sont jamais
vidées, les archives de l'année dernière traînent encore là. Bientôt, plus
moyen de poser quoi que ce soit de nouveau.

Sur un serveur Linux, c'est exactement ce qui se passe. Les fichiers de logs
grossissent chaque jour. Les images Docker s'accumulent après chaque build. Les
sauvegardes automatiques s'empilent sans rotation. Les fichiers temporaires ne
sont jamais nettoyés. Et un jour, la partition est pleine.

La différence avec un bureau physique, c'est qu'un disque plein n'est pas
visible à l'oeil nu. Il faut des outils pour mesurer, analyser et comprendre
l'occupation de l'espace disque — c'est précisément ce que vous allez
apprendre dans ce module.

### Contexte professionnel

Dans un environnement de production, la gestion de l'espace disque est une
responsabilité partagée entre les développeurs et les équipes d'exploitation.
En tant que CDA, vous serez souvent le premier sur site pour diagnostiquer un
problème. Vous devrez savoir rapidement répondre à des questions comme :

- Quelle partition est pleine ?
- Quels répertoires consomment le plus d'espace ?
- Depuis combien de temps la situation se dégrade-t-elle ?
- Comment monter un volume supplémentaire en urgence ?

Ces compétences s'inscrivent directement dans les missions de déploiement et
d'administration décrites dans le référentiel CDA. Elles sont également
indispensables pour travailler avec Docker, dont les images et les volumes
peuvent occuper plusieurs gigaoctets en quelques semaines.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Analyser l'occupation de l'espace disque d'un serveur avec `df` et identifier
  les partitions en danger
- Identifier les répertoires et fichiers les plus volumineux avec `du` et
  `ncdu` pour cibler les actions de nettoyage
- Lister les périphériques de stockage et comprendre l'organisation des
  partitions avec `lsblk`
- Monter et démonter des systèmes de fichiers avec `mount` et `umount`,
  et configurer des montages permanents via `/etc/fstab`
- Écrire un script de surveillance d'espace disque avec alerte automatique
- Diagnostiquer et résoudre un incident de disque plein sur un serveur de
  production
