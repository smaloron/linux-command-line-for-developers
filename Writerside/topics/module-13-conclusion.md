# Conclusion du Module 13

## Récapitulatif

Ce module vous a guidé à travers les outils essentiels pour
archiver, compresser et transférer des fichiers sur Linux. Ces
compétences sont au coeur du travail quotidien de déploiement et
de maintenance d'applications.

Voici le lien entre les objectifs annoncés et le contenu du module :

- **Créer et extraire des archives tar.gz** : abordé en détail dans
  la Partie 1, section `tar`, avec les options clés `-czvf` / `-xzvf`
  et les patterns d'exclusion via `--exclude`
- **Distinguer les formats de compression** : couvert dans la Partie 1,
  section sur `gzip`, `bzip2`, `xz` et `zip`, avec le diagramme de
  décision pour choisir le bon format
- **Transférer des fichiers avec `scp`** : expliqué dans la Partie 2,
  avec la gestion des clés, ports et chemins distants
- **Synchroniser avec `rsync`** : traité en profondeur dans la
  Partie 2, avec `--delete`, `--dry-run` et `--exclude`
- **Télécharger avec `curl` et `wget`** : présenté dans la Partie 2,
  avec les options de script (`-fsSL`) et le traitement de JSON via
  `jq`
- **Intégrer dans des scripts de sauvegarde et déploiement** : mis
  en pratique dans l'exercice final de la Partie 2 et dans le TP,
  avec deux scripts complets (`backup.sh` et `deploy.sh`)

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande crée une archive compressée en gzip
du répertoire `app/` en excluant le dossier `node_modules/` ?

A. `tar -xzvf app.tar.gz app/ --exclude="node_modules/"`
B. `gzip app/ --exclude="node_modules/"`
C. `tar -czvf app.tar.gz app/ --exclude="app/node_modules"`
D. `tar -cjvf app.tar.gz app/ --exclude="app/node_modules"`

---

**Question 2** : Vous devez synchroniser un répertoire local vers
un serveur distant et supprimer du serveur les fichiers qui n'existent
plus en local. Quelle option `rsync` est indispensable ?

A. `--remove`
B. `--delete`
C. `--purge`
D. `--clean`

---

**Question 3** : Quel est l'effet de `tar -xzvf archive.tar.gz -C
/var/www/` ?

A. Crée une archive dans `/var/www/`
B. Extrait l'archive dans le répertoire `/var/www/`
C. Liste le contenu de l'archive dans `/var/www/`
D. Compresse le répertoire `/var/www/` dans l'archive

---

**Question 4** : Parmi ces affirmations sur `scp`, laquelle est
correcte ?

A. `scp` utilise le port 80 par défaut
B. `scp -P 2222` spécifie un port non standard (majuscule)
C. `scp` ne supporte pas l'authentification par clé SSH
D. `scp -r` copie un fichier en mode rapide

---

**Question 5** : Vous lancez `curl -fsSL https://example.com/install.sh
| bash`. Quelle option de `curl` provoque une erreur si le serveur
retourne un code HTTP 404 ?

A. `-s`
B. `-L`
C. `-S`
D. `-f`

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre archivage et
compression. Peut-on compresser sans archiver ? Archiver sans
compresser ? Donnez un exemple de cas d'usage pour chacune des
deux opérations séparées.

**Question 2** : Quel est le risque d'utiliser `rsync --delete` sans
avoir fait de `--dry-run` au préalable ? Décrivez un scénario où
cette option pourrait causer des dégâts irréversibles.

**Question 3** : Dans un script de déploiement, pourquoi est-il
recommandé de créer une sauvegarde avant de synchroniser avec `rsync
--delete`, même si vous avez fait un dry-run ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`tar -czvf app.tar.gz app/ --exclude="app/node_modules"` est la
bonne réponse. `-c` crée l'archive, `-z` active gzip, `-v` est
verbose, `-f` nomme le fichier. La réponse A utilise `-x` qui
extrait au lieu de créer. La réponse B est incorrecte car `gzip` ne
sait pas archiver un répertoire directement. La réponse D utilise
`-j` qui active bzip2 et non gzip.

#### Réponse 2 : **B**

L'option `--delete` de `rsync` supprime de la destination les
fichiers absents de la source, réalisant ainsi une synchronisation
miroir. Les options `--remove`, `--purge` et `--clean` n'existent
pas dans rsync.

#### Réponse 3 : **B**

`-C /var/www/` spécifie le répertoire d'extraction (change directory).
`tar -xzvf` extrait (`-x`) une archive compressée gzip (`-z`) avec
affichage verbose (`-v`) depuis le fichier (`-f`) spécifié, dans le
répertoire `/var/www/`.

#### Réponse 4 : **B**

`scp -P 2222` avec un P majuscule spécifie le port. C'est un
comportement différent de `ssh -p 2222` (minuscule), ce qui est
une source fréquente d'erreur. `scp` utilise SSH (port 22 par
défaut), supporte les clés SSH, et `-r` signifie récursif (pour
les répertoires).

#### Réponse 5 : **D**

L'option `-f` (fail) provoque un code de retour non nul si le
serveur HTTP retourne un code d'erreur (>= 400). Sans `-f`, `curl`
retourne 0 même sur une erreur 404 ou 500, ce qui peut faire croire
à un succès dans un script. `-s` est silencieux, `-L` suit les
redirections, `-S` affiche les erreurs même en mode silencieux.

---

### Réponses aux questions ouvertes

#### Réponse 1

L'**archivage** consiste à regrouper plusieurs fichiers en un seul,
en préservant la structure et les métadonnées (permissions, dates).
La **compression** réduit la taille d'un fichier en encodant son
contenu plus efficacement.

On peut compresser sans archiver : `gzip rapport.log` compresse
un seul fichier. C'est utile pour réduire la taille d'un log
volumineux avant de le stocker.

On peut archiver sans compresser : `tar -cvf archive.tar repertoire/`
crée une archive non compressée. C'est utile quand la vitesse
prime sur la taille, ou quand les fichiers sont déjà compressés
(images JPEG, vidéos MP4) et ne bénéficieraient pas d'une
compression supplémentaire.

#### Réponse 2

Sans `--dry-run`, `rsync --delete` peut supprimer des fichiers
importants sur le serveur si la source est incorrecte. Exemple
concret : vous synchronisez `./projet/` (répertoire vide ou
différent du projet attendu) vers `/var/www/monapp/`. Rsync va
supprimer tous les fichiers de production pour les remplacer par
le contenu de `./projet/`. Sans backup, la restauration nécessite
de repartir de zéro. La règle d'or : `--dry-run` d'abord, toujours.

#### Réponse 3

Le dry-run montre ce qui va se passer dans l'état actuel du système.
Mais entre le dry-run et l'exécution réelle, il peut s'écouler du
temps, et des fichiers peuvent avoir changé sur le serveur (mises
à jour de configuration en production, fichiers créés par
l'application). De plus, si le déploiement échoue à mi-parcours,
l'application peut se retrouver dans un état incohérent (moitié
ancienne version, moitié nouvelle). La sauvegarde préalable permet
de revenir à l'état précédent en quelques secondes, quelle que soit
la cause de l'échec.

---

## Conclusion du module

### Ce que vous avez appris

Au cours de ce module, vous avez acquis les compétences suivantes :

La maîtrise de `tar` comme outil central d'archivage : créer des
archives avec compression gzip, bzip2 ou xz, extraire partiellement,
exclure des répertoires et patterns, et vérifier l'intégrité d'une
archive.

La compréhension des compromis entre les formats de compression :
`gzip` pour la vitesse, `bzip2` et `xz` pour la compression maximale,
`zip` pour l'interopérabilité. Choisir le bon format selon le contexte
est une compétence que vous utiliserez au quotidien.

L'utilisation de `scp` pour les transferts ponctuels sécurisés et
de `rsync` pour la synchronisation intelligente et incrémentale. Ces
deux outils sont complémentaires : `scp` pour la simplicité, `rsync`
pour la puissance et l'efficacité.

L'intégration de `curl` dans des scripts pour télécharger des
ressources, valider des health checks, et consommer des APIs REST.
La combinaison `curl | jq` est devenue un standard dans les pipelines
modernes.

La construction de scripts de sauvegarde robustes avec rotation, et
de scripts de déploiement qui combinent sauvegarde, synchronisation
et vérification.

### Aller plus loin

Si vous souhaitez approfondir ces sujets, plusieurs pistes s'offrent
à vous. `restic` et `borgbackup` sont des outils de sauvegarde modernes
qui offrent déduplication, chiffrement et gestion des versions bien
plus avancée que `tar`. Pour les déploiements, `Ansible` automatise
ces opérations à grande échelle sur des dizaines de serveurs. Le
format `zstd` (Zstandard) offre une compression très rapide et efficace
que vous rencontrerez de plus en plus dans les distributions Linux
et les outils Docker. Enfin, les systèmes de stockage objet comme
S3 (AWS) ou leur équivalent open-source MinIO sont le standard pour
les sauvegardes cloud à grande échelle.

### Conseils pour la pratique professionnelle

Documentez toujours vos archives : nommez-les avec la date, la
version, l'environnement. Une archive nommée `backup-final-v2.tar.gz`
ne vous dira rien dans six mois. Testez régulièrement vos sauvegardes
en les restaurant dans un environnement de test : une sauvegarde
dont on n'a jamais vérifié la restauration n'est pas une vraie
sauvegarde. Vérifiez toujours les exclusions de votre `tar` ou
`rsync` : les fichiers `.env`, les clés et les credentials ne doivent
jamais finir dans une archive versionnable ou publique. Adoptez le
`--dry-run` comme réflexe systématique avant tout `rsync --delete`.
Et intégrez vos scripts de sauvegarde dans un cron avec une notification
en cas d'échec.

### Ressources complémentaires

- Documentation officielle de `tar` : `man tar` ou
  [www.gnu.org/software/tar/manual/](https://www.gnu.org/software/tar/manual/)
- Page TLDR de rsync : `tldr rsync` ou
  [tldr.sh](https://tldr.sh/) — exemples concrets en un coup d'oeil
- Documentation de `rsync` : `man rsync` — particulièrement les
  sections sur `--filter` et `--link-dest`
- Guide `curl` : [curl.se/docs/manual.html](https://curl.se/docs/manual.html)
- Tutoriel `jq` : [stedolan.github.io/jq/tutorial/](https://stedolan.github.io/jq/tutorial/)
- `restic` (backups modernes) : [restic.net](https://restic.net)

### Mot de fin

Vous maîtrisez maintenant des outils que vous utiliserez tout au
long de votre carrière de développeur. Archiver, compresser,
transférer : ces opérations qui semblaient anodines sont en réalité
au coeur de la fiabilité des systèmes que vous allez construire. La
prochaine fois qu'un serveur sera plein ou qu'un déploiement tournera
mal, vous saurez exactement quoi faire. Continuez à pratiquer, et
n'hésitez pas à automatiser tout ce qui peut l'être : c'est là que
réside la vraie puissance de la ligne de commande.
