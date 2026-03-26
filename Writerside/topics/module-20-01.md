# Atelier 1 — Navigation et manipulation de fichiers

## Introduction

Vous venez d'être embauché comme développeur junior dans une PME qui développe
des logiciels de gestion. Votre premier jour, on vous remet l'accès à un
serveur de développement partagé. La personne qui occupait votre poste avant
vous a laissé un répertoire de projet dans un état catastrophique : des
fichiers éparpillés, des doublons, des noms incohérents, et personne ne sait
exactement ce qui est utile ou non.

Votre tech lead vous confie une mission simple mais concrète : "Mets de
l'ordre dans ce répertoire, crée une structure propre, et retrouve les fichiers
importants perdus dans la masse."

Cet atelier vous place dans cette situation. Vous allez constituer une
arborescence de projet réaliste, la désorganiser volontairement, puis utiliser
les commandes de navigation, de recherche et de manipulation pour la remettre
en ordre. L'objectif n'est pas la vitesse, mais la précision et la méthode.

### Objectifs de l'atelier

- Créer et naviguer dans une arborescence de projet complexe
- Rechercher des fichiers selon différents critères avec `find`
- Copier, déplacer et renommer des fichiers en masse avec le globbing
- Utiliser les liens symboliques dans un contexte concret
- Appliquer une démarche méthodique face à un environnement désordonné

### Durée estimée

90 minutes

### Prérequis techniques

- Maîtrise des modules 2 (Navigation) et 3 (Gestion des fichiers)
- Un terminal Linux disponible (machine locale, WSL 2, ou machine virtuelle)

---

## Étape 1 : Construire l'environnement de départ

### 1.1 Créer la structure de travail

Commencez par créer un répertoire de travail isolé dans votre répertoire
personnel. Tout l'atelier se déroulera à l'intérieur.

```bash
mkdir -p ~/atelier-01
cd ~/atelier-01
```

Créez ensuite la structure de projet désorganisée que vous allez devoir
corriger. Exécutez le bloc de commandes suivant en une seule fois :

```bash
# Création de la structure chaotique
mkdir -p projets/appli_ventes/{src,tests,build,old}
mkdir -p projets/appli_ventes/src/{controllers,models,views,utils}
mkdir -p projets/appli_ventes/old/backup_2022
mkdir -p projets/appli_rh
mkdir -p archives/2022/{janvier,fevrier,mars}
mkdir -p archives/2023/{janvier,fevrier}
mkdir -p tmp_files
mkdir -p docs

# Fichiers sources
touch projets/appli_ventes/src/controllers/user_controller.js
touch projets/appli_ventes/src/controllers/product_controller.js
touch projets/appli_ventes/src/controllers/order_controller.js
touch projets/appli_ventes/src/models/User.js
touch projets/appli_ventes/src/models/Product.js
touch projets/appli_ventes/src/models/Order.js
touch projets/appli_ventes/src/views/dashboard.html
touch projets/appli_ventes/src/views/login.html
touch projets/appli_ventes/src/utils/helpers.js
touch projets/appli_ventes/src/utils/validators.js
touch projets/appli_ventes/src/index.js
touch projets/appli_ventes/package.json

# Fichiers de tests
touch projets/appli_ventes/tests/user_controller.test.js
touch projets/appli_ventes/tests/product_controller.test.js

# Anciens fichiers abandonnés dans old/
touch projets/appli_ventes/old/backup_2022/user_controller_OLD.js
touch projets/appli_ventes/old/backup_2022/index_v1.js
touch projets/appli_ventes/old/config_backup.json

# Fichiers éparpillés au mauvais endroit
touch projets/appli_ventes/README.md
touch projets/appli_ventes/build/app.min.js
touch projets/appli_ventes/build/styles.min.css

# Fichiers temporaires qui ne devraient pas être là
touch projets/appli_ventes/src/utils/test_temp.js
touch projets/appli_ventes/src/models/Model_COPIE.js
touch tmp_files/notes_reunion.txt
touch tmp_files/todo.txt
touch tmp_files/script_test.sh

# Logs dispersés
touch archives/2022/janvier/access.log
touch archives/2022/fevrier/access.log
touch archives/2022/mars/access.log
touch archives/2023/janvier/access.log
touch archives/2023/fevrier/access.log

# Fichiers de configuration éparpillés
touch projets/appli_ventes/.env.example
touch projets/appli_ventes/config.json
touch docs/spec_technique.md
touch docs/guide_deploiement.md
```

### 1.2 Vérifier la structure créée

Avant d'intervenir, prenez le temps d'observer l'état des lieux.

```bash
# Observer l'arborescence complète
tree ~/atelier-01
```

Si `tree` n'est pas installé :

```bash
find ~/atelier-01 -type f | sort
```

Notez mentalement (ou sur papier) ce qui semble désordonné avant de continuer.

---

## Étape 2 : Explorer et diagnostiquer

### 2.1 Compter les fichiers par type

Avant de réorganiser, vous devez comprendre ce que vous avez. Répondez aux
questions suivantes en utilisant uniquement des commandes `find` :

**Question 1** : Combien de fichiers `.js` contient le répertoire `projets` ?

```bash
find ~/atelier-01/projets -name "*.js" -type f | wc -l
```

**Question 2** : Combien de fichiers `.log` sont présents dans les archives ?

```bash
find ~/atelier-01/archives -name "*.log" -type f | wc -l
```

**Question 3** : Y a-t-il des fichiers qui contiennent "_OLD" ou "_COPIE"
dans leur nom ? Ce sont des candidats à la suppression.

```bash
find ~/atelier-01 -type f \( \
    -name "*_OLD*" -o -name "*_COPIE*" \
\)
```

**Question 4** : Quels fichiers se trouvent directement dans `tmp_files` ?

```bash
find ~/atelier-01/tmp_files -maxdepth 1 -type f
```

### 2.2 Identifier les fichiers récents

Dans un vrai projet, on veut savoir quels fichiers ont été modifiés
récemment pour distinguer le travail en cours des archives mortes.

```bash
# Fichiers modifiés dans la dernière minute (nos fichiers touch)
find ~/atelier-01 -type f -mmin -1
```

<note>
Dans un contexte réel, vous utiliseriez `-mtime -7` pour les 7 derniers
jours, ou `-newer fichier_reference` pour trouver les fichiers plus récents
qu'un fichier de référence connu.
</note>

---

## Étape 3 : Réorganiser la structure

Vous allez maintenant créer la structure cible propre, puis y déplacer les
fichiers un par un (ou en masse). Voici la structure à atteindre :

```
~/atelier-01/
├── projets/
│   └── appli_ventes/
│       ├── src/
│       │   ├── controllers/
│       │   ├── models/
│       │   ├── views/
│       │   └── utils/
│       ├── tests/
│       ├── docs/
│       ├── config/
│       ├── .env.example
│       ├── package.json
│       └── README.md
├── archives/
│   ├── 2022/
│   └── 2023/
└── corbeille/
```

### 3.1 Créer les nouveaux répertoires

```bash
mkdir -p ~/atelier-01/projets/appli_ventes/docs
mkdir -p ~/atelier-01/projets/appli_ventes/config
mkdir -p ~/atelier-01/corbeille
```

### 3.2 Déplacer les fichiers de documentation

```bash
# Déplacer la doc dans le projet
mv ~/atelier-01/docs/spec_technique.md \
    ~/atelier-01/projets/appli_ventes/docs/
mv ~/atelier-01/docs/guide_deploiement.md \
    ~/atelier-01/projets/appli_ventes/docs/

# Déplacer la config
mv ~/atelier-01/projets/appli_ventes/config.json \
    ~/atelier-01/projets/appli_ventes/config/
```

### 3.3 Envoyer les fichiers douteux à la corbeille

Ne supprimez jamais directement des fichiers suspects sur un vrai serveur.
Envoyez-les dans un répertoire de quarantaine d'abord.

```bash
# Déplacer les fichiers _OLD et _COPIE
find ~/atelier-01/projets -type f \
    \( -name "*_OLD*" -o -name "*_COPIE*" \) \
    -exec mv {} ~/atelier-01/corbeille/ \;

# Déplacer les temporaires
mv ~/atelier-01/projets/appli_ventes/src/utils/test_temp.js \
    ~/atelier-01/corbeille/

# Déplacer le répertoire old complet
mv ~/atelier-01/projets/appli_ventes/old \
    ~/atelier-01/corbeille/old_backup
```

### 3.4 Renommer les fichiers de tests

La convention dans ce projet est que les fichiers de tests portent
le nom du fichier testé avec le suffixe `.test.js`. Vérifiez et
renommez si nécessaire.

```bash
# Vérifier les tests existants
ls ~/atelier-01/projets/appli_ventes/tests/

# Les noms sont corrects, rien à faire ici.
# En cas de renommage en masse, on utiliserait :
# for f in tests/*.spec.js; do mv "$f" "${f/.spec./.test.}"; done
```

---

## Étape 4 : Créer des liens symboliques

### 4.1 Lien vers la configuration partagée

Dans un projet réel avec plusieurs applications, un fichier de configuration
commun est souvent partagé. Plutôt que de dupliquer, on utilise un lien
symbolique.

Créez une "config partagée" dans le répertoire racine, puis liez-la
dans le projet :

```bash
# Créer un fichier de config partagée
echo '{"env": "development", "debug": true}' \
    > ~/atelier-01/shared_config.json

# Créer le lien dans le projet
ln -s ~/atelier-01/shared_config.json \
    ~/atelier-01/projets/appli_ventes/config/shared.json

# Vérifier le lien
ls -la ~/atelier-01/projets/appli_ventes/config/
```

Vous devez voir une ligne du type :
`shared.json -> /home/user/atelier-01/shared_config.json`

### 4.2 Comprendre la différence lien symbolique / lien physique

Créez un fichier test pour observer le comportement :

```bash
# Créer un fichier source
echo "contenu original" > ~/atelier-01/fichier_source.txt

# Créer un lien symbolique
ln -s ~/atelier-01/fichier_source.txt \
    ~/atelier-01/lien_symbolique.txt

# Créer un lien physique
ln ~/atelier-01/fichier_source.txt \
    ~/atelier-01/lien_physique.txt

# Observer les inodes
ls -lai ~/atelier-01/fichier_source.txt \
    ~/atelier-01/lien_symbolique.txt \
    ~/atelier-01/lien_physique.txt
```

<note>
Le lien physique et le fichier source partagent le **même inode** (même
numéro dans la première colonne). Le lien symbolique a son propre inode
et pointe simplement vers un chemin.
</note>

Supprimez maintenant le fichier source et observez le comportement :

```bash
rm ~/atelier-01/fichier_source.txt

# Le lien physique fonctionne encore
cat ~/atelier-01/lien_physique.txt

# Le lien symbolique est cassé (dangling symlink)
cat ~/atelier-01/lien_symbolique.txt
# Erreur : No such file or directory
```

---

## Étape 5 : Vérification et nettoyage final

### 5.1 Vérifier la structure finale

```bash
tree ~/atelier-01/projets
```

La structure `appli_ventes` doit être propre, sans fichiers parasites.

### 5.2 Rechercher des anomalies résiduelles

```bash
# Y a-t-il encore des fichiers temporaires dans src/ ?
find ~/atelier-01/projets -name "*temp*" \
    -o -name "*tmp*" \
    -o -name "*.bak"

# Y a-t-il des répertoires vides à supprimer ?
find ~/atelier-01/projets -type d -empty
```

Supprimez les répertoires vides inutiles :

```bash
find ~/atelier-01/projets -type d -empty -delete
```

### 5.3 Bilan de l'atelier

Vérifiez que vous êtes capable de répondre à ces questions sans regarder
les corrections :

- Quelle commande utiliseriez-vous pour trouver tous les fichiers `.json`
  modifiés dans les 30 derniers jours sous `/etc` ?
- Comment déplaceriez-vous en une seule commande tous les fichiers `.log`
  d'un répertoire vers un répertoire d'archives ?
- Quelle est la différence de comportement entre un lien symbolique et un
  lien physique quand le fichier source est supprimé ?

## Correction de l'atelier {collapsible="true"}

### Réponses aux questions de bilan

**Fichiers `.json` récents sous `/etc`** :

```bash
find /etc -name "*.json" -type f -mtime -30
```

**Déplacer tous les `.log` en une commande** :

```bash
find /var/log/appli -name "*.log" -exec mv {} /var/log/archives/ \;
# Ou avec xargs pour de meilleures performances sur un grand volume :
find /var/log/appli -name "*.log" | xargs -I {} mv {} /var/log/archives/
```

**Lien symbolique vs lien physique après suppression de la source** :

Le lien physique continue de fonctionner car il partage le même inode que
le fichier source. Tant qu'au moins un lien physique existe, les données
restent accessibles. Le lien symbolique devient "cassé" (dangling symlink)
car il pointait vers un chemin qui n'existe plus.

## Conclusion de l'atelier

Vous avez parcouru les opérations fondamentales qu'un développeur réalise
régulièrement sur un serveur : explorer un répertoire inconnu, localiser des
fichiers par critères multiples, réorganiser méthodiquement une arborescence,
et créer des liens pour éviter la duplication de fichiers.

La commande `find` est l'un des outils les plus puissants de la ligne de
commande. Combinée à `-exec` ou à `xargs`, elle permet de réaliser des
opérations en masse sur des centaines de fichiers en une seule commande.
Prenez l'habitude de l'utiliser : elle vous fera gagner un temps considérable
face à des situations réelles.
