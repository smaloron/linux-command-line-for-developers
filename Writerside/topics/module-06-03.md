# Opérateurs de contrôle, xargs et tee

## Introduction

Vous savez enchaîner des commandes avec des pipes. Mais le pipe
transmet toujours la donnée, qu'il y ait eu une erreur ou non. Dans
un script de déploiement réel, vous avez besoin de quelque chose de
plus intelligent : "si cette commande réussit, alors exécute la
suivante — sinon, arrête tout et affiche une erreur."

C'est le rôle des **opérateurs de contrôle** : ils conditionnent
l'exécution d'une commande au résultat de la précédente. Associés
à `xargs` — qui permet de transformer une liste de données en
arguments — et à `tee` — qui permet d'observer un pipeline sans
l'interrompre —, ils complètent votre arsenal pour écrire des
scripts robustes et des pipelines sophistiqués.

Ces trois outils sont particulièrement présents dans les pipelines
CI/CD et les scripts d'automatisation. Les comprendre, c'est franchir
le cap entre des commandes qui fonctionnent dans les cas nominaux et
des scripts qui gèrent correctement les erreurs.

---

### Les opérateurs de contrôle

Tout programme Linux renvoie un **code de retour** (aussi appelé
code de sortie) quand il se termine. Ce code est un entier : `0`
signifie "succès", toute autre valeur signifie "échec". Le shell
capture ce code et le stocke dans la variable `$?`.

```bash
# Vérifier le code de retour d'une commande
ls /etc
echo "Code de retour : $?"   # → 0 (succès)

ls /dossier_inexistant
echo "Code de retour : $?"   # → 2 (erreur)
```

Les opérateurs de contrôle exploitent ce mécanisme pour décider
d'exécuter ou non la commande suivante.

**L'opérateur `;` — exécution séquentielle inconditionnelle :**

```bash
# Les deux commandes s'exécutent toujours, dans l'ordre
mkdir /tmp/test ; echo "Commande terminée"
```

**L'opérateur `&&` — exécution conditionnelle au succès :**

```bash
# La deuxième commande ne s'exécute que si la première réussit
npm install && npm run build

# Chaîne de déploiement sécurisée
git pull \
    && npm install \
    && npm run test \
    && npm run build \
    && systemctl restart monapp
```

**L'opérateur `||` — exécution conditionnelle à l'échec :**

```bash
# La deuxième commande ne s'exécute que si la première échoue
mkdir /tmp/cache || echo "Le répertoire existe déjà, on continue"

# Créer un répertoire s'il n'existe pas
mkdir -p /var/log/monapp || exit 1
```

```mermaid
graph LR
    cmd1["commande1"] -->|"succès (0)"| succes{"&&"}
    cmd1 -->|"échec (≠ 0)"| echec{"||"}
    succes -->|"exécute"| cmd2["commande2"]
    echec -->|"exécute"| cmd3["commande3"]
```

Les trois opérateurs peuvent être combinés dans la même ligne :

```bash
# Pattern très courant : tenter et signaler le résultat
commande && echo "Succès" || echo "Échec"

# Attention : si 'commande' réussit mais que 'echo Succès' échoue
# (improbable mais possible), 'echo Échec' s'exécuterait quand même
# Pour un script robuste, préférez if/then/else
```

<warning>
Le pattern `cmd && echo "OK" || echo "Erreur"` peut produire des
résultats inattendus si la première commande du `&&` réussit mais
que la deuxième échoue. Pour une gestion d'erreur fiable dans les
scripts, préférez les structures `if/then/else/fi` du module 14.
</warning>

#### Exemple pratique {id="exemple-pratique-ctrl"}

Voici un script de déploiement typique utilisant `&&` pour garantir
que chaque étape réussit avant de passer à la suivante :

```bash
#!/bin/bash
# Déploiement d'une application Node.js

APP_DIR="/var/www/monapp"
SERVICE_NAME="monapp"

echo "==> Mise à jour du code source..."
cd "$APP_DIR" && git pull origin main \
    || { echo "ERREUR : git pull a échoué"; exit 1; }

echo "==> Installation des dépendances..."
npm ci \
    || { echo "ERREUR : npm ci a échoué"; exit 1; }

echo "==> Build de production..."
npm run build \
    && echo "Build terminé avec succès." \
    || { echo "ERREUR : le build a échoué"; exit 1; }

echo "==> Redémarrage du service..."
systemctl restart "$SERVICE_NAME" \
    && echo "Service redémarré." \
    || { echo "ERREUR : redémarrage échoué"; exit 1; }

echo "Déploiement terminé avec succès."
```

Le `{ echo "ERREUR..."; exit 1; }` entre accolades est un groupe
de commandes — les accolades permettent d'en exécuter plusieurs
après un `||`.

#### Exercice 1

Écrivez une séquence de commandes qui :
1. Crée un répertoire `/tmp/projet_test`
2. Y copie tous les fichiers `.sh` du répertoire courant
3. Affiche "Déploiement terminé" uniquement si les deux étapes
   précédentes ont réussi
4. Affiche "Erreur lors du déploiement" si l'une d'elles échoue

##### Correction exercice 1 {collapsible="true"}

```bash
mkdir -p /tmp/projet_test \
    && cp *.sh /tmp/projet_test/ \
    && echo "Déploiement terminé" \
    || echo "Erreur lors du déploiement"
```

Note importante : si `*.sh` ne correspond à aucun fichier, `cp`
échouera et `echo "Erreur..."` s'affichera. Pour gérer ce cas,
on peut utiliser `ls *.sh &>/dev/null` comme vérification préalable.

Version plus robuste :

```bash
mkdir -p /tmp/projet_test \
    && ls *.sh &>/dev/null \
    && cp *.sh /tmp/projet_test/ \
    && echo "Déploiement terminé" \
    || echo "Erreur lors du déploiement"
```

---

### xargs — transformer une liste en arguments

Avez-vous déjà voulu passer les résultats d'une commande comme
arguments d'une autre, mais le pipe ne suffit pas car l'autre
commande n'accepte pas `stdin` ?

Par exemple, `rm` n'accepte pas de liste de fichiers via `stdin` :
`echo "fichier.txt" | rm` ne fonctionne pas. C'est là qu'intervient
`xargs` : il lit `stdin` ligne par ligne et construit les arguments
de la commande cible.

```bash
# Syntaxe de base
commande_productrice | xargs commande_consommatrice

# Exemples fondamentaux
find . -name "*.tmp" | xargs rm
find . -name "*.log" | xargs wc -l
cat liste_urls.txt | xargs curl -O

# Avec -I pour nommer le placeholder
cat serveurs.txt | xargs -I {} ssh {} "uptime"
```

```mermaid
graph LR
    find["find . -name\n'*.tmp'"] -->|"fichier1.tmp\nfichier2.tmp\nfichier3.tmp"| xargs["xargs rm"]
    xargs -->|"rm fichier1.tmp\nfichier2.tmp\nfichier3.tmp"| resultat["Suppression"]
```

`xargs` regroupe intelligemment les arguments pour minimiser le
nombre d'appels à la commande cible. Là où un simple pipe aurait
appelé `rm` une fois par fichier (impossible), `xargs` construit
`rm fichier1 fichier2 fichier3 ...` en une seule invocation.

```bash
# Options utiles de xargs

# -I {} : définir un placeholder pour l'emplacement de l'argument
find . -name "*.js" | xargs -I {} cp {} /tmp/backup/

# -n 1 : traiter un argument à la fois (utile pour les commandes
# qui n'acceptent qu'un argument)
cat urls.txt | xargs -n 1 curl -sO

# -P 4 : traiter 4 arguments en parallèle (accélère les traitements)
find . -name "*.png" | xargs -P 4 -I {} convert {} {}.webp

# -d '\n' : utiliser le retour à la ligne comme délimiteur
# (important si les noms de fichiers contiennent des espaces)
find . -name "* *" -print0 | xargs -0 rm
```

<tip>
Pour les noms de fichiers contenant des espaces, utilisez toujours
`find ... -print0 | xargs -0` : `-print0` utilise le caractère nul
comme séparateur, et `-0` indique à `xargs` d'utiliser le même
séparateur. C'est la forme la plus robuste.
</tip>

#### Exemple pratique {id="exemple-pratique-xargs"}

Des cas concrets de `xargs` en environnement de développement :

```bash
# Chercher "TODO" dans tous les fichiers TypeScript du projet
find src -name "*.ts" | xargs grep -l "TODO"

# Compter les lignes de code par fichier JavaScript
find . -name "*.js" -not -path "*/node_modules/*" \
    | xargs wc -l \
    | sort -rn \
    | head -10

# Redémarrer plusieurs services en parallèle
echo "nginx mysql redis" \
    | tr ' ' '\n' \
    | xargs -P 3 -I {} systemctl restart {}

# Supprimer les images Docker non utilisées
docker images -q --filter "dangling=true" | xargs docker rmi
```

#### Exercice 2

Vous avez un répertoire contenant des fichiers de logs nommés
`app-YYYY-MM-DD.log`. Utilisez `find` et `xargs` pour compresser
avec `gzip` tous les fichiers de logs qui ont plus de 7 jours.

##### Correction exercice 2 {collapsible="true"}

```bash
find . -name "app-*.log" -mtime +7 | xargs gzip
```

Décomposition :
- `find . -name "app-*.log"` : cherche les fichiers correspondant
  au pattern
- `-mtime +7` : modifiés il y a plus de 7 jours
- `| xargs gzip` : passe la liste à `gzip` qui compresse chaque
  fichier (crée des fichiers `.log.gz` et supprime les `.log`)

Version robuste pour les noms avec espaces (bonne pratique) :

```bash
find . -name "app-*.log" -mtime +7 -print0 | xargs -0 gzip
```

Pour vérifier ce qui serait compressé sans le faire (dry-run) :

```bash
find . -name "app-*.log" -mtime +7 -print0 \
    | xargs -0 -I {} echo "Compresserait : {}"
```

---

### tee — observer sans interrompre

Le pipe envoie les données d'une commande à la suivante, mais elles
"disparaissent" au milieu de la chaîne — vous ne les voyez plus à
l'écran. Que se passe-t-il si vous voulez à la fois garder une trace
dans un fichier **et** continuer le pipeline ?

`tee` est la solution : il lit `stdin`, écrit dans un fichier
**et** recopie la même donnée sur `stdout` pour la suite du pipeline.
Comme un raccord en T dans une tuyauterie qui divise le flux en deux
branches.

```bash
# Syntaxe de base
commande | tee fichier.log | suite_du_pipeline

# Exemples
make build | tee build.log | grep -i "error"
curl -s https://api.example.com/data | tee response.json | jq '.'

# -a pour ajouter au lieu d'écraser
commande | tee -a journal.log | grep "WARN"

# Écrire dans plusieurs fichiers simultanément
commande | tee fichier1.log fichier2.log | cat
```

```mermaid
graph LR
    cmd1["commande"] --> tee["tee\nfichier.log"]
    tee -->|"copie sur disque"| fichier["fichier.log"]
    tee -->|"stdout"| cmd2["suite du pipeline"]
    cmd2 --> ecran["Écran"]
```

`tee` est particulièrement précieux dans les pipelines de CI/CD :
vous voulez voir la sortie en temps réel dans les logs du pipeline,
mais aussi la sauvegarder pour l'analyser plus tard.

```bash
# Voir ET capturer la sortie d'un build
npm run build 2>&1 | tee build.log

# Voir ET capturer avec horodatage de chaque ligne
commande | ts '[%Y-%m-%d %H:%M:%S]' | tee -a production.log

# Pipeline avec observation intermédiaire
cat access.log \
    | grep "ERROR" \
    | tee errors_raw.log \
    | awk '{print $1}' \
    | sort \
    | uniq -c \
    | sort -rn \
    | tee errors_by_ip.txt
```

#### Exemple pratique {id="exemple-pratique-tee"}

Un script de mise à jour système qui affiche la progression à
l'écran et conserve un journal horodaté :

```bash
#!/bin/bash
LOG_FILE="/var/log/update-$(date +%Y%m%d).log"

echo "=== Mise à jour du $(date) ===" | tee "$LOG_FILE"

echo "Mise à jour de la liste des paquets..." | tee -a "$LOG_FILE"
apt update 2>&1 | tee -a "$LOG_FILE"

echo "Installation des mises à jour..." | tee -a "$LOG_FILE"
apt upgrade -y 2>&1 | tee -a "$LOG_FILE"

nb_mises_a_jour=$(grep -c "upgraded" "$LOG_FILE" || echo "0")
echo "Terminé. Journal disponible : $LOG_FILE" | tee -a "$LOG_FILE"
```

#### Exercice 3

Construisez un pipeline qui :
1. Lit le fichier `/etc/passwd`
2. Filtre les utilisateurs avec un UID supérieur à 1000 (champ 3)
3. Sauvegarde cette liste intermédiaire dans `utilisateurs_humains.txt`
4. Extrait uniquement les noms d'utilisateurs (champ 1)
5. Affiche le résultat final à l'écran

Le tout sans `tee` d'abord, puis refaites l'exercice en utilisant
`tee` pour que l'étape 3 se fasse dans le même pipeline.

##### Correction exercice 3 {collapsible="true"}

**Version sans tee (deux étapes séparées) :**

```bash
# Étape 1 : filtrer et sauvegarder
awk -F: '$3 > 1000' /etc/passwd > utilisateurs_humains.txt

# Étape 2 : afficher les noms
cut -d: -f1 utilisateurs_humains.txt
```

**Version avec tee (une seule chaîne) :**

```bash
awk -F: '$3 > 1000' /etc/passwd \
    | tee utilisateurs_humains.txt \
    | cut -d: -f1
```

`tee` permet ici de sauvegarder la liste complète (avec tous les
champs) dans `utilisateurs_humains.txt`, tout en passant les lignes
à `cut` pour n'afficher que les noms.

Vérification :

```bash
# Vérifier le contenu de chaque fichier
echo "=== utilisateurs_humains.txt ===" && cat utilisateurs_humains.txt
```

---

## Exercice final

Vous êtes en charge du monitoring d'une infrastructure. Vous devez
créer un script `monitor.sh` qui analyse l'état du système et produit
un rapport. Le script doit démontrer l'utilisation des opérateurs de
contrôle, de `xargs` et de `tee`.

Les contraintes sont les suivantes :

1. Vérifier que le répertoire de logs `/var/log/monitoring` existe,
   le créer s'il n'existe pas (avec `mkdir -p` et `&&`/`||`)
2. Générer un fichier de rapport horodaté `monitoring_YYYYMMDD.log`
   dans ce répertoire
3. Utiliser `tee` pour afficher chaque section à l'écran ET l'écrire
   dans le rapport
4. Lister les 5 processus les plus gourmands en CPU, en utilisant
   `xargs` pour obtenir des informations complémentaires sur chaque PID
5. Terminer avec un message de succès ou d'échec selon que toutes
   les étapes ont réussi

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# Script de monitoring système

LOG_DIR="/var/log/monitoring"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
LOG_FILE="${LOG_DIR}/monitoring_${TIMESTAMP}.log"

# 1. S'assurer que le répertoire existe
mkdir -p "$LOG_DIR" \
    && echo "Répertoire de logs : $LOG_DIR" \
    || { echo "ERREUR : impossible de créer $LOG_DIR"; exit 1; }

# Fonction utilitaire pour loguer et afficher
log() {
    echo "$1" | tee -a "$LOG_FILE"
}

log "========================================"
log "  RAPPORT DE MONITORING"
log "  Généré le : $(date '+%d/%m/%Y à %H:%M:%S')"
log "  Hôte : $(hostname)"
log "========================================"
log ""

# 2. Top 5 des processus par CPU
log "--- Top 5 processus (CPU) ---"
ps aux \
    | tail -n +2 \
    | sort -k3 -rn \
    | head -5 \
    | tee -a "$LOG_FILE" \
    | awk '{print $2}' \
    | xargs -I {} sh -c \
        'echo "PID {} : $(ps -p {} -o comm= 2>/dev/null)"' \
    | tee -a "$LOG_FILE"
log ""

# 3. Charge mémoire
log "--- Mémoire ---"
free -h | tee -a "$LOG_FILE"
log ""

# 4. Services critiques
log "--- État des services critiques ---"
for service in nginx mysql ssh; do
    systemctl is-active "$service" &>/dev/null \
        && log "  $service : OK" \
        || log "  $service : INACTIF"
done
log ""

# 5. Message final
log "Rapport généré : $LOG_FILE"
echo ""
echo "Monitoring terminé avec succès." \
    && echo "(rapport disponible dans $LOG_FILE)"
```

Points clés de cette correction :

- La fonction `log()` encapsule `tee -a` pour éviter la répétition
- `xargs -I {} sh -c '...'` permet d'exécuter un shell complet pour
  chaque argument, avec substitution de commandes imbriquée
- La boucle `for` avec `&&`/`||` inline produit un rapport structuré
- Le `2>/dev/null` sur `ps -p` évite les messages d'erreur si un
  PID a disparu entre les deux commandes

---

## Conclusion de la partie

Vous disposez maintenant d'un arsenal complet pour construire des
pipelines sophistiqués et des scripts robustes.

Les opérateurs de contrôle `&&`, `||` et `;` vous permettent
d'articuler des commandes selon leur succès ou leur échec —
c'est le fondement de tout script de déploiement fiable. `xargs`
ouvre la porte aux traitements en masse et à la parallélisation,
en transformant n'importe quelle liste en arguments de commande.
Et `tee` vous permet d'observer vos pipelines sans les interrompre,
indispensable quand vous avez besoin à la fois d'un affichage en
temps réel et d'une trace persistante.

Ensemble, les trois parties de ce module forment une philosophie
cohérente : construire des traitements complexes par assemblage
de briques simples, en maîtrisant complètement le flux des données
à chaque étape.
