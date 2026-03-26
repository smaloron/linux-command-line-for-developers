# Linux et le terminal : premiers pas

## Introduction

Pourquoi un développeur d'applications a-t-il besoin de Linux ?
Et une fois cette question répondue, comment y accéder concrètement
depuis votre poste de travail, quel que soit votre système
d'exploitation ?

Cette partie répond à ces deux questions fondamentales. Nous
commençons par l'essentiel : comprendre ce qu'est Linux, pourquoi
il domine l'écosystème du développement, et quelles distributions
vous rencontrerez en entreprise. Nous verrons ensuite comment ouvrir
un terminal Linux, que vous soyez sur Ubuntu, macOS ou Windows.

Pensez à cette partie comme à l'ouverture d'une boîte à outils.
Avant de saisir un marteau ou un tournevis, vous devez savoir ce
que contient la boîte et comment l'ouvrir. Linux, c'est cette boîte
à outils que chaque développeur professionnel doit apprendre à
ouvrir.

### Pourquoi Linux pour un CDA ?

Avez-vous déjà demandé à votre application préférée sur quel système
elle fonctionne ? Il y a de très fortes chances que la réponse soit
Linux — même si vous l'utilisez depuis Windows ou macOS.

Linux n'est pas né pour les postes de travail des particuliers. Il a
été conçu, dès les années 1990, comme un système d'exploitation
robuste, stable et ouvert, idéal pour les serveurs. Aujourd'hui,
cette domination est totale : les grandes plateformes comme
Google, Amazon, Meta ou Netflix font tourner leurs infrastructures
sur Linux. Les hébergeurs cloud (AWS, Azure, GCP) proposent Linux
comme système par défaut. Docker, le moteur de conteneurs que vous
utiliserez tout au long de votre formation, repose entièrement sur
des mécanismes du noyau Linux.

Pour un Concepteur Développeur d'Applications, cela se traduit par
des situations très concrètes :

Vous écrivez une application Node.js sur votre Mac. Elle fonctionne
parfaitement. Vous la déployez sur un serveur Ubuntu dans le cloud.
Elle ne démarre pas. La raison ? Un chemin de fichier avec une
majuscule différente — Linux distingue les majuscules des
minuscules, macOS non. Ce genre de problème, seule la connaissance
de Linux permet de le diagnostiquer et de le corriger rapidement.

Vous configurez un pipeline GitHub Actions pour automatiser les
tests et le déploiement de votre projet. Chaque étape du pipeline
est un script shell qui s'exécute dans un conteneur Linux. Sans
compréhension du terminal Linux, vous copiez des recettes sans les
comprendre, et vous êtes démuni face à la moindre erreur.

Voici les raisons pour lesquelles Linux est incontournable pour un
CDA :

**Domination des serveurs et du cloud.** Linux équipe la quasi-
totalité des serveurs web, des machines virtuelles cloud et des
nœuds Kubernetes. Déployer une application signifie travailler sur
Linux.

**Écosystème natif des outils de développement.** Git, Docker, Node.js,
Python, les compilateurs, les outils de build : tous ont été conçus
en premier lieu pour Linux. Sur d'autres systèmes, ils sont portés ;
sur Linux, ils sont chez eux.

**Pipelines CI/CD.** GitHub Actions, GitLab CI, Jenkins, CircleCI :
tous les systèmes d'intégration et de déploiement continu exécutent
leurs tâches dans des environnements Linux.

**Les conteneurs sont Linux.** Un conteneur Docker, c'est un processus
Linux isolé. Comprendre Linux, c'est comprendre le fonctionnement
réel des conteneurs.

**Le référentiel CDA l'exige.** La compétence de configuration et de
déploiement d'environnements applicatifs est évaluée dans le titre.
Elle suppose la maîtrise de la ligne de commande Linux.

#### Les distributions Linux en entreprise

Linux n'est pas un seul système, mais un noyau autour duquel
gravitent de nombreuses distributions. Une distribution est un
ensemble cohérent comprenant le noyau Linux, un gestionnaire de
paquets, des outils système et parfois une interface graphique.

En entreprise, vous rencontrerez principalement :

**Ubuntu et Debian** sont les distributions les plus répandues pour
les serveurs applicatifs et les environnements de développement.
Ubuntu, basé sur Debian, est particulièrement apprécié pour sa
stabilité, ses mises à jour régulières et son excellente
documentation. C'est la distribution que nous utilisons comme
référence dans ce cours.

**CentOS / RHEL (Red Hat Enterprise Linux)** sont très présents dans
les grandes entreprises, notamment dans les secteurs bancaire et
industriel. Red Hat est souvent préféré pour des raisons de support
commercial et de certifications.

**Alpine Linux** est une distribution minimaliste, conçue pour les
conteneurs Docker. Elle pèse quelques mégaoctets seulement, là où
Ubuntu en pèse plusieurs centaines. Vous la rencontrerez dans les
images Docker de base.

<note>
Dans ce cours, les exemples et commandes sont compatibles avec
Ubuntu et Debian. La quasi-totalité des commandes fonctionnent
de manière identique sur CentOS/RHEL. Les différences seront
signalées explicitement lorsqu'elles existent.
</note>

#### Exemple pratique {id="exemple-pratique-1"}

Pour vérifier la distribution Linux d'un système, utilisez l'une de
ces commandes :

```bash
# Afficher les informations sur la distribution
cat /etc/os-release

# Afficher le nom de la distribution uniquement
lsb_release -d

# Afficher la version du noyau Linux
uname -r
```

Exemple de sortie sur Ubuntu 22.04 :

```
NAME="Ubuntu"
VERSION="22.04.3 LTS (Jammy Jellyfish)"
ID=ubuntu
ID_LIKE=debian
PRETTY_NAME="Ubuntu 22.04.3 LTS"
VERSION_ID="22.04"
```

#### Exercice 1

Vous venez de prendre en charge un nouveau projet. Votre responsable
vous demande de vérifier sur quel système tourne le serveur de
préproduction avant de déployer votre application.

Vous avez accès au terminal du serveur. Listez les commandes que
vous utiliseriez pour identifier rapidement : la distribution Linux,
sa version, et la version du noyau installé. Expliquez en une phrase
ce que vous apprend chaque commande.

##### Correction exercice 1 {collapsible="true"}

Pour identifier un serveur Linux, trois commandes sont suffisantes :

```bash
# 1. Identifier la distribution et sa version
cat /etc/os-release
# Lit le fichier standard contenant toutes les infos de la
# distribution. Compatible avec toutes les distributions modernes.

# 2. Afficher un résumé lisible (si lsb_release est installé)
lsb_release -d
# Exemple de sortie : Description: Ubuntu 22.04.3 LTS
# Plus concis, mais pas toujours disponible sur les systèmes
# minimalistes.

# 3. Vérifier la version du noyau Linux
uname -r
# Exemple de sortie : 5.15.0-91-generic
# Utile pour vérifier la compatibilité avec certains drivers
# ou fonctionnalités système.
```

La combinaison `cat /etc/os-release` et `uname -r` est la plus
fiable car ces fichiers sont présents sur toutes les distributions
Linux modernes, même sans outils supplémentaires installés.

---

### Accéder à un terminal Linux

Comment faire vos premiers pas si vous n'avez pas Linux installé sur
votre machine ? Bonne nouvelle : il existe plusieurs façons d'accéder
à un terminal Linux, quel que soit votre système d'exploitation
actuel.

Vous pouvez vous représenter un terminal comme un guichet bancaire.
Le guichet (le terminal) est l'interface par laquelle vous
communiquez. Derrière le guichet se trouve un conseiller (le shell)
qui comprend vos demandes et les transmet aux systèmes de la banque
(le noyau Linux). Peu importe que vous vous approchiez du guichet
depuis la rue principale (Linux natif), par une porte latérale
(macOS), ou via une vidéoconférence (SSH), le guichet fonctionne de
la même façon.

#### Sous Linux natif

Si vous travaillez directement sur une machine Linux, votre terminal
est accessible depuis le menu des applications. Les émulateurs de
terminal les plus courants sont :

- **GNOME Terminal** : terminal par défaut sur Ubuntu avec interface
  GNOME, sobre et fonctionnel
- **Konsole** : terminal de l'environnement KDE, très configurable
- **Alacritty** : terminal ultrarapide rendu en GPU, favori des
  développeurs recherchant la performance
- **Tilix** : terminal avec gestion des panneaux, pratique pour
  afficher plusieurs terminaux côte à côte

Le raccourci clavier pour ouvrir un terminal est généralement
`Ctrl+Alt+T` sur Ubuntu.

#### Sous macOS

macOS est basé sur Unix (BSD), ce qui le rend très proche de Linux.
La grande majorité des commandes que vous apprendrez dans ce cours
fonctionnent de manière identique sur macOS.

L'application **Terminal.app** est intégrée au système
(`/Applications/Utilitaires/Terminal`). **iTerm2** est l'alternative
populaire parmi les développeurs : onglets, panneaux, profils
personnalisés, intégration avec `tmux`.

Depuis macOS Catalina (2019), le shell par défaut est **Zsh** au lieu
de Bash. La syntaxe est très proche ; les différences seront
signalées dans le cours.

#### Sous Windows : WSL 2

Windows Subsystem for Linux 2 (WSL 2) est la solution recommandée
pour les développeurs Windows. Il s'agit d'un véritable noyau Linux
qui s'exécute au sein de Windows, sans machine virtuelle
traditionnelle. Les performances sont excellentes et l'intégration
avec l'écosystème Windows est transparente.

<procedure>
<step>
Ouvrir PowerShell en tant qu'administrateur, puis exécuter :

```powershell
wsl --install
```

Cette commande installe WSL 2 et Ubuntu par défaut.
</step>
<step>
Redémarrer la machine lorsque demandé.
</step>
<step>
Au premier lancement, créer un nom d'utilisateur et un mot de passe
Linux (indépendants de votre compte Windows).
</step>
<step>
Accéder au terminal Linux depuis le menu Démarrer en cherchant
"Ubuntu", ou depuis Windows Terminal.
</step>
</procedure>

<tip>
**Windows Terminal** est l'application recommandée pour gérer vos
terminaux sous Windows. Elle supporte WSL, PowerShell et CMD dans
des onglets, avec coloration syntaxique et thèmes. Installez-la
depuis le Microsoft Store.
</tip>

Depuis VS Code sous Windows, l'extension **Remote - WSL** permet
d'ouvrir directement votre espace de travail Linux dans l'éditeur.

#### Via Docker

Si Docker est installé sur votre machine, vous pouvez obtenir un
terminal Linux en quelques secondes sans rien installer d'autre :

```bash
# Lancer un conteneur Ubuntu interactif
docker run -it ubuntu bash

# Lancer un conteneur Alpine (ultra-léger)
docker run -it alpine sh
```

L'option `-it` attache un terminal interactif au conteneur.
Lorsque vous quittez le shell, le conteneur s'arrête. C'est la
méthode idéale pour tester des commandes dans un environnement
isolé et jetable.

#### Via SSH

SSH (Secure Shell) est le protocole standard pour se connecter à un
serveur distant. C'est de cette façon que vous administrerez vos
serveurs de production, de préproduction et de staging tout au long
de votre carrière.

```bash
# Syntaxe de base
ssh utilisateur@adresse-du-serveur

# Exemple
ssh alice@192.168.1.100

# Avec une clé SSH spécifique
ssh -i ~/.ssh/id_deploy alice@mon-serveur.com
```

La gestion des clés SSH et la configuration avancée sont abordées
en détail dans le module sur le réseau.

#### Via un Cloud IDE

Des environnements de développement en ligne proposent un terminal
Linux intégré, accessible depuis un simple navigateur :

- **GitHub Codespaces** : environnement VS Code complet dans le
  cloud, basé sur Ubuntu
- **Gitpod** : similaire à Codespaces, orienté open source
- **Replit** : environnement plus simple, adapté aux débutants
- **Google Cloud Shell** : terminal Debian directement dans la
  console Google Cloud

Ces solutions sont particulièrement utiles pour commencer sans
installation locale, ou pour collaborer à distance.

#### Exemple pratique {id="exemple-pratique-2"}

Voici comment vérifier que votre environnement Linux est correctement
configuré, quelle que soit la méthode d'accès choisie :

```bash
# Afficher le nom du système et la version du noyau
uname -a

# Afficher l'utilisateur connecté
whoami

# Afficher le répertoire courant
pwd

# Lister le contenu du répertoire courant
ls
```

Si ces quatre commandes s'exécutent sans erreur et affichent un
résultat cohérent, votre environnement est opérationnel.

#### Exercice 2

Vous intégrez une équipe de développement qui travaille en
environnement mixte : certains développeurs sont sur Linux, d'autres
sur macOS, d'autres encore sur Windows.

Votre responsable vous demande de rédiger un court guide (sous forme
de liste) indiquant à chaque profil la meilleure façon d'accéder à
un terminal Linux pour le projet. Le projet utilise Docker et
nécessite un accès SSH au serveur de staging.

Quelle solution recommanderiez-vous à chaque profil, et pourquoi ?
Justifiez chaque choix en une ou deux phrases.

##### Correction exercice 2 {collapsible="true"}

Voici les recommandations adaptées à chaque profil :

**Développeur sous Linux natif**
Solution : terminal natif de la distribution (GNOME Terminal,
Konsole, etc.).
Justification : l'environnement est déjà Linux. Aucune configuration
supplémentaire n'est nécessaire. SSH et Docker sont disponibles via
le gestionnaire de paquets (`apt install openssh-client docker.io`).

**Développeur sous macOS**
Solution : Terminal.app ou iTerm2, avec Homebrew pour les outils
complémentaires.
Justification : macOS est basé sur Unix, les commandes Linux
fonctionnent nativement. SSH est préinstallé. Docker Desktop pour
Mac est disponible sur le site officiel.

**Développeur sous Windows**
Solution : WSL 2 avec Ubuntu, via Windows Terminal.
Justification : WSL 2 fournit un vrai noyau Linux avec des
performances natives. Docker Desktop s'intègre parfaitement avec
WSL 2 (option à activer dans les paramètres Docker). SSH est
disponible dans Ubuntu via WSL.

**Alternative transversale pour tous les profils**
GitHub Codespaces ou Gitpod peuvent servir d'environnement commun
si l'équipe souhaite garantir un environnement identique pour tous,
indépendamment du système d'exploitation local. C'est particulièrement
utile pour l'onboarding des nouveaux arrivants.

---

## Exercice final

Vous venez de rejoindre une startup qui développe une application
web. Votre poste de travail est un PC Windows. L'infrastructure de
l'entreprise repose sur des serveurs Ubuntu dans le cloud AWS, et le
projet utilise Docker pour les environnements de développement.

On vous demande de préparer votre environnement de travail pour la
semaine suivante. Décrivez les étapes que vous suivez pour :

1. Mettre en place un terminal Linux fonctionnel sur votre poste
   Windows
2. Vérifier que Docker est accessible depuis ce terminal
3. Tester une connexion SSH vers un serveur hypothétique à l'adresse
   `staging.monprojet.com` avec l'utilisateur `deploy`
4. Identifier les informations système du serveur distant

Rédigez les commandes correspondantes et expliquez chaque étape.

### Correction exercice final {collapsible="true"}

**Étape 1 : Installer WSL 2 avec Ubuntu**

```powershell
# Dans PowerShell (administrateur)
wsl --install
# Redémarrer, puis créer un utilisateur Ubuntu
```

Vérification du bon fonctionnement après redémarrage :

```bash
# Dans le terminal Ubuntu (WSL)
uname -a
# Attendu : Linux ... Microsoft ... (indique que WSL est actif)
```

**Étape 2 : Vérifier Docker depuis WSL**

Docker Desktop pour Windows s'intègre avec WSL 2. Après
l'installation de Docker Desktop (site officiel docker.com),
activer l'intégration WSL dans les paramètres Docker.

```bash
# Dans le terminal WSL
docker --version
# Attendu : Docker version 24.x.x, build xxxxxxx

docker run hello-world
# Lance un conteneur de test. Affiche un message de succès si
# tout fonctionne.
```

**Étape 3 : Tester la connexion SSH**

```bash
# Vérifier que SSH est disponible
ssh -V
# Attendu : OpenSSH_x.x, OpenSSL x.x.x

# Tenter une connexion au serveur de staging
ssh deploy@staging.monprojet.com
# Au premier accès, accepter l'empreinte du serveur (yes)
# puis entrer le mot de passe ou utiliser une clé SSH
```

**Étape 4 : Identifier les informations du serveur distant**

Une fois connecté via SSH :

```bash
# Distribution et version
cat /etc/os-release

# Version du noyau
uname -r

# Architecture du processeur
uname -m

# Informations complètes du système
uname -a
```

Ces commandes donnent une vue complète de l'environnement serveur :
distribution (Ubuntu 22.04, par exemple), version du noyau (utile
pour la compatibilité avec Docker et certains modules système) et
architecture (x86_64 pour les serveurs classiques, arm64 pour les
instances Graviton d'AWS).

---

## Conclusion de la partie

Vous connaissez maintenant les deux piliers qui fondent ce module :
la raison d'être de Linux dans le développement professionnel, et
les moyens concrets d'y accéder depuis n'importe quel poste de
travail.

Linux n'est pas un choix idéologique. C'est le socle technique sur
lequel repose l'essentiel de l'infrastructure applicative mondiale.
En tant que CDA, vous serez régulièrement confronté à des serveurs
Linux, des conteneurs, des pipelines CI/CD : autant d'environnements
qui supposent une aisance en ligne de commande.

Qu'il s'agisse de WSL 2 sous Windows, du terminal macOS, d'un
conteneur Docker ou d'une connexion SSH à un serveur distant, les
outils pour accéder à Linux sont accessibles et bien documentés.
La prochaine étape est de comprendre ce qui se passe à l'intérieur
de ce terminal : le shell.
