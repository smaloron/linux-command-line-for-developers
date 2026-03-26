# Conclusion — Module 8 : Gestion des processus

## Ce que vous avez vu dans ce module

Ce module vous a emmené de la théorie à la pratique sur la gestion
des processus Linux, en passant par quatre grandes étapes.

La **partie 1** vous a donné le modèle mental fondamental : un processus
est une instance d'exécution identifiée par un PID unique, organisée
dans une hiérarchie parent-enfant depuis le PID 1 (systemd). Vous avez
compris le cycle de vie d'un processus (R, S, D, T, Z) et pourquoi
un zombie n'est pas dangereux en soi mais signale un bug potentiel.

La **partie 2** vous a appris à observer : `ps` pour des requêtes précises
et scriptables, `top` pour le monitoring temps réel disponible partout,
`htop` pour l'exploration interactive. Vous savez maintenant lire un
en-tête `top` (load average, saturation CPU, mémoire disponible) et
construire des requêtes `ps` avec `-o` pour extraire exactement les
informations dont vous avez besoin.

La **partie 3** vous a donné les leviers de contrôle : `&` pour
l'arrière-plan, `Ctrl+Z` / `bg` / `fg` pour naviguer entre les plans,
`jobs` pour voir les tâches du shell, `nohup` et `disown` pour
détacher un processus de son terminal. Vous pouvez maintenant
orchestrer plusieurs tâches dans un seul terminal.

La **partie 4** vous a expliqué le mécanisme de communication le plus
fondamental avec les processus : les signaux. SIGTERM pour l'arrêt
poli, SIGKILL pour le dernier recours, SIGHUP pour le rechargement
de configuration, `trap` pour écrire des scripts robustes.

## Reprise des objectifs

- **Expliquer ce qu'est un processus** : abordé en partie 1, avec
  les notions de PID, cycle de vie, relation parent-enfant, états
  et processus zombie.

- **Utiliser `ps`, `top` et `htop`** : développé en partie 2, avec
  les options essentielles, les raccourcis clavier et les cas d'usage
  pratiques pour le diagnostic.

- **Lancer, suspendre, reprendre des processus** : traité en partie 3,
  avec les opérateurs `&`, `Ctrl+Z`, les commandes `bg`, `fg`, `jobs`,
  `nohup` et `disown`.

- **Envoyer des signaux** : couvert en partie 4, avec `kill`, `killall`,
  `pkill` et le tableau des signaux essentiels.

- **Diagnostiquer des situations courantes** : mis en pratique tout
  au long du module et particulièrement dans le TP (port occupé,
  processus bloqué, processus orphelin, watchdog).

- **Appliquer dans un contexte réel** : le TP vous a fait construire
  une boîte à outils complète de scripts réutilisables.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande affiche le PID du shell courant ?

A. `echo $PID`
B. `ps --current`
C. `echo $$`
D. `getpid`

---

**Question 2** : Un processus en état `D` (Disk sleep) peut-il être
terminé avec `kill -9` ?

A. Oui, SIGKILL arrête tous les processus sans exception
B. Non, un processus en état D ignore tous les signaux
C. Oui, mais seulement si vous êtes root
D. Non, il faut d'abord l'envoyer en état S avec SIGCONT

---

**Question 3** : Vous avez lancé `npm run build &` sans nohup, puis
vous avez fermé le terminal. Que se passe-t-il ?

A. Le processus continue indéfiniment car `&` le détache
B. Le processus reçoit SIGHUP et se termine (sauf s'il l'ignore)
C. Le processus est adopté par systemd et continue
D. Le processus est suspendu jusqu'à la prochaine connexion

---

**Question 4** : Quelle est la différence entre `kill -9` et
`kill -15` ?

A. `-9` envoie SIGTERM (propre), `-15` envoie SIGKILL (forcé)
B. `-9` est pour les processus root, `-15` pour les autres
C. `-9` envoie SIGKILL (forcé, ignorable) et `-15` envoie SIGTERM
D. `-9` envoie SIGKILL (forcé, non ignorable), `-15` envoie
   SIGTERM (propre, ignorable)

---

**Question 5** : Comment lancer une commande en arrière-plan ET
vous assurer qu'elle survive à la fermeture du terminal ?

A. `commande &`
B. `bg commande`
C. `nohup commande &`
D. `commande && nohup`

---

### Questions ouvertes

**Question 1** : Expliquez le rôle du signal SIGHUP pour un serveur
comme Nginx. En quoi est-il plus utile que SIGTERM dans ce contexte ?

**Question 2** : Vous trouvez des processus zombies sur un serveur.
Comment expliquez-vous leur présence, et comment les supprimer ?

**Question 3** : Dans un script Bash, à quoi sert `trap cleanup EXIT`
et pourquoi est-ce une bonne pratique dans un script de déploiement ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`$$` est une variable spéciale du shell qui contient le PID du shell
courant. `$PID` n'est pas une variable automatique, `ps --current`
n'existe pas, et `getpid` est un appel système C, pas une commande
shell.

#### Réponse 2 : **B**

Un processus en état D (Disk Sleep) est en attente d'une opération
I/O non interruptible. Il ignore tous les signaux, y compris SIGKILL.
Il ne peut être supprimé qu'en attendant que l'opération I/O se
termine (ou que le périphérique soit déconnecté). C'est une situation
problématique lors d'une panne NFS ou disque, par exemple.

#### Réponse 3 : **B**

Quand un terminal se ferme, le shell envoie SIGHUP à tous ses
processus enfants. Un processus lancé avec `&` seul reste dans la
liste des jobs du shell et reçoit SIGHUP à la fermeture. Il se
termine sauf s'il a installé un handler SIGHUP. `nohup` protège
contre ce signal, et `disown` retire le processus de la liste
des jobs.

#### Réponse 4 : **D**

Le numéro 9 correspond à SIGKILL (arrêt forcé, envoyé directement
par le noyau, ne peut pas être capturé ni ignoré par le processus)
et le numéro 15 à SIGTERM (arrêt propre, peut être capturé pour
exécuter du code de nettoyage, peut être ignoré).

#### Réponse 5 : **C**

`nohup commande &` est la combinaison correcte. `nohup` seul
lancerait la commande en premier plan. `commande &` seul ne
protège pas contre SIGHUP. `bg` ne lance pas une nouvelle commande,
il reprend un job suspendu.

---

### Réponses aux questions ouvertes

#### Réponse 1

SIGHUP envoyé à Nginx déclenche un rechargement de configuration
plutôt qu'un arrêt. Le processus master relit les fichiers de
configuration, démarre de nouveaux workers avec la nouvelle config,
et laisse les anciens workers terminer leurs connexions en cours
avant de mourir. Le service ne connaît aucune interruption.

SIGTERM, lui, demande à Nginx de s'arrêter complètement — ce qui
coupe les connexions en cours et nécessite un redémarrage. Pour
une mise à jour de configuration en production, SIGHUP (ou
`systemctl reload nginx`) est toujours préférable.

#### Réponse 2

Les zombies apparaissent quand un processus enfant s'est terminé
mais que son parent n'a pas encore appelé `wait()` pour récupérer
son code de retour. Cela peut indiquer un bug dans le code du
parent, ou simplement un parent temporairement occupé.

On ne peut pas supprimer un zombie directement — il faut supprimer
son parent. Quand le parent meurt, les zombies sont adoptés par
PID 1 (systemd), qui appelle immédiatement `wait()` et les nettoie.
La commande est `kill <PPID_du_zombie>`. Si le parent est essentiel,
il faut corriger le bug dans son code.

#### Réponse 3

`trap cleanup EXIT` enregistre la fonction `cleanup` pour qu'elle
soit appelée dans tous les cas de sortie du script : fin normale,
erreur (`set -e`), signal SIGTERM, SIGINT, ou même `exit` explicite.

Dans un script de déploiement, c'est crucial pour garantir que les
fichiers de lock sont supprimés, que les fichiers temporaires sont
effacés, et que les processus partiellement démarrés sont arrêtés
en cas d'erreur. Sans `trap`, une erreur à mi-déploiement pourrait
laisser le système dans un état incohérent (lock toujours présent,
ancienne version arrêtée mais nouvelle pas démarrée).

---

## Conclusion du module

### Ce que vous avez appris

Vous avez construit une vision complète du cycle de vie des processus
Linux, depuis leur création par `fork()` jusqu'à leur terminaison
propre via SIGTERM. Vous maîtrisez les outils d'observation (`ps`,
`top`, `htop`), les mécanismes de contrôle (`&`, `bg`, `fg`, `nohup`)
et les signaux de communication (`kill`, `pkill`, `trap`).

Ces compétences couvrent exactement les situations que vous rencontrerez
au quotidien : diagnostiquer un serveur lent, libérer un port bloqué,
lancer des builds en arrière-plan, écrire des scripts de déploiement
robustes. Le TP vous a donné une boîte à outils réutilisable que vous
pouvez adapter immédiatement à vos projets.

### Aller plus loin

Si vous souhaitez approfondir le sujet, plusieurs pistes s'offrent
à vous. La notion de **priorité des processus** (`nice` et `renice`)
permet de contrôler la façon dont le noyau alloue le CPU entre les
processus. Les **namespaces** et **cgroups** Linux sont les mécanismes
sur lesquels reposent Docker et les conteneurs, et constituent une
extension naturelle de ce que vous venez d'apprendre. Le module 15
sur systemd vous montrera comment les services de production gèrent
automatiquement le cycle de vie des processus.

### Conseils pour la pratique professionnelle

En production, appliquez toujours la règle SIGTERM avant SIGKILL :
donner au processus la chance de se terminer proprement évite la
corruption de données et les connexions pendantes côté base de données.
Prenez l'habitude de vérifier avec `kill -0 $PID` avant d'envoyer
un signal. Dans vos scripts de déploiement, utilisez systématiquement
`trap cleanup EXIT` pour garantir un état cohérent même en cas
d'erreur. Enfin, documentez les PIDs des processus critiques dans
des fichiers `.pid` — c'est une convention que toute votre équipe
comprendra instantanément.

### Ressources complémentaires

- `man 7 signal` : référence complète des signaux Linux avec leur
  comportement par défaut
- `man ps` : toutes les options de `ps`, dont les formats de sortie
  personnalisés
- [Linux Process Management — The Linux Documentation Project](https://tldp.org/LDP/tlk/kernel/processes.html) :
  explication du fonctionnement interne du noyau
- [Bash Guide — Signals](https://mywiki.wooledge.org/SignalTrap) :
  guide approfondi sur `trap` et la gestion des signaux en Bash
- `man 1 bash` section "JOB CONTROL" : documentation officielle
  du contrôle des jobs en Bash

### Mot de fin

La gestion des processus est l'une de ces compétences qui paraît
technique en théorie et devient un réflexe naturel en pratique.
Après quelques semaines passées à diagnostiquer des serveurs, vous
utiliserez `ps aux | grep`, `kill -HUP` et `nohup ... &` sans même
y réfléchir. Ce module vous a donné toutes les fondations nécessaires
— il ne vous reste plus qu'à les utiliser sur de vrais projets.
