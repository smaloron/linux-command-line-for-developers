# Module 13 — Archivage, compression et transfert de fichiers

## Introduction

Vous venez de passer trois jours à construire une application web :
des dizaines de fichiers de configuration, des scripts de déploiement,
des assets, du code source soigneusement organisé. Votre équipe a
besoin de récupérer ce travail sur un serveur distant, et vos collègues
doivent pouvoir en faire une sauvegarde. Comment transférer tout cela
efficacement, sans rien oublier, sans corrompre les permissions, et
le plus rapidement possible ?

C'est exactement le problème que ce module va vous apprendre à
résoudre. L'archivage et le transfert de fichiers sont des opérations
du quotidien dans le métier de développeur : sauvegarder une base de
données, déployer une version de production, synchroniser un répertoire
entre deux environnements, ou encore distribuer une application à
vos utilisateurs.

### Une analogie du quotidien

Imaginez que vous déménagez. Vous n'emportez pas chaque livre, chaque
vêtement, chaque objet séparément dans votre voiture : vous les rangez
dans des cartons. Certains cartons contiennent des affaires fragiles
emballées soigneusement (compression), d'autres des objets volumineux
qui auraient du mal à entrer autrement (archivage). Une fois arrivé,
vous n'avez qu'à déballer les cartons pour retrouver vos affaires
intact.

Sur Linux, `tar` joue le rôle du carton : il regroupe des fichiers et
répertoires en une seule unité. `gzip`, `bzip2` ou `xz` jouent le rôle
du papier bulle : ils réduisent la taille de ce carton. Et `scp` ou
`rsync` sont votre camion de déménagement : ils transfèrent le tout
d'un endroit à un autre, en toute sécurité.

### Contexte professionnel

Dans votre quotidien de développeur, vous rencontrerez ces outils
dans de nombreuses situations :

- **Sauvegardes automatisées** : script cron qui archive et compresse
  la base de données chaque nuit, puis l'envoie sur un serveur de
  sauvegarde distant
- **Pipelines CI/CD** : un artifact de build (jar, war, bundle)
  compressé et transféré sur le serveur de production
- **Distribution de logiciel** : archiver une release pour la publier
  sur GitHub ou un serveur FTP
- **Synchronisation d'environnements** : maintenir deux serveurs
  identiques avec `rsync`
- **Récupération d'urgence** : restaurer rapidement un environnement
  à partir d'une archive

Ces opérations, qui peuvent sembler anodines, sont au cœur de la
fiabilité et de la reproductibilité d'un système professionnel. Les
maîtriser vous permettra d'automatiser des tâches répétitives et de
sécuriser vos données.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Créer et extraire des archives `tar`, avec ou sans compression,
  en choisissant l'algorithme adapté au contexte
- Distinguer les différents formats de compression (`gzip`, `bzip2`,
  `xz`, `zip`) et choisir le bon selon les besoins
- Transférer des fichiers de manière sécurisée entre machines via
  `scp`
- Synchroniser des répertoires entre deux environnements avec `rsync`
  en gérant les options d'exclusion et de suppression
- Télécharger des ressources distantes avec `curl` et `wget`
- Intégrer ces outils dans des scripts de sauvegarde et de déploiement
  automatisés
