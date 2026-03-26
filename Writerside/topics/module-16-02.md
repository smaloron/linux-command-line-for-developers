# Partie 2 — Monter et gérer les systèmes de fichiers

## Introduction

Dans la partie précédente, vous avez appris à diagnostiquer l'espace disque
existant. Mais que se passe-t-il quand l'espace vient à manquer et qu'il faut
ajouter de la capacité, ou quand vous devez accéder à un périphérique de
stockage externe ? C'est là qu'intervient la notion de montage.

Sous Linux, un système de fichiers ne devient accessible qu'une fois
"monté", c'est-à-dire attaché à un répertoire de l'arborescence. Imaginez
un meuble bibliothèque composé de planches amovibles. L'arborescence Linux
est la structure du meuble ; chaque système de fichiers est une planche que
vous venez accrocher à un emplacement précis. Sans montage, la planche existe
dans l'entrepôt mais personne ne peut y accéder.

Cette métaphore illustre bien pourquoi Linux peut gérer des dizaines de
partitions, de disques réseau, de clés USB ou de volumes cloud de façon
transparente : tout finit par apparaître comme un répertoire dans l'arborescence.

---

### Comprendre les systèmes de fichiers

Avant de monter quoi que ce soit, quelques concepts fondamentaux s'imposent.

Un **système de fichiers** (filesystem) est la structure qui organise les
données sur un support de stockage. Il définit comment les fichiers sont
nommés, stockés et récupérés. Chaque partition peut avoir son propre système
de fichiers.

Les principaux systèmes de fichiers Linux :

```
ext4    — Le standard sur la plupart des distributions Linux.
          Robuste, bien supporté, bon équilibre performance/fiabilité.

xfs     — Optimisé pour les grands fichiers et les volumes importants.
          Utilisé par défaut sur RHEL/CentOS.

btrfs   — Système de fichiers moderne avec snapshots, compression,
          RAID intégré. Utilisé par défaut sur openSUSE.

tmpfs   — Système de fichiers en mémoire RAM. Rapide mais volatile
          (contenu perdu au redémarrage). Utilisé pour /tmp, /run.

vfat/ntfs — Interopérabilité avec Windows. Clés USB, partages.
```

Pour connaître le type de système de fichiers d'une partition :

```bash
lsblk -f
# ou
sudo blkid
# ou
df -T
```

---

### La commande `mount`

La commande `mount` permet d'attacher un système de fichiers à un point de
montage (un répertoire). C'est l'une des commandes les plus fondamentales de
l'administration Linux.

#### Syntaxe de base

```bash
# Syntaxe générale
mount [options] périphérique point_de_montage

# Monter une partition ext4
sudo mount /dev/sdb1 /mnt/data

# Monter avec un type de système de fichiers explicite
sudo mount -t ext4 /dev/sdb1 /mnt/data

# Monter en lecture seule
sudo mount -o ro /dev/sdb1 /mnt/data

# Monter une image ISO
sudo mount -o loop image.iso /mnt/iso
```

Le répertoire de point de montage doit exister avant le montage :

```bash
sudo mkdir -p /mnt/data
sudo mount /dev/sdb1 /mnt/data
```

#### Vérifier les montages actifs

```bash
# Afficher tous les montages actifs
mount

# Plus lisible avec grep
mount | grep "^/dev"

# Voir aussi dans /proc/mounts
cat /proc/mounts

# Ou avec findmnt (plus lisible)
findmnt
findmnt /mnt/data
```

#### Options de montage courantes

```bash
# Monter en lecture/écriture (par défaut)
sudo mount -o rw /dev/sdb1 /mnt/data

# Monter en lecture seule
sudo mount -o ro /dev/sdb1 /mnt/backup

# Avec compression (btrfs uniquement)
sudo mount -o compress=zstd /dev/sdb1 /mnt/data

# Montage NFS (réseau)
sudo mount -t nfs 192.168.1.10:/exports/data /mnt/nfs

# Relire la configuration fstab sans redémarrer
sudo mount -a
```

#### Exemple pratique {id="exemple-pratique-mount"}

Vous venez d'attacher un nouveau disque `/dev/sdc` sur votre serveur.
Voici la procédure complète pour le préparer et le monter :

```bash
# Etape 1 : vérifier que le disque est détecté
lsblk
# Sortie attendue : sdc  200G  disk (sans partition ni montage)

# Etape 2 : créer une partition sur le disque
# (fdisk est interactif)
sudo fdisk /dev/sdc
# Dans fdisk :
# n  -> nouvelle partition
# p  -> partition primaire
# 1  -> numéro de partition
# (Entrée) -> secteur de départ par défaut
# (Entrée) -> secteur de fin par défaut (toute la place)
# w  -> écrire les changements

# Etape 3 : formater la partition en ext4
sudo mkfs.ext4 /dev/sdc1
# Cette commande initialise le système de fichiers
# et prend quelques secondes

# Etape 4 : créer le point de montage
sudo mkdir -p /srv/storage

# Etape 5 : monter la partition
sudo mount /dev/sdc1 /srv/storage

# Etape 6 : vérifier le montage
df -h /srv/storage
mount | grep sdc1
```

#### Exercice 1

Vous devez créer un espace de travail temporaire en RAM pour accélérer
les traitements d'un script de compilation. Montez un système de fichiers
`tmpfs` de 2 Go sur `/tmp/ramdisk`. Quelle commande utilisez-vous ?
Quel est l'avantage et la limite de cette approche ?

##### Correction exercice 1 {collapsible="true"}

```bash
# Créer le répertoire
sudo mkdir -p /tmp/ramdisk

# Monter le tmpfs de 2 Go
sudo mount -t tmpfs -o size=2G tmpfs /tmp/ramdisk

# Vérifier
df -h /tmp/ramdisk
# Résultat : tmpfs 2.0G 0 2.0G 0% /tmp/ramdisk

# Utiliser l'espace
cp *.c /tmp/ramdisk/
cd /tmp/ramdisk && make -j4
```

**Avantage :** les accès disque se font en réalité en RAM, ce qui est des
dizaines à centaines de fois plus rapide que le stockage sur disque. Idéal
pour des fichiers temporaires intensivement lus et écrits (compilation,
traitement de données, bases de données temporaires).

**Limite :** le contenu est **entièrement perdu** à chaque redémarrage du
système ou démontage. Il ne faut jamais y stocker des données importantes.
De plus, la taille est limitée par la RAM disponible : utiliser 2 Go de RAM
pour un ramdisk, c'est 2 Go de moins pour vos applications.

---

### La commande `umount`

Démonter un système de fichiers est aussi important que le monter. Un montage
actif ne doit pas être interrompu brutalement (coupure de courant mise à part),
car des données pourraient être en cache et ne pas avoir été écrites sur le
disque.

```bash
# Démonter par point de montage
sudo umount /mnt/data

# Démonter par périphérique
sudo umount /dev/sdb1

# Forcer le démontage (à éviter — risque de perte de données)
sudo umount -f /mnt/data

# Démontage paresseux : dès que plus personne n'utilise le point
# de montage, il sera démonté automatiquement
sudo umount -l /mnt/data
```

#### Erreur "device is busy"

La cause la plus fréquente d'échec au démontage : un processus utilise encore
le répertoire.

```bash
# Identifier quel processus bloque le démontage
lsof /mnt/data
# ou
fuser -m /mnt/data

# Tuer les processus bloquants (avec précaution)
fuser -km /mnt/data

# Solution douce : se déplacer hors du répertoire d'abord
cd ~
sudo umount /mnt/data
```

<warning>
Ne jamais forcer le démontage d'un système de fichiers avec `-f` si des
opérations d'écriture sont en cours. Vous risquez la corruption de données.
Préférez identifier et fermer proprement les processus qui utilisent le
montage.
</warning>

---

### `/etc/fstab` — montages permanents

Les montages effectués avec `mount` sont temporaires : ils disparaissent au
redémarrage. Pour qu'un système de fichiers soit monté automatiquement à
chaque démarrage, il faut l'enregistrer dans `/etc/fstab`
(FileSystem TABle).

<warning>
`/etc/fstab` est un fichier critique. Une erreur de syntaxe peut rendre le
système impossible à démarrer. Faites toujours une sauvegarde avant de le
modifier, et testez avec `sudo mount -a` avant de redémarrer.
</warning>

#### Format de `/etc/fstab`

Chaque ligne décrit un montage avec six champs séparés par des espaces ou
des tabulations :

```
# <périphérique>  <point_de_montage>  <type>  <options>  <dump>  <pass>
UUID=abc123...    /srv/storage        ext4    defaults   0       2
```

Détail des champs :

```
Champ 1 — périphérique
    Peut être /dev/sdb1, UUID=..., LABEL=...
    Préférer les UUID : ils sont stables même si l'ordre des
    disques change

Champ 2 — point de montage
    Répertoire existant où sera monté le système de fichiers

Champ 3 — type de système de fichiers
    ext4, xfs, btrfs, ntfs, vfat, nfs, tmpfs...

Champ 4 — options
    defaults    : rw, suid, dev, exec, auto, nouser, async
    noatime     : ne pas mettre à jour les dates d'accès (perf)
    ro          : lecture seule
    nofail      : ignorer les erreurs si le périphérique absent
    user        : permettre à un utilisateur non-root de monter

Champ 5 — dump (0 ou 1)
    0 : ne pas inclure dans les sauvegardes dump (valeur standard)
    1 : inclure dans les sauvegardes dump (rarement utilisé)

Champ 6 — pass (0, 1 ou 2)
    0 : ne pas vérifier avec fsck au démarrage
    1 : vérifier en premier (réservé à la partition racine /)
    2 : vérifier après la racine (partitions de données)
```

#### Exemple de `/etc/fstab` complet

```
# /etc/fstab — configuration des montages au démarrage
# <device>                              <mount>    <type>  <options>         <d> <p>

# Partition racine
UUID=550e8400-e29b-41d4-a716-446655440000  /          ext4    errors=remount-ro  0  1

# Partition de données
UUID=6ba7b810-9dad-11d1-80b4-00c04fd430c8  /srv/data  ext4    defaults,noatime   0  2

# Partition de backup (lecture seule)
UUID=6ba7b811-9dad-11d1-80b4-00c04fd430c8  /backup    ext4    ro,noatime         0  2

# Volume NFS distant
192.168.1.10:/exports/shared  /mnt/shared  nfs  defaults,_netdev,nofail  0  0

# Ramdisk temporaire
tmpfs  /tmp/cache  tmpfs  size=512M,mode=1777  0  0

# SWAP
UUID=6ba7b812-9dad-11d1-80b4-00c04fd430c8  none  swap  sw  0  0
```

#### Procédure pour ajouter un montage permanent

```bash
# 1. Récupérer l'UUID du périphérique
sudo blkid /dev/sdc1
# Sortie : /dev/sdc1: UUID="6ba7b810-..." TYPE="ext4"

# 2. Créer le point de montage
sudo mkdir -p /srv/storage

# 3. Éditer /etc/fstab
sudo nano /etc/fstab

# Ajouter la ligne (adapter l'UUID) :
# UUID=6ba7b810-... /srv/storage ext4 defaults,noatime 0 2

# 4. Tester sans redémarrer
sudo mount -a

# 5. Vérifier que tout est monté correctement
df -h /srv/storage
mount | grep storage
```

#### Exemple pratique {id="exemple-pratique-fstab"}

Vous configurez un serveur de CI/CD avec un volume dédié aux artefacts de
build. Le disque `/dev/sdb` doit être monté en permanence sur `/var/builds`.

```bash
# 1. Formater le disque (si nouveau)
sudo mkfs.ext4 -L builds /dev/sdb1

# 2. Récupérer les informations
sudo blkid /dev/sdb1
# /dev/sdb1: LABEL="builds" UUID="a1b2c3d4-..." TYPE="ext4"

# 3. Créer le point de montage
sudo mkdir -p /var/builds
sudo chown ci-runner:ci-runner /var/builds

# 4. Ajouter à fstab avec UUID (plus robuste que LABEL ou /dev/...)
echo 'UUID=a1b2c3d4-... /var/builds ext4 defaults,noatime 0 2' \
    | sudo tee -a /etc/fstab

# 5. Tester
sudo mount -a
df -h /var/builds
```

<tip>
Utilisez toujours les UUID plutôt que les noms de périphériques (`/dev/sdb1`)
dans `/etc/fstab`. Si vous ajoutez un disque, l'ordre peut changer et ce qui
était `/dev/sdb1` peut devenir `/dev/sdc1`. L'UUID, lui, est unique et ne
change pas.
</tip>

#### Exercice 2

Un collègue vous laisse un serveur avec ce `/etc/fstab` partiel. Il part en
congé et le serveur redémarre suite à une mise à jour. Identifiez les
problèmes potentiels :

```
# /etc/fstab
/dev/sda1          /          ext4    defaults          0  1
/dev/sdb1          /data      ext4    defaults          0  2
192.168.5.50:/nas  /mnt/nas   nfs     defaults          0  2
/dev/sdc1          /archive   ext4    defaults          0  2
```

##### Correction exercice 2 {collapsible="true"}

**Problème 1 : noms de périphériques instables**

Les entrées `/dev/sda1`, `/dev/sdb1`, `/dev/sdc1` sont problématiques. Si
l'ordre des disques change (ajout d'un disque, remplacement), le système
peut tenter de monter la mauvaise partition au mauvais endroit, voire ne
plus démarrer.

**Solution :** utiliser des UUID :

```bash
sudo blkid
# Remplacer /dev/sdX1 par UUID=... dans fstab
```

**Problème 2 : montage NFS sans `_netdev` et sans `nofail`**

Si le serveur NFS `192.168.5.50` est inaccessible au démarrage (réseau non
disponible, panne), le système peut bloquer plusieurs minutes en tentant de
monter le partage, voire échouer à démarrer complètement.

**Solution :**

```
192.168.5.50:/nas  /mnt/nas  nfs  defaults,_netdev,nofail  0  0
```

- `_netdev` : indique que le montage nécessite le réseau (attend l'init réseau)
- `nofail` : le système démarre même si ce montage échoue

**Problème 3 : pass=2 pour le NFS**

Le champ `pass=2` déclenche une vérification `fsck` au démarrage. `fsck`
ne fonctionne pas sur les montages NFS. Mettre `0`.

**Version corrigée :**

```
# /etc/fstab
UUID=aaa-111  /          ext4  errors=remount-ro         0  1
UUID=bbb-222  /data      ext4  defaults,noatime           0  2
192.168.5.50:/nas  /mnt/nas  nfs  defaults,_netdev,nofail  0  0
UUID=ccc-333  /archive   ext4  defaults,noatime,nofail    0  2
```

---

### Script de surveillance de l'espace disque

Pour clore cette partie, voici un exemple de script de monitoring utilisable
en production.

```bash
#!/bin/bash
# check-disk-space.sh — surveille l'espace disque et envoie
# une alerte si un seuil est dépassé
# Usage : ./check-disk-space.sh [seuil_en_pourcent]

set -euo pipefail

# Seuil d'alerte en pourcentage (défaut : 85)
THRESHOLD="${1:-85}"
HOSTNAME=$(hostname)
ALERT_FILE="/tmp/disk-alert-$(date +%Y%m%d).log"

# Vérifier chaque partition montée
check_partitions() {
    local alert_count=0

    # df -h : affiche les partitions
    # awk : ignore l'en-tête et les tmpfs, extrait Use% et Mounted on
    while IFS= read -r line; do
        local usage
        local mount_point
        usage=$(echo "$line" | awk '{gsub(/%/,""); print $5}')
        mount_point=$(echo "$line" | awk '{print $6}')

        if [ "$usage" -ge "$THRESHOLD" ]; then
            local message
            message="[ALERTE] $HOSTNAME : $mount_point est a ${usage}%"
            echo "$message"
            echo "$(date): $message" >> "$ALERT_FILE"
            ((alert_count++))
        fi
    done < <(df -h | grep "^/dev" | grep -v "tmpfs")

    return "$alert_count"
}

# Afficher un résumé complet
echo "=== Surveillance espace disque — $(date) ==="
echo "Seuil d'alerte : ${THRESHOLD}%"
echo ""

df -h | grep -E "^Filesystem|^/dev" | grep -v tmpfs

echo ""
echo "--- Analyse ---"

if check_partitions; then
    echo "Tout est normal (aucune partition > ${THRESHOLD}%)"
else
    echo ""
    echo "Rapport complet dans : $ALERT_FILE"
    exit 1
fi
```

Ce script peut être intégré dans une crontab pour une surveillance automatique.

---

## Exercice final

Vous prenez en charge l'administration d'un serveur de staging dont voici
l'état actuel (résultat de `lsblk -f`) :

```
NAME   FSTYPE  LABEL   UUID          MOUNTPOINT
sda
└─sda1 ext4    root    aaaa-1111     /
sdb
└─sdb1 ext4    data    bbbb-2222     /var/data
sdc                                  (non partitionné)
```

Le disque `sdc` de 500 Go vient d'être ajouté. Votre mission :
- Préparer le disque (partition, formatage)
- Le monter temporairement sur `/srv/uploads`
- Le configurer pour un montage permanent
- Écrire un test de validation pour confirmer que tout fonctionne
- Ajouter une entrée cron de surveillance de l'espace disque

### Correction exercice final {collapsible="true"}

```bash
# === 1. Préparer le disque ===

# Créer une table de partitions GPT et une partition unique
sudo parted /dev/sdc --script \
    mklabel gpt \
    mkpart primary ext4 0% 100%

# Formater en ext4 avec un label descriptif
sudo mkfs.ext4 -L uploads /dev/sdc1

# Vérifier
lsblk -f /dev/sdc
# Attendu : sdc1 ext4 uploads <uuid> (sans mountpoint)


# === 2. Montage temporaire ===

sudo mkdir -p /srv/uploads

# Attribuer les bonnes permissions (ex: utilisateur www-data pour nginx)
sudo mount /dev/sdc1 /srv/uploads
sudo chown www-data:www-data /srv/uploads
sudo chmod 755 /srv/uploads

# Vérifier
df -h /srv/uploads
mount | grep sdc1


# === 3. Montage permanent dans /etc/fstab ===

# Récupérer l'UUID
DISK_UUID=$(sudo blkid -s UUID -o value /dev/sdc1)
echo "UUID trouvé : $DISK_UUID"

# Sauvegarder fstab avant modification
sudo cp /etc/fstab /etc/fstab.backup.$(date +%Y%m%d)

# Ajouter l'entrée
echo "UUID=$DISK_UUID  /srv/uploads  ext4  defaults,noatime  0  2" \
    | sudo tee -a /etc/fstab

# Démonter puis tester le montage via fstab
sudo umount /srv/uploads
sudo mount -a

# Vérifier que tout est remonté
df -h /srv/uploads


# === 4. Script de validation ===

cat << 'EOF' > /tmp/validate-storage.sh
#!/bin/bash
echo "=== Validation du stockage /srv/uploads ==="

# Test 1 : partition montée
if mountpoint -q /srv/uploads; then
    echo "[OK] /srv/uploads est monté"
else
    echo "[ERREUR] /srv/uploads n'est pas monté"
    exit 1
fi

# Test 2 : espace disponible
available=$(df /srv/uploads | awk 'NR==2 {print $4}')
if [ "$available" -gt 1048576 ]; then  # > 1 Go
    echo "[OK] Espace disponible : $(df -h /srv/uploads | awk 'NR==2 {print $4}')"
else
    echo "[ALERTE] Espace disponible insuffisant"
fi

# Test 3 : écriture possible
test_file="/srv/uploads/.write_test_$$"
if touch "$test_file" 2>/dev/null; then
    rm -f "$test_file"
    echo "[OK] Ecriture possible sur /srv/uploads"
else
    echo "[ERREUR] Impossible d'écrire sur /srv/uploads"
    exit 1
fi

echo "=== Validation réussie ==="
EOF
chmod +x /tmp/validate-storage.sh
bash /tmp/validate-storage.sh


# === 5. Surveillance cron ===

# Créer le script de surveillance
sudo tee /usr/local/bin/disk-monitor.sh << 'SCRIPT'
#!/bin/bash
THRESHOLD=80
PARTITIONS=("/" "/var/data" "/srv/uploads")

for mount in "${PARTITIONS[@]}"; do
    usage=$(df -h "$mount" 2>/dev/null | awk 'NR==2 {gsub(/%/,""); print $5}')
    if [ -n "$usage" ] && [ "$usage" -ge "$THRESHOLD" ]; then
        logger -t disk-monitor \
            "ALERTE: $mount est a ${usage}% (seuil: ${THRESHOLD}%)"
        echo "ALERTE: $mount est a ${usage}%" >&2
    fi
done
SCRIPT
sudo chmod +x /usr/local/bin/disk-monitor.sh

# Ajouter à la crontab système
echo "*/30 * * * * root /usr/local/bin/disk-monitor.sh" \
    | sudo tee /etc/cron.d/disk-monitor

# Vérifier
sudo crontab -l 2>/dev/null || cat /etc/cron.d/disk-monitor
```

---

## Conclusion de la partie

Vous maîtrisez maintenant le cycle complet de gestion d'un système de fichiers
Linux : de la détection du périphérique avec `lsblk`, en passant par sa
préparation, son montage temporaire avec `mount` et son démontage propre avec
`umount`, jusqu'à la configuration permanente dans `/etc/fstab`.

Ces compétences sont directement applicables dans les situations professionnelles
les plus courantes : ajout de capacité de stockage sur un serveur, configuration
de volumes pour une base de données, montage de partages réseau ou gestion des
volumes Docker. Combinées aux outils de diagnostic de la partie précédente,
elles vous donnent une vision complète et opérationnelle de la gestion du
stockage sous Linux.
