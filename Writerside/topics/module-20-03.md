# Atelier 3 — Permissions et utilisateurs

## Introduction

Votre équipe de développement grandit. On vous demande de configurer le
serveur de développement partagé pour accueillir deux nouvelles personnes :
une développeuse front-end et un stagiaire back-end. Ils doivent pouvoir
travailler sur le même projet, mais avec des niveaux d'accès différents.
Le stagiaire ne doit pas pouvoir modifier les scripts de déploiement.

Après leur création de comptes, vous constatez que l'application de staging
ne fonctionne plus : les fichiers uploadés par l'application ne s'écrivent
pas dans le bon répertoire. C'est un problème de permissions classique.

Cet atelier vous guide à travers ces deux situations : la gestion des
utilisateurs et des groupes, puis le diagnostic et la correction d'un
problème de permissions.

<warning>
Cet atelier nécessite les droits `sudo`. Si vous travaillez sur une machine
partagée ou de production, réalisez-le dans une machine virtuelle ou un
conteneur Docker dédié.
</warning>

### Objectifs de l'atelier

- Créer des utilisateurs et des groupes Linux
- Configurer les permissions d'un répertoire de projet partagé
- Diagnostiquer et corriger un problème de permissions applicatives
- Comprendre et appliquer les permissions spéciales (setgid, sticky bit)

### Durée estimée

90 minutes

### Prérequis techniques

- Droits `sudo` sur la machine
- Maîtrise du module 7 (Permissions) et du module 9 (Utilisateurs)
- Machine virtuelle ou conteneur recommandé

---

## Étape 1 : Créer les utilisateurs et les groupes

### 1.1 Créer les groupes de travail

L'entreprise utilise deux groupes : `dev` pour les développeurs actifs,
et `stagiaires` pour les personnes en stage avec droits restreints.

```bash
# Créer les groupes
sudo groupadd dev
sudo groupadd stagiaires

# Vérifier la création
grep -E 'dev|stagiaires' /etc/group
```

### 1.2 Créer les nouveaux utilisateurs

```bash
# Créer la développeuse front-end
sudo useradd -m -s /bin/bash -G dev alice_front

# Créer le stagiaire back-end
sudo useradd -m -s /bin/bash -G stagiaires bob_stage

# Définir des mots de passe (pour les tests)
sudo passwd alice_front
# Saisissez un mot de passe
sudo passwd bob_stage
# Saisissez un mot de passe
```

### 1.3 Vérifier les comptes créés

```bash
# Voir les infos d'alice
id alice_front

# Voir les infos de bob
id bob_stage

# Vérifier que les répertoires home ont été créés
ls -la /home/
```

### 1.4 Ajouter un utilisateur existant au groupe dev

Votre propre compte (l'administrateur système) doit aussi faire partie
du groupe `dev` pour travailler sur le projet partagé.

```bash
# Remplacez "votre_login" par votre nom d'utilisateur réel
sudo usermod -aG dev votre_login

# Activer le nouveau groupe dans la session courante
newgrp dev

# Vérifier
groups
```

<note>
La commande `usermod -aG` ajoute un groupe sans retirer les groupes
existants. L'option `-a` (append) est cruciale : sans elle, vous
remplacerez tous les groupes de l'utilisateur par le seul groupe spécifié.
</note>

---

## Étape 2 : Configurer un répertoire de projet partagé

### 2.1 Créer la structure du projet partagé

```bash
# Créer le répertoire de projet partagé
sudo mkdir -p /srv/projet-web/{src,deploy,uploads,config}

# Vérifier les permissions par défaut
ls -la /srv/projet-web/
```

Par défaut, le propriétaire est `root` et le groupe est `root`.
Personne d'autre ne peut écrire. C'est à vous de corriger cela.

### 2.2 Attribuer le groupe dev au projet

```bash
# Changer le groupe du répertoire
sudo chown -R root:dev /srv/projet-web

# Donner au groupe les droits de lecture/écriture/exécution
sudo chmod -R 775 /srv/projet-web

# Vérifier
ls -la /srv/projet-web/
```

### 2.3 Appliquer le setgid pour héritage automatique

Sans setgid, les fichiers créés par Alice auront son groupe personnel
(`alice_front`) et Bob ne pourra pas les lire. Le setgid force les
nouveaux fichiers et répertoires à hériter du groupe du répertoire parent.

```bash
# Appliquer le bit setgid sur le répertoire projet
sudo chmod g+s /srv/projet-web
sudo chmod g+s /srv/projet-web/src

# Vérifier : un 's' doit apparaître à la place du 'x' du groupe
ls -la /srv/projet-web/
# drwxrwsr-x 4 root dev ... projet-web
```

**Tester le comportement** :

```bash
# Se connecter en tant qu'alice et créer un fichier
sudo -u alice_front touch /srv/projet-web/src/test_alice.js

# Vérifier le groupe du fichier créé
ls -la /srv/projet-web/src/
# Le fichier doit appartenir au groupe 'dev', pas à 'alice_front'
```

### 2.4 Protéger le répertoire de déploiement

Les scripts de déploiement dans `/srv/projet-web/deploy/` ne doivent
être modifiables que par les membres du groupe `dev`, pas par les
stagiaires. Le stagiaire peut lire, mais pas écrire.

```bash
# Créer un script de déploiement factice
sudo bash -c 'echo "#!/bin/bash
echo Deploiement en cours..." \
    > /srv/projet-web/deploy/deploy.sh'
sudo chmod +x /srv/projet-web/deploy/deploy.sh
sudo chown root:dev /srv/projet-web/deploy/deploy.sh

# Permissions 750 : dev peut lire/exécuter, les autres non
sudo chmod 750 /srv/projet-web/deploy/deploy.sh

# Vérifier
ls -la /srv/projet-web/deploy/
```

**Tester avec le stagiaire** :

```bash
# Bob (stagiaire) peut-il lire le script ?
sudo -u bob_stage cat /srv/projet-web/deploy/deploy.sh
# Résultat attendu : Permission denied

# Alice (dev) peut-elle le lire ?
sudo -u alice_front cat /srv/projet-web/deploy/deploy.sh
# Résultat attendu : le contenu s'affiche
```

---

## Étape 3 : Diagnostiquer un problème de permissions

### 3.1 Simuler le problème

L'application web tourne avec un utilisateur dédié `www-data`.
Elle doit pouvoir écrire dans le répertoire `uploads/`.

```bash
# Créer l'utilisateur applicatif (s'il n'existe pas déjà)
id www-data 2>/dev/null || sudo useradd -r -s /sbin/nologin www-data

# Simuler l'état problématique :
# uploads/ appartient à root et n'est accessible qu'à root
sudo chown root:root /srv/projet-web/uploads
sudo chmod 700 /srv/projet-web/uploads

# Tenter d'écrire en tant que www-data
sudo -u www-data touch /srv/projet-web/uploads/test_upload.jpg
# Résultat attendu : Permission denied
```

### 3.2 Diagnostiquer le problème

Face à une erreur de permissions, suivez cette démarche systématique :

```bash
# Étape 1 : Quel utilisateur exécute l'application ?
# (Dans un vrai cas, regarder la config du service ou ps aux)
ps aux | grep nginx  # ou apache, node, etc.

# Étape 2 : Quelles sont les permissions du répertoire cible ?
ls -la /srv/projet-web/
ls -la /srv/projet-web/uploads/

# Étape 3 : À quels groupes appartient www-data ?
id www-data

# Étape 4 : Peut-il lire le répertoire parent ?
sudo -u www-data ls /srv/projet-web/
```

Le diagnostic révèle :
- `uploads/` appartient à `root:root`
- Les permissions `700` n'accordent rien à `www-data`
- `www-data` n'est pas dans le groupe `dev`

### 3.3 Appliquer la correction

Deux approches sont possibles. Choisissez la plus appropriée selon le
contexte :

**Approche 1 : Changer le propriétaire du répertoire**

```bash
# www-data devient propriétaire du répertoire uploads
sudo chown www-data:www-data /srv/projet-web/uploads
sudo chmod 755 /srv/projet-web/uploads

# Test
sudo -u www-data touch /srv/projet-web/uploads/test_upload.jpg
ls -la /srv/projet-web/uploads/
```

**Approche 2 : Ajouter www-data au groupe dev**

```bash
# Remettre les permissions d'origine
sudo chown root:root /srv/projet-web/uploads
sudo chmod 700 /srv/projet-web/uploads

# Ajouter www-data au groupe dev
sudo usermod -aG dev www-data

# Donner les droits d'écriture au groupe
sudo chmod 770 /srv/projet-web/uploads
sudo chown root:dev /srv/projet-web/uploads

# Tester (note: nécessite une nouvelle session pour www-data)
# Dans un contexte réel, redémarrez le service applicatif
sudo -u www-data /bin/bash -c \
    'touch /srv/projet-web/uploads/test_upload.jpg'
```

<note>
L'approche 1 est plus simple et souvent préférable pour un répertoire
d'upload dédié. L'approche 2 est utile quand l'application a besoin
d'accéder à plusieurs répertoires du projet avec des droits cohérents.
</note>

---

## Étape 4 : Appliquer le sticky bit

### 4.1 Problème sans sticky bit

Dans un répertoire partagé en écriture, un utilisateur peut supprimer
les fichiers d'un autre. Démonstration :

```bash
# S'assurer qu'alice et bob peuvent écrire dans uploads
sudo chmod 777 /srv/projet-web/uploads

# Alice crée un fichier
sudo -u alice_front touch /srv/projet-web/uploads/rapport_alice.pdf

# Bob supprime le fichier d'Alice !
sudo -u bob_stage rm /srv/projet-web/uploads/rapport_alice.pdf
# Cela fonctionne, c'est le problème.
```

### 4.2 Solution : le sticky bit

```bash
# Appliquer le sticky bit
sudo chmod +t /srv/projet-web/uploads

# Vérifier : un 't' doit apparaître à la fin des permissions
ls -la /srv/projet-web/
# drwxrwxrwt 2 root root ... uploads

# Tester à nouveau
sudo -u alice_front touch /srv/projet-web/uploads/rapport_alice.pdf
sudo -u bob_stage rm /srv/projet-web/uploads/rapport_alice.pdf
# Résultat attendu : Operation not permitted
```

---

## Étape 5 : Récapitulatif des permissions finales

Vérifiez que votre configuration finale correspond bien aux exigences :

```bash
# Vue d'ensemble des permissions du projet
ls -laR /srv/projet-web/
```

Tableau attendu :

| Répertoire/Fichier | Propriétaire | Groupe | Permissions | Effet |
|--------------------|--------------|--------|-------------|-------|
| `/srv/projet-web/` | root | dev | `rwxrwsr-x` | dev peut écrire, setgid actif |
| `src/` | root | dev | `rwxrwsr-x` | héritage de groupe |
| `deploy/deploy.sh` | root | dev | `rwxr-x---` | stagiaires exclus |
| `uploads/` | root | root | `rwxrwxrwt` | sticky bit |
| `config/` | root | dev | `rwxrwxr-x` | lecture pour tous |

## Correction de l'atelier {collapsible="true"}

### Récapitulatif des commandes clés

```bash
# Créer un groupe
sudo groupadd nom_groupe

# Créer un utilisateur avec home et shell
sudo useradd -m -s /bin/bash -G groupe1,groupe2 login

# Ajouter un utilisateur à un groupe existant (sans retirer les autres)
sudo usermod -aG groupe login

# Changer propriétaire et groupe récursivement
sudo chown -R user:groupe /chemin

# Permissions 775 : user=rwx, group=rwx, others=r-x
sudo chmod 775 /chemin

# Activer setgid sur un répertoire
sudo chmod g+s /chemin

# Activer sticky bit sur un répertoire
sudo chmod +t /chemin
```

### Pourquoi ces commandes ne suffisent-elles pas toujours ?

Un problème fréquent en pratique : même après `usermod -aG`, l'utilisateur
garde ses anciens groupes **dans sa session courante**. Il faut se
déconnecter et se reconnecter (ou lancer `newgrp`) pour que les nouveaux
groupes prennent effet. En contexte de service (Nginx, Node...), le
redémarrage du service applique les changements.

## Conclusion de l'atelier

La gestion des permissions est l'une des compétences les plus pratiques
d'un développeur qui touche aux serveurs. Les bugs de permissions sont
extrêmement courants lors des déploiements. Avec une méthode claire —
identifier l'utilisateur qui tourne, vérifier les permissions du chemin
complet, corriger le niveau minimal nécessaire — vous résoudrez ces
problèmes rapidement et de façon sécurisée.
