# Module 11 — Gestion des paquets et des logiciels

## Introduction

Imaginez que vous venez d'acquérir un nouvel appartement. Les murs sont
là, l'électricité fonctionne, mais il n'y a ni meubles, ni électroménager,
ni aucun des outils qui rendent un espace habitable. Pour équiper cet
appartement, vous avez plusieurs options : passer par une grande surface
(livraison rapide, produits validés), commander chez des artisans
spécialisés (sur mesure, plus complexe), ou même fabriquer vous-même
certaines pièces (contrôle total, mais long).

La gestion des logiciels sous Linux fonctionne exactement de la même
façon. Un système Linux fraîchement installé est fonctionnel, mais
dépouillé. Pour en faire un environnement de développement opérationnel,
vous devez installer des outils : un serveur web, un runtime Node.js,
une base de données, des utilitaires en ligne de commande... La question
est : comment le faire de manière fiable, reproductible et sécurisée ?

Linux répond à ce besoin avec un concept fondamental absent de Windows
ou macOS : le **gestionnaire de paquets**. Il s'agit d'un outil intégré
au système qui centralise l'installation, la mise à jour et la
désinstallation de logiciels depuis des dépôts officiels. Pensez à
l'App Store d'Apple ou au Google Play Store, mais pour votre serveur,
en ligne de commande, et avec un niveau de contrôle bien plus fin.

En tant que Concepteur Développeur d'Applications, vous serez
confronté à cette réalité dans presque tous vos projets. Configurer
un pipeline CI/CD, préparer un serveur de production, créer un
Dockerfile, mettre en place un environnement de développement partagé :
toutes ces tâches supposent que vous sachiez installer et gérer des
logiciels sous Linux avec précision.

Mais les gestionnaires de paquets ne sont pas les seuls chemins. Certains
outils — notamment dans l'écosystème du développement — se distribuent
autrement : binaires précompilés téléchargeables, gestionnaires de
versions spécialisés (nvm pour Node.js, pyenv pour Python, sdkman pour
Java), archives à décompresser manuellement. Savoir choisir la bonne
méthode selon la situation est une compétence à part entière.

Ce module vous donnera une maîtrise complète de ces mécanismes. Vous
comprendrez comment fonctionnent les gestionnaires de paquets des
principales distributions Linux utilisées en entreprise (Ubuntu/Debian,
CentOS/RHEL, Alpine), comment installer des outils en dehors de ces
gestionnaires quand c'est nécessaire, et comment équiper un poste ou
un serveur avec la suite d'outils standard attendue dans un contexte
professionnel de développement.

### Pourquoi ces compétences sont-elles indispensables pour un CDA ?

Un développeur qui ne sait pas gérer les logiciels de son système est
tributaire des autres. Il attend qu'un administrateur installe un outil,
qu'une image Docker soit mise à jour, qu'un collègue prépare
l'environnement. Cette dépendance ralentit le travail et limite
l'autonomie.

À l'inverse, un développeur capable de provisionner rapidement un
environnement — qu'il s'agisse d'une machine de développement, d'un
serveur de staging ou d'un conteneur — apporte une valeur immédiate à
son équipe. Il peut répliquer un environnement, diagnostiquer un
problème de dépendance, écrire un script d'installation automatisé
ou créer un Dockerfile fonctionnel sans aide extérieure.

Dans le référentiel CDA, la capacité à déployer et configurer un
environnement d'exécution fait partie des compétences attendues. Ce
module en pose les bases concrètes.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Utiliser APT pour installer, mettre à jour et supprimer des logiciels
  sur Ubuntu/Debian, en comprenant le rôle des dépôts et des dépendances
- Distinguer les principales familles de gestionnaires de paquets Linux
  (APT, DNF, APK) et adapter vos commandes selon la distribution utilisée
- Installer des logiciels en dehors du gestionnaire de paquets système :
  binaires précompilés, archives, paquets `.deb`, gestionnaires de
  versions spécialisés
- Équiper un serveur ou un poste de développement avec les outils
  essentiels attendus dans un environnement professionnel CDA
- Écrire un script d'installation reproductible pour automatiser la
  mise en place d'un environnement de développement
