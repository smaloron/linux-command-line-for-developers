# Conclusion

Ce module vous a conduit des fondements de la gestion de paquets
jusqu'à l'écriture d'un script de provisioning professionnel. Vous
avez exploré les trois familles de gestionnaires de paquets les plus
répandues dans l'industrie — APT, DNF et APK — ainsi que les
méthodes complémentaires pour les outils qui existent en dehors
des dépôts officiels.

Pour chaque objectif du module, voici où vous avez acquis les
compétences correspondantes :

La maîtrise d'APT — installation, mise à jour, suppression, ajout
de dépôts tiers — a été couverte en profondeur dans la partie 11-01,
avec des exemples pratiques incluant Docker et GitHub CLI. Les parties
11-02 et 11-03 ont appliqué ces connaissances dans des contextes
réalistes.

La distinction entre les familles de gestionnaires (APT, DNF, APK)
a été abordée dans la partie 11-01, avec un tableau comparatif des
commandes équivalentes. La partie 11-03 a montré comment adapter
ces connaissances selon l'environnement cible.

L'installation hors gestionnaire de paquets — paquets `.deb`
manuels, binaires précompilés, gestionnaires de versions spécialisés
— a fait l'objet de toute la partie 11-02, avec des exemples concrets
pour nvm, pyenv et sdkman.

L'équipement d'un environnement de développement professionnel a
été traité en partie 11-03, avec un script de provisioning complet
intégrant la totalité des outils de la stack CDA.

L'écriture d'un script idempotent et automatisé a été le fil
directeur du TP, qui vous a guidé pas à pas dans la construction
d'un script de provisioning professionnel réutilisable.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande APT permet de mettre à jour la
liste des paquets disponibles SANS mettre à jour les paquets installés ?

A. `sudo apt upgrade`
B. `sudo apt full-upgrade`
C. `sudo apt update`
D. `sudo apt refresh`

---

**Question 2** : Vous installez un paquet `.deb` avec `dpkg -i` et
obtenez une erreur de dépendances manquantes. Quelle commande permet
de résoudre ces dépendances automatiquement ?

A. `sudo apt install paquet`
B. `sudo apt install -f`
C. `sudo dpkg --fix`
D. `sudo apt resolve`

---

**Question 3** : Dans un Dockerfile basé sur Alpine Linux, quelle
option de la commande `apk add` permet d'installer des paquets sans
stocker le cache dans l'image finale ?

A. `--no-store`
B. `--clean`
C. `--slim`
D. `--no-cache`

---

**Question 4** : Quel est l'avantage principal d'utiliser nvm pour
gérer Node.js par rapport à une installation via APT ?

A. nvm installe Node.js plus rapidement qu'APT
B. nvm permet de gérer plusieurs versions de Node.js en parallèle
   et de basculer selon le projet
C. nvm offre des versions de Node.js plus récentes qu'APK
D. nvm installe automatiquement les modules npm globaux nécessaires

---

**Question 5** : Qu'est-ce que signifie qu'un script de provisioning
est "idempotent" ?

A. Le script s'exécute en parallèle pour aller plus vite
B. Le script peut être exécuté plusieurs fois sans produire d'effets
   de bord indésirables
C. Le script installe toujours la dernière version disponible
D. Le script supprime les outils existants avant de les réinstaller

---

### Questions ouvertes

**Question 1** : Quelle est la différence entre `apt remove` et
`apt purge` ? Dans quel contexte professionnnel préféreriez-vous
l'un ou l'autre ?

**Question 2** : Pourquoi est-il généralement recommandé d'utiliser
nvm (ou pyenv, sdkman) plutôt que d'installer Node.js (ou Python,
Java) directement via APT sur un poste de développement ?

**Question 3** : Dans un Dockerfile, pourquoi est-il conseillé de
regrouper plusieurs `apk add` (ou `apt install`) en une seule
instruction `RUN`, et d'utiliser `--no-cache` sur Alpine ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`sudo apt update` met à jour uniquement la liste locale des paquets
disponibles — c'est un cache qui interroge les dépôts configurés.
Cette commande ne modifie pas les logiciels installés. C'est `apt upgrade`
(ou `apt full-upgrade`) qui effectue la mise à jour des paquets. La
bonne pratique est toujours d'exécuter `apt update` en premier, puis
`apt upgrade`.

#### Réponse 2 : **B**

`sudo apt install -f` (l'option `-f` signifie "fix broken") est la
commande standard pour résoudre les dépendances manquantes après une
installation `dpkg -i`. `dpkg` ne gère pas les dépendances lui-même ;
il s'appuie sur APT pour cette tâche. La séquence classique est donc :
`dpkg -i paquet.deb` → puis `apt install -f` si des erreurs de
dépendances apparaissent.

#### Réponse 3 : **D**

L'option `--no-cache` empêche `apk` de stocker son cache de paquets
dans le système de fichiers. Sans cette option, le cache s'accumule
dans l'image Docker et augmente sa taille sans apporter de valeur.
C'est une bonne pratique systématique dans les Dockerfiles Alpine :
`apk add --no-cache paquet`.

#### Réponse 4 : **B**

L'avantage principal de nvm est la gestion de plusieurs versions de
Node.js en parallèle. Un projet peut nécessiter Node.js 16, un autre
Node.js 20 : nvm permet de basculer instantanément entre les deux, et
même d'automatiser ce basculement via un fichier `.nvmrc`. APT ne peut
installer qu'une seule version à la fois, et changer de version implique
de désinstaller puis réinstaller.

#### Réponse 5 : **B**

Un script idempotent produit le même résultat qu'il soit exécuté une
ou dix fois. En pratique, cela signifie qu'il vérifie l'état actuel
avant d'agir : si Docker est déjà installé, il ne le réinstalle pas.
C'est une propriété fondamentale des scripts de provisioning et d'infra-
as-code : on peut les relancer après une interruption, sur une machine
partiellement configurée, ou pour vérifier l'état d'un système.

### Réponses aux questions ouvertes

#### Réponse 1

`apt remove` désinstalle les fichiers du logiciel mais conserve ses
fichiers de configuration (dans `/etc` généralement). `apt purge`
supprime le logiciel ET toute sa configuration.

En pratique, `apt remove` est utile quand vous voulez réinstaller
rapidement un paquet en conservant sa configuration existante. `apt purge`
est préférable pour une désinstallation définitive et propre, ou pour
repartir d'une configuration vierge lors du diagnostic d'un problème.
En production, `purge` est souvent préféré pour éviter de laisser des
configurations orphelines qui pourraient interférer avec de futures
installations.

#### Réponse 2

APT installe une version unique de Node.js, souvent en retard de
plusieurs mois sur la version officielle. Cela crée deux problèmes
majeurs pour un développeur.

D'abord, la gestion de projets multiples : si vous travaillez sur un
projet legacy (Node.js 16) et un projet récent (Node.js 20), APT ne
peut pas gérer les deux simultanément. Avec nvm, vous changez de version
en une commande, et le fichier `.nvmrc` permet d'automatiser ce
changement.

Ensuite, la version disponible dans les dépôts Ubuntu LTS peut être
significativement plus ancienne que la version LTS officielle de
Node.js. nvm vous donne accès aux versions officielles dès leur sortie.

Les mêmes arguments s'appliquent à pyenv pour Python et sdkman pour
Java. Ces gestionnaires de versions sont devenus des standards de fait
dans les environnements de développement professionnels.

#### Réponse 3

Chaque instruction `RUN` dans un Dockerfile crée une nouvelle **couche**
(layer) dans l'image. Ces couches sont empilées et constituent l'image
finale. Si on utilise trois `RUN` séparés pour `apk add`, on crée trois
couches, et le cache des paquets d'une commande peut rester dans une
couche intermédiaire même si on le supprime dans la suivante.

En regroupant toutes les installations en un seul `RUN` avec `&&`, on
crée une seule couche qui contient uniquement le résultat final. Avec
`--no-cache`, on s'assure que le cache de `apk` n'est pas écrit dans
le système de fichiers, ce qui évite qu'il soit capturé dans la couche.

Le résultat est une image plus petite, plus rapide à télécharger, et
dont les couches sont mieux réutilisées par le cache Docker lors des
rebuilds.

```docker
# À éviter : trois couches, cache potentiellement capturé
RUN apk update
RUN apk add curl
RUN apk add git

# Correct : une seule couche, pas de cache
RUN apk add --no-cache curl git
```

---

## Conclusion du module

### Ce que vous avez appris

Ce module vous a apporté une vision complète et pratique de la gestion
logicielle sous Linux, allant des commandes de base jusqu'à
l'automatisation avancée.

Vous maîtrisez désormais les gestionnaires de paquets APT, DNF et APK,
et savez adapter vos commandes selon la distribution cible. Vous êtes
capable d'installer des logiciels en dehors des dépôts officiels —
paquets `.deb`, binaires précompilés, gestionnaires de versions
spécialisés — en choisissant la méthode la plus adaptée au contexte.

Vous avez acquis la capacité d'équiper un environnement de développement
professionnel complet : outils système, Docker, runtimes de langages
(Node.js, Python, Java), outils de collaboration comme GitHub CLI.

Enfin, vous êtes en mesure d'écrire des scripts de provisioning
idempotents, documentés et réutilisables — une compétence directement
applicable à vos premiers jours en entreprise ou sur vos projets
personnels.

Ces compétences s'inscrivent dans une progression : elles préparent
le terrain pour les modules sur les services système (Module 15), le
scripting avancé (Module 14), et les tâches planifiées (Module 17).
La gestion des paquets est le fondement sur lequel tout le reste
s'appuie.

### Aller plus loin

Pour approfondir ces compétences, plusieurs pistes s'offrent à vous.
Ansible est l'outil de provisioning et de configuration le plus utilisé
en entreprise : il automatise tout ce que vous avez appris dans ce
module, mais à l'échelle de centaines de serveurs simultanément.
Terraform permet de décrire l'infrastructure elle-même (machines
virtuelles, réseaux, DNS) sous forme de code. Pour les conteneurs,
explorer les multi-stage builds Docker vous permettra d'aller encore
plus loin dans l'optimisation des images. Enfin, les outils de gestion
de configuration comme Chef et Puppet méritent d'être mentionnés pour
les environnements d'entreprise plus complexes.

### Conseils pour la pratique professionnelle

Documentez toujours vos scripts d'installation. Un script non documenté
est incompréhensible six mois plus tard, même pour vous. Versionner
vos scripts dans un dépôt Git est une évidence : l'historique des
modifications est précieux.

Testez vos scripts sur des machines vierges, idéalement des machines
virtuelles ou des conteneurs, avant de les déployer. Un script qui
fonctionne sur votre machine déjà configurée peut échouer sur une
machine propre si une dépendance a été oubliée.

Favorisez l'idempotence systématiquement. Un script qui échoue à
mi-parcours et ne peut pas être relancé est un problème. Un script
qui vérifie l'état avant d'agir est une solution.

### Ressources complémentaires

La documentation officielle d'APT est disponible sur le site Debian
à l'adresse `https://wiki.debian.org/Apt`. Pour nvm, le dépôt GitHub
`nvm-sh/nvm` contient une documentation complète et maintenue. Le site
officiel de pyenv à `https://github.com/pyenv/pyenv` détaille toutes
les options de configuration. Pour les bonnes pratiques Dockerfile,
la documentation officielle Docker sur `https://docs.docker.com/build/`
est la référence. Enfin, `shellcheck.net` est un outil indispensable
pour analyser et corriger vos scripts Bash avant de les déployer.

### Mot de fin

La gestion des paquets et des environnements est une de ces compétences
qui semble anodine au premier abord, mais qui fait la différence entre
un développeur qu'on appelle à la rescousse quand un serveur ne démarre
pas, et un développeur qui prépare l'environnement avant même que
l'équipe en ait besoin. Continuez à pratiquer, automatisez ce qui peut
l'être, et partagez vos scripts avec votre équipe : c'est ainsi qu'on
construit une culture technique solide.
