# Conclusion du module 18

## Récapitulatif des acquis

Ce module vous a accompagné dans la mise en place d'un socle de sécurité
pour un serveur Linux de déploiement. Vous êtes partis d'un serveur
vierge (ou mal configuré) et avez appliqué couche après couche les
pratiques fondamentales qui distinguent un déploiement professionnel
d'une mise en ligne négligée.

Les deux parties du module ont chacune contribué à un aspect distinct :
la partie 1 (Bonnes pratiques) a posé les bases de la gestion des accès
en appliquant le principe du moindre privilège, en sécurisant SSH et en
configurant le pare-feu. La partie 2 (Certificats SSL/TLS) a complété
ce dispositif en ajoutant le chiffrement des communications avec Let's
Encrypt et Certbot, permettant de déployer une application accessible en
HTTPS avec renouvellement automatique des certificats.

Le TP a simulé une situation réaliste d'intervention sur un serveur
dont la sécurité avait été négligée — ce type de situation est courant
dans la carrière d'un développeur qui reprend un projet existant.

## Objectifs du module : bilan

Voici comment les objectifs annoncés en introduction sont couverts par
ce module :

**Appliquer les bonnes pratiques de gestion des droits** : couvert dans
la partie 1, section "Travailler sans root" et dans les exercices 1 et 2.
Vous avez créé des comptes dédiés, configuré sudo de façon restrictive,
et automatisé cette configuration dans le script de sécurisation du TP.

**Sécuriser l'accès SSH** : couvert dans la partie 1, section "Sécuriser
SSH". Vous avez généré des clés Ed25519, déployé les clés publiques, et
modifié `sshd_config` pour désactiver root et les mots de passe.

**Configurer ufw** : couvert dans la partie 1, section "Pare-feu avec
ufw". Vous avez vu les politiques par défaut, les règles par port et par
IP source, et vous avez appliqué ces connaissances dans le TP.

**Obtenir et configurer un certificat SSL/TLS** : couvert dans la partie
2, sections "Obtenir un certificat avec Certbot" et "Configurer Nginx
comme reverse proxy HTTPS". Vous avez installé Certbot, obtenu un
certificat et configuré Nginx pour un reverse proxy sécurisé.

**Mettre en place le renouvellement automatique** : couvert dans la
partie 2, section "Renouvellement automatique des certificats". Vous
avez compris le fonctionnement du timer systemd et des hooks de
déploiement.

**Diagnostiquer et corriger les problèmes courants** : couvert dans les
exercices finaux des deux parties et dans la correction du TP.

---

## Auto-évaluation

### Questions à choix multiples

**Question 1** : Pourquoi est-il déconseillé de travailler en root
au quotidien sur un serveur Linux ?

A. Parce que root ne peut pas lancer certaines applications
B. Parce que les fichiers créés par root ont des permissions trop
   restrictives par défaut
C. Parce qu'une erreur ou une commande malveillante exécutée en root
   peut avoir des conséquences irréversibles sur tout le système
D. Parce que SSH ne supporte pas les connexions root

---

**Question 2** : Vous souhaitez désactiver l'authentification par
mot de passe en SSH. Dans quel ordre devez-vous effectuer ces opérations ?

A. Modifier sshd_config, redémarrer SSH, puis configurer les clés SSH
B. Configurer les clés SSH, vérifier la connexion par clé, modifier
   sshd_config, redémarrer SSH, puis tester depuis un nouveau terminal
C. Désactiver SSH, configurer les clés, puis réactiver SSH
D. Modifier sshd_config, configurer les clés SSH, puis redémarrer SSH

---

**Question 3** : Quelle commande permet d'autoriser le trafic HTTP
(port 80) avec ufw ?

A. `ufw open 80`
B. `iptables -A INPUT -p tcp --dport 80 -j ACCEPT`
C. `ufw allow 80/tcp`
D. `ufw permit http`

---

**Question 4** : Un certificat Let's Encrypt expire après :

A. 1 an
B. 2 ans
C. 6 mois
D. 90 jours

---

**Question 5** : Dans une configuration Nginx reverse proxy, l'en-tête
`X-Forwarded-For` sert à :

A. Chiffrer les communications entre Nginx et l'application backend
B. Transmettre à l'application l'adresse IP réelle du client d'origine
C. Autoriser les connexions WebSocket
D. Activer la compression gzip dans les réponses

---

### Questions ouvertes

**Question 1** : Expliquez la différence entre l'authentification SSH
par mot de passe et l'authentification par clé. Pourquoi la seconde
est-elle préférée pour sécuriser un serveur de production ?

**Question 2** : Vous déployez une API Node.js sur un serveur avec
Nginx. L'API écoute sur le port 3000. Décrivez la configuration ufw
appropriée et expliquez pourquoi le port 3000 ne doit pas être directement
ouvert dans le pare-feu.

**Question 3** : Let's Encrypt émet des certificats valables 90 jours,
alors que d'autres autorités de certification commerciales en émettent
valables 1 ou 2 ans. Quel avantage sécuritaire apporte une durée de
validité courte ?

---

## Corrections des auto-évaluations {collapsible="true"}

### Réponses aux QCM

#### Réponse 1 : **C**

Travailler en root signifie que chaque commande dispose des droits
les plus élevés. Une faute de frappe (`rm -rf /tmp /` au lieu de
`/tmp/`) ou un script mal écrit peut détruire des fichiers système
critiques de façon irréversible. De plus, si un attaquant prend le
contrôle de la session, il obtient immédiatement le contrôle total
du système.

#### Réponse 2 : **B**

L'ordre est critique pour ne pas se couper l'accès au serveur.
Il faut d'abord s'assurer que la connexion par clé fonctionne, puis
seulement désactiver les mots de passe. Si l'on désactive les mots
de passe sans avoir de clé fonctionnelle, on ne peut plus se connecter.

#### Réponse 3 : **C**

La syntaxe correcte pour ufw est `ufw allow 80/tcp` ou
`ufw allow http`. La commande `iptables` est l'outil bas niveau
sous-jacent que ufw abstrait. `ufw open` et `ufw permit` ne sont
pas des commandes ufw valides.

#### Réponse 4 : **D**

Les certificats Let's Encrypt sont valables 90 jours. Cette courte
durée est intentionnelle : elle force l'automatisation du
renouvellement (ce que Certbot gère via son timer systemd) et
limite la durée pendant laquelle un certificat compromis reste
exploitable.

#### Réponse 5 : **B**

Quand Nginx agit en reverse proxy, les connexions à l'application
backend viennent de `localhost`, pas du client original. L'en-tête
`X-Forwarded-For` transmet à l'application l'adresse IP réelle
du client, ce qui est nécessaire pour les logs, le rate limiting
ou les règles métier basées sur la géolocalisation.

---

### Réponses aux questions ouvertes

#### Réponse 1

L'authentification par mot de passe SSH est vulnérable aux attaques
par force brute : des robots automatisés tentent des millions de
combinaisons login/mot de passe jusqu'à en trouver un valide. Un mot
de passe, même fort, peut être trouvé ou deviné.

L'authentification par clé repose sur un problème mathématique
asymétrique : la clé privée (sur votre machine) et la clé publique
(sur le serveur) sont liées de telle façon qu'on peut prouver posséder
la clé privée sans jamais la transmettre. Il est mathématiquement
infaisable de retrouver la clé privée à partir de la clé publique avec
les capacités de calcul actuelles.

Sur un serveur de production, on préfère les clés car : la force brute
devient inutile (une clé de 256 bits ne peut pas être devinée), la
transmission du secret est supprimée (le mot de passe transite sur le
réseau, la clé privée ne sort jamais de votre machine), et on peut
révoquer un accès en supprimant simplement la clé publique du fichier
`authorized_keys`.

```bash
# Génération d'une clé
ssh-keygen -t ed25519 -C "description"

# Déploiement
ssh-copy-id -i ~/.ssh/id_ed25519.pub user@serveur

# Désactivation des mots de passe dans sshd_config
PasswordAuthentication no
```

#### Réponse 2

Il faut configurer ufw pour n'autoriser que les ports accessibles
depuis l'internet public : SSH (22), HTTP (80), HTTPS (443).
Le port 3000 de Node.js ne doit pas avoir de règle ufw.

```bash
sudo ufw default deny incoming
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
sudo ufw enable
```

Le port 3000 n'est pas ouvert parce que l'architecture est la suivante :
Nginx reçoit les requêtes HTTPS sur le port 443 et les transmet en
interne à Node.js via `proxy_pass http://localhost:3000`. Node.js
est ainsi protégé derrière Nginx : il n'est jamais exposé directement
à internet. Ouvrir le port 3000 dans ufw doublerait la surface d'attaque
inutilement et permettrait de contourner Nginx (et donc les en-têtes
de sécurité, la terminaison SSL, les logs centralisés, etc.).

#### Réponse 3

Une durée de validité courte limite la fenêtre d'exploitation si un
certificat est compromis. Avec un certificat valable 2 ans, si la clé
privée est volée ou si le domaine change de propriétaire, le certificat
frauduleux reste exploitable jusqu'à 2 ans (sauf révocation explicite).
Avec 90 jours, ce délai maximal est réduit d'autant.

La durée courte force aussi l'automatisation du renouvellement : les
administrateurs ne peuvent pas laisser le renouvellement manuel "pour
plus tard" et oublier. Les outils comme Certbot ont été conçus dès
l'origine pour fonctionner de façon entièrement automatique, ce qui
réduit le risque d'expiration accidentelle. Enfin, des certificats
renouvelés fréquemment signifient que les clés cryptographiques sont
régulièrement remplacées, ce qui réduit la valeur d'une clé ancienne
potentiellement compromise.

---

## Conclusion du module

### Ce que vous avez appris

Au terme de ce module, vous maîtrisez les fondamentaux de la sécurité
d'un serveur Linux de déploiement. Vous savez créer des utilisateurs
avec des droits adaptés, interdire les connexions SSH non sécurisées,
contrôler les flux réseau avec un pare-feu et chiffrer les communications
avec HTTPS.

Ces compétences couvrent les objectifs définis en introduction : vous
êtes capable d'appliquer le principe du moindre privilège, de sécuriser
SSH avec des clés Ed25519, de configurer ufw pour ne laisser ouverts
que les ports nécessaires, d'obtenir et installer un certificat Let's
Encrypt avec Certbot, et de mettre en place un renouvellement automatique
fiable. Le TP vous a permis de rassembler toutes ces pratiques dans
un contexte professionnel réaliste.

### Aller plus loin

La sécurité est un domaine vaste. Parmi les sujets que vous pourrez
explorer après ce module : Fail2ban (blocage automatique des IP qui
multiplient les tentatives de connexion échouées), les Content Security
Policy HTTP (CSP) pour protéger les utilisateurs de votre application,
les audits automatisés avec Lynis (scanner de sécurité pour Linux), la
rotation et la gestion des secrets avec HashiCorp Vault, et les
certifications professionnelles comme CompTIA Security+ pour approfondir
la cybersécurité de façon structurée.

### Conseils pour la pratique professionnelle

Intégrez ces pratiques dans votre workflow dès la création de chaque
nouveau serveur, pas après le premier incident. Créez-vous un script
personnel de sécurisation initiale que vous maintenez à jour et que vous
appliquez systématiquement. Notez tous les accès SSH dans un gestionnaire
de mots de passe ou un coffre-fort partagé d'équipe. Configurez des
alertes pour les expirations de certificats même si le renouvellement
est automatique — un timer défaillant sans supervision peut passer
inaperçu. Enfin, testez régulièrement vos sauvegardes : une sécurité
parfaite ne dispense pas d'avoir des backups opérationnels en cas
d'incident.

### Ressources complémentaires

- Guide officiel Ubuntu Server Security :
  https://ubuntu.com/server/docs/security-introduction

- Certbot documentation officielle :
  https://certbot.eff.org/docs/

- Mozilla SSL Configuration Generator (templates Nginx/Apache) :
  https://ssl-config.mozilla.org/

- Lynis — auditeur de sécurité Linux open source :
  https://cisofy.com/lynis/

- Fail2ban documentation :
  https://www.fail2ban.org/wiki/index.php/Main_Page

- OWASP Linux Security Cheat Sheet :
  https://cheatsheetseries.owasp.org/

- SSLLabs Server Test (tester votre configuration HTTPS) :
  https://www.ssllabs.com/ssltest/

### Mot de fin

Vous venez de franchir une étape importante. La sécurité est souvent
perçue comme une contrainte ou un domaine réservé aux experts, mais
vous avez démontré que les fondamentaux sont accessibles et que leur
application est directement gratifiante : un serveur bien configuré
est un serveur sur lequel on peut travailler avec sérénité. Continuez
à appliquer ces pratiques systématiquement, et elles deviendront
des réflexes professionnels qui feront la différence.
