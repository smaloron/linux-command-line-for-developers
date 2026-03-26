# Navigation dans le système de fichiers

## Introduction

Imaginez votre premier jour dans une entreprise. On vous installe
devant votre poste, on vous ouvre un terminal connecté à un serveur
de production, et on vous demande de retrouver le fichier de
configuration de l'application pour modifier une valeur. Vous regardez
le curseur qui clignote. Vous ne savez pas où vous êtes. Vous ne
savez pas où chercher. Vous ne savez pas comment vous déplacer.

C'est exactement la situation que ce module vous évite.

Naviguer dans le système de fichiers Linux est la compétence
préalable à toute autre action en ligne de commande. Avant de
manipuler des fichiers, de lancer des services, d'analyser des logs
ou de déployer une application, vous devez savoir où vous êtes et
comment vous orienter. Le système de fichiers Linux est le plan de
la ville que vous allez habiter : inutile de conduire si vous ne
savez pas lire le plan.

Ce qui déroute souvent les développeurs venant de Windows, c'est
l'apparente absence de repères. Pas de lecteurs `C:\` ou `D:\`,
pas d'icônes cliquables, pas d'explorateur graphique. Pourtant,
Linux obéit à une organisation très rigoureuse, standardisée et
documentée : le Filesystem Hierarchy Standard (FHS). Chaque
répertoire a un rôle précis, une raison d'être. Une fois ce plan
compris, vous saurez instinctivement où chercher un fichier de
configuration, où se trouvent les logs d'une application, ou dans
quel répertoire sont installés les binaires d'un logiciel.

### Une analogie du quotidien

Pensez à un grand hôtel. Chaque étage a une fonction précise : le
rez-de-chaussée accueille la réception et le restaurant, le premier
étage abrite les chambres standard, le deuxième les suites, le
sous-sol les cuisines et la technique. Personne ne range les serviettes
de bain dans la cuisine, ni les bouteilles de vin dans les chambres.
Cette organisation prévisible permet à n'importe quel employé de
s'orienter immédiatement, même dans un hôtel qu'il ne connaît pas.

Linux fonctionne exactement de la même façon. `/etc` est l'étage
de la configuration : si vous cherchez un fichier de configuration,
c'est là qu'il se trouve. `/var/log` est la salle des archives : les
logs y sont stockés. `/usr/bin` est l'étage des outils : les
programmes sont là. Cette logique, une fois assimilée, vous permet
de naviguer sur n'importe quel serveur Linux avec la même aisance
que dans votre propre environnement de développement.

### Contexte professionnel

En entreprise, vous passerez beaucoup de temps à naviguer dans le
système de fichiers Linux : pour trouver et modifier des fichiers
de configuration Nginx, pour consulter des logs applicatifs dans
`/var/log`, pour déployer des fichiers dans `/var/www`, pour gérer
des scripts dans les répertoires des utilisateurs. Comprendre la
structure standard vous permet de travailler efficacement sur
n'importe quel serveur, qu'il soit chez votre employeur, chez un
client, ou dans le cloud.

La distinction entre chemins absolus et relatifs, en apparence
anodine, est aussi cruciale dans les scripts de déploiement : un
chemin relatif mal utilisé dans un script automatisé peut pointer
vers le mauvais répertoire et tout casser. Les développeurs
expérimentés connaissent cette différence sur le bout des doigts.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Décrire l'organisation de l'arborescence Linux (FHS) et identifier
  le rôle de chaque répertoire principal sans hésitation
- Distinguer un chemin absolu d'un chemin relatif et choisir le bon
  type selon le contexte (script, commande interactive, configuration)
- Utiliser `pwd`, `cd` et `ls` avec leurs options essentielles pour
  naviguer efficacement dans n'importe quel système de fichiers Linux
- Exploiter `tree` pour visualiser une arborescence complexe et
  retrouver rapidement un fichier ou un répertoire
- Adopter les conventions de navigation professionnelles : utilisation
  de `~`, `..`, `-` et des raccourcis pour se déplacer rapidement
