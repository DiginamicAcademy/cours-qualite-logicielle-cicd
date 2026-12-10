[← Chapitre précédent](06-github-actions-cd.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-journalisation-middleware.md)

# 07 - Construire, versionner, préparer le déploiement et revenir arrière

## Objectifs

Le chapitre précédent a publié une image étiquetée dans un registre, sans regarder ce qu'elle
contient. Une image qui embarque les outils de construction, le fichier de secrets du poste et
le compte `root` s'exécute pourtant très bien. Ailleurs que sur la machine qui l'a produite, il
faut décider ce qu'elle porte, comment elle se nomme, et par quel geste on revient en arrière.

À l'issue de ce chapitre, vous serez capable de :

- écrire une image à deux étages qui ne livre que ce qui exécute ;
- faire tourner un conteneur sous un compte non privilégié et le prouver ;
- choisir trois étiquettes et dire ce que chacune rend possible ;
- décrire un `compose.yaml` à un service, avec volume, variable et sonde ;
- préparer une migration avec sauvegarde et vérification ;
- écrire, exécuter et borner une procédure de retour arrière.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions de référence : Compose v2, image de base `python:3.12-slim`, serveur `uvicorn`, dont
> les messages changent d'une version à l'autre et ne sont pas reproduits mot pour mot.

## Sommaire

- [I. Une image de production n'est pas l'image de développement](#07-i-une-image-de-production-nest-pas-limage-de-développement)
- [II. Versionner ce qu'on livre](#07-ii-versionner-ce-quon-livre)
- [III. Un compose pour exécuter localement](#07-iii-un-compose-pour-exécuter-localement)
- [IV. Migration et données](#07-iv-migration-et-données)
- [V. Revenir arrière](#07-v-revenir-arrière)
- [VI. Ce qui n'est pas au programme](#07-vi-ce-qui-nest-pas-au-programme)
- [Exercices](#07-exercices)

<a id="07-i-une-image-de-production-nest-pas-limage-de-développement"></a>

## I. Une image de production n'est pas l'image de développement

Une image se construit par couches : chaque instruction du `Dockerfile` en ajoute une, et les
suivantes s'empilent dessus. Ce que porte la première version du fichier n'est donc pas un
détail de confort, c'est le contenu même de ce qui sera exécuté.

### A. Deux étages, un seul livré

Voici le fichier qu'on écrit au premier jet, avant de se poser la question.

```dockerfile
# Version à un étage, celle qu'on écrit d'abord
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt -r requirements-dev.txt
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

Quatre défauts, tous lisibles sur place. `COPY . .` fait entrer le `.venv` du poste, le fichier
`.env` et la base `reservations.db` : des secrets et des données réelles dans un artefact qui
circule. La seconde ligne de `pip` installe `pytest`, `ruff` et `mypy` dans l'image livrée. Le
code est copié avant les dépendances, donc corriger une virgule réinstalle tout. Et sans
instruction `USER`, le processus est `root`.

La forme à deux étages sépare ces deux métiers dans un seul fichier : seul le dernier étage
devient l'image, le premier construit et disparaît.

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt

FROM python:3.12-slim AS runtime
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
ENV RESERVATIONS_BASE=/data/reservations.db
RUN groupadd --system app \
    && useradd --system --gid app --home-dir /app --shell /usr/sbin/nologin app \
    && mkdir -p /data /data/sauvegardes \
    && chown -R app:app /data
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY --chown=app:app app ./app
COPY --chown=app:app entrypoint.sh ./entrypoint.sh
USER app
EXPOSE 8000
ENTRYPOINT ["sh", "./entrypoint.sh"]
```

Le virtualenv (environnement virtuel Python) construit dans `/opt/venv` est copié tel quel : les
deux étages partagent la même image de base et le même chemin absolu, sans quoi les scripts du
virtualenv pointeraient vers un interpréteur absent. `PYTHONUNBUFFERED=1` fait écrire la sortie
standard sans tampon, sans quoi un conteneur qui s'arrête brutalement perd ses dernières lignes
de journal.

### B. Un utilisateur qui n'est pas root

Par défaut, un conteneur exécute son processus sous l'identifiant 0, celui du superutilisateur,
qui peut écrire partout et possède les fichiers qu'il crée dans un volume. Quatre lignes du
`Dockerfile` créent un compte de système, lui donnent `/app` et `/data`, puis basculent dessus
par `USER app`. Un défaut d'exécution ne permet alors plus d'écrire dans les bibliothèques
installées ni d'installer un paquet, mais le processus tourne toujours et écrit dans `/data`.

```bash
docker run --rm --entrypoint id ghcr.io/diginamicacademy/cours-qualite-logicielle-cicd-api:1.4.0
```

La sortie nomme le compte et son identifiant numérique, sous une forme du genre `uid=999(app)
gid=999(app)`. Le numéro dépend de l'image de base ; ce qui compte est le nom, `app`.

> ⚠️ Un volume nommé créé par Docker appartient à `root` si le `Dockerfile` ne crée pas `/data`
> avant de basculer de compte. L'API échoue alors à ouvrir sa base, avec un message
> d'autorisation qui ne parle pas de Docker. D'où les deux `mkdir` et `chown` ci-dessus.

<a id="07-ii-versionner-ce-quon-livre"></a>

## II. Versionner ce qu'on livre

Une image n'a pas de nom en exécution, elle a une adresse faite d'un registre, d'un dépôt et
d'une étiquette. C'est cette adresse qu'on écrit dans un fichier de déploiement et qu'on tape le
jour du retour arrière.

### A. Trois étiquettes suffisent

| Étiquette | D'où elle vient | Ce qu'elle rend possible | Ce qu'elle risque |
| --- | --- | --- | --- |
| `sha-a1b2c3d` | du commit construit | relier une image à un état exact du code | illisible à la main |
| `1.4.0` | d'une décision humaine | nommer une livraison, revenir dessus | aucune, si on ne la réécrit jamais |
| `latest` | du dernier build | essayer rapidement | deux machines lancent deux codes |

Le `sha` (Secure Hash Algorithm) est calculé par le pipeline à partir du commit : c'est la seule
étiquette qui réponde sans ambiguïté à la question "quel code tourne ?". `latest` est un pointeur
mobile, et deux personnes qui le tirent à dix minutes d'intervalle lancent deux versions.

Une version, elle, ne se réécrit pas : pousser deux images sous `1.4.0` est accepté par un
registre et rend la question "quelle image est 1.4.0 ?" définitivement sans réponse. Pour
qu'une image porte sa version autrement que par son adresse, deux lignes s'ajoutent au
`Dockerfile`, `ARG VERSION=dev` puis `LABEL org.opencontainers.image.version="${VERSION}"`, et le
pipeline les remplit au build. `docker inspect --format '{{ index .Config.Labels
"org.opencontainers.image.version" }}' reservations-api-1` les relit sur le conteneur en
service. C'est ce que la procédure de la section V appelle en premier.

### B. Une version qui veut dire quelque chose

Une API se numérote sur son contrat, c'est-à-dire sur ce que l'appelant a le droit d'attendre :
les six routes, les champs des corps, les codes de statut, et l'enveloppe d'erreur `{code,
message}` avec ses quatre codes métier.

| Changement | Numéro | Exemple sur le socle |
| --- | --- | --- |
| incompatible pour l'appelant | majeur | renommer `capacite` en `places` |
| ajout compatible | mineur | ajouter `GET /salles/{id}/reservations` |
| sans effet sur le contrat | correctif | répondre `capacite_depassee` au lieu de `salle_indisponible` |

L'image et l'API portent le même numéro, sinon il faut un tableau pour rapprocher les deux et
personne ne le tient à jour. Et un changement majeur se prépare : une route qu'on retire est
d'abord dépréciée, le temps que les appelants suivent.

<a id="07-iii-un-compose-pour-exécuter-localement"></a>

## III. Un compose pour exécuter localement

Une image se lance avec une commande `docker run` longue, dont personne ne retape deux fois les
options correctement. Le fichier `compose.yaml` l'écrit une fois et la versionne. C'est aussi le
fichier que la procédure de retour arrière modifiera d'une ligne.

### A. Un service, un volume, une variable

Le socle tient sur SQLite, donc sur un fichier : il n'y a qu'un service à décrire.

```yaml
name: reservations

services:
  api:
    image: ghcr.io/diginamicacademy/cours-qualite-logicielle-cicd-api:${IMAGE_TAG:-1.4.0}
    env_file: .env
    environment:
      RESERVATIONS_BASE: /data/reservations.db
    ports:
      - "8000:8000"
    volumes:
      - donnees:/data
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 20s
    restart: on-failure:3

volumes:
  donnees:
```

`image` cite une étiquette, jamais `latest`, et `${IMAGE_TAG:-1.4.0}` la rend réglable depuis un
`.env` sans toucher au fichier versionné : le retour arrière devient une ligne.

`volumes` déclare un volume nommé, qui survit à `docker compose down` ; seul `down -v` le
supprime. Une liaison de répertoire ferait l'inverse : le fichier vivrait sur l'hôte, avec ses
droits et ses sauvegardes à gérer à la main.

`env_file` charge la configuration qui n'appartient pas au code. Ces valeurs sont en clair dans
le fichier et visibles dans `docker compose config`, qui les affiche résolues : un `compose
config` collé dans un ticket publié un secret. `healthcheck` n'emploie pas `curl`, absent de
l'image `slim` : la sonde passe par `python` et `urllib`, déjà présents. `start_period` accorde
un délai à la première exécution, celle qui crée la base. `restart: on-failure:3` borne les
redémarrages, que l'exercice 17 justifie.

### B. Attendre que ce soit prêt

L'attente entre services s'écrit d'ordinaire `depends_on` avec `condition: service_healthy` : un
service démarre quand la sonde de l'autre passe au vert. La directive n'a rien à viser ici, `api`
étant seul. L'attente est donc portée par l'entrée du conteneur, qui migre avant de servir : la
sonde reste rouge tant que rien n'écoute sur le port, ce qui est exactement l'état pendant la
migration.

```bash
docker compose up -d --wait --wait-timeout 60
```

`--wait` bloque jusqu'à ce que le service soit sain, au lieu de rendre la main sur un conteneur
qui n'a pas encore ouvert sa base. Un `sleep 5` attendrait cinq secondes même quand la migration
en prend trente. Et la sonde ne prouve pas que l'application fonctionne : elle prouve qu'une
route de santé répond, pas que `POST /reservations` réserve quoi que ce soit.

<a id="07-iv-migration-et-données"></a>

## IV. Migration et données

Une nouvelle image arrive avec un schéma qui n'est pas forcément celui du fichier posé sur le
disque. Le code et les données se déplacent à deux vitesses : le premier se remplace en trente
secondes, les secondes ne se remplacent pas.

### A. Ce qui casse entre deux versions

`SQLModel.metadata.create_all` crée les tables absentes et ne touche jamais à une table
existante. Un champ ajouté à un modèle ne modifie donc rien sur une base déjà remplie : le
décalage n'apparaît pas au démarrage, il apparaît au premier `INSERT`.

| Changement | Version précédente | Migration applicable |
| --- | --- | --- |
| colonne ajoutée avec valeur par défaut | lit et écrit sans la connaître | `ALTER TABLE ... ADD COLUMN ... DEFAULT` |
| colonne renommée ou supprimée | ne peut plus lire | reconstruction de table |
| contrainte resserrée | ne peut plus écrire | reconstruction de table |

Les deux dernières lignes rendent l'ancienne image inutilisable, et c'est ce qui transforme un
retour arrière en restauration de données. Sur une table déjà remplie, SQLite laisse passer
l'insertion de l'ancienne version quand la colonne a une valeur par défaut, répond `no such
column: effectif` quand elle a été renommée, et `NOT NULL constraint failed` quand la contrainte
a été resserrée. `ALTER TABLE ... ADD COLUMN ... NOT NULL` sans valeur par défaut y est même
refusé, avec `Cannot add a NOT NULL column with default value NULL` : la forme qui casse le
retour arrière ne s'écrit pas par mégarde.

La règle de conception tient alors en un mot, élargir puis resserrer : une colonne s'ajoute avec
une valeur par défaut, l'ancienne image continue de fonctionner, et le resserrement vient plus
tard.

### B. Une migration simple, sans outil lourd

SQLite inscrit un entier dans l'en-tête de son fichier, lisible par `PRAGMA user_version`, et
que rien n'utilise par défaut. Il suffit de s'en servir comme numéro de schéma.

```python
# app/migrations.py
"""Migrations de schéma, numérotées et rejouables."""
from sqlalchemy import text
from sqlmodel import SQLModel

from app import models  # noqa: F401 : enregistre les tables auprès de SQLModel
from app.db import engine

MIGRATIONS = {1: "ALTER TABLE reservation ADD COLUMN participants TEXT NOT NULL DEFAULT '[]'"}


def version_en_base() -> int:
    """Rend le numéro de schéma inscrit dans l'en-tête du fichier SQLite."""
    with engine.connect() as connexion:
        return connexion.execute(text("PRAGMA user_version")).scalar_one()


def migre() -> None:
    """Crée les tables absentes, puis applique les migrations non passées."""
    SQLModel.metadata.create_all(engine)
    depart = version_en_base()
    for numero in sorted(n for n in MIGRATIONS if n > depart):
        with engine.begin() as connexion:
            connexion.execute(text(MIGRATIONS[numero]))
            # PRAGMA n'accepte pas de paramètre lié : le numéro vient de MIGRATIONS.
            connexion.execute(text(f"PRAGMA user_version = {numero}"))
```

Les deux instructions d'une migration sont dans la même transaction : une interruption au milieu
annule la colonne et le numéro ensemble, mesuré sur SQLite, et la migration se rejoue au
redémarrage.

La sauvegarde précède la migration, et elle ne s'écrit pas avec `cp` : une copie de fichier
pendant une écriture peut saisir un état intermédiaire, et ce fichier-là ne s'ouvre plus.
`app/sauvegarde.py` prend un instantané cohérent par `depuis.backup(vers)` du module `sqlite3`,
même quand la base sert, et ne garde que les cinq dernières copies. Une sauvegarde dont personne
n'a vérifié la lecture n'est pas une sauvegarde : `PRAGMA integrity_check` rend `ok` quand le
fichier est sain, et le compte de lignes se compare avant et après la migration.

```sh
#!/bin/sh
# entrypoint.sh : sauvegarde, migration, puis serveur.
set -eu

if [ -f "${RESERVATIONS_BASE}" ]; then
    python -c "from app.sauvegarde import sauvegarde; sauvegarde()"
fi
python -c "from app.migrations import migre; migre()"

exec uvicorn app.main:app --host 0.0.0.0 --port 8000
```

`set -eu` interrompt le script au premier échec, au lieu de laisser le serveur démarrer sur une
base incomplète. `exec` remplace le shell par `uvicorn`, qui devient le processus principal du
conteneur et reçoit de ce fait le signal d'arrêt ; sans lui, `docker compose stop` attend le
délai avant de tuer un serveur qui n'a rien vu venir.

<a id="07-v-revenir-arrière"></a>

## V. Revenir arrière

Un déploiement qui a mal tourné ne se répare pas en discutant : il se répare en remettant en
service ce qui marchait. Encore faut-il que ce geste soit écrit et déjà exécuté une fois.

### A. Une image, pas un commit

En production, ce qui tourne est une image, pas un commit. `git revert` fabrique un commit qu'il
faut reconstruire, tester, étiqueter, publier, puis tirer : le retour arrière dure le temps du
pipeline, au moment précisément où l'on n'a pas le temps. L'image précédente, elle, existe déjà
dans le registre et n'attend qu'un `pull`. C'est pourquoi l'étiquette d'une version ne se
réécrit jamais (section II).

### B. Une procédure écrite et essayée

Cinq étapes, dans cet ordre. Chacune produit une information dont la suivante a besoin.

```bash
# 1. nommer ce qui tourne
docker compose ps
docker inspect --format '{{ index .Config.Labels "org.opencontainers.image.version" }}' reservations-api-1

# 2. écrire la version de retour à un seul endroit
printf 'IMAGE_TAG=1.3.0\n' > .env

# 3. tirer et relancer
docker compose pull api
docker compose up -d --wait --wait-timeout 60
```

La quatrième étape vérifie sur le service, pas sur Docker : un `POST /reservations` sur une
salle libre, puis un `GET /reservations/{id}` sur celle qu'on vient de créer. La cinquième n'a
lieu que si une migration est passée entre-temps : restaurer la sauvegarde de l'entrée du
conteneur, et l'écrire au compte rendu, puisque cette étape perd les écritures de l'intervalle.

> ⚠️ Pendant un incident, `docker compose down` suffit et `down -v` détruit le volume, donc la
> base, donc la possibilité même de restaurer. Les deux commandes diffèrent d'une lettre.

### C. Ce que le retour arrière ne répare pas

Les données écrites sous la version fautive. Une réservation créée par la version 1.4.0 reste en
base, quand bien même le code ne sait plus l'interpréter, et une ligne supprimée ne revient pas.

L'incompatibilité de schéma. Renommer une colonne ou resserrer une contrainte rend l'ancienne
image incapable de lire ou d'écrire : le retour arrière échoue, et la restauration prend le
relais.

Le défaut lui-même. Revenir rétablit aussi ce que la nouvelle version corrigeait : un retour
arrière est un arrêt de la dégradation, pas une réparation.

<a id="07-vi-ce-qui-nest-pas-au-programme"></a>

## VI. Ce qui n'est pas au programme

Tout ce qui précède s'exécute sur une seule machine, avec `docker compose`. Le mot déploiement
désigne ici une préparation, pas un envoi vers un serveur.

### A. Pas de cible distante

Aucune étape de ce chapitre ne parle à une autre machine. Le registre reçoit une image, et rien
ne la tire ailleurs que sur le poste qui la construit : la flèche entre le registre et une
machine d'exécution n'existe pas.

Déployer pour de vrai ajouterait une machine cible joignable, avec un moyen d'authentification
pour le pipeline ; un emplacement de données qui survit à la machine, et non un volume local ; et
une fenêtre de maintenance, parce qu'un redémarrage coupe les requêtes en cours.

### B. Ce qu'il faudrait en plus

Un proxy en terminaison TLS (Transport Layer Security), qui porte le certificat et route le nom
de domaine vers le conteneur : sans lui, rien n'est chiffré sur le réseau et le port 8000 est
exposé tel quel.

Une sauvegarde qui quitte la machine, et une restauration déjà essayée : une copie sur le même
disque disparaît avec le disque, et une restauration jamais exécutée n'est qu'une intention.

Une supervision avec un destinataire, soit une métrique, un seuil, une alerte, et quelqu'un que
l'alerte réveille. Sans le dernier terme, la panne est découverte par un utilisateur.

<a id="07-exercices"></a>

## Exercices

### Exercice 16 - L'image multi-stage

Le socle de l'API de réservation tient dans `app/`, avec `requirements.txt` et
`requirements-dev.txt` à la racine. Le `Dockerfile` du premier jet est celui de la section I.A,
et le poste de travail contient en plus un fichier `.env`, la base `reservations.db` et un
dossier `.venv`.

1. réécrivez ce fichier en deux étages, en installant les dépendances avant de copier le code ;
2. écrivez le `.dockerignore` et nommez trois choses qu'il empêche d'entrer dans l'image ;
3. donnez la commande qui prouve que le conteneur ne tourne pas sous `root`, et ce qu'on lit dans
   sa sortie ;
4. expliquez ce que produit la correction d'une ligne de `app/services/reservations.py` sur le
   cache de construction, avec le fichier d'origine puis avec le vôtre.

<details>
<summary>Corrigé - Exercice 16</summary>

**1. Le fichier à deux étages.** C'est celui de la section I.A, et il se vérifie sur trois
points : un étage `builder` qui installe `requirements.txt` seul, jamais `requirements-dev.txt` ;
un étage `runtime` qui reprend le virtualenv par `COPY --from=builder /opt/venv /opt/venv` ; et
`USER app` placé après les `COPY --chown`, sans quoi les fichiers appartiennent à `root`.

**2. Le `.dockerignore`.** Il reprend `.git`, `.venv`, `__pycache__`, `.pytest_cache`,
`.ruff_cache`, `*.db`, `.env` et `tests`. Trois entrées au moins sont indispensables, pour trois
raisons différentes. `.env` porterait des valeurs de configuration dans une image qui circule, et
une image publiée se télécharge. `.venv` ferait entrer un second interpréteur, construit pour le
poste. `*.db` embarquerait des données réelles, dont des noms de demandeurs.

**3. La preuve du compte.** La commande est celle de la section I.B,
`docker run --rm --entrypoint id <image>`, et sa sortie nomme le compte `app` : l'absence de
`root` s'y lit directement. `--entrypoint id` remplace la commande de l'image pour cet appel
seul ; sans lui, le conteneur démarre le serveur et la commande n'affiche rien d'utile.

**4. L'effet sur le cache.** Avec le fichier d'origine, `COPY . .` intervient avant `pip
install`, donc la couche d'installation dépend du contenu du code : toute correction dans `app/`
invalide la couche et réinstalle les dépendances, y compris celles de développement. Avec le
fichier corrigé, l'installation ne dépend plus que de `requirements.txt` : corriger un module
n'invalide que les deux dernières couches, et le virtualenv est repris du cache.

</details>

### Exercice 17 - Attendre que le schéma soit là

L'entrée du conteneur démarre aujourd'hui le serveur directement, et lance la migration en tâche
de fond après le démarrage. Sur un volume vide, les premières requêtes atteignent une base sans
table. La sonde du `compose.yaml` interroge `/health/live` toutes les dix secondes, avec un
`start_period` de vingt secondes et trois tentatives avant l'échec.

Le module de migration de la section IV est en place, avec `MIGRATIONS` et `version_en_base`.

1. écrivez l'entrée qui migre avant de servir, et expliquez ce que change `exec` ;
2. décrivez l'état de la sonde au premier démarrage, depuis un volume vide, jusqu'au moment où
   elle passe au vert ;
3. la migration est interrompue par un arrêt brutal au milieu : que vaut `PRAGMA user_version` au
   redémarrage, et pourquoi n'y a-t-il pas de boucle de redémarrage sans fin ;
4. bornez les redémarrages pour qu'un échec déterministe s'arrête au lieu de tourner.

<details>
<summary>Corrigé - Exercice 17</summary>

**1. L'entrée, migration avant serveur.** C'est le `entrypoint.sh` de la section IV.B, dont
`set -eu` interrompt le script au premier échec : sans lui, une migration ratée laisserait le
serveur démarrer sur une base incomplète, et la panne apparaîtrait plus tard sous une forme qui
ne parlerait plus de migration.

`exec` remplace le shell par `uvicorn` au lieu de le lancer en fils : le serveur devient le
processus principal du conteneur, donc celui qui reçoit le signal d'arrêt, et `docker compose
stop` le termine proprement.

**2. L'état de la sonde.** Au premier démarrage, le volume nommé est vide : le fichier SQLite
n'existe pas. Le conteneur crée ses tables, applique les migrations, et pendant tout ce temps
rien n'écoute sur le port 8000, donc la sonde échoue sur un refus de connexion.

Ces échecs ne comptent pas comme des échecs du service : `start_period` les couvre et le
conteneur reste à l'état de démarrage. Une fois `uvicorn` en écoute, `/health/live` répond 200 et la
sonde passe au vert. Le mécanisme est l'ordre des étapes, pas le délai.

**3. L'interruption en pleine migration.** `PRAGMA user_version` vaut encore le numéro précédent,
et la colonne n'existe pas : mesuré sur SQLite, une transaction annulée ramène les deux
ensemble. La migration se rejoue intégralement, et réussit.

Il n'y a pas de boucle sans fin pour trois raisons, et la troisième est la plus fragile. La
migration est rejouable, son point de reprise étant le numéro inscrit en base. La transaction
empêche un schéma à moitié migré qui échouerait à chaque essai. Et le redémarrage est borné.

**4. Les redémarrages bornés.** `restart: on-failure:3` fait arrêter Docker après trois échecs
consécutifs : le conteneur reste visible à l'état arrêté, avec son code de sortie et ses
journaux. `restart: unless-stopped`, le réglage courant, relance indéfiniment : une migration
fausse produit alors un conteneur qui redémarre toutes les dix secondes, sature les journaux et
masque la cause sous le bruit.

</details>

### Exercice 18 - La procédure de repli

Deux images sont dans le registre, `1.3.0` et `1.4.0`. La version `1.4.0` est en service depuis
une heure et rend une erreur 500 sur `POST /reservations` quand `effectif` dépasse `capacite`. Le
`compose.yaml` cite `:${IMAGE_TAG:-1.4.0}`, et la migration de `1.4.0` a ajouté `participants
TEXT NOT NULL DEFAULT '[]'`.

1. écrivez les cinq étapes du retour arrière, commandes comprises ;
2. dites ce que deviennent les réservations créées pendant l'heure où `1.4.0` a tourné, et si la
   sauvegarde doit être restaurée ;
3. reprenez la question si la migration avait ajouté `participants TEXT NOT NULL` sans valeur par
   défaut, et que la table était vide à ce moment-là ;
4. nommez deux choses que cette procédure ne répare pas.

<details>
<summary>Corrigé - Exercice 18</summary>

**1. Les cinq étapes.** Les trois premières sont les commandes de la section V.B : nommer ce qui
tourne, écrire `IMAGE_TAG=1.3.0` dans `.env`, puis `docker compose pull api` et `up -d --wait`.
La quatrième vérifie la chaîne métier par une écriture et sa relecture, du genre `POST
/reservations` puis `GET /reservations/{id}`. Sans la première, on ne sait pas quoi remettre en
service, et le compte rendu d'incident ne peut pas dire ce qui a tourné ni combien de temps.

**2. Les données de l'intervalle.** Elles restent en base et restent lisibles : la colonne
`participants` a une valeur par défaut, donc les lignes écrites par `1.3.0` la reçoivent
automatiquement, et le code de `1.3.0` l'ignore simplement. Mesuré sur SQLite, une insertion qui
ne nomme pas cette colonne passe sans erreur.

Il n'y a donc pas de restauration à faire, et c'est heureux : restaurer effacerait toutes les
réservations créées depuis, y compris celles qui sont valides. On ne restaure que lorsque la
version précédente ne peut plus lire ou écrire le schéma, jamais par précaution.

**3. Sans valeur par défaut.** Si la table contenait déjà des lignes, SQLite refuse l'altération
elle-même, avec `Cannot add a NOT NULL column with default value NULL` : la migration n'a pas pu
s'appliquer. Si la table était vide, l'altération passe, et c'est l'ancienne version qui casse :
son `INSERT` ne nomme pas `participants`, et la contrainte répond `NOT NULL constraint failed`
(mesuré). Les listes s'affichent, et rien ne s'enregistre.

La restauration devient alors nécessaire, avec la perte des écritures de l'intervalle. Si les
réservations valides doivent être conservées, la sortie est une migration inverse écrite à la
main, qui remplit la colonne avant de relâcher la contrainte : c'est un travail de données, pas
un retour arrière, et il se décide à deux.

**4. Ce que la procédure ne répare pas.** Le défaut de `1.4.0` revient intact, et les données
supprimées pendant l'heure d'incident restent supprimées.

</details>

---

[← Chapitre précédent](06-github-actions-cd.md) · [Sommaire](Readme.md) · [Chapitre suivant →](08-journalisation-middleware.md)
