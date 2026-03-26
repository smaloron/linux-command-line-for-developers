# Partie 2 — Structures de contrôle et boucles

## Introduction

Un script qui exécute toujours les mêmes commandes dans le même
ordre, sans jamais s'adapter à la situation, n'est pas bien plus
utile qu'un alias. Ce qui rend un script vraiment puissant, c'est
sa capacité à prendre des décisions : "si cette condition est
vraie, fais ceci ; sinon, fais cela". Et sa capacité à répéter
une action sur une collection de données, qu'il y ait dix
éléments ou dix mille.

Pensez à un agent de sécurité à l'entrée d'un bâtiment. Il ne
laisse pas entrer tout le monde aveuglément — il vérifie chaque
badge. S'il est valide, il laisse passer ; s'il est expiré, il
refuse. Et il fait cette vérification pour chaque personne qui
se présente, autant de fois que nécessaire. Vos scripts Bash
peuvent faire exactement la même chose : vérifier des conditions,
filtrer des fichiers, traiter chaque ligne d'un fichier de logs.

Maîtriser les structures de contrôle et les boucles vous permettra
d'écrire des scripts capables de s'adapter à leur environnement
et de traiter des volumes de données variables — deux qualités
indispensables dans un contexte professionnel.

---

### Les conditions avec `if`

La structure `if` est le cœur de la prise de décision en Bash.
Sa syntaxe peut paraître déroutante au premier abord, notamment
l'utilisation des crochets et le mot-clé `fi` (if à l'envers)
qui ferme le bloc.

**Syntaxe de base**

```bash
if [ condition ]; then
    # commandes si condition vraie
elif [ autre_condition ]; then
    # commandes si autre_condition vraie
else
    # commandes si aucune condition vraie
fi
```

Les crochets `[ ]` sont en réalité une commande (alias de `test`).
Le résultat de cette commande — succès (0) ou échec (non-0) —
détermine la branche empruntée.

**Tests sur les fichiers et répertoires**

```bash
fichier="/etc/nginx/nginx.conf"

if [ -f "$fichier" ]; then
    echo "Le fichier existe"
fi

if [ -d "/var/log" ]; then
    echo "Le répertoire existe"
fi

if [ -r "$fichier" ]; then
    echo "Le fichier est lisible"
fi

if [ -x "/usr/bin/node" ]; then
    echo "Node.js est installé"
fi

if [ -s "$fichier" ]; then
    echo "Le fichier n'est pas vide"
fi
```

Tableau des tests fichiers les plus utiles :

| Test    | Signification                              |
|---------|-------------------------------------------|
| `-f`    | Existe et est un fichier ordinaire        |
| `-d`    | Existe et est un répertoire               |
| `-e`    | Existe (fichier, répertoire ou autre)     |
| `-r`    | Existe et est lisible                     |
| `-w`    | Existe et est inscriptible                |
| `-x`    | Existe et est exécutable                  |
| `-s`    | Existe et n'est pas vide (size > 0)       |
| `-L`    | Est un lien symbolique                    |

**Tests sur les chaînes de caractères**

```bash
nom=""
langue="fr"

if [ -z "$nom" ]; then
    echo "La variable nom est vide"
fi

if [ -n "$langue" ]; then
    echo "La variable langue contient une valeur"
fi

if [ "$langue" = "fr" ]; then
    echo "Langue française détectée"
fi

if [ "$langue" != "en" ]; then
    echo "Ce n'est pas l'anglais"
fi
```

**Tests numériques**

```bash
age=25
seuil=18

if [ "$age" -ge "$seuil" ]; then
    echo "Accès autorisé"
fi

if [ "$age" -lt 0 ]; then
    echo "Valeur impossible"
fi
```

Tableau des opérateurs numériques :

| Opérateur | Signification         |
|-----------|-----------------------|
| `-eq`     | Égal à                |
| `-ne`     | Différent de          |
| `-lt`     | Inférieur à           |
| `-le`     | Inférieur ou égal à   |
| `-gt`     | Supérieur à           |
| `-ge`     | Supérieur ou égal à   |

**Double crochet `[[ ]]` : la version améliorée**

La syntaxe `[[ ]]` est une extension Bash plus puissante et plus
sûre que `[ ]` :

```bash
fichier="rapport.pdf"

# Correspondance de pattern (globbing)
if [[ "$fichier" == *.pdf ]]; then
    echo "C'est un PDF"
fi

# Expressions régulières
if [[ "$fichier" =~ ^rapport ]]; then
    echo "Le nom commence par 'rapport'"
fi

# Combinaisons logiques sans guillemets
if [[ -f "$fichier" && -r "$fichier" ]]; then
    echo "Le fichier existe et est lisible"
fi

if [[ "$1" == "start" || "$1" == "stop" ]]; then
    echo "Commande valide"
fi
```

**Le `case` : branchement multiple élégant**

Quand vous avez de nombreuses valeurs possibles à tester pour
une même variable, `case` est bien plus lisible qu'une série de
`if/elif` :

```bash
#!/bin/bash
# service_manager.sh
# Gère un service en fonction de la commande passée en argument

action="$1"

case "$action" in
    start)
        echo "Démarrage du service..."
        systemctl start mon-service
        ;;
    stop)
        echo "Arrêt du service..."
        systemctl stop mon-service
        ;;
    restart)
        echo "Redémarrage du service..."
        systemctl restart mon-service
        ;;
    status)
        systemctl status mon-service
        ;;
    *)
        echo "Usage : $0 {start|stop|restart|status}"
        exit 1
        ;;
esac
```

Le `*)` est le cas par défaut (équivalent du `else`). Chaque
branche se termine par `;;`.

#### Exemple pratique {id="exemple-pratique-3"}

Un script qui vérifie la validité des arguments avant toute
opération — une bonne pratique universelle :

```bash
#!/bin/bash
# deploy_check.sh
# Vérifie l'environnement avant un déploiement

ENV="$1"
CONFIG_FILE="config/${ENV}.env"

# Vérifier l'argument
if [ -z "$ENV" ]; then
    echo "Erreur : Environnement non spécifié"
    echo "Usage : $0 {staging|production}"
    exit 1
fi

# Vérifier que l'environnement est valide
case "$ENV" in
    staging|production)
        echo "Environnement : ${ENV}"
        ;;
    *)
        echo "Erreur : Environnement inconnu '${ENV}'"
        echo "Valeurs acceptées : staging, production"
        exit 1
        ;;
esac

# Vérifier que le fichier de configuration existe
if [ ! -f "$CONFIG_FILE" ]; then
    echo "Erreur : Fichier de configuration manquant"
    echo "Attendu : ${CONFIG_FILE}"
    exit 1
fi

echo "Vérifications réussies. Déploiement autorisé."
```

#### Exercice 3

Écrivez un script `check_disk.sh` qui vérifie l'utilisation du
disque sur la partition racine (`/`). Le script doit :

- Récupérer le pourcentage d'utilisation (sans le `%`)
- Afficher un message adapté selon le niveau :
  - En dessous de 70 % : "Espace disque : OK (XX%)"
  - Entre 70 % et 89 % : "Attention : espace disque à XX%"
  - 90 % et plus : "CRITIQUE : disque presque plein (XX%)"
- Quitter avec le code 0 si OK, 1 si attention, 2 si critique

##### Correction exercice 3 {collapsible="true"}

```bash
#!/bin/bash
# check_disk.sh
# Vérifie l'utilisation du disque et retourne un code approprié

# Récupérer le pourcentage d'utilisation de /
# df retourne quelque chose comme "44%", on supprime le %
usage=$(df / | awk 'NR==2 {print $5}' | tr -d '%')

echo "Utilisation du disque : ${usage}%"

if [ "$usage" -ge 90 ]; then
    echo "CRITIQUE : disque presque plein (${usage}%)"
    exit 2
elif [ "$usage" -ge 70 ]; then
    echo "Attention : espace disque à ${usage}%"
    exit 1
else
    echo "Espace disque : OK (${usage}%)"
    exit 0
fi
```

**Points clés de la correction :**

- `awk 'NR==2 {print $5}'` : prend la 2e ligne (données) et
  extrait la 5e colonne (pourcentage)
- `tr -d '%'` : supprime le caractère `%` pour obtenir un entier
- L'ordre des tests est crucial : tester d'abord le cas le plus
  sévère (≥ 90) avant le moins sévère (≥ 70)
- Les codes de retour (exit 0, 1, 2) permettent à d'autres scripts
  ou outils de monitoring d'interpréter le résultat

---

### Les boucles

Les boucles permettent de répéter un bloc de commandes, soit
sur une liste d'éléments, soit tant qu'une condition est vraie.
C'est la fonctionnalité qui transforme un script de "traitement
d'un fichier" en "traitement de tous les fichiers d'un
répertoire".

**La boucle `for` sur une liste**

La forme la plus courante : itérer sur une liste de valeurs.

```bash
# Itérer sur une liste littérale
for langage in python javascript java rust; do
    echo "Langage : $langage"
done

# Itérer sur les fichiers d'un répertoire (globbing)
for fichier in /var/log/*.log; do
    echo "Analyse de : $fichier"
    wc -l "$fichier"
done

# Itérer sur une plage de nombres
for i in {1..5}; do
    echo "Itération $i"
done

# Avec un pas
for i in {0..100..10}; do
    echo "$i"
done
```

**La boucle `for` style C**

Pour les cas où l'on a besoin d'un compteur classique :

```bash
for ((i = 0; i < 10; i++)); do
    echo "i = $i"
done

# Compter à rebours
for ((i = 10; i >= 0; i--)); do
    echo "Compte à rebours : $i"
done
```

**La boucle `while`**

La boucle `while` s'exécute tant qu'une condition est vraie.
Elle est particulièrement utile pour lire des fichiers ligne
par ligne ou attendre qu'un service soit disponible :

```bash
# Lire un fichier ligne par ligne
while IFS= read -r ligne; do
    echo "Ligne : $ligne"
done < fichier.txt

# Attendre qu'un service réponde
max_tentatives=10
tentative=0
while ! curl -s http://localhost:3000/health > /dev/null; do
    ((tentative++))
    if [ "$tentative" -ge "$max_tentatives" ]; then
        echo "Service non disponible après $max_tentatives tentatives"
        exit 1
    fi
    echo "Attente du service... (tentative $tentative/$max_tentatives)"
    sleep 2
done
echo "Service disponible !"
```

**La boucle `until`**

L'inverse de `while` : s'exécute tant que la condition est fausse.

```bash
compteur=0
until [ "$compteur" -ge 5 ]; do
    echo "Compteur : $compteur"
    ((compteur++))
done
```

**`break` et `continue`**

Pour contrôler le déroulement d'une boucle :

```bash
# break : quitter la boucle immédiatement
for fichier in /tmp/*.tmp; do
    taille=$(stat -c '%s' "$fichier" 2>/dev/null)
    if [ "$taille" -gt 1048576 ]; then  # > 1 Mo
        echo "Fichier trop grand, arrêt : $fichier"
        break
    fi
    rm "$fichier"
    echo "Supprimé : $fichier"
done

# continue : passer à l'itération suivante
for log in /var/log/*.log; do
    # Ignorer les fichiers d'erreur
    if [[ "$log" == *error* ]]; then
        echo "Ignoré : $log"
        continue
    fi
    echo "Traitement : $log"
done
```

**Combiner boucles et conditions**

C'est là que la puissance se révèle vraiment : traiter une
collection de données avec des règles différentes selon les cas.

```bash
#!/bin/bash
# process_logs.sh
# Analyse et classe les fichiers de logs

log_dir="/var/log/app"
ok_count=0
error_count=0
empty_count=0

for log_file in "${log_dir}"/*.log; do
    # Vérifier que le fichier existe (protection contre le glob vide)
    [ -f "$log_file" ] || continue

    # Vérifier si le fichier est vide
    if [ ! -s "$log_file" ]; then
        ((empty_count++))
        echo "[VIDE]   $log_file"
        continue
    fi

    # Compter les erreurs dans le fichier
    errors=$(grep -c "ERROR" "$log_file" 2>/dev/null || echo 0)

    if [ "$errors" -gt 0 ]; then
        ((error_count++))
        echo "[ERREUR] $log_file — $errors erreur(s)"
    else
        ((ok_count++))
        echo "[OK]     $log_file"
    fi
done

echo ""
echo "=== Résumé ==="
echo "OK      : $ok_count fichier(s)"
echo "Erreurs : $error_count fichier(s)"
echo "Vides   : $empty_count fichier(s)"
```

#### Exemple pratique {id="exemple-pratique-4"}

Un script qui renomme en masse des fichiers en remplaçant les
espaces par des tirets — cas courant lors de la réception de
fichiers d'un client Windows :

```bash
#!/bin/bash
# rename_spaces.sh
# Remplace les espaces par des tirets dans les noms de fichiers

target_dir="${1:-.}"
renamed=0
skipped=0

echo "Traitement du répertoire : $target_dir"
echo ""

for fichier in "$target_dir"/*; do
    # Ignorer les répertoires
    [ -f "$fichier" ] || continue

    nom_base=$(basename "$fichier")

    # Passer si le nom ne contient pas d'espace
    if [[ "$nom_base" != *" "* ]]; then
        ((skipped++))
        continue
    fi

    # Construire le nouveau nom
    nouveau_nom=$(echo "$nom_base" | tr ' ' '-')
    nouveau_chemin="${target_dir}/${nouveau_nom}"

    mv "$fichier" "$nouveau_chemin"
    echo "Renommé : '$nom_base' -> '$nouveau_nom'"
    ((renamed++))
done

echo ""
echo "Renommés : $renamed | Inchangés : $skipped"
```

#### Exercice 4

Écrivez un script `backup_rotate.sh` qui simule une rotation
de sauvegardes. Le script doit :

- Accepter deux arguments : le répertoire de sauvegardes (`$1`)
  et le nombre maximal de fichiers à conserver (`$2`, défaut : 5)
- Lister les fichiers du répertoire, triés par date (du plus ancien
  au plus récent)
- Supprimer les fichiers les plus anciens si le nombre total
  dépasse la limite
- Afficher chaque fichier supprimé et un résumé final

##### Correction exercice 4 {collapsible="true"}

```bash
#!/bin/bash
# backup_rotate.sh
# Applique une rotation sur les fichiers de sauvegarde

BACKUP_DIR="${1:-./backups}"
MAX_FILES="${2:-5}"

# Vérifier que le répertoire existe
if [ ! -d "$BACKUP_DIR" ]; then
    echo "Erreur : Répertoire introuvable : $BACKUP_DIR"
    exit 1
fi

echo "Rotation des sauvegardes dans : $BACKUP_DIR"
echo "Nombre maximum de fichiers    : $MAX_FILES"
echo ""

# Lister les fichiers triés du plus ancien au plus récent
# ls -t trie du plus récent au plus ancien, on inverse avec tail
mapfile -t fichiers < <(
    ls -t "$BACKUP_DIR" | tail -r 2>/dev/null \
    || ls -t "$BACKUP_DIR" | tac
)

total=${#fichiers[@]}
echo "Fichiers trouvés : $total"

if [ "$total" -le "$MAX_FILES" ]; then
    echo "Aucune rotation nécessaire."
    exit 0
fi

# Calculer le nombre de fichiers à supprimer
a_supprimer=$((total - MAX_FILES))
supprimes=0

echo "Fichiers à supprimer : $a_supprimer"
echo ""

for ((i = 0; i < a_supprimer; i++)); do
    fichier="${BACKUP_DIR}/${fichiers[$i]}"
    if [ -f "$fichier" ]; then
        rm "$fichier"
        echo "Supprimé : ${fichiers[$i]}"
        ((supprimes++))
    fi
done

echo ""
echo "=== Rotation terminée ==="
echo "Supprimés : $supprimes | Conservés : $((total - supprimes))"
```

**Points clés de la correction :**

- `mapfile -t fichiers < <(commande)` : charge la sortie d'une
  commande dans un tableau Bash — utile quand les noms de fichiers
  peuvent contenir des espaces
- `${#fichiers[@]}` : nombre d'éléments dans le tableau
- `tac` est l'alternative à `tail -r` sur les systèmes sans cette
  option (macOS vs Linux)
- L'arithmétique `$((total - MAX_FILES))` donne le nombre
  d'éléments à supprimer

---

## Exercice final de partie

Votre équipe génère chaque nuit des fichiers de rapport au format
`rapport_YYYY-MM-DD.csv` dans `/var/reports/`. Ces fichiers
contiennent des entrées de log avec les colonnes suivantes :
`timestamp,level,message`.

Écrivez un script `analyze_reports.sh` qui :

1. Parcourt tous les fichiers `rapport_*.csv` du répertoire
   `/var/reports/` (ou d'un chemin passé en argument)
2. Pour chaque fichier, compte le nombre d'entrées de niveau
   `ERROR`, `WARNING` et `INFO`
3. Affiche un tableau récapitulatif par fichier
4. À la fin, affiche les totaux globaux et identifie le fichier
   qui contient le plus d'erreurs
5. Si aucun fichier n'est trouvé, affiche un message explicite
   et quitte avec le code 1

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# analyze_reports.sh
# Analyse les fichiers de rapport CSV et produit des statistiques

REPORT_DIR="${1:-/var/reports}"

if [ ! -d "$REPORT_DIR" ]; then
    echo "Erreur : Répertoire introuvable : $REPORT_DIR"
    exit 1
fi

# Vérifier la présence de fichiers
shopt -s nullglob
rapports=("${REPORT_DIR}"/rapport_*.csv)
shopt -u nullglob

if [ ${#rapports[@]} -eq 0 ]; then
    echo "Aucun fichier de rapport trouvé dans : $REPORT_DIR"
    exit 1
fi

echo "=== Analyse des rapports : $REPORT_DIR ==="
echo ""
printf "%-30s %8s %8s %8s\n" "Fichier" "ERROR" "WARNING" "INFO"
printf "%s\n" "$(printf '%.0s-' {1..60})"

# Totaux globaux
total_errors=0
total_warnings=0
total_info=0
max_errors=0
max_errors_file=""

for rapport in "${rapports[@]}"; do
    nom=$(basename "$rapport")

    # Compter chaque niveau (grep -c retourne 0 si rien trouvé)
    errors=$(grep -c ",ERROR," "$rapport" 2>/dev/null || echo 0)
    warnings=$(grep -c ",WARNING," "$rapport" 2>/dev/null || echo 0)
    info=$(grep -c ",INFO," "$rapport" 2>/dev/null || echo 0)

    printf "%-30s %8s %8s %8s\n" "$nom" "$errors" "$warnings" "$info"

    ((total_errors += errors))
    ((total_warnings += warnings))
    ((total_info += info))

    # Identifier le fichier avec le plus d'erreurs
    if [ "$errors" -gt "$max_errors" ]; then
        max_errors=$errors
        max_errors_file=$nom
    fi
done

printf "%s\n" "$(printf '%.0s-' {1..60})"
printf "%-30s %8s %8s %8s\n" \
    "TOTAL" "$total_errors" "$total_warnings" "$total_info"

echo ""
echo "=== Résumé ==="
echo "Fichiers analysés : ${#rapports[@]}"
echo "Total erreurs     : $total_errors"
echo "Total warnings    : $total_warnings"
echo "Total info        : $total_info"

if [ -n "$max_errors_file" ] && [ "$max_errors" -gt 0 ]; then
    echo ""
    echo "Fichier le plus critique : $max_errors_file"
    echo "  -> $max_errors erreur(s)"
fi
```

**Points clés de la correction :**

- `shopt -s nullglob` : évite que le glob retourne le pattern
  littéral si aucun fichier ne correspond
- `printf "%-30s %8s ..."` : formatage en colonnes alignées
- `|| echo 0` : si `grep -c` retourne une erreur (fichier vide
  ou autre), on fournit 0 comme valeur par défaut
- `((total_errors += errors))` : addition en place dans une variable

---

## Conclusion de la partie

Vous disposez maintenant des structures de contrôle essentielles
du scripting Bash. Avec `if/elif/else` et `case`, vos scripts
savent prendre des décisions intelligentes selon les valeurs
des variables, l'état des fichiers ou les codes de retour des
commandes. Avec `for` et `while`, ils peuvent traiter
automatiquement des collections de fichiers ou attendre des
événements réseau.

La combinaison de ces structures — une boucle `for` qui itère
sur des fichiers, avec un `if` à l'intérieur qui adapte le
traitement selon l'état de chaque fichier — représente le
schéma le plus fréquent dans les scripts d'automatisation
professionnels.

Dans la partie suivante, vous allez apprendre à organiser ces
logiques en fonctions réutilisables et à rendre vos scripts
robustes face aux erreurs imprévues.
