# Conclusion du module 9

## Récapitulatif

Ce module vous a guidé à travers l'un des systèmes fondamentaux de
Linux : la gestion des identités, des accès et des privilèges. Voici
ce que vous avez parcouru.

**Partie 1 — Utilisateurs et identités** : vous avez découvert comment
Linux identifie chaque utilisateur par un UID unique, comment les
informations sont stockées dans `/etc/passwd` et `/etc/shadow`, et
comment utiliser les commandes `whoami`, `id`, `who`, `w` et `su`
pour naviguer entre les contextes utilisateurs. Vous savez maintenant
lire et interpréter la structure d'un système Linux en termes
d'identités.

**Partie 2 — Gestion des utilisateurs et groupes** : vous avez appris
à créer des comptes humains avec `useradd`/`adduser`, des comptes de
service avec les bonnes options (`--system`, `--nologin`), à les
modifier avec `usermod` et à les organiser en groupes. Vous avez
configuré des répertoires partagés avec les permissions setgid pour
garantir l'héritage de groupe — une technique indispensable pour les
environnements collaboratifs.

**Partie 3 — sudo et sécurité** : vous avez maîtrisé `sudo` dans ses
usages quotidiens et dans sa configuration avancée via `/etc/sudoers`
et `/etc/sudoers.d/`. Vous avez compris pourquoi travailler en root
au quotidien est risqué et comment configurer des profils de droits
granulaires pour les humains, les agents CI/CD et les comptes de
service.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande permet d'ajouter l'utilisateur
`bob` au groupe `docker` sans lui retirer ses autres groupes ?

A. `sudo usermod -G docker bob`
B. `sudo groupadd docker bob`
C. `sudo usermod -aG docker bob`
D. `sudo addgroup bob docker`

---

**Question 2** : Quel fichier contient les hashs des mots de passe
des utilisateurs Linux ?

A. `/etc/passwd`
B. `/etc/group`
C. `/etc/sudoers`
D. `/etc/shadow`

---

**Question 3** : Vous souhaitez créer un compte de service pour une
application web. Lequel de ces ensembles d'options est le plus
approprié ?

A. `useradd --create-home --shell /bin/bash webapp`
B. `useradd --system --no-create-home --shell /usr/sbin/nologin webapp`
C. `adduser --disabled-login webapp`
D. `useradd --uid 0 --shell /usr/sbin/nologin webapp`

---

**Question 4** : Quelle est la différence entre `su bob` et `su - bob` ?

A. `su - bob` demande le mot de passe de root, `su bob` demande
   celui de l'utilisateur courant
B. `su - bob` charge l'environnement complet de bob (home, PATH,
   profile), `su bob` conserve l'environnement courant
C. `su - bob` n'est disponible que pour root, `su bob` est
   disponible pour tous
D. Il n'y a aucune différence fonctionnelle

---

**Question 5** : Dans `/etc/sudoers`, que signifie la règle suivante ?

```
ci_runner ALL=(ALL) NOPASSWD: /usr/bin/systemctl restart nginx
```

A. `ci_runner` peut redémarrer nginx en tant que root sans saisir
   de mot de passe, depuis n'importe quel hôte
B. `ci_runner` peut exécuter toutes les commandes sans mot de passe
C. Tous les utilisateurs peuvent redémarrer nginx sans mot de passe
D. `ci_runner` peut redémarrer nginx uniquement depuis l'hôte local

---

### Questions ouvertes

**Question 1** : Expliquez le principe du moindre privilège et
donnez deux exemples concrets de son application dans la gestion
des utilisateurs Linux pour un environnement de développement.

---

**Question 2** : Vous configurez un répertoire `/var/www/project`
pour que tous les membres du groupe `webteam` puissent lire et
écrire, que les fichiers créés par n'importe quel membre héritent
automatiquement du groupe `webteam`, et que les autres utilisateurs
n'aient aucun accès. Décrivez les commandes nécessaires et expliquez
le rôle du setgid dans ce contexte.

---

**Question 3** : Un collègue vous propose de créer un seul compte
`deploy` partagé entre tous les membres de l'équipe pour les
déploiements, avec le mot de passe noté dans le wiki interne.
Quels problèmes de sécurité et d'administration identifiez-vous ?
Quelle alternative recommanderiez-vous ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`usermod -aG docker bob` est la seule commande correcte. L'option
`-a` (append) est indispensable : sans elle, l'utilisateur perd tous
ses groupes actuels et ne conserve que le groupe spécifié. `-G`
seul écrase la liste de groupes. La commande `groupadd docker bob`
n'existe pas avec cette syntaxe. `addgroup bob docker` est valide
sur Debian/Ubuntu mais n'est pas universelle.

#### Réponse 2 : **D**

`/etc/shadow` contient les hashs des mots de passe, accessible
uniquement par root. `/etc/passwd` contient les informations
publiques des utilisateurs (UID, shell, home) mais plus les mots
de passe depuis les années 1990. La séparation entre ces deux
fichiers est une mesure de sécurité fondamentale : `/etc/passwd`
doit être lisible par tous les programmes, `/etc/shadow` ne l'est
que par root.

#### Réponse 3 : **B**

Pour un compte de service, les options `--system` (UID < 1000,
zone système), `--no-create-home` (pas de répertoire personnel
inutile) et `--shell /usr/sbin/nologin` (empêche toute connexion
interactive) sont les plus appropriées. Un UID 0 (réponse D)
serait root, ce qui est le contraire d'un compte de service
restreint.

#### Réponse 4 : **B**

`su - bob` simule une connexion complète : il charge le `.profile`
et le `.bashrc` de bob, place le répertoire courant dans `/home/bob`,
et initialise les variables d'environnement comme `HOME`, `PATH`
et `SHELL` avec les valeurs de bob. `su bob` sans tiret change
l'identité mais conserve l'environnement de l'appelant, ce qui peut
causer des problèmes dans les scripts (mauvais PATH, mauvais HOME).

#### Réponse 5 : **A**

La règle se lit ainsi : `ci_runner` (utilisateur), `ALL` (depuis
n'importe quel hôte), `=(ALL)` (en tant que n'importe quel
utilisateur, root par défaut), `NOPASSWD` (sans saisir de mot de
passe), `/usr/bin/systemctl restart nginx` (uniquement cette
commande précise). Les autres commandes ne sont pas autorisées.
C'est exactement la configuration recommandée pour un agent
d'automatisation.

---

### Réponses aux questions ouvertes

#### Réponse 1

Le principe du moindre privilège stipule que chaque entité (utilisateur,
processus, service) ne doit disposer que des droits strictement
nécessaires à l'accomplissement de sa fonction, et rien de plus.

Exemple 1 — comptes de service : une application web tourne avec
l'utilisateur `www-data` qui ne peut écrire que dans `/var/www` et
`/tmp`. Si l'application est compromise, l'attaquant ne peut pas
accéder aux fichiers de configuration système, aux bases de données
des autres applications, ni élever ses droits. Sans ce principe,
une faille dans un plugin WordPress pourrait compromettre tout le
serveur.

Exemple 2 — configuration sudo : l'agent de déploiement `ci_runner`
ne peut relancer que les services `nginx` et `myapp`, pas faire un
`apt install` ni créer des utilisateurs. Si le pipeline CI/CD est
compromis (injection dans le code déployé, par exemple), l'attaquant
est limité à ces deux services. Il ne peut pas installer de backdoor
système ou créer un compte persistant.

#### Réponse 2

```bash
# Créer le groupe (si nécessaire)
sudo groupadd webteam

# Créer le répertoire
sudo mkdir -p /var/www/project

# Assigner le propriétaire et le groupe
sudo chown root:webteam /var/www/project

# Permissions :
# user  : rwx (7) - root peut tout faire
# group : rwx (7) - webteam peut lire/écrire/entrer
# other :  -- (0) - personne d'autre n'a accès
# Le 2 en tête active le setgid
sudo chmod 2770 /var/www/project
```

Le setgid (bit spécial activé par `chmod g+s` ou `chmod 2...`) a
pour effet que tout fichier ou répertoire créé à l'intérieur hérite
automatiquement du groupe du répertoire parent (`webteam`), quel
que soit le groupe principal de l'utilisateur qui crée le fichier.
Sans setgid, un fichier créé par `bob` appartient au groupe `bob`,
et `carol` (membre de `webteam` mais pas de `bob`) ne pourrait pas
l'éditer.

#### Réponse 3

**Problèmes identifiés :**

Le compte partagé supprime toute traçabilité : si un déploiement
échoue ou si des fichiers sont modifiés de façon incorrecte,
impossible de savoir qui a fait l'action. C'est un problème majeur
lors d'audits de sécurité ou d'incidents.

Le mot de passe en clair dans le wiki est une faille grave. Toute
personne ayant accès au wiki peut se connecter, y compris un
prestataire, un stagiaire ou un ancien employé dont l'accès au
wiki n'a pas été révoqué à son départ.

Révoquer l'accès à un employé qui quitte l'entreprise nécessite
de changer le mot de passe et de le communiquer à tous les autres —
une opération lourde, souvent oubliée.

**Alternative recommandée :**

Créer un compte de service dédié (`deploy-bot` par exemple), avec
authentification par clé SSH uniquement (jamais par mot de passe),
des droits sudo limités aux actions de déploiement, et des clés SSH
individuelles par développeur. Chaque développeur a sa propre clé
SSH autorisée dans `~/.ssh/authorized_keys` du compte `deploy-bot`.
Révoquer l'accès d'un employé revient à supprimer sa clé du fichier
`authorized_keys` — une opération rapide, précise et sans impact
sur les autres.

---

## Conclusion du module

### Ce que vous avez appris

Vous avez acquis les compétences fondamentales pour administrer les
accès sur un système Linux. Vous savez maintenant qui sont les
utilisateurs (UID, GID, groupes), comment ils sont stockés et comment
les manipuler. Vous pouvez créer des comptes humains et des comptes
de service adaptés à chaque besoin, les organiser en groupes
pertinents et configurer des répertoires partagés avec les bonnes
permissions.

Concernant les objectifs fixés en introduction :

- Identifier l'identité d'un utilisateur : maîtrisé avec `id`,
  `whoami`, la lecture de `/etc/passwd` (partie 1)
- Créer, modifier et supprimer des utilisateurs et groupes :
  maîtrisé avec `useradd`, `usermod`, `userdel`, `groupadd`
  (partie 2)
- Ajouter un utilisateur à un groupe : maîtrisé avec `usermod -aG`
  et les cas d'usage Docker (partie 2)
- Utiliser `sudo` de façon sécurisée : maîtrisé, avec compréhension
  des risques du travail en root (partie 3)
- Configurer `/etc/sudoers` : maîtrisé avec les règles granulaires
  et les fichiers dans `/etc/sudoers.d/` (partie 3)
- Diagnostiquer des problèmes de permissions : pratiqué tout au long
  du module et dans le TP

### Aller plus loin

Si ces bases vous ont donné envie d'approfondir le sujet, plusieurs
pistes s'offrent à vous. Le système PAM (Pluggable Authentication
Modules) vous permettra de comprendre comment Linux gère
l'authentification à un niveau plus bas. Les ACL (Access Control
Lists) avec `getfacl` et `setfacl` offrent un modèle de permissions
plus fin que le trio user/group/others classique. Pour les
environnements d'entreprise, LDAP et Active Directory introduisent
une gestion centralisée des identités pour des parcs de serveurs
importants. Enfin, SELinux et AppArmor poussent le contrôle d'accès
bien au-delà de ce que nous avons vu ici.

### Conseils pour la pratique professionnelle

Prenez l'habitude de documenter les comptes que vous créez et leur
rôle, même brièvement dans le commentaire GECOS (`--comment`). Sur
un serveur que vous reprenez, auditez systématiquement les comptes
existants et leurs droits sudo avant toute intervention. Ne créez
jamais un compte ou un groupe "pour faire vite" — une configuration
de sécurité mal pensée est difficile à corriger après coup, surtout
en production. Et rappelez-vous : la règle d'or est de toujours
préférer `sudo commande` à une session root permanente.

### Ressources complémentaires

- `man sudoers` : documentation complète du format de configuration
- Linux Users and Groups, Arch Wiki :
  [wiki.archlinux.org/title/Users_and_groups](https://wiki.archlinux.org/title/Users_and_groups) —
  référence exhaustive et bien maintenue
- sudoers manual par Todd C. Miller :
  [sudo.ws/man/sudoers.man.html](https://www.sudo.ws/man/sudoers.man.html) —
  la documentation officielle de sudo
- "Unix and Linux System Administration Handbook" (Evi Nemeth et al.)
  — chapitre sur la gestion des utilisateurs, référence académique
- OverTheWire Bandit :
  [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/) —
  pratiquer les permissions Linux par le jeu
- `man useradd`, `man usermod`, `man groupadd` : toujours à portée
  de terminal

### Mot de fin

La gestion des utilisateurs et des privilèges est souvent perçue
comme une tâche administrative fastidieuse, réservée aux
administrateurs système. En réalité, c'est une compétence qui vous
distinguera en tant que développeur. Comprendre pourquoi une
application échoue à écrire dans un répertoire, savoir configurer
un agent CI/CD avec les droits minimaux nécessaires, sécuriser un
serveur de production dès sa mise en place : ce sont des compétences
que peu de développeurs maîtrisent, et que vos futurs employeurs ou
clients sauront reconnaître. Chaque fois que vous penserez à limiter
les droits d'un compte plutôt que de prendre le chemin facile du
tout-root, vous ferez du travail de professionnel.
