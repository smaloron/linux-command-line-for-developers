# TP : Analyse de logs et pipeline de traitement de données

## Introduction

### Contexte du TP

Vous venez d'intégrer l'équipe back-end d'une startup qui gère
une plateforme e-commerce. Votre responsable vous confie une
mission urgente : le serveur web a subi une charge inhabituelle
la semaine dernière, et personne n'a encore analysé les logs
pour comprendre ce qui s'est passé.

Vous disposez d'un fichier `access.log` au format Apache/Nginx
standard. Votre mission est d'analyser ce fichier entièrement en
ligne de commande, sans ouvrir d'éditeur de texte, en utilisant
des pipelines, des redirections et les opérateurs que vous avez
appris dans ce module.

À la fin du TP, vous aurez produit un rapport complet au format
texte, généré automatiquement par vos commandes, et vous aurez
identifié les patterns suspects dans le trafic.

### Objectifs du TP

- Construire des pipelines multi-étapes pour analyser des données
  réelles
- Utiliser les redirections pour produire des fichiers de rapport
- Maîtriser `xargs`, `tee`, `awk`, `sort`, `uniq` dans un contexte
  professionnel
- Utiliser les opérateurs de contrôle pour écrire un script robuste
- Produire un script réutilisable de génération de rapport

### Durée estimée

90 à 120 minutes

### Prérequis techniques

- Avoir suivi les modules 1 à 6 du cours
- Terminal Linux avec bash (version 4+)
- Outils disponibles : `awk`, `grep`, `sort`, `uniq`, `cut`, `wc`,
  `head`, `tail`, `tee`, `xargs`, `sed`, `curl`
- Droits en écriture dans le répertoire de travail

---

## Préparation — Générer le fichier de logs

Avant de commencer l'analyse, vous devez créer le fichier de logs
à analyser. Exécutez le script suivant pour le générer :

```bash
#!/bin/bash
# Génère un fichier access.log simulé pour le TP

mkdir -p ~/tp-module6 && cd ~/tp-module6

cat > access.log << 'ENDOFLOG'
192.168.1.10 - alice [10/Jan/2025:08:01:02 +0000] "GET /api/products HTTP/1.1" 200 2345
10.0.0.5 - bob [10/Jan/2025:08:01:15 +0000] "POST /api/login HTTP/1.1" 200 512
192.168.1.10 - alice [10/Jan/2025:08:02:30 +0000] "GET /api/cart HTTP/1.1" 200 890
203.0.113.42 - - [10/Jan/2025:08:03:00 +0000] "GET /admin HTTP/1.1" 403 128
203.0.113.42 - - [10/Jan/2025:08:03:01 +0000] "GET /admin/login HTTP/1.1" 403 128
203.0.113.42 - - [10/Jan/2025:08:03:02 +0000] "POST /admin/login HTTP/1.1" 401 64
10.0.0.7 - carol [10/Jan/2025:08:05:00 +0000] "GET /api/orders HTTP/1.1" 200 4521
198.51.100.8 - - [10/Jan/2025:08:06:10 +0000] "GET /api/unknown HTTP/1.1" 404 64
192.168.1.10 - alice [10/Jan/2025:08:07:45 +0000] "PUT /api/cart/12 HTTP/1.1" 200 301
10.0.0.5 - bob [10/Jan/2025:08:08:00 +0000] "GET /api/products HTTP/1.1" 200 2345
203.0.113.42 - - [10/Jan/2025:08:08:01 +0000] "GET /etc/passwd HTTP/1.1" 404 64
203.0.113.42 - - [10/Jan/2025:08:08:02 +0000] "GET /.env HTTP/1.1" 404 64
203.0.113.42 - - [10/Jan/2025:08:08:03 +0000] "GET /wp-admin HTTP/1.1" 404 64
10.0.0.7 - carol [10/Jan/2025:08:10:00 +0000] "POST /api/orders HTTP/1.1" 201 890
192.168.1.15 - dave [10/Jan/2025:08:11:00 +0000] "GET /api/products HTTP/1.1" 200 2345
198.51.100.9 - - [10/Jan/2025:08:12:00 +0000] "GET /api/products HTTP/1.1" 200 2345
10.0.0.5 - bob [10/Jan/2025:08:13:00 +0000] "DELETE /api/cart/5 HTTP/1.1" 200 64
192.168.1.10 - alice [10/Jan/2025:08:14:00 +0000] "POST /api/checkout HTTP/1.1" 500 256
10.0.0.7 - carol [10/Jan/2025:08:15:00 +0000] "GET /api/orders/42 HTTP/1.1" 200 1024
203.0.113.42 - - [10/Jan/2025:08:16:00 +0000] "GET /phpmyadmin HTTP/1.1" 404 64
192.168.1.10 - alice [10/Jan/2025:08:17:00 +0000] "POST /api/checkout HTTP/1.1" 500 256
192.168.1.10 - alice [10/Jan/2025:08:18:00 +0000] "POST /api/checkout HTTP/1.1" 200 890
10.0.0.5 - bob [10/Jan/2025:08:19:00 +0000] "GET /api/orders HTTP/1.1" 200 3200
192.168.1.15 - dave [10/Jan/2025:08:20:00 +0000] "POST /api/login HTTP/1.1" 401 64
192.168.1.15 - dave [10/Jan/2025:08:20:01 +0000] "POST /api/login HTTP/1.1" 401 64
192.168.1.15 - dave [10/Jan/2025:08:20:02 +0000] "POST /api/login HTTP/1.1" 200 512
ENDOFLOG

echo "Fichier access.log créé ($(wc -l < access.log) lignes)"
```

Placez-vous dans le répertoire de travail avant de commencer :

```bash
cd ~/tp-module6
```

---

## Étape 1 : Exploration et statistiques générales

### 1.1 Première exploration

Avant d'analyser, prenez connaissance du fichier.

Affichez les 5 premières et les 5 dernières lignes du fichier
pour comprendre sa structure. Comptez ensuite le nombre total
de lignes. Utilisez des redirections pour écrire les résultats
dans un fichier `exploration.txt`.

```bash
# Votre réponse ici
```

<tip>
Rappelez-vous : `head -5` pour les premières lignes, `tail -5`
pour les dernières, et `wc -l` pour compter. Utilisez `>>` pour
ajouter au même fichier.
</tip>

### 1.2 Distribution des codes HTTP

Le format du log est :
`IP - user [date] "METHODE /chemin HTTP/1.1" CODE taille`

Le code HTTP est le **9e champ** (délimiteur : espace).

Construisez un pipeline qui extrait tous les codes HTTP, les trie,
les dédoublonne, compte les occurrences de chacun, et affiche le
résultat du plus fréquent au moins fréquent. Sauvegardez le résultat
dans `codes_http.txt` tout en l'affichant à l'écran.

```bash
# Votre réponse ici
```

### 1.3 Méthodes HTTP utilisées

Extrayez la liste des méthodes HTTP (GET, POST, PUT, DELETE...),
comptez les occurrences de chacune et affichez-les par ordre
décroissant. La méthode est dans le **7e champ**, entre guillemets.

```bash
# Votre réponse ici
```

---

## Étape 2 : Identifier les requêtes problématiques

### 2.1 Filtrer les erreurs

Créez deux fichiers distincts :
- `erreurs_client.txt` : toutes les requêtes avec un code 4xx
- `erreurs_serveur.txt` : toutes les requêtes avec un code 5xx

Utilisez `grep` avec des expressions régulières adaptées.
Affichez ensuite le nombre de lignes dans chaque fichier.

```bash
# Votre réponse ici
```

### 2.2 Analyser les 404

Parmi les erreurs 404, certaines sont des tentatives d'intrusion
(accès à `.env`, `wp-admin`, `phpmyadmin`, etc.).

Construisez un pipeline qui :
- Filtre les lignes avec le code 404
- Extrait l'URL demandée (champ 7 entre guillemets)
- Trie et dédoublonne
- Affiche le résultat dans le terminal ET le sauvegarde dans
  `urls_404.txt`

Identifiez ensuite manuellement les URLs suspectes.

```bash
# Votre réponse ici
```

---

## Étape 3 : Analyse par adresse IP

### 3.1 Fréquence des requêtes par IP

Construisez un pipeline qui liste les adresses IP par nombre de
requêtes décroissant. Sauvegardez le résultat dans `top_ips.txt`.

```bash
# Votre réponse ici
```

### 3.2 Profil de l'IP suspecte

L'IP `203.0.113.42` semble suspecte au vu des étapes précédentes.

Utilisez `grep` pour extraire toutes ses requêtes dans un fichier
`ip_suspecte.txt`. Puis, avec un pipeline séparé, listez les codes
HTTP distincts qu'elle a générés.

```bash
# Votre réponse ici
```

### 3.3 Utiliser xargs pour enrichir l'analyse

À partir du fichier `top_ips.txt`, extrayez les adresses IP avec
`awk`, puis utilisez `xargs` pour afficher, pour chacune, le nombre
de requêtes avec un code 200 qu'elle a générées.

```bash
# Votre réponse ici
```

---

## Étape 4 : Générer le rapport automatisé

### 4.1 Script de rapport

Créez un script `rapport.sh` qui génère automatiquement un rapport
complet. Le script doit :

1. Vérifier que `access.log` existe (`&&`/`||` et `exit 1` si absent)
2. Créer un répertoire `rapports/` s'il n'existe pas
3. Générer un fichier `rapports/rapport_YYYYMMDD_HHMMSS.txt`
4. Utiliser `tee` pour afficher chaque section à l'écran ET l'écrire
   dans le rapport
5. Inclure les sections : statistiques générales, top 5 IPs,
   distribution des codes HTTP, URLs suspectes (404 non-standard)
6. Terminer avec un message de succès indiquant le chemin du rapport

Rendez le script exécutable et testez-le.

```bash
# Créez le fichier rapport.sh ici
```

---

## Correction du TP {collapsible="true"}

### Correction étape 1.1 — Exploration

```bash
# Premières et dernières lignes, avec séparateur
{
    echo "=== PREMIÈRES LIGNES ==="
    head -5 access.log
    echo ""
    echo "=== DERNIÈRES LIGNES ==="
    tail -5 access.log
    echo ""
    echo "=== TOTAL ==="
    echo "Nombre de lignes : $(wc -l < access.log)"
} > exploration.txt

cat exploration.txt
```

### Correction étape 1.2 — Codes HTTP

```bash
awk '{print $9}' access.log \
    | sort \
    | uniq -c \
    | sort -rn \
    | tee codes_http.txt
```

Résultat attendu (ordre décroissant d'occurrences) :
```
     11 200
      7 404
      3 401
      2 500
      1 403
      1 201
```

### Correction étape 1.3 — Méthodes HTTP

```bash
awk '{print $6}' access.log \
    | tr -d '"' \
    | sort \
    | uniq -c \
    | sort -rn
```

Note : le champ 6 contient le `"` du début de la chaîne `"GET`.
`tr -d '"'` supprime les guillemets.

### Correction étape 2.1 — Filtrer les erreurs

```bash
# Erreurs client (4xx)
grep ' 4[0-9][0-9] ' access.log > erreurs_client.txt \
    && echo "Erreurs 4xx : $(wc -l < erreurs_client.txt) lignes"

# Erreurs serveur (5xx)
grep ' 5[0-9][0-9] ' access.log > erreurs_serveur.txt \
    && echo "Erreurs 5xx : $(wc -l < erreurs_serveur.txt) lignes"
```

### Correction étape 2.2 — Analyse des 404

```bash
grep ' 404 ' access.log \
    | awk '{print $7}' \
    | sort \
    | uniq \
    | tee urls_404.txt
```

URLs suspectes identifiées : `/.env`, `/etc/passwd`, `/phpmyadmin`,
`/wp-admin` — ce sont des tentatives de scan automatisé.

### Correction étape 3.1 — Fréquence par IP

```bash
awk '{print $1}' access.log \
    | sort \
    | uniq -c \
    | sort -rn \
    | tee top_ips.txt
```

### Correction étape 3.2 — Profil de l'IP suspecte

```bash
# Extraire toutes les requêtes de l'IP suspecte
grep "^203.0.113.42" access.log > ip_suspecte.txt

# Lister les codes HTTP distincts
grep "^203.0.113.42" access.log \
    | awk '{print $9}' \
    | sort -u
```

### Correction étape 3.3 — xargs

```bash
awk '{print $2}' top_ips.txt \
    | xargs -I {} sh -c \
        'echo "{} : $(grep "^{} " access.log | grep " 200 " | wc -l) requêtes OK"'
```

### Correction étape 4.1 — Script de rapport

```bash
#!/bin/bash
# rapport.sh — Génère un rapport d'analyse des logs

LOG_FILE="access.log"
RAPPORT_DIR="rapports"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)
RAPPORT="${RAPPORT_DIR}/rapport_${TIMESTAMP}.txt"

# 1. Vérification du fichier source
[ -f "$LOG_FILE" ] \
    || { echo "ERREUR : $LOG_FILE introuvable"; exit 1; }

# 2. Créer le répertoire de rapports
mkdir -p "$RAPPORT_DIR" \
    || { echo "ERREUR : impossible de créer $RAPPORT_DIR"; exit 1; }

# Alias pour loguer
log() { echo "$1" | tee -a "$RAPPORT"; }

log "============================================"
log "  RAPPORT D'ANALYSE DES LOGS"
log "  Généré le : $(date '+%d/%m/%Y à %H:%M:%S')"
log "============================================"
log ""

# 3. Statistiques générales
log "--- STATISTIQUES GÉNÉRALES ---"
log "Total de requêtes : $(wc -l < $LOG_FILE)"
log "Période : $(head -1 $LOG_FILE | awk '{print $4}' | tr -d '[') \
→ $(tail -1 $LOG_FILE | awk '{print $4}' | tr -d '[')"
log ""

# 4. Top 5 IPs
log "--- TOP 5 ADRESSES IP ---"
awk '{print $1}' "$LOG_FILE" \
    | sort | uniq -c | sort -rn | head -5 \
    | tee -a "$RAPPORT"
log ""

# 5. Distribution des codes HTTP
log "--- CODES HTTP ---"
awk '{print $9}' "$LOG_FILE" \
    | sort | uniq -c | sort -rn \
    | tee -a "$RAPPORT"
log ""

# 6. URLs suspectes (404 sur chemins non-standard)
log "--- URLS 404 SUSPECTES ---"
grep ' 404 ' "$LOG_FILE" \
    | awk '{print $7}' \
    | grep -vE "^/api/" \
    | sort | uniq \
    | tee -a "$RAPPORT"
log ""

log "============================================"
log "Rapport généré : $RAPPORT"
```

Pour utiliser le script :

```bash
chmod +x rapport.sh
./rapport.sh
```
