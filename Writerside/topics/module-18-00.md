# Module 18 – Sécurité de base

## Introduction

### Un serveur sans sécurité, c'est une maison sans porte

Imaginez que vous venez de déployer votre première application web sur
un serveur Linux. Vous êtes fier du résultat : l'application fonctionne,
les utilisateurs peuvent s'y connecter, tout semble parfait. Puis, trois
semaines plus tard, vous recevez un e-mail de votre hébergeur : votre
serveur envoie des milliers de spams et mine de la cryptomonnaie à votre
insu. Votre serveur a été compromis.

Ce scénario n'est pas hypothétique. Il arrive chaque jour, y compris à
des développeurs expérimentés qui ont négligé quelques règles de sécurité
fondamentales. La bonne nouvelle : la majorité des intrusions exploitent
des failles connues et évitables avec des mesures simples.

La sécurité d'un serveur Linux repose sur plusieurs couches
complémentaires. On parle de "défense en profondeur" : chaque couche
ralentit ou bloque un attaquant, de sorte qu'aucune faille isolée ne
suffise à compromettre l'ensemble du système. Dans ce module, vous allez
construire ces couches une par une, de la gestion des droits utilisateurs
jusqu'au chiffrement des communications.

### L'analogie du coffre-fort en agence bancaire

Une agence bancaire ne se protège pas uniquement avec un coffre-fort
robuste. Elle combine plusieurs mécanismes : la porte d'entrée verrouillée
la nuit, les caméras de surveillance, les agents de sécurité, les alarmes,
les procédures d'accès avec badges, et bien sûr le coffre lui-même. Si un
voleur passe la porte d'entrée (car quelqu'un l'a laissée ouverte), il
reste bloqué par la porte de la salle des coffres, puis par le coffre
lui-même. Aucune couche n'est infaillible seule, mais leur combinaison
rend l'intrusion extrêmement difficile.

Votre serveur Linux fonctionne de la même façon. La configuration SSH
est votre porte d'entrée, le pare-feu est votre agent de sécurité qui
filtre les visiteurs, les permissions des fichiers sont vos portes
internes, et le certificat SSL/TLS est le sceau d'authentification qui
garantit que les communications ne sont pas interceptées.

### Pourquoi la sécurité est une compétence CDA incontournable

Dans le référentiel du Concepteur Développeur d'Applications, la sécurité
n'est pas une option réservée aux spécialistes. Tout développeur qui
déploie une application sur un serveur est responsable de sa sécurisation.
Les entreprises s'attendent à ce que vous sachiez :

- configurer un serveur de façon à limiter la surface d'attaque,
- protéger les accès SSH avec des clés plutôt que des mots de passe,
- mettre en place HTTPS pour chiffrer les échanges avec les utilisateurs,
- maintenir le système à jour pour corriger les failles connues.

Ces compétences sont également évaluées lors d'entretiens techniques.
Savoir expliquer pourquoi on désactive l'authentification par mot de
passe en SSH ou comment fonctionne un certificat TLS est un signal fort
de maturité professionnelle.

Ce module ne vous transformera pas en expert en cybersécurité — c'est
un domaine à part entière. Mais il vous donnera les fondations solides
pour déployer des applications dans des conditions acceptables, et la
capacité à comprendre et appliquer des recommandations de sécurité plus
avancées lorsque vous en aurez besoin.

## Objectifs du module

Au terme de ce module, vous serez capable de :

- Appliquer les bonnes pratiques de gestion des droits utilisateurs sur
  un serveur Linux, en évitant notamment de travailler avec le compte
  root au quotidien.
- Sécuriser l'accès SSH à un serveur en configurant l'authentification
  par clé et en désactivant les options dangereuses.
- Configurer et utiliser le pare-feu `ufw` pour contrôler les ports
  exposés par votre serveur.
- Obtenir et installer un certificat SSL/TLS gratuit avec Let's Encrypt
  et Certbot sur un serveur Nginx.
- Mettre en place le renouvellement automatique des certificats.
- Diagnostiquer et corriger les problèmes de sécurité courants sur un
  serveur de déploiement.
