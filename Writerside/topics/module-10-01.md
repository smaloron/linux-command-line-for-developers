# Commandes réseau de base

## Introduction

Vous venez de déployer votre application sur un serveur distant, mais
elle ne répond pas. Est-ce un problème de code ? De configuration ? De
réseau ? Avant même d'ouvrir un éditeur, vous devez répondre à une
question simple : est-ce que la machine est joignable ? Si elle ne l'est
pas, tout le reste est inutile.

Pensez aux diagnostics d'une voiture en panne. Un bon mécanicien ne
démonte pas le moteur avant d'avoir vérifié s'il y a de l'essence dans
le réservoir. Il suit une méthode : d'abord les vérifications de base,
puis on remonte la chaîne jusqu'à trouver la panne. Les commandes réseau
Linux fonctionnent de la même façon : on commence par vérifier la
connectivité de base, puis on inspecte la résolution DNS, puis on teste
les protocoles applicatifs.

Ce module vous donne ces outils de diagnostic de base, que vous
utiliserez dans cet ordre précis lors de chaque incident réseau.

### Tester la connectivité avec `ping`

Avez-vous déjà cherché à savoir si quelqu'un était chez lui avant de
sonner à sa porte ? `ping` fait exactement cela avec les serveurs. Il
envoie des petits paquets de données et attend une réponse. Si le
serveur répond, il est joignable. S'il ne répond pas, le problème est
quelque part entre vous et lui.

`ping` utilise le protocole ICMP (Internet Control Message Protocol),
un protocole de couche réseau distinct de TCP et UDP. Il n'établit pas
de connexion — il envoie juste un signal et attend un écho.

```bash
# Envoyer 4 paquets vers un hôte
ping -c 4 google.com

# Résultat typique
PING google.com (142.250.74.142) 56(84) bytes of data.
64 bytes from fra16s52-in-f14.1e100.net: icmp_seq=1 ttl=116 time=12.3 ms
64 bytes from fra16s52-in-f14.1e100.net: icmp_seq=2 ttl=116 time=11.8 ms
64 bytes from fra16s52-in-f14.1e100.net: icmp_seq=3 ttl=116 time=12.1 ms
64 bytes from fra16s52-in-f14.1e100.net: icmp_seq=4 ttl=116 time=12.0 ms

--- google.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3004ms
rtt min/avg/max/mdev = 11.8/12.0/12.3/0.2 ms
```

Les informations à lire dans ce résultat :
- `time=12.3 ms` : la latence aller-retour. Sous 50ms c'est excellent,
  entre 50 et 150ms c'est acceptable pour la plupart des cas, au-delà
  cela peut poser des problèmes pour des applications temps réel.
- `0% packet loss` : aucun paquet perdu. Des pertes indiquent une
  connexion instable.
- L'adresse IP résolue : vous voyez que `google.com` s'est résolu en
  `142.250.74.142`. Si la résolution échoue, `ping` vous le dit.

```bash
# Ping toutes les secondes indéfiniment (Ctrl+C pour arrêter)
ping google.com

# Ping avec un intervalle différent (toutes les 0.2 secondes)
ping -i 0.2 -c 10 192.168.1.1

# Ping vers une adresse IP directement (contourne le DNS)
ping 8.8.8.8
```

> **Note** : Certains serveurs bloquent les requêtes ICMP par politique
> de sécurité. Un `ping` sans réponse ne signifie pas forcément que le
> serveur est éteint — il peut simplement ignorer ces requêtes. C'est
> pourquoi on ne s'arrête pas à `ping` lors d'un diagnostic.

#### Exemple pratique {id="exemple-pratique-ping"}

Scénario : votre application ne peut pas joindre la base de données
PostgreSQL qui tourne sur `db.monserveur.com`.

```bash
# Étape 1 : est-ce que la machine répond ?
ping -c 3 db.monserveur.com

# Si ça répond : le serveur est joignable, le problème est ailleurs
# Si ça ne répond pas : problème réseau ou ICMP bloqué
ping -c 3 192.168.1.50   # tester avec l'IP directe

# Étape 2 : est-ce que le DNS fonctionne ?
dig db.monserveur.com
# (voir section suivante)
```

#### Exercice 1

Votre équipe signale que l'application de staging ne répond plus.
L'adresse du serveur est `staging.monapp.local` (IP : `10.0.1.15`).

En utilisant uniquement `ping`, formulez les deux commandes qui
permettent de distinguer un problème DNS d'un problème de connectivité
réseau pure. Expliquez ce que chaque résultat possible vous apprend.

##### Correction exercice 1 {collapsible="true"}

```bash
# Commande 1 : ping via le nom de domaine
ping -c 3 staging.monapp.local

# Commande 2 : ping via l'adresse IP directe
ping -c 3 10.0.1.15
```

L'interprétation des résultats :

- **Les deux échouent** : problème réseau pur entre vous et le serveur.
  Vérifiez votre connexion réseau, les routes, les éventuels pare-feux.

- **Le ping IP réussit mais le ping nom échoue** : le serveur est
  joignable, mais la résolution DNS est en panne. Vérifiez votre
  serveur DNS, le fichier `/etc/hosts`, ou la configuration DNS locale.

- **Les deux réussissent** : la connectivité ICMP fonctionne.
  Le problème est au niveau applicatif — vérifiez que le service tourne,
  qu'il écoute sur le bon port, et que le pare-feu n'en bloque pas
  l'accès.

- **Ping IP réussit mais avec des pertes** : connexion instable.
  Peut provoquer des timeouts dans votre application.

---

### Tracer le chemin réseau avec `traceroute`

`ping` vous dit si une destination est joignable. `traceroute` vous dit
par où passent vos paquets pour l'atteindre. C'est comme demander un
itinéraire détaillé au lieu de juste savoir si la destination existe.

Chaque ligne représente un "saut" (hop) : un routeur intermédiaire par
lequel transite votre trafic. Si `traceroute` s'arrête à un certain
saut, c'est là que le problème se situe.

```bash
# Tracer le chemin vers une destination
traceroute google.com

# Résultat typique
traceroute to google.com (142.250.74.142), 30 hops max, 60 byte packets
 1  _gateway (192.168.1.1)  0.543 ms  0.489 ms  0.463 ms
 2  10.0.0.1 (10.0.0.1)  2.314 ms  2.287 ms  2.261 ms
 3  * * *
 4  194.149.160.1  8.421 ms  8.395 ms  8.369 ms
 5  72.14.215.165  11.234 ms  10.998 ms  11.102 ms
 6  142.250.74.142  12.342 ms  12.312 ms  12.287 ms

# Alternative plus rapide (utilise UDP au lieu d'ICMP)
tracepath google.com
```

Les `* * *` à la ligne 3 indiquent que ce routeur ne répond pas aux
sondes ICMP — c'est courant et pas nécessairement un problème.

```bash
# Sur certains systèmes, la commande est tracert (Windows)
# ou mtr pour une version interactive en temps réel
mtr google.com
```

---

### Résolution DNS avec `dig` et `host`

Votre application appelle `api.stripe.com` mais elle obtient une erreur
de connexion. Est-ce que le problème vient du réseau, ou de la
résolution du nom de domaine ? `dig` vous donne une réponse précise.

DNS (Domain Name System) est l'annuaire téléphonique d'Internet : il
traduit les noms lisibles (`google.com`) en adresses IP (`142.250.74.142`).
Quand cette traduction échoue ou renvoie une mauvaise adresse, votre
application ne peut pas joindre ses dépendances.

```bash
# Résoudre un nom de domaine
dig google.com

# Résultat simplifié
;; ANSWER SECTION:
google.com.             300     IN      A       142.250.74.142

# Obtenir uniquement l'adresse IP (+short = résultat concis)
dig +short google.com
142.250.74.142

# Interroger un serveur DNS spécifique (ici Google : 8.8.8.8)
dig @8.8.8.8 google.com

# Chercher un enregistrement MX (mail)
dig MX gmail.com

# Chercher un enregistrement CNAME (alias)
dig CNAME www.github.com

# Version simplifiée avec host
host google.com
google.com has address 142.250.74.142
google.com mail is handled by 10 smtp.google.com.
```

Cas d'usage concrets pour un CDA :
- Vérifier que votre sous-domaine pointe bien vers le bon serveur après
  une modification DNS
- Comparer la réponse d'un serveur DNS interne vs externe pour
  diagnostiquer un split-horizon DNS
- Vérifier les enregistrements MX avant de configurer l'envoi d'emails

```bash
# Cas pratique : votre domaine vient d'être configuré
# Vérifier la propagation DNS depuis différents serveurs
dig @8.8.8.8 +short monapp.com      # DNS Google
dig @1.1.1.1 +short monapp.com      # DNS Cloudflare
dig @208.67.222.222 +short monapp.com # DNS OpenDNS

# Si les réponses diffèrent, la propagation DNS est encore en cours
```

#### Exercice 2

Vous devez configurer un sous-domaine `api.monentreprise.com` qui doit
pointer vers `192.168.10.50`. Après avoir demandé au service IT de créer
l'entrée DNS, vous voulez vérifier que la configuration est correcte.

Écrivez les commandes `dig` qui permettent de :
1. Vérifier l'enregistrement A du domaine
2. Vérifier que le résultat est identique sur le DNS Google et Cloudflare
3. Trouver quel serveur DNS fait autorité pour ce domaine

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Vérifier l'enregistrement A (adresse IPv4)
dig A api.monentreprise.com

# Version concise pour un script de vérification
dig +short A api.monentreprise.com
# Doit afficher : 192.168.10.50

# 2. Vérifier la cohérence sur plusieurs serveurs DNS
echo "=== DNS Google ==="
dig @8.8.8.8 +short A api.monentreprise.com

echo "=== DNS Cloudflare ==="
dig @1.1.1.1 +short A api.monentreprise.com

echo "=== DNS local ==="
dig +short A api.monentreprise.com

# Si tous affichent la même IP, la propagation est terminée

# 3. Trouver les serveurs DNS faisant autorité (NS records)
dig NS monentreprise.com

# Puis interroger directement ce serveur autoritaire
# (remplacer ns1.monentreprise.com par le NS trouvé)
dig @ns1.monentreprise.com A api.monentreprise.com
```

Le serveur autoritaire est toujours à jour en premier. Si lui répond
correctement mais que les autres non, c'est que la propagation est en
cours (peut prendre jusqu'à 48h selon le TTL des enregistrements).

---

### Requêtes HTTP avec `curl`

`curl` est probablement l'outil réseau que vous utiliserez le plus
souvent en tant que développeur. Imaginez-le comme un navigateur web
en ligne de commande : il peut faire des requêtes HTTP, HTTPS, FTP,
et une dizaine d'autres protocoles. Mais contrairement à un navigateur,
il est scriptable, sans interface graphique, et parfait pour tester des
APIs.

```bash
# Requête GET simple
curl https://api.github.com/users/torvalds

# Afficher uniquement les en-têtes de réponse
curl -I https://google.com

# Télécharger un fichier (output dans un fichier nommé automatiquement)
curl -O https://releases.example.com/app-v2.1.tar.gz

# Télécharger avec un nom de fichier spécifique
curl -o mon-fichier.tar.gz https://releases.example.com/app-v2.1.tar.gz

# Mode silencieux : supprimer la barre de progression
curl -s https://api.example.com/status

# Suivre les redirections (301, 302...)
curl -L https://bit.ly/raccourci
```

Pour tester des APIs REST (usage quotidien d'un CDA) :

```bash
# Requête POST avec JSON
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"username": "alice", "password": "secret"}' \
  https://api.monapp.com/auth/login

# Requête POST avec un fichier JSON
curl -X POST \
  -H "Content-Type: application/json" \
  -d @payload.json \
  https://api.monapp.com/users

# Requête PUT avec authentification Bearer
curl -X PUT \
  -H "Authorization: Bearer eyJhbGci..." \
  -H "Content-Type: application/json" \
  -d '{"email": "nouveau@email.com"}' \
  https://api.monapp.com/users/42

# Requête DELETE
curl -X DELETE \
  -H "Authorization: Bearer eyJhbGci..." \
  https://api.monapp.com/users/42

# Afficher les en-têtes de réponse ET le corps
curl -v https://api.monapp.com/health

# Mode verbose complet (débogage TLS inclus)
curl -vvv https://api.monapp.com/health
```

Combiner `curl` avec `jq` pour traiter les réponses JSON :

```bash
# Récupérer et formater du JSON
curl -s https://api.github.com/users/torvalds | jq '.'

# Extraire un champ spécifique
curl -s https://api.github.com/users/torvalds | jq '.public_repos'

# Itérer sur un tableau
curl -s https://api.github.com/users/torvalds/repos | \
  jq '.[].name'

# Filtrer et reformater
curl -s "https://jsonplaceholder.typicode.com/users" | \
  jq '.[] | {name: .name, email: .email}'
```

```bash
# Tester un endpoint avec mesure du temps de réponse
curl -w "\nTemps total: %{time_total}s\nCode HTTP: %{http_code}\n" \
  -o /dev/null -s \
  https://api.monapp.com/health
```

#### Exemple pratique {id="exemple-pratique-curl"}

Scénario : vous intégrez une API de paiement Stripe. Avant d'écrire du
code, vous testez l'authentification et un premier appel depuis le
terminal.

```bash
# Tester l'authentification Stripe
curl https://api.stripe.com/v1/charges \
  -u sk_test_VOTRE_CLE_API:

# Créer un PaymentIntent de test
curl https://api.stripe.com/v1/payment_intents \
  -u sk_test_VOTRE_CLE_API: \
  -d amount=2000 \
  -d currency=eur \
  -d "payment_method_types[]"=card

# Parser la réponse pour récupérer l'ID
curl -s https://api.stripe.com/v1/payment_intents \
  -u sk_test_VOTRE_CLE_API: \
  -d amount=2000 \
  -d currency=eur \
  -d "payment_method_types[]"=card | jq '.id'
```

#### Exercice 3

Vous développez un tableau de bord qui affiche les informations d'un
dépôt GitHub public. Utilisez l'API publique GitHub
(`https://api.github.com`) pour :

1. Récupérer les informations du dépôt `torvalds/linux`
2. Extraire uniquement le nombre d'étoiles (`stargazers_count`) et la
   description
3. Lister les 5 premiers contributeurs avec leur login et leur nombre de
   contributions

##### Correction exercice 3 {collapsible="true"}

```bash
# 1. Informations complètes du dépôt
curl -s https://api.github.com/repos/torvalds/linux

# 2. Extraire étoiles et description avec jq
curl -s https://api.github.com/repos/torvalds/linux | \
  jq '{
    stars: .stargazers_count,
    description: .description
  }'

# Résultat attendu :
# {
#   "stars": 183000,
#   "description": "Linux kernel source tree"
# }

# 3. Liste des contributeurs (limité à 5)
curl -s \
  "https://api.github.com/repos/torvalds/linux/contributors?per_page=5" | \
  jq '.[] | {login: .login, contributions: .contributions}'
```

L'option `-s` (silent) supprime la barre de progression, ce qui rend
la sortie propre pour être parsée par `jq`. C'est une bonne pratique
systématique quand on combine `curl` et `jq` dans un script.

---

### Télécharger avec `wget`

`wget` est une alternative à `curl` spécialisée dans le téléchargement.
Il est moins polyvalent que `curl` pour les APIs, mais excelle pour
télécharger des fichiers, surtout en mode récursif ou avec reprise
automatique.

```bash
# Télécharger un fichier
wget https://nodejs.org/dist/v20.0.0/node-v20.0.0-linux-x64.tar.xz

# Télécharger en arrière-plan
wget -b https://releases.example.com/large-file.iso

# Reprendre un téléchargement interrompu
wget -c https://releases.example.com/large-file.iso

# Télécharger silencieusement (pour les scripts)
wget -q -O - https://get.docker.com | sh

# Télécharger un site entier (attention : à utiliser avec parcimonie)
wget -r -l 2 https://docs.example.com
```

## Exercice final

Vous rejoignez une équipe qui signale un problème sur leur serveur de
production. L'application Node.js ne répond plus depuis 10 minutes.
Vous avez accès au serveur, qui est à l'adresse `prod.monapp.com`
(IP : `203.0.113.42`). L'application tourne normalement sur le port
`3000`, derrière un reverse proxy Nginx sur le port `443`.

Rédigez un **script de diagnostic réseau** bash (`diagnose-network.sh`)
qui effectue dans l'ordre :

1. Vérifie que le serveur répond au ping (IP et nom DNS)
2. Compare la résolution DNS locale avec celle de Google (`8.8.8.8`)
3. Teste si le port `443` (HTTPS) répond (sans SSH pour l'instant —
   utilisez `curl`)
4. Teste le health check de l'application (`/api/health`)
5. Produit un résumé lisible avec les résultats de chaque test

Le script doit afficher clairement `[OK]` ou `[ECHEC]` pour chaque
vérification, et retourner un code de sortie non nul si au moins un
test a échoué.

### Correction exercice final {collapsible="true"}

```bash
#!/bin/bash
# diagnose-network.sh — Diagnostic réseau d'un serveur de production

set -euo pipefail

HOST="prod.monapp.com"
IP="203.0.113.42"
HEALTH_URL="https://${HOST}/api/health"
FAILURES=0

# Couleurs pour lisibilité
OK="[OK]"
FAIL="[ECHEC]"

echo "=== Diagnostic réseau : ${HOST} ==="
echo "Date : $(date)"
echo ""

# Fonction utilitaire pour afficher le résultat
check() {
    local description="$1"
    local result="$2"

    if [ "$result" -eq 0 ]; then
        echo "${OK} ${description}"
    else
        echo "${FAIL} ${description}"
        FAILURES=$((FAILURES + 1))
    fi
}

# Étape 1 : ping sur le nom DNS
echo "--- Test de connectivité ---"
ping -c 3 -q "${HOST}" > /dev/null 2>&1
check "Ping DNS (${HOST})" $?

# Ping sur l'IP directe
ping -c 3 -q "${IP}" > /dev/null 2>&1
check "Ping IP (${IP})" $?

# Étape 2 : comparaison DNS local vs Google
echo ""
echo "--- Résolution DNS ---"
DNS_LOCAL=$(dig +short A "${HOST}" 2>/dev/null | head -1)
DNS_GOOGLE=$(dig @8.8.8.8 +short A "${HOST}" 2>/dev/null | head -1)

echo "DNS local : ${DNS_LOCAL:-non résolu}"
echo "DNS Google (8.8.8.8) : ${DNS_GOOGLE:-non résolu}"

if [ "${DNS_LOCAL}" = "${DNS_GOOGLE}" ] && [ -n "${DNS_LOCAL}" ]; then
    echo "${OK} DNS cohérent entre local et Google"
elif [ -z "${DNS_LOCAL}" ]; then
    echo "${FAIL} DNS local ne résout pas ${HOST}"
    FAILURES=$((FAILURES + 1))
else
    echo "${FAIL} DNS incohérent : local=${DNS_LOCAL}, Google=${DNS_GOOGLE}"
    FAILURES=$((FAILURES + 1))
fi

# Étape 3 : test du port 443 (HTTPS)
echo ""
echo "--- Test des ports ---"
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" \
    --connect-timeout 5 \
    -L "https://${HOST}" 2>/dev/null || echo "000")
if [ "${HTTP_CODE}" != "000" ]; then
    echo "${OK} Port 443 HTTPS répond (code HTTP : ${HTTP_CODE})"
else
    echo "${FAIL} Port 443 HTTPS ne répond pas"
    FAILURES=$((FAILURES + 1))
fi

# Étape 4 : health check de l'application
echo ""
echo "--- Test applicatif ---"
HEALTH_RESPONSE=$(curl -s --connect-timeout 5 \
    -w "\n%{http_code}" \
    "${HEALTH_URL}" 2>/dev/null || echo -e "\n000")

HEALTH_CODE=$(echo "${HEALTH_RESPONSE}" | tail -1)
HEALTH_BODY=$(echo "${HEALTH_RESPONSE}" | head -n -1)

if [ "${HEALTH_CODE}" = "200" ]; then
    echo "${OK} Health check répond (200)"
    echo "Corps de la réponse : ${HEALTH_BODY}"
else
    echo "${FAIL} Health check échoue (code : ${HEALTH_CODE})"
    FAILURES=$((FAILURES + 1))
fi

# Étape 5 : résumé
echo ""
echo "=== RÉSUMÉ ==="
if [ "${FAILURES}" -eq 0 ]; then
    echo "Tous les tests sont passés. Le problème est probablement"
    echo "applicatif (logs, processus, mémoire)."
    exit 0
else
    echo "${FAILURES} test(s) en échec."
    echo "Commencer par résoudre les échecs dans l'ordre listés"
    echo "ci-dessus."
    exit 1
fi
```

Ce script illustre plusieurs bonnes pratiques : `set -euo pipefail` pour
la robustesse, une fonction utilitaire pour éviter la répétition,
un compteur d'échecs pour le code de retour, et des séparations visuelles
pour la lisibilité. En production, on pourrait l'enrichir en envoyant
les résultats vers un système de monitoring ou de notification.

## Conclusion de la partie

Cette partie vous a donné les quatre outils fondamentaux du diagnostic
réseau en ligne de commande. `ping` pour la connectivité de base, `dig`
pour la résolution DNS, `traceroute` pour tracer les chemins réseau, et
`curl` pour tester les protocoles applicatifs.

La méthode est aussi importante que les outils : on progresse toujours
du bas de la pile réseau vers le haut. On vérifie d'abord si la machine
répond (couche réseau), puis si le DNS fonctionne (couche résolution),
puis si les ports sont ouverts (couche transport), puis si l'application
répond correctement (couche applicative). Cette approche systématique
évite de passer des heures à chercher un bug dans le code alors que le
problème vient d'un enregistrement DNS mal configuré.
