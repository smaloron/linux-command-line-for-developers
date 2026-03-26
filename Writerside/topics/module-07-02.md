# Propriété des fichiers et permissions spéciales

## Introduction

Vous savez maintenant lire et modifier les permissions. Mais qui décide
qui est "le propriétaire" et quel "groupe" est associé à un fichier ?
C'est là qu'intervient la notion de propriété. Et que faire quand les
permissions classiques ne suffisent pas — par exemple, permettre à
n'importe quel utilisateur d'exécuter un programme avec les droits de
son propriétaire ? Linux dispose de mécanismes plus fins : les permissions
spéciales.

Dans cette partie, vous allez maîtriser `chown` pour ajuster la propriété
des fichiers, comprendre les cas concrets où cela s'avère indispensable
(notamment avec Docker), puis découvrir les bits spéciaux — `setuid`,
`setgid`, `sticky bit` — et l'`umask` qui contrôle les permissions par
défaut des nouveaux fichiers.

---

### Propriété des fichiers avec `chown` et `chgrp`

Avez-vous déjà installé une application avec `sudo` et constaté que tous
les fichiers générés appartiennent à `root` ? Ou déployé une application
dans Docker et obtenu des erreurs de permissions sur vos volumes montés ?
Dans les deux cas, le problème vient de la propriété des fichiers.

Chaque fichier Linux appartient à exactement un utilisateur et un groupe.
Ces informations sont stockées dans l'inode du fichier. Lorsqu'un processus
tente d'accéder à un fichier, le noyau compare l'identité du processus
(son UID et ses GID) avec la propriété du fichier pour déterminer quelles
permissions s'appliquent.

La commande `chown` (change owner) permet de modifier propriétaire et
groupe simultanément. `chgrp` modifie uniquement le groupe.

```bash
# Changer le propriétaire
chown alice fichier.txt

# Changer propriétaire ET groupe (syntaxe : user:group)
chown alice:devteam fichier.txt

# Changer uniquement le groupe
chown :devteam fichier.txt
# Équivalent :
chgrp devteam fichier.txt

# Appliquer récursivement à tout un répertoire
chown -R alice:devteam /var/www/projet/

# Vérification
ls -l fichier.txt
# -rw-r--r-- 1 alice devteam 1234 jan 15 fichier.txt
```

<note>
Seul `root` peut changer le propriétaire d'un fichier. Un utilisateur
ordinaire peut changer le groupe d'un fichier qu'il possède, mais
uniquement vers un groupe dont il est lui-même membre. `sudo chown` est
donc souvent nécessaire.
</note>

#### Cas Docker : le problème des permissions sur les volumes

Un problème classique en développement avec Docker concerne les volumes
montés. Quand vous montez un répertoire de l'hôte dans un conteneur, les
fichiers gardent leurs UID/GID d'origine. Or, l'utilisateur dans le
conteneur a souvent un UID différent.

```mermaid
sequenceDiagram
    participant H as Hôte (alice, UID=1000)
    participant D as Conteneur (node, UID=1001)
    participant V as Volume /app/data

    H->>V: Crée des fichiers (UID=1000)
    D->>V: Tente de lire/écrire
    V-->>D: Permission denied !
    Note over D,V: UID 1001 n'a pas accès<br/>aux fichiers de UID 1000

    H->>V: chown -R 1001:1001 ./data
    D->>V: Tente de lire/écrire
    V-->>D: Succès
```

Voici comment résoudre ce type de problème :

```bash
# Identifier l'UID utilisé dans le conteneur
docker run --rm mon-image id
# uid=1001(node) gid=1001(node)

# Côté hôte, ajuster la propriété du répertoire partagé
sudo chown -R 1001:1001 ./data/

# Alternative : utiliser l'option --user dans docker run
docker run --user $(id -u):$(id -g) mon-image

# Dans un Dockerfile, créer un utilisateur avec un UID connu
# RUN useradd --uid 1000 --gid 1000 appuser
# USER appuser
```

#### Exemple pratique {id="exemple-pratique-3"}

Scénario réel : vous déployez une application sur un serveur et les
fichiers ont été copiés par root. L'application tourne sous l'utilisateur
`deploy` dans le groupe `appteam`.

```bash
# Situation initiale : tout appartient à root
ls -la /opt/myapp/
# drwxr-xr-x root root ...

# Corriger la propriété
sudo chown -R deploy:appteam /opt/myapp/

# Vérifier les permissions
ls -la /opt/myapp/
# drwxr-xr-x deploy appteam ...

# S'assurer que les scripts sont exécutables
chmod +x /opt/myapp/start.sh /opt/myapp/deploy.sh

# Vérifier que l'utilisateur deploy peut bien lancer l'application
sudo -u deploy /opt/myapp/start.sh
```

#### Exercice 3

Un développeur a installé une application Node.js avec `sudo npm install`
par inadvertance. Résultat, le répertoire `node_modules/` appartient à
`root:root`. L'application tourne sous l'utilisateur `webuser` dans le
groupe `www`.

```
drwxr-xr-x  root    root    node_modules/
-rw-r--r--  root    root    package.json
-rw-r--r--  root    root    package-lock.json
drwxr-xr-x  webuser www     src/
```

Écrivez les commandes pour corriger cette situation. `webuser` doit
posséder tous les fichiers du projet, associés au groupe `www`.

##### Correction exercice 3 {collapsible="true"}

```bash
# Supposons que le projet est dans /var/www/app/
# Corriger récursivement propriétaire et groupe
sudo chown -R webuser:www /var/www/app/

# Vérifier le résultat
ls -la /var/www/app/
# drwxr-xr-x webuser www node_modules/
# -rw-r--r-- webuser www package.json
# -rw-r--r-- webuser www package-lock.json
# drwxr-xr-x webuser www src/
```

Si seuls certains fichiers posent problème, on peut cibler :

```bash
# Changer uniquement les fichiers appartenant à root
sudo find /var/www/app -user root \
    -exec chown webuser:www {} +
```

**Prévenir le problème à l'avenir :**

```bash
# Ne jamais utiliser sudo pour npm install
# Si nécessaire, utiliser nvm pour une installation par utilisateur
# Ou configurer npm pour un préfixe local
npm config set prefix '~/.local'
```

---

### Permissions spéciales : setuid, setgid et sticky bit

Les neuf bits de permissions classiques couvrent la grande majorité des
besoins. Mais Linux dispose de trois bits supplémentaires pour des cas
d'usage spécifiques. Vous les rencontrerez sur certains fichiers système,
et il est important de les comprendre — même si vous les utiliserez
rarement dans votre développement quotidien.

#### Le bit setuid (SUID)

Quand un programme avec le bit `setuid` s'exécute, il tourne avec les
droits de son **propriétaire**, pas de l'utilisateur qui le lance.

Exemple canonique : la commande `passwd` qui permet à un utilisateur
ordinaire de changer son propre mot de passe, alors que les mots de
passe sont stockés dans `/etc/shadow` (lisible uniquement par root) :

```bash
ls -l /usr/bin/passwd
# -rwsr-xr-x 1 root root 68208 ... /usr/bin/passwd
#    ^
#    Le 's' remplace le 'x' de l'owner : c'est setuid
```

Le `s` à la place du `x` pour l'owner indique que le bit setuid est
actif. Quand vous exécutez `passwd`, le processus s'exécute avec les
droits de `root` (le propriétaire du fichier), ce qui lui permet
d'accéder à `/etc/shadow`.

```bash
# Appliquer setuid en notation symbolique
chmod u+s mon_programme

# Appliquer setuid en notation octale (préfixe 4)
chmod 4755 mon_programme
# Résultat : -rwsr-xr-x
```

<warning>
Le bit setuid est un vecteur d'escalade de privilèges si mal utilisé.
Ne l'appliquez jamais à des scripts shell — seuls les binaires compilés
devraient l'utiliser, et uniquement quand c'est absolument nécessaire.
</warning>

#### Le bit setgid (SGID)

Le bit `setgid` a deux comportements selon qu'il est appliqué à un
fichier ou à un répertoire.

**Sur un fichier :** le programme s'exécute avec les droits du groupe
propriétaire (analogue au setuid, mais pour le groupe).

**Sur un répertoire :** tous les fichiers créés à l'intérieur héritent
automatiquement du groupe du répertoire, pas du groupe primaire du
créateur. C'est très utile pour les répertoires partagés en équipe.

```bash
# Créer un répertoire de travail partagé
mkdir /srv/projet-equipe
chown alice:devteam /srv/projet-equipe
chmod 775 /srv/projet-equipe

# Activer setgid pour que les nouveaux fichiers héritent du groupe
chmod g+s /srv/projet-equipe
# Résultat : drwxrwsr-x alice devteam
#                   ^
#                   Le 's' sur le bit x du groupe

# Maintenant, quand bob (membre de devteam) crée un fichier :
# -rw-r--r-- bob devteam nouveau_fichier.txt  (pas bob:bob !)
```

Pour l'appliquer en notation octale, on préfixe par `2` :

```bash
chmod 2775 /srv/projet-equipe
```

#### Le sticky bit

Le sticky bit s'applique aux répertoires. Quand il est actif, seul le
**propriétaire du fichier** (ou root) peut supprimer ou renommer ses
fichiers dans ce répertoire, même si d'autres utilisateurs ont les droits
d'écriture sur le répertoire.

L'exemple type est `/tmp` :

```bash
ls -ld /tmp
# drwxrwxrwt 1 root root 4096 ...
#           ^
#           Le 't' indique le sticky bit actif

# Tout le monde peut créer des fichiers dans /tmp
# Mais alice ne peut pas supprimer les fichiers de bob dans /tmp
```

```bash
# Appliquer le sticky bit
chmod +t /répertoire/partagé/
# Ou en octal (préfixe 1) :
chmod 1777 /tmp
```

Le tableau récapitulatif des permissions spéciales :

| Bit      | Octal | Symbole | Sur fichier         | Sur répertoire              |
|----------|-------|---------|---------------------|-----------------------------|
| setuid   | 4xxx  | s (u)   | Exécute en uid owner| Ignoré                      |
| setgid   | 2xxx  | s (g)   | Exécute en gid group| Nouveaux fichiers héritent  |
| sticky   | 1xxx  | t (o)   | Ignoré (moderne)    | Seul owner peut supprimer   |

#### Exemple pratique {id="exemple-pratique-4"}

Mettre en place un répertoire de dépôt partagé pour une équipe de
développement :

```bash
# Créer le répertoire
sudo mkdir /srv/shared-code

# Propriété : root:devteam
sudo chown root:devteam /srv/shared-code

# Permissions :
# - rwx pour user (root)
# - rwx pour group (devteam)
# - --- pour others
# + setgid pour héritage du groupe
# + sticky bit pour protection des fichiers individuels
sudo chmod 3770 /srv/shared-code
# 3 = setgid (2) + sticky (1)
# 7 = rwx pour user
# 7 = rwx pour group
# 0 = --- pour others

ls -ld /srv/shared-code
# drwxrws--T root devteam /srv/shared-code
#       ^ ^
#       | sticky bit (T majuscule = sticky sans x pour others)
#       setgid actif
```

#### Exercice 4

Vous gérez un répertoire `/var/uploads` où plusieurs services web déposent
des fichiers. L'utilisateur `www-data` (groupe `www-data`) gère Nginx.
L'utilisateur `appservice` (groupe `appservice`) traite les fichiers
déposés.

Vous voulez que :
1. `www-data` et `appservice` puissent créer des fichiers dans le
   répertoire
2. Chaque fichier créé appartienne automatiquement au groupe `uploads`
   (groupe commun aux deux services)
3. Un service ne puisse pas supprimer les fichiers créés par l'autre

Configurez le répertoire `/var/uploads`.

##### Correction exercice 4 {collapsible="true"}

```bash
# Créer le groupe commun
sudo groupadd uploads

# Ajouter les deux services au groupe
sudo usermod -aG uploads www-data
sudo usermod -aG uploads appservice

# Créer et configurer le répertoire
sudo mkdir -p /var/uploads
sudo chown root:uploads /var/uploads

# Permissions :
# - setgid (2) : les fichiers héritent du groupe "uploads"
# - sticky (1) : un service ne peut pas supprimer les fichiers de l'autre
# - 770 : rwx pour user et group, rien pour others
sudo chmod 3770 /var/uploads

# Vérification
ls -ld /var/uploads
# drwxrws--T root uploads /var/uploads
```

**Comportement résultant :**

```bash
# www-data crée un fichier
# -rw-r--r-- www-data uploads rapport.pdf  (groupe = uploads, pas www-data)

# appservice tente de supprimer le fichier de www-data
# rm: cannot remove 'rapport.pdf': Operation not permitted
# (sticky bit protège le fichier)

# appservice peut lire et créer ses propres fichiers
# -rw-r--r-- appservice uploads traitement.json
```

---

### L'umask : permissions par défaut

Quand vous créez un nouveau fichier avec `touch` ou en ouvrant un fichier
en écriture, quelles permissions lui sont attribuées par défaut ? C'est
l'`umask` (user file creation mask) qui le détermine.

L'umask est un masque de permissions qui s'applique en soustraction :
il définit quels bits doivent être **supprimés** des permissions maximales
lors de la création d'un fichier.

Les permissions maximales sont :

- `666` (`rw-rw-rw-`) pour un fichier — jamais exécutable par défaut
- `777` (`rwxrwxrwx`) pour un répertoire

L'umask s'applique en soustrayant (bit à bit) :

```
permissions = permissions_max XOR (permissions_max AND umask)
```

En pratique, on fait simplement la soustraction :

```
permissions_effectives = permissions_max - umask
```

```bash
# Afficher l'umask courant
umask
# 0022

# Afficher en symboles
umask -S
# u=rwx,g=rx,o=rx
```

Avec un umask de `022` :

- Fichier : `666 - 022 = 644` (`-rw-r--r--`)
- Répertoire : `777 - 022 = 755` (`drwxr-xr-x`)

C'est l'umask standard sur la plupart des systèmes : les fichiers sont
lisibles par tous, mais modifiables uniquement par le propriétaire.

Pour un environnement plus restrictif (serveurs de production) :

```bash
# Umask 027 : les "others" n'ont aucun droit
umask 027
# Fichier : 666 - 027 = 640 (rw-r-----)
# Répertoire : 777 - 027 = 750 (rwxr-x---)
```

Pour persister l'umask, ajoutez-le dans `~/.bashrc` ou `/etc/profile` :

```bash
# Dans ~/.bashrc
umask 027
```

#### Exemple pratique {id="exemple-pratique-5"}

```bash
# Vérifier l'umask courant
umask
# 0022

# Créer des fichiers et observer les permissions
touch test_fichier.txt
mkdir test_repertoire
ls -ld test_fichier.txt test_repertoire/
# -rw-r--r-- alice alice  0 jan 15 test_fichier.txt
# drwxr-xr-x alice alice  4096 jan 15 test_repertoire/

# Changer temporairement l'umask
umask 077
touch test_prive.txt
mkdir test_prive_dir
ls -ld test_prive.txt test_prive_dir/
# -rw------- alice alice  0 jan 15 test_prive.txt
# drwx------ alice alice  4096 jan 15 test_prive_dir/

# L'umask ne s'applique qu'au shell courant
# Pour le remettre à la valeur standard :
umask 022
```

---

## Exercice final

Vous êtes en charge de la configuration d'un serveur partagé pour une
petite agence web. Le serveur héberge les projets de plusieurs clients,
chacun ayant son propre répertoire. L'équipe est composée de développeurs
front-end (groupe `frontend`), de développeurs back-end (groupe
`backend`), et d'un chef de projet (groupe `management`). Nginx tourne
sous `www-data`.

Voici la structure à mettre en place :

```
/srv/
├── clients/
│   ├── client-alpha/
│   │   ├── public/    (servi par Nginx)
│   │   └── api/       (code back-end)
│   └── client-beta/
│       ├── public/
│       └── api/
├── shared/            (ressources partagées entre projets)
└── deploys/           (scripts de déploiement)
    ├── deploy-alpha.sh
    └── deploy-beta.sh
```

Contraintes :

- `public/` : lisible par `www-data`, modifiable par `frontend` et
  `backend`
- `api/` : accessible uniquement par `backend` et `management`
- `shared/` : les fichiers créés héritent du groupe `backend`, les
  membres de `frontend` peuvent lire mais pas écrire
- `deploys/` : les scripts sont exécutables uniquement par `backend` et
  `management`

Rédigez toutes les commandes de configuration nécessaires.

### Correction exercice final {collapsible="true"}

```bash
# --- Création des groupes et structure de base ---

# Créer un groupe commun pour front et back sur les dossiers publics
sudo groupadd webteam

# Ajouter les membres (www-data peut lire public via "others")
sudo usermod -aG webteam <utilisateurs-frontend>
sudo usermod -aG webteam <utilisateurs-backend>

# --- Répertoire public/ (client-alpha et client-beta) ---

sudo chown -R root:webteam /srv/clients/client-alpha/public/
sudo chown -R root:webteam /srv/clients/client-beta/public/

# rwxrwsr-x : setgid pour héritage groupe, rx pour others (www-data)
sudo chmod 2775 /srv/clients/client-alpha/public/
sudo chmod 2775 /srv/clients/client-beta/public/

# Fichiers à l'intérieur
sudo find /srv/clients/client-alpha/public -type f \
    -exec chmod 664 {} +
sudo find /srv/clients/client-beta/public -type f \
    -exec chmod 664 {} +

# --- Répertoire api/ ---

sudo chown -R root:backend /srv/clients/client-alpha/api/
sudo chown -R root:backend /srv/clients/client-beta/api/

# rwxrws--- : setgid + accessible uniquement par backend
sudo chmod 2770 /srv/clients/client-alpha/api/
sudo chmod 2770 /srv/clients/client-beta/api/

# Pour management : ajouter au groupe backend,
# ou créer un groupe "devs" commun backend+management
sudo usermod -aG backend <utilisateurs-management>

# --- Répertoire shared/ ---

sudo chown -R root:backend /srv/shared/
# setgid : héritage groupe backend
# 754 : rwx pour root, r-x pour backend, r-- pour others (frontend)
sudo chmod 2754 /srv/shared/
# Fichiers existants
sudo find /srv/shared -type f -exec chmod 644 {} +

# --- Scripts de déploiement ---

sudo chown root:backend /srv/deploys/
sudo chmod 750 /srv/deploys/

sudo chown root:backend /srv/deploys/deploy-alpha.sh
sudo chown root:backend /srv/deploys/deploy-beta.sh
sudo chmod 750 /srv/deploys/deploy-alpha.sh
sudo chmod 750 /srv/deploys/deploy-beta.sh
```

```mermaid
graph TD
    A["www-data"]
    B["frontend (groupe)"]
    C["backend (groupe)"]
    D["management (groupe)"]

    A --> P1["public/ : r-x (others)"]
    B --> P2["public/ : rwx (webteam)"]
    C --> P3["public/ : rwx (webteam)"]
    C --> A1["api/ : rwx (backend)"]
    D --> A2["api/ : rwx (backend via usermod)"]
    B --> S1["shared/ : r-- (others)"]
    C --> S2["shared/ : r-x (backend/group)"]
    C --> DPL["deploys/ : r-x (backend)"]
    D --> DPL2["deploys/ : r-x (backend via usermod)"]
```

## Conclusion de la partie

Vous maîtrisez maintenant la dimension propriété du système de fichiers
Linux : `chown` et `chgrp` pour attribuer fichiers et répertoires aux
bons utilisateurs et groupes, avec une attention particulière aux pièges
liés à Docker et aux déploiements.

Vous comprenez les permissions spéciales — `setuid` pour l'exécution avec
les droits du propriétaire, `setgid` pour l'héritage de groupe dans les
répertoires partagés, `sticky bit` pour protéger les fichiers dans les
espaces d'écriture communs — et l'`umask` pour contrôler les permissions
par défaut des nouveaux fichiers.

Ces notions, combinées aux permissions classiques vues dans la partie
précédente, vous donnent tous les outils pour sécuriser n'importe quel
environnement Linux. Le TP final vous permettra de les mettre en pratique
dans un scénario de déploiement réaliste.
