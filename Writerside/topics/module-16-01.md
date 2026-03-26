# Partie 1 — Diagnostiquer l'espace disque

## Introduction

Savoir qu'un disque est plein, c'est bien. Savoir où se trouvent les
gigaoctets qui le remplissent, c'est mieux. Dans cette partie, vous allez
apprendre à lire l'état d'un système de fichiers, à explorer son contenu en
profondeur et à identifier rapidement les zones problématiques.

Pensez à un médecin qui examine un patient. Il commence par les constantes
générales (tension, température), puis zoome sur la zone douloureuse pour un
diagnostic précis. La démarche est identique pour un disque : d'abord la vue
d'ensemble avec `df`, ensuite le détail répertoire par répertoire avec `du`,
enfin l'exploration interactive avec `ncdu` si la situation est complexe.

Cette progression du général vers le particulier est la clé d'un diagnostic
efficace. En quelques minutes, vous serez capable de localiser le problème
et de prendre une décision éclairée.

---

### La commande `df` — vue d'ensemble du système de fichiers

Avez-vous déjà regardé l'indicateur de carburant de votre voiture ? Un coup
d'oeil suffit pour savoir si vous êtes à sec ou si vous pouvez encore rouler.
La commande `df` (Disk Free) joue exactement ce rôle pour vos partitions : elle
vous donne en un instant l'état de remplissage de chaque système de fichiers
monté sur la machine.

Sans arguments, `df` affiche des tailles en blocs de 512 octets, ce qui est
peu lisible. En pratique, on utilise presque toujours l'option `-h`
(human-readable) qui convertit automatiquement en Ko, Mo, Go ou To.

```bash
df -h
```

Exemple de sortie typique sur un serveur Ubuntu :

```
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           392M  1.1M  391M   1% /run
/dev/sda1        20G   14G  4.9G  74% /
tmpfs           2.0G     0  2.0G   0% /dev/shm
/dev/sda2       100G   67G   33G  67% /data
```

La colonne `Use%` est votre indicateur principal. Une partition à 90 % ou plus
mérite votre attention ; au-delà de 95 %, c'est une urgence.

#### Options utiles de `df`

```bash
# Afficher seulement les systèmes de fichiers locaux (exclure tmpfs, etc.)
df -h --type=ext4
df -h --type=xfs

# Afficher le type de système de fichiers
df -hT

# Afficher les inodes disponibles (un disque peut être plein
# en inodes même si l'espace est disponible)
df -i

# Afficher uniquement une partition spécifique
df -h /var
```

<note>
Un disque peut être plein de deux façons : manque d'espace disque (blocs) ou
manque d'inodes. Un inode est une entrée dans la table des métadonnées pour
chaque fichier ou répertoire. Certaines applications créant des millions de
petits fichiers peuvent épuiser les inodes sans consommer beaucoup d'espace.
Pensez à vérifier `df -i` si `df -h` ne montre rien d'anormal.
</note>

#### Exemple pratique {id="exemple-pratique-df"}

Vous recevez un appel : "L'application plante, les logs ne s'écrivent plus."
Voici votre réflexe immédiat :

```bash
# Première commande à taper
df -h

# Si /var est pleine (c'est là que vivent les logs)
df -h /var

# Vérifier aussi les inodes
df -ih /var
```

Si vous voyez `/var` à 100 %, vous avez trouvé le problème. L'étape suivante
est de zoomer avec `du`.

#### Exercice 1

Vous administrez un serveur avec la sortie `df -h` suivante :

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sda1        20G   19G  200M  99% /
/dev/sdb1       500G  120G  380G  24% /backup
tmpfs           2.0G  500M  1.5G  25% /run
```

Identifiez le ou les problèmes et décrivez les actions immédiates à entreprendre.
Quelle commande lanceriez-vous ensuite pour approfondir le diagnostic ?

##### Correction exercice 1 {collapsible="true"}

La partition racine `/` est à 99 % de remplissage — c'est une situation
critique. La partition `/backup` est saine (24 %).

**Actions immédiates :**

1. Identifier les répertoires volumineux sur la partition racine :

```bash
du -sh /* 2>/dev/null | sort -rh | head -20
```

2. Se concentrer sur les suspects habituels :

```bash
# Vérifier les logs
du -sh /var/log/*

# Vérifier les packages temporaires
du -sh /var/cache/apt/

# Vérifier les répertoires home
du -sh /home/*

# Vérifier /tmp
du -sh /tmp/*
```

3. Actions de nettoyage rapide possibles :

```bash
# Nettoyer le cache APT
sudo apt clean

# Supprimer les anciens noyaux Linux inutilisés
sudo apt autoremove

# Nettoyer les logs journald anciens
sudo journalctl --vacuum-size=500M
```

**Point clé :** la partition `/backup` a 380 Go libres. Si possible, déplacer
ou archiver les fichiers volumineux de `/` vers `/backup` peut soulager la
situation en urgence.

---

### La commande `du` — analyser la consommation par répertoire

Si `df` vous dit que la partition est pleine, `du` (Disk Usage) vous dit
*pourquoi*. C'est l'outil de détection des coupables : il calcule la taille
réelle occupée par chaque répertoire et son contenu.

La syntaxe de base est simple, mais les options font toute la différence :

```bash
# Taille d'un répertoire spécifique (récursif)
du -sh /var/log

# Taille de tous les éléments du répertoire courant
du -sh *

# Trier du plus grand au plus petit (les 20 premiers)
du -sh * | sort -rh | head -20
```

L'option `-s` (summarize) affiche un seul total par argument plutôt que le
détail de chaque sous-répertoire. L'option `-h` rend les tailles lisibles.
La combinaison avec `sort -rh` (tri par taille décroissante, human-readable)
est le pattern classique pour trouver rapidement les gros consommateurs.

#### Stratégie de descente progressive

La bonne pratique est de commencer au niveau racine et de descendre vers les
répertoires problématiques :

```bash
# Etape 1 : vue globale depuis la racine
sudo du -sh /* 2>/dev/null | sort -rh | head -10

# Exemple de sortie :
# 45G    /var
# 12G    /home
# 8.2G   /usr
# 2.1G   /opt

# Etape 2 : zoomer sur /var
sudo du -sh /var/* 2>/dev/null | sort -rh | head -10

# Exemple de sortie :
# 38G    /var/log
# 4.2G   /var/lib
# 1.8G   /var/cache

# Etape 3 : zoomer sur /var/log
sudo du -sh /var/log/* 2>/dev/null | sort -rh | head -10

# Exemple de sortie :
# 35G    /var/log/app-production.log
# 1.2G   /var/log/nginx
# 800M   /var/log/mysql
```

En trois étapes, vous avez localisé un fichier de log de 35 Go qui n'a
visiblement pas de rotation configurée.

#### Autres usages utiles de `du`

```bash
# Afficher la profondeur de récursion (ici 1 niveau)
du -h --max-depth=1 /var

# Trouver les fichiers de plus de 100 Mo
find / -type f -size +100M -exec du -sh {} \; 2>/dev/null \
    | sort -rh | head -20

# Calculer la taille totale d'un répertoire
du -sh /home/user/projet

# Exclure certains répertoires (ex: les montages réseau)
du -sh --exclude=/proc --exclude=/sys /*
```

<tip>
La redirection `2>/dev/null` dans les commandes `du` permet d'ignorer les
erreurs "Permission denied" sur les répertoires système inaccessibles. Sans
elle, la sortie est polluée par ces messages d'erreur.
</tip>

#### Exemple pratique {id="exemple-pratique-du"}

Scénario : votre conteneur Docker d'application grossit chaque semaine. Vous
voulez comprendre pourquoi.

```bash
# Depuis l'hôte Docker, inspecter les volumes
du -sh /var/lib/docker/volumes/*

# Inspecter les images et conteneurs Docker
du -sh /var/lib/docker/overlay2/* | sort -rh | head -10

# Ou utiliser directement la commande Docker
docker system df

# Détail par image
docker system df -v
```

#### Exercice 2

Vous avez la sortie suivante après avoir lancé
`du -sh /var/log/* | sort -rh | head -5` :

```
12G     /var/log/app
3.2G    /var/log/nginx
800M    /var/log/mysql
120M    /var/log/syslog
45M     /var/log/auth.log
```

En explorant `/var/log/app`, vous trouvez :

```bash
du -sh /var/log/app/*
# 11G    /var/log/app/access.log
# 800M   /var/log/app/error.log
# 200M   /var/log/app/debug.log
```

Proposez un plan d'action en deux temps : une action immédiate pour libérer
de l'espace, et une action durable pour éviter que la situation se reproduise.

##### Correction exercice 2 {collapsible="true"}

**Action immédiate — libérer de l'espace :**

Le fichier `access.log` de 11 Go est le principal coupable. Plusieurs options
selon le contexte :

```bash
# Option 1 : tronquer le fichier (le vide sans le supprimer,
# le processus qui écrit dedans peut continuer)
sudo truncate -s 0 /var/log/app/access.log

# Option 2 : si le fichier peut être supprimé et recréé
# (nécessite de redémarrer l'application ou d'envoyer un signal)
sudo mv /var/log/app/access.log /var/log/app/access.log.old
sudo kill -USR1 $(pgrep -f myapp)  # signal de rechargement des logs

# Option 3 : archiver et compresser
sudo gzip /var/log/app/access.log.old
sudo mv /var/log/app/access.log.old.gz /backup/logs/
```

<warning>
Ne jamais supprimer un fichier de log pendant qu'un processus écrit dedans
sans lui signaler de rouvrir le fichier. Sinon, le processus continue
d'écrire dans l'inode supprimé, l'espace n'est pas libéré, et le fichier
disparaît définitivement au prochain redémarrage.
</warning>

**Action durable — configurer logrotate :**

```bash
# Créer un fichier de configuration logrotate
sudo nano /etc/logrotate.d/myapp
```

Contenu du fichier :

```
/var/log/app/*.log {
    daily
    rotate 7
    compress
    delaycompress
    missingok
    notifempty
    postrotate
        kill -USR1 $(pgrep -f myapp) 2>/dev/null || true
    endscript
}
```

Cette configuration conserve 7 jours de logs compressés, évitant toute
accumulation future.

---

### `ncdu` — exploration interactive de l'espace disque

La commande `du` est puissante mais son usage en pipeline peut être laborieux
quand on explore une arborescence complexe. `ncdu` (NCurses Disk Usage) offre
une interface interactive dans le terminal, permettant de naviguer dans les
répertoires comme dans un explorateur de fichiers.

```bash
# Installer ncdu
sudo apt install ncdu

# Lancer l'analyse depuis la racine
sudo ncdu /

# Analyser un répertoire spécifique
ncdu /var
```

Une fois lancé, `ncdu` analyse le répertoire et affiche un tableau trié par
taille. Les commandes de navigation sont simples :

| Touche | Action |
|--------|--------|
| `↑` / `↓` ou `j` / `k` | Naviguer dans la liste |
| `Entrée` | Entrer dans un répertoire |
| `←` ou `n` | Remonter au répertoire parent |
| `d` | Supprimer le fichier ou répertoire sélectionné |
| `?` | Afficher l'aide |
| `q` | Quitter |

`ncdu` est particulièrement efficace lors d'un diagnostic d'urgence : en
quelques secondes de navigation, vous localisez les zones problématiques
sans avoir à taper plusieurs commandes `du` successives.

#### Exemple pratique {id="exemple-pratique-ncdu"}

```bash
# Analyser l'espace occupé par Docker
sudo ncdu /var/lib/docker

# Analyser les répertoires home des utilisateurs
sudo ncdu /home

# Exporter le résultat pour analyse ultérieure
sudo ncdu -o /tmp/disk-report.json /var
# Puis relire le rapport
ncdu -f /tmp/disk-report.json
```

---

### `lsblk` — lister les périphériques de stockage

Avant de monter un nouveau volume ou de comprendre l'organisation des
partitions, il faut avoir une vue claire des périphériques de stockage
disponibles. `lsblk` (List Block Devices) fournit cette vue en arbre.

```bash
lsblk
```

Exemple de sortie :

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   20G  0 disk
├─sda1   8:1    0   18G  0 part /
└─sda2   8:2    0    2G  0 part [SWAP]
sdb      8:16   0  500G  0 disk
└─sdb1   8:17   0  500G  0 part /backup
sr0     11:0    1 1024M  0 rom
```

La colonne `MOUNTPOINT` indique où est monté chaque périphérique.
Si elle est vide, le périphérique existe mais n'est pas monté.

```bash
# Afficher aussi les UUID (utiles pour /etc/fstab)
lsblk -f

# Afficher les tailles
lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE

# Afficher sans les périphériques de type loop (snap, etc.)
lsblk --exclude 7
```

#### Exercice 3

Sur un serveur, vous ajoutez un nouveau disque `/dev/sdc` de 200 Go.
La commande `lsblk` retourne :

```
NAME   MAJ:MIN RM  SIZE RO TYPE MOUNTPOINT
sda      8:0    0   20G  0 disk
└─sda1   8:1    0   20G  0 part /
sdb      8:16   0  100G  0 disk
└─sdb1   8:17   0  100G  0 part /data
sdc      8:32   0  200G  0 disk
```

`/dev/sdc` apparaît sans partition et sans point de montage.
Listez les étapes nécessaires pour rendre ce disque utilisable
(vous verrez les détails dans la partie suivante, mais essayez de
les anticiper logiquement).

##### Correction exercice 3 {collapsible="true"}

Pour rendre `/dev/sdc` utilisable, il faut :

1. **Créer une table de partitions et une partition** sur le disque brut

```bash
# Utiliser fdisk ou parted
sudo fdisk /dev/sdc
# Dans fdisk : n (nouvelle partition), p (primaire),
# 1, Entrée, Entrée, w (écrire et quitter)
```

2. **Formater la partition** avec un système de fichiers

```bash
sudo mkfs.ext4 /dev/sdc1
```

3. **Créer un point de montage**

```bash
sudo mkdir -p /archive
```

4. **Monter la partition**

```bash
sudo mount /dev/sdc1 /archive
```

5. **Rendre le montage permanent** (après redémarrage) en éditant `/etc/fstab`

```bash
# Récupérer l'UUID
sudo blkid /dev/sdc1
# Ajouter dans /etc/fstab :
# UUID=xxxx-xxxx /archive ext4 defaults 0 2
```

---

## Exercice final

Vous êtes développeur dans une startup et vous recevez un message Slack à
21h : "L'appli est down, plus rien ne marche." En vous connectant au serveur,
vous constatez que toutes les requêtes HTTP retournent 500.

Le serveur a les caractéristiques suivantes :
- Partition principale `/` de 30 Go
- Partition `/var` de 50 Go dédiée aux logs et données variables
- Application Node.js avec logs dans `/var/log/nodeapp/`
- Base de données PostgreSQL dans `/var/lib/postgresql/`
- Nginx comme reverse proxy, logs dans `/var/log/nginx/`

Rédigez la séquence complète de commandes de diagnostic, du plus général
au plus précis, pour identifier la cause du problème et proposer une
résolution immédiate ET durable.

### Correction exercice final {collapsible="true"}

**Phase 1 : vue d'ensemble**

```bash
# État global des partitions
df -h

# Vérifier aussi les inodes
df -ih
```

Supposons que la sortie montre `/var` à 100 %.

**Phase 2 : identifier les coupables sur /var**

```bash
# Vue d'ensemble de /var
sudo du -sh /var/* 2>/dev/null | sort -rh | head -10

# Résultat hypothétique :
# 44G   /var/log
# 5G    /var/lib
# 1G    /var/cache
```

```bash
# Zoomer sur /var/log
sudo du -sh /var/log/* 2>/dev/null | sort -rh | head -10

# Résultat hypothétique :
# 42G   /var/log/nodeapp
# 1.5G  /var/log/nginx
# 500M  /var/log/postgresql
```

```bash
# Détail dans /var/log/nodeapp
sudo du -sh /var/log/nodeapp/* | sort -rh
# 40G   /var/log/nodeapp/combined.log
# 1.8G  /var/log/nodeapp/error.log
```

**Phase 3 : action immédiate**

```bash
# Vérifier si l'application écrit encore dans le fichier
lsof /var/log/nodeapp/combined.log

# Tronquer le fichier sans le supprimer
# (le processus Node.js continue d'y écrire)
sudo truncate -s 0 /var/log/nodeapp/combined.log

# Vérifier que l'espace est libéré
df -h /var

# Redémarrer Nginx pour relancer les connexions
sudo systemctl restart nginx

# Vérifier l'état de l'application
sudo systemctl status nodeapp
```

**Phase 4 : action durable avec logrotate**

```bash
sudo nano /etc/logrotate.d/nodeapp
```

```
/var/log/nodeapp/*.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    size 100M
    postrotate
        systemctl reload nodeapp 2>/dev/null || true
    endscript
}
```

```bash
# Tester la configuration logrotate
sudo logrotate --debug /etc/logrotate.d/nodeapp

# Forcer une rotation immédiate pour vérification
sudo logrotate --force /etc/logrotate.d/nodeapp
```

**Phase 5 : monitoring préventif**

```bash
# Script d'alerte basique dans /usr/local/bin/check-disk.sh
cat << 'EOF' | sudo tee /usr/local/bin/check-disk.sh
#!/bin/bash
THRESHOLD=85
df -h | awk 'NR>1 {
    gsub(/%/, "", $5)
    if ($5 > '"$THRESHOLD"') {
        print "ALERTE : " $6 " est a " $5 "% (" $3 " utilises sur " $2 ")"
    }
}'
EOF
sudo chmod +x /usr/local/bin/check-disk.sh

# Planifier via cron toutes les heures
echo "0 * * * * /usr/local/bin/check-disk.sh | mail -s 'Alerte disque' admin@example.com" \
    | sudo crontab -
```

---

## Conclusion de la partie

Dans cette partie, vous avez acquis les réflexes essentiels pour diagnostiquer
l'espace disque d'un serveur Linux. La démarche progressive — `df` pour la vue
d'ensemble, `du` pour localiser les coupables, `ncdu` pour l'exploration
interactive — vous permettra de résoudre efficacement la grande majorité des
incidents liés au stockage.

Vous avez également appris à utiliser `lsblk` pour comprendre l'organisation
physique des périphériques de stockage, prérequis indispensable avant toute
opération de montage ou de gestion de partitions.

La partie suivante vous apprendra à manipuler concrètement les systèmes de
fichiers : monter des volumes temporairement ou définitivement, comprendre
`/etc/fstab` et gérer les cas d'usage courants en développement et en
déploiement.
