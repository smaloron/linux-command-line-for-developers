# Partie 2 — Liens symboliques et recherche de fichiers

## Introduction

Vous gérez plusieurs projets qui partagent le même fichier de
configuration. Une modification dans ce fichier doit se répercuter
partout instantanément. Vous pourriez copier le fichier dans chaque
projet, mais alors chaque modification exige de mettre à jour toutes
les copies manuellement — une source d'erreurs garantie. C'est là
qu'interviennent les liens : une façon de faire référencer plusieurs
chemins vers un seul et même contenu.

Autre situation : un serveur de production accumule des gigaoctets de
logs depuis des mois. Votre script de déploiement génère des fichiers
temporaires dont vous avez perdu la trace. Un collègue vous demande
de trouver tous les fichiers de configuration modifiés depuis la dernière
mise à jour. Comment retrouver précisément ces fichiers dans une
arborescence de milliers d'entrées ?

La réponse à ces deux problèmes occupe cette partie : les liens d'un côté,
la commande `find` de l'autre. Deux outils indispensables dans la
boîte à outils de tout développeur sous Linux.

### Les liens : symboliques et physiques

Imaginez un même livre disponible dans plusieurs rayons d'une
bibliothèque. En réalité, il n'y a qu'un seul exemplaire physique, mais
plusieurs fiches de catalogue pointent vers lui. Si vous modifiez le
livre, la modification est visible depuis toutes les fiches. C'est
l'idée des liens sous Linux.

#### Le système de fichiers et les inodes

Pour comprendre les liens, il faut comprendre brièvement comment Linux
stocke les fichiers. Chaque fichier a un inode : une structure de données
qui contient les métadonnées du fichier (taille, permissions, dates,
localisation des blocs de données sur le disque). Le nom du fichier,
lui, est stocké dans le répertoire, et il pointe vers un inode.

```
Répertoire          Inodes              Données
-----------         ------              -------
rapport.txt  -----> inode 1234  ------> [contenu du fichier]
```

Cette architecture permet d'avoir plusieurs noms qui pointent vers le
même inode — c'est un lien physique (hard link). Ou d'avoir un fichier
spécial dont le contenu est un chemin vers un autre fichier — c'est un
lien symbolique (symlink).

#### Les liens symboliques (symlinks)

Un lien symbolique est un fichier dont le contenu est le chemin vers
un autre fichier ou répertoire. C'est un raccourci, comme les raccourcis
sur un bureau Windows, mais intégré au système de fichiers.

```bash
# Créer un lien symbolique
# ln -s <cible> <nom-du-lien>
ln -s /chemin/vers/cible nom-du-lien

# Exemple concret : relier une version spécifique
ln -s /opt/node-v20.0.0/bin/node /usr/local/bin/node

# Lien vers un répertoire
ln -s /var/www/html/projet-actuel /var/www/courant

# Vérifier les liens avec ls -l
ls -l nom-du-lien
# lrwxrwxrwx 1 user group 25 jan  1 10:00 nom-du-lien -> /chemin/vers/cible
```

La lettre `l` au début des permissions indique un lien symbolique. La
flèche `->` montre la cible.

```mermaid
graph LR
    A["lien-symb.txt<br/>(inode 5678)"] -->|"contenu = chemin"| B["/home/user/original.txt<br/>(inode 1234)"]
    B --> C["[données du fichier]"]
    style A fill:#ffe0b2
    style B fill:#c8e6c9
    style C fill:#e3f2fd
```

##### Comportement et cas d'usage des symlinks

Les liens symboliques se comportent de façon transparente : quand vous
lisez ou écrivez via un symlink, vous accédez en réalité au fichier
cible. Si la cible est supprimée ou déplacée, le lien devient "cassé"
(dangling symlink).

```bash
# Cas d'usage 1 : gestion de versions
# Plusieurs versions d'un outil installées, on pointe vers la courante
ln -s /opt/jdk-21/ /opt/java-current

# Cas d'usage 2 : fichier de config partagé
# Un seul fichier source, accessible depuis plusieurs projets
ln -s ~/dotfiles/.bashrc ~/.bashrc
ln -s ~/dotfiles/.vimrc ~/.vimrc

# Cas d'usage 3 : répertoire web courant
ln -s /var/www/html/releases/v2.3.1 /var/www/html/current

# Cas d'usage 4 : compatibilité d'anciens chemins
# Un outil cherche le fichier à l'ancien emplacement
ln -s /nouveau/chemin/outil.conf /ancien/chemin/outil.conf
```

<warning>
Les chemins relatifs dans les symlinks sont relatifs à l'emplacement
du lien, pas à votre répertoire courant au moment de la création.
En cas de doute, utilisez des chemins absolus.

```bash
# RISQUE : le chemin relatif peut ne pas fonctionner
cd /usr/local/bin
ln -s ../../opt/mon-outil/bin/outil outil   # relatif à /usr/local/bin

# PLUS SUR : chemin absolu
ln -s /opt/mon-outil/bin/outil /usr/local/bin/outil
```
</warning>

#### Les liens physiques (hard links)

Un lien physique crée un deuxième nom qui pointe vers le même inode.
Il n'y a pas de notion de "original" et de "copie" : les deux noms sont
absolument équivalents. Le fichier n'est supprimé du disque que quand
le compteur de liens tombe à zéro (quand tous les noms sont supprimés).

```bash
# Créer un lien physique (sans -s)
ln original.txt lien-physique.txt

# Vérifier avec ls -l : le nombre après les permissions est le compteur de liens
ls -l original.txt lien-physique.txt
# -rw-r--r-- 2 user group 1234 jan  1 10:00 original.txt
# -rw-r--r-- 2 user group 1234 jan  1 10:00 lien-physique.txt
# Le "2" indique que deux noms pointent vers le même inode

# Vérifier avec stat que c'est le même inode
stat original.txt lien-physique.txt
```

```mermaid
graph LR
    A["original.txt"] --> C["inode 1234<br/>compteur: 2"]
    B["lien-physique.txt"] --> C
    C --> D["[données du fichier]"]
    style A fill:#c8e6c9
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#e3f2fd
```

Les liens physiques ont des limitations importantes : ils ne peuvent
pas pointer vers des répertoires (pour éviter des boucles dans le
système de fichiers), et ils ne peuvent pas traverser des systèmes de
fichiers différents (partitions différentes).

#### Comparaison symlinks vs hard links

| Caractéristique | Lien symbolique | Lien physique |
|---|---|---|
| Peut pointer vers un répertoire | Oui | Non |
| Peut traverser des partitions | Oui | Non |
| Survit à la suppression de la cible | Non (lien cassé) | Oui |
| Visible comme lien dans `ls -l` | Oui (`l` + `->`) | Non |
| Usage courant | Très courant | Rare |

En pratique, utilisez presque toujours des liens symboliques. Les liens
physiques sont utiles dans des cas spécifiques comme les sauvegardes
incrémentales (technique utilisée par `rsync` et Time Machine).

#### Exemple pratique {id="exemple-pratique-liens"}

Mise en place d'un système de gestion de configurations pour plusieurs
environnements :

```bash
# Structure : un seul répertoire de configs, des liens par environnement
mkdir -p configs/{base,dev,prod} app

# Créer la config de base
cat > configs/base/database.conf << 'EOF'
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp
EOF

# Créer les surcharges par environnement
cat > configs/dev/database.conf << 'EOF'
DB_HOST=localhost
DB_USER=dev_user
DB_PASS=dev_password
EOF

# L'application attend sa config dans app/config/
mkdir -p app/config

# Lier la config dev pour l'environnement de développement
ln -s "$(pwd)/configs/dev" app/config/env

# Vérifier
ls -la app/config/
# lrwxrwxrwx 1 user group XX jan  1 10:00 env -> /home/user/configs/dev

# Pour passer en production : remplacer le lien
rm app/config/env
ln -s "$(pwd)/configs/prod" app/config/env
```

#### Exercice 1

Vous installez deux versions de Python sur votre système :
`python3.11` et `python3.12`, toutes deux disponibles dans
`/usr/bin/`. Créez un lien symbolique `python3` dans `/tmp/bin/`
(pour simuler `/usr/local/bin/`) qui pointe vers `python3.11`.
Vérifiez le lien avec `ls -la`, puis mettez-le à jour pour pointer
vers `python3.12`.

##### Correction exercice 1 {collapsible="true"}

```bash
# Créer le répertoire de simulation
mkdir -p /tmp/bin

# Simuler les exécutables
touch /tmp/bin/python3.11 /tmp/bin/python3.12
chmod +x /tmp/bin/python3.11 /tmp/bin/python3.12

# Créer le lien symbolique vers python3.11
ln -s /tmp/bin/python3.11 /tmp/bin/python3

# Vérifier
ls -la /tmp/bin/
# lrwxrwxrwx ... python3 -> /tmp/bin/python3.11

# Mettre à jour le lien vers python3.12
# Option 1 : supprimer et recréer
rm /tmp/bin/python3
ln -s /tmp/bin/python3.12 /tmp/bin/python3

# Option 2 : ln -sf (force, remplace le lien existant)
ln -sf /tmp/bin/python3.12 /tmp/bin/python3

# Vérifier la mise à jour
ls -la /tmp/bin/python3
# lrwxrwxrwx ... python3 -> /tmp/bin/python3.12
```

L'option `-f` de `ln` (force) supprime automatiquement le lien existant
avant d'en créer un nouveau. C'est la méthode à privilégier dans les
scripts pour éviter l'erreur "File exists".

---

### Rechercher des fichiers avec `find`

Vous travaillez sur un serveur qui tourne depuis deux ans. Il contient
des dizaines de milliers de fichiers. Comment retrouver tous les fichiers
`.env` qui pourraient contenir des secrets ? Tous les fichiers de plus
de 100 Mo qui remplissent le disque ? Tous les fichiers modifiés depuis
minuit pour voir ce qui a changé ? Comment ensuite agir sur chacun de
ces fichiers trouvés ?

La commande `find` est l'outil de recherche de fichiers par excellence
sous Linux. Elle est puissante, rapide, et permet d'agir directement
sur les fichiers trouvés.

#### Syntaxe générale de `find`

```bash
find <chemin> <critères> [action]
```

Le chemin indique où chercher. Les critères filtrent les résultats.
L'action (optionnelle) fait quelque chose avec chaque fichier trouvé.

#### Rechercher par nom

```bash
# Trouver tous les fichiers nommés exactement "config.json"
find . -name "config.json"

# Sensibilité à la casse : -iname pour ignorer
find . -iname "readme.md"   # trouve README.md, readme.md, Readme.md

# Utiliser des wildcards (entre guillemets !)
find . -name "*.log"
find . -name "test_*.py"
find /etc -name "*.conf"

# Chercher dans plusieurs répertoires
find /etc /var/log -name "*.conf"
```

<warning>
Le pattern de recherche doit être entre guillemets. Sans guillemets,
le shell interprète `*.log` avant de passer l'argument à `find`, ce
qui donne des résultats inattendus.

```bash
# MAUVAIS : le shell développe *.log dans le répertoire courant
find . -name *.log

# BON : les guillemets transmettent le pattern à find
find . -name "*.log"
```
</warning>

#### Rechercher par type

```bash
# Fichiers réguliers uniquement (-type f)
find . -type f -name "*.js"

# Répertoires uniquement (-type d)
find . -type d -name "node_modules"

# Liens symboliques uniquement (-type l)
find /usr/bin -type l

# Trouver les liens symboliques cassés
find . -type l ! -e
```

#### Rechercher par taille

```bash
# Fichiers de plus de 10 Mo
find /var/log -type f -size +10M

# Fichiers de moins de 1 Ko
find . -type f -size -1k

# Fichiers d'exactement 0 octet (fichiers vides)
find . -type f -size 0

# Unités : c (octets), k (kilo), M (méga), G (giga)
find / -type f -size +1G    # fichiers de plus de 1 Go
```

#### Rechercher par date

```bash
# Modifiés dans les 7 derniers jours (-mtime en jours)
find . -type f -mtime -7

# Modifiés il y a plus de 30 jours
find /var/log -type f -mtime +30

# Modifiés dans la dernière heure (-mmin en minutes)
find /tmp -type f -mmin -60

# Accédés (consultes) dans les 24 dernières heures
find . -type f -atime -1
```

#### Rechercher par permissions

```bash
# Fichiers exécutables
find . -type f -perm /111

# Fichiers avec les permissions exactes 644
find . -type f -perm 644

# Fichiers world-writable (dangereux en sécurité)
find / -type f -perm -o+w

# Fichiers appartenant à un utilisateur
find /var/www -user www-data
```

#### Combiner les critères

```bash
# ET implicite : les deux critères doivent être vrais
find . -type f -name "*.log" -size +1M

# ET explicite avec -a
find . -type f -name "*.log" -a -size +1M

# OU avec -o (parenthèses pour la priorité)
find . \( -name "*.log" -o -name "*.tmp" \)

# NON avec ! ou -not
find . -type f -not -name "*.git"
find . -type f ! -name "*.min.js"
```

#### Agir sur les fichiers trouvés

C'est là que `find` devient vraiment puissant. Plutôt que de simplement
lister des fichiers, vous pouvez exécuter une commande sur chacun.

```bash
# Supprimer les fichiers trouvés
find . -name "*.tmp" -delete
find . -type f -name "*.log" -mtime +30 -delete

# Exécuter une commande sur chaque fichier trouvé avec -exec
# Le {} est remplacé par le chemin du fichier
# Le \; termine la commande (ou + pour exécuter en lot)
find . -name "*.sh" -exec chmod +x {} \;

# Avec + : regroupe les résultats en un seul appel (plus efficace)
find . -name "*.py" -exec grep -l "TODO" {} +

# Afficher des informations détaillées
find /var/log -name "*.log" -exec ls -lh {} \;

# Compresser les vieux logs
find /var/log -name "*.log" -mtime +7 -exec gzip {} \;
```

<note>
La différence entre `\;` et `+` dans `-exec` :
- `\;` : lance une commande par fichier trouvé
- `+` : regroupe tous les fichiers et les passe à une seule commande

Pour des raisons de performance, préférez `+` quand la commande accepte
plusieurs arguments (comme `chmod`, `grep`, `rm`).
</note>

```mermaid
graph TD
    A["find . -name '*.log' -mtime +30 -exec gzip {} +"] --> B["Parcours récursif"]
    B --> C{"Correspond au nom ?"}
    C -->|Non| B
    C -->|Oui| D{"Modifié > 30 jours ?"}
    D -->|Non| B
    D -->|Oui| E["Ajouter à la liste"]
    E --> F["gzip fichier1.log fichier2.log ..."]
    style A fill:#e3f2fd
    style F fill:#c8e6c9
```

#### Exemples pratiques de `find` en contexte CDA {id="exemple-pratique-find"}

```bash
# Trouver tous les fichiers de config pouvant contenir des secrets
find . -name ".env" -o -name "*.env" -o -name "secrets.json"

# Trouver les node_modules pour connaître leur taille totale
find . -name "node_modules" -type d -exec du -sh {} \;

# Trouver les fichiers Python contenant "TODO" ou "FIXME"
find . -name "*.py" -exec grep -l "TODO\|FIXME" {} +

# Nettoyer les fichiers de bytecode Python
find . -name "*.pyc" -delete
find . -type d -name "__pycache__" -exec rm -rf {} +

# Trouver les fichiers modifiés récemment (depuis le dernier commit)
find . -newer .git/HEAD -type f \
       -not -path "./.git/*" \
       -not -path "./node_modules/*"

# Trouver les gros fichiers dans les logs
find /var/log -type f -size +50M -exec ls -lh {} \;

# Corriger les permissions sur un répertoire web
find /var/www/html -type d -exec chmod 755 {} \;
find /var/www/html -type f -exec chmod 644 {} \;
```

#### Exercice 2

Un développeur vous signale que le disque du serveur de développement
est presque plein. Vous devez investiguer. Écrivez les commandes `find`
qui permettent de :

1. Trouver tous les fichiers de plus de 50 Mo dans `/var/log` et `/tmp`
2. Trouver tous les fichiers `.log` modifiés il y a plus de 14 jours
   dans le répertoire courant
3. Trouver et supprimer tous les fichiers `.tmp` dans `/tmp/` en
   affichant chaque suppression (verbose)
4. Trouver les répertoires `node_modules` et afficher leur taille

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Fichiers de plus de 50 Mo dans /var/log et /tmp
find /var/log /tmp -type f -size +50M -exec ls -lh {} \;

# Variante : avec un affichage plus lisible
find /var/log /tmp -type f -size +50M \
    -printf "%s\t%p\n" 2>/dev/null | \
    sort -rn | \
    awk '{printf "%.1fMB\t%s\n", $1/1048576, $2}'

# 2. Fichiers .log modifiés il y a plus de 14 jours
find . -type f -name "*.log" -mtime +14

# 3. Supprimer les .tmp avec affichage (verbose)
find /tmp -type f -name "*.tmp" -exec rm -v {} \;

# Alternativement avec -delete et printf
find /tmp -type f -name "*.tmp" -printf "Suppression : %p\n" -delete

# 4. Trouver les node_modules et afficher leur taille
find . -name "node_modules" -type d -exec du -sh {} \;

# Version plus propre qui ignore les node_modules imbriqués
find . -name "node_modules" -type d -prune -exec du -sh {} \;
```

Pour la question 4, l'option `-prune` est un outil avancé : elle dit
à `find` de ne pas descendre dans les répertoires trouvés, ce qui évite
de compter des `node_modules` imbriqués à l'intérieur d'autres
`node_modules`.

---

## Exercice final

Vous héritez d'un projet mal entretenu sur un serveur de développement.
Vous devez effectuer un audit et une série de corrections.

**Contexte** : le projet est dans `/srv/legacy-project/`. Vous devez :

1. Créer un lien symbolique `/srv/current` qui pointe vers
   `/srv/legacy-project/` pour permettre l'accès via un chemin stable
2. Trouver tous les fichiers de plus de 1 Mo dans le projet et lister
   leur taille (pour décider quoi archiver)
3. Trouver tous les fichiers `.log` dans le projet et les déplacer
   dans un répertoire `/srv/legacy-project/logs-archive/`
4. Trouver tous les scripts `.sh` et leur ajouter les permissions
   d'exécution
5. Trouver les fichiers `.env` pour vérifier qu'ils ne sont pas versionnés
   (les lister, puis afficher un avertissement)

Simulez d'abord l'environnement, puis écrivez les commandes d'audit.

### Correction exercice final {collapsible="true"}

```bash
# === SIMULATION DE L'ENVIRONNEMENT ===
mkdir -p /tmp/srv/legacy-project/{src,config,logs,scripts}

# Créer des fichiers de différentes tailles
dd if=/dev/urandom of=/tmp/srv/legacy-project/dump.sql \
   bs=1M count=5 2>/dev/null
dd if=/dev/urandom of=/tmp/srv/legacy-project/logs/app.log \
   bs=1M count=2 2>/dev/null
touch /tmp/srv/legacy-project/src/app.py
touch /tmp/srv/legacy-project/config/.env
touch /tmp/srv/legacy-project/scripts/deploy.sh
touch /tmp/srv/legacy-project/scripts/backup.sh
touch /tmp/srv/legacy-project/logs/error.log

# === AUDIT ET CORRECTIONS ===
PROJECT="/tmp/srv/legacy-project"

# 1. Lien symbolique vers le projet
ln -s "$PROJECT" /tmp/srv/current
ls -la /tmp/srv/current

# 2. Fichiers de plus de 1 Mo
echo "=== Fichiers > 1 Mo ==="
find "$PROJECT" -type f -size +1M -exec ls -lh {} \;

# 3. Déplacer les .log dans logs-archive/
mkdir -p "$PROJECT/logs-archive"
find "$PROJECT" -type f -name "*.log" \
    -not -path "$PROJECT/logs-archive/*" \
    -exec mv -v {} "$PROJECT/logs-archive/" \;

# 4. Rendre les scripts exécutables
echo "=== Scripts rendus exécutables ==="
find "$PROJECT" -type f -name "*.sh" -exec chmod +x {} \;
find "$PROJECT" -type f -name "*.sh" -exec ls -lh {} \;

# 5. Détecter les fichiers .env
echo ""
echo "=== AVERTISSEMENT : fichiers .env détectés ==="
find "$PROJECT" -name ".env" -type f
echo "Vérifiez que ces fichiers ne sont pas dans .gitignore !"
echo "Commande : grep -r '\.env' .gitignore"
```

## Conclusion de la partie

Les liens symboliques et la commande `find` sont deux outils que vous
utiliserez régulièrement dans votre carrière de développeur. Les symlinks
vous permettent de créer des références partagées sans dupliquer les
fichiers — une technique fondamentale pour gérer les configurations
multi-environnements et les déploiements blue/green. La commande `find`
est votre loupe pour naviguer dans des arborescences complexes, que ce
soit pour auditer un serveur, nettoyer des fichiers temporaires, corriger
des permissions ou préparer un déploiement.

Dans la partie suivante, vous découvrirez le globbing : la façon dont le
shell lui-même interprète des patterns comme `*.js` ou `{src,tests}/`
pour vous permettre de travailler sur des ensembles de fichiers avec
une syntaxe concise et puissante.
