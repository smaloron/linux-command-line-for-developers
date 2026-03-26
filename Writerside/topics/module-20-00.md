# Module 20 — Ateliers pratiques

## Introduction

Vous voilà arrivé au terme du parcours théorique de cette formation. Dix-neuf
modules, des centaines de commandes, de concepts et de bonnes pratiques ont
défilé devant vous. Vous avez appris à naviguer dans l'arborescence Linux,
à manipuler les fichiers, à comprendre les permissions, à orchestrer des
pipelines de commandes, à gérer des processus, à automatiser des tâches avec
Bash, et bien davantage encore.

Mais la ligne de commande, comme tout outil technique, ne se maîtrise vraiment
qu'en la pratiquant. Un cuisinier qui n'aurait lu que des livres de recettes
sans jamais approcher un fourneau ne sera pas cuisinier pour autant. Un
développeur qui connaît les commandes par coeur sans les avoir tapées des
centaines de fois dans des contextes réels restera hésitant dès qu'un serveur
de production lui résistera.

Ce module est différent de tous les précédents. Il n'y a presque pas de cours
ici. Pas de nouvelles notions à ingérer. Ce que vous allez trouver, ce sont
sept ateliers progressifs, conçus pour vous faire travailler comme vous le
feriez dans un vrai projet professionnel.

### Pourquoi des ateliers de mise en pratique ?

Dans votre futur quotidien de concepteur développeur d'applications, personne
ne vous demandera de réciter la syntaxe de `find` ou de décrire les trois flux
standard. En revanche, votre tech lead vous dira : "Le serveur de staging est
planté, les logs sont illisibles, le disque est peut-être plein. Débrouille-
toi." Ou bien : "On a besoin d'un script de déploiement automatique pour
vendredi." Ou encore : "Les permissions du dossier d'upload sont mauvaises,
les fichiers ne s'enregistrent plus."

Ce sont ces situations-là que ces ateliers reproduisent. Chaque atelier est
ancré dans une mise en situation réaliste. Vous n'êtes plus un apprenant qui
applique des exercices académiques : vous êtes un développeur qui résout des
problèmes concrets.

### Comment aborder ces ateliers ?

Chaque atelier porte sur un périmètre spécifique du cours. Ils sont ordonnés
du plus simple au plus complexe, et le dernier — le projet intégrateur — les
combine tous. Voici quelques conseils pour en tirer le maximum :

Résistez à la tentation de regarder les corrections trop vite. Bloquez d'abord
trente minutes sur le problème. Lisez le message d'erreur. Cherchez dans les
pages `man`. Expérimentez. La frustration face à un problème difficile est
pédagogiquement précieuse : elle grave la solution dans votre mémoire bien
mieux que la lecture passive.

Prenez des notes personnelles. Quand vous trouvez une commande qui règle un
problème, notez-la avec le contexte. Votre futur vous vous en remerciera lors
d'une intervention en urgence à 22h sur un serveur de production.

Ne vous contentez pas du strict minimum demandé. Si un atelier vous demande
d'analyser un fichier de logs, allez plus loin : modifiez les critères de
recherche, testez des variantes, brisez quelque chose et réparez-le. C'est
ainsi que l'on construit une intuition solide.

### La progression des ateliers

Les six premiers ateliers correspondent chacun à un domaine de compétence
distinct. Ils peuvent être traités indépendamment si vous souhaitez vous
concentrer sur un domaine particulier. L'atelier 7, le projet intégrateur,
suppose en revanche que vous maîtrisez l'ensemble des notions abordées : il
vous guide pas à pas dans le déploiement complet d'une application web sur un
serveur Linux, de la connexion SSH jusqu'à la mise en place d'une sauvegarde
automatique.

À la fin de ce module, vous aurez accompli quelque chose de concret : un
serveur fonctionnel, des scripts réutilisables, et surtout une confiance
nouvelle dans votre capacité à travailler en ligne de commande dans un
environnement professionnel.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Naviguer efficacement dans une arborescence Linux inconnue et manipuler des
  fichiers et répertoires dans des situations réelles
- Construire des pipelines de traitement de texte pour analyser des logs,
  traiter des fichiers CSV et interroger des API REST
- Configurer et résoudre des problèmes de permissions utilisateurs dans un
  contexte de projet partagé
- Administrer des connexions SSH, transférer des fichiers et tester des
  endpoints réseau depuis le terminal
- Écrire des scripts Bash robustes pour automatiser des tâches de déploiement,
  de sauvegarde et de monitoring
- Administrer un serveur Linux : gérer des services systemd, configurer Nginx,
  diagnostiquer des problèmes de ressources
- Déployer une application web complète sur un serveur Linux en combinant
  l'ensemble des compétences acquises
