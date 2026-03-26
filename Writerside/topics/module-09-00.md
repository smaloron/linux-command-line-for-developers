# Module 9 — Gestion des utilisateurs et des groupes

## Introduction

Vous venez de terminer votre stage et vous rejoignez votre première
équipe de développement. Le jour J, votre responsable technique vous
envoie un message : "Je t'ai créé un compte sur le serveur de
développement. Tu peux te connecter avec les identifiants en pièce
jointe. Ne touche pas aux dossiers de prod, tu n'as pas les droits de
toute façon." Quelques heures plus tard, vous essayez d'installer une
dépendance système et vous voyez tomber un message que vous reverrez
des centaines de fois dans votre carrière :

```
Permission denied
```

Bienvenue dans le monde des utilisateurs et des permissions Linux.

Linux est un système **multi-utilisateurs**. Depuis ses origines sur
des machines partagées par des dizaines de chercheurs jusqu'aux
serveurs cloud modernes hébergeant des milliers de conteneurs, Linux
a toujours été conçu pour que plusieurs entités coexistent sur la même
machine sans se marcher dessus, sans s'espionner, et surtout sans se
nuire. Ce n'est pas une fonctionnalité ajoutée après coup : c'est dans
l'ADN du système.

En tant que Concepteur Développeur d'Applications, vous serez
régulièrement confronté à cette réalité. Vous déploierez une
application qui doit pouvoir écrire dans un répertoire mais pas dans
un autre. Vous configurerez un pipeline CI/CD qui a besoin d'accéder
à un serveur sans saisir de mot de passe. Vous créerez un compte
de service pour votre base de données PostgreSQL. Vous aiderez un
collègue à résoudre une erreur mystérieuse sur un volume Docker parce
que l'utilisateur du conteneur n'a pas les mêmes droits que
l'utilisateur de l'hôte.

### Une analogie : l'immeuble de bureaux

Imaginez un grand immeuble de bureaux. Chaque employé possède un
badge avec son nom et sa photo — c'est son **identité**. Ce badge
lui donne accès à certaines zones : son bureau, la salle de réunion
de son équipe, la cafétéria. Mais il ne lui ouvre pas la salle des
serveurs, ni le bureau du directeur financier.

Certains employés appartiennent à plusieurs équipes et portent
plusieurs casquettes : développeur et référent technique, par exemple.
Leur badge leur donne alors accès aux zones des deux équipes.

Et puis il y a le responsable de la sécurité du bâtiment. Lui a un
passe universel. Il peut entrer partout. Mais justement parce que ce
pouvoir est immense, il ne s'en sert qu'avec parcimonie, uniquement
quand c'est strictement nécessaire.

Linux fonctionne exactement ainsi :

- Chaque **utilisateur** a une identité (un nom, un UID)
- Les **groupes** permettent de regrouper des utilisateurs qui
  partagent les mêmes besoins d'accès
- **root** est le passe universel — à utiliser avec précaution
- **sudo** est la demande formelle "j'ai besoin du passe pour cette
  action précise, monsieur le responsable"

### Pourquoi ce module est critique pour un CDA

Dans votre quotidien professionnel, vous rencontrerez ce sujet plus
souvent que vous ne le pensez. Voici quelques situations concrètes :

Lors du **déploiement d'une application** web, Nginx s'exécute
généralement avec l'utilisateur `www-data`. Si votre application
génère des fichiers dans `/var/www/html`, vous devez vous assurer
que `www-data` a les droits d'écriture sur ce répertoire — ni trop
peu (l'application plante), ni trop (faille de sécurité).

Lors de la **configuration de Docker**, les conteneurs s'exécutent
avec un utilisateur interne qui a souvent un UID différent de votre
utilisateur hôte. Les volumes partagés peuvent alors poser des
problèmes de permissions difficiles à diagnostiquer si vous ne
comprenez pas le modèle utilisateur de Linux.

Lors de la **mise en place d'un pipeline CI/CD**, l'agent Jenkins ou
GitLab Runner a besoin de droits spécifiques — accéder à Docker,
déployer des fichiers, redémarrer des services — sans avoir les
droits root complets. Configurer sudo correctement pour cet agent
est une compétence attendue.

Comprendre les utilisateurs et les groupes Linux, c'est comprendre
comment Linux garantit que chaque programme, chaque service, chaque
développeur fait exactement ce qu'il est censé faire — ni plus,
ni moins.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Identifier l'identité d'un utilisateur Linux (UID, GID, groupes)
  et interpréter les informations du fichier `/etc/passwd`
- Créer, modifier et supprimer des utilisateurs et des groupes
  selon les besoins d'une application ou d'une équipe
- Ajouter un utilisateur à un groupe pour lui accorder des
  permissions spécifiques (exemple : accès à Docker sans sudo)
- Utiliser `sudo` de façon sécurisée et comprendre les risques
  liés au travail en root
- Configurer le fichier `/etc/sudoers` pour accorder des droits
  précis à un utilisateur ou un compte de service
- Diagnostiquer et résoudre des problèmes de permissions liés
  aux utilisateurs dans des contextes professionnels courants
  (Docker, déploiement web, scripts CI/CD)
