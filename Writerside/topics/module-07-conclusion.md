# Conclusion du module 7

Ce module vous a guidé à travers l'un des systèmes les plus fondamentaux
de Linux : la gestion des permissions et de la propriété des fichiers.
Vous avez commencé par apprendre à lire les permissions affichées par
`ls -l`, compris la logique des trois catégories (user, group, others)
et des trois types de droits (read, write, execute). Vous avez ensuite
appris à les modifier avec `chmod` en notation symbolique et octale,
maîtrisé `chown` pour ajuster la propriété, et découvert les permissions
spéciales (`setuid`, `setgid`, `sticky bit`) ainsi que l'`umask`.

## Reprise des objectifs

**Lire et interpréter les permissions** — Partie 1 : vous savez
maintenant décoder `-rwxr-xr--` en un coup d'oeil et comprendre ce
que chaque bit signifie pour les fichiers ordinaires et les répertoires.

**Modifier les permissions avec `chmod`** — Partie 1 : vous maîtrisez
les deux notations. La symbolique (`chmod u+x`) pour les modifications
ciblées, l'octale (`chmod 644`) pour les définitions précises. Vous
connaissez les valeurs de référence : `755` pour les scripts et
répertoires, `644` pour les fichiers de contenu, `600` pour les secrets.

**Changer le propriétaire avec `chown` et `chgrp`** — Partie 2 :
vous savez corriger la propriété après une installation root, résoudre
les conflits UID/GID dans Docker, et configurer la propriété d'un
serveur de déploiement.

**Comprendre les permissions spéciales** — Partie 2 : vous comprenez
pourquoi `/usr/bin/passwd` peut fonctionner sans droits root (`setuid`),
comment `setgid` sur un répertoire évite les problèmes de groupe dans
les équipes, et pourquoi `/tmp` utilise le `sticky bit`.

**Configurer l'`umask`** — Partie 2 : vous savez lire et modifier
l'umask pour définir des permissions par défaut adaptées à votre
contexte de déploiement.

**Appliquer les bonnes pratiques** — TP : vous avez mis en pratique
l'ensemble de ces notions dans un scénario réaliste de sécurisation
d'un serveur de production.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Quelle commande affiche les permissions d'un fichier
sous forme détaillée ?

A. `ls -a fichier`
B. `chmod -l fichier`
C. `ls -l fichier`
D. `stat-p fichier`

---

**Question 2** : Un fichier a les permissions `-rw-r-----`. Quel est
son équivalent en notation octale ?

A. `655`
B. `640`
C. `644`
D. `620`

---

**Question 3** : Vous souhaitez que tous les fichiers créés dans le
répertoire `/srv/projet` héritent automatiquement du groupe `devteam`.
Quelle commande appliquer sur ce répertoire ?

A. `chmod +t /srv/projet`
B. `chown :devteam /srv/projet`
C. `chmod g+s /srv/projet`
D. `chmod u+s /srv/projet`

---

**Question 4** : Vous avez un umask de `027`. Quelles permissions auront
les nouveaux fichiers créés ?

A. `rw-rw-rw-` (666)
B. `rw-r-x---` (650)
C. `rw-r-----` (640)
D. `rwx------` (700)

---

**Question 5** : Laquelle de ces commandes modifie récursivement le
propriétaire ET le groupe de tout un répertoire ?

A. `chgrp -R www-data:nginx /var/www/`
B. `chmod -R 755 /var/www/`
C. `chown -R www-data /var/www/`
D. `chown -R www-data:nginx /var/www/`

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre la permission d'exécution
(`x`) sur un fichier ordinaire et sur un répertoire. Donnez un exemple
concret de situation où cette distinction est importante.

**Question 2** : Vous déployez une application Docker avec un volume
monté et obtenez l'erreur `Permission denied` dans les logs du
conteneur. Quelles sont les causes probables et comment les résoudre ?

**Question 3** : Quelle est la différence entre `chmod 755` (notation
octale) et `chmod u=rwx,g=rx,o=rx` (notation symbolique) ? Y a-t-il une
situation où l'une est préférable à l'autre ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`ls -l fichier` affiche les permissions sous la forme `-rwxr-xr--`, la
propriété (user et groupe), la taille, la date et le nom du fichier.
`ls -a` affiche les fichiers cachés. `chmod` modifie les permissions,
ne les affiche pas. `stat` affiche des métadonnées mais n'est pas
la commande habituelle pour les permissions.

#### Réponse 2 : **B**

`-rw-r-----` se décompose en `rw-` = 6 (user), `r--` = 4 (group),
`---` = 0 (others), soit `640`. Rappel : `r=4`, `w=2`, `x=1`.
`655` correspondrait à `rw-r-xr-x`, `644` à `rw-r--r--`.

#### Réponse 3 : **C**

`chmod g+s` active le bit `setgid` sur le répertoire. Avec ce bit,
tous les nouveaux fichiers créés dans `/srv/projet` héritent du groupe
du répertoire (`devteam`), peu importe le groupe primaire de
l'utilisateur qui crée le fichier. `chmod +t` active le sticky bit
(protection contre la suppression), pas l'héritage de groupe.

#### Réponse 4 : **C**

Avec `umask 027`, les permissions des nouveaux fichiers sont :
`666 - 027 = 640`, soit `rw-r-----`. Le `0` de l'umask ne retire
aucun droit pour l'owner (`rw-`), le `2` retire l'écriture pour
le groupe (`r--`), et le `7` retire tous les droits pour others
(`---`). Pour les répertoires, ce serait `777 - 027 = 750`.

#### Réponse 5 : **D**

`chown -R www-data:nginx /var/www/` modifie récursivement propriétaire
ET groupe. `chgrp` ne modifie que le groupe et sa syntaxe est
`chgrp groupe fichier` (pas `user:groupe`). `chmod` modifie les
permissions, pas la propriété.

---

### Réponses aux questions ouvertes

#### Réponse 1

Sur un **fichier ordinaire**, le bit `x` permet de l'exécuter comme
un programme (`./script.sh`, `python app.py`). Sans ce bit, le noyau
refusera de lancer le fichier avec `Permission denied`.

Sur un **répertoire**, le bit `x` permet d'y entrer (`cd`) et
d'accéder aux fichiers qu'il contient. Sans `x` sur un répertoire,
même si vous connaissez le chemin exact d'un fichier à l'intérieur,
vous ne pouvez pas y accéder. La permission `r` seule sur un répertoire
permet uniquement de lister les noms de fichiers (`ls`), mais pas d'y
accéder.

Exemple concret : un serveur Nginx a besoin de `x` sur chaque répertoire
du chemin `/var/www/html/` pour pouvoir servir les fichiers. Si un seul
répertoire intermédiaire manque de `x`, Nginx obtient `403 Forbidden`
même si les fichiers HTML ont les bonnes permissions.

#### Réponse 2

L'erreur `Permission denied` dans Docker avec un volume monté a deux
causes fréquentes :

Première cause : l'UID de l'utilisateur dans le conteneur ne correspond
pas à celui du propriétaire des fichiers sur l'hôte. Par exemple,
les fichiers de l'hôte appartiennent à `alice` (UID=1000), mais
l'utilisateur dans le conteneur a l'UID=1001. La solution est soit
d'aligner les UID (`chown -R 1001:1001 ./data/` côté hôte), soit
de créer un utilisateur dans le conteneur avec l'UID de l'hôte
(`RUN useradd --uid 1000 appuser`), soit d'utiliser `--user $(id -u)`
au lancement du conteneur.

Deuxième cause : les permissions du répertoire monté ne donnent pas
d'accès en écriture à l'utilisateur du conteneur. Vérifier avec
`ls -la` et ajuster avec `chmod`.

#### Réponse 3

`chmod 755` et `chmod u=rwx,g=rx,o=rx` produisent exactement le
même résultat final : `rwxr-xr-x`. La différence réside dans la
sémantique de l'opération.

La notation octale (`chmod 755`) est une **définition absolue** :
elle écrase toutes les permissions existantes et les remplace par
exactement celles spécifiées. Si le fichier avait `rwxrwxrwx`, il
aura `rwxr-xr-x` après `chmod 755`.

La notation symbolique avec `=` est aussi absolue pour le groupe
concerné, mais avec `+` ou `-`, elle est **relative** : `chmod g+x`
ajoute `x` pour le groupe sans toucher aux autres bits. C'est son
principal avantage.

La notation octale est préférable quand on veut définir une
configuration précise et reproductible (dans un script de déploiement
par exemple). La notation symbolique avec `+`/`-` est préférable pour
une modification ciblée sans risquer de toucher aux autres permissions.

---

## Conclusion du module

### Ce que vous avez appris

Ce module vous a apporté une compétence fondamentale du développement
sous Linux : comprendre et maîtriser les permissions Unix. Vous n'êtes
plus démuni face à un `Permission denied` — vous savez diagnostiquer
d'où vient le problème et le corriger avec précision.

Vous avez intégré le modèle conceptuel des trois catégories et des
trois droits, les valeurs de référence (`755`, `644`, `600`, `700`),
la différence entre propriété et permissions, et les cas d'usage
professionnels : scripts de déploiement, clés SSH, serveurs web,
volumes Docker.

Les permissions spéciales (`setuid`, `setgid`, `sticky bit`) et
l'`umask` complètent cette maîtrise pour les situations plus complexes :
répertoires de travail collaboratifs, applications système, configuration
d'un serveur de production sécurisé.

### Aller plus loin

Les ACL (Access Control Lists) permettent d'aller au-delà du modèle
à trois catégories, en définissant des règles pour des utilisateurs ou
groupes spécifiques sans modifier la structure user/group/others. La
commande `getfacl`/`setfacl` vous permettra d'explorer ce sujet.

Les capabilities Linux (`man 7 capabilities`) offrent une alternative
plus fine au `setuid root` : elles permettent de donner à un programme
uniquement les privilèges système dont il a besoin, sans lui donner
tous les droits root.

Enfin, SELinux et AppArmor sont des systèmes de contrôle d'accès
obligatoire (MAC) qui ajoutent une couche de sécurité supplémentaire
par-dessus les permissions Unix traditionnelles.

### Conseils pour la pratique professionnelle

Adoptez le principe du moindre privilège : donnez toujours les droits
minimaux nécessaires au bon fonctionnement, jamais plus. Un fichier
qui n'a pas besoin d'être exécutable ne doit pas avoir le bit `x`.
Un fichier qui ne doit être lu que par le propriétaire ne doit pas
avoir de droits pour le groupe ou les autres.

Méfiez-vous de `chmod -R 777` : c'est souvent la "solution" proposée
quand on ne comprend pas le problème réel. Elle règle le symptôme en
créant une faille de sécurité. Prenez le temps d'identifier la vraie
cause.

Documentez les permissions de vos déploiements dans un script versionné.
Ainsi, si les permissions sont altérées accidentellement, vous pouvez
les restaurer en une commande.

### Ressources complémentaires

- Pages man : `man chmod`, `man chown`, `man umask`, `man setfacl`
- The Linux Documentation Project, section permissions :
  [tldp.org/LDP/abs/html/files.html](https://tldp.org/LDP/abs/html/files.html)
- Comprendre les ACL Linux :
  [wiki.archlinux.org/title/Access_Control_Lists](https://wiki.archlinux.org/title/Access_Control_Lists)
- Sécurité Docker et permissions :
  [docs.docker.com/engine/security/](https://docs.docker.com/engine/security/)
- Linux capabilities :
  [man7.org/linux/man-pages/man7/capabilities.7.html](https://man7.org/linux/man-pages/man7/capabilities.7.html)

### Mot de fin

Les permissions Unix peuvent sembler austères au premier abord, mais
elles reflètent une philosophie simple et puissante : chaque ressource
a un propriétaire, des règles claires définissent qui peut y accéder,
et le système les fait respecter sans exception. Maîtriser ce système
vous donnera confiance pour déployer et sécuriser vos applications sur
n'importe quel serveur Linux. Vous avez franchi une étape importante —
la suite vous attend dans le module suivant.
