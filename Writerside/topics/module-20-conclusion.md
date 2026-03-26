# Conclusion du module 20

Ce module vous a conduit à travers sept ateliers progressifs, du plus simple
au plus intégrateur. Vous avez quitté la théorie pour entrer dans la pratique,
en vous confrontant à des situations que vous rencontrerez réellement dans
votre activité professionnelle.

Voici la correspondance entre les objectifs annoncés en introduction et ce
que vous avez accompli dans chaque atelier :

**Naviguer dans une arborescence inconnue et manipuler les fichiers** :
couvert par l'atelier 1, qui vous a placé face à un répertoire désorganisé
à remettre en ordre, en utilisant `find`, le globbing, et les liens
symboliques.

**Construire des pipelines de traitement de texte** : couvert par l'atelier 2,
où vous avez analysé des logs, traité un fichier CSV avec `awk`, et interrogé
une API avec `curl` + `jq`.

**Configurer et résoudre des problèmes de permissions** : couvert par
l'atelier 3, qui vous a fait créer des utilisateurs et groupes, configurer
le setgid et le sticky bit, et diagnostiquer un problème de permissions
applicative.

**Administrer les connexions SSH et tester des endpoints réseau** : couvert
par l'atelier 4, avec la configuration des clés, du fichier `~/.ssh/config`,
les tests d'API REST, et les transferts avec `rsync`.

**Écrire des scripts Bash robustes** : couvert par l'atelier 5, avec trois
scripts complets intégrant gestion des erreurs, journalisation et rotation
de sauvegardes.

**Administrer un serveur Linux** : couvert par l'atelier 6, avec Nginx,
systemd, le diagnostic d'espace disque, et la planification avec cron.

**Déployer une application web complète** : couvert par l'atelier 7,
qui a combiné l'ensemble des compétences dans un projet de déploiement
réaliste de bout en bout.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande permet de rechercher tous les fichiers
`.log` modifiés dans les 7 derniers jours sous `/var` ?

A. `find /var -name "*.log" -mtime 7`
B. `ls -lt /var/**/*.log`
C. `find /var -name "*.log" -mtime -7`
D. `grep -r ".log" /var --mtime -7`

---

**Question 2** : Vous voulez que tous les fichiers créés dans un répertoire
partagé `/srv/projet` héritent automatiquement du groupe `dev`. Quelle
commande appliquez-vous sur ce répertoire ?

A. `chmod o+s /srv/projet`
B. `chmod g+s /srv/projet`
C. `chown -R dev /srv/projet`
D. `chmod +t /srv/projet`

---

**Question 3** : Dans un script Bash, quelle ligne de shebang combinée à
quelle option `set` permet d'arrêter le script dès la première erreur,
d'y compris dans les pipes ?

A. `#!/bin/sh` et `set -e`
B. `#!/bin/bash` et `set -euo pipefail`
C. `#!/bin/bash` et `set -x`
D. `#!/usr/bin/env bash` et `set -v`

---

**Question 4** : Vous souhaitez que votre service `monapp` redémarre
automatiquement après un crash, mais pas plus de 3 fois en 60 secondes.
Quelles directives systemd utilisez-vous dans la section `[Service]` ?

A. `Restart=always` et `RestartSec=3`
B. `RestartLimit=3` et `RestartInterval=60`
C. `Restart=on-failure`, `StartLimitBurst=3` et
   `StartLimitIntervalSec=60s`
D. `AutoRestart=3` et `RestartDelay=60`

---

**Question 5** : Quelle commande permet de connaître le processus qui
écoute sur le port 8080 ?

A. `ps aux | grep 8080`
B. `netstat -p 8080`
C. `sudo lsof -i :8080`
D. `ping localhost:8080`

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre `&&` et `;` dans une
chaîne de commandes Bash. Dans quel cas utiliserait-on `||` ?

**Question 2** : Quelles sont les étapes pour diagnostiquer
méthodiquement un problème de permissions sur un fichier d'upload
applicatif (le fichier ne s'écrit pas dans le répertoire cible) ?

**Question 3** : Décrivez la structure minimale d'un service systemd
pour une application Node.js. Quelles directives considérez-vous
essentielles et pourquoi ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`-mtime -7` signifie "modifié il y a moins de 7 jours" (le signe moins
indique "moins de"). Sans le signe, `-mtime 7` signifie "exactement il y
a 7 jours" (rarement utile). Le signe plus (`-mtime +7`) signifie "il y a
plus de 7 jours". Cette nuance est importante : pour un nettoyage de logs
anciens, on utilisera `+30` (supprimer ce qui a plus de 30 jours).

#### Réponse 2 : **B**

`chmod g+s` active le bit setgid sur un répertoire. Avec ce bit, tout
nouveau fichier ou sous-répertoire créé dans `/srv/projet` hérite du groupe
du répertoire parent (`dev`), quel que soit le groupe principal de l'utilisateur
qui crée le fichier. C'est le mécanisme standard pour les répertoires de
projets partagés. Le `chmod +t` (option D) applique le sticky bit, qui
empêche la suppression des fichiers d'autrui mais n'affecte pas le groupe.

#### Réponse 3 : **B**

`set -euo pipefail` combine trois comportements essentiels : `-e` stoppe
à la première erreur, `-u` signale une erreur si une variable non définie
est utilisée, et `-o pipefail` propage le code d'erreur d'une commande
échouée dans un pipe. Sans `-o pipefail`, `commande_echouee | grep motif`
retournerait 0 (succès de grep) même si la première commande a échoué.
L'option `-x` (option C) active le mode debug (affiche chaque commande
avant exécution) et ne gère pas les erreurs.

#### Réponse 4 : **C**

`Restart=on-failure` déclenche le redémarrage uniquement en cas d'erreur
(pas sur un arrêt propre). `StartLimitBurst=3` combiné à
`StartLimitIntervalSec=60s` limite à 3 tentatives en 60 secondes. Si
cette limite est atteinte, systemd passe le service en état "failed" et
n'essaie plus de redémarrer, ce qui évite une boucle infinie d'un service
défaillant. Les directives des autres options ne sont pas des directives
systemd valides.

#### Réponse 5 : **C**

`sudo lsof -i :8080` liste les processus qui utilisent le port 8080.
`ss -tlnp | grep :8080` est une alternative équivalente. L'option A
(`ps aux | grep 8080`) peut trouver des faux positifs (processus dont
le nom contient "8080") et ne garantit pas que c'est le port réseau.
`ping` (option D) est un outil ICMP qui ne gère pas les ports.

### Réponses aux questions ouvertes

#### Réponse 1

`&&` exécute la commande suivante uniquement si la précédente a réussi
(code de retour 0). `npm install && npm run build` ne lancera le build
que si l'installation s'est déroulée sans erreur. `;` exécute les
commandes séquentiellement sans condition : `cmd1 ; cmd2` lancera `cmd2`
que `cmd1` ait réussi ou échoué. `||` est le contraire de `&&` : il
exécute la commande suivante uniquement si la précédente a échoué. On
l'utilise pour gérer les cas d'erreur ou fournir une valeur par défaut :
`mkdir /tmp/cache || echo "Le répertoire existe déjà"`. Les trois peuvent
être combinés : `mkdir dir && cd dir || echo "Echec"`.

#### Réponse 2

La démarche méthodique est la suivante. En premier lieu, identifier
l'utilisateur qui exécute l'application avec `ps aux | grep nom_processus`
ou en consultant la configuration du service systemd. En second lieu,
inspecter les permissions du répertoire cible avec `ls -la /chemin/uploads`
pour lire les permissions, le propriétaire et le groupe. En troisième lieu,
vérifier à quels groupes appartient cet utilisateur avec `id nom_utilisateur`.
En quatrième lieu, tenter de reproduire l'erreur manuellement avec
`sudo -u www-data touch /chemin/uploads/test`. Une fois le problème confirmé,
choisir la correction minimale nécessaire : soit `chown www-data:www-data`
sur le répertoire, soit `usermod -aG groupe www-data` puis ajuster les
permissions de groupe. Ne jamais utiliser `chmod 777` en production.

#### Réponse 3

Un service systemd minimal pour Node.js comporte trois sections. La section
`[Unit]` avec `Description` pour nommer le service et `After=network.target`
pour démarrer après le réseau. La section `[Service]` avec : `User` et
`Group` (ne jamais lancer en root), `WorkingDirectory` (répertoire de travail),
`ExecStart` avec le chemin absolu vers node et le script (`/usr/bin/node
/srv/app/app.js`), `EnvironmentFile` pour charger le fichier `.env`,
`Restart=on-failure` pour le redémarrage automatique, et `StandardOutput=journal`
pour que les logs soient accessibles via `journalctl`. La section `[Install]`
avec `WantedBy=multi-user.target` pour l'activation au démarrage. Les
directives `Restart` et `EnvironmentFile` sont particulièrement importantes
en production : sans elles, l'application s'arrête définitivement au premier
crash et ne peut pas lire ses variables de configuration.

---

## Conclusion du module

### Ce que vous avez appris

Ce module vous a fait traverser l'ensemble du spectre des compétences Linux
attendues d'un concepteur développeur d'applications. Vous savez maintenant
organiser et rechercher des fichiers avec méthode, analyser des logs et des
données en construisant des pipelines efficaces, gérer finement les
permissions dans un contexte multi-utilisateurs, travailler à distance via
SSH avec des connexions sécurisées par clé, automatiser des tâches répétitives
avec des scripts Bash robustes, administrer des services avec systemd,
configurer Nginx comme reverse proxy, et déployer une application complète
de bout en bout.

Ces compétences s'inscrivent directement dans le référentiel CDA :
déployer, configurer et automatiser sur des environnements Linux est une
attente concrète du titre professionnel, et vous avez maintenant une
expérience pratique sur chacun de ces axes.

### Aller plus loin

Si vous souhaitez approfondir, voici quelques pistes naturelles après ce
module. L'automatisation avec Ansible permet de gérer des dizaines de
serveurs avec des playbooks déclaratifs, là où vous avez écrit des scripts
Bash. La conteneurisation avec Docker et Docker Compose constitue la suite
logique du déploiement manuel que vous avez pratiqué. L'orchestration avec
Kubernetes représente l'étape d'après pour les applications à grande échelle.
Côté observabilité, la stack Prometheus + Grafana permet de construire des
tableaux de bord de monitoring au-delà du simple `htop`. Enfin, la mise en
place de pipelines CI/CD avec GitHub Actions ou GitLab CI automatise le
processus de déploiement que vous avez scripté manuellement.

### Conseils pour la pratique professionnelle

Gardez un carnet de bord (un fichier texte, un Gist, une note) où vous
notez les commandes qui ont résolu des problèmes réels. Après quelques mois,
ce carnet devient une ressource précieuse que vous consulterez régulièrement.

Mettez en place des alias pour les commandes que vous tapez souvent.
`alias ll='ls -lah'`, `alias gs='git status'`, `alias dc='docker compose'`
sont de petits gains qui s'accumulent.

Ne supprimez jamais directement des fichiers ou des répertoires sur un
serveur de production sans avoir vérifié deux fois. La commande `rm -rf`
n'a pas de corbeille. Prenez l'habitude du flag `-i` (confirmation
interactive) ou de déplacer d'abord dans un répertoire de quarantaine.

Documentez vos scripts. Un script sans commentaire est incompréhensible
six mois plus tard, même par son auteur. Une ligne de description en en-tête
et quelques commentaires sur les parties non évidentes suffisent.

### Ressources complémentaires

**Pratique interactive** : [OverTheWire Bandit](https://overthewire.org/wargames/bandit/)
propose des niveaux de jeux qui vous font pratiquer Linux dans des situations
de défi progressives. C'est ludique et formateur.

**Référence Bash** : [The Bash Hackers Wiki](https://wiki.bash-hackers.org/)
est la référence la plus complète sur les subtilités de Bash. Utile quand
vous cherchez à comprendre un comportement inattendu.

**Vérificateur de scripts** : [ShellCheck](https://www.shellcheck.net/)
analyse vos scripts Bash et signale les erreurs et mauvaises pratiques.
Intégrez-le dans votre éditeur ou dans votre pipeline CI.

**Référence des commandes** : [TLDR Pages](https://tldr.sh/) fournit des
pages de manuel simplifiées avec des exemples concrets. Bien plus rapide
à consulter que `man` quand vous cherchez juste la syntaxe d'une commande.

**Éditeur visuel de cron** : [Crontab Guru](https://crontab.guru/) permet
de vérifier la syntaxe d'une expression cron avant de l'écrire dans la
crontab. Indispensable.

**Décomposeur de commandes** : [Explainshell](https://explainshell.com/)
décompose n'importe quelle commande en expliquant chaque option. Très utile
pour comprendre des commandes trouvées dans des scripts ou de la documentation.

### Mot de fin

Vous avez parcouru un chemin considérable. La ligne de commande Linux fait
partie de ces outils qui semblent intimidants au premier abord et qui
deviennent rapidement indispensables. La fluidité vient avec la pratique :
chaque fois que vous travaillez sur un serveur, chaque script que vous écrivez,
chaque problème que vous résolvez renforce votre intuition.

Les développeurs qui maîtrisent le terminal ont un avantage concret dans
leur quotidien professionnel : ils sont plus autonomes, plus rapides face
aux incidents, et mieux équipés pour comprendre ce qui se passe vraiment
sur les machines qui font tourner leur code. Vous en faites maintenant partie.
