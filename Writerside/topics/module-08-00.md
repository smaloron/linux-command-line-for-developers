# Module 8 — Gestion des processus

## Introduction

Votre serveur de développement ne répond plus. L'application que vous
avez lancée il y a vingt minutes consomme 100 % du CPU et votre
machine rame. Vous avez besoin de tout arrêter, vite, sans redémarrer
la machine. Mais comment ? Que se passe-t-il réellement dans les
coulisses de votre système Linux quand vous exécutez une commande ?

Lorsque vous tapez `node server.js`, Linux ne se contente pas de lire
un fichier texte et d'exécuter des instructions. Il crée une entité
vivante, autonome, identifiée par un numéro unique : un **processus**.
Ce processus possède sa propre mémoire, ses propres ressources, et il
communique avec le reste du système via des mécanismes bien précis.
Comprendre les processus, c'est comprendre comment votre système
fonctionne, comment il répartit son travail, et comment vous pouvez
reprendre le contrôle quand quelque chose tourne mal.

En tant que développeur, vous serez confronté à cette réalité tous les
jours : un serveur Node.js qui occupe un port déjà utilisé, un processus
Java qui s'emballe et consomme toute la RAM, un build qui tourne en
arrière-plan pendant que vous continuez à travailler. Savoir gérer les
processus, c'est la différence entre un développeur qui subit son
environnement et un développeur qui le maîtrise.

### Une analogie du quotidien

Imaginez une cuisine de restaurant. Le chef de cuisine, c'est le noyau
Linux. Chaque cuisinier qui travaille à un poste est un processus. Chaque
cuisinier a sa propre zone de travail (sa mémoire), ses propres ustensiles
(ses ressources), et une tâche précise à accomplir. Le chef peut voir
tous les cuisiniers en même temps, leur dire de s'arrêter, de se dépêcher,
ou même de repartir de zéro si quelque chose se passe mal.

Certains cuisiniers travaillent en salle (au premier plan), visibles par
tout le monde. D'autres préparent les bases en cuisine (en arrière-plan),
sans que les clients ne s'en aperçoivent. Quand un cuisinier est trop
lent ou bloqué, le chef peut lui envoyer un signal : "calme-toi",
"change de tâche", ou en dernier recours : "tu rentres chez toi".

C'est exactement ainsi que Linux gère ses processus.

### Pourquoi c'est essentiel pour un CDA

Dans votre futur poste de Concepteur Développeur d'Applications, vous
serez régulièrement amené à :

- Déployer des applications sur des serveurs Linux sans interface
  graphique
- Diagnostiquer pourquoi une application ne démarre pas, ou plante
- Identifier quel processus occupe un port réseau
- Lancer des builds ou des migrations de base de données en
  arrière-plan
- Surveiller la consommation mémoire et CPU d'un service en production

Ces compétences font partie du quotidien de tout développeur qui
touche au déploiement ou à l'administration d'applications. Les
pipelines CI/CD, les conteneurs Docker, les serveurs de staging : tous
reposent sur ces mécanismes de gestion des processus.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Expliquer ce qu'est un processus Linux, son cycle de vie et les
  notions de PID, processus parent et processus enfant
- Utiliser `ps`, `top` et `htop` pour observer en temps réel l'état
  des processus sur un système
- Lancer, suspendre, reprendre et terminer des processus en premier
  plan et en arrière-plan
- Envoyer des signaux à des processus (`SIGTERM`, `SIGKILL`, `SIGHUP`)
  et comprendre leur effet
- Diagnostiquer des situations courantes : port occupé, processus
  bloqué, consommation excessive de ressources
- Appliquer ces compétences dans un contexte de développement réel
  (Node.js, Java, Docker)
