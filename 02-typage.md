[← Chapitre précédent](01-qualite-code.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-lint-format.md)

# 02 - Typage statique avec Python

## Objectifs

Le chapitre précédent a séparé ce qu'un outil constate de ce qui reste à un humain. Une part de ce constat se confie à un programme : le vérificateur de types lit le code sans l'exécuter et signale les endroits où il ne peut pas se dérouler tel qu'il est écrit.

À l'issue de ce chapitre, vous serez capable de :

- expliquer ce qu'une annotation promet à l'exécution, et ce qu'elle ne promet pas ;
- annoter les signatures et les collections d'un module existant ;
- lire un message de vérificateur et nommer sa cause ;
- configurer le contrôle pour qu'il échoue sur le code neuf sans bloquer sur l'existant ;
- reconnaître les trois situations où l'annotation ment.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Messages de vérificateur. Les messages cités dans ce chapitre ont la forme que documente mypy ; leur texte exact, leurs codes et leurs notes changent d'une version à l'autre. Le numéro installé se lit avec `mypy --version`, et c'est lui qu'on cite quand on rapporte un échec.

## Sommaire

- [I. Une annotation n'est pas un contrôle](#02-i-une-annotation-nest-pas-un-contrôle)
- [II. Annoter ce qui compte](#02-ii-annoter-ce-qui-compte)
- [III. Lire un message de vérificateur](#02-iii-lire-un-message-de-vérificateur)
- [IV. Adopter le typage sans arrêter le projet](#02-iv-adopter-le-typage-sans-arrêter-le-projet)
- [V. Ce que le typage ne prouve pas](#02-v-ce-que-le-typage-ne-prouve-pas)
- [Exercices](#02-exercices)

<a id="02-i-une-annotation-nest-pas-un-contrôle"></a>

## I. Une annotation n'est pas un contrôle

Une annotation de type ne change rien à ce que le programme fait : le même code, avec ou sans elle, s'exécute de la même façon et rend les mêmes valeurs. Ce qu'elle change, c'est ce qu'un autre programme peut déduire du code avant de l'exécuter. Confondre les deux conduit à deux déceptions symétriques : croire qu'annoter protège, et croire qu'un contrôle vert prouve que le code est juste.

### A. Ce que l'interpréteur en fait

Pour l'interpréteur, une annotation est une information rangée dans un dictionnaire, `__annotations__`, et rien de plus. Elle est évaluée au moment de la définition, sauf si le module commence par `from __future__ import annotations`, qui la conserve sous forme de texte. Aucune valeur n'est convertie, aucune n'est refusée.

```python
salle_id: str = 12          # aucune erreur : 12 reste un entier


def nom_affiche(nom: str) -> str:
    return nom


nom_affiche(None)           # rend None, sans lever quoi que ce soit
```

Les deux lignes mentent, et l'interpréteur s'en accommode. Python est un langage à typage dynamique : le type appartient à la valeur au moment de l'exécution, non à la variable. Une annotation est donc un engagement pris par celui qui écrit, que personne ne vérifie à l'exécution.

L'engagement n'est pas vide pour autant. Il est lisible par un programme, il apparaît dans l'aide d'un éditeur, et il sert de contrat à une bibliothèque comme Pydantic, qui construit ses validations à partir de ces annotations. Une annotation fausse n'est pas sans effet ; elle produit seulement son effet ailleurs, et plus tard.

### B. Ce qu'un vérificateur en fait

Le vérificateur est un programme séparé, lancé par une commande, qui lit le code source sans l'exécuter et compare chaque usage au type déclaré. Il ne prouve pas que le programme est correct : il prouve que le programme ne se contredit pas, et il le prouve sur le périmètre qu'on lui a donné.

```bash
python -m mypy app
```

Trois conséquences pratiques découlent de cette façon de travailler.

- Le périmètre se choisit : la commande désigne des fichiers ou un dossier, et ce qui reste dehors n'est pas examiné.
- Une fonction sans annotation n'est pas vérifiée par défaut : le vérificateur la traite comme du code dynamique et la laisse passer, ce qui explique qu'un dépôt ancien ne rende presque aucune erreur au premier lancement. `--disallow-untyped-defs` transforme cette tolérance en refus, et c'est le réglage sur lequel repose tout ce qui suit.
- Les types des bibliothèques tierces ne se devinent pas : ils viennent des annotations que la bibliothèque publie, ou de fichiers de déclaration séparés. Sans eux, l'import est déclaré manquant et le contrôle continue sans rien vérifier de ce qui en vient.

| Question posée au code | Réponse du vérificateur | Réponse à l'exécution |
| --- | --- | --- |
| Cette fonction peut-elle rendre autre chose que ce qu'elle annonce ? | oui, sur le chemin qu'il lit | seulement si ce chemin est pris |
| Cette valeur peut-elle être absente ici ? | oui, et il le dit | seulement quand elle l'est |
| Cette valeur est-elle dans les bornes attendues ? | non, jamais | oui, si le code le vérifie |

La dernière ligne de ce tableau est celle qui compte le plus : aucune annotation ne dit qu'une capacité est positive, qu'une fin suit un début, ou qu'une salle est libre. Ces règles sont des valeurs, et les valeurs se vérifient à l'exécution.

<a id="02-ii-annoter-ce-qui-compte"></a>

## II. Annoter ce qui compte

Typer un dépôt entier d'un coup n'est ni utile ni tenable : les endroits où l'annotation rapporte sont peu nombreux, et ce sont ceux où une valeur change de camp. Une valeur entre dans une fonction, en sort, ou circule entre deux couches : c'est là qu'un désaccord coûte cher. Le reste, variables locales et boucles, s'infère tout seul.

### A. Les signatures de fonctions et de méthodes

Une signature complète dit deux choses : ce que la fonction accepte, et ce qu'elle rend. La seconde est la plus souvent oubliée, et c'est celle qui attrape les défauts, parce qu'un appelant se fie à ce qu'on lui rend.

```python
# app/services/reservations.py
from collections.abc import Sequence
from datetime import datetime

from sqlmodel import Session

from app.models.reservation import Reservation, ReservationCreate
from app.models.salle import Salle


def chevauche(
    debut_a: datetime, fin_a: datetime, debut_b: datetime, fin_b: datetime
) -> bool:
    return debut_a < fin_b and debut_b < fin_a


def capacite_restante(salle: Salle, reservations: Sequence[Reservation]) -> int:
    return salle.capacite - sum(reservation.effectif for reservation in reservations)


def trouver(reservation_id: int, session: Session) -> Reservation | None:
    return session.get(Reservation, reservation_id)


def creer(charge: ReservationCreate, session: Session) -> Reservation:
    reservation = Reservation(**charge.model_dump())
    session.add(reservation)
    session.commit()
    session.refresh(reservation)
    return reservation


def annuler(reservation: Reservation, session: Session) -> None:
    session.delete(reservation)
    session.commit()
```

Une règle gouverne ces cinq fonctions : on ne devine pas un type de retour, on le lit dans le corps. `trouver` rend `Reservation | None` parce que `session.get` rend `None` quand la ligne n'existe pas, et c'est cette absence qui obligera chaque appelant à choisir quoi faire. `annuler` rend `None` parce que son corps ne rend rien : l'écrire `-> None` le dit, et l'oublier laisse croire à un retour.

Les paramètres suivent la même logique. `Sequence[Reservation]` plutôt que `list[Reservation]` accepte une liste comme un tuple, et n'autorise pas la fonction à modifier ce qu'elle reçoit : le paramètre dit ce que la fonction a le droit de faire, pas ce que l'appelant possède. La valeur de retour, elle, reste concrète, `list[str]` et non `Sequence[str]`, pour que l'appelant sache ce qu'il manipule.

Une annotation `Any` n'est pas neutre : elle suspend le contrôle à cet endroit et à tout ce qui en dépend. Sur une frontière avec une bibliothèque mal typée, elle est parfois la seule issue ; dans une signature qu'on écrit soi-même, elle est un refus de décider.

Les generics répondent à une autre question : celle d'une fonction qui rend le type qu'elle reçoit, comme un utilitaire de liste qui en extrait le premier élément. La forme existe, `TypeVar` pour déclarer le paramètre de type, et elle se justifie dès qu'un même corps sert à plusieurs types sans perdre l'information. Sur ce socle, aucune fonction n'est dans ce cas : les cinq signatures ci-dessus portent chacune un type précis, et écrire un `TypeVar` pour une seule fonction coûte plus qu'il ne rapporte.

### B. Collections et absences

Une collection se type par ce qu'elle contient, et une absence se déclare. Ces deux écritures produisent à elles seules la majorité des messages qu'on rencontre sur un dépôt existant.

| Écriture | Ce qu'elle dit | Ce qu'on oublie |
| --- | --- | --- |
| `list[str]` | une liste de chaînes | qu'elle peut être vide |
| `dict[str, int]` | des clés et des valeurs typées | que la clé peut manquer |
| `tuple[int, str]` | deux positions, dans cet ordre | qu'un tuple de longueur variable se type `tuple[int, ...]` |
| `set[str]` | un ensemble de chaînes | qu'il perd l'ordre et les doublons |
| `Sequence[str]` | de quoi itérer et indexer | qu'on ne peut plus ajouter |

`dict.get` et les lectures de base de données rendent une valeur ou `None`, ce qui se déclare `X | None`. Le vérificateur exige alors que l'absence soit traitée avant tout usage, et c'est exactement le service qu'on lui demande : rendre impossible l'oubli.

```python
def demandeur_de(reservation_id: int, session: Session) -> str:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise LookupError(f"reservation {reservation_id} inconnue")
    return reservation.demandeur
```

Sans le bloc `if`, la dernière ligne produit un message `union-attr` (section III). Le corriger en ajoutant `assert reservation is not None` fait taire le vérificateur et laisse la panne à l'exécution : un `assert` dit au vérificateur ce qu'on croit, il ne décide pas ce que le service doit répondre. Une réservation inconnue est un cas d'usage, pas une hypothèse.

Depuis Python 3.10, `str | None` remplace `Optional[str]`, et depuis Python 3.9 `list[str]` remplace `List[str]`. Les deux anciennes écritures restent valides ; le socle est en Python 3.12, la forme courte est donc celle qu'on écrit.

### C. `TypedDict` et `Literal` quand `str` ne suffit pas

`str` accepte tout, y compris une faute de frappe. Quand l'ensemble des valeurs possibles est connu à l'écriture, deux types le disent au vérificateur : `Literal` pour une valeur choisie dans une liste fermée, `TypedDict` pour un dictionnaire dont les clés sont un contrat.

L'enveloppe d'erreur du socle, `{code, message}`, en donne l'exemple exact : quatre codes métier existent, `salle_deja_connue`, `salle_indisponible`, `capacite_depassee` et `annulation_tardive`, et aucun autre.

```python
from typing import Literal, TypedDict

CodeErreur = Literal["salle_deja_connue", "salle_indisponible", "capacite_depassee", "annulation_tardive"]


class CorpsErreur(TypedDict):
    code: CodeErreur
    message: str


def enveloppe(code: CodeErreur, message: str) -> CorpsErreur:
    return {"code": code, "message": message}
```

Appelée avec `"salle_indisponnible"`, cette fonction est refusée avant l'exécution : le message nomme l'argument fautif, puis la liste des quatre valeurs admises. La faute de frappe ne coûte rien, elle est signalée sans test à écrire. `TypedDict` apporte le même service sur les clés, et refuse un dictionnaire qui en porterait une de trop ou une de moins. Ces deux types évitent le commentaire qui répète la règle en français, et qu'aucun outil ne relit.

Deux limites, à connaître avant d'en mettre partout. Un `Literal` se modifie dans le code : une liste de codes qui vient d'une configuration ou d'une base reste `str` et se valide à l'exécution. Et `TypedDict` ne vérifie rien à l'exécution : un dictionnaire construit dynamiquement lui ressemble sans lui obéir.

<a id="02-iii-lire-un-message-de-vérificateur"></a>

## III. Lire un message de vérificateur

Un message de vérificateur est une phrase courte qui nomme un endroit et une contradiction. La tentation est de le lire jusqu'au mot correctif et d'appliquer la correction proposée ; c'est ainsi qu'on empile des `cast` et des `assert`. Le lire dans l'autre sens, du code d'erreur vers le code source, donne la cause au lieu du symptôme.

### A. Anatomie d'un message

La forme est toujours la même : un chemin, un numéro de ligne, un niveau, un texte, puis entre crochets le code de l'erreur. Une ligne `note:` peut suivre pour préciser un détail ou proposer une direction.

```text
app/services/reservations.py:57: error: Item "None" of "Reservation | None" has no attribute "demandeur"  [union-attr]
app/services/reservations.py:63: error: Missing return statement  [return]
app/services/reservations.py:74: error: Need type annotation for "conflits" (hint: "conflits: list[<type>] = ...")  [var-annotated]
```

| Ce qu'on lit | Ce qu'il dit | Ce qu'il ne dit pas |
| --- | --- | --- |
| `app/services/reservations.py:57` | où la contradiction apparaît | où se trouve la cause, souvent plus haut |
| `error` | l'exécution serait incorrecte | que le programme est faux partout ailleurs |
| le texte | la contradiction, en clair | la correction à choisir |
| `[union-attr]` | la famille d'erreur, donc la cause probable | le fichier à modifier |

Le code entre crochets est la partie la plus utile et la moins lue. Il sert à trois choses : chercher la documentation de cette famille, taire un message précis par `# type: ignore[union-attr]` plutôt que par un `# type: ignore` nu qui masque aussi les erreurs suivantes, et désactiver une famille entière dans la configuration quand elle ne s'applique pas au projet.

Trois messages suffisent à couvrir la plus grande partie d'un dépôt existant, et chacun correspond à une cause différente.

### B. Les trois causes qui reviennent

La première cause est une absence oubliée : la valeur peut être `None` et le code l'utilise comme si elle existait. La famille est `union-attr`, et la correction utile traite le cas manquant au lieu de le nier, comme à la section II. Un `cast` ou un `assert` ferme le message et laisse la panne.

La deuxième cause est un retour implicite : une branche se termine sans rien rendre, alors que la fonction annonce autre chose. Le message est `Missing return statement`, de la famille `return`. Il apparaît presque toujours après l'ajout d'une annotation de retour, parce que le vérificateur ne pouvait pas le voir tant que la fonction n'était pas annotée : le défaut était là, personne ne le regardait.

La troisième cause est un type trop large : une collection vide dont le contenu n'est pas connu, un `dict[str, Any]` qui traverse trois couches, une valeur lue d'un fichier. Le message est alors `Need type annotation` pour le premier cas, et pour les deux autres, souvent, aucun message du tout. C'est la cause la plus coûteuse, parce qu'elle est silencieuse : le contrôle passe, le code est faux à l'exécution.

Une règle simple pour finir de lire : si le message nomme une ligne et que la correction consiste à ajouter un mot-clé, la cause est ailleurs. Le vérificateur dit où la contradiction se voit, jamais où elle naît.

<a id="02-iv-adopter-le-typage-sans-arrêter-le-projet"></a>

## IV. Adopter le typage sans arrêter le projet

Un dépôt qui produit soudain trois cents erreurs de typage ne se corrige pas : il se contourne, et le contrôle est désactivé dans la semaine. L'adoption tient donc à deux décisions, prises une fois et appliquées dans l'ordre : un périmètre qui progresse, et une configuration dont le défaut protège le code neuf.

### A. Un périmètre qui progresse

L'ordre de conversion suit la valeur du code, non son volume. On commence par les services : ce sont des fonctions pures ou presque, sans dépendance au cadre applicatif, dont les règles métier sont exactement ce qu'un vérificateur sait confronter. Viennent ensuite les modèles, puis les routes, puis les tests, qui appellent tout le reste et se typeront d'eux-mêmes quand le reste sera fait.

Le progrès se mesure, sans se raconter. Deux nombres suffisent : le compte d'erreurs du périmètre, et le compte de fonctions non annotées qu'il reste. Les deux descendent, et un module converti ne revient pas en arrière : il rejoint la liste de ce que la configuration vérifie, et une régression y fait échouer le contrôle au lieu de s'ajouter à une dette invisible.

Un module se convertit sans excès de zèle : on annote les signatures et les structures qui circulent, pas les variables locales. Une fonction de trente lignes typée sur ses deux bords reste lisible, et le vérificateur en vérifie tout de même les appels.

### B. Une configuration qui échoue au bon endroit

Le choix de l'outil se documente une fois. mypy est retenu ici : il est plus lent que pyright, mais la configuration de référence du parcours est déjà écrite pour lui, avec `strict = false` et `disallow_untyped_defs = true`, et le contrôle avant commit l'appelle déjà. Changer d'outil demanderait de réécrire deux fichiers et de changer d'écosystème de greffons pour un gain de vitesse qui ne se voit pas sur un dépôt de cette taille.

La configuration vit dans `pyproject.toml`, et n'y porte que des tables `[tool.*]` : les dépendances restent dans `requirements-dev.txt`, et le fichier sert uniquement à régler les outils.

```toml
[tool.mypy]
python_version = "3.12"
files = ["app"]
strict = false
disallow_untyped_defs = true
ignore_missing_imports = true
plugins = ["pydantic.mypy"]

[[tool.mypy.overrides]]
# exception temporaire : paquet non converti, cible de conversion au fil de l'eau
module = "app.repositories.*"
disallow_untyped_defs = false
```

Chaque ligne porte une décision. `python_version` fixe la version de référence, 3.12, et non celle du poste : un contrôle qui suit la machine donne deux résultats différents pour un même commit. `files` délimite le périmètre ; `strict = false` évite d'activer d'un coup les contrôles les plus bruyants, notamment celui qui refuse un `Any` renvoyé. `disallow_untyped_defs = true` est le levier : une fonction sans annotation devient une erreur, donc le code neuf ne peut plus être écrit sans types. `ignore_missing_imports` évite de bloquer sur une bibliothèque qui ne publie pas ses types, et il se paie d'un angle mort assumé. `plugins` déclare le greffon Pydantic, sans lequel le vérificateur ne connaît pas les méthodes que les modèles génèrent.

La section `[[tool.mypy.overrides]]` est ce qui rend l'ensemble vivable : elle nomme un paquet non converti et lui rend la tolérance, sans toucher au défaut. Deux règles la tiennent honnête.

> 💡 Une exception porte sa sortie. Chaque `overrides` nomme un paquet précis, jamais une expression large, et porte un commentaire qui dit pourquoi il existe et ce qui le fera disparaître. Une exception sans sortie est une dette que personne ne rembourse.

Le défaut protège le code qu'on écrit demain, l'exception désigne celui qu'on n'a pas encore converti. L'inverse, un défaut permissif et des exceptions strictes, protège le passé et laisse passer tout le neuf : c'est l'erreur la plus fréquente, et la moins visible.

<a id="02-v-ce-que-le-typage-ne-prouve-pas"></a>

## V. Ce que le typage ne prouve pas

Un dépôt entièrement typé et vert reste un dépôt qui peut tomber. Ce n'est pas un défaut du vérificateur, c'est la définition de son travail : il compare le code à ses propres annotations, et il ne sait rien de ce qui entre dans le programme. Trois familles d'erreurs survivent donc à un contrôle vert, et les nommer vaut mieux que les découvrir en production.

### A. Ce qui vient du réseau

Une requête arrive sous forme d'octets ; le corps est analysé en dictionnaire ; le modèle Pydantic est construit à partir de ce dictionnaire. Entre l'octet et le modèle, rien n'a de type : l'annotation décrit ce que le programme attend, jamais ce qu'il reçoit. Un client peut envoyer une chaîne là où un entier est attendu, et c'est Pydantic qui refuse, pas le vérificateur.

D'où le seul usage défendable de `cast` : dire au vérificateur ce qu'on a déjà vérifié ailleurs, et l'écrire.

```python
from typing import cast

from app.models.reservation import ReservationCreate

CACHE: dict[str, object] = {}       # alimenté uniquement par une validation réussie


def relire(cle: str) -> ReservationCreate:
    charge = CACHE[cle]
    return cast(ReservationCreate, charge)
```

Ici la validation a eu lieu à l'entrée du cache, et le vérificateur ne peut pas la voir : le `cast` rétablit l'information, et le commentaire dit où elle a été établie.

> ⚠️ `cast` ne convertit rien. Il déclare un type sans jamais le vérifier, et déplace la responsabilité de la vérification sur celui qui l'écrit. Un `cast` sur une donnée venue de l'extérieur est une affirmation gratuite : `ReservationCreate.model_validate(donnees)` valide, lui, et rend un objet conforme en le prouvant.

La règle tient en une ligne : `cast` là où la vérification a eu lieu et n'est pas visible du vérificateur, jamais là où elle n'a pas eu lieu.

### B. Les erreurs qui restent à l'exécution

Le type d'une valeur peut être juste et sa valeur fausse. Une réservation dont l'effectif dépasse la capacité de la salle a un effectif entier et une salle valide : le vérificateur n'a rien à redire, et le service doit refuser avec `capacite_depassee`. Une salle déjà prise sur la même plage est du même ordre : les types sont bons, la règle est violée, et le code métier tranche avec `salle_indisponible`.

Trois situations produisent l'essentiel des pannes qui passent un contrôle vert.

- Une règle de valeur que le type ne peut pas exprimer : une capacité strictement positive, une fin postérieure au début, une annulation dans les délais.
- Un état partagé qui change entre la lecture et l'écriture : deux réservations créées sur la même salle parce que la vérification a eu lieu avant l'insertion, et non pendant.
- Une dépendance dont le type est juste et le comportement ne l'est pas : une base indisponible, un disque plein, une bibliothèque qui rend une valeur valide dans un cas que la documentation ne couvrait pas.

La conclusion n'est pas que le typage sert à peu. Il supprime une catégorie entière de fautes, celles qui se voient dans le code seul, et il les supprime avant tout test. Les autres catégories demandent des tests et une validation aux frontières : c'est là que le travail continue.

### C. La frontière FastAPI, Pydantic et SQLModel

Sur une application de ce type, la plus grande partie des types est déjà écrite ailleurs : dans les modèles Pydantic, qui valident, et dans les modèles SQLModel, qui décrivent la table et en génèrent la signature. Annoter par-dessus ne vérifie rien de plus et crée un second endroit à corriger.

Ce qu'on n'annote pas, et pourquoi.

- Le corps brut de la requête : il n'existe pas encore au moment du contrôle, et le type qui l'attend est le modèle.
- Les champs d'un modèle : ils portent déjà leur annotation, qui sert à la validation. Les redéclarer dans une fonction qui les reçoit duplique la règle, et les deux copies divergent à la première évolution.
- Les objets que le cadre applicatif injecte : `Session`, `Request`, `BackgroundTasks`. Leur type est celui de la bibliothèque et ne change pas d'un projet à l'autre.

Ce qu'on annote, à l'inverse, parce que c'est là que le contrat se perd.

- La signature des fonctions de service : ce qu'elles prennent, ce qu'elles rendent, et l'absence quand elle est possible.
- Le type de retour des routes : FastAPI le lit pour documenter la réponse et pour la filtrer. `-> Reservation` et `-> list[Salle]` disent ce que le client reçoit ; une route qui rend une enveloppe d'erreur le déclare comme tel.
- Les structures qui traversent plusieurs couches : le modèle de création, le code d'erreur, la liste de réservations d'une salle.

Un dernier point, qui relève du réglage : le greffon `pydantic.mypy` déclaré à la section IV est ce qui rend la frontière lisible. Sans lui, le vérificateur ne connaît pas la signature que Pydantic génère, et les appels aux modèles lui paraissent flous. Avec lui, `Reservation(**charge.model_dump())` est vérifié comme n'importe quel appel.

<a id="02-exercices"></a>

## Exercices

### Exercice 3 - Annoter cinq signatures

Le module ci-dessous est celui du socle, sans aucune annotation. Il fonctionne : les tests déjà écrits sur le socle passent.

```python
# app/services/reservations.py, extrait
def chevauche(debut_a, fin_a, debut_b, fin_b):
    return debut_a < fin_b and debut_b < fin_a


def capacite_restante(salle, reservations):
    total = 0
    for reservation in reservations:
        total += reservation.effectif
    return salle.capacite - total


def trouver(reservation_id, session):
    return session.get(Reservation, reservation_id)


def annuler(reservation, session):
    session.delete(reservation)
    session.commit()


def effectif_total(reservations):
    return sum(reservation.effectif for reservation in reservations)
```

1. annotez les cinq fonctions : paramètres et valeur de retour ;
2. dites pour laquelle des cinq il a fallu lire le corps de la fonction pour connaître le type de retour, et pourquoi les quatre autres se déduisaient du nom et des appels ;
3. indiquez ce qui change à l'exécution après l'ajout des annotations.

<details>
<summary>Corrigé - Exercice 3</summary>

**1. Les cinq signatures.**

```python
from collections.abc import Sequence
from datetime import datetime

from sqlmodel import Session

from app.models.reservation import Reservation
from app.models.salle import Salle


def chevauche(
    debut_a: datetime, fin_a: datetime, debut_b: datetime, fin_b: datetime
) -> bool:
    return debut_a < fin_b and debut_b < fin_a


def capacite_restante(salle: Salle, reservations: Sequence[Reservation]) -> int:
    total = 0
    for reservation in reservations:
        total += reservation.effectif
    return salle.capacite - total


def trouver(reservation_id: int, session: Session) -> Reservation | None:
    return session.get(Reservation, reservation_id)


def annuler(reservation: Reservation, session: Session) -> None:
    session.delete(reservation)
    session.commit()


def effectif_total(reservations: Sequence[Reservation]) -> int:
    return sum(reservation.effectif for reservation in reservations)
```

**2. Celle dont le retour demandait le corps.** `trouver` : son nom dit qu'elle cherche, pas ce qu'elle rend quand elle ne trouve rien, et `session.get` rend `None` dans ce cas. L'annotation juste est donc `Reservation | None`, et non `Reservation`. Les quatre autres se lisaient dans le corps : une comparaison pour `chevauche`, une soustraction d'entiers pour `capacite_restante`, aucune valeur rendue pour `annuler`, une somme d'entiers pour `effectif_total`. Le type de retour se lit dans la dernière expression, jamais dans le nom.

**3. Ce qui change à l'exécution : rien.** Mêmes appels, mêmes valeurs, mêmes erreurs. Ce qui change est ailleurs : un appelant qui écrirait `annuler(...).id` est désormais signalé avant l'exécution, et un `for reservation in reservations` ne peut plus recevoir une liste d'identifiants sans un message.

Un choix reste ouvert, et le vérificateur ne le tranche pas : `Sequence` plutôt que `list` en paramètre interdit à la fonction de modifier la liste reçue, `list[Reservation]` le lui permet. Le choix se prend une fois, et se tient dans tout le module.

</details>

### Exercice 4 - Trois erreurs, trois causes

Trois fonctions du socle viennent d'être annotées, et le contrôle rend ces trois messages.

```text
app/services/reservations.py:57: error: Item "None" of "Reservation | None" has no attribute "demandeur"  [union-attr]
app/services/reservations.py:63: error: Missing return statement  [return]
app/services/reservations.py:74: error: Need type annotation for "conflits" (hint: "conflits: list[<type>] = ...")  [var-annotated]
```

Le code correspondant, dans l'ordre.

```python
# app/services/reservations.py, ligne 57
def demandeur_de(reservation_id: int, session: Session) -> str:
    reservation = session.get(Reservation, reservation_id)
    return reservation.demandeur


# app/services/reservations.py, ligne 63
def reservations_de_la_salle(salle_id: int, session: Session) -> list[Reservation]:
    salle = session.get(Salle, salle_id)
    if salle is not None:
        return [r for r in salle.reservations if r is not None]


# app/services/reservations.py, ligne 74
def reserver(charge: ReservationCreate, session: Session) -> Reservation:
    conflits = []
    for autre in reservations_de_la_salle(charge.salle_id, session):
        if chevauche(autre.debut, autre.fin, charge.debut, charge.fin):
            conflits.append(autre)
    if conflits:
        raise ValueError("salle_indisponible")
    return creer(charge, session)
```

1. nommez la cause de chacun des trois messages, en une phrase ;
2. corrigez chaque fonction sans désactiver le contrôle ni ajouter de `cast` ;
3. dites lequel des trois correctifs change le comportement du programme, et en quoi.

<details>
<summary>Corrigé - Exercice 4</summary>

**1. Les trois causes.**

- `union-attr` : une absence oubliée. `session.get` rend `Reservation | None`, et la ligne suivante utilise la valeur sans avoir traité le cas où elle n'existe pas.
- `return` : un retour implicite. La branche du `if` rend une liste, et la fonction se termine sans rien rendre quand la salle n'existe pas, donc elle rend `None` là où elle annonce `list[Reservation]`.
- `var-annotated` : un type trop large. `conflits = []` ne dit pas ce que la liste contient, et la boucle qui la remplit arrive trop tard pour que le vérificateur le déduise.

**2. Les corrections.**

```python
# app/services/reservations.py
def demandeur_de(reservation_id: int, session: Session) -> str:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise LookupError(f"reservation {reservation_id} inconnue")
    return reservation.demandeur


# app/services/reservations.py
def reservations_de_la_salle(salle_id: int, session: Session) -> list[Reservation]:
    salle = session.get(Salle, salle_id)
    if salle is None:
        return []
    return [r for r in salle.reservations if r is not None]


# app/services/reservations.py
def reserver(charge: ReservationCreate, session: Session) -> Reservation:
    conflits: list[Reservation] = []
    for autre in reservations_de_la_salle(charge.salle_id, session):
        if chevauche(autre.debut, autre.fin, charge.debut, charge.fin):
            conflits.append(autre)
    if conflits:
        raise ValueError("salle_indisponible")
    return creer(charge, session)
```

**3. Le correctif qui change le comportement.** Les deux premiers. `demandeur_de` levait une `AttributeError` sur une réservation inconnue et lève désormais une `LookupError`, qui nomme la cause et arrête la fonction avant l'usage fautif. Ni l'une ni l'autre n'est une exception HTTP : ce qui transforme un refus en réponse, c'est le gestionnaire posé sur `ErreurMetier`, donc la traduction reste à écrire dans la route. `reservations_de_la_salle` rendait `None` pour une salle absente, ce qui rompait la promesse de sa signature et produisait une erreur plus loin ; elle rend une liste vide, et le 404 se décide dans la route, pas dans le calcul.

Le troisième ne change rien : l'annotation d'une variable locale disparaît à l'exécution. C'est le seul des trois dont la correction est purement destinée au vérificateur.

Reste une question de contrat, que le vérificateur ne tranche pas : une liste vide ou un 404 pour une salle inconnue se défendent tous les deux. L'important est que la route et la fonction disent la même chose, sinon le message du vérificateur reviendra par la porte d'à côté.

</details>

### Exercice 5 - Échouer sur le neuf

Le dépôt du socle compte quatre paquets : `app/services`, `app/models`, `app/routers` et `app/repositories`. Seul `app/services` est converti. Les trois autres portent encore des fonctions sans annotation, et l'équipe veut pouvoir écrire du code typé sans attendre leur conversion.

1. écrivez la configuration qui fait échouer le contrôle sur toute fonction non annotée, sauf dans les paquets non convertis ;
2. donnez la commande qui prouve la configuration, et les deux résultats attendus, l'un sur un fichier neuf dans `app/services`, l'autre sur un fichier de `app/repositories` ;
3. dites ce qu'une exception doit porter pour pouvoir être retirée un jour, et pourquoi le défaut doit être strict plutôt que permissif.

<details>
<summary>Corrigé - Exercice 5</summary>

**1. La configuration.**

```toml
[tool.mypy]
python_version = "3.12"
files = ["app"]
disallow_untyped_defs = true
ignore_missing_imports = true
plugins = ["pydantic.mypy"]

[[tool.mypy.overrides]]
# exception temporaire : paquets non convertis, retirer au fur et à mesure
module = ["app.models.*", "app.routes.*", "app.repositories.*"]
disallow_untyped_defs = false
```

**2. La preuve.** `python -m mypy app` rend, pour un fichier neuf de `app/services` qui contient `def total(reservations):`, un message de la famille `no-untyped-def` nommant la fonction et le fichier. Le même code posé dans `app/repositories` ne rend rien : l'exception s'applique. Les deux essais se font sur le même contenu, sinon la comparaison ne prouve rien.

**3. Ce que l'exception doit porter, et le sens du défaut.** L'exception nomme des paquets précis et porte un commentaire qui dit pourquoi elle existe et ce qui la fera disparaître ; une exception large, du type `module = "*"`, revient à désactiver le contrôle en gardant l'apparence de l'avoir activé.

Le défaut est strict parce qu'il protège ce qu'on écrit demain, et c'est le seul réglage qui rend le progrès obligatoire : chaque paquet converti sort de la liste des exceptions, et la liste ne peut que rétrécir. Un défaut permissif avec des exceptions strictes fait l'inverse : il ne protège que les fichiers qu'on a pensé à inscrire, et laisse passer tout le code neuf.

Un réglage reste à doser : `strict = false` est utile au début, parce que `strict = true` active aussi `warn_return_any` et `disallow_any_generics`, qui produisent sur un socle existant des messages qu'on ne sait pas encore traiter. On l'active quand le reste est propre, et pas avant.

</details>

---

[← Chapitre précédent](01-qualite-code.md) · [Sommaire](Readme.md) · [Chapitre suivant →](03-lint-format.md)
