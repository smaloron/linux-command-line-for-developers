# Les flux standard et les redirections

## Introduction

Pensez à un robinet d'eau. L'eau vient d'un tuyau d'arrivée, sort
par un bec, et si elle déborde, elle s'écoule par un drain d'urgence.
Une commande Linux fonctionne de la même façon : elle a une arrivée
de données (l'entrée standard), un bec principal (la sortie standard)
et un drain pour les messages d'erreur (la sortie d'erreur standard).

Ce que rend le système si souple, c'est que vous pouvez rebrancher
ces tuyaux à volonté. Vous pouvez faire couler la sortie d'une
commande dans un fichier plutôt qu'à l'écran, ou alimenter une
commande depuis un fichier plutôt que depuis le clavier. Ce
rebrangage s'appelle la **redirection**.

Dans cette partie, vous allez comprendre comment fonctionne ce
système de plomberie, et surtout comment l'utiliser pour automatiser
des traitements et construire des scripts robustes.

---

### Les trois flux standard

Que se passe-t-il exactement quand vous tapez une commande dans un
terminal ? Comment la commande sait-elle où lire ses données et où
écrire ses résultats ? Et pourquoi les messages d'erreur et les
résultats normaux semblent-ils parfois se mélanger à l'écran ?

Tout programme Linux dispose, dès son lancement, de trois canaux
de communication ouverts automatiquement par le système d'exploitation.
Ces trois canaux sont appelés les **flux standard** et portent chacun
un numéro d'identification.

```
stdin  (0) : entrée standard   → le clavier par défaut
stdout (1) : sortie standard   → l'écran par défaut
stderr (2) : sortie d'erreur   → l'écran par défaut
```

La commande `cat` en est un exemple parfait : sans argument, elle
lit `stdin` (ce que vous tapez au clavier) et recopie chaque ligne
sur `stdout` (l'écran). Les messages "fichier introuvable" que vous
voyez quand une commande échoue transitent eux par `stderr`.

```mermaid
graph LR
    clavier["Clavier\n(stdin 0)"] --> commande["Commande"]
    commande --> ecran_out["Écran\n(stdout 1)"]
    commande --> ecran_err["Écran\n(stderr 2)"]
```

Le fait que `stdout` et `stderr` aboutissent tous deux à l'écran
par défaut peut prêter à confusion. Mais ils restent deux canaux
distincts — et c'est précisément ce qui vous permet de les traiter
différemment.

#### Exemple pratique {id="exemple-pratique-1"}

Lancez ces deux commandes et observez la différence :

```bash
# stdout : ls écrit la liste sur stdout
ls /etc

# stderr : ls écrit le message d'erreur sur stderr
ls /repertoire_inexistant
```

Ces deux sorties semblent identiques à l'écran. Mais elles empruntent
des canaux différents — et vous allez apprendre à les séparer.

#### Exercice 1

Lancez la commande suivante :

```bash
ls /etc /dossier_inexistant
```

Vous observez deux types de lignes dans la sortie. Identifiez
lesquelles proviennent de `stdout` et lesquelles proviennent de
`stderr`. Comment le distinguer sans redirection ?

##### Correction exercice 1 {collapsible="true"}

La commande `ls /etc /dossier_inexistant` produit deux sorties
simultanément :

- Les lignes qui listent le contenu de `/etc` proviennent de
  `stdout` : la commande a réussi pour ce chemin.
- La ligne `ls: cannot access '/dossier_inexistant': No such file or
  directory` provient de `stderr` : la commande a échoué pour ce
  chemin.

Pour le distinguer, vous pouvez rediriger l'une des deux sorties
vers `/dev/null` et observer ce qu'il reste :

```bash
# On cache stdout, seul stderr s'affiche
ls /etc /dossier_inexistant 1>/dev/null

# On cache stderr, seul stdout s'affiche
ls /etc /dossier_inexistant 2>/dev/null
```

C'est une technique très utile pour isoler les erreurs dans un script.

---

### Les redirections de sortie

Comment éviter de perdre le résultat d'une longue commande ? Comment
garder une trace des erreurs d'un script ? Les redirections de sortie
répondent à ces besoins en changeant la destination d'un flux.

La syntaxe de base utilise le caractère `>` pour rediriger `stdout`
vers un fichier :

```bash
# Redirige stdout vers un fichier (écrase le fichier existant)
ls -lah > liste_fichiers.txt

# Redirige stdout vers un fichier (ajoute à la fin)
echo "Entrée ajoutée" >> journal.txt

# Redirige stderr vers un fichier
ls /dossier_inexistant 2> erreurs.txt

# Redirige stderr vers stdout (les deux vont au même endroit)
ls /dossier_inexistant 2>&1

# Redirige stdout ET stderr vers un fichier
ls /etc /dossier_inexistant &> tout.txt

# Envoie stdout vers /dev/null (l'ignorer)
commande_verbeuse > /dev/null
```

Le tableau suivant récapitule les opérateurs de redirection de
sortie :

| Opérateur | Signification |
|-----------|--------------|
| `>`       | Redirige stdout vers fichier (écrase) |
| `>>`      | Redirige stdout vers fichier (ajoute) |
| `2>`      | Redirige stderr vers fichier (écrase) |
| `2>>`     | Redirige stderr vers fichier (ajoute) |
| `&>`      | Redirige stdout et stderr vers fichier |
| `2>&1`    | Redirige stderr vers là où va stdout |

```mermaid
graph LR
    commande["Commande"] -->|"stdout (1)"| fichier["fichier.txt"]
    commande -->|"stderr (2)"| erreurs["erreurs.txt"]
```

Le `/dev/null` mérite une attention particulière : c'est un fichier
spécial qui absorbe tout ce qu'on lui envoie, sans jamais se remplir.
Rediriger vers `/dev/null`, c'est faire disparaître silencieusement
une sortie dont on n'a pas besoin.

```bash
# Lancer une commande sans voir sa sortie ni ses erreurs
commande_bruyante &>/dev/null

# Fréquent dans les scripts cron pour éviter les mails
0 2 * * * /home/user/backup.sh &>/dev/null
```

#### Exemple pratique {id="exemple-pratique-2"}

Voici un cas concret : vous voulez capturer les logs d'une
compilation, en séparant ce qui réussit de ce qui échoue.

```bash
# Compilation d'un projet (exemple avec make)
make build > build_output.txt 2> build_errors.txt

# Ensuite, vérifier s'il y a eu des erreurs
if [ -s build_errors.txt ]; then
    echo "Des erreurs ont été détectées :"
    cat build_errors.txt
else
    echo "Compilation réussie."
fi
```

#### Exercice 2

Vous devez capturer la sortie de la commande `find /etc -name "*.conf"`
dans un fichier `configs.txt`, tout en envoyant les éventuelles
erreurs de permission dans un fichier `erreurs_find.txt`.
Écrivez la commande complète.

##### Correction exercice 2 {collapsible="true"}

```bash
find /etc -name "*.conf" > configs.txt 2> erreurs_find.txt
```

Explication de chaque partie :
- `find /etc -name "*.conf"` : cherche tous les fichiers `.conf`
  sous `/etc`
- `> configs.txt` : envoie `stdout` (la liste des fichiers trouvés)
  dans `configs.txt`
- `2> erreurs_find.txt` : envoie `stderr` (les "Permission denied")
  dans `erreurs_find.txt`

Vous pouvez vérifier le résultat :

```bash
# Voir les fichiers trouvés
wc -l configs.txt

# Voir les erreurs éventuelles
cat erreurs_find.txt
```

---

### Les redirections d'entrée

Jusqu'ici, nous avons redirigé les sorties. Mais il est aussi
possible de changer l'**entrée** d'une commande : au lieu de lire
depuis le clavier, la commande lit depuis un fichier. Cela permet
d'automatiser des traitements sans intervention humaine.

```bash
# Lire stdin depuis un fichier
sort < noms.txt

# Équivalent à :
sort noms.txt
# (mais la forme avec < est parfois utile avec des commandes
# qui n'acceptent pas de nom de fichier en argument)
```

La redirection d'entrée est particulièrement utile avec le
**here document** (`<<EOF`), qui permet d'injecter un bloc de
texte multiligne directement dans `stdin` depuis le script :

```bash
# Écrire un fichier de configuration sans éditeur
cat > /tmp/config.env << EOF
DB_HOST=localhost
DB_PORT=5432
DB_NAME=myapp
DB_USER=appuser
EOF

# Passer des commandes SQL à un client en ligne de commande
mysql -u root -p my_database << EOF
SELECT COUNT(*) FROM users;
SELECT * FROM logs WHERE created_at > NOW() - INTERVAL 1 DAY;
EOF
```

Le mot-clé `EOF` (End Of File) est une convention — vous pouvez
utiliser n'importe quel mot tant qu'il est identique en ouverture
et en fermeture.

#### Exemple pratique {id="exemple-pratique-3"}

Dans les scripts de déploiement, le here document est très courant
pour créer des fichiers de configuration à la volée :

```bash
#!/bin/bash
# Génère la configuration Nginx pour une application

app_name="myapp"
domain="myapp.example.com"
port=3000

cat > /etc/nginx/sites-available/${app_name} << EOF
server {
    listen 80;
    server_name ${domain};

    location / {
        proxy_pass http://localhost:${port};
        proxy_set_header Host \$host;
        proxy_set_header X-Real-IP \$remote_addr;
    }
}
EOF

echo "Configuration Nginx générée pour ${domain}"
```

Notez le `\$host` : le `\` échappe le `$` pour éviter que Bash
l'interprète comme une variable du script.

#### Exercice 3

Écrivez une commande qui lit le fichier `/etc/passwd` en entrée,
trie les lignes par ordre alphabétique, et écrit le résultat dans
un fichier `passwd_trie.txt`. Utilisez la syntaxe avec `<` pour
la redirection d'entrée.

##### Correction exercice 3 {collapsible="true"}

```bash
sort < /etc/passwd > passwd_trie.txt
```

Vous pouvez aussi enchaîner les redirections : `<` pour l'entrée
et `>` pour la sortie sur la même ligne. Le shell les traite
indépendamment.

Vérification :

```bash
# Vérifier que le fichier a été créé et a du contenu
wc -l passwd_trie.txt

# Vérifier que le tri est effectif (les premières lignes)
head -5 passwd_trie.txt
```

Variante utile en pratique :

```bash
# Trier et ne garder que les noms d'utilisateurs (premier champ)
cut -d: -f1 < /etc/passwd | sort > users_trie.txt
```

---

## Exercice final

Vous administrez un serveur web. Votre fichier de logs
`/var/log/nginx/access.log` contient des milliers de lignes
au format suivant :

```
192.168.1.10 - - [01/Jan/2025:10:00:01 +0000] "GET /api/users HTTP/1.1" 200 512
10.0.0.5 - - [01/Jan/2025:10:00:02 +0000] "POST /api/login HTTP/1.1" 401 128
192.168.1.10 - - [01/Jan/2025:10:00:03 +0000] "GET /api/data HTTP/1.1" 404 64
```

En utilisant uniquement les redirections (sans pipe pour l'instant),
réalisez les trois opérations suivantes de manière indépendante :

1. Créez un fichier `acces_complet.txt` contenant l'intégralité des
   logs (simulez avec un `cat` du fichier de logs).
2. Créez un fichier `erreurs_nginx.txt` en capturant les erreurs
   qui surviendraient si le fichier de log n'existait pas (utilisez
   un chemin inexistant pour tester).
3. Créez un fichier `rapport.txt` en y injectant un en-tête via
   here document, suivi du nombre de lignes du fichier de logs.

### Correction exercice final {collapsible="true"}

```bash
# 1. Copier les logs dans un nouveau fichier
cat /var/log/nginx/access.log > acces_complet.txt

# 2. Capturer les erreurs (le fichier n'existe pas)
cat /var/log/nginx/access.log.inexistant 2> erreurs_nginx.txt
# → erreurs_nginx.txt contiendra :
# cat: /var/log/nginx/access.log.inexistant: No such file or directory

# 3. Créer un rapport avec en-tête via here document
cat > rapport.txt << EOF
=== Rapport d'analyse des logs Nginx ===
Date de génération : $(date)
Serveur : $(hostname)
========================================
EOF

# Ajouter le nombre de lignes au rapport (avec >>)
wc -l < /var/log/nginx/access.log >> rapport.txt

# Vérifier le résultat
cat rapport.txt
```

Points importants de cette correction :

- Le `$(date)` et le `$(hostname)` dans le here document sont
  interprétés par le shell au moment de l'exécution.
- Le `>>` en fin de script permet d'ajouter au fichier déjà créé
  par le here document, sans l'écraser.
- Le `wc -l < fichier` compte les lignes en lisant le fichier
  sur `stdin`.

---

## Conclusion de la partie

Dans cette partie, vous avez découvert les trois flux standard de
Linux — `stdin`, `stdout` et `stderr` — et comment les rediriger
vers des fichiers ou depuis des fichiers.

Vous savez maintenant que `>` écrase, `>>` ajoute, `2>` capture
les erreurs, et `&>` capture tout. Vous avez vu comment `/dev/null`
permet d'ignorer silencieusement une sortie, et comment le here
document `<< EOF` permet d'injecter du contenu multiligne dans une
commande.

Ces outils sont les fondements de tout script Shell robuste. Dans
la partie suivante, vous allez franchir un cap supplémentaire en
apprenant à brancher des commandes les unes sur les autres avec les
pipes.
