[← Chapitre précédent](08-journalisation-middleware.md) · [Sommaire](Readme.md) · [Chapitre suivant →](10-metriques-alerting.md)

# 09 - Healthchecks et disponibilité

## Objectifs

Le chapitre précédent a donné à chaque requête une ligne de journal corrélée, écrite au moment
où la réponse part. Une ligne de journal dit ce qui s'est passé ; elle ne dit pas, à l'instant
présent, si le service est en état de recevoir la requête suivante. C'est cette question que
traitent les sondes, et le prix d'une sonde mal posée se paie en redémarrages.

À l'issue de ce chapitre, vous serez capable de :

- distinguer `liveness` et `readiness` par la question que chacune pose ;
- écrire deux routes de sonde avec leur contrat et leurs codes ;
- brancher une sonde sur un `Dockerfile` et sur un `compose.yaml` ;
- expliquer pourquoi une sonde qui interroge la base provoque des redémarrages en boucle ;
- dire ce qu'une sonde ne remplace pas.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Vivant n'est pas prêt](#09-i-vivant-nest-pas-prêt)
- [II. Deux routes, deux contrats](#09-ii-deux-routes-deux-contrats)
- [III. Brancher la sonde sur Docker](#09-iii-brancher-la-sonde-sur-docker)
- [IV. Ce qu'une sonde ne remplace pas](#09-iv-ce-quune-sonde-ne-remplace-pas)
- [Exercices](#09-exercices)

<a id="09-i-vivant-nest-pas-prêt"></a>

## I. Vivant n'est pas prêt

Un processus démarré n'est pas un service disponible. Entre les deux, il y a un schéma à créer,
un port à écouter, un cache à remplir, et cette durée pendant laquelle le processus tourne sans
pouvoir rendre service est précisément celle où les sondes servent à quelque chose.

![Vivacité et disponibilité comparées : la question posée, la route et son code, ce que la sonde touche, ce que fait l'hébergeur sur un échec, ce que cet échec coûte](assets/sondes-liveness-readiness.svg)

### A. Le processus vit-il

La première question est la plus grossière : le processus répond-il encore ? Elle porte le nom
de `liveness`, ou sonde de vivacité, et elle attrape un seul défaut, mais un défaut grave : un
serveur dont la boucle d'événements est bloquée, un processus figé sur un verrou. Du point de
vue du système d'exploitation, ce conteneur est toujours debout, et son port accepte même la
connexion ; il ne rend simplement plus jamais de réponse.

Ce que cette question ne doit pas tester, c'est une dépendance. Une base injoignable, un service
voisin en panne, un disque lent ne se réparent pas en redémarrant l'application : ils se
réparent en attendant, ou en réparant l'autre bout. Or un processus tué puis relancé repart de
zéro, reperd ses connexions et ses travaux en cours, et retombe sur la même dépendance absente
quelques secondes plus tard.

> ⚠️ Une sonde de vivacité ne teste que le processus. Elle lève le doigt pour dire "je ne
> réponds plus", pas "je ne suis pas content de mon environnement".

Un conteneur dont la vivacité échoue est remplacé par ce qui l'héberge : c'est la seule réaction
qui rend cette sonde utile. Encore faut-il que l'hébergeur sache le faire. Un orchestrateur
remplace le conteneur, tandis que Docker, seul, se contente de le marquer `unhealthy` et le
laisse tourner : sous `docker compose`, une sonde de vivacité signale sans rien réparer. Une
sonde que personne n'écoute ne coûte que du bruit.

### B. Peut-il recevoir du trafic

La seconde question est plus fine : à cet instant, peut-on m'envoyer des requêtes ? Elle porte
le nom de `readiness`, ou sonde de disponibilité, et sa conséquence est différente : un échec ne
tue pas le processus, il le retire de la liste de ceux qui reçoivent le trafic. La requête
suivante part ailleurs, ou attend.

C'est cette sonde qui a le droit d'interroger la base, pour une raison simple : si la base est
injoignable, la bonne réaction n'est pas de redémarrer l'API (Application Programming Interface)
en boucle mais de cesser de lui envoyer des requêtes, puis de la remettre dans le circuit quand
la base revient. Son verdict est donc réversible, et c'est ce qui la distingue de la vivacité.

Elle décrit aussi un état que le vocabulaire courant oublie : vivant, pas prêt. Un conteneur
fraîchement démarré, qui exécute sa migration avant de lancer le serveur, est exactement là :
il tourne, il ne doit pas encore recevoir de trafic, et rien n'est cassé. Une sonde de
disponibilité à 503 pendant vingt secondes au démarrage n'est pas une panne, c'est une
information juste.

### C. La sonde qui tue le service

Les deux questions précédentes se confondent dès qu'on écrit une seule sonde pour les deux, et
la confusion se paie dans cet ordre : la sonde unique interroge la base, la base répond mal, la
sonde échoue, l'hébergeur tue le conteneur, le conteneur redémarre et réinterroge la même base.

Le cycle s'aggrave à chaque tour : chaque redémarrage rejoue la migration, qui prend un verrou
en écriture sur le fichier de base et ralentit les instances survivantes. Les journaux se
remplissent de démarrages, et la panne d'une dépendance devient une panne de l'API.

> ⚠️ Docker ne redémarre pas un conteneur au motif qu'il est `unhealthy`. Les politiques de
> redémarrage réagissent à la sortie du processus, pas au verdict de santé : `docker ps` affiche
> `Up 3 minutes (unhealthy)` et rien d'autre ne se passe. Un orchestrateur, lui, remplace une
> tâche dont la vivacité échoue. Savoir qui agit sur le verdict fait partie du diagnostic.

Le second piège est un piège de temps. Les valeurs par défaut laissent peu de marge au
démarrage : une fenêtre de démarrage (`--start-period`) à zéro, un contrôle toutes les trente
secondes, trois échecs consécutifs avant de conclure. Un service qui a besoin d'une minute pour
créer ses tables est donc déclaré mort avant d'avoir fini de naître, et la fenêtre de démarrage
existe exactement pour cela : les échecs qu'elle contient ne comptent pas dans le quota.

<a id="09-ii-deux-routes-deux-contrats"></a>

## II. Deux routes, deux contrats

Une sonde est un contrat avant d'être un bout de code : un chemin, un code de retour, un corps,
et une durée au-delà de laquelle on considère que la réponse ne vaut plus rien. Écrit à part,
ce contrat se relit et se teste ; laissé implicite, il change au gré des refactorisations.

### A. Le contrat de chaque route

Deux routes, deux questions, et donc deux contrats distincts.

| Route | Question | Code quand tout va bien | Code sinon | Ce qu'elle touche |
| --- | --- | --- | --- | --- |
| `GET /health/live` | le processus répond-il ? | 200 | aucune réponse | rien |
| `GET /health/ready` | peut-on m'envoyer des requêtes ? | 200 | 503 | la base, en lecture seule |

La vivacité n'a pas de code d'échec, et ce n'est pas un oubli : si le processus ne répond plus,
la connexion échoue ou expire, ce qui est déjà un verdict. Lui faire rendre un code d'erreur
supposerait qu'il est encore capable de l'écrire.

La disponibilité rend 503, et non 500. Le 500 dit qu'une requête a échoué à cause du serveur ;
le 503 dit que le service est temporairement indisponible et que la demande peut être retentée
plus tard. C'est exactement ce qu'un répartiteur de charge doit lire pour retirer une instance
de la rotation sans la déclarer en panne.

```python
# app/routers/sante.py
"""Sondes de vivacité et de disponibilité. Aucune écriture, aucun accès métier."""

from fastapi import APIRouter, Response
from sqlalchemy import text
from sqlalchemy.exc import SQLAlchemyError
from sqlmodel import SQLModel

from app.db.session import SessionDep

router = APIRouter(tags=["sante"])


class EtatSante(SQLModel):
    """Contrat minimal d'une sonde : un état, et la dépendance en cause."""

    statut: str
    base: str | None = None


@router.get("/health/live", response_model=EtatSante)
def vivant() -> EtatSante:
    """Le processus répond. Aucune dépendance n'est interrogée ici."""
    return EtatSante(statut="ok")


@router.get("/health/ready", response_model=EtatSante)
def pret(session: SessionDep, reponse: Response) -> EtatSante:
    """La base répond-elle assez vite pour recevoir du trafic ?"""
    try:
        session.execute(text("SELECT 1"))
    except SQLAlchemyError:
        reponse.status_code = 503
        return EtatSante(statut="degrade", base="indisponible")
    return EtatSante(statut="ok", base="ok")
```

Le paramètre `reponse: Response` est fourni par FastAPI : le modifier ne remplace pas le corps
rendu, il ne change que le code de statut. Le modèle `EtatSante` reste donc le contrat unique
des deux issues, et la documentation automatique l'affiche une fois pour toutes.

Ce corps ne reprend pas l'enveloppe `{code, message}` du métier, et la raison tient au
destinataire. Une sonde est lue par une machine, jamais affichée à un usager, et son échec n'est
pas un refus métier : personne n'a demandé une réservation. Lui donner l'enveloppe d'erreur
inviterait à la traiter comme une route de service, avec un code métier qu'elle n'a pas.

> 💡 Un corps de sonde est souvent public. Une sonde s'appelle sans authentification, depuis la
> plateforme ; son corps ne doit donc nommer aucune adresse de base, aucune version, aucune
> trace d'exécution. `base: indisponible` suffit à un répartiteur de charge.

### B. Ce qu'une sonde a le droit de faire

Une sonde s'exécute en boucle, indéfiniment, sur chaque instance, y compris quand le service est
déjà chargé. Ce régime particulier interdit trois choses.

Aucune écriture : une sonde qui insère une ligne de contrôle, vide un cache ou purge un fichier
transforme la surveillance en générateur de charge, et laisse des traces dans les données qu'on
croyait propres. Aucun calcul lourd : une requête qui balaie une table ajoute du travail
précisément au moment où le service est lent, donc la sonde échoue à cause de sa propre
lenteur, et le diagnostic tourne en rond.

Aucune exception non attrapée, enfin. Une sonde qui lève rend 500, ce qui est un autre code, un
autre sens, et une trace d'exécution dans le journal à chaque passage.

La vérification retenue est donc la plus petite possible : `SELECT 1` sur une connexion déjà
prête, dans la limite de temps du protocole. Sur SQLite, l'attente par défaut avant d'abandonner
sur un fichier verrouillé est de cinq secondes ; c'est déjà trop long pour une sonde appelée
toutes les dix secondes, et cela se règle à la création du moteur, pas dans la route.

<a id="09-iii-brancher-la-sonde-sur-docker"></a>

## III. Brancher la sonde sur Docker

Une route de sonde n'est utile que si quelqu'un l'appelle. Le branchement se fait à deux
endroits, et les deux se confondent souvent : l'image déclare un contrôle par défaut, le
fichier de composition peut le remplacer et décider de ce qui attend quoi.

### A. `HEALTHCHECK` dans l'image

L'instruction `HEALTHCHECK` du `Dockerfile` enregistre une commande que le moteur exécute à
intervalles réguliers, à l'intérieur du conteneur. Son code de sortie fait le verdict : 0 pour
un conteneur sain, 1 pour un conteneur malade, 2 étant réservé et à ne pas employer.

| Option | Valeur par défaut | Ce qu'elle règle |
| --- | --- | --- |
| `--interval` | 30s | temps entre deux contrôles |
| `--timeout` | 30s | durée au-delà de laquelle un contrôle compte comme échec |
| `--start-period` | 0s | fenêtre de démarrage dont les échecs ne comptent pas |
| `--start-interval` | 5s | cadence des contrôles pendant cette fenêtre |
| `--retries` | 3 | nombre d'échecs consécutifs avant de conclure |

Le contrôle s'exécute dans le conteneur, donc sur `127.0.0.1` et sur le port interne : ni nom
d'hôte, ni port publié. C'est la première cause d'une sonde toujours rouge, l'adresse écrite
étant celle de la machine hôte et non celle du service.

```dockerfile
# image python:3.12-slim, application servie sur le port 8000
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

La forme en `python -c` n'est pas un détour : les images `python:3.12-slim` ne contiennent ni
`curl` ni `wget`, et installer un client HTTP (HyperText Transfer Protocol) pour la seule sonde
ajoute une dépendance et une surface d'attaque à l'image. Quand `curl` est présent, il s'emploie
avec `-f`, faute de quoi le programme sort avec le code 0 sur une réponse 500, et la sonde passe
au vert alors que le service rend des erreurs.

Deux règles du `Dockerfile` complètent celle-ci : seule la dernière instruction `HEALTHCHECK`
prend effet, et `HEALTHCHECK NONE` désactive celle qu'une image de base aurait laissée. Une
sonde héritée sans le savoir est une sonde qu'on n'a pas relue.

### B. `healthcheck` et `depends_on` dans le compose

Le fichier de composition reprend les mêmes réglages sous d'autres noms, et sa déclaration
remplace celle de l'image. Les deux options de la fenêtre de démarrage troquent leur trait
d'union contre un souligné, `--start-period` devenant `start_period` et `--start-interval`
devenant `start_interval` ; `disable: true` correspond à `HEALTHCHECK NONE`.

```yaml
# compose.yaml, un seul service
services:
  api:
    build: .
    image: ghcr.io/diginamicacademy/api-reservation:1.0.0
    env_file: .env
    command: ["sh", "-c", "python -m app.db.init && exec uvicorn app.main:app --host 0.0.0.0 --port 8000"]
    volumes:
      - donnees:/donnees
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"]
      interval: 10s
      timeout: 3s
      start_period: 30s
      retries: 3

volumes:
  donnees:
```

L'autre mécanisme est `depends_on`, dans sa forme longue, qui accepte trois conditions :
`service_started` (la valeur par défaut), `service_healthy` et `service_completed_successfully`.
Seule la deuxième consulte une sonde, et elle n'attend que le démarrage : Compose évalue la
condition une fois, puis ne retire pas le service dépendant si la dépendance tombe malade plus
tard. Un `depends_on` mal compris se prend pour une surveillance continue qu'il n'est pas.

Ici, le motif ne s'applique pas, et il vaut mieux le dire que le contourner : la base est un
fichier SQLite, pas un service, donc `condition: service_healthy` n'a aucune cible. L'attente
est portée par la commande du conteneur, qui exécute `python -m app.db.init` avant de lancer le
serveur. Pendant cette migration, rien n'écoute encore : la commande chaîne les deux étapes,
donc le port n'est ouvert qu'une fois la migration finie, et du dehors le conteneur démarre
sans être ni vivant ni prêt. L'état vivant mais pas prêt suppose un serveur qui répond déjà et
une base qui ne suit plus : il s'observe sur un redémarrage où le fichier SQLite est tenu en
écriture par un autre processus, la vivacité restant verte pendant que la préparation rend 503.

La seule façon d'exercer vraiment la directive est une variante à deux services : un service
`migrate` ponctuel, attendu par `api` en `service_completed_successfully`. Le motif reste
disponible pour un socle qui aurait un vrai serveur de base.

<a id="09-iv-ce-quune-sonde-ne-remplace-pas"></a>

## IV. Ce qu'une sonde ne remplace pas

Une sonde verte est une information étroite, et le risque est de la lire comme un certificat.
Elle répond à une question de disponibilité, posée sur un chemin, à un instant, et tout le
reste du service lui échappe.

### A. Un service qui répond mal

Un 200 ne dit rien de la qualité de ce qui est rendu. Une route peut répondre correctement une
liste vide parce qu'une requête a silencieusement porté sur la mauvaise table, et une sonde
verte ne verra rien : elle n'appelle pas cette route, et son contrat porte sur la capacité à
répondre, pas sur la justesse de la réponse.

Le même angle mort vaut pour la durée. Une sonde qui tolère trois secondes avant de conclure
déclare sain un service qui met deux secondes à rendre une réponse attendue en trois cents
millisecondes. La latence se mesure, elle ne se sonde pas : c'est une série de valeurs, pas un
verdict binaire.

### B. Le rôle des logs et des métriques

Trois instruments, trois lecteurs. La sonde est lue par la plateforme, qui en tire une décision
mécanique : envoyer du trafic, ou cesser d'en envoyer. Le journal est lu par une personne, à la
recherche d'une requête précise et de son identifiant de corrélation, quand il faut expliquer.
La métrique est lue par un seuil, parce qu'elle agrège et se compare dans le temps.

La conséquence pratique est un réglage du chapitre précédent : une sonde appelée toutes les dix
secondes sur chaque instance remplit le journal d'accès de lignes sans intérêt. Le chemin de
santé s'en filtre, et reste dans le journal applicatif quand la sonde rend 503, parce que c'est
alors un fait et non du bruit.

<a id="09-exercices"></a>

## Exercices

### Exercice 22 - Les deux sondes

Le socle n'expose aujourd'hui aucune route de sonde. Voici le contrat à tenir.

| Route | Question | Code quand tout va bien | Code sinon | Ce qu'elle touche |
| --- | --- | --- | --- | --- |
| `GET /health/live` | le processus répond-il ? | 200 | aucune réponse | rien |
| `GET /health/ready` | peut-on m'envoyer des requêtes ? | 200 | 503 | la base, en lecture seule |

1. écrivez les deux routes dans `app/routers/sante.py`, avec un modèle de corps commun, la
   seconde réutilisant `SessionDep` et un `SELECT 1` ;
2. montez le routeur dans `app/main.py`, sans préfixe, et vérifiez que les deux chemins
   apparaissent dans la documentation automatique ;
3. écrivez deux tests : le premier prouve que `/health/live` répond alors même qu'aucune session
   de base ne peut être créée ; le second prouve que `/health/ready` rend 503 quand la base est
   injoignable, sans supprimer ni déplacer le fichier de la vraie base ;
4. justifiez en une phrase le choix du 503, et dites pourquoi ce corps n'est pas l'enveloppe
   `{code, message}` du métier.

<details>
<summary>Corrigé - Exercice 22</summary>

**1. Les deux routes.**

```python
# app/routers/sante.py
"""Sondes de vivacité et de disponibilité. Aucune écriture, aucun accès métier."""

from fastapi import APIRouter, Response
from sqlalchemy import text
from sqlalchemy.exc import SQLAlchemyError
from sqlmodel import SQLModel

from app.db.session import SessionDep

router = APIRouter(tags=["sante"])


class EtatSante(SQLModel):
    """Contrat minimal d'une sonde : un état, et la dépendance en cause."""

    statut: str
    base: str | None = None


@router.get("/health/live", response_model=EtatSante)
def vivant() -> EtatSante:
    """Le processus répond. Aucune dépendance n'est interrogée ici."""
    return EtatSante(statut="ok")


@router.get("/health/ready", response_model=EtatSante)
def pret(session: SessionDep, reponse: Response) -> EtatSante:
    """La base répond-elle assez vite pour recevoir du trafic ?"""
    try:
        session.execute(text("SELECT 1"))
    except SQLAlchemyError:
        reponse.status_code = 503
        return EtatSante(statut="degrade", base="indisponible")
    return EtatSante(statut="ok", base="ok")
```

**2. Le montage.** `main.py` reste un assemblage, et le routeur de santé ne reçoit aucun
préfixe : les chemins publiés sont ceux du contrat, `GET /health/live` et `GET /health/ready`,
et non des variantes selon le point de montage. Le module `sante` s'ajoute donc à côté des
routeurs métier, avec le même geste.

```python
# app/main.py
"""Assemblage de l'application. Aucun accès à la base dans ce fichier."""

from fastapi import FastAPI

from app.routers import reservations, salles, sante

app = FastAPI(title="Réservation de salles")

app.include_router(salles.router)
app.include_router(reservations.router)
app.include_router(sante.router)
```

**3. Les deux tests.**

```python
# tests/test_sante.py
"""Les sondes, et ce qu'elles ont le droit de toucher."""

import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import Session

from app.db.session import get_session
from app.main import app


@pytest.fixture(autouse=True)
def aucun_remplacement_oublie():
    yield
    app.dependency_overrides.clear()


def test_vivant_repond_sans_base(client: TestClient):
    def session_impossible():
        raise AssertionError("la vivacité ne doit résoudre aucune session")

    app.dependency_overrides[get_session] = session_impossible
    reponse = client.get("/health/live")
    assert reponse.status_code == 200
    assert reponse.json() == {"statut": "ok", "base": None}


def test_pret_quand_la_base_repond(client: TestClient):
    reponse = client.get("/health/ready")
    assert reponse.status_code == 200
    assert reponse.json() == {"statut": "ok", "base": "ok"}


def test_pret_signale_la_base_indisponible(client: TestClient):
    def session_sans_base():
        # Le moteur ne se connecte pas à sa création : l'échec arrive au SELECT 1.
        moteur = create_engine("sqlite:////dossier/absent/base.db")
        with Session(moteur) as session:
            yield session

    app.dependency_overrides[get_session] = session_sans_base
    reponse = client.get("/health/ready")
    assert reponse.status_code == 503
    assert reponse.json() == {"statut": "degrade", "base": "indisponible"}
```

Le premier test est celui qui porte la propriété du chapitre : il rend toute création de session
impossible, et la route répond quand même. Si un jour quelqu'un ajoute une dépendance de base à
`/health/live`, ce test tombe, et c'est exactement ce qu'on lui demande.

Le troisième test ne touche pas au fichier réel : il remplace la dépendance par une session dont
le moteur pointe vers un dossier inexistant. L'échec survient à l'exécution du `SELECT 1`, donc
dans le corps de la route, et non à la résolution de la dépendance : c'est ce qui permet à la
route de rendre son 503 au lieu de laisser filer l'exception.

**4. Les deux justifications.** 503 dit "temporairement indisponible, réessayez plus tard", et
c'est le seul code qui donne à un répartiteur de charge une raison de retirer l'instance sans la
déclarer en panne ; 500 accuserait le code de la route. Le corps ne reprend pas l'enveloppe
`{code, message}` parce que la sonde n'est pas une route de service : elle est appelée par une
machine, aucun usager ne la voit, et son échec ne correspond à aucun refus métier. Lui prêter
l'enveloppe laisserait croire qu'un code métier y a sa place.

</details>

### Exercice 23 - Vivant mais pas prêt

Une équipe déploie l'API derrière une plateforme qui remplace toute instance dont la sonde de
vivacité échoue. Depuis la mise en service, le conteneur redémarre en boucle. L'extrait livré :

```dockerfile
HEALTHCHECK --interval=5s --timeout=2s --retries=2 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/ready', timeout=2)"
```

```sh
# entrée du conteneur
python -m app.db.init
exec uvicorn app.main:app --host 0.0.0.0 --port 8000
```

Le démarrage complet, migration comprise, prend une vingtaine de secondes. `docker inspect
--format '{{.RestartCount}}'` rend 7. L'équipe objecte : "la sonde répond, on l'a testée à la
main", et produit ceci.

```console
$ curl http://localhost:8000/health/ready
{"statut":"degrade","base":"indisponible"}
$ echo $?
0
```

1. dites qui décide du redémarrage, et pourquoi Docker seul n'explique pas la boucle ;
2. nommez la sonde en cause et la dépendance qu'elle interroge ;
3. donnez le `HEALTHCHECK` corrigé et le paramètre qui manquait, avec sa valeur ;
4. expliquez la réponse de `curl` alors que la sonde échouait ;
5. donnez la commande qui aurait tranché le diagnostic d'un coup, et ce qu'on y lit.

<details>
<summary>Corrigé - Exercice 23</summary>

**1. Qui redémarre.** Docker ne redémarre pas un conteneur malade : ses politiques de
redémarrage réagissent à la sortie du processus, pas au verdict de la sonde. Le redémarrage est
donc le fait de la plateforme, qui remplace une instance dont la vivacité échoue. Tant qu'on
cherche la cause dans le `Dockerfile` seul, on ne trouve rien, parce que la décision est prise
au-dessus.

**2. La sonde en cause.** C'est la sonde de vivacité, et elle interroge la base : le seul
`HEALTHCHECK` de l'image appelle `/health/ready`, qui exécute un `SELECT 1`. Pendant la
migration, le port n'est pas encore ouvert : la sonde est refusée sans recevoir de statut, et
elle sort en erreur. À 5 secondes d'intervalle, 2 secondes de délai et 2 échecs consécutifs, le
verdict tombe en une dizaine de secondes, alors que le démarrage en demande vingt. La plateforme
tue une instance qui était simplement en train de naître.

**3. La correction.** La vivacité ne teste que le processus, et la fenêtre de démarrage couvre
l'initialisation.

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"
```

Trois changements, un seul sujet : le chemin passe à `/health/live`, donc plus de dépendance
dans la vivacité ; `--start-period=30s` couvre le démarrage de vingt secondes, et les échecs de
cette fenêtre ne comptent pas ; `--interval`, `--timeout` et `--retries` reprennent des valeurs
ordinaires, l'urgence du démarrage étant désormais traitée par la fenêtre et non par une cadence
serrée. `/health/ready` reste en place : c'est la plateforme qui doit l'appeler, pour retirer
l'instance du trafic et l'y remettre, pas pour la tuer.

**4. La réponse de `curl`.** `curl` sans `-f` rend le code de sortie 0 dès que la connexion a
abouti et que la réponse a été reçue, quel que soit le code HTTP. Le `0` affiché par `$?` ne dit
donc pas que la sonde est bonne, il dit que `curl` s'est bien exécuté, et le corps affiché dit
l'inverse du verdict annoncé : 503, base indisponible. Avec `curl -f`, le code de sortie
basculerait à 22 et la conclusion de l'équipe se serait inversée toute seule.

**5. La commande qui tranche.** `docker inspect --format '{{json .State.Health}}' api | jq`
rend l'état, le nombre d'échecs consécutifs et l'historique des derniers contrôles, code de
sortie et sortie brute compris. On y lit `Status: unhealthy`, un `FailingStreak` qui monte, et
les dernières réponses rendues. `docker ps --filter health=unhealthy` liste de son côté les
conteneurs à examiner, ce qui suffit quand plusieurs tournent.

</details>

---

[← Chapitre précédent](08-journalisation-middleware.md) · [Sommaire](Readme.md) · [Chapitre suivant →](10-metriques-alerting.md)
