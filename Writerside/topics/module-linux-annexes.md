# Annexes — Ligne de commande Linux

---

## Annexe A — Aide-mémoire des commandes essentielles

### A.1 Navigation dans le système de fichiers

| Commande | Description | Exemple |
|----------|-------------|---------|
| `pwd` | Afficher le répertoire courant | `pwd` |
| `cd` | Changer de répertoire | `cd /var/log` |
| `cd ..` | Remonter d'un niveau | `cd ..` |
| `cd ~` | Aller dans le répertoire personnel | `cd ~` |
| `cd -` | Revenir au répertoire précédent | `cd -` |
| `ls` | Lister le contenu | `ls -lah` |
| `tree` | Afficher l'arborescence | `tree -L 2` |

---

### A.2 Gestion des fichiers et répertoires

| Commande | Description | Exemple |
|----------|-------------|---------|
| `touch` | Créer un fichier vide | `touch index.js` |
| `mkdir` | Créer un répertoire | `mkdir -p src/utils` |
| `cp` | Copier | `cp -r src/ dist/` |
| `mv` | Déplacer / renommer | `mv old.js new.js` |
| `rm` | Supprimer | `rm -rf build/` |
| `rmdir` | Supprimer un répertoire vide | `rmdir tmp/` |
| `ln -s` | Créer un lien symbolique | `ln -s target link` |
| `find` | Rechercher des fichiers | `find . -name "*.ts"` |
| `locate` | Recherche rapide (indexée) | `locate nginx.conf` |

---

### A.3 Visualiser et manipuler le contenu

| Commande | Description | Exemple |
|----------|-------------|---------|
| `cat` | Afficher le contenu d'un fichier | `cat config.yml` |
| `less` | Paginer un fichier | `less access.log` |
| `head` | Premières lignes | `head -n 20 app.log` |
| `tail` | Dernières lignes | `tail -f app.log` |
| `wc` | Compter lignes/mots/caractères | `wc -l fichier.txt` |
| `sort` | Trier les lignes | `sort -rn scores.txt` |
| `uniq` | Supprimer les doublons | `sort f.txt \| uniq -c` |
| `cut` | Extraire des colonnes | `cut -d',' -f2 data.csv` |
| `tr` | Transformer des caractères | `tr 'a-z' 'A-Z'` |
| `grep` | Rechercher un motif | `grep -rn "TODO" src/` |
| `sed` | Édition de flux | `sed 's/old/new/g' f` |
| `awk` | Traitement par colonnes | `awk '{print $1}' f` |
| `diff` | Comparer deux fichiers | `diff a.txt b.txt` |
| `jq` | Manipuler du JSON | `jq '.name' data.json` |

---

### A.4 Redirections et pipes

| Syntaxe | Description | Exemple |
|---------|-------------|---------|
| `>` | Rediriger stdout (écrase) | `ls > liste.txt` |
| `>>` | Rediriger stdout (ajoute) | `echo "ok" >> log.txt` |
| `<` | Lire depuis un fichier | `wc -l < fichier.txt` |
| `2>` | Rediriger stderr | `cmd 2> erreurs.log` |
| `2>&1` | stderr vers stdout | `cmd > out.log 2>&1` |
| `&>` | stdout et stderr | `cmd &> tout.log` |
| `\|` | Pipe (chaîner) | `ps aux \| grep node` |
| `/dev/null` | Ignorer une sortie | `cmd 2>/dev/null` |
| `tee` | Sortie écran ET fichier | `cmd \| tee log.txt` |
| `xargs` | Arguments depuis stdin | `find . \| xargs rm` |

---

### A.5 Permissions et propriété

| Commande | Description | Exemple |
|----------|-------------|---------|
| `chmod` | Modifier les permissions | `chmod 755 script.sh` |
| `chmod +x` | Rendre exécutable | `chmod +x deploy.sh` |
| `chown` | Changer le propriétaire | `chown user:group f` |
| `chgrp` | Changer le groupe | `chgrp www-data dir/` |
| `umask` | Masque par défaut | `umask 022` |
| `ls -l` | Voir les permissions | `ls -lah` |

Permissions courantes :

| Octal | Symbolique | Usage typique |
|-------|------------|---------------|
| `755` | `rwxr-xr-x` | Répertoires, scripts |
| `644` | `rw-r--r--` | Fichiers classiques |
| `600` | `rw-------` | Clés SSH, secrets |
| `700` | `rwx------` | Répertoires privés |
| `777` | `rwxrwxrwx` | À éviter |

---

### A.6 Gestion des processus

| Commande | Description | Exemple |
|----------|-------------|---------|
| `ps aux` | Snapshot des processus | `ps aux` |
| `top` | Monitoring temps réel | `top` |
| `htop` | Monitoring interactif | `htop` |
| `pgrep` | Chercher par nom | `pgrep -l node` |
| `kill` | Envoyer un signal | `kill 1234` |
| `kill -9` | Forcer l'arrêt | `kill -9 1234` |
| `killall` | Tuer par nom | `killall node` |
| `pkill` | Tuer avec pattern | `pkill -f "server.js"` |
| `bg` | Reprendre en arrière-plan | `bg %1` |
| `fg` | Reprendre au premier plan | `fg %1` |
| `jobs` | Lister les processus | `jobs` |
| `nohup` | Détacher du terminal | `nohup cmd &` |
| `&` | Lancer en arrière-plan | `npm run dev &` |

Signaux importants :

| Signal | Numéro | Description |
|--------|--------|-------------|
| `SIGTERM` | 15 | Arrêt propre (défaut) |
| `SIGKILL` | 9 | Arrêt forcé |
| `SIGHUP` | 1 | Rechargement config |
| `SIGINT` | 2 | Interruption (Ctrl+C) |

---

### A.7 Réseau

| Commande | Description | Exemple |
|----------|-------------|---------|
| `ip addr` | Interfaces réseau | `ip addr show` |
| `ping` | Tester la connectivité | `ping 8.8.8.8` |
| `curl` | Requêtes HTTP | `curl -s https://api/` |
| `wget` | Télécharger un fichier | `wget https://url` |
| `ss` | Connexions et ports | `ss -tlnp` |
| `lsof -i` | Processus sur un port | `lsof -i :3000` |
| `dig` | Résolution DNS | `dig example.com` |
| `ssh` | Connexion distante | `ssh user@host` |
| `scp` | Copie via SSH | `scp f user@host:/` |
| `rsync` | Synchronisation | `rsync -avz src/ dst/` |
| `nc` | Test de port | `nc -zv host 3306` |
| `traceroute` | Tracer le chemin réseau | `traceroute google.com` |

---

### A.8 Gestion des paquets (APT — Debian/Ubuntu)

| Commande | Description |
|----------|-------------|
| `apt update` | Mettre à jour la liste des paquets |
| `apt upgrade` | Mettre à jour les paquets installés |
| `apt install paquet` | Installer un paquet |
| `apt remove paquet` | Désinstaller (conserve config) |
| `apt purge paquet` | Désinstaller (supprime config) |
| `apt search terme` | Rechercher un paquet |
| `apt show paquet` | Informations sur un paquet |
| `apt list --installed` | Lister les paquets installés |
| `dpkg -i paquet.deb` | Installer un .deb local |

---

### A.9 Services (systemd)

| Commande | Description |
|----------|-------------|
| `systemctl status service` | État d'un service |
| `systemctl start service` | Démarrer |
| `systemctl stop service` | Arrêter |
| `systemctl restart service` | Redémarrer |
| `systemctl reload service` | Recharger la configuration |
| `systemctl enable service` | Activer au démarrage |
| `systemctl disable service` | Désactiver au démarrage |
| `systemctl list-units` | Lister les unités actives |
| `journalctl -u service` | Logs d'un service |
| `journalctl -f` | Suivre les logs en temps réel |

---

### A.10 Espace disque et stockage

| Commande | Description | Exemple |
|----------|-------------|---------|
| `df -h` | Espace par partition | `df -h` |
| `du -sh` | Taille d'un répertoire | `du -sh /var/log` |
| `du -sh * \| sort -rh` | Plus gros éléments | `du -sh * \| sort -rh` |
| `ncdu` | Navigateur interactif | `ncdu /` |
| `lsblk` | Périphériques de stockage | `lsblk` |

---

### A.11 Archivage et compression

| Commande | Description |
|----------|-------------|
| `tar -czvf archive.tar.gz dir/` | Créer une archive gzip |
| `tar -xzvf archive.tar.gz` | Extraire une archive gzip |
| `tar -tvf archive.tar.gz` | Lister le contenu |
| `gzip fichier` | Compresser en .gz |
| `gunzip fichier.gz` | Décompresser un .gz |
| `zip -r archive.zip dir/` | Créer un ZIP |
| `unzip archive.zip` | Extraire un ZIP |

---

### A.12 Shell et productivité

| Commande / Syntaxe | Description | Exemple |
|--------------------|-------------|---------|
| `echo` | Afficher du texte | `echo "Bonjour"` |
| `export` | Définir une variable | `export PORT=3000` |
| `printenv` | Afficher les variables | `printenv PATH` |
| `alias` | Créer un raccourci | `alias ll='ls -lah'` |
| `source` | Recharger la config | `source ~/.bashrc` |
| `history` | Historique | `history \| grep git` |
| `Ctrl+R` | Recherche dans l'historique | — |
| `!!` | Relancer la dernière commande | `sudo !!` |
| `$( )` | Substitution de commande | `echo $(date)` |
| `date` | Date et heure | `date +%Y%m%d` |
| `uptime` | Temps d'activité | `uptime` |
| `free -h` | Mémoire disponible | `free -h` |
| `watch` | Exécuter périodiquement | `watch -n 5 df -h` |
| `time` | Mesurer le temps | `time npm run build` |
| `man` | Pages du manuel | `man grep` |
| `whatis` | Description courte | `whatis find` |
| `type` | Type d'une commande | `type ls` |

---

## Annexe B — Raccourcis clavier du terminal

### B.1 Contrôle du processus

| Raccourci | Action |
|-----------|--------|
| `Ctrl+C` | Interrompre la commande en cours (SIGINT) |
| `Ctrl+D` | Fermer le terminal / envoyer EOF |
| `Ctrl+Z` | Suspendre le processus courant |
| `Ctrl+\` | Terminer brutalement (SIGQUIT) |

---

### B.2 Navigation dans la ligne

| Raccourci | Action |
|-----------|--------|
| `Ctrl+A` | Aller au début de la ligne |
| `Ctrl+E` | Aller à la fin de la ligne |
| `Ctrl+F` | Avancer d'un caractère |
| `Ctrl+B` | Reculer d'un caractère |
| `Alt+F` | Avancer d'un mot |
| `Alt+B` | Reculer d'un mot |

---

### B.3 Édition de la ligne

| Raccourci | Action |
|-----------|--------|
| `Ctrl+U` | Supprimer du curseur au début de la ligne |
| `Ctrl+K` | Supprimer du curseur à la fin de la ligne |
| `Ctrl+W` | Supprimer le mot précédent |
| `Alt+D` | Supprimer le mot suivant |
| `Ctrl+Y` | Coller le texte supprimé |
| `Ctrl+T` | Transposer deux caractères |

---

### B.4 Historique et complétion

| Raccourci | Action |
|-----------|--------|
| `Tab` | Complétion automatique |
| `Tab Tab` | Afficher toutes les complétions possibles |
| `↑` / `↓` | Naviguer dans l'historique |
| `Ctrl+R` | Recherche inversée dans l'historique |
| `Ctrl+G` | Quitter la recherche inversée |
| `Ctrl+P` | Commande précédente dans l'historique |
| `Ctrl+N` | Commande suivante dans l'historique |
| `!!` | Répéter la dernière commande |
| `!$` | Dernier argument de la commande précédente |
| `Alt+.` | Insérer le dernier argument de la commande précédente |
| `!mot` | Relancer la dernière commande commençant par `mot` |

---

### B.5 Affichage et terminal

| Raccourci | Action |
|-----------|--------|
| `Ctrl+L` | Effacer l'écran (équivalent de `clear`) |
| `Ctrl+S` | Suspendre le défilement |
| `Ctrl+Q` | Reprendre le défilement |

---

### B.6 Raccourcis tmux (préfixe : `Ctrl+B`)

| Raccourci | Action |
|-----------|--------|
| `Ctrl+B d` | Détacher la session |
| `Ctrl+B c` | Nouvelle fenêtre |
| `Ctrl+B n` | Fenêtre suivante |
| `Ctrl+B p` | Fenêtre précédente |
| `Ctrl+B %` | Diviser verticalement |
| `Ctrl+B "` | Diviser horizontalement |
| `Ctrl+B ←→↑↓` | Naviguer entre les panneaux |
| `Ctrl+B z` | Zoomer sur un panneau |
| `Ctrl+B [` | Mode copie (navigation avec vi) |
| `Ctrl+B ?` | Afficher l'aide |

---

## Annexe C — Référence des expressions régulières

### C.1 Métacaractères de base

| Symbole | Description | Exemple | Correspond à |
|---------|-------------|---------|--------------|
| `.` | N'importe quel caractère | `a.c` | `abc`, `a1c` |
| `^` | Début de ligne | `^import` | `import React` |
| `$` | Fin de ligne | `\.js$` | `app.js` |
| `*` | 0 ou plusieurs fois | `ab*c` | `ac`, `abc`, `abbc` |
| `+` | 1 ou plusieurs fois | `ab+c` | `abc`, `abbc` |
| `?` | 0 ou 1 fois | `colou?r` | `color`, `colour` |
| `\` | Échappement | `\.` | Le point littéral |

---

### C.2 Classes de caractères

| Symbole | Description | Exemple |
|---------|-------------|---------|
| `[abc]` | Un parmi a, b, c | `[aeiou]` |
| `[^abc]` | Aucun parmi a, b, c | `[^0-9]` |
| `[a-z]` | Plage alphabétique | `[a-zA-Z]` |
| `[0-9]` | Chiffre | `[0-9]+` |
| `\d` | Chiffre (ERE) | `\d{4}` |
| `\w` | Mot (lettre, chiffre, `_`) | `\w+` |
| `\s` | Espace blanc | `\s+` |
| `\D` | Non-chiffre | `\D+` |
| `\W` | Non-mot | `\W` |

---

### C.3 Quantificateurs

| Syntaxe | Description | Exemple |
|---------|-------------|---------|
| `{n}` | Exactement n fois | `\d{4}` → 4 chiffres |
| `{n,}` | Au moins n fois | `\d{3,}` |
| `{n,m}` | Entre n et m fois | `\d{2,4}` |

---

### C.4 Groupes et alternatives

| Syntaxe | Description | Exemple |
|---------|-------------|---------|
| `(abc)` | Groupe de capture | `(foo\|bar)` |
| `(?:abc)` | Groupe sans capture | `(?:http\|https)` |
| `a\|b` | Alternance | `cat\|dog` |

---

### C.5 Exemples pratiques

```bash
# Trouver les adresses IP dans un fichier
grep -E '[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}' access.log

# Trouver les lignes commençant par "ERROR"
grep '^ERROR' app.log

# Trouver les fichiers TypeScript contenant "console.log"
grep -rn 'console\.log' --include='*.ts' src/

# Extraire les codes HTTP 4xx dans un log nginx
grep -E '"[A-Z]+ .+ HTTP/[0-9.]+" 4[0-9]{2}' access.log

# Supprimer les lignes vides dans un fichier
sed '/^$/d' fichier.txt

# Remplacer toutes les occurrences (insensible à la casse)
sed -i 's/localhost/127.0.0.1/gi' config.txt
```

---

## Annexe D — Globbing (wildcards du shell)

### D.1 Symboles de globbing

| Symbole | Description | Exemple | Correspond à |
|---------|-------------|---------|--------------|
| `*` | Toute chaîne de caractères | `*.js` | `app.js`, `index.js` |
| `?` | Un seul caractère | `file?.txt` | `file1.txt`, `filea.txt` |
| `[abc]` | Un caractère parmi a, b, c | `[abc].txt` | `a.txt`, `b.txt` |
| `[0-9]` | Un chiffre | `log[0-9].txt` | `log1.txt` |
| `[!abc]` | Aucun parmi a, b, c | `[!.]*` | Fichiers sans point |
| `{a,b}` | Expansion (a ou b) | `*.{js,ts}` | `*.js` et `*.ts` |
| `{1..5}` | Séquence | `file{1..5}.txt` | `file1.txt` à `file5.txt` |

---

### D.2 Exemples d'utilisation

```bash
# Copier tous les fichiers JS et TS
cp src/*.{js,ts} dist/

# Supprimer les logs numérotés
rm -f log[0-9].txt

# Créer une structure de projet
mkdir -p projet/{src,tests,docs,config,scripts}

# Lister les fichiers cachés uniquement
ls -la .??*

# Traiter les fichiers d'un répertoire
for f in *.log; do
    gzip "$f"
done

# Copier les images de différents formats
cp media/*.{jpg,jpeg,png,gif,webp} public/images/
```

---

## Annexe E — Scripting Bash : référence rapide

### E.1 Variables et paramètres spéciaux

| Variable | Description |
|----------|-------------|
| `$0` | Nom du script |
| `$1` à `$9` | Arguments positionnels |
| `${10}` et plus | Arguments au-delà de 9 |
| `$#` | Nombre d'arguments |
| `$@` | Tous les arguments (liste) |
| `$*` | Tous les arguments (chaîne) |
| `$?` | Code de retour de la dernière commande |
| `$$` | PID du script courant |
| `$!` | PID du dernier processus en arrière-plan |
| `$_` | Dernier argument de la commande précédente |
| `$HOME` | Répertoire personnel |
| `$PWD` | Répertoire courant |
| `$RANDOM` | Nombre aléatoire (0–32767) |
| `$LINENO` | Numéro de ligne courant |

---

### E.2 Tests de fichiers

| Test | Description |
|------|-------------|
| `-e fichier` | Existe |
| `-f fichier` | Existe et est un fichier régulier |
| `-d fichier` | Existe et est un répertoire |
| `-r fichier` | Lisible |
| `-w fichier` | Inscriptible |
| `-x fichier` | Exécutable |
| `-s fichier` | Non vide |
| `-L fichier` | Lien symbolique |
| `f1 -nt f2` | f1 plus récent que f2 |
| `f1 -ot f2` | f1 plus ancien que f2 |

---

### E.3 Tests de chaînes

| Test | Description |
|------|-------------|
| `-z "$str"` | Chaîne vide |
| `-n "$str"` | Chaîne non vide |
| `"$a" = "$b"` | Égalité |
| `"$a" != "$b"` | Différence |
| `"$a" < "$b"` | Ordre alphabétique (dans `[[ ]]`) |

---

### E.4 Tests numériques

| Test | Description |
|------|-------------|
| `$a -eq $b` | Égal |
| `$a -ne $b` | Différent |
| `$a -lt $b` | Inférieur |
| `$a -le $b` | Inférieur ou égal |
| `$a -gt $b` | Supérieur |
| `$a -ge $b` | Supérieur ou égal |

---

### E.5 Structure d'un script robuste

```bash
#!/usr/bin/env bash
# =============================================================
# nom-du-script.sh
# Description : ce que fait le script
# Usage : ./nom-du-script.sh [options] <argument>
# =============================================================

# Arrêt immédiat en cas d'erreur, variable non définie,
# ou erreur dans un pipe
set -euo pipefail

# Constantes
readonly SCRIPT_DIR="$(cd "$(dirname "$0")" && pwd)"
readonly SCRIPT_NAME="$(basename "$0")"
readonly TIMESTAMP="$(date +%Y%m%d_%H%M%S)"

# Couleurs (optionnel)
readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[0;33m'
readonly NC='\033[0m' # No Color

# Fonctions utilitaires
log_info() {
    echo -e "${GREEN}[INFO]${NC} $*"
}

log_warn() {
    echo -e "${YELLOW}[WARN]${NC} $*" >&2
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $*" >&2
}

# Nettoyage en cas de sortie
cleanup() {
    log_info "Nettoyage en cours..."
    # Supprimer les fichiers temporaires, etc.
}
trap cleanup EXIT
trap 'log_error "Erreur ligne $LINENO"; exit 1' ERR

# Vérification des arguments
usage() {
    echo "Usage : $SCRIPT_NAME [options] <argument>"
    echo ""
    echo "Options :"
    echo "  -h, --help    Afficher cette aide"
    echo "  -v, --verbose Mode verbeux"
    exit 0
}

# Point d'entrée principal
main() {
    local argument="${1:-}"

    if [[ -z "$argument" ]]; then
        log_error "Argument manquant"
        usage
    fi

    log_info "Traitement de : $argument"
    # Logique principale ici
}

main "$@"
```

---

## Annexe F — Variables d'environnement courantes

| Variable | Description | Valeur typique |
|----------|-------------|----------------|
| `PATH` | Répertoires de recherche des exécutables | `/usr/bin:/usr/local/bin:...` |
| `HOME` | Répertoire personnel | `/home/username` |
| `USER` | Nom de l'utilisateur | `alice` |
| `SHELL` | Shell courant | `/bin/bash` |
| `EDITOR` | Éditeur par défaut | `vim` ou `nano` |
| `VISUAL` | Éditeur graphique par défaut | `code` |
| `LANG` | Locale | `fr_FR.UTF-8` |
| `TZ` | Fuseau horaire | `Europe/Paris` |
| `TERM` | Type de terminal | `xterm-256color` |
| `PS1` | Prompt du shell | `\u@\h:\w\$` |
| `HISTSIZE` | Taille de l'historique | `1000` |
| `HISTFILE` | Fichier d'historique | `~/.bash_history` |
| `TMPDIR` | Répertoire temporaire | `/tmp` |
| `PAGER` | Pageur par défaut | `less` |
| `NO_COLOR` | Désactiver les couleurs | `1` |

Variables importantes pour le développement :

| Variable | Description |
|----------|-------------|
| `NODE_ENV` | Environnement Node.js (`development`, `production`) |
| `DATABASE_URL` | URL de connexion à la base de données |
| `PORT` | Port d'écoute de l'application |
| `DEBUG` | Mode debug (spécifique à chaque outil) |
| `JAVA_HOME` | Répertoire d'installation Java |
| `GOPATH` | Espace de travail Go |
| `VIRTUAL_ENV` | Environnement virtuel Python actif |
| `DOCKER_HOST` | Hôte du démon Docker |

---

## Annexe G — Codes de sortie (exit codes)

### G.1 Codes standards

| Code | Description |
|------|-------------|
| `0` | Succès |
| `1` | Erreur générale |
| `2` | Mauvaise utilisation de la commande |
| `126` | Commande trouvée mais non exécutable |
| `127` | Commande introuvable |
| `128` | Argument invalide pour `exit` |
| `128+n` | Terminaison par le signal n |
| `130` | Interrompu par `Ctrl+C` (128+2) |
| `137` | Tué par `kill -9` (128+9) |
| `255` | Code de sortie hors plage |

### G.2 Utilisation dans les scripts

```bash
#!/usr/bin/env bash

# Vérifier le code de retour d'une commande
if command -v node &>/dev/null; then
    echo "Node.js est installé : $(node --version)"
else
    echo "Node.js n'est pas installé" >&2
    exit 1
fi

# Utilisation de && et ||
npm install && npm run build || {
    echo "Echec du build" >&2
    exit 1
}

# Récupérer le code de retour
curl -s https://api.example.com/health
status=$?
if [ $status -ne 0 ]; then
    echo "API inaccessible (code: $status)" >&2
    exit $status
fi
```

---

## Annexe H — Fichiers de configuration importants

### H.1 Configuration du shell

| Fichier | Chargé quand |
|---------|--------------|
| `~/.bashrc` | Shell interactif non-login |
| `~/.bash_profile` | Shell login |
| `~/.profile` | Shell login (si pas de .bash_profile) |
| `~/.bash_logout` | À la fermeture d'un shell login |
| `~/.zshrc` | Shell Zsh interactif |
| `/etc/bash.bashrc` | Configuration globale Bash |
| `/etc/profile` | Configuration globale (tous shells) |
| `/etc/profile.d/*.sh` | Scripts de configuration globaux |

---

### H.2 Configuration SSH

```
# ~/.ssh/config

# Serveur de production
Host prod
    HostName 203.0.113.10
    User deploy
    Port 22
    IdentityFile ~/.ssh/id_ed25519_prod
    ServerAliveInterval 60

# Serveur de staging
Host staging
    HostName 203.0.113.20
    User deploy
    IdentityFile ~/.ssh/id_ed25519_staging

# Connexion via un bastion (jump host)
Host interne
    HostName 10.0.0.5
    User admin
    ProxyJump bastion.example.com
```

---

### H.3 Arborescence Linux (FHS)

| Répertoire | Contenu |
|------------|---------|
| `/` | Racine du système |
| `/bin` | Binaires essentiels (ls, cp, bash) |
| `/sbin` | Binaires système (fdisk, ifconfig) |
| `/usr/bin` | Programmes utilisateur |
| `/usr/local/bin` | Programmes installés manuellement |
| `/etc` | Fichiers de configuration |
| `/var` | Données variables (logs, BDD, caches) |
| `/var/log` | Fichiers de logs |
| `/tmp` | Fichiers temporaires (vidés au démarrage) |
| `/home` | Répertoires des utilisateurs |
| `/root` | Répertoire de root |
| `/opt` | Logiciels tiers |
| `/dev` | Fichiers de périphériques |
| `/proc` | Informations sur les processus (virtuel) |
| `/sys` | Informations matériel (virtuel) |
| `/mnt` | Points de montage temporaires |
| `/media` | Médias amovibles |
| `/boot` | Noyau et fichiers de démarrage |
| `/lib` | Bibliothèques partagées |

---

## Annexe I — Ressources complémentaires

### I.1 Documentation et référence

| Ressource | URL | Description |
|-----------|-----|-------------|
| Linux Command Line | [linuxcommand.org](https://linuxcommand.org/) | Livre gratuit complet |
| Linux Documentation Project | [tldp.org](https://tldp.org/) | Documentation exhaustive |
| Explainshell | [explainshell.com](https://explainshell.com/) | Décompose n'importe quelle commande |
| TLDR Pages | [tldr.sh](https://tldr.sh/) | Man pages simplifiées avec exemples |
| Bash Reference Manual | [gnu.org/software/bash](https://www.gnu.org/software/bash/manual/) | Référence officielle |
| Devhints Bash | [devhints.io/bash](https://devhints.io/bash) | Aide-mémoire Bash |

---

### I.2 Outils interactifs d'apprentissage

| Ressource | URL | Description |
|-----------|-----|-------------|
| OverTheWire Bandit | [overthewire.org/wargames/bandit](https://overthewire.org/wargames/bandit/) | Apprendre Linux par le jeu |
| Linux Survival | [linuxsurvival.com](https://linuxsurvival.com/) | Tutoriel interactif |
| RegexOne | [regexone.com](https://regexone.com/) | Apprendre les regex interactivement |
| Regex101 | [regex101.com](https://regex101.com/) | Tester et déboguer ses regex |

---

### I.3 Outils de vérification et débogage

| Ressource | URL | Description |
|-----------|-----|-------------|
| ShellCheck | [shellcheck.net](https://www.shellcheck.net/) | Analyser et corriger les scripts Bash |
| Crontab Guru | [crontab.guru](https://crontab.guru/) | Éditeur visuel de planifications cron |
| Cheat.sh | [cheat.sh](https://cheat.sh/) | Aide-mémoires accessibles en ligne de commande |

---

### I.4 Outils modernes à connaître

Ces outils sont des alternatives plus ergonomiques aux commandes classiques.
Ils ne remplacent pas la connaissance des commandes standards, mais peuvent améliorer
votre productivité au quotidien.

| Outil | Remplace | Installation |
|-------|----------|--------------|
| `bat` | `cat` | `apt install bat` |
| `eza` / `exa` | `ls` | `apt install eza` |
| `fd` | `find` | `apt install fd-find` |
| `ripgrep` (`rg`) | `grep` | `apt install ripgrep` |
| `fzf` | Recherche historique | `apt install fzf` |
| `zoxide` | `cd` | Voir [github.com/ajeetdsouza/zoxide](https://github.com/ajeetdsouza/zoxide) |
| `delta` | `diff` (dans Git) | `apt install git-delta` |
| `httpie` | `curl` | `pip install httpie` |
| `ncdu` | `du` | `apt install ncdu` |
| `glances` | `top`/`htop` | `pip install glances` |

---

## Annexe J — Glossaire

**alias** : Raccourci permettant de créer un nom alternatif pour une commande
ou une suite de commandes.

**APT** (Advanced Package Tool) : Gestionnaire de paquets des distributions
Debian et Ubuntu.

**argument** : Valeur passée à une commande pour lui indiquer sur quoi agir
(fichier, répertoire, texte...).

**Bash** (Bourne Again SHell) : Shell le plus répandu sur les systèmes Linux,
successeur du shell Bourne (sh).

**CLI** (Command Line Interface) : Interface en ligne de commande, mode
d'interaction textuel avec un système.

**cron** : Planificateur de tâches Unix permettant d'exécuter des commandes
de manière récurrente selon un calendrier.

**daemon** : Processus exécuté en arrière-plan, sans interface utilisateur,
qui fournit généralement un service système.

**EOF** (End Of File) : Marqueur de fin de fichier ou de flux de données,
envoyé avec `Ctrl+D` dans un terminal.

**FHS** (Filesystem Hierarchy Standard) : Convention standardisant
l'organisation de l'arborescence des fichiers sur les systèmes Unix/Linux.

**GID** (Group ID) : Identifiant numérique d'un groupe sous Linux.

**globbing** : Mécanisme d'expansion de motifs (wildcards) par le shell
pour sélectionner plusieurs fichiers (`*`, `?`, `[]`).

**hard link** (lien physique) : Nom alternatif pointant vers le même inode
qu'un fichier existant. Suppression du fichier original sans perte des données.

**inode** : Structure de données stockant les métadonnées d'un fichier
(permissions, propriétaire, taille, dates), sans son nom.

**journald** : Composant de systemd chargé de la collecte et du stockage
des journaux système, interrogeable via `journalctl`.

**noyau** (kernel) : Cœur du système d'exploitation, gérant les ressources
matérielles et la communication entre logiciels et matériel.

**option** : Modificateur passé à une commande pour altérer son comportement
(courte : `-v`, longue : `--verbose`).

**PATH** : Variable d'environnement contenant la liste des répertoires dans
lesquels le shell cherche les exécutables.

**PID** (Process ID) : Identifiant numérique unique attribué à chaque processus
en cours d'exécution.

**pipe** : Mécanisme permettant de rediriger la sortie d'une commande vers
l'entrée d'une autre, via le caractère `|`.

**prompt** : Invite de commande affichée par le shell, indiquant qu'il attend
une saisie de l'utilisateur.

**processus** : Programme en cours d'exécution en mémoire, identifié par
son PID.

**redirection** : Mécanisme permettant de réorienter les flux d'entrée/sortie
d'une commande vers des fichiers ou d'autres flux (`>`, `>>`, `<`).

**regex** (expression régulière) : Motif de recherche utilisant des symboles
spéciaux pour décrire des chaînes de caractères.

**root** : Super-utilisateur disposant de tous les droits sur le système,
identifié par l'UID 0.

**script** : Fichier texte contenant une suite de commandes à exécuter
séquentiellement par le shell.

**sed** (stream editor) : Outil de traitement de texte en flux, utilisé
principalement pour les substitutions et suppressions.

**shebang** : Première ligne d'un script (`#!/bin/bash`) indiquant au système
quel interpréteur utiliser pour l'exécuter.

**shell** : Programme interpréteur de commandes faisant l'interface entre
l'utilisateur et le noyau du système.

**signal** : Message envoyé à un processus pour lui demander d'effectuer
une action (arrêt, rechargement, pause...).

**SSH** (Secure Shell) : Protocole réseau chiffré permettant une connexion
sécurisée à un serveur distant.

**stderr** (standard error, flux 2) : Flux de sortie réservé aux messages
d'erreur, distinct de la sortie standard.

**stdin** (standard input, flux 0) : Flux d'entrée standard, par défaut
le clavier.

**stdout** (standard output, flux 1) : Flux de sortie standard, par défaut
l'écran.

**sticky bit** : Permission spéciale sur un répertoire (`/tmp`) permettant
uniquement au propriétaire d'un fichier de le supprimer.

**sudo** : Commande permettant à un utilisateur autorisé d'exécuter une
commande avec les droits d'un autre utilisateur (généralement root).

**symlink** (lien symbolique) : Fichier spécial pointant vers un autre fichier
ou répertoire par son chemin. Distinct du hard link.

**systemd** : Système d'initialisation et gestionnaire de services devenu
le standard sur la majorité des distributions Linux modernes.

**terminal** : Application émulant un terminal physique, hébergeant un shell
pour l'interaction en ligne de commande.

**tmux** : Multiplexeur de terminal permettant de gérer plusieurs sessions,
fenêtres et panneaux dans un seul terminal.

**UID** (User ID) : Identifiant numérique unique attribué à chaque utilisateur
du système.

**umask** : Masque appliqué lors de la création de fichiers et répertoires,
déterminant les permissions par défaut.

**WSL** (Windows Subsystem for Linux) : Couche de compatibilité de Windows
permettant d'exécuter un environnement Linux nativement.
