# Partie 1 — Utilisateurs et identités sous Linux

## Introduction

Qui êtes-vous pour Linux ? Ce n'est pas une question philosophique :
c'est la première chose que le noyau vérifie avant chaque opération.
Ouvrir un fichier, lancer un processus, écrire dans un répertoire —
tout commence par "qui demande ?".

Pensez à un hôtel. Quand vous arrivez à la réception, on vous donne
une clé de chambre. Cette clé vous identifie auprès du système :
vous pouvez entrer dans votre chambre, mais pas dans celle du 307.
Vous pouvez utiliser la piscine (ouverte à tous les clients), mais
pas accéder aux réserves du restaurant. Linux fonctionne sur le même
principe : chaque utilisateur reçoit une identité, et cette identité
détermine ce qu'il peut ou ne peut pas faire.

Dans cette partie, vous allez apprendre à lire et interpréter les
identités Linux, à comprendre comment elles sont stockées, et à
utiliser les commandes qui vous permettent de naviguer dans ce
système.

---

### Qui suis-je ? Les commandes d'identification

Commençons par le commencement : comment savoir avec quel utilisateur
vous êtes connecté, et quels sont vos droits ?

#### La commande `whoami`

La question la plus simple mérite la réponse la plus simple.

```bash
whoami
```

```
alice
```

`whoami` affiche simplement le nom de l'utilisateur courant. C'est
utile lorsque vous êtes connecté via SSH et que vous avez des doutes
sur l'identité active, ou lorsque vous écrivez un script qui doit
connaître son contexte d'exécution.

#### La commande `id`

`id` est la version enrichie de `whoami`. Elle affiche non seulement
votre nom, mais aussi vos identifiants numériques et vos groupes.

```bash
id
```

```
uid=1001(alice) gid=1001(alice) groupes=1001(alice),4(adm),
27(sudo),1002(developers)
```

Décortiquons cette sortie :

- `uid=1001(alice)` : l'**UID** (User ID) est le véritable
  identifiant de l'utilisateur pour Linux. Le nom "alice" n'est
  qu'un alias lisible ; Linux utilise le numéro 1001 en interne.
- `gid=1001(alice)` : le **GID** (Group ID) est le groupe principal
  de l'utilisateur. Par défaut, Linux crée un groupe portant le même
  nom que l'utilisateur.
- `groupes=...` : la liste de tous les groupes auxquels appartient
  l'utilisateur. Ici, alice appartient à son groupe principal, au
  groupe `adm` (accès aux logs), au groupe `sudo` (peut utiliser
  sudo) et au groupe `developers` (groupe métier).

Vous pouvez aussi vérifier l'identité d'un autre utilisateur :

```bash
id bob
```

```
uid=1002(bob) gid=1002(bob) groupes=1002(bob),1002(developers)
```

```bash
# Afficher uniquement l'UID
id -u

# Afficher uniquement le GID principal
id -g

# Afficher uniquement les groupes
id -G
```

#### Les commandes `who` et `w`

Ces deux commandes montrent les utilisateurs actuellement connectés
au système, ce qui est utile sur un serveur partagé.

```bash
who
```

```
alice    pts/0        2024-03-15 09:23 (192.168.1.42)
bob      pts/1        2024-03-15 10:05 (192.168.1.87)
```

`w` est plus verbeux et affiche en plus la charge système et ce que
chaque utilisateur est en train de faire :

```bash
w
```

```
 10:15:23 up 12 days,  3:42,  2 users,  load average: 0.12, 0.08, 0.05
USER     TTY      FROM             LOGIN@   IDLE JCPU   PCPU WHAT
alice    pts/0    192.168.1.42     09:23    0.00s  0.12s  0.02s w
bob      pts/1    192.168.1.87     10:05    8:42   0.05s  0.05s vim app.js
```

---

### Sous le capot : `/etc/passwd` et `/etc/shadow`

Saviez-vous que la liste de tous les utilisateurs de votre système
est stockée dans un simple fichier texte ? C'est l'une des
philosophies fondamentales d'Unix : tout est fichier.

#### Le fichier `/etc/passwd`

```bash
cat /etc/passwd
```

Chaque ligne représente un utilisateur et contient 7 champs séparés
par des `:`.

```
alice:x:1001:1001:Alice Martin,,,:/home/alice:/bin/bash
```

Voici la signification de chaque champ :

```
alice      : nom de l'utilisateur
x          : mot de passe (x = stocké dans /etc/shadow)
1001       : UID
1001       : GID principal
Alice Martin,,, : informations GECOS (nom complet, téléphone...)
/home/alice: répertoire personnel
/bin/bash  : shell de connexion
```

Vous remarquerez aussi des utilisateurs système dans ce fichier :

```
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
postgres:x:109:116:PostgreSQL administrator,,,:/var/lib/postgresql:/bin/bash
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
```

Ces utilisateurs ne sont pas des personnes réelles : ils servent à
faire tourner des services (Nginx, PostgreSQL...) avec des droits
limités. Le shell `/usr/sbin/nologin` signifie qu'on ne peut pas
ouvrir de session interactive avec cet utilisateur.

<note>
Le fichier `/etc/passwd` est lisible par tous les utilisateurs.
C'est voulu : de nombreux programmes ont besoin de résoudre les noms
d'utilisateurs. Les mots de passe, eux, sont dans `/etc/shadow`
qui n'est lisible que par root.
</note>

#### Le fichier `/etc/shadow`

```bash
sudo cat /etc/shadow
```

```
alice:$6$rounds=656000$sel...$hash...:19800:0:99999:7:::
```

Les champs importants :

- Le hash du mot de passe (algorithme SHA-512 avec sel)
- La date du dernier changement de mot de passe
- Les paramètres d'expiration du mot de passe

<warning>
Ne modifiez jamais `/etc/shadow` directement. Utilisez toujours la
commande `passwd` pour changer les mots de passe.
</warning>

#### Exemple pratique {id="exemple-pratique-1"}

Voici comment utiliser `/etc/passwd` pour trouver des informations
sur les utilisateurs du système :

```bash
# Lister tous les utilisateurs avec un shell de connexion réel
grep -v "nologin\|false" /etc/passwd | cut -d: -f1,3,7

# Trouver les utilisateurs avec un UID > 1000 (utilisateurs humains)
awk -F: '$3 >= 1000 && $3 < 65534 {print $1, $3}' /etc/passwd

# Vérifier si un utilisateur existe
grep "^alice:" /etc/passwd
```

Diagramme de la structure de `/etc/passwd` :

```mermaid
graph LR
    A["/etc/passwd"] --> B["nom:x:UID:GID:info:home:shell"]
    B --> C["alice:x:1001:1001:Alice:/home/alice:/bin/bash"]
    C --> D["UID 1001 = alice"]
    C --> E["GID 1001 = groupe alice"]
    C --> F["/home/alice = home dir"]
    C --> G["/bin/bash = shell"]
```

#### Exercice 1

Vous êtes connecté sur un serveur de développement et vous devez
faire un état des lieux rapide. Répondez aux questions suivantes
en utilisant uniquement les commandes vues dans cette section :

1. Affichez votre nom d'utilisateur, votre UID et la liste de vos
   groupes.
2. Listez tous les utilisateurs actuellement connectés au serveur,
   avec leur activité en cours.
3. Combien d'utilisateurs "humains" (UID >= 1000) existent sur le
   système ? Listez leurs noms.
4. Quel shell utilise l'utilisateur `www-data` ?

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Nom, UID et groupes de l'utilisateur courant
id

# 2. Utilisateurs connectés et leur activité
w

# 3. Utilisateurs humains (UID >= 1000, hors nobody à 65534)
awk -F: '$3 >= 1000 && $3 < 65534 {print $1, "uid="$3}' /etc/passwd

# 4. Shell de www-data
grep "^www-data:" /etc/passwd | cut -d: -f7
# Résultat attendu : /usr/sbin/nologin
```

**Explication point 3** : la commande `awk` lit le fichier
`/etc/passwd` en utilisant `:` comme séparateur de champs (`-F:`).
Le troisième champ (`$3`) est l'UID. On filtre les UID entre 1000
et 65533 car `nobody` (UID 65534) est un utilisateur système
spécial.

**Explication point 4** : le shell `/usr/sbin/nologin` signifie
que l'utilisateur `www-data` ne peut pas ouvrir de session
interactive. C'est une bonne pratique de sécurité pour les comptes
de service.

---

### Changer d'utilisateur : `su`

La commande `su` (Substitute User) permet de changer d'utilisateur
dans un terminal. C'est utile pour tester ce qu'un utilisateur
peut ou ne peut pas faire.

```bash
# Se connecter en tant que bob
su bob

# Retourner à l'utilisateur précédent
exit
```

```bash
# Se connecter avec un environnement complet (shell de login)
# Charge le .bashrc et le .profile de l'utilisateur cible
su - bob
```

La différence entre `su bob` et `su - bob` est importante :

- `su bob` change l'utilisateur mais conserve l'environnement
  actuel (variables PATH, répertoire courant, etc.)
- `su - bob` simule une vraie connexion : charge les fichiers de
  configuration de bob, se place dans son répertoire personnel

```bash
# Se connecter en root (déconseillé, voir section sudo)
su -
# ou
su - root
```

<tip>
Sur Ubuntu et Debian, le compte root n'a pas de mot de passe défini
par défaut. Pour passer à root, utilisez `sudo su -` ou `sudo -i`
plutôt que `su -`.
</tip>

Voici un diagramme illustrant les différents contextes d'exécution :

```mermaid
graph TD
    A["Terminal alice (uid=1001)"] --> B{"su ou sudo ?"}
    B --> C["su bob\nchangement d'utilisateur\n(mot de passe de bob)"]
    B --> D["sudo commande\néléve les droits\npour une commande\n(mot de passe d'alice)"]
    C --> E["Contexte bob\nuid=1002"]
    D --> F["Commande exécutée\nen tant que root\nuid=0"]
    E --> G["exit\nretour à alice"]
    F --> G
```

#### Exercice 2

Dans cet exercice, vous allez comparer les deux formes de `su`.
Créez d'abord un utilisateur de test (ou utilisez un utilisateur
existant), puis :

1. Utilisez `su testuser` et affichez les variables `$HOME`,
   `$USER` et `$PATH`. Notez les valeurs.
2. Quittez avec `exit`, puis utilisez `su - testuser` et affichez
   les mêmes variables. Comparez les résultats.
3. Expliquez pourquoi cette différence peut causer des problèmes
   si on utilise `su` sans le tiret dans un script de déploiement.

##### Correction exercice 2 {collapsible="true"}

```bash
# Sans tiret : l'environnement d'alice est conservé
su testuser
echo "HOME=$HOME"    # Affiche /home/alice (!)
echo "USER=$USER"    # Affiche testuser
echo "PATH=$PATH"    # Contient les chemins d'alice
exit

# Avec tiret : environnement de testuser chargé
su - testuser
echo "HOME=$HOME"    # Affiche /home/testuser
echo "USER=$USER"    # Affiche testuser
echo "PATH=$PATH"    # Chemins de testuser (différents !)
exit
```

**Pourquoi cela pose problème dans un script ?**

Imaginons un script de déploiement qui fait `su deploy` pour
exécuter des commandes avec l'utilisateur `deploy`. Si le PATH
n'est pas rechargé, des commandes comme `npm` ou `python` pointent
vers les versions de l'utilisateur courant, pas celles configurées
pour `deploy`. Un script qui fonctionne sur le poste d'un développeur
peut échouer mystérieusement sur le serveur.

La règle : **dans les scripts de déploiement, toujours utiliser
`su -` pour avoir un environnement propre et prévisible.**

---

## Exercice final

Vous rejoignez une équipe qui gère un serveur de développement
partagé. Votre responsable vous demande d'établir un rapport sur
l'état des comptes utilisateurs du serveur avant d'effectuer un
audit de sécurité.

Rédigez les commandes permettant de produire les informations
suivantes :

1. La liste de tous les utilisateurs humains (UID >= 1000 et < 65534)
   avec leur UID, leur GID principal et leur shell.
2. Pour chaque utilisateur humain trouvé, vérifiez s'il est
   actuellement connecté au serveur.
3. La liste des utilisateurs de service (UID < 1000, hors root)
   avec leur shell — identifiez ceux qui ont un shell de connexion
   réel (ce qui peut être une faille de sécurité).
4. Identifiez les utilisateurs dont le répertoire personnel
   n'existe pas sur le disque (cela peut indiquer des comptes
   orphelins ou mal configurés).

Regroupez les commandes dans un script lisible avec des commentaires.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# audit_users.sh - Audit des comptes utilisateurs
set -euo pipefail

echo "=== AUDIT DES UTILISATEURS ==="
echo ""

# 1. Utilisateurs humains (UID 1000-65533)
echo "--- Utilisateurs humains ---"
awk -F: '$3 >= 1000 && $3 < 65534 {
    printf "%-15s uid=%-6s gid=%-6s shell=%s\n", $1, $3, $4, $7
}' /etc/passwd

echo ""

# 2. Utilisateurs actuellement connectés
echo "--- Utilisateurs humains connectés ---"
# Récupère les utilisateurs humains
human_users=$(
    awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' /etc/passwd
)

# Compare avec who
connected=$(who | awk '{print $1}' | sort -u)

for user in $human_users; do
    if echo "$connected" | grep -q "^${user}$"; then
        echo "$user : CONNECTE"
    else
        echo "$user : non connecté"
    fi
done

echo ""

# 3. Utilisateurs de service avec un shell réel
echo "--- Comptes de service avec shell de connexion (audit sécu) ---"
awk -F: '$3 > 0 && $3 < 1000 &&
    $7 != "/usr/sbin/nologin" &&
    $7 != "/bin/false" &&
    $7 != "/sbin/nologin" {
    printf "ATTENTION: %-15s uid=%-5s shell=%s\n", $1, $3, $7
}' /etc/passwd

echo ""

# 4. Comptes dont le répertoire home n'existe pas
echo "--- Comptes avec répertoire home manquant ---"
while IFS=: read -r username _ uid _ _ homedir _; do
    # On se concentre sur les utilisateurs humains
    if [ "$uid" -ge 1000 ] && [ "$uid" -lt 65534 ]; then
        if [ ! -d "$homedir" ]; then
            echo "ORPHELIN: $username -> $homedir (absent)"
        fi
    fi
done < /etc/passwd

echo ""
echo "=== FIN DU RAPPORT ==="
```

**Points clés de la correction :**

La section 3 est celle qui a le plus de valeur en termes de
sécurité. Un compte de service (comme `www-data` ou `daemon`) qui
dispose d'un shell interactif peut potentiellement être utilisé
pour ouvrir une session si quelqu'un trouve ou force son mot de
passe. Ces comptes doivent avoir `/usr/sbin/nologin` comme shell.

La section 4 identifie des comptes qui ont été créés mais dont
le répertoire personnel a été supprimé manuellement — ce qui
arrive lors de dépréciations d'accès faites à la hâte. Ces comptes
sont potentiellement dangereux car ils existent toujours dans le
système.

## Conclusion de la partie

Dans cette partie, vous avez découvert la mécanique fondamentale des
identités Linux. Chaque utilisateur possède un UID unique, appartient
à un ou plusieurs groupes, et ces informations sont stockées dans des
fichiers texte lisibles (`/etc/passwd`) ou protégés (`/etc/shadow`).

Les commandes `whoami`, `id`, `who` et `w` vous permettent de
diagnostiquer rapidement le contexte d'exécution — une compétence
indispensable pour déboguer des problèmes de permissions. La commande
`su` vous permet de changer de contexte utilisateur, avec ou sans
rechargement complet de l'environnement.

Dans la prochaine partie, vous apprendrez à créer et gérer des
utilisateurs et des groupes, ce qui vous donnera la capacité de
configurer finement les accès à vos applications et services.
