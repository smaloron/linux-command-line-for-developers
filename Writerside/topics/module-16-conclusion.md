# Conclusion du module 16

Dans ce module, vous avez abordé la gestion du stockage et de l'espace disque
sous Linux — une compétence souvent sous-estimée jusqu'au premier incident de
production. Voici un retour sur les deux parties et le TP qui composent
ce module.

**La partie 1** vous a donné les réflexes du diagnostic : `df -h` pour évaluer
l'état global des partitions, `du` pour descendre progressivement vers les
répertoires problématiques, `ncdu` pour une exploration interactive rapide, et
`lsblk` pour comprendre l'organisation physique des disques. Ce sont les
commandes que vous taperez en premier lors de tout incident lié au stockage.

**La partie 2** vous a appris à agir sur les systèmes de fichiers : monter
et démonter des partitions avec `mount` et `umount`, configurer des montages
permanents via `/etc/fstab`, et préparer un nouveau disque depuis zéro. Ces
compétences sont indispensables pour étendre la capacité d'un serveur, gérer
des volumes Docker ou configurer des partages réseau.

**Le TP** vous a mis en situation réelle d'incident : disque saturé, services
en erreur, délai d'intervention court. Vous avez dû combiner diagnostic,
libération d'urgence, configuration d'un nouveau volume et mise en place de
mesures préventives. C'est exactement le type de situation que vous
rencontrerez en entreprise.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Sur un serveur, `df -h` affiche `/var` à 100 % alors que
`du -sh /var/*` ne totalise que 15 Go pour une partition de 30 Go.
Quelle est la cause la plus probable ?

A. Les fichiers ont été supprimés mais des processus les utilisent encore
B. Le système de fichiers est corrompu et doit être réparé avec fsck
C. Il y a des doublons cachés dans les répertoires système
D. La commande du ne lit pas les mêmes données que df

**Question 2** : Vous voulez monter automatiquement une partition ext4
(UUID : abc-123) sur `/srv/data` à chaque démarrage. Quelle ligne ajouter
dans `/etc/fstab` ?

A. `/dev/sdb1  /srv/data  ext4  defaults  0  2`
B. `UUID=abc-123  /srv/data  ext4  defaults  0  2`
C. `UUID=abc-123  /srv/data  ext4  defaults  0  0`
D. `abc-123  /srv/data  ext4  auto  1  2`

**Question 3** : Quelle commande affiche la taille du répertoire
`/var/log` en format lisible par un humain ?

A. `ls -lah /var/log`
B. `du -s /var/log`
C. `df -h /var/log`
D. `du -sh /var/log`

**Question 4** : Un collègue a supprimé un fichier de log de 20 Go avec `rm`,
mais `df -h` montre que l'espace n'a pas été libéré. Que s'est-il passé ?

A. Le fichier a été déplacé dans la corbeille système
B. Un processus a encore le fichier ouvert ; l'espace est libéré
   à la fermeture du processus
C. La commande rm nécessite l'option -f pour libérer l'espace immédiatement
D. Le système de fichiers doit être démonté et remonté pour actualiser l'espace

**Question 5** : Vous devez monter un partage NFS dans `/etc/fstab` de façon
à ce que le système démarre même si le serveur NFS est inaccessible.
Quelle option est indispensable ?

A. `async`
B. `noexec`
C. `nofail`
D. `ro`

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre `df` et `du`. Pourquoi
peut-il y avoir une divergence importante entre leurs résultats ?

**Question 2** : Pourquoi est-il dangereux de supprimer un fichier de log
alors qu'une application y écrit activement ? Quelle est la bonne alternative ?

**Question 3** : Vous devez ajouter un disque de 1 To sur un serveur de
production et le rendre disponible sur `/srv/media`. Décrivez les grandes
étapes de l'opération, de la détection du disque à la validation du montage.

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **A**

Quand un fichier est supprimé mais qu'un processus le tient encore ouvert,
le système de fichiers libère l'entrée dans le répertoire mais conserve
l'inode et les blocs de données jusqu'à ce que tous les descripteurs de
fichier soient fermés. `df` voit les blocs comme occupés, `du` ne voit plus
le fichier car il n'est plus dans l'arborescence. La solution est de
redémarrer ou d'envoyer un signal de rechargement au processus concerné.

#### Réponse 2 : **B**

L'UUID est préférable au chemin `/dev/sdb1` car il est stable même si
l'ordre des disques change. Le champ `pass` à `2` (et non `0`) indique
que `fsck` vérifiera cette partition au démarrage après la partition racine,
ce qui est la bonne pratique pour les partitions de données. La réponse A
utilise le chemin instable, C met `pass` à `0` (pas de vérification), D
utilise un format incorrect.

#### Réponse 3 : **D**

`du -sh /var/log` calcule l'espace réellement occupé par le répertoire
et son contenu (`-s` : summarize, `-h` : human-readable). La réponse A
liste le contenu sans calculer la taille totale. La réponse B (`-s` sans
`-h`) donne le résultat en blocs illisibles. La réponse C donne l'espace
disponible sur la partition qui contient `/var/log`, pas la taille du
répertoire lui-même.

#### Réponse 4 : **B**

Sous Linux, un fichier supprimé avec `rm` n'est réellement effacé que
quand tous les descripteurs de fichier ouverts sur cet inode sont fermés.
Tant qu'un processus écrit dans le fichier, les blocs restent alloués.
La commande `lsof | grep deleted` permet de trouver ces fichiers et les
processus qui les retiennent. Redémarrer le processus libère l'espace.

#### Réponse 5 : **C**

L'option `nofail` indique au système de démarrage de continuer même si ce
montage échoue, évitant un blocage au démarrage si le serveur NFS est
indisponible. En complément, l'option `_netdev` est recommandée pour les
montages réseau, car elle indique que le montage nécessite que le réseau
soit opérationnel.

---

### Réponses aux questions ouvertes

#### Réponse 1

`df` (Disk Free) interroge le système de fichiers directement pour obtenir
les statistiques de blocs alloués et libres. `du` (Disk Usage) parcourt
l'arborescence et additionne la taille des fichiers qu'il rencontre.

Une divergence peut survenir dans deux situations principales. D'abord,
les fichiers supprimés mais toujours ouverts par un processus : `du` ne
les voit plus (ils n'ont plus d'entrée dans l'arborescence), mais `df`
les compte toujours comme occupés car l'inode est encore actif. Ensuite,
les fichiers dans des répertoires inaccessibles (`Permission denied`) :
`du` les ignore silencieusement (avec `2>/dev/null`), mais `df` les
comptabilise.

#### Réponse 2

Quand une application ouvre un fichier pour y écrire, elle obtient un
descripteur de fichier lié à l'inode du fichier. Si on supprime le fichier
avec `rm`, l'entrée dans le répertoire disparaît, mais l'inode et les blocs
restent alloués tant que le descripteur est ouvert. L'espace n'est donc
pas libéré. Pire : l'application continue d'écrire des données qui ne seront
jamais récupérables, car le fichier n'est plus accessible par son nom.

La bonne alternative est de tronquer le fichier avec `truncate -s 0 fichier`
ou `> fichier`. Le fichier est vidé (taille 0) mais reste accessible via son
inode, et le processus continue d'y écrire normalement.

#### Réponse 3

Les grandes étapes sont les suivantes. Vérifier la détection du disque avec
`lsblk` et `sudo fdisk -l`. Créer une table de partitions GPT et une
partition avec `parted` ou `fdisk`. Formater la partition avec un système
de fichiers adapté (`sudo mkfs.ext4 -L media /dev/sdX1`). Créer le point
de montage (`sudo mkdir -p /srv/media`). Tester le montage temporairement
(`sudo mount /dev/sdX1 /srv/media`). Récupérer l'UUID (`sudo blkid`) et
l'ajouter dans `/etc/fstab`. Valider avec `sudo umount /srv/media && sudo
mount -a`. Vérifier avec `df -h /srv/media` et un test d'écriture.

---

## Conclusion du module

### Ce que vous avez appris

Ce module vous a donné une vision opérationnelle complète de la gestion du
stockage sous Linux. Vous savez maintenant lire l'état d'un système avec
`df` et `du`, explorer interactivement avec `ncdu`, comprendre l'organisation
physique des disques avec `lsblk`, et agir concrètement avec `mount`,
`umount` et `/etc/fstab`.

Les objectifs annoncés en introduction sont désormais atteints : vous êtes
capable d'analyser l'occupation d'un serveur, d'identifier les répertoires
problématiques, de configurer de nouveaux volumes de stockage, d'écrire des
scripts de surveillance et de résoudre un incident de disque plein.

Ce qui rend ces compétences particulièrement précieuses, c'est qu'elles
s'appliquent directement dans les contextes professionnels du CDA : déploiement
d'applications, gestion des logs, configuration des volumes Docker, maintenance
des serveurs. Elles sont aussi transposables au cloud, où les volumes EBS
d'AWS ou les disques persistants de GCP suivent les mêmes principes.

### Aller plus loin

Plusieurs sujets complémentaires méritent votre exploration : LVM (Logical
Volume Manager), qui permet de redimensionner des volumes à chaud sans
interruption de service ; les snapshots avec `btrfs` ou LVM, qui permettent
des points de restauration instantanés ; `logrotate` en profondeur, avec ses
nombreuses options de configuration ; et la surveillance de l'espace disque
dans un outil comme Prometheus avec Grafana pour une vision historique.

### Conseils pour la pratique professionnelle

En production, automatisez la surveillance dès le premier jour. Ne comptez
pas sur votre vigilance manuelle pour détecter un disque qui se remplit
lentement. Configurez des alertes à 80 % et des alertes critiques à 90 %,
et assurez-vous que quelqu'un les reçoit réellement. Configurez `logrotate`
pour tous vos fichiers de logs applicatifs avant la mise en production,
pas après le premier incident. Et documentez l'organisation du stockage de
chaque serveur : les futurs administrateurs vous remercieront.

### Ressources complémentaires

- Documentation Ubuntu sur le stockage : [help.ubuntu.com](https://help.ubuntu.com/community/DiskSpace)
- Référence logrotate : `man logrotate` et [linux.die.net/man/8/logrotate](https://linux.die.net/man/8/logrotate)
- Guide LVM sur Red Hat : [access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_logical_volumes](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_logical_volumes)
- Aide-mémoire `fstab` : [wiki.archlinux.org/title/Fstab](https://wiki.archlinux.org/title/Fstab) (très complet et bien documenté)
- Présentation interactive de `ncdu` : [dev.yorhel.nl/ncdu](https://dev.yorhel.nl/ncdu)

### Mot de fin

La gestion du stockage est l'une de ces compétences discrètes qui ne se
voient que quand elles manquent. Maîtriser ces outils, c'est être capable
de garder la tête froide lors d'un incident de production et de trouver
rapidement la solution — une qualité que vos futurs employeurs sauront
reconnaître.
