# Les pipes et la substitution de commandes

## Introduction

Vous savez maintenant envoyer la sortie d'une commande dans un
fichier. Mais imaginez que vous n'ayez pas besoin de garder ce
fichier intermédiaire — vous voulez simplement passer les données
d'une commande à la suivante, directement, sans escale.

C'est le rôle du **pipe** (tuyau, symbolisé par `|`). Il branche
la sortie standard d'une commande sur l'entrée standard de la
suivante, en temps réel, sans créer de fichier temporaire. Comme
dans une chaîne de montage, chaque commande reçoit les pièces
de la précédente, les transforme, et les passe à la suivante.

Cette partie vous montrera aussi la **substitution de commandes** :
la capacité à capturer la sortie d'une commande et à l'utiliser
comme argument dans une autre commande, ou à la stocker dans une
variable. Ces deux mécanismes — pipes et substitution — sont
probablement les outils que vous utiliserez le plus souvent dans
vos scripts et vos sessions de terminal.

---

### Les pipes

Avez-vous déjà eu à chercher un processus parmi des dizaines
affichés par `ps aux` ? Ou à filtrer des fichiers parmi une longue
liste ? Sans pipe, vous devriez d'abord capturer la sortie dans un
fichier, puis chercher dedans. Avec un pipe, c'est une seule
commande.

La syntaxe est simple : `commande1 | commande2`. La sortie `stdout`
de `commande1` devient le `stdin` de `commande2`.

```bash
# Chercher un processus node parmi tous les processus
ps aux | grep node

# Compter le nombre de fichiers .js dans le répertoire courant
ls *.js | wc -l

# Afficher les 10 premières lignes d'un log filtré
cat access.log | grep "404" | head -10
```

```mermaid
graph LR
    cmd1["commande1\n(stdout)"] -->|pipe| cmd2["commande2\n(stdin → stdout)"] -->|pipe| cmd3["commande3\n(stdin → stdout)"]
    cmd3 --> ecran["Écran"]
```

On peut enchaîner autant de pipes que nécessaire. Chaque commande
est un maillon de la chaîne. Le shell crée automatiquement les
connexions entre elles et les exécute en parallèle — ce n'est pas
séquentiel. Pendant que `grep` filtre, `cat` continue de lire,
ce qui rend les pipelines très efficaces même sur de gros volumes.

```bash
# Pipeline classique d'analyse de logs
# Étape 1 : lire le fichier
# Étape 2 : extraire les lignes 404
# Étape 3 : extraire l'adresse IP (1er champ)
# Étape 4 : trier les IP
# Étape 5 : compter les occurrences groupées
# Étape 6 : trier par fréquence décroissante
# Étape 7 : afficher les 10 premières
cat access.log \
    | grep "404" \
    | awk '{print $1}' \
    | sort \
    | uniq -c \
    | sort -rn \
    | head -10
```

Le caractère `\` en fin de ligne permet de continuer la commande
sur la ligne suivante pour améliorer la lisibilité.

<note>
Le pipe redirige uniquement `stdout`, pas `stderr`. Si vous voulez
qu'une commande transmette aussi ses erreurs au pipe suivant, vous
devez d'abord fusionner les deux flux : `commande 2>&1 | suite`.
</note>

#### Exemple pratique {id="exemple-pratique-1-pipe"}

Voici un pipeline complet pour analyser un fichier CSV et extraire
des statistiques :

```bash
# Fichier data.csv avec colonnes : nom,ville,score
# Extraire les utilisateurs de Paris, trier par score décroissant
# et afficher uniquement nom et score
cat data.csv \
    | grep "Paris" \
    | cut -d',' -f1,3 \
    | sort -t',' -k2 -rn \
    | head -5
```

Ou encore, pour surveiller un serveur web en temps réel :

```bash
# Suivre les logs et afficher uniquement les erreurs 5xx
tail -f /var/log/nginx/access.log | grep " 5[0-9][0-9] "
```

#### Exercice 1

Vous avez un fichier `serveurs.txt` contenant une liste de noms de
serveurs, un par ligne, avec parfois des doublons et des lignes
vides. Écrivez un pipeline qui : lit le fichier, supprime les lignes
vides, trie les noms, supprime les doublons, et affiche le résultat
avec le nombre total de serveurs uniques.

##### Correction exercice 1 {collapsible="true"}

```bash
cat serveurs.txt \
    | grep -v "^$" \
    | sort \
    | uniq \
    | tee serveurs_uniques.txt \
    | wc -l
```

Décomposition :
- `grep -v "^$"` : supprime les lignes vides (`^$` = ligne dont le
  début est immédiatement suivi de la fin)
- `sort` : trie les noms alphabétiquement (nécessaire avant `uniq`)
- `uniq` : supprime les doublons **consécutifs** (d'où l'importance
  du `sort` avant)
- `tee serveurs_uniques.txt` : affiche ET enregistre dans un fichier
  (nous verrons `tee` en détail dans la partie suivante)
- `wc -l` : compte le nombre de lignes = nombre de serveurs uniques

Alternative sans `tee` si on ne veut que le compte :

```bash
grep -v "^$" serveurs.txt | sort | uniq | wc -l
```

---

### Les pipelines CDA courants

Au-delà des exemples simples, voici des pipelines que vous
rencontrerez ou écrirez fréquemment dans un contexte professionnel.

**Analyser des API REST avec curl et jq :**

```bash
# Récupérer et formater la réponse JSON d'une API
curl -s https://api.example.com/users \
    | jq '.[] | {id: .id, email: .email}' \
    | head -20

# Compter les utilisateurs actifs
curl -s https://api.example.com/users \
    | jq '[.[] | select(.active == true)] | length'
```

**Surveiller les processus :**

```bash
# Trouver le processus qui consomme le plus de mémoire
ps aux \
    | sort -k4 -rn \
    | head -5 \
    | awk '{print $11, $4"%"}'

# Trouver les processus d'une application
ps aux | grep -v grep | grep "node"
```

**Traiter des fichiers de configuration :**

```bash
# Lister toutes les directives ServerName dans les configs Nginx
grep -r "server_name" /etc/nginx/sites-enabled/ \
    | awk '{print $2}' \
    | sort -u
```

#### Exercice 2

En vous basant sur le fichier `/etc/passwd`, construisez un pipeline
qui liste uniquement les utilisateurs dont le shell est `/bin/bash`,
affiche leurs noms d'utilisateur (premier champ), et trie la liste
alphabétiquement. Le fichier `/etc/passwd` utilise `:` comme
séparateur.

##### Correction exercice 2 {collapsible="true"}

```bash
cat /etc/passwd \
    | grep "/bin/bash$" \
    | cut -d: -f1 \
    | sort
```

Décomposition :
- `grep "/bin/bash$"` : filtre les lignes qui se terminent par
  `/bin/bash` (le `$` ancre la fin de ligne)
- `cut -d: -f1` : extrait le premier champ (nom d'utilisateur) en
  utilisant `:` comme délimiteur
- `sort` : trie alphabétiquement

Version avec `awk` pour le même résultat :

```bash
awk -F: '$7 == "/bin/bash" {print $1}' /etc/passwd | sort
```

---

### La substitution de commandes

Vous maîtrisez le pipe pour enchaîner des commandes en flux. Mais
comment utiliser la **sortie** d'une commande comme **argument**
d'une autre ? Ou la stocker dans une variable de script ?

La substitution de commandes répond à ce besoin. La syntaxe est
`$(commande)` : le shell exécute la commande entre parenthèses et
remplace l'ensemble `$(...)` par sa sortie.

```bash
# Stocker la date dans une variable
date_du_jour=$(date +%Y-%m-%d)
echo "Aujourd'hui : $date_du_jour"

# Créer un répertoire avec la date dans le nom
mkdir "backup-$(date +%Y%m%d)"

# Compter les fichiers et utiliser le résultat dans un message
nb_fichiers=$(ls *.log | wc -l)
echo "Il y a $nb_fichiers fichiers de logs."

# Utiliser la sortie d'une commande comme argument
kill $(pgrep -f "node server.js")
```

```mermaid
graph TB
    shell["Shell"] -->|"exécute"| cmd_interne["$(commande)"]
    cmd_interne -->|"sortie capturée"| shell
    shell -->|"substitution dans"| cmd_principale["Commande principale"]
```

La substitution de commandes est partout dans les scripts de
déploiement et d'automatisation. Elle permet de construire des
commandes dynamiques en fonction de l'état du système.

```bash
# Obtenir l'ID du dernier conteneur Docker lancé
dernier_container=$(docker ps -q | head -1)
docker logs $dernier_container

# Trouver la version de Node.js installée
node_version=$(node --version)
echo "Node.js version : $node_version"

# Vérifier si un port est utilisé
pid_sur_port=$(lsof -ti :3000)
if [ -n "$pid_sur_port" ]; then
    echo "Le port 3000 est utilisé par le PID $pid_sur_port"
fi
```

<note>
Il existe une ancienne syntaxe avec des backticks : `` `commande` ``.
Elle est équivalente mais moins recommandée car moins lisible et
difficile à imbriquer. Préférez toujours `$(commande)`.
</note>

#### Exemple pratique {id="exemple-pratique-2-subst"}

Un script de déploiement qui nomme ses archives automatiquement :

```bash
#!/bin/bash
# Script de sauvegarde avec horodatage automatique

app_name="monapp"
backup_dir="/var/backups"
timestamp=$(date +%Y%m%d_%H%M%S)
nb_fichiers=$(find /var/www/${app_name} -type f | wc -l)

echo "Sauvegarde de $nb_fichiers fichiers..."

tar -czf "${backup_dir}/${app_name}_${timestamp}.tar.gz" \
    /var/www/${app_name}

echo "Archive créée : ${app_name}_${timestamp}.tar.gz"

# Nettoyer les archives de plus de 30 jours
anciennes=$(find ${backup_dir} -name "*.tar.gz" -mtime +30 | wc -l)
find ${backup_dir} -name "*.tar.gz" -mtime +30 -delete
echo "$anciennes anciennes archives supprimées."
```

#### Exercice 3

Écrivez une commande qui affiche le message :
`"Il y a X utilisateurs avec un shell bash sur ce système."`
où X est calculé dynamiquement en comptant les lignes correspondantes
dans `/etc/passwd`.

##### Correction exercice 3 {collapsible="true"}

```bash
nb=$(grep -c "/bin/bash" /etc/passwd)
echo "Il y a $nb utilisateurs avec un shell bash sur ce système."
```

Variante en une seule ligne avec substitution inline :

```bash
echo "Il y a $(grep -c '/bin/bash' /etc/passwd) \
utilisateurs avec un shell bash sur ce système."
```

Note : `grep -c` est un raccourci pour `grep | wc -l`. Il retourne
directement le nombre de lignes correspondantes, ce qui simplifie
la substitution.

---

## Exercice final

Vous travaillez sur un serveur d'application. Vous devez créer un
**script de diagnostic** qui, sans fichier intermédiaire et sans
intervention manuelle, produit un rapport complet en une seule
exécution.

Le script doit afficher les informations suivantes, entièrement
calculées par substitution de commandes et pipelines :

1. La date et l'heure actuelles
2. Le nombre de processus actuellement en cours d'exécution
3. Les 3 processus qui consomment le plus de mémoire (nom et %)
4. Le nombre de connexions réseau actives sur le port 80 et sur le
   port 443
5. L'espace disque disponible sur la partition racine `/`

Le tout doit être formaté lisiblement avec des titres de section,
en utilisant uniquement des pipes et des substitutions de commandes.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# Script de diagnostic système

echo "====================================="
echo "  RAPPORT DE DIAGNOSTIC SYSTÈME"
echo "====================================="
echo ""

# 1. Date et heure
echo "--- Date et heure ---"
echo "$(date '+%d/%m/%Y à %H:%M:%S')"
echo ""

# 2. Nombre de processus
echo "--- Processus ---"
nb_processus=$(ps aux | tail -n +2 | wc -l)
echo "Processus actifs : $nb_processus"
echo ""

# 3. Top 3 consommateurs de mémoire
echo "--- Top 3 consommateurs de mémoire ---"
ps aux \
    | tail -n +2 \
    | sort -k4 -rn \
    | head -3 \
    | awk '{printf "%-30s %s%%\n", $11, $4}'
echo ""

# 4. Connexions réseau
echo "--- Connexions réseau ---"
nb_port80=$(ss -tn | grep ":80 " | wc -l)
nb_port443=$(ss -tn | grep ":443 " | wc -l)
echo "Port 80  (HTTP)  : $nb_port80 connexion(s)"
echo "Port 443 (HTTPS) : $nb_port443 connexion(s)"
echo ""

# 5. Espace disque
echo "--- Espace disque ---"
df -h / | tail -1 | awk '{
    printf "Total : %s | Utilisé : %s | Libre : %s (%s)\n",
    $2, $3, $4, $5
}'
echo ""
echo "====================================="
```

Points remarquables de cette correction :
- `tail -n +2` supprime la ligne d'en-tête de `ps aux`
- `awk '{printf ...}'` permet un formatage précis de la sortie
- Chaque section est indépendante et utilise soit un pipe, soit
  une substitution, soit les deux

---

## Conclusion de la partie

Le pipe est l'outil le plus caractéristique de la philosophie Unix :
assembler des briques simples pour résoudre des problèmes complexes.
Vous savez maintenant construire des pipelines de traitement de
données à plusieurs étapes, filtrer, trier, compter et formater
en quelques caractères.

La substitution de commandes complète cette boîte à outils en vous
permettant de capturer dynamiquement n'importe quelle valeur
calculée par le shell pour l'injecter dans vos scripts. Ces deux
mécanismes forment le socle des scripts d'automatisation que vous
écrirez tout au long de votre carrière.

Dans la partie suivante, vous découvrirez comment contrôler
l'enchaînement des commandes selon leur succès ou leur échec, et
comment exploiter deux outils complémentaires, `xargs` et `tee`,
pour pousser encore plus loin la puissance de vos pipelines.
