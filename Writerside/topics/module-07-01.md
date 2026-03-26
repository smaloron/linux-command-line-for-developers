# Comprendre et modifier les permissions

## Introduction

Avez-vous déjà reçu un message `Permission denied` au moment le moins
opportun — pendant un déploiement en production ou lors d'une démo ?
Ce message cryptique est en réalité votre système qui applique
scrupuleusement ses règles de sécurité. Une fois que vous comprenez le
modèle de permissions Unix, ce message devient votre allié : il vous dit
exactement ce qui se passe et comment y remédier.

Dans cette partie, vous allez apprendre à lire les permissions comme un
·badge d'accès multicouche, puis à les modifier selon vos besoins. Le
système peut sembler complexe au premier abord, mais il repose sur une
logique simple et cohérente que vous maîtriserez rapidement.

---

### Le modèle de permissions Unix

Qui peut ouvrir ce fichier ? Qui peut le modifier ? Qui peut l'exécuter ?
Linux répond à ces trois questions pour trois catégories d'utilisateurs,
ce qui donne neuf bits de permissions au total.

Le modèle repose sur deux dimensions indépendantes.

**Les trois catégories d'utilisateurs :**

- **user (u)** : le propriétaire du fichier — celui qui l'a créé, en
  général
- **group (g)** : le groupe associé au fichier — permet de partager
  l'accès entre plusieurs utilisateurs
- **others (o)** : tous les autres utilisateurs du système

**Les trois types de permissions :**

- **read (r)** : lire le contenu d'un fichier, lister les fichiers
  d'un répertoire
- **write (w)** : modifier un fichier, créer ou supprimer des fichiers
  dans un répertoire
- **execute (x)** : exécuter un fichier comme programme, entrer dans
  un répertoire avec `cd`

<note>
La permission d'exécution sur un répertoire est particulière : elle
signifie "pouvoir traverser ce répertoire". Sans `x` sur un répertoire,
vous ne pouvez pas faire de `cd` dedans ni accéder aux fichiers qu'il
contient, même si vous connaissez leur chemin exact. C'est différent de
`r` qui permet seulement de lister les fichiers présents.
</note>

#### Lire les permissions avec `ls -l`

La commande `ls -l` affiche les permissions sous forme d'une chaîne de
10 caractères. Décortiquons un exemple :

```
-rwxr-xr--  1 alice  devteam  1234  15 jan  14:30  deploy.sh
drwxr-x---  2 bob    devteam  4096  15 jan  14:00  config/
```

Le premier caractère indique le type :

- `-` : fichier ordinaire
- `d` : répertoire (directory)
- `l` : lien symbolique (symlink)
- `c` : fichier de périphérique caractère
- `b` : fichier de périphérique bloc

Les neuf caractères suivants forment trois groupes de trois :

```
r w x | r - x | r - -
u u u | g g g | o o o
```

Pour `deploy.sh` avec `-rwxr-xr--` :

- **user** : `rwx` → alice peut lire, écrire et exécuter
- **group** : `r-x` → les membres de devteam peuvent lire et exécuter,
  mais pas écrire
- **others** : `r--` → les autres peuvent seulement lire

Pour `config/` avec `drwxr-x---` :

- **user** : `rwx` → bob peut lister, créer/supprimer des fichiers,
  et entrer dans le répertoire
- **group** : `r-x` → devteam peut lister et entrer, mais pas modifier
- **others** : `---` → les autres n'ont aucun droit sur ce répertoire

Le diagramme suivant illustre la structure d'une chaîne de permissions :

```mermaid
graph TD
    A["-rwxr-xr--"]
    A --> B["Type: - (fichier)"]
    A --> C["user: rwx"]
    A --> D["group: r-x"]
    A --> E["others: r--"]
    C --> C1["r = lecture"]
    C --> C2["w = écriture"]
    C --> C3["x = exécution"]
    D --> D1["r = lecture"]
    D --> D2["- = pas d'écriture"]
    D --> D3["x = exécution"]
    E --> E1["r = lecture"]
    E --> E2["- = pas d'écriture"]
    E --> E3["- = pas d'exécution"]
```

#### La valeur numérique des permissions

Chaque permission a une valeur numérique : `r=4`, `w=2`, `x=1`. On
additionne les valeurs pour chaque groupe :

| Symboles | Calcul    | Valeur |
|----------|-----------|--------|
| `---`    | 0+0+0     | 0      |
| `--x`    | 0+0+1     | 1      |
| `-w-`    | 0+2+0     | 2      |
| `-wx`    | 0+2+1     | 3      |
| `r--`    | 4+0+0     | 4      |
| `r-x`    | 4+0+1     | 5      |
| `rw-`    | 4+2+0     | 6      |
| `rwx`    | 4+2+1     | 7      |

Ainsi `rwxr-xr--` = `7 5 4` = `754`.

#### Exemple pratique {id="exemple-pratique-1"}

Observez les permissions de différents fichiers sur votre système :

```bash
# Lister avec les permissions
ls -lah ~/.ssh/

# Résultat typique :
# drwx------ 2 alice alice 4,0K 15 jan 10:00 .
# drwxr-xr-x 8 alice alice 4,0K 15 jan 10:00 ..
# -rw------- 1 alice alice 2,6K 15 jan 10:00 id_ed25519
# -rw-r--r-- 1 alice alice  571 15 jan 10:00 id_ed25519.pub

# Le répertoire .ssh est 700 : seul alice peut y accéder
# La clé privée est 600 : seul alice peut la lire
# La clé publique est 644 : tout le monde peut la lire
```

#### Exercice 1

Vous explorez un répertoire de projet et obtenez la sortie suivante :

```
-rw-r--r--  1 alice  backend  4512  deploy.sh
-rwxrwxrwx  1 bob    frontend 1024  start.sh
drwxr-x---  3 alice  backend  4096  secrets/
-rw-------  1 alice  alice    256   .env
```

Répondez aux questions suivantes :

1. Alice peut-elle exécuter `deploy.sh` ?
2. Bob, membre du groupe `backend`, peut-il modifier `deploy.sh` ?
3. Un utilisateur `charles` (sans groupe particulier) peut-il lister le
   contenu de `secrets/` ?
4. Bob peut-il lire `.env` ?
5. Quel est un problème de sécurité évident avec `start.sh` ?

##### Correction exercice 1 {collapsible="true"}

**1. Alice peut-elle exécuter `deploy.sh` ?**

Non. Les permissions de `deploy.sh` sont `-rw-r--r--`. Pour alice
(propriétaire), c'est `rw-` : lecture et écriture, mais **pas
d'exécution**. Le bit `x` est absent.

**2. Bob (groupe `backend`) peut-il modifier `deploy.sh` ?**

Non. Bob est dans le groupe `backend`, qui a les permissions `r--` :
lecture seule. Le bit `w` est absent pour le groupe.

**3. Charles peut-il lister `secrets/` ?**

Non. Charles n'est ni propriétaire ni dans le groupe `backend`. Les
permissions pour "others" sont `---` : aucun droit. Charles ne peut
ni lister le contenu, ni entrer dans ce répertoire.

**4. Bob peut-il lire `.env` ?**

Non. Les permissions de `.env` sont `-rw-------`. Seul alice (le
propriétaire) peut lire et écrire ce fichier. Groupe et others
n'ont aucun droit.

**5. Problème de sécurité de `start.sh` ?**

`-rwxrwxrwx` (`777`) est dangereux : **n'importe qui** sur le
système peut lire, modifier et exécuter ce script. Un utilisateur
malveillant pourrait y injecter des commandes arbitraires qui
s'exécuteraient ensuite avec les droits de quiconque lance le
script.

---

### Modifier les permissions avec `chmod`

Comment attribuer les bons droits à vos fichiers ? La commande `chmod`
(change mode) est votre outil principal. Elle offre deux notations
différentes, chacune adaptée à des situations précises.

**La notation symbolique** est plus lisible et permet des modifications
relatives — ajouter ou retirer un droit sans toucher aux autres :

```
chmod [qui][opération][permission] fichier
```

Où :

- `qui` : `u` (user), `g` (group), `o` (others), `a` (all — tous)
- `opération` : `+` (ajouter), `-` (retirer), `=` (définir exactement)
- `permission` : `r`, `w`, `x`

**La notation octale** définit toutes les permissions en une seule
opération, sous forme de trois chiffres :

```
chmod NNN fichier
```

Chaque chiffre représente les permissions pour user, group, others.

#### Permissions courantes en développement

| Valeur | Symboles   | Usage typique                              |
|--------|------------|--------------------------------------------|
| `755`  | `rwxr-xr-x`| Répertoires, scripts exécutables publics   |
| `644`  | `rw-r--r--`| Fichiers de contenu, fichiers de config    |
| `600`  | `rw-------`| Fichiers sensibles : clés SSH, `.env`      |
| `700`  | `rwx------`| Répertoires privés : `~/.ssh`              |
| `664`  | `rw-rw-r--`| Fichiers partagés dans un groupe           |
| `775`  | `rwxrwxr-x`| Répertoires partagés dans un groupe        |

#### Exemple pratique {id="exemple-pratique-2"}

Voici les cas les plus fréquents que vous rencontrerez :

```bash
# Rendre un script exécutable (usage le plus courant)
chmod +x deploy.sh
# Équivalent : chmod u+x deploy.sh si on ne veut que pour soi

# Protéger une clé SSH (SSH refuse la connexion sinon !)
chmod 600 ~/.ssh/id_ed25519
chmod 700 ~/.ssh/

# Fichier de configuration standard
chmod 644 nginx.conf

# Répertoire de projet partagé en équipe
chmod 775 /var/www/projet/
# Ou avec chmod symbolique :
chmod ug+rwx,o+rx /var/www/projet/

# Retirer les droits d'écriture pour tout le monde sauf le propriétaire
chmod go-w fichier_important.conf

# Définir exactement les permissions (écrase les existantes)
chmod u=rwx,g=rx,o=r deploy.sh
# Équivalent en octal :
chmod 754 deploy.sh
```

Pour appliquer récursivement à tout un répertoire :

```bash
# Attention : applique les mêmes permissions à fichiers ET répertoires
chmod -R 755 /var/www/html/

# Mieux : différencier fichiers et répertoires avec find
find /var/www/html -type f -exec chmod 644 {} +
find /var/www/html -type d -exec chmod 755 {} +
```

<warning>
`chmod -R 777` est une erreur courante qui supprime toute sécurité.
Elle rend chaque fichier accessible et modifiable par tous. Ne l'utilisez
jamais en production — ni même en développement si vous pouvez l'éviter.
</warning>

Le diagramme suivant résume les deux notations de `chmod` :

```mermaid
graph LR
    A[chmod]
    A --> B[Notation symbolique]
    A --> C[Notation octale]

    B --> B1["chmod u+x script.sh"]
    B --> B2["chmod go-w config.yml"]
    B --> B3["chmod a=r public.txt"]

    C --> C1["chmod 755 script.sh"]
    C --> C2["chmod 644 config.yml"]
    C --> C3["chmod 600 secret.key"]

    B1 --> D["Modification relative<br/>ne touche pas les autres bits"]
    C1 --> E["Modification absolue<br/>redéfinit tous les bits"]
```

#### Exercice 2

Vous venez de cloner un dépôt Git et vous devez préparer les fichiers
pour un déploiement sur un serveur. Voici l'état actuel :

```
-rw-r--r--  deploy.sh
-rw-r--r--  healthcheck.sh
-rw-r--r--  .env.production
drwxr-xr-x  public/
-rw-r--r--  public/index.html
```

Écrivez les commandes `chmod` nécessaires pour :

1. Rendre `deploy.sh` et `healthcheck.sh` exécutables par le
   propriétaire et le groupe, mais pas les autres
2. Protéger `.env.production` : lisible uniquement par le propriétaire
3. Le répertoire `public/` et son contenu doivent être lisibles par
   tous, mais modifiables uniquement par le propriétaire

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Scripts exécutables par user et group, pas others
#    Notation symbolique (plus lisible pour une modification ciblée)
chmod ug+x deploy.sh healthcheck.sh
#    Vérification : -rwxr-xr-- (si group avait déjà r)
#    Ou en octal si on veut définir toutes les permissions :
chmod 750 deploy.sh healthcheck.sh
#    Résultat : -rwxr-x---

# 2. .env.production : propriétaire seul
chmod 600 .env.production
#    Résultat : -rw-------
#    Ou avec notation symbolique :
chmod go= .env.production  # retire tout pour group et others

# 3. public/ et son contenu : lecture pour tous, écriture owner seulement
#    Répertoire
chmod 755 public/
#    Fichiers à l'intérieur (644 = rw-r--r--)
find public/ -type f -exec chmod 644 {} +
```

**Récapitulatif des résultats :**

```
-rwxr-x---  deploy.sh          (750)
-rwxr-x---  healthcheck.sh     (750)
-rw-------  .env.production     (600)
drwxr-xr-x  public/            (755)
-rw-r--r--  public/index.html  (644)
```

La commande `find ... -exec chmod {} +` est préférable à
`chmod -R` car elle permet d'appliquer des permissions différentes
aux répertoires et aux fichiers.

---

## Exercice final

Vous êtes développeur dans une startup qui déploie une application web
Node.js. Le responsable technique vous confie la mise en place des
permissions sur le serveur de production. Voici la structure du projet :

```
/var/www/monapp/
├── deploy.sh          (script de déploiement)
├── start.sh           (script de démarrage du serveur Node)
├── .env               (variables d'environnement avec secrets)
├── package.json
├── src/
│   └── app.js
├── public/
│   ├── index.html
│   └── assets/
│       └── style.css
└── logs/
    └── app.log
```

L'application tourne sous l'utilisateur système `nodeapp` appartenant au
groupe `webapp`. Les développeurs de l'équipe appartiennent au groupe
`webapp`. L'utilisateur Nginx (`www-data`) doit pouvoir servir les
fichiers statiques de `public/`.

Rédigez toutes les commandes nécessaires pour configurer correctement les
permissions selon ces contraintes :

- Les scripts `.sh` sont exécutables uniquement par `nodeapp` et le
  groupe `webapp`
- Le fichier `.env` est lisible uniquement par `nodeapp`
- Les fichiers sources (`src/`, `package.json`) sont lisibles par
  `webapp`, mais pas modifiables depuis le serveur
- Le répertoire `public/` est lisible par `www-data` (others)
- Le répertoire `logs/` est accessible en lecture/écriture par `nodeapp`
  et en lecture seule par `webapp`

### Correction exercice final {collapsible="true"}

```bash
# Propriété globale : nodeapp:webapp sur tout le projet
chown -R nodeapp:webapp /var/www/monapp/

# Scripts de déploiement et démarrage : exécutables par user+group
chmod 750 /var/www/monapp/deploy.sh
chmod 750 /var/www/monapp/start.sh
# Résultat : -rwxr-x--- nodeapp:webapp

# Fichier .env : lisible uniquement par le propriétaire
chmod 600 /var/www/monapp/.env
# Résultat : -rw------- nodeapp:webapp

# Sources et package.json : lisibles par le groupe, pas modifiables
chmod 640 /var/www/monapp/package.json
find /var/www/monapp/src -type f -exec chmod 640 {} +
find /var/www/monapp/src -type d -exec chmod 750 {} +
# Résultat fichiers : -rw-r----- nodeapp:webapp
# Résultat répertoires : drwxr-x--- nodeapp:webapp

# public/ : lisible par others (pour www-data)
chmod 755 /var/www/monapp/public/
find /var/www/monapp/public -type f -exec chmod 644 {} +
find /var/www/monapp/public -type d -exec chmod 755 {} +
# Résultat répertoire : drwxr-xr-x nodeapp:webapp
# Résultat fichiers : -rw-r--r-- nodeapp:webapp

# logs/ : rw pour nodeapp, r pour webapp, rien pour others
chmod 750 /var/www/monapp/logs/
chmod 640 /var/www/monapp/logs/app.log
# Résultat répertoire : drwxr-x--- nodeapp:webapp
# Résultat fichier : -rw-r----- nodeapp:webapp
```

**Vérification de la configuration :**

```bash
# Inspecter tout d'un coup
ls -laR /var/www/monapp/

# Vérifier les permissions effectives pour www-data
# (www-data n'est pas dans le groupe webapp, donc utilise "others")
# Sur public/index.html avec 644 : www-data peut lire -> OK
# Sur .env avec 600 : www-data ne peut pas lire -> OK (sécurité)
```

```mermaid
graph TD
    A["nodeapp (propriétaire)"]
    B["webapp (groupe)"]
    C["www-data (others)"]

    A --> D["deploy.sh / start.sh<br/>rwx (7)"]
    A --> E[".env<br/>rw (6)"]
    A --> F["src/, package.json<br/>rw (6)"]
    A --> G["public/<br/>rwx (7)"]
    A --> H["logs/<br/>rwx (7)"]

    B --> D2["deploy.sh / start.sh<br/>r-x (5)"]
    B --> E2[".env<br/>--- (0)"]
    B --> F2["src/, package.json<br/>r-- (4)"]
    B --> G2["public/<br/>r-x (5)"]
    B --> H2["logs/<br/>r-x (5)"]

    C --> G3["public/<br/>r-x (5)"]
    C --> E3["autres fichiers<br/>--- (0)"]
```

## Conclusion de la partie

Dans cette partie, vous avez posé les fondations du système de permissions
Unix. Vous savez maintenant décrypter la chaîne de dix caractères que
`ls -l` affiche pour chaque fichier, et vous comprenez la logique des
trois catégories (user, group, others) et des trois droits (read, write,
execute).

Vous maîtrisez `chmod` dans ses deux notations : la notation symbolique
pour des modifications ciblées et progressives, et la notation octale pour
définir une configuration précise en une seule opération. Vous avez
intégré les valeurs de référence (`755`, `644`, `600`) qui couvrent la
grande majorité des situations professionnelles.

La prochaine partie aborde la propriété des fichiers et les permissions
spéciales, qui complètent ce tableau pour vous donner un contrôle total
sur votre environnement Linux.
