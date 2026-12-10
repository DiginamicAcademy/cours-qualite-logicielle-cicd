[← Chapitre précédent](11-TP-03-industrialisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# TP-03 - Corrigé

> **Nature :** corrigé du TP-03, travail pratique formatif · **Notation :** aucune · **Portée :** dépôt de référence et relecture du rendu

## Sommaire

- [I. Comment lire ce corrigé](#tp-03-corrige-i-comment-lire-ce-corrige)
- [II. Les contrôles locaux](#tp-03-corrige-ii-les-controles-locaux)
- [III. Les deux pipelines](#tp-03-corrige-iii-les-deux-pipelines)
- [IV. L'exécution](#tp-03-corrige-iv-l-execution)
- [V. Ce que le TP suivant reprend](#tp-03-corrige-v-ce-que-le-tp-suivant-reprend)

<a id="tp-03-corrige-i-comment-lire-ce-corrige"></a>

## I. Comment lire ce corrigé

Ce TP ne demande pas une route de plus : il demande qu'un dépôt tienne debout sans son auteur. Le corrigé donne donc des fichiers entiers, pas des morceaux à recoller, et pour chacun la phrase qui dit ce qu'il garantit et celle qui dit ce qu'il ne garantit pas. Un fichier de configuration dont on ne sait pas ce qu'il ne protège pas est une fausse assurance.

### A. Les trois jalons et ce que ce corrigé en donne

Le sujet découpe le travail en trois jalons, et ce corrigé suit ce découpage, parce qu'un dépôt livré d'un bloc ne montre pas dans quel ordre les pièces se tiennent.

| Jalon du sujet | Pièces données ici | Section |
| --- | --- | --- |
| 1. Les contrôles, du poste au geste de commit | `pyproject.toml`, `.pre-commit-config.yaml` | II |
| 2. Les deux pipelines | `.github/workflows/tests.yml`, `.github/workflows/cd.yml` | III |
| 3. L'exploitation | journal, sondes, métriques, `Dockerfile`, `entrypoint.sh`, `compose.yaml` | IV |

Trois choses restent à vous et ne figurent pas ici, parce qu'elles ne s'écrivent pas dans un corrigé : les preuves de `preuves/`, la `NOTE-FIN-DE-MODULE.md` et le tag `tp-03`. Le corrigé montre l'état du dépôt, pas le récit de votre propre campagne.

Une convention de nommage traverse tout le corrigé, et elle vient du socle, pas de ce corrigé : les routeurs vivent dans `app/routers/`, la session dans `app/db/session.py`, le middleware de journal dans `app/middlewares/journal.py`. Le chapitre 10 nomme sa route `app/routes/metrics.py` ; le fichier donné ici s'appelle `app/routers/metriques.py` pour rester dans le paquet des routeurs. Un seul des deux noms peut vivre dans un dépôt : gardez celui que votre socle a déjà.

### B. La recette, et sur quoi elle a été jouée

Les sorties recopiées plus bas sont réelles, obtenues le 10 décembre 2026 avec `ruff 0.17.6`, `mypy 2.4.1` et `pytest 9.2.0`, dans un interpréteur Python 3.13 où les dépendances du socle sont posées hors du système, atteintes par `PYTHONPATH`.

> ⚠️ Le socle du TP-02 n'est pas dans ce dépôt. `app/` n'y figure pas, et le code de ce corrigé a donc été exécuté sur une reconstruction du socle : les deux tables, les routes de salle et de réservation, `app/db/session.py` avec `SessionDep`. Les pièces publiées ici sont celles du corrigé, à l'octet près, et une comparaison automatique a vérifié que chaque bloc de code de ce fichier est identique au fichier exécuté, pour les 18 fichiers donnés. Conséquence à connaître : les comptes annoncés par `ruff` et `mypy` portent sur ce banc, pas sur votre dépôt.

| Contrôle | Commande | Résultat obtenu |
| --- | --- | --- |
| Style | `python -m ruff check .` | `All checks passed!` |
| Format | `python -m ruff format --check .` | `26 files already formatted` |
| Types | `python -m mypy app` | `Success: no issues found in 21 source files` |
| Suite | `python -m pytest -q` | `8 passed, 1 warning in 0.16s` |
| Suite avec couverture, la commande du workflow | `python -m pytest --cov=app --cov-report=term-missing --cov-report=xml` | `8 passed`, `TOTAL 292 21 93%`, `coverage.xml` écrit |
| Forme des artefacts | `python verifie_artefacts.py` | 30 contrôles, tous `[ok]` |

L'avertissement de la suite ne vient pas du code livré : il vient de `httpx` et du client de test de Starlette, qui annonce un changement de dépendance. Il ne fait pas échouer la suite et il ne la fera pas échouer avant longtemps.

Le chiffre de couverture, 93 pour cent, est celui du banc, socle de reconstruction compris. Il prouve que la commande de couverture du workflow fonctionne et produit son fichier ; il ne dit pas ce qu'un rendu doit atteindre, et aucun seuil n'est imposé ici.

Trois choses n'ont pas pu être exécutées ici, et aucune n'est présentée comme faite.

> ⚠️ Docker n'est pas disponible dans l'environnement de rédaction : `docker --version` rend `The command 'docker' could not be found in this WSL 2 distro.` et sort en code 1. Aucune image n'a été construite, aucun `docker compose up -d --wait` n'a été lancé, et les deux commandes du sujet restent à jouer chez vous. Ce qui a été vérifié l'est autrement : la forme du `Dockerfile`, du `entrypoint.sh` et du `compose.yaml` est contrôlée par le script cité plus haut, ligne par ligne.
> Les deux workflows n'ont pas tourné : ils demandent un dépôt GitHub, et ce corrigé a été écrit hors de GitHub. Leur YAML est valide et leurs commandes sont celles que le jalon 2 exécute localement.
> `pre-commit run --all-files` n'a pas tourné non plus : l'outil n'est pas installé ici. Les crochets pointent les mêmes versions que la recette locale, `v0.17.6` pour Ruff et `v2.4.1` pour mypy, ce qui les rend cohérents avec les sorties ci-dessus, mais une version épinglée n'est pas une version jouée.

<a id="tp-03-corrige-ii-les-controles-locaux"></a>

## II. Les contrôles locaux

### A. `pyproject.toml`

```toml
[tool.ruff]
line-length = 88
target-version = "py312"
extend-exclude = [".venv", "build", "dist"]

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "B", "ERA"]
ignore = [
    "B008",   # Depends() en valeur par defaut : forme que FastAPI impose
    "N818",   # ErreurMetier : nom francais assume, la regle exige le suffixe Error
    "UP046",  # Generic[T] impose par Pydantic v2
]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["E501"]   # un nom de test decrit le cas, la ligne depasse souvent

[tool.ruff.lint.isort]
known-first-party = ["app"]

[tool.mypy]
python_version = "3.12"
files = ["app"]
strict = false
disallow_untyped_defs = true
ignore_missing_imports = true
plugins = ["pydantic.mypy"]

# Aucune exception ne subsiste a la fin du jalon 1 : app est converti en entier.
# Si un module ne l'est pas encore, l'exception s'ecrit ainsi, et se retire avec lui :
# [[tool.mypy.overrides]]
# module = "app.repositories.*"
# disallow_untyped_defs = false
```

Chaque code écarté porte sa raison sur la même ligne, et trois d'entre elles se vérifient.

`B008` mord réellement sur la forme que FastAPI impose : `def route(session: Session = Depends(get_session))` déclenche la règle, alors que l'alias annoté `SessionDep` ne la déclenche pas. `N818` mord sur un refus métier nommé en français : `class ErreurMetier(Exception)` est signalé, parce que la règle exige le suffixe `Error`. `UP046` écarte la réécriture en syntaxe `PEP 695` que Ruff propose, et que Pydantic v2 ne sait pas encore lire.

Un code écarté de la configuration de référence du chapitre 3 n'est pas repris ici : `N805`, justifié là-bas par `cls dans les validators Pydantic`. La règle vise une méthode d'instance dont le premier argument n'est pas `self` ; un `@field_validator` de Pydantic v2 est une méthode de classe, et Ruff ne signale rien dessus. L'exception ne protégeait donc rien, et une exception qui ne protège rien est du bruit dans un fichier qu'on relit.

Deux limites à connaître sur ce fichier. `strict = false` laisse passer `Any`, et un `Any` bien placé annule la vérification en aval sans qu'aucune ligne ne le dise. `ignore_missing_imports = true` fait taire le cas d'une dépendance sans annotation, donc une bibliothèque non typée traverse le contrôle sans être vue.

- Garantit : un jeu de règles identique sur tous les postes et dans la CI, puisque le fichier est la seule source, et un `mypy` qui refuse toute fonction sans annotation dans `app`.
- Ne garantit pas : la justesse du code, ni la cohérence d'une annotation fausse mais acceptée, ni la qualité d'un test que mypy ne lit pas.

### B. `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: detect-private-key
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.6
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v2.4.1
    hooks:
      - id: mypy
        additional_dependencies:
          - pydantic>=2
          - sqlmodel
        stages: [pre-push]
```

Sept crochets, trois dépôts, trois versions épinglées. `ruff-check` corrige ce qui se corrige sans décision (`--fix`), et `ruff-format` réécrit la mise en forme : un commit qui part sans avoir passé ces deux-là ne part pas.

mypy est en `pre-push` et non en `pre-commit`, pour une raison de temps : il analyse le projet entier et coûte plusieurs secondes à chaque commit, ce qui pousse à contourner l'outil, et un crochet contourné ne protège plus rien. `detect-private-key` refuse une clé privée au moment où elle entre dans l'historique, ce qu'un contrôle de CI ne peut plus réparer une fois le commit poussé.

- Garantit : qu'aucun commit local ne parte avec du style faux, une clé privée ou un YAML cassé, et qu'aucun push ne parte avec une erreur de type.
- Ne garantit pas : que la suite de tests passe, puisque aucun crochet ne la lance, ni que les crochets soient installés, puisque `pre-commit install` reste un geste manuel par clone.

### C. Ce que chaque pièce garantit, et ce qu'elle ne garantit pas

| Pièce | Garantit | Ne garantit pas |
| --- | --- | --- |
| `[tool.ruff]` | la même ligne à 88 et le même jeu de règles partout | qu'une règle non sélectionnée n'aurait rien trouvé |
| `[tool.ruff.lint] ignore` | que les exceptions sont nommées, datées et relues | qu'une exception reste justifiée six mois plus tard |
| `[tool.ruff.lint.per-file-ignores]` | que la longueur de ligne ne bloque pas un nom de test explicite | rien d'autre : la portée est un seul code, sur un seul dossier |
| `[tool.mypy] disallow_untyped_defs` | qu'aucune fonction de `app` n'échappe à l'annotation | que l'annotation soit juste, ni que le corps soit vérifié sans `Any` |
| `plugins = ["pydantic.mypy"]` | que les modèles Pydantic soient lus avec leurs champs générés | la justesse d'un validateur, que mypy ne sait pas exécuter |
| `.pre-commit-config.yaml` | un refus local, avant que le commit n'existe | un contournement par `git commit --no-verify`, qui laisse tout passer |

<a id="tp-03-corrige-iii-les-deux-pipelines"></a>

## III. Les deux pipelines

### A. `.github/workflows/tests.yml`

```yaml
# Controles avant chaque push et chaque proposition de modification.
name: Tests

on: [push, pull_request]

jobs:
  tests:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Recuperer le code
        uses: actions/checkout@v7

      - name: Installer Python
        uses: actions/setup-python@v7
        with:
          python-version: "3.12"

      - name: Installer les dependances
        run: python -m pip install -r requirements.txt -r requirements-dev.txt

      - name: Verifier le style
        run: |
          python -m ruff check .
          python -m ruff format --check .

      - name: Verifier les types
        run: python -m mypy app

      - name: Lancer la suite
        run: python -m pytest --cov=app --cov-report=term-missing --cov-report=xml

      - name: Publier le rapport de couverture
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: couverture
          path: coverage.xml
          retention-days: 7
          if-no-files-found: error
```

L'ordre des étapes est celui du coût croissant : le style rend son verdict en une seconde, les types en quelques secondes, la suite plus longtemps. Un fichier mal indenté se voit avant d'avoir attendu l'installation complète.

`permissions: contents: read` est le point que la plupart des rendus oublient. Sans cette ligne, le jeton du workflow porte les droits par défaut du dépôt, et une étape compromise peut écrire dans le code. Ici, la CI lit et rien de plus.

`if: always()` sur la publication de l'artefact est ce qui rend le rapport utile : quand la suite échoue, c'est précisément le moment où l'on veut la couverture, et sans cette ligne l'étape serait sautée. `if-no-files-found: error` empêche l'artefact vide, qui passe pour un succès dans l'interface.

- Garantit : qu'aucun commit ne reste vert sans avoir passé le style, les types et la suite, et qu'un rapport de couverture est attaché à chaque exécution.
- Ne garantit pas : que la couverture soit suffisante, puisqu'aucun `--cov-fail-under` ne pose de seuil, ni que les tests vérifient la bonne chose : une suite de tests verts peut couvrir un contrat faux.

### B. `.github/workflows/cd.yml`

```yaml
# Livraison : une image publiee sur chaque tag, avec trois etiquettes.
name: Livraison

on:
  push:
    tags:
      - "v*"

env:
  IMAGE: ghcr.io/diginamicacademy/cours-qualite-logicielle-cicd-api

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - name: Recuperer le code
        uses: actions/checkout@v7

      - name: Connexion au registre
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Construire et publier
        id: publication
        uses: docker/build-push-action@v7
        with:
          context: .
          push: true
          tags: |
            ${{ env.IMAGE }}:${{ github.sha }}
            ${{ env.IMAGE }}:${{ github.ref_name }}
            ${{ env.IMAGE }}:latest

      - name: Publier l'empreinte
        run: |
          echo "image publiee : ${{ steps.publication.outputs.digest }}"
```

Le déclencheur est un tag `v*`, et pas un push sur `main` : une image est un artefact daté, et une livraison qui part à chaque commit produit des dizaines d'images dont aucune ne répond de rien. Le tag est le geste qui dit "celle-là".

`permissions` porte deux droits, `contents: read` et `packages: write`, et ce second droit est le seul qui permette de publier sur `ghcr.io`. Les déclarer dans le fichier plutôt que de compter sur les valeurs par défaut du dépôt rend le workflow lisible par celui qui le relit, et le rend insensible à un réglage d'organisation qu'on ne voit pas depuis le fichier.

Trois étiquettes pour une seule image, et chacune répond à une question différente : `github.sha` dit ce qui tourne au commit près, `github.ref_name` donne la version lisible, `latest` suit la dernière livraison. La dernière ligne publie l'empreinte, qui est la seule identité qu'un registre ne peut pas réattribuer.

> ⚠️ Une étiquette ne se réécrit jamais. Repousser `v1.0.0` sur un autre commit rend le retour arrière impossible : l'image que la production a tirée n'existe plus sous ce nom, et le registre ne dit nulle part qu'elle a changé. Un correctif se publie sous `v1.0.1`, même s'il ne change qu'une ligne.

- Garantit : qu'à chaque tag correspond une image publiée, étiquetée par commit, par version et par `latest`, avec son empreinte notée dans le journal du run.
- Ne garantit pas : que l'image démarre, puisqu'aucune étape ne la lance, ni que ses tables soient à jour, ni qu'elle ait été testée ailleurs que dans la CI du même commit.

### C. Ce que chaque pipeline garantit, et ce qu'il ne garantit pas

| Pipeline | Garantit | Ne garantit pas |
| --- | --- | --- |
| `tests.yml` | un verdict sur le style, les types et la suite, avant toute fusion | qu'un test couvre le cas qui compte, ni qu'un seuil de couverture soit atteint |
| `tests.yml`, artefact | une couverture téléchargeable même quand la suite échoue | qu'elle soit lue par quelqu'un |
| `cd.yml` | une image adressable par commit, par version et par `latest` | que l'image tourne : rien ne la démarre |
| `cd.yml`, droits | qu'un jeton de CI en écriture ne sorte pas du registre | qu'un `GITHUB_TOKEN` ne fuie pas dans une étape qui l'imprime |

<a id="tp-03-corrige-iv-l-execution"></a>

## IV. L'exécution

### A. Le journal, du formateur à l'enregistrement

Le journal demande quatre responsabilités distinctes, et ce corrigé les sépare en autant de fichiers : écrire la ligne, savoir quelle requête on écrit, décider ce qui entre dans la ligne, et brancher le tout une fois pour toutes. Le découpage se lit dans l'ordre où une requête les traverse.

#### 1. `app/middlewares/journal.py`

```python
"""Journal d'accès : une ligne JSON par requête, avec son identifiant."""

import logging
import re
import time
import uuid
from collections.abc import Awaitable, Callable

from fastapi import Request, Response

from app.journal_contexte import request_id
from app.middlewares.adresse import anonymise_ip

journal = logging.getLogger("app.acces")

IDENTIFIANT_VALIDE = re.compile(r"[A-Za-z0-9._-]{1,64}")
APPEL = Callable[[Request], Awaitable[Response]]


def identifiant_de(request: Request) -> str:
    """Reprend l'identifiant de l'appelant s'il est acceptable, en génère un sinon."""
    fourni = request.headers.get("X-Request-ID", "")
    if IDENTIFIANT_VALIDE.fullmatch(fourni):
        return fourni
    return uuid.uuid4().hex


def _champs(request: Request, statut: int, debut: float) -> dict[str, object]:
    """Champs communs aux deux lignes, celle du succès et celle de l'échec."""
    return {
        "methode": request.method,
        "route": request.url.path,
        "statut": statut,
        "duree_ms": int((time.perf_counter() - debut) * 1000),
        "ip": anonymise_ip(request.client.host if request.client else None),
    }


async def journaliser(request: Request, call_next: APPEL) -> Response:
    """Écrit une ligne d'accès par requête, y compris quand le service échoue."""
    debut = time.perf_counter()
    identifiant = identifiant_de(request)
    jeton = request_id.set(identifiant)
    try:
        try:
            reponse = await call_next(request)
        except Exception:
            journal.exception("requete en echec", extra=_champs(request, 500, debut))
            raise
        reponse.headers["X-Request-ID"] = identifiant
        journal.info(
            "requete traitee", extra=_champs(request, reponse.status_code, debut)
        )
        return reponse
    finally:
        request_id.reset(jeton)
```

Trois décisions valent d'être lues.

L'identifiant est repris de l'appelant seulement s'il est conforme, et remplacé sinon. Le motif accepte lettres, chiffres, point, tiret et souligné, sur 64 caractères au plus : sans cette borne, un appelant écrit ce qu'il veut dans vos journaux, y compris une chaîne de deux mille caractères ou une coupure de ligne qui fabrique une fausse entrée. Un identifiant refusé est remplacé par un identifiant neuf, et c'est le neuf qui part dans la réponse.

`time.perf_counter()` et non `time.time()` : le premier est monotone, le second recule quand l'horloge système se resynchronise, et une durée négative dans un journal fait chercher un défaut qui n'existe pas. La conversion en millisecondes entières rend les valeurs comparables et triables.

Le `try` interne journalise l'échec puis relance l'exception, et le `finally` remet le contexte à son état d'avant. Sans le `finally`, l'identifiant d'une requête resterait collé à la tâche suivante, et deux requêtes différentes porteraient le même identifiant dans le journal : c'est le genre de défaut qui ne se voit qu'une fois en production, quand on cherche à démêler deux incidents.

- Garantit : une ligne par requête, y compris pour un `500` non attrapé, un identifiant partagé par toutes les lignes d'une même requête et renvoyé dans `X-Request-ID`.
- Ne garantit pas : qu'une requête refusée par le serveur avant le routage (une requête HTTP malformée, rejetée par uvicorn) soit journalisée, ni que la ligne existe si le processus meurt pendant la requête.

#### 2. `app/middlewares/adresse.py`

```python
"""Masquage de la partie terminale d'une adresse IP."""


def anonymise_ip(ip: str | None) -> str:
    """Masque la partie terminale d'une adresse IP, et garde le réseau."""
    if not ip:
        return "inconnu"
    if ":" in ip:
        groupes = ip.split(":")
        return ":".join(groupes[:4]) + "::"
    parties = ip.split(".")
    if len(parties) == 4:
        return f"{parties[0]}.{parties[1]}.{parties[2]}.0"
    return ip
```

Supprimer l'adresse entière réglerait la confidentialité et créerait un autre problème : devant une panne de charge, la première question est de distinguer un client qui martèle une route d'un millier de clients qui la consultent. Le masquage garde le réseau et perd la machine.

- Garantit : que le dernier octet d'une IPv4 et la fin d'une IPv6 ne sont pas écrits dans le journal.
- Ne garantit pas : l'anonymat, puisqu'un `/24` désigne un réseau et souvent un site, ni la justesse derrière un proxy, où `request.client` est l'adresse du proxy et non celle du client.

#### 3. `app/journal_contexte.py`

```python
"""Identifiant de corrélation, propre à la tâche asynchrone en cours."""

import contextvars
import logging

request_id: contextvars.ContextVar[str] = contextvars.ContextVar(
    "request_id", default="-"
)


class InjecteIdentifiant(logging.Filter):
    """Ajoute l'identifiant de corrélation à chaque enregistrement."""

    def filter(self, record: logging.LogRecord) -> bool:
        """Écrit l'identifiant courant sur l'enregistrement, et laisse passer."""
        record.request_id = request_id.get()  # type: ignore[attr-defined]
        return True
```

Une variable globale ne conviendrait pas : deux requêtes servies en même temps l'écraseraient tour à tour, et le journal d'une réservation porterait l'identifiant de la requête voisine. Une `ContextVar` est propre à la tâche asynchrone qui la pose, ce qui est exactement la portée d'une requête HTTP.

- Garantit : que l'identifiant suit la tâche et non le processus, donc que deux requêtes concurrentes ne se mélangent pas.
- Ne garantit pas : la propagation dans un fil d'exécution lancé à la main ou dans une tâche asynchrone détachée, qui repartent du contexte au moment de leur création.

#### 4. `app/journal_formateur.py`

```python
"""Formateur de journal : un événement, une ligne de JSON."""

import json
import logging
from datetime import datetime

CHAMPS = (
    "methode",
    "route",
    "statut",
    "duree_ms",
    "request_id",
    "ip",
    "code",
)


class FormateurJSON(logging.Formatter):
    """Rend un événement de journal sous forme d'une ligne JSON."""

    def format(self, record: logging.LogRecord) -> str:
        """Construit la ligne, et n'y met que les champs prévus."""
        entree: dict[str, object] = {
            "horodatage": datetime.fromtimestamp(record.created)
            .astimezone()
            .isoformat(timespec="milliseconds"),
            "niveau": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
        for champ in CHAMPS:
            valeur = getattr(record, champ, None)
            if valeur is not None:
                entree[champ] = valeur
        if record.exc_info:
            entree["exception"] = self.formatException(record.exc_info)
        return json.dumps(entree, ensure_ascii=False)
```

`CHAMPS` est une liste fermée, et c'est le point de sûreté du fichier : ce qui n'y est pas n'entre pas dans la ligne, même si le code appelant l'a passé dans `extra`. Un middleware qui journalise `request.headers` en bloc écrit le jeton d'authentification dans un fichier que tout le monde lit ; ici, l'en-tête n'a pas de place pour entrer.

`ensure_ascii=False` garde les accents lisibles au lieu de les rendre en séquences d'échappement, et `json.dumps` garantit à lui seul qu'aucune valeur ne peut casser la ligne : un guillemet, un saut de ligne ou un retour chariot dans un champ sont échappés, et la ligne reste une ligne.

- Garantit : une ligne JSON valide par événement, l'échappement des valeurs, et la liste fermée des champs écrits.
- Ne garantit pas : que la ligne soit courte : une trace d'exception complète pèse plusieurs kilo-octets, et rien ici ne la tronque.

#### 5. `app/journal_config.py`

```python
"""Configuration du journal : un formateur, une sortie, un filtre, une fois."""

import logging
import sys
from typing import TextIO

from app.journal_contexte import InjecteIdentifiant
from app.journal_formateur import FormateurJSON


def configure_journal(niveau: int = logging.INFO, flux: TextIO | None = None) -> None:
    """Installe le formateur JSON et le filtre sur le journal de l'application."""
    gestionnaire = logging.StreamHandler(flux if flux is not None else sys.stdout)
    gestionnaire.setFormatter(FormateurJSON())
    gestionnaire.addFilter(InjecteIdentifiant())
    racine = logging.getLogger("app")
    racine.handlers.clear()
    racine.addHandler(gestionnaire)
    racine.setLevel(niveau)
    racine.propagate = False
```

Le formateur et le filtre s'installent une fois, au démarrage, et pas à chaque requête : les poser dans le middleware fabriquerait un gestionnaire par appel, donc des lignes en double et une fuite de mémoire qui grandit avec le trafic. `racine.handlers.clear()` rend la fonction idempotente, ce qui compte puisqu'elle est appelée à l'import du module d'application et de nouveau par les tests.

Le paramètre `flux` existe pour une seule raison : les tests. Il permet de brancher la sortie sur un tampon en mémoire et d'affirmer sur les lignes produites, sans dépendre de la capture de la sortie standard. La production ne le renseigne pas.

- Garantit : une seule sortie, un seul formateur, pas de doublon, et une configuration rejouable.
- Ne garantit pas : la rotation du fichier, ni l'envoi vers une collecte : la sortie est la sortie standard, et c'est l'exploitant qui la reprend.

#### 6. L'enregistrement, dans `app/main.py`

```python
"""Application de réservation de salles, industriée pour l'exploitation."""

import logging

from fastapi import FastAPI
from starlette.middleware.base import BaseHTTPMiddleware

from app.journal_config import configure_journal
from app.middlewares.journal import journaliser
from app.middlewares.metriques import mesurer_requete
from app.routers import metriques, reservations, salles, sante

configure_journal(logging.INFO)

app = FastAPI(title="Reservation de salles")

app.add_middleware(BaseHTTPMiddleware, dispatch=mesurer_requete)
app.add_middleware(BaseHTTPMiddleware, dispatch=journaliser)

app.include_router(salles.router)
app.include_router(reservations.router)
app.include_router(sante.router)
app.include_router(metriques.router)
```

C'est la ligne `app.add_middleware(...)` qui fait exister le middleware, et c'est le point où la plupart des rendus échouent : la fonction `journaliser` est écrite, importable, testée peut-être, et aucune requête ne la traverse parce que personne ne l'a enregistrée. Un middleware non enregistré ne produit pas une erreur, il produit du silence.

L'ordre des deux enregistrements n'est pas décoratif. FastAPI empile les middlewares, et le dernier ajouté est le plus externe : `journaliser`, ajouté en second, voit donc la requête avant la mesure et la réponse après elle, ce qui fait que la durée du journal englobe la mesure. Un journal placé à l'intérieur mesurerait moins que ce que le client attend.

Les noms des modules du socle sont ceux de ce dépôt de référence. Chez vous, seules les deux lignes `add_middleware` et les deux `include_router` de la fin changent ; les fichiers du journal, eux, sont complets ci-dessus.

- Garantit : que chaque requête traversée par l'application est journalisée et mesurée, y compris celles d'un routeur ajouté plus tard, puisque le middleware vaut pour l'application entière.
- Ne garantit pas : que la configuration du journal soit posée avant l'import de FastAPI dans tous les cas de figure, ni que le journal soit correct si un autre module reconfigure la racine `app` après ce fichier.

### B. Les sondes

#### 1. `app/routers/sante.py`

```python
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

Deux routes et non une seule, parce qu'elles répondent à deux questions que l'exploitant pose à deux moments différents. La vivacité dit "le processus est vivant" : si elle échoue, il faut redémarrer le conteneur, et la relancer pendant un redémarrage ne sert à rien. La disponibilité dit "je peux recevoir du trafic" : si elle échoue, il faut sortir l'instance du répartiteur sans la tuer, et redémarrer n'y changerait rien.

C'est pourquoi `vivant` ne touche à aucune dépendance. Une vivacité qui interroge la base redémarre le conteneur à chaque incident de base, et un redémarrage ne répare pas une base tombée : il ajoute une panne à la panne. Le redémarrage doit rester la réponse à un processus bloqué, pas à une dépendance absente.

Le `SELECT 1` de la disponibilité est une lecture qui ne lit aucune table : elle prouve que la connexion s'ouvre et que la base répond, sans dépendre du schéma ni d'une ligne qui pourrait ne pas exister. Le `503` est rendu par le corps de la réponse passée en paramètre, ce qui laisse le modèle expliquer la cause au lieu de rendre une erreur nue.

- Garantit : que le processus vivant est distingué d'un service prêt, et qu'une base illisible rend `503` plutôt que `200`.
- Ne garantit pas : que la base soit la bonne ni que son schéma soit à jour, puisqu'un `SELECT 1` passe sur une base vide comme sur une base migrée, ni que la sonde réponde vite sous charge, le délai étant fixé côté appelant.

#### 2. La sonde dans l'image

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"
```

La sonde est écrite avec la bibliothèque standard, et c'est volontaire : elle doit fonctionner même si l'image a perdu ses dépendances applicatives, ce qui est précisément le cas où l'on a besoin d'elle. `--start-period=30s` laisse le temps aux tables de se créer au premier démarrage, sans quoi une image saine serait déclarée malade avant d'avoir fini de démarrer.

- Garantit : que Docker marque le conteneur `healthy` ou `unhealthy` selon la route de vivacité, sans dépendance ajoutée.
- Ne garantit pas : que le service soit prêt, puisque la vivacité ne teste pas la base ; c'est la route `ready`, interrogée par le compose ou par un répartiteur, qui porte ce verdict.

### C. Les métriques

#### 1. `app/metrics.py`

```python
"""Mesures exposées au format texte attendu par une collecte Prometheus."""

from threading import Lock

SEAUX = (0.005, 0.01, 0.025, 0.05, 0.1, 0.25, 0.5, 1.0, 2.5, 5.0)

REQUETES = "http_requests_total"
DUREES = "http_request_duration_seconds"
EN_COURS = "http_requests_inprogress"

AIDE = {
    REQUETES: ("counter", "Nombre de requetes HTTP servies."),
    DUREES: ("histogram", "Duree des requetes HTTP, en secondes."),
    EN_COURS: ("gauge", "Requetes HTTP en cours de traitement."),
}

Cle = tuple[str, tuple[tuple[str, str], ...]]

_VALEURS: dict[Cle, float] = {}
_SEAUX: dict[Cle, list[int]] = {}
_SOMMES: dict[Cle, float] = {}
_NOMBRES: dict[Cle, int] = {}
_VERROU = Lock()


def _cle(nom: str, etiquettes: dict[str, str]) -> Cle:
    """Identifie une série par son nom et ses étiquettes triées."""
    return (nom, tuple(sorted(etiquettes.items())))


def incrementer(nom: str, etiquettes: dict[str, str]) -> None:
    """Ajoute un au compteur désigné par son nom et ses étiquettes."""
    cle = _cle(nom, etiquettes)
    with _VERROU:
        _VALEURS[cle] = _VALEURS.get(cle, 0.0) + 1.0


def ajuster_jauge(nom: str, etiquettes: dict[str, str], delta: float) -> None:
    """Déplace une jauge de delta, à la hausse comme à la baisse."""
    cle = _cle(nom, etiquettes)
    with _VERROU:
        _VALEURS[cle] = _VALEURS.get(cle, 0.0) + delta


def observer(nom: str, etiquettes: dict[str, str], valeur: float) -> None:
    """Range une observation dans le seau qui la contient, et tient la somme."""
    cle = _cle(nom, etiquettes)
    with _VERROU:
        comptes = _SEAUX.setdefault(cle, [0] * len(SEAUX))
        for indice, borne in enumerate(SEAUX):
            if valeur <= borne:
                comptes[indice] += 1
                break
        _SOMMES[cle] = _SOMMES.get(cle, 0.0) + valeur
        _NOMBRES[cle] = _NOMBRES.get(cle, 0) + 1


def _etiquettes(etiquettes: tuple[tuple[str, str], ...], **ajout: str) -> str:
    """Rend le bloc d'étiquettes d'une ligne, entre accolades."""
    paires = {cle: valeur for cle, valeur in etiquettes}
    paires.update(ajout)
    return "{" + ",".join(f'{cle}="{valeur}"' for cle, valeur in paires.items()) + "}"


def rendre() -> str:
    """Rend le corps texte attendu par une collecte Prometheus."""
    lignes: list[str] = []
    with _VERROU:
        valeurs = dict(_VALEURS)
        seaux = {cle: list(comptes) for cle, comptes in _SEAUX.items()}
        sommes = dict(_SOMMES)
        nombres = dict(_NOMBRES)

    noms = sorted({nom for nom, _ in valeurs} | {nom for nom, _ in seaux})
    for nom in noms:
        type_, description = AIDE.get(nom, ("untyped", ""))
        lignes.append(f"# HELP {nom} {description}")
        lignes.append(f"# TYPE {nom} {type_}")
        for (nom_serie, etiquettes), valeur in sorted(valeurs.items()):
            if nom_serie == nom:
                lignes.append(f"{nom}{_etiquettes(etiquettes)} {valeur}")
        for nom_serie, etiquettes in sorted(seaux):
            if nom_serie != nom:
                continue
            total = nombres[(nom_serie, etiquettes)]
            cumul = 0
            for borne, compte in zip(
                SEAUX, seaux[(nom_serie, etiquettes)], strict=True
            ):
                cumul += compte
                lignes.append(
                    f"{nom}_bucket{_etiquettes(etiquettes, le=str(borne))} {cumul}"
                )
            lignes.append(f"{nom}_bucket{_etiquettes(etiquettes, le='+Inf')} {total}")
            somme = sommes[(nom_serie, etiquettes)]
            lignes.append(f"{nom}_sum{_etiquettes(etiquettes)} {somme}")
            lignes.append(f"{nom}_count{_etiquettes(etiquettes)} {total}")
    return "\n".join(lignes) + "\n"
```

Les seaux sont stockés en comptes non cumulés, et le cumul se calcule au rendu. C'est ce que le format attend : une ligne `le="0.1"` compte toutes les observations inférieures ou égales à 0,1 seconde, pas seulement celles de ce seau. Stocker directement le cumul interdirait de changer les bornes après coup.

Le verrou n'est pas décoratif : les routes synchrones s'exécutent dans un pool de fils, deux requêtes peuvent incrémenter le même compteur en même temps, et `dict[cle] = dict.get(cle, 0) + 1` entre deux fils perd des incréments sans le dire. Le rendu copie les dictionnaires sous verrou et formate hors du verrou, pour qu'une collecte lente ne bloque pas les requêtes.

Les étiquettes sont triées dans la clé, ce qui donne une identité stable et un ordre d'écriture déterministe : sans tri, deux combinaisons identiques construites dans un ordre différent produiraient deux séries, et la collecte refuserait le doublon.

- Garantit : le format texte attendu, avec `# HELP` et `# TYPE`, des séries identifiées par leurs étiquettes triées, et des écritures protégées entre fils.
- Ne garantit pas : la persistance, puisque tout est en mémoire et repart à zéro au redémarrage, ni un plafond de mémoire, puisqu'une nouvelle combinaison d'étiquettes crée une série qui n'est jamais évincée.

#### 2. `app/middlewares/metriques.py`

```python
"""Comptage et mesure d'une requête, dans le middleware qui la voit passer."""

import time
from collections.abc import Awaitable, Callable

from fastapi import Request, Response

from app.metrics import (
    DUREES,
    EN_COURS,
    REQUETES,
    ajuster_jauge,
    incrementer,
    observer,
)

APPEL = Callable[[Request], Awaitable[Response]]


def _gabarit(request: Request) -> str:
    """Rend le gabarit de route reconnu, jamais le chemin demandé brut."""
    route = request.scope.get("route")
    return str(getattr(route, "path", "sans-route"))


async def mesurer_requete(request: Request, call_next: APPEL) -> Response:
    """Compte la requête, range sa durée, et suit le nombre d'appels en cours."""
    debut = time.perf_counter()
    ajuster_jauge(EN_COURS, {}, 1.0)
    try:
        reponse = await call_next(request)
    except Exception:
        ajuster_jauge(EN_COURS, {}, -1.0)
        incrementer(
            REQUETES,
            {"route": _gabarit(request), "methode": request.method, "statut": "500"},
        )
        raise
    ajuster_jauge(EN_COURS, {}, -1.0)
    incrementer(
        REQUETES,
        {
            "route": _gabarit(request),
            "methode": request.method,
            "statut": str(reponse.status_code),
        },
    )
    observer(DUREES, {"route": _gabarit(request)}, time.perf_counter() - debut)
    return reponse
```

L'étiquette de route porte le gabarit reconnu, `"/reservations/{reservation_id}"`, et jamais le chemin demandé. C'est la règle de cardinalité du chapitre 10 appliquée telle quelle : un chemin brut fait une série par identifiant demandé, et mille réservations consultées fabriquent mille séries que rien ne supprime. Une étiquette qui porte un identifiant n'est plus une mesure, c'est un journal déguisé, et il existe déjà.

Le `statut` est écrit en texte, `"201"`, et non en nombre : c'est ainsi que le format d'exposition range les étiquettes, et un flottant y produirait `201.0`, qui n'est plus la même série.

La branche d'exception compte le `500` avant de relancer, sans quoi une erreur non attrapée ne figurerait ni au compteur ni à l'histogramme, et le taux d'erreur mesuré serait celui des erreurs déjà attrapées, c'est-à-dire le moins intéressant.

La jauge du nombre de requêtes en cours n'a pas d'étiquette `route`, et c'est une décision, non un oubli : elle s'incrémente avant le routage, à un moment où le gabarit n'est pas encore connu. L'étiqueter demanderait un second point d'entrée à l'intérieur du routeur, pour un gain nul dès qu'on lit la jauge comme un total.

- Garantit : un compteur par route, méthode et statut, une distribution des durées par route, et une jauge du travail en cours, y compris pour les échecs non attrapés.
- Ne garantit pas : que la durée mesure ce que le client attend, puisqu'elle s'arrête quand l'objet réponse est prêt et non quand le dernier octet est parti, ni que la collecte elle-même ne soit pas comptée.

#### 3. `app/routers/metriques.py`

```python
"""Route de collecte des métriques, lue par une machine et non par un usager."""

from fastapi import APIRouter, Response

from app.metrics import rendre

router = APIRouter(tags=["metriques"])


@router.get("/metrics", include_in_schema=False)
def metriques() -> Response:
    """Rend les mesures au format texte attendu par la collecte."""
    return Response(content=rendre(), media_type="text/plain; version=0.0.4")
```

Le type MIME `text/plain; version=0.0.4` n'est pas une décoration : le client de collecte s'en sert pour savoir quel format il lit, et une réponse annoncée en `application/json` est rejetée.

`include_in_schema=False` sort la route de la documentation automatique : elle n'est pas faite pour un humain, et l'y exposer invite à la cliquer.

- Garantit : que la collecte trouve ses mesures au chemin conventionnel, au bon type.
- Ne garantit pas : la confidentialité. La route est ouverte : elle expose le nombre de requêtes par route et par statut, et c'est au réseau ou à un répartiteur d'en restreindre l'accès, pas à ce fichier.

#### 4. Le corps obtenu, recopié d'une exécution

```text
# HELP http_request_duration_seconds Duree des requetes HTTP, en secondes.
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{route="/salles",le="0.005"} 1
http_request_duration_seconds_bucket{route="/salles",le="0.01"} 2
http_request_duration_seconds_bucket{route="/salles",le="0.025"} 2
http_request_duration_seconds_bucket{route="/salles",le="+Inf"} 2
http_request_duration_seconds_sum{route="/salles"} 0.009803381999518024
http_request_duration_seconds_count{route="/salles"} 2
# HELP http_requests_inprogress Requetes HTTP en cours de traitement.
# TYPE http_requests_inprogress gauge
http_requests_inprogress{} 1.0
# HELP http_requests_total Nombre de requetes HTTP servies.
# TYPE http_requests_total counter
http_requests_total{methode="GET",route="/salles",statut="200"} 1.0
http_requests_total{methode="POST",route="/salles",statut="201"} 1.0
```

L'extrait est raccourci sur les seaux, qui vont de 0,005 à 5 secondes puis `+Inf`. La jauge vaut 1,0 au moment de la collecte parce que la requête de collecte elle-même est en cours : c'est cohérent, et c'est ce qui explique qu'une jauge à 0 ne se voie jamais.

### D. L'image

#### 1. `Dockerfile`

```dockerfile
# syntax=docker/dockerfile:1
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt

FROM python:3.12-slim AS runtime
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1
ENV RESERVATIONS_BASE=/data/reservations.db
RUN groupadd --system app \
    && useradd --system --gid app --home-dir /app --shell /usr/sbin/nologin app \
    && mkdir -p /data \
    && chown -R app:app /data
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY --chown=app:app app ./app
COPY --chown=app:app entrypoint.sh ./entrypoint.sh
USER app
EXPOSE 8000
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"
ENTRYPOINT ["sh", "./entrypoint.sh"]
```

Deux étages, et ce n'est pas une coquetterie. Le premier installe les dépendances avec `pip`, qui a besoin d'un compilateur pour certaines roues ; le second ne reçoit que le résultat, l'environnement virtuel, et ne porte donc ni `gcc` ni les en-têtes. L'image finale est plus petite et sa surface d'attaque aussi.

`COPY requirements.txt` avant `COPY app` est ce qui rend le cache utile : tant que les dépendances ne changent pas, la couche d'installation n'est pas rejouée à chaque modification d'une ligne de code. L'ordre inverse ferait réinstaller les dépendances à chaque commit.

Aucun `COPY . .` : ce serait le moyen le plus court d'embarquer `.git`, un `.env` et la base `reservations.db` dans une image publiée. Les deux copies nommées, avec `--chown`, disent exactement ce qui entre.

`USER app` avant la fin, et le compte est créé sans shell de connexion. Un processus qui tourne en `root` dans un conteneur n'est pas moins dangereux qu'ailleurs : une évasion du conteneur hérite de ses droits.

`PYTHONUNBUFFERED=1` n'est pas un détail de confort : sans lui, la sortie standard est tamponnée, et les lignes de journal du middleware arrivent par paquets, parfois après la mort du processus, ce qui vide de sens la ligne même qu'on cherche.

- Garantit : un processus non-`root`, sans outils de compilation dans l'image finale, sans fichier de développement, avec la sonde déclarée et les dépendances copiées avant le code.
- Ne garantit pas : la reproductibilité au bit près, puisque l'image de base est un tag mouvant et que `pip` n'épingle pas par empreinte, ni que l'image démarre, ce qui n'a pas été vérifié ici.

#### 2. `entrypoint.sh`

```sh
#!/bin/sh
# entrypoint.sh : tables, puis serveur.
set -eu

python -m app.db.init

exec uvicorn app.main:app --host 0.0.0.0 --port 8000
```

`set -eu` interrompt le script au premier échec, au lieu de laisser le serveur démarrer sur une base incomplète. Une variable non définie est une erreur, et non une chaîne vide : c'est ce qui distingue un conteneur mal configuré d'un conteneur qui démarre quand même.

`exec` n'est pas une commodité : il remplace le shell par `uvicorn`, qui devient le processus principal du conteneur et reçoit à ce titre le signal d'arrêt. Sans `exec`, `docker compose stop` envoie le signal au shell, qui attend son enfant, et l'arrêt prend le délai complet avant de tuer un serveur qui n'a rien vu venir.

- Garantit : que le serveur ne démarre pas si les tables ne se créent pas, et que le signal d'arrêt atteint bien `uvicorn`.
- Ne garantit pas : la mise à jour du schéma. `create_all` crée les tables absentes et ne touche pas aux existantes : une colonne ajoutée dans un modèle n'apparaîtra pas dans une base déjà créée.

### E. Le compose

#### 1. `compose.yaml`

```yaml
name: reservations

services:
  api:
    image: ghcr.io/diginamicacademy/cours-qualite-logicielle-cicd-api:${IMAGE_TAG:-1.0.0}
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
      start_period: 30s
    restart: on-failure:3

volumes:
  donnees:
```

`${IMAGE_TAG:-1.0.0}` est le seul levier du retour arrière, et c'est pour cela qu'il est visible en haut du fichier. Compose interpole cette valeur depuis l'environnement ou depuis un `.env` non versionné : repasser à la version précédente est une ligne, et ne demande aucune reconstruction.

Le volume nommé est ce qui fait survivre les réservations à un `docker compose down`. Sans lui, la base vivrait dans la couche inscriptible du conteneur, et disparaîtrait avec lui, ce qui rend le contrôle du sujet ("une réservation créée avant, relue après") impossible à réussir.

La sonde du compose et celle du `Dockerfile` disent la même chose deux fois, et ce n'est pas un doublon : le `HEALTHCHECK` de l'image s'applique quand on lance `docker run`, celle du compose quand le service fait partie d'un projet. La commande doit être écrite, non héritée, pour que `docker compose ps` montre l'état sans dépendre de la version de Docker.

`restart: on-failure:3` borne les redémarrages. Un service qui redémarre indéfiniment sur une erreur de configuration ne fait pas un incident visible, il fait une boucle silencieuse qui remplit les journaux.

- Garantit : qu'un `docker compose up -d --wait` attend que le service soit sain avant de rendre la main, et que les données survivent à un `down`.
- Ne garantit pas : la haute disponibilité, puisqu'il n'y a qu'une instance, ni l'isolation réseau : le port est publié sur toutes les interfaces de la machine.

#### 2. `.env.example`

```sh
# Copier en .env : ce fichier ne porte aucun secret, seulement des reglages.
# L'etiquette de l'image est le seul levier du retour arriere.
IMAGE_TAG=1.0.0
RESERVATIONS_BASE=/data/reservations.db
```

Le fichier versionné s'appelle `.env.example` et ne contient que des noms de réglages : un `.env` versionné finit toujours par porter un secret, et c'est celui-là qui se retrouve dans l'historique. Le `.gitignore` doit lister `.env`, `*.db` et `preuves/`.

- Garantit : que les réglages sont nommés et documentés sans qu'aucune valeur sensible n'entre dans l'historique.
- Ne garantit pas : qu'un `.env` réel ne soit pas ajouté plus tard par mégarde ; seul un contrôle de CI sur `git ls-files` le détecte.

### F. Ce que chaque pièce garantit, et ce qu'elle ne garantit pas

| Pièce | Garantit | Ne garantit pas |
| --- | --- | --- |
| `journal.py` | une ligne par requête, un identifiant partagé, l'en-tête `X-Request-ID` | qu'une requête rejetée avant le routage soit vue |
| `adresse.py` | le masquage du dernier octet et de la fin d'IPv6 | l'anonymat, ni la justesse derrière un proxy |
| `journal_contexte.py` | un identifiant propre à la tâche asynchrone | la propagation dans une tâche détachée |
| `journal_formateur.py` | une ligne JSON valide, aux champs bornés | une ligne courte : une trace d'exception pèse des kilo-octets |
| `journal_config.py` | une sortie unique, sans doublon, rejouable | la rotation, ni l'envoi vers une collecte |
| `sante.py` | deux routes, deux codes, le `503` sur base illisible | que la base soit la bonne, ni son schéma à jour |
| le `HEALTHCHECK` du `Dockerfile` | un état `healthy` sans dépendance ajoutée | que le service soit prêt à recevoir du trafic |
| `metrics.py` | le format texte, des séries stables, des écritures protégées | la persistance, ni un plafond de mémoire |
| `metriques.py` | un compteur et une durée par gabarit de route | une durée qui couvre l'envoi de la réponse |
| `routers/metriques.py` | le chemin et le type conventionnels | la confidentialité : la route est ouverte |
| `Dockerfile` | un processus non-`root`, sans outils de compilation | la reproductibilité au bit près |
| `entrypoint.sh` | l'ordre tables puis serveur, et le signal reçu | la migration du schéma d'une version à l'autre |
| `compose.yaml` | une commande unique qui attend l'état sain, des données persistantes | la haute disponibilité |
| `.env.example` | des réglages nommés, sans secret | qu'un `.env` réel ne soit jamais versionné par erreur |

<a id="tp-03-corrige-v-ce-que-le-tp-suivant-reprend"></a>

## V. Ce que le TP suivant reprend

Le TP-04 part du tag `tp-03`, et ce tag tombe sur le dernier commit du jalon 3. Ce que le module suivant reprend est donc exactement l'état laissé ici, et il vaut la peine de le dire fichier par fichier, parce qu'un dépôt dont on ne sait pas ce qu'il contient se reprend à l'aveugle.

### A. L'état exact repris

Le contrat du socle ne bouge pas : deux tables, six routes, les codes de refus déjà posés au TP-02. Ce que ce TP ajoute par-dessus, et que le suivant trouve en place :

| Repris | Ce que cela donne au TP-04 |
| --- | --- |
| `pyproject.toml` | les mêmes commandes de contrôle, donc une base de comparaison quand un correctif de sécurité introduit une erreur de type |
| `.pre-commit-config.yaml` | sept crochets qui refusent localement, dont `detect-private-key` |
| `tests.yml` | un verdict automatique sur le style, les types et la suite, à chaque push |
| `cd.yml` | une image adressable par commit, par version et par `latest`, publiée sur `ghcr.io` |
| `Dockerfile`, `entrypoint.sh`, `compose.yaml` | un service qui se lance d'une commande, en processus non-`root`, avec ses données sur un volume |
| `app/middlewares/journal.py` et ses trois voisins | un journal JSON dont deux lignes d'une même requête partagent un identifiant |
| `app/routers/sante.py` | une vivacité qui ne touche à rien, une disponibilité qui interroge la base |
| `app/metrics.py`, `app/middlewares/metriques.py`, `app/routers/metriques.py` | un compteur, une distribution et une jauge au format de collecte |

Les commandes qui passent sur cet état, et qui doivent passer sur le vôtre avant de taguer :

```sh
python -m ruff check .
python -m ruff format --check .
python -m mypy app
python -m pytest
python -m app.db.init
uvicorn app.main:app
docker compose up -d --wait
```

Les six premières ont été exécutées ici et rendent les sorties de la section I.B ; la septième ne l'a pas été, Docker étant absent de l'environnement de rédaction. C'est précisément le genre d'écart que la note de fin de module doit nommer.

### B. Ce que le TP-04 ajoute par-dessus

Le module suivant ne reprend pas ce dépôt pour le refaire : il le remet dans un état fautif, une famille de défauts à la fois, et vous demande de refermer chaque famille avec une preuve. Trois choses de ce TP lui servent directement.

Le journal est l'instrument de preuve de la famille "journalisation" : c'est une ligne de journal qui montre qu'une donnée personnelle a été écrite, et c'est la même ligne qui montre, après correctif, qu'elle ne l'est plus. L'identifiant de corrélation est ce qui permet de citer une requête précise sans recopier son contenu.

Les deux sondes servent au cadre du labo, qui refuse de démarrer ailleurs qu'en boucle locale : la vivacité dit si le processus tourne, la disponibilité dit si la base répond, et les deux évitent de confondre une application fautive avec une application mal démarrée.

Le pipeline sert de garde-fou : une correction de sécurité qui casse les types ou la suite ne passe pas la CI, et c'est ce qui empêche de refermer une faille en ouvrant une régression.

Le TP-04 ajoute par-dessus, et ce n'est donc pas ici : l'authentification par jeton, les deux rôles `apprenant` et `gestionnaire`, et les trois codes de refus métier dont l'énoncé du module donne la liste.

> ⚠️ Un point de couture à surveiller. Le labo du module suivant applique ses correctifs inversés sur des fichiers nommés à l'avance : son patch de journalisation vise `app/services/journal.py`, avec une liste blanche nommée `CHAMPS_AUTORISES`, là où ce TP installe `app/middlewares/journal.py` et une liste `CHAMPS`. Si vous avez suivi ce corrigé, le patch ne s'appliquera pas tel quel, et c'est normal : le socle du TP-04 est fourni avec ses propres fichiers. Ce qui voyage d'un module à l'autre est le comportement, pas le chemin : une ligne JSON par requête, un identifiant partagé, une liste fermée de champs.

### C. Ce que ce corrigé ne fournit pas

Trois pièces du livrable ne s'écrivent pas dans un corrigé, parce qu'elles dépendent de ce que vous avez réellement exécuté.

`preuves/` demande des sorties de commandes que vous avez lancées : `journal.jsonl` avec deux lignes partageant un identifiant, `sondes.txt` avec les deux `200` et le `503`, `retour-arriere.md` avec la trace d'un retour réellement exécuté. Recopier celles de ce corrigé serait un faux, et un relecteur le voit en une minute : les horodatages et les durées ne correspondent pas au dépôt qu'il a sous les yeux.

`NOTE-FIN-DE-MODULE.md` demande le paragraphe qui nomme ce qui n'a pas été exécuté. Ce paragraphe est celui qui compte le plus dans la relecture, parce qu'il est le seul qu'on ne peut pas écrire sans avoir essayé.

Le tag `tp-03` demande un geste, `git tag`, sur le dernier commit du jalon 3, et il n'a de sens que si les trois jalons ont chacun leur commit. Un tag posé sur un jalon raté ne se rattrape pas : il désigne l'état, pas l'intention.

---

[← Chapitre précédent](11-TP-03-industrialisation.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
