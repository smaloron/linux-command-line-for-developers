# Logs avec journalctl

## Introduction

Un service qui ne fonctionne pas sans laisser de trace, c'est
cauchemardesque. Heureusement, systemd intègre un système de journaux
centralisé : le **journal systemd**, accessible via la commande
`journalctl`. Là où les anciennes distributions Linux éparpillaient
les logs dans de nombreux fichiers texte dans `/var/log`, systemd
collecte tous les messages dans un format binaire structuré, avec des
métadonnées riches (priorité, service source, horodatage précis,
PID, etc.).

Imaginez un journal de bord sur un navire. Chaque événement est
consigné avec la date, l'heure, le nom du marin responsable, et une
description. `journalctl` est votre façon de consulter ce journal,
avec la possibilité de filtrer par période, par membre d'équipage,
par gravité de l'événement, ou de suivre les nouvelles entrées en
temps réel. C'est souvent le premier endroit où chercher quand quelque
chose ne fonctionne pas sur un serveur.

### Consulter les journaux de base

Sans argument, `journalctl` affiche l'ensemble des logs depuis le
démarrage du système. C'est rarement ce dont on a besoin ; les
options de filtrage sont essentielles.

```bash
# Afficher tous les logs (depuis le début, démarrage actuel)
journalctl

# Navigation : comme dans "less"
# j/k ou flèches : ligne par ligne
# Ctrl+F / Ctrl+B : page par page
# G : aller à la fin
# g : aller au début
# /motif : rechercher
# q : quitter
```

<tip>
Par défaut, `journalctl` affiche les logs dans le paginateur `less`.
Vous pouvez désactiver ce comportement avec `--no-pager` pour
rediriger la sortie vers d'autres commandes : `journalctl --no-pager | grep "error"`.
</tip>

### Filtrer par service

C'est le filtre le plus courant en pratique. L'option `-u`
(pour "unit") permet de ne voir que les logs d'un service particulier.

```bash
# Logs d'un service spécifique
journalctl -u nginx

# Logs de plusieurs services en même temps
journalctl -u nginx -u postgresql

# Logs depuis le démarrage du système actuel uniquement
# (ignore les démarrages précédents)
journalctl -u nginx -b

# Afficher les N dernières lignes (comme tail)
journalctl -u nginx -n 50

# Suivre les logs en temps réel (comme tail -f)
journalctl -u nginx -f
```

### Filtrer par période

```bash
# Depuis une date/heure spécifique
journalctl --since "2024-01-15 10:00:00"

# Jusqu'à une date/heure
journalctl --until "2024-01-15 12:00:00"

# Intervalle de temps
journalctl --since "2024-01-15 10:00:00" \
           --until "2024-01-15 11:00:00"

# Syntaxe relative très pratique
journalctl --since "1 hour ago"
journalctl --since "yesterday"
journalctl --since "2 days ago" --until "1 day ago"

# Combiner avec un service
journalctl -u nginx --since "1 hour ago"
```

### Filtrer par priorité (niveau de gravité)

Les messages de logs ont des niveaux de priorité correspondant
aux niveaux syslog standards :

```
@startuml
skinparam backgroundColor #FAFAFA
skinparam defaultFontSize 12

rectangle "Niveaux de priorité (du plus grave au moins grave)" {
    rectangle "0 emerg\nSystème inutilisable" as emerg #red
    rectangle "1 alert\nAction immédiate requise" as alert #orangered
    rectangle "2 crit\nErreur critique" as crit #orange
    rectangle "3 err\nErreur" as err #lightsalmon
    rectangle "4 warning\nAvertissement" as warn #lightyellow
    rectangle "5 notice\nEvent notable" as notice #lightblue
    rectangle "6 info\nInformation" as info #lightgreen
    rectangle "7 debug\nDébogage" as debug #lavender

    emerg -down-> alert
    alert -down-> crit
    crit -down-> err
    err -down-> warn
    warn -down-> notice
    notice -down-> info
    info -down-> debug
}
@enduml
```

```bash
# Afficher uniquement les erreurs et niveaux plus graves
journalctl -p err

# Afficher les avertissements et plus graves
journalctl -p warning

# Plage de priorités (de warning à err)
journalctl -p warning..err

# Combiner avec un service
journalctl -u nginx -p err --since "today"
```

#### Exemple pratique {id="exemple-pratique-3"}

Voici un pipeline complet pour diagnostiquer rapidement un serveur
qui a des problèmes :

```bash
# 1. Voir toutes les erreurs du système depuis hier
journalctl -p err --since "yesterday" --no-pager

# 2. Voir les erreurs d'un service spécifique ce matin
journalctl -u postgresql -p err \
    --since "today 08:00:00" --no-pager

# 3. Suivre en temps réel les logs d'un service
#    pendant qu'on le redémarre pour diagnostiquer
sudo systemctl restart nginx &
journalctl -u nginx -f

# 4. Compter le nombre d'erreurs par service
journalctl -p err --since "today" --no-pager \
    | grep -oP '_SYSTEMD_UNIT=\K[^,]+' \
    | sort | uniq -c | sort -rn
```

### Les démarrages précédents

Le journal systemd conserve les logs des démarrages précédents du
système, ce qui est précieux pour diagnostiquer des problèmes
survenus avant un redémarrage.

```bash
# Lister tous les démarrages disponibles
journalctl --list-boots

# Résultat type :
# -2 abc123def456... Mon 2024-01-13 ...
# -1 def456ghi789... Sun 2024-01-14 ...
#  0 ghi789jkl012... Mon 2024-01-15 ...

# Consulter les logs du démarrage précédent
journalctl -b -1

# Consulter les erreurs du démarrage d'avant-hier
journalctl -b -2 -p err

# Logs d'un service lors du démarrage précédent
journalctl -u monapp -b -1
```

#### Exercice 1

Apprenez à naviguer dans les journaux de votre système :

1. Affichez les 20 dernières lignes de logs de Nginx avec
   `journalctl`
2. Affichez uniquement les messages de niveau `err` et plus graves
   du démarrage actuel, toutes unités confondues
3. Affichez les logs de SSH des deux dernières heures
4. Lancez la commande `journalctl -u nginx -f` et dans un autre
   terminal, effectuez une requête avec `curl http://localhost`.
   Observez ce qui apparaît dans les logs en temps réel.

##### Correction exercice 1 {collapsible="true"}

```bash
# 1. Les 20 dernières lignes de logs de Nginx
journalctl -u nginx -n 20

# 2. Erreurs et niveaux plus graves du démarrage actuel
journalctl -b -p err

# 3. Logs SSH des deux dernières heures
# Le nom du service SSH peut être "ssh" ou "sshd" selon la distrib
journalctl -u ssh --since "2 hours ago"
# ou
journalctl -u sshd --since "2 hours ago"

# 4. Suivre les logs de Nginx en temps réel
# Terminal 1 :
journalctl -u nginx -f

# Terminal 2 (ou depuis une autre session SSH) :
curl http://localhost
# Dans le terminal 1, on voit apparaître la ligne d'accès :
# nginx[1235]: 127.0.0.1 - - [15/Jan/2024:10:30:00 +0000]
#              "GET / HTTP/1.1" 200 612 "-" "curl/7.81.0"
```

---

### Formats de sortie et intégration

`journalctl` supporte plusieurs formats de sortie, particulièrement
utiles pour l'automatisation et l'analyse.

```bash
# Format JSON (une entrée de log par ligne)
journalctl -u nginx -n 5 -o json

# Format JSON indenté (lisible par un humain)
journalctl -u nginx -n 5 -o json-pretty

# Format court (par défaut)
journalctl -u nginx -n 5 -o short

# Format avec horodatage précis (microsecondes)
journalctl -u nginx -n 5 -o short-precise

# Format "cat" : uniquement le message, sans métadonnées
journalctl -u nginx -n 5 -o cat
```

Le format JSON est très utile pour analyser les logs avec `jq` :

```bash
# Extraire uniquement les messages des logs en JSON
journalctl -u nginx -n 20 -o json \
    | jq -r '.MESSAGE'

# Extraire horodatage et message
journalctl -u nginx -n 10 -o json \
    | jq -r '"\(.__REALTIME_TIMESTAMP) \(.MESSAGE)"'

# Filtrer les messages contenant "error" (insensible à la casse)
journalctl -u nginx --no-pager -o json \
    | jq -r 'select(.MESSAGE | test("error"; "i")) | .MESSAGE'
```

### Gestion de l'espace disque des journaux

Les journaux peuvent prendre beaucoup de place. Systemd gère cela
automatiquement, mais vous pouvez intervenir manuellement.

```bash
# Voir l'espace utilisé par le journal
journalctl --disk-usage

# Supprimer les journaux de plus de 2 semaines
sudo journalctl --vacuum-time=2weeks

# Limiter la taille totale du journal à 500 Mo
sudo journalctl --vacuum-size=500M

# Supprimer les journaux sauf les 3 derniers démarrages
sudo journalctl --vacuum-files=3
```

La configuration permanente se fait dans `/etc/systemd/journald.conf` :

```ini
# /etc/systemd/journald.conf
[Journal]
# Taille maximale du journal sur disque
SystemMaxUse=500M
# Taille maximale d'un fichier journal individuel
SystemMaxFileSize=50M
# Durée de conservation
MaxRetentionSec=4week
```

#### Exercice 2

Effectuez une analyse des journaux de votre système :

1. Combien d'erreurs (niveau `err` ou plus grave) le système a-t-il
   enregistrées depuis le démarrage actuel ?
2. Quel service a généré le plus d'erreurs ? (utilisez `--no-pager`
   et les outils de traitement de texte vus dans les modules
   précédents)
3. Quelle est la taille actuelle de votre journal systemd ?

##### Correction exercice 2 {collapsible="true"}

```bash
# 1. Compter les erreurs depuis le démarrage actuel
journalctl -b -p err --no-pager | wc -l
# Attention : la première ligne est l'en-tête "-- Boot XXX --"
# On peut la soustraire ou utiliser -q pour un comptage propre
journalctl -b -p err --no-pager -q | wc -l

# 2. Service ayant généré le plus d'erreurs
# Méthode avec grep sur le nom du service (format : "nom[PID]:")
journalctl -b -p err --no-pager -q \
    | grep -oP '(?<=\s)[a-z][a-z0-9-]*(?=\[)' \
    | sort | uniq -c | sort -rn | head -10

# Méthode alternative avec le format JSON et jq
journalctl -b -p err --no-pager -o json \
    | jq -r '._SYSTEMD_UNIT // "inconnu"' \
    | sort | uniq -c | sort -rn | head -10

# 3. Taille du journal
journalctl --disk-usage
# Résultat type :
# Archived and active journals take up 48.0M in the file system.
```

---

## Exercice final

Vous administrez un serveur de production qui héberge une application
Node.js et un serveur Nginx. L'équipe de développement vous signale
que l'application a planté plusieurs fois dans la nuit et que des
clients ont rapporté des erreurs 502 (Bad Gateway) sur le site.

Vous devez mener une investigation complète en utilisant `journalctl`
et produire un résumé des incidents.

1. Consultez les logs du service applicatif pour la nuit passée
   (entre 22h et 6h) en filtrant sur les erreurs
2. Identifiez à quelle heure précise l'application a planté la
   première fois (cherchez un message de type "exited" ou "failed"
   dans les logs Nginx ou applicatifs)
3. Vérifiez dans les logs de Nginx si des erreurs 502 sont visibles
   pendant les périodes de crash
4. Consultez les logs du démarrage précédent s'ils existent, pour
   voir si le problème est récurrent
5. Exportez les 50 dernières erreurs du service applicatif au format
   JSON dans un fichier `/tmp/rapport-incidents.json`

### Correction exercice final {collapsible="true"}

```bash
# 1. Logs du service applicatif la nuit passée
# On utilise "monapp" comme nom de service fictif
journalctl -u monapp \
    --since "yesterday 22:00:00" \
    --until "today 06:00:00" \
    -p err \
    --no-pager

# Si la date exacte est importante, utiliser une date absolue
journalctl -u monapp \
    --since "2024-01-14 22:00:00" \
    --until "2024-01-15 06:00:00" \
    -p err \
    --no-pager

# 2. Identifier le moment exact du crash
# Les messages de crash systemd ont une priorité err/crit
journalctl -u monapp \
    --since "yesterday 22:00:00" \
    --until "today 06:00:00" \
    --no-pager \
    | grep -E "failed|crash|exited|killed"

# Regarder aussi les transitions d'état dans les logs systemd eux-mêmes
journalctl -u monapp \
    --since "yesterday 22:00:00" \
    --no-pager \
    | grep -i "start\|stop\|fail\|restart"

# 3. Erreurs 502 dans les logs Nginx
journalctl -u nginx \
    --since "yesterday 22:00:00" \
    --until "today 06:00:00" \
    --no-pager \
    | grep "502"

# 4. Logs du démarrage précédent
journalctl --list-boots
# Si -1 existe :
journalctl -u monapp -b -1 -p err --no-pager

# 5. Exporter en JSON
journalctl -u monapp \
    -p err \
    --no-pager \
    -o json \
    -n 50 \
    > /tmp/rapport-incidents.json

# Vérifier le fichier créé
wc -l /tmp/rapport-incidents.json

# Aperçu formaté
head -1 /tmp/rapport-incidents.json | jq '.'

# Extraire les messages pour un résumé lisible
jq -r '"[\(.SYSLOG_TIMESTAMP // "??")] \(.MESSAGE)"' \
    /tmp/rapport-incidents.json
```

**Analyse type d'un rapport d'incident**

Une bonne investigation journalctl suit cette logique :

1. Partir du plus récent et remonter dans le temps (`journalctl -u
   service -f` ou `-n 100`)
2. Identifier les messages d'état (started, stopped, failed) qui
   délimitent les incidents
3. Regarder les messages juste avant un crash : ils contiennent
   souvent la cause
4. Croiser avec d'autres services (Nginx 502 = l'application derrière
   est morte)
5. Vérifier si le redémarrage automatique de systemd a été déclenché
   (messages `Restarting` dans les logs systemd)

---

## Conclusion de la partie

Vous savez maintenant consulter, filtrer et analyser les journaux
système avec `journalctl`. Les options essentielles à retenir sont
`-u` pour filtrer par service, `-f` pour suivre en temps réel,
`-p` pour filtrer par priorité, et `--since`/`--until` pour cibler
une période précise.

La combinaison de `journalctl` avec les outils de traitement de texte
vus dans les modules précédents (`grep`, `awk`, `jq`) vous donne une
capacité d'analyse puissante pour diagnostiquer des incidents en
production. C'est une compétence qui vous distinguera en tant que
développeur capable de prendre en charge ses déploiements de bout en
bout.
