# Module 5 — Éditeurs de texte en ligne de commande

## Introduction

Vous venez de vous connecter en SSH à un serveur de production. Une
faute de frappe dans un fichier de configuration empêche le service
de démarrer. Il faut corriger ce fichier maintenant, sans délai, sans
interface graphique. Vous tapez `nano /etc/nginx/nginx.conf`, vous
corrigez la ligne, vous sauvegardez et le service reprend. Trente
secondes. Problème résolu.

C'est la réalité quotidienne d'un développeur qui travaille sur des
serveurs Linux. Pas de VS Code, pas de Sublime Text, pas de clic
droit. Uniquement un terminal et les outils qui s'y trouvent. Savoir
éditer un fichier en ligne de commande n'est pas une compétence
optionnelle pour un Concepteur Développeur d'Application : c'est une
compétence de survie.

### Pourquoi ne pas simplement utiliser son éditeur habituel ?

La question est légitime. Après tout, VS Code, IntelliJ ou PyCharm
sont bien plus confortables. Mais ils supposent une interface
graphique, un bureau, une connexion locale. Dès lors que vous
travaillez sur un serveur distant, dans un conteneur Docker, ou
depuis un environnement de CI/CD, vous n'avez que le terminal.

De plus, les éditeurs en ligne de commande sont ultra-légers et
disponibles partout. Ils font partie de l'installation de base de
toute distribution Linux. Ils démarrent instantanément et ne
nécessitent aucune ressource. Sur un serveur avec 512 Mo de RAM qui
héberge votre base de données et votre application, vous ne pouvez
pas vous offrir le luxe d'un IDE.

### Une analogie du quotidien

Imaginez un cuisinier professionnel. Son couteau de chef, c'est son
outil principal, celui qu'il maîtrise parfaitement pour la plupart
des tâches. Mais il possède aussi un couteau d'office, petit et
précis, pour les tâches délicates qui nécessitent un autre outil.

VS Code ou votre IDE préféré, c'est votre couteau de chef. Nano et
vim, ce sont vos couteaux d'office. Vous n'allez pas éplucher des
légumes avec votre couteau de chef sur le bord d'une route lors d'un
pique-nique. Vous utilisez l'outil adapté à la situation.

Dans votre carrière de développeur, vous rencontrerez inévitablement
des situations où votre outil habituel n'est pas disponible. Ce
module vous prépare à ces situations.

### Contexte professionnel

Dans un contexte CDA, vous aurez régulièrement besoin d'éditer des
fichiers directement sur un serveur : fichiers de configuration
Nginx, Apache ou PostgreSQL ; variables d'environnement dans un
fichier `.env` ; scripts de déploiement à corriger à chaud ;
fichiers `crontab` ; configurations systemd. Ces interventions sont
courtes mais critiques. Elles requièrent un éditeur fiable, rapide
et disponible sur n'importe quel système Linux.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Utiliser `nano` pour créer, modifier et sauvegarder des fichiers
  de configuration de manière autonome et efficace
- Naviguer, éditer et enregistrer des fichiers dans `vim` sans
  panique, en maîtrisant les modes fondamentaux
- Choisir l'éditeur adapté selon le contexte (modification rapide,
  développement, serveur distant)
- Configurer un fichier `.vimrc` minimal pour rendre `vim` plus
  confortable en développement
- Ouvrir VS Code depuis le terminal pour intégrer les deux mondes
