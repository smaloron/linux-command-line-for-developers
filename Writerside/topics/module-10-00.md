# Module 10 — Réseau

## Introduction

Vous venez de terminer votre application. Le code fonctionne en local,
les tests passent, votre collègue peut la tester sur sa machine. Mais
vient alors la question inévitable : comment cette application va-t-elle
communiquer avec le monde extérieur ? Comment va-t-elle atteindre une
base de données distante, recevoir des requêtes d'utilisateurs en
Australie, envoyer des notifications à une API tierce ? La réponse
tient en un mot : le réseau.

En tant que Concepteur Développeur d'Applications, vous n'êtes pas
administrateur réseau. Mais vous êtes celui qui doit déployer, déboguer
et maintenir des applications qui communiquent constamment. Un serveur
qui ne répond plus, une API qui retourne des erreurs, un port qui est
déjà utilisé par un autre service : ces situations arrivent chaque
semaine en production. Sans les bons réflexes, un problème de réseau
qui prend dix minutes à diagnostiquer peut devenir une heure de panique.

Imaginez que vous soyez technicien dans un immeuble de bureaux. Quand
un employé dit "Internet ne marche plus", votre travail n'est pas de
reconstruire l'infrastructure réseau — c'est de comprendre si le
problème vient de son câble Ethernet, du switch du couloir, du routeur
de l'étage, ou du fournisseur d'accès. Pour cela, vous avez des outils
: un testeur de câble, un traceur de route, un terminal. La ligne de
commande Linux est exactement cela : une boîte à outils qui vous permet
de diagnostiquer, tester et configurer la couche réseau de vos serveurs.

La ligne de commande Linux offre un arsenal complet pour travailler avec
le réseau. `ping` pour vérifier qu'un serveur est joignable, `curl` pour
tester une API sans ouvrir Postman, `ssh` pour administrer un serveur
distant comme si vous étiez assis devant lui, `ss` pour savoir quel
processus utilise quel port — ces outils sont vos alliés quotidiens dans
un contexte professionnel.

Dans le milieu du développement, on travaille rarement sur sa seule
machine. On déploie sur des serveurs cloud (AWS, GCP, Azure, VPS), on
consomme des APIs externes (paiement, mail, cartographie), on fait
tourner des microservices qui se parlent entre eux, on administre des
bases de données sur des machines distantes. Toutes ces interactions
passent par le réseau, et la capacité à les comprendre, les tester et
les déboguer depuis un terminal est une compétence fondamentale attendue
d'un développeur sénior ou d'un CDA.

Ce module vous donnera les bases solides pour naviguer dans cet
environnement réseau avec confiance.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Diagnostiquer la connectivité réseau d'un serveur avec les outils
  adaptés (`ping`, `traceroute`, `dig`, `curl`)
- Tester et inspecter des ports et des connexions actives pour identifier
  les services en écoute ou les conflits de ports
- Établir des connexions SSH sécurisées vers des serveurs distants, en
  utilisant des clés cryptographiques plutôt que des mots de passe
- Transférer des fichiers efficacement entre machines avec `scp` et
  `rsync`
- Configurer un pare-feu basique avec `ufw` pour sécuriser un serveur
  de déploiement
- Construire un pipeline de débogage réseau structuré pour résoudre des
  incidents en production
