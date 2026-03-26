# Module 12 — Variables d'environnement et configuration du shell

## Introduction

Imaginez que vous arrivez chaque matin dans un bureau partagé. Avant
de commencer à travailler, vous réglez votre chaise, ajustez
l'éclairage, posez vos affaires à portée de main et ouvrez les
dossiers dont vous avez besoin. Ces réglages personnels vous permettent
d'être immédiatement efficace sans avoir à tout reconfigurer à chaque
action.

Le shell Linux fonctionne de la même façon. Avant d'exécuter la
moindre commande, il dispose d'un environnement de travail : une
série de paramètres qui définissent son comportement, indiquent où
trouver les programmes, quel éditeur utiliser, quelle langue afficher,
et bien d'autres choses encore. Ces paramètres s'appellent les
**variables d'environnement**.

### Un problème concret

Vous venez d'installer Node.js dans `/home/alice/.nvm/versions/node/v20/bin`.
Vous tapez `node --version` dans votre terminal et obtenez :

```
command not found: node
```

Pourtant, le fichier `node` existe bien sur le disque. Que se
passe-t-il ? Le shell ne sait tout simplement pas où le chercher.
C'est exactement le rôle de la variable `PATH` : dire au shell dans
quels répertoires il doit rechercher les programmes.

Ce type de problème — programme introuvable, éditeur incorrect,
langue d'affichage inattendue — se résout presque toujours en
comprenant et en maîtrisant les variables d'environnement.

### Une analogie du quotidien

Pensez aux variables d'environnement comme à un tableau de bord de
voiture. Quand vous montez dans une voiture que vous partagez avec
votre famille, vous réglez le siège, les rétroviseurs et la radio
selon vos préférences. Ces réglages sont "votre environnement" dans
ce véhicule. La voiture ne change pas, mais votre façon de l'utiliser
est personnalisée.

De la même manière, plusieurs développeurs peuvent travailler sur le
même serveur Linux. Chacun dispose de son propre environnement :
son répertoire personnel, son éditeur favori, ses alias de commandes,
ses chemins d'accès aux outils. Le système sait pour chaque utilisateur
quels sont ses réglages.

La configuration du shell va encore plus loin : elle permet de
**persister** ces réglages d'une session à l'autre, d'automatiser
des tâches répétitives via des alias, et de gérer de façon sécurisée
les informations sensibles comme les mots de passe et les clés d'API.

### Pourquoi c'est essentiel pour un développeur CDA

En tant que Concepteur Développeur d'Application, vous serez amené à :

- Travailler sur des projets avec des configurations différentes
  selon l'environnement (développement, recette, production)
- Déployer des applications qui lisent leurs paramètres depuis
  des variables d'environnement (URL de base de données, clés API,
  ports d'écoute)
- Collaborer en équipe avec des outils partagés configurés
  différemment selon les postes
- Automatiser des tâches via des scripts qui ont besoin de connaître
  leur contexte d'exécution
- Protéger des secrets en évitant de les écrire en dur dans le code

Comprendre les variables d'environnement et la configuration du shell,
c'est comprendre comment les applications se paramètrent à l'exécution.
C'est aussi une compétence directement liée aux bonnes pratiques
DevOps : la règle numéro 3 du manifeste "Twelve-Factor App" stipule
explicitement que la configuration doit être stockée dans
l'environnement, pas dans le code.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Lire, créer et modifier des variables d'environnement dans une
  session shell
- Comprendre le rôle de la variable `PATH` et l'étendre pour rendre
  de nouveaux outils accessibles
- Identifier les fichiers de configuration du shell et savoir lequel
  modifier selon le besoin
- Créer et gérer des alias et des fonctions shell pour améliorer
  votre productivité au quotidien
- Utiliser des fichiers `.env` pour gérer la configuration d'une
  application de façon propre et sécurisée
