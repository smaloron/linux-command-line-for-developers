# Conclusion

Ce module vous a guidé à travers les quatre piliers de la gestion
réseau en ligne de commande pour un développeur. Vous avez commencé
par les fondements du diagnostic (`ping`, `traceroute`, `dig`, `curl`),
avancé vers l'inspection des ports et des connexions (`ss`, `lsof`,
`nc`), maîtrisé SSH dans toutes ses facettes, et finalement sécurisé
un serveur avec `ufw`.

Voici comment chaque objectif du module est couvert par le contenu
que vous venez d'étudier :

- **Diagnostiquer la connectivité réseau** : traité en partie 1
  (section `ping`, `traceroute`, `dig`) — vous savez maintenant
  distinguer un problème de connectivité pure, un problème DNS, et
  un problème applicatif.

- **Tester et inspecter les ports** : traité en partie 2 (`ss`,
  `lsof`, `nc`) — vous pouvez identifier en quelques secondes quel
  processus occupe un port et si ce port est exposé correctement.

- **Connexions SSH sécurisées avec clés** : traité en partie 3
  — génération de clés, `ssh-copy-id`, `~/.ssh/config`, bonnes
  pratiques de permissions.

- **Transfert de fichiers avec `scp` et `rsync`** : traité en partie 3
  — notamment l'usage de `rsync` pour des déploiements efficaces.

- **Configuration d'un pare-feu avec `ufw`** : traité en partie 4
  — politique de refus par défaut, ouverture ciblée, restrictions
  par IP.

- **Pipeline de débogage réseau structuré** : synthétisé dans les
  exercices finaux de chaque partie et dans le TP — méthode
  systématique de bas en haut de la pile réseau.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Vous lancez `ping -c 3 api.monapp.com` et obtenez
`3 packets transmitted, 3 received`. Mais votre application ne peut
toujours pas joindre l'API. Quelle est la conclusion la plus probable ?

A. Le serveur est éteint
B. Le DNS ne fonctionne pas
C. La connectivité ICMP fonctionne, mais le problème est au niveau
   applicatif (port, service, authentification)
D. Votre connexion réseau est coupée

**Question 2** : Quelle commande permet d'identifier quel processus
utilise le port 8080 sur votre machine ?

A. `ping -p 8080 localhost`
B. `curl http://localhost:8080`
C. `sudo lsof -i :8080`
D. `dig localhost 8080`

**Question 3** : Dans votre fichier `~/.ssh/config`, vous avez défini
un `Host prod` avec les paramètres `HostName`, `User`, `Port` et
`IdentityFile`. Quelle commande simple vous connecte à ce serveur ?

A. `ssh -config prod`
B. `ssh prod`
C. `ssh --use-config prod`
D. `ssh -H prod`

**Question 4** : Vous venez de configurer `ufw` avec la règle
`ufw default deny incoming` puis `ufw allow 80/tcp`. Vous n'avez pas
encore défini de règle pour le port 22. Qu'arrive-t-il si vous activez
`ufw` dans cet état depuis une session SSH distante ?

A. SSH continue de fonctionner, les règles par défaut ne s'appliquent
   pas aux connexions déjà établies
B. Votre session SSH actuelle reste ouverte, mais vous ne pouvez plus
   vous reconnecter une fois déconnecté
C. Le pare-feu est intelligent et détecte que SSH est en cours
   d'utilisation et l'autorise automatiquement
D. SSH est bloqué immédiatement, y compris la session en cours

**Question 5** : Vous voulez synchroniser le répertoire `./dist/` vers
`/var/www/app/` sur un serveur distant en ne transférant que les
fichiers modifiés, sans supprimer les fichiers supplémentaires sur le
serveur. Quelle commande utiliser ?

A. `scp -r ./dist/ prod:/var/www/app/`
B. `rsync -avz ./dist/ prod:/var/www/app/`
C. `rsync -avz --delete ./dist/ prod:/var/www/app/`
D. `curl -T ./dist/ prod:/var/www/app/`

---

### Questions ouvertes

**Question 1** : Décrivez la méthode de diagnostic réseau par couches
que vous appliqueriez si un utilisateur signale que l'application ne
répond plus. Quels outils utiliseriez-vous à chaque étape, dans quel
ordre, et que cherchez-vous à chaque étape ?

**Question 2** : Expliquez pourquoi il est préférable d'authentifier
les connexions SSH par clé plutôt que par mot de passe. Décrivez le
mécanisme de fonctionnement d'une authentification par clé en quelques
phrases.

**Question 3** : Vous déployez une API sur un serveur. L'API tourne
en local sur le port 3000, et Nginx sert de reverse proxy sur les ports
80 et 443. Quelle configuration de pare-feu ufw est-elle adaptée, et
pourquoi le port 3000 ne doit-il pas être ouvert publiquement ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

`ping` utilise ICMP, un protocole de couche réseau. Si `ping` réussit,
la couche réseau fonctionne entre vous et le serveur. Cependant, le
service applicatif (API, base de données, etc.) peut très bien être
arrêté, écouter sur un mauvais port, ou bloquer les connexions pour
d'autres raisons. Le succès de `ping` exclut un problème réseau pur,
mais pas les problèmes de niveau supérieur.

#### Réponse 2 : **C**

`lsof -i :8080` liste tous les fichiers ouverts de type réseau sur
le port 8080, avec le nom du processus et son PID. L'option `-i`
filtre les fichiers réseau, et `:8080` cible le port spécifique.
`ping` ne peut pas cibler un port, `curl` peut tester le service mais
pas identifier le processus, et `dig` concerne la résolution DNS.

#### Réponse 3 : **B**

La directive `Host nom` dans `~/.ssh/config` crée un alias. Une fois
configuré, `ssh prod` suffit — SSH lit le fichier de configuration et
applique automatiquement tous les paramètres définis. C'est l'un des
grands intérêts du fichier de configuration : remplacer des commandes
longues et complexes par des alias courts.

#### Réponse 4 : **B**

Le comportement de `ufw` est précis : les règles s'appliquent aux
nouvelles connexions, pas aux connexions déjà établies. Votre session
SSH en cours reste donc ouverte. Mais dès que vous vous déconnectez,
toute nouvelle tentative de connexion SSH sera bloquée par la règle
`deny incoming` — et il n'y a plus de moyen de se reconnecter à
distance. C'est pourquoi la règle `allow 22` doit être ajoutée avant
d'activer `ufw`.

#### Réponse 5 : **B**

`rsync -avz ./dist/ prod:/var/www/app/` synchronise les fichiers
modifiés sans supprimer les fichiers supplémentaires sur le serveur.
L'option `--delete` (réponse C) supprimerait du serveur les fichiers
absents de la source, ce qui n'est pas souhaité ici. `scp -r` copie
tout systématiquement sans gestion des différences. `curl -T` est pour
des uploads HTTP, pas pour la synchronisation de répertoires.

---

### Réponses aux questions ouvertes

#### Réponse 1

La méthode de diagnostic par couches progresse du bas vers le haut de
la pile réseau.

**Couche réseau** : `ping -c 3 <ip-du-serveur>`. Si ça échoue, le
serveur est éteint ou le réseau entre vous et lui est coupé.

**Couche DNS** : `ping -c 3 <nom-de-domaine>` et `dig <nom-de-domaine>`.
Si le ping IP réussit mais pas le ping par nom, le DNS est en panne.

**Couche transport (ports)** : `nc -zv <serveur> <port>` et
`ss -tlnp | grep <port>` (sur le serveur). Si le port ne répond pas,
le service est arrêté ou écoute sur la mauvaise interface.

**Couche applicative** : `curl -v http://<serveur>:<port>/health`. Si
le port répond mais l'application retourne des erreurs, c'est un
problème de configuration ou de code.

```bash
# Séquence de diagnostic
ping -c 3 10.0.1.5
dig api.monapp.com
nc -zv api.monapp.com 443
curl -v https://api.monapp.com/health
```

#### Réponse 2

L'authentification par mot de passe expose le secret à chaque
connexion : le mot de passe transite (chiffré mais présent) dans le
protocole, et peut être deviné par force brute si l'attaquant peut
tenter des milliers de connexions.

L'authentification par clé repose sur la cryptographie asymétrique :
une clé publique (qu'on peut partager librement) et une clé privée
(qu'on ne partage jamais). La clé publique est déposée sur le serveur
dans `~/.ssh/authorized_keys`. Lors de la connexion, le serveur génère
un défi aléatoire, le chiffre avec la clé publique, et l'envoie au
client. Seul le possesseur de la clé privée peut déchiffrer ce défi
et renvoyer la bonne réponse. Aucun secret ne transite sur le réseau,
et la force brute devient impossible : il faudrait calculer la clé
privée à partir de la clé publique, ce qui est computationnellement
infaisable avec les algorithmes modernes (ED25519, RSA 4096).

#### Réponse 3

La configuration adaptée :

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp    # SSH pour l'administration
sudo ufw allow 80/tcp    # HTTP → redirection vers HTTPS par Nginx
sudo ufw allow 443/tcp   # HTTPS via Nginx
sudo ufw enable
```

Le port 3000 ne doit pas être ouvert publiquement pour plusieurs
raisons. Premièrement, la sécurité : l'API directe ne bénéficie pas
des protections de Nginx (rate limiting, en-têtes de sécurité, WAF).
Deuxièmement, l'architecture : Nginx est le point d'entrée unique,
ce qui simplifie la gestion des certificats SSL, le load balancing
futur, et la journalisation. Troisièmement, si l'on expose l'API
directement, elle est accessible même si Nginx est configuré pour
la bloquer, créant une incohérence dans la politique de sécurité.

---

## Conclusion du module

### Ce que vous avez appris

Vous pouvez maintenant diagnostiquer méthodiquement tout problème
réseau en progressant couche par couche : `ping` pour la connectivité,
`dig` pour le DNS, `nc` et `ss` pour les ports, `curl` pour
l'applicatif. Cette méthode vous fera gagner un temps considérable lors
des incidents de production.

Vous avez appris à utiliser `curl` comme un client HTTP complet :
tester des APIs REST, analyser les en-têtes, combiner avec `jq` pour
traiter le JSON. Ce skill est quotidien dans le développement moderne
où toute architecture repose sur des APIs.

SSH est maintenant votre outil principal d'accès à distance : connexion
par clé, configuration via `~/.ssh/config`, transfert de fichiers avec
`rsync`, tunnels pour accéder aux services internes. Un déploiement
professionnel repose entièrement sur ces fondations.

Enfin, `ufw` vous permet de sécuriser un serveur avec une politique
claire : tout bloquer par défaut, ouvrir uniquement ce qui est
nécessaire, restreindre par IP les services sensibles.

### Aller plus loin

La gestion réseau en Linux va bien au-delà de ce module. Si vous
souhaitez approfondir, explorez `iptables` et `nftables` qui sont les
couches sous-jacentes à `ufw`. Pour les environnements cloud, chaque
fournisseur (AWS, GCP, Azure) offre des groupes de sécurité et des VPC
qui appliquent des concepts similaires. `Wireguard` est le protocole
VPN moderne que vous rencontrerez dans les architectures bastion
contemporaines. Enfin, `mtr` et `Wireshark` sont les outils avancés
pour les analyses réseau approfondies.

### Conseils pour la pratique professionnelle

Adoptez une politique SSH par clé dès le premier serveur, et ne
l'abandonnez jamais. Désactiver l'authentification par mot de passe
SSH devrait être le premier geste sur tout nouveau serveur
(`PasswordAuthentication no` dans `/etc/ssh/sshd_config`).

Pour les déploiements, privilégiez `rsync` à `git pull` en production :
cela sépare proprement le dépôt de code du serveur de production, et
le rollback est trivial (on `rsync` la sauvegarde précédente).

Documentez vos règles de pare-feu dans le code source de votre
infrastructure (un script `setup-firewall.sh` versionné dans Git vaut
mieux qu'une configuration appliquée manuellement et oubliée).

### Ressources complémentaires

- **`man ssh_config`** : documentation complète des options du fichier
  `~/.ssh/config`
- **`man ufw`** : documentation complète d'ufw
- **Explainshell** ([explainshell.com](https://explainshell.com/)) :
  décomposer n'importe quelle commande réseau complexe
- **TLDR pages `ssh`** : `tldr ssh` pour les exemples les plus courants
- **SSH Mastery** (Michael W. Lucas) : le livre de référence sur SSH
- **OverTheWire Bandit** ([overthewire.org](https://overthewire.org/wargames/bandit/)) :
  apprendre le réseau Linux par des défis pratiques

### Mot de fin

La maîtrise des outils réseau distingue un développeur qui déploie
et un développeur qui administre. Les compétences de ce module vous
permettront de prendre la main sur vos serveurs avec confiance, de
diagnostiquer des incidents sans devoir attendre un administrateur
système, et de sécuriser vos déploiements de façon professionnelle.

Continuez à pratiquer : créez une petite VM de test, déployez-y une
application, cassez-la et réparez-la. C'est par l'expérience des pannes
que l'on devient vraiment à l'aise avec les outils réseau.
