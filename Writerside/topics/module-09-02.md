# Partie 2 — Gérer les utilisateurs et les groupes

## Introduction

Vous venez de déployer votre première application sur un serveur.
Votre responsable vous demande de créer un compte pour le stagiaire
qui rejoint l'équipe la semaine prochaine, de mettre en place un
groupe `developers` partagé entre tous les développeurs, et
d'ajouter tout le monde au groupe `docker` pour qu'ils puissent
utiliser Docker sans taper `sudo` à chaque fois. Comment fait-on
tout cela ?

Pensez à l'administration des ressources humaines dans une entreprise.
Le service RH peut créer de nouveaux comptes (embauche), modifier les
accès (changement de poste), désactiver des comptes (départ) ou
ajouter des employés à de nouveaux départements (projets transverses).
Sur Linux, c'est vous — ou l'administrateur système — qui jouez ce
rôle, avec un ensemble de commandes dédiées.

Maîtriser la gestion des utilisateurs et des groupes, c'est être
capable de configurer finement qui peut faire quoi sur vos serveurs,
vos applications et vos pipelines de déploiement.

---

### Créer et gérer des utilisateurs

#### `useradd` et `adduser`

Linux propose deux façons de créer un utilisateur, et elles ne sont
pas équivalentes.

`useradd` est la commande bas niveau, présente sur toutes les
distributions. Elle fait exactement ce qu'on lui dit, ni plus ni
moins :

```bash
# Créer un utilisateur basique (peu pratique en pratique)
sudo useradd alice
```

Ce simple `useradd` crée l'entrée dans `/etc/passwd` mais ne crée
pas le répertoire personnel, ne définit pas de mot de passe, ne
configure pas le shell. L'utilisateur est inutilisable en l'état.

Pour créer un utilisateur complet avec `useradd`, il faut tout
préciser :

```bash
# Créer un utilisateur complet
sudo useradd \
    --create-home \
    --shell /bin/bash \
    --comment "Alice Martin" \
    --groups developers,docker \
    alice

# Définir son mot de passe
sudo passwd alice
```

Sur Debian et Ubuntu, `adduser` est une surcouche interactive qui
simplifie tout cela :

```bash
# Interactif : pose des questions et configure tout proprement
sudo adduser alice
```

`adduser` vous demandera le mot de passe, le nom complet, et créera
le répertoire personnel automatiquement. C'est la commande à
préférer pour créer des utilisateurs humains sur Ubuntu/Debian.

Voici les options les plus utiles de `useradd` pour les contextes
de déploiement :

```bash
# Créer un utilisateur de service (sans home, sans shell interactif)
# Typique pour une application web ou une base de données
sudo useradd \
    --system \
    --no-create-home \
    --shell /usr/sbin/nologin \
    --comment "Compte de service pour myapp" \
    myapp

# Vérifier que l'utilisateur a bien été créé
id myapp
grep "^myapp:" /etc/passwd
```

```mermaid
graph TD
    A["Créer un utilisateur"] --> B{"Type d'utilisateur ?"}
    B --> C["Utilisateur humain"]
    B --> D["Compte de service"]
    C --> E["sudo adduser nom\nCrée home, demande mdp\nUbuntu/Debian"]
    C --> F["sudo useradd -m -s /bin/bash\n--groups G1,G2 nom\nUniversel"]
    D --> G["sudo useradd --system\n--no-create-home\n--shell /usr/sbin/nologin nom\nPas de connexion interactive"]
```

#### Modifier un utilisateur : `usermod`

`usermod` (User Modify) permet de modifier un compte existant sans
le recréer. C'est la commande que vous utiliserez le plus souvent
en production.

```bash
# Changer le shell d'un utilisateur
sudo usermod --shell /bin/zsh alice

# Changer le répertoire personnel (sans déplacer les fichiers)
sudo usermod --home /data/home/alice alice

# Changer le répertoire personnel ET déplacer les fichiers
sudo usermod --home /data/home/alice --move-home alice

# Changer le nom de l'utilisateur
sudo usermod --login alice_martin alice

# Changer l'UID (attention aux permissions existantes !)
sudo usermod --uid 1005 alice

# Verrouiller un compte (sans le supprimer)
sudo usermod --lock alice

# Déverrouiller un compte
sudo usermod --unlock alice
```

L'option la plus utilisée en pratique est `--append --groups` (ou
`-aG`), qui ajoute un utilisateur à un groupe supplémentaire :

```bash
# Ajouter alice au groupe docker
# IMPORTANT : toujours utiliser -a (append) sinon l'utilisateur
# perd tous ses groupes actuels !
sudo usermod -aG docker alice

# Ajouter alice à plusieurs groupes d'un coup
sudo usermod -aG docker,developers,deploy alice
```

<warning>
Ne jamais utiliser `usermod -G groupe alice` sans le `-a`.
Sans `-a`, l'utilisateur perd tous ses groupes actuels et ne
conserve que ceux spécifiés. C'est une erreur classique qui peut
priver un utilisateur de ses droits d'accès.
</warning>

<note>
Après avoir ajouté un utilisateur à un groupe avec `usermod -aG`,
l'utilisateur doit se reconnecter (ou ouvrir une nouvelle session)
pour que le changement prenne effet. La commande `newgrp docker`
permet d'activer un nouveau groupe dans la session courante sans
se reconnecter.
</note>

#### Supprimer un utilisateur : `userdel`

```bash
# Supprimer le compte (conserve le répertoire personnel et les fichiers)
sudo userdel alice

# Supprimer le compte ET son répertoire personnel
sudo userdel --remove alice
```

<warning>
`userdel --remove` supprime définitivement le répertoire `/home/alice`
et tout son contenu. Assurez-vous d'avoir fait une sauvegarde ou de
ne pas en avoir besoin. Sur un serveur de production, il vaut mieux
verrouiller le compte (`usermod --lock`) plutôt que de le supprimer.
</warning>

#### Gérer les mots de passe : `passwd`

```bash
# Changer son propre mot de passe
passwd

# Changer le mot de passe d'un autre utilisateur (root uniquement)
sudo passwd alice

# Forcer l'utilisateur à changer son mot de passe à la prochaine connexion
sudo passwd --expire alice

# Verrouiller le mot de passe (empêche la connexion par mot de passe)
sudo passwd --lock alice

# Déverrouiller le mot de passe
sudo passwd --unlock alice
```

#### Exemple pratique {id="exemple-pratique-2"}

Voici un scénario complet : vous onboardez un nouveau développeur.

```bash
#!/bin/bash
# onboard_developer.sh
# Usage: ./onboard_developer.sh username "Prénom Nom"

set -euo pipefail

USERNAME="$1"
FULLNAME="$2"

echo "Création du compte pour $FULLNAME ($USERNAME)..."

# Créer l'utilisateur avec un shell bash et un home
sudo useradd \
    --create-home \
    --shell /bin/bash \
    --comment "$FULLNAME" \
    "$USERNAME"

# Ajouter aux groupes nécessaires
sudo usermod -aG docker,developers "$USERNAME"

# Forcer le changement de mot de passe à la première connexion
sudo passwd --expire "$USERNAME"

# Définir un mot de passe temporaire (à communiquer en sécurité)
echo "$USERNAME:TempPass123!" | sudo chpasswd

echo "Compte créé. L'utilisateur devra changer son mot de passe."
echo "Groupes assignés :"
id "$USERNAME"
```

#### Exercice 1

Votre équipe accueille trois nouveaux membres :

- `jdupont` (Jean Dupont), développeur backend
- `mmartin` (Marie Martin), développeuse frontend
- `cservice` (compte de service pour une application web)

Écrivez les commandes permettant de :

1. Créer les trois comptes. `cservice` ne doit pas avoir de shell
   interactif ni de répertoire personnel.
2. Ajouter `jdupont` et `mmartin` aux groupes `developers` et
   `docker`. (Créez ces groupes s'ils n'existent pas — la section
   suivante explique comment, mais vous pouvez anticiper avec
   `groupadd`.)
3. Forcer `jdupont` et `mmartin` à changer leur mot de passe
   à la prochaine connexion.
4. Vérifiez que les trois comptes ont bien été créés.

##### Correction exercice 1 {collapsible="true"}

```bash
# Créer les groupes (si nécessaire)
sudo groupadd developers
sudo groupadd docker

# 1. Créer les comptes utilisateurs

# Développeur backend
sudo useradd \
    --create-home \
    --shell /bin/bash \
    --comment "Jean Dupont" \
    jdupont

# Développeuse frontend
sudo useradd \
    --create-home \
    --shell /bin/bash \
    --comment "Marie Martin" \
    mmartin

# Compte de service (sans home, sans shell interactif)
sudo useradd \
    --system \
    --no-create-home \
    --shell /usr/sbin/nologin \
    --comment "Compte de service web" \
    cservice

# 2. Ajouter aux groupes
sudo usermod -aG developers,docker jdupont
sudo usermod -aG developers,docker mmartin

# 3. Forcer le changement de mot de passe
sudo passwd --expire jdupont
sudo passwd --expire mmartin

# 4. Vérification
echo "=== Vérification des comptes ==="
id jdupont
id mmartin
id cservice
grep -E "^(jdupont|mmartin|cservice):" /etc/passwd
```

**Point d'attention** : le compte `cservice` est créé avec
`--system`. Cela lui attribue automatiquement un UID inférieur
à 1000 (zone réservée aux comptes système) et ne crée pas de
répertoire personnel par défaut. C'est la bonne pratique pour
les comptes de service.

---

### Gérer les groupes

#### Qu'est-ce qu'un groupe ?

Un groupe est une collection d'utilisateurs qui partagent les mêmes
droits d'accès à certaines ressources. C'est le mécanisme qui permet
à plusieurs personnes de collaborer sur les mêmes fichiers sans
ouvrir les droits à tout le monde.

Voici le fichier `/etc/group` qui stocke les groupes :

```bash
cat /etc/group
```

```
docker:x:998:alice,bob,jdupont
developers:x:1002:alice,bob,jdupont,mmartin
www-data:x:33:
sudo:x:27:alice
```

Chaque ligne contient :

```
nom_groupe : mot_de_passe : GID : membres
```

Le mot de passe de groupe est rarement utilisé (remplacé par `x`).
Le GID identifie le groupe numériquement. Les membres sont listés
séparés par des virgules.

#### Les commandes de gestion des groupes

```bash
# Créer un groupe
sudo groupadd developers

# Créer un groupe avec un GID spécifique
sudo groupadd --gid 2000 developers

# Renommer un groupe
sudo groupmod --new-name dev-team developers

# Changer le GID d'un groupe
sudo groupmod --gid 2001 developers

# Supprimer un groupe
sudo groupdel developers

# Lister les groupes de l'utilisateur courant
groups

# Lister les groupes d'un utilisateur spécifique
groups alice

# Afficher le contenu du fichier /etc/group pour un groupe
grep "^docker:" /etc/group
```

#### Cas d'usage : le groupe `docker`

Sur Ubuntu, Docker est configuré pour que seul root puisse
l'utiliser par défaut. Pour qu'un développeur puisse lancer des
commandes Docker sans `sudo`, il suffit de l'ajouter au groupe
`docker` :

```bash
# Vérifier si le groupe docker existe
grep "^docker:" /etc/group

# Ajouter l'utilisateur au groupe docker
sudo usermod -aG docker alice

# L'utilisateur doit se reconnecter, ou utiliser newgrp
# dans la session courante
newgrp docker

# Vérifier que ça fonctionne
docker ps
```

<warning>
Appartenir au groupe `docker` est équivalent à avoir les droits
root sur la machine hôte. Un utilisateur dans le groupe `docker`
peut monter n'importe quel répertoire de l'hôte dans un conteneur
et y accéder avec les droits root. Sur un serveur de production,
limitez soigneusement l'accès à ce groupe.
</warning>

#### Cas d'usage : répertoire de projet partagé

Voici comment configurer un répertoire partagé entre tous les
membres d'une équipe :

```bash
# Créer le groupe de l'équipe
sudo groupadd developers

# Ajouter les développeurs au groupe
sudo usermod -aG developers alice
sudo usermod -aG developers bob

# Créer le répertoire du projet
sudo mkdir -p /opt/projects/myapp

# Donner la propriété au groupe developers
sudo chown root:developers /opt/projects/myapp

# Permissions : rwxrwxr-x
# le groupe peut lire et écrire, les autres peuvent lire
sudo chmod 775 /opt/projects/myapp

# Activer le setgid pour que les nouveaux fichiers héritent
# du groupe developers
sudo chmod g+s /opt/projects/myapp

# Vérifier
ls -la /opt/projects/
```

```
drwxrwsr-x 2 root developers 4096 mars  15 10:30 myapp
```

Le `s` à la place du `x` sur le groupe indique le **setgid** :
tout fichier créé dans ce répertoire appartiendra automatiquement
au groupe `developers`, quelle que soit l'appartenance de groupes
de l'utilisateur qui crée le fichier.

```mermaid
graph TD
    A["/opt/projects/myapp\nproprietaire: root:developers\npermissions: rwxrwsr-x"]
    B["alice (dans le groupe developers)\ncree fichier.txt"]
    C["fichier.txt\nproprietaire: alice:developers\n(grace au setgid)"]
    D["bob (dans le groupe developers)\npeut lire et ecrire fichier.txt"]
    E["charlie (pas dans developers)\npeut seulement lire (autres: r-x)"]

    B --> A
    A --> C
    C --> D
    C --> E
```

#### Exemple pratique {id="exemple-pratique-3"}

Configuration d'un environnement de déploiement pour une équipe :

```bash
#!/bin/bash
# setup_team_env.sh - Configure l'environnement partagé d'une équipe

set -euo pipefail

TEAM_GROUP="webteam"
DEPLOY_DIR="/var/www/app"
MEMBERS="alice bob carol"

# Créer le groupe de l'équipe
sudo groupadd "$TEAM_GROUP" 2>/dev/null || echo "Groupe existant"

# Ajouter les membres au groupe
for member in $MEMBERS; do
    if id "$member" &>/dev/null; then
        sudo usermod -aG "$TEAM_GROUP" "$member"
        echo "$member ajouté au groupe $TEAM_GROUP"
    else
        echo "ATTENTION: utilisateur $member inexistant"
    fi
done

# Créer et configurer le répertoire de déploiement
sudo mkdir -p "$DEPLOY_DIR"
sudo chown root:"$TEAM_GROUP" "$DEPLOY_DIR"
sudo chmod 2775 "$DEPLOY_DIR"  # 2 = setgid activé

echo "Configuration terminée."
echo "Membres du groupe $TEAM_GROUP :"
grep "^$TEAM_GROUP:" /etc/group
```

#### Exercice 2

Dans le cadre d'un projet, vous devez configurer un répertoire
`/var/data/shared` accessible en lecture et écriture uniquement
aux membres du groupe `dataengineers`. Les autres utilisateurs
ne doivent pas pouvoir lire ni écrire dans ce répertoire.

1. Créez le groupe `dataengineers`.
2. Ajoutez les utilisateurs `jdupont` et `mmartin` à ce groupe
   (créés dans l'exercice précédent).
3. Créez le répertoire `/var/data/shared` avec les bonnes
   permissions.
4. Activez le setgid sur ce répertoire.
5. Vérifiez que le répertoire est correctement configuré avec
   `ls -la`.
6. Testez en créant un fichier dans le répertoire avec l'un des
   utilisateurs et vérifiez son groupe propriétaire.

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Créer le groupe
sudo groupadd dataengineers

# 2. Ajouter les utilisateurs au groupe
sudo usermod -aG dataengineers jdupont
sudo usermod -aG dataengineers mmartin

# 3. Créer le répertoire
sudo mkdir -p /var/data/shared

# Propriétaire : root, groupe : dataengineers
sudo chown root:dataengineers /var/data/shared

# Permissions :
# user  : rwx (7) - root peut tout faire
# group : rwx (7) - dataengineers peuvent lire/écrire/entrer
# other :  -- (0) - personne d'autre n'a accès
sudo chmod 770 /var/data/shared

# 4. Activer le setgid (g+s)
sudo chmod g+s /var/data/shared

# 5. Vérification
ls -la /var/data/
# Attendu : drwxrws--- 2 root dataengineers 4096 ... shared

# 6. Test - se connecter en tant que jdupont
# (nécessite que jdupont se soit reconnecté après l'ajout au groupe)
su - jdupont -c "touch /var/data/shared/test.txt && ls -la /var/data/shared/"
# Attendu : test.txt appartient au groupe dataengineers (grace au setgid)
```

**Explication du mode 770** : les trois chiffres correspondent
aux droits de l'utilisateur propriétaire (7=rwx), du groupe (7=rwx)
et des autres (0=---). Les "autres" n'ont aucun droit, ce qui
empêche tout accès non autorisé.

**Explication du setgid** : sans `g+s`, un fichier créé par
`jdupont` aurait comme groupe `jdupont` (son groupe principal).
Avec `g+s`, il hérite du groupe du répertoire (`dataengineers`),
ce qui garantit que tous les membres de l'équipe peuvent accéder
aux fichiers créés par n'importe quel membre.

---

## Exercice final

Vous prenez en charge l'administration d'un serveur hébergeant
deux applications web distinctes : un blog (`blog-app`) et un
outil d'administration interne (`admin-app`). Chaque application
a son propre compte de service. Deux développeurs, `devA` et `devB`,
travaillent sur les deux applications. Un troisième développeur,
`devC`, ne travaille que sur le blog.

Voici les contraintes :

- Chaque application doit s'exécuter avec son propre compte de
  service (sans shell interactif)
- Les fichiers de `blog-app` sont dans `/var/www/blog` et ceux
  de `admin-app` dans `/var/www/admin`
- `devA` et `devB` peuvent déployer sur les deux applications
- `devC` peut déployer uniquement sur le blog
- Les membres de chaque équipe doivent pouvoir créer des fichiers
  qui restent accessibles à tous les membres de leur équipe
- Personne d'autre ne doit pouvoir lire les fichiers de
  `admin-app` (données sensibles)
- Les comptes de service doivent pouvoir écrire dans leurs
  répertoires respectifs

Concevez et implémentez la configuration complète (groupes,
utilisateurs, répertoires, permissions).

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# setup_webapp_env.sh - Configuration multi-application
set -euo pipefail

# ====================================================
# ÉTAPE 1 : Créer les groupes
# ====================================================

# Groupe pour les déployeurs du blog
sudo groupadd blog-deploy 2>/dev/null || true

# Groupe pour les déployeurs d'admin (sous-ensemble)
sudo groupadd admin-deploy 2>/dev/null || true

# ====================================================
# ÉTAPE 2 : Créer les comptes de service
# ====================================================

# Compte de service du blog
sudo useradd \
    --system \
    --no-create-home \
    --shell /usr/sbin/nologin \
    --comment "Service blog-app" \
    --gid blog-deploy \
    blog-svc 2>/dev/null || true

# Compte de service d'admin
sudo useradd \
    --system \
    --no-create-home \
    --shell /usr/sbin/nologin \
    --comment "Service admin-app" \
    --gid admin-deploy \
    admin-svc 2>/dev/null || true

# ====================================================
# ÉTAPE 3 : Créer les comptes développeurs
# ====================================================
for dev in devA devB devC; do
    sudo useradd \
        --create-home \
        --shell /bin/bash \
        --comment "Développeur $dev" \
        "$dev" 2>/dev/null || true
done

# ====================================================
# ÉTAPE 4 : Assigner les groupes
# ====================================================

# devA et devB : accès aux deux applications
sudo usermod -aG blog-deploy,admin-deploy devA
sudo usermod -aG blog-deploy,admin-deploy devB

# devC : accès au blog uniquement
sudo usermod -aG blog-deploy devC

# ====================================================
# ÉTAPE 5 : Créer et configurer les répertoires
# ====================================================

# Répertoire blog (lisible par tous car c'est un blog public)
sudo mkdir -p /var/www/blog
sudo chown blog-svc:blog-deploy /var/www/blog
sudo chmod 2775 /var/www/blog
# blog-svc peut écrire (propriétaire), blog-deploy peut déployer

# Répertoire admin (données sensibles = pas d'accès aux autres)
sudo mkdir -p /var/www/admin
sudo chown admin-svc:admin-deploy /var/www/admin
sudo chmod 2770 /var/www/admin
# Aucun droit pour les "autres"

# ====================================================
# ÉTAPE 6 : Vérification
# ====================================================
echo "=== Configuration des répertoires ==="
ls -la /var/www/

echo ""
echo "=== Groupes et membres ==="
grep -E "^(blog-deploy|admin-deploy):" /etc/group

echo ""
echo "=== Identités des développeurs ==="
for dev in devA devB devC; do
    echo -n "$dev : "
    id "$dev"
done
```

**Résumé des permissions** :

| Ressource | Propriétaire | Groupe | Mode | Accès "autres" |
|-----------|-------------|--------|------|----------------|
| `/var/www/blog` | `blog-svc` | `blog-deploy` | `2775` | lecture seule |
| `/var/www/admin` | `admin-svc` | `admin-deploy` | `2770` | aucun |

Le setgid (le `2` en tête) garantit que tous les fichiers créés
par les développeurs dans ces répertoires héritent du groupe,
permettant à chaque membre de l'équipe d'accéder aux fichiers
créés par ses collègues.

## Conclusion de la partie

Vous savez maintenant créer, modifier et supprimer des utilisateurs
et des groupes Linux. Ces compétences sont au coeur de l'administration
d'un serveur : créer des comptes de service pour vos applications,
organiser les développeurs en groupes pour partager des répertoires
de travail, et configurer finement qui peut accéder à quoi.

Le couple utilisateur/groupe, combiné aux permissions vues dans les
modules précédents, forme la base du modèle de sécurité Linux. Dans
la prochaine partie, vous découvrirez `sudo`, qui vous permettra
d'accorder des droits élevés de façon contrôlée et traçable.
