# Module 19 — Outils et productivité

## Introduction

Vous avez passé des semaines à apprendre les commandes fondamentales de
Linux. Vous savez naviguer dans le système de fichiers, manipuler des
fichiers, gérer des processus, rédiger des scripts. Vous êtes désormais
capable de travailler en ligne de commande. Mais êtes-vous aussi
*efficace* que vous pourriez l'être ?

Voici une situation que vous avez sans doute déjà vécue : vous avez
tapé une longue commande `docker run` avec une dizaine d'options il y a
vingt minutes. Vous devez la relancer avec une légère modification. Vous
commencez à tout retaper depuis le début, péniblement, en cherchant à
vous souvenir de chaque option. Pendant ce temps, un collègue expérimenté
appuie sur `Ctrl+R`, tape deux lettres, et la commande apparaît
instantanément. Il la modifie en deux frappes et valide.

C'est la différence entre *connaître* les outils et les *maîtriser*.

La ligne de commande, contrairement aux idées reçues, n'est pas un
environnement figé et austère réservé aux puristes. C'est un écosystème
vivant, en constante évolution, qui offre des outils de productivité
remarquablement puissants. Un développeur qui maîtrise son terminal peut
accomplir en quelques secondes ce qui prendrait plusieurs minutes à
quelqu'un qui se contente du minimum.

Pensez à un menuisier qui travaille avec des outils basiques et un autre
qui dispose de l'outillage complet d'un ébéniste professionnel. Les deux
peuvent fabriquer une table, mais la qualité, la vitesse et le confort de
travail sont incomparables. La maîtrise des outils est ce qui distingue
l'artisan du professionnel.

Dans le monde du développement logiciel, le terminal est votre atelier
principal. Vous y passez des heures chaque jour : lancer des tests,
déployer des applications, déboguer des problèmes, administrer des
serveurs. Chaque seconde gagnée sur une action répétée finit par
représenter des heures récupérées sur une année. Chaque commande retrouvée
instantanément dans l'historique est une erreur de frappe évitée. Chaque
session `tmux` maintenue à travers une déconnexion SSH est une heure de
travail sauvegardée.

Ce module vous présente les outils et les techniques qui transforment le
terminal en un environnement de travail confortable et performant. Certains
sont intégrés à Bash et ne nécessitent aucune installation. D'autres sont
des outils modernes qui réinventent des classiques vieux de trente ans en
les rendant plus rapides, plus lisibles et plus intelligents.

### Contexte professionnel

Dans les équipes de développement modernes, la maîtrise du terminal est
un critère différenciant lors des recrutements. Un développeur capable de
naviguer dans un dépôt de 50 000 fichiers avec `fzf` en trois secondes, de
retrouver n'importe quelle commande passée avec une recherche floue dans
l'historique, ou de maintenir plusieurs sessions de travail sur un serveur
distant avec `tmux`, est perçu comme quelqu'un d'expérimenté et d'autonome.

Ces outils sont également présents dans les environnements CI/CD et les
pipelines de déploiement : `watch` pour surveiller l'avancement d'un
déploiement, `time` pour mesurer les performances d'un build, `ripgrep`
pour auditer rapidement un dépôt entier. La maîtrise de ces outils n'est
pas un luxe : c'est une compétence professionnelle attendue.

## Objectifs du module

Au terme de ce module vous serez capable de :

- Naviguer efficacement dans l'historique des commandes en utilisant la
  recherche inversée et les raccourcis dédiés
- Configurer et utiliser `tmux` pour gérer plusieurs sessions de travail
  et maintenir des processus actifs après déconnexion SSH
- Surveiller un système en temps réel avec les outils de monitoring
  (`watch`, `htop`, `free`, `iostat`)
- Mesurer les performances d'une commande ou d'un script avec `time`
- Utiliser les outils modernes (`bat`, `ripgrep`, `fzf`, `fd`) comme
  alternatives plus performantes aux classiques
- Intégrer ces outils dans votre flux de travail quotidien pour gagner
  significativement en productivité
