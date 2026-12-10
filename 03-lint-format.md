[← Chapitre précédent](02-typage.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-pre-commit.md)

# 03 - Lint et formatage avec Ruff

## Objectifs

Le chapitre précédent a montré qu'une annotation décrit une intention et qu'un vérificateur
statique la contrôle. Il laisse intact tout ce qu'aucun type n'exprime : un import oublié, un
nom qui ne suit pas la convention, une comparaison à None, du code mort laissé en commentaire.
Ces défauts-là se lisent dans le texte du programme, pas dans ses types.

À l'issue de ce chapitre, vous serez capable de :

- distinguer ce qu'un analyseur statique signale de ce qu'un formateur réécrit ;
- choisir des familles de règles utiles au socle de réservation et justifier chaque exception ;
- écrire la configuration du projet dans pyproject.toml et savoir ce qu'elle engage ;
- mesurer l'écart entre une passe automatique et une correction humaine ;
- traiter une alerte sans la taire, et reconnaître le noqa qui ne dit rien.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Deux gestes différents sous un même outil](#03-i-deux-gestes-différents-sous-un-même-outil)
- [II. Choisir les règles qu'on active](#03-ii-choisir-les-règles-quon-active)
- [III. Formater sans débat](#03-iii-formater-sans-débat)
- [IV. Une configuration réelle et ce qu'elle dit](#03-iv-une-configuration-réelle-et-ce-quelle-dit)
- [V. Traiter une alerte sans la taire](#03-v-traiter-une-alerte-sans-la-taire)
- [Exercices](#03-exercices)

<a id="03-i-deux-gestes-différents-sous-un-même-outil"></a>

## I. Deux gestes différents sous un même outil

Ruff fait deux métiers sous un seul nom, et les confondre est la première source de configuration
inutile. Un linter lit le code sans l'exécuter et rend une liste de reproches ; un formateur
réécrit le fichier et ne rend rien. Le premier demande une décision, le second la prend pour vous.

### A. Le lint signale, le formateur réécrit

`ruff check` parcourt un dossier, énumère ce qui cloche et laisse les fichiers intacts. Son
code de sortie est la seule chose qu'un pipeline regarde, et il distingue trois situations
qu'il ne faut pas confondre : une alerte est un fait sur le code, une configuration invalide
est un fait sur le contrôle lui-même. Un pipeline qui accepte les deux comme "rouge" apprend à
ses lecteurs à ignorer le rouge.

| Code | Signification |
| --- | --- |
| 0 | aucune alerte, ou toutes les alertes corrigées automatiquement |
| 1 | des alertes subsistent |
| 2 | configuration ou options invalides, ou arrêt sur une erreur interne |

`ruff format`, lui, écrit, et ne dit rien quand tout va bien. `ruff format --check` refuse
d'écrire et sort en erreur dès qu'un fichier changerait : mesuré sur le fichier de l'exercice
7, `1 file would be reformatted` ; sur le même fichier remis en forme,
`1 file already formatted`.

L'ordre des deux commandes n'est pas indifférent. Mesuré sur ce même fichier, le formateur
seul fait tomber le nombre d'alertes de trente à vingt-sept : il supprime l'espace avant une
parenthèse, les blancs en fin de ligne, et coupe en une clé par ligne le dictionnaire trop
long. Lancer le lint d'abord, c'est discuter de lignes que le formateur aurait réécrites.

### B. Un outil qui en remplace plusieurs

Ruff réimplémente en Rust plus de neuf cents règles, dont la plupart reprennent celles de
Flake8 et de ses greffons, d'isort, de pydocstyle et de pyupgrade. Chaque règle porte un code
dont la lettre initiale dit d'où elle vient : c'est une provenance, pas une gravité.

| Préfixe | Origine | Ce qu'elle attrape, prise sur le socle |
| --- | --- | --- |
| `F` | Pyflakes | un import inutilisé, un nom employé sans être défini |
| `E`, `W` | pycodestyle | une ligne trop longue, un blanc en fin de ligne, `== None` |
| `I` | isort | un bloc d'imports mal trié ou mal groupé |
| `N` | pep8-naming | une classe en minuscules, un argument en majuscules |
| `UP` | pyupgrade | `List` au lieu de `list`, un héritage de `object`, le format `%` |
| `B` | flake8-bugbear | une valeur par défaut mutable, un `raise` sans `from` |
| `ERA` | eradicate | du code laissé en commentaire |

Cette table explique pourquoi un seul outil suffit là où un projet en installait cinq, et
pourquoi un code ne dit rien de son importance : `F401` et `E501` sortent dans la même liste,
alors que l'un empêche de comprendre le fichier et l'autre se corrige seul.

Ce que Ruff ne fait pas borne le chapitre. Il ne vérifie pas les types, une annotation fausse
le laisse muet. Il ne lit pas les versions installées. Et il ne comprend pas l'intention : sur
une fonction dont le nom ment, il n'a rien à dire, alors que c'est le défaut le plus coûteux.

<a id="03-ii-choisir-les-règles-quon-active"></a>

## II. Choisir les règles qu'on active

Une configuration de lint est une liste de reproches qu'une équipe accepte de recevoir à
chaque enregistrement. Ce qui n'est pas écrit dans le projet dépend donc de la version de
l'outil installée, et change sans que personne ne l'ait décidé.

### A. Les familles utiles

Le jeu par défaut de Ruff n'est pas vide : il active déjà les familles `F`, `E`, `B`, `UP` et
`RUF`, et sa composition a grandi au fil des versions. C'est un bon point de départ pour un
dépôt qui n'a rien configuré, et un mauvais point d'arrivée pour un dépôt qui veut savoir ce
qu'il contrôle, puisque la règle ajoutée demain arrivera sans préavis.

Écrire `select` rend le jeu explicite, et les huit familles de la table précédente forment un
ensemble tenable pour ce socle : erreur franche, convention de nommage, modernisation du
langage et pièges connus, sans réclamer d'arbitrage à chaque ligne. Les docstrings relèvent
d'une famille à part, `D`, reprise de pydocstyle, qui vérifie la présence et la forme d'une
docstring et non sa véracité. Le socle les écrit courtes, en français, et n'active pas `D` :
la décision est reportée, et l'activer demandera de choisir entre deux formats opposés, `D203`
et `D211`.

### B. Les exceptions justifiées

Une exception est une phrase avec une raison, écrite à côté du code qu'elle protège. Sans la
raison, elle devient un fait accompli que personne n'ose retirer, et la configuration grossit
d'une ligne par contrariété.

L'exemple qui tient est `B008`, qui refuse un appel de fonction dans une valeur par défaut.
Mesuré sur une signature FastAPI, `def lire(session: Session = Depends(get_session))` la
déclenche, et l'exception est juste : FastAPI lit ces valeurs pour construire ses dépendances,
les évaluer à l'import serait le vrai défaut.

L'autre exemple tient, et son commentaire demande une phrase de décision plutôt qu'une mesure.
`N818` veut un suffixe `Error` sur le nom d'une exception ; mesuré, `class ErreurMetier(Exception)`
la déclenche : le nom qu'emploie ce socle ne finit pas par `Error`. L'exception protège donc
quelque chose de réel, et sa raison s'énonce comme un choix, non comme un fait : le socle garde
des noms français, et c'est ce choix qui s'écrit à côté de la ligne (section IV).

> 💡 Une exception se mesure. Avant de l'écrire, retirez-la et regardez ce qui sort : si rien
> ne sort, la ligne ne protège rien et son commentaire est une histoire.

### C. Pourquoi ne pas tout activer

`select = ["ALL"]` existe et fonctionne. Il active tout, y compris les règles instables et
celles qui se contredisent, et chaque mise à jour de Ruff en ajoute sans que le projet ait
bougé : le dépôt se met à échouer un matin pour une règle que personne n'a lue.

L'autre raison est plus concrète. Une règle qu'on ne peut pas satisfaire aujourd'hui finit en
`noqa`, et un fichier semé de `noqa` ne se relit plus. Le bruit n'est pas un confort : c'est la
monnaie avec laquelle on paie l'attention du relecteur.

La famille `S`, reprise de flake8-bandit, illustre le partage. Elle cherche des motifs de faute
de sécurité et penche vers le faux positif pour ne pas manquer le vrai : `S101` signale tout
`assert`, ce qui est fondé en production et absurde dans un test. Un contrôle de sécurité
ciblé se décide donc famille par famille, avec ses exceptions par dossier ; et il ne remplace
pas un audit, qui regarde les versions installées, pas le code.

<a id="03-iii-formater-sans-débat"></a>

## III. Formater sans débat

Un formateur supprime une discussion, pas un défaut. Il ne rend pas le code juste, il rend les
différences lisibles, et c'est déjà beaucoup : la moitié des remarques de revue portent sur des
espaces.

### A. Ce qu'il ne configure pas

Le formateur de Ruff est conçu comme un remplacement direct de Black, et sur un projet déjà
formaté par Black, plus de 99,9 pour cent des lignes sortent identiques. Sa surface de
configuration est volontairement minuscule : largeur de ligne, style de guillemets, indentation,
fins de ligne. Rien d'autre à négocier, et cette petitesse est la fonctionnalité : un formateur
qui laisse choisir devient un sujet de revue.

La docstring échappe à la réécriture : le formateur ne remanie pas sa prose, il ne touche qu'aux
exemples de code qu'elle contient, et seulement si l'option est activée.

La largeur de ligne, écrite une fois dans `[tool.ruff]`, est lue par le linter comme par le
formateur : deux valeurs dans deux fichiers donneraient un dépôt impossible à rendre propre.

### B. Deux commits, pas un

Une première passe de formatage touche presque tous les fichiers d'un dépôt. Mélangée à un
changement de comportement, elle rend le diff illisible : le relecteur ne distingue plus la mise
en forme de la correction, et il relit tout au lieu de relire ce qui a changé.

La pratique qui tient est un commit de mise en forme seule, puis un commit de correction. Le
premier se relit en survolant, parce qu'il est mécanique et réversible ; le second porte la
décision. `git blame` garde un historique utilisable, la mise en forme ne masquant la
responsabilité que d'un commit.

Ce que le formateur a le droit de toucher se vérifie avant d'écrire : `ruff format --diff`
affiche les changements sans les appliquer. Mesuré sur le fichier de l'exercice 7, il supprime
l'espace avant la parenthèse de `print (`, retire les blancs en fin de ligne et coupe le
dictionnaire de journalisation en une clé par ligne : rien qui change ce que le programme fait.

<a id="03-iv-une-configuration-réelle-et-ce-quelle-dit"></a>

## IV. Une configuration réelle et ce qu'elle dit

Une configuration se lit comme un argument : chaque ligne doit pouvoir répondre à la question de
ce qu'elle empêche. Voici celle que porte ce socle, écrite pour Python 3.12 et pour un code
rangé sous `app/`.

### A. Lecture d'un pyproject.toml de référence

```toml
[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "B", "ERA"]
ignore = [
    "B008",   # Depends() dans une valeur par defaut : FastAPI la lit
    "N805",   # cls dans les validators Pydantic
    "N818",   # ErreurMetier : nom français assumé, la règle exige un suffixe Error
    "UP046",  # Generic[T] impose par Pydantic v2
]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101", "E501"]
```

C'est `target-version` qui décide quelles règles de modernisation s'appliquent : sur `py312`,
la syntaxe de générics de Python 3.12 est disponible, et `UP046` réclame donc de l'employer. La
même configuration écrite pour `py39` ne poserait pas la question.

`select` et `ignore` se lisent ensemble, dans cet ordre : les huit familles sont actives, puis
quatre codes en sont retirés. Un `ignore` qui porte sur une famille absente de `select` ne fait
rien, et c'est le piège le plus courant d'une configuration recopiée. `per-file-ignores` ouvre
une exception par chemin ; celle des tests cite `S101`, la règle qui refuse `assert`, et tant
que la famille `S` n'est pas retenue, elle ne protège rien.

Le fichier ne contient que des tables `[tool.*]`, aucune métadonnée de projet, aucun nom de
paquet : la configuration des outils vit dans son fichier, et le projet garde le sien. Un
`pyproject.toml` qui décrit à la fois le livrable et la façon de le contrôler se relit mal.

### B. Où la poser dans le socle

Le fichier se pose à la racine du dépôt, un seul, et toutes les commandes lancées depuis ce
dossier en héritent. Ruff remonte aussi les `pyproject.toml` parents et sait en hériter, avec un
ordre de priorité : le plus proche l'emporte. Deux fichiers, deux comportements, et le second ne
se voit pas.

Une ligne mérite d'être ajoutée pour que le tri des imports ait un sens :

```toml
[tool.ruff.lint.isort]
known-first-party = ["app"]
```

Mesuré sur le fichier de l'exercice 7, sans cette ligne, `from app.models import Reservation` se
range dans le même bloc que `requests` : l'outil ne peut pas deviner que `app` est le code du
projet et le traite comme une dépendance externe. Avec la ligne, `app` ouvre son propre bloc,
après les paquets tiers. Le classement ne dit pas seulement l'ordre, il dit ce qui appartient au
projet.

<a id="03-v-traiter-une-alerte-sans-la-taire"></a>

## V. Traiter une alerte sans la taire

Une alerte a trois issues, et deux seulement sont honnêtes : corriger, ou décider. La troisième,
faire taire, est légitime quand elle est écrite, motivée et locale ; elle devient une dette dès
qu'elle est commode.

### A. Corriger, ignorer localement, ignorer globalement

Quatre formes de silence existent, et elles n'ont pas la même portée.

| Forme | Portée | Quand elle se défend |
| --- | --- | --- |
| `# noqa: F401` | la ligne, pour le code cité | faux positif connu, code juste |
| `# noqa` | la ligne, pour toutes les règles | presque jamais |
| `# ruff: ignore[B008]` | la ligne logique, posée au-dessus | signature longue qu'on ne veut pas découper |
| `# ruff: file-ignore[F401]` | le fichier entier | module de réexport, plein d'imports inutilisés |

La préférence se lit de haut en bas : corriger, puis un `noqa` avec son code et sa raison, puis
une exception de configuration, jamais un silence sans code. Une forme étroite coûte une ligne à
écrire et se relit ; une forme large coûte une relecture entière.

Le `noqa` oublié ment deux fois : il ne protège plus rien, et il cache la prochaine alerte du
même code sur la même ligne. Ruff sait le dire : `RUF100` signale un `noqa` qui ne supprime
rien, `--fix` le retire, et `--extend-select RUF100` ajoute ce contrôle à une campagne.

### B. Le noqa qui ne dit rien

Le `noqa` sans code est celui qu'on écrit dans l'urgence, et le seul dont on ne peut plus rien
dire six mois plus tard. Il couvre toutes les règles sur sa ligne, y compris celles qui
n'existaient pas quand il a été posé.

Trois questions précèdent un `noqa`, et une seule réponse affirmative suffit à l'écrire : quelle
règle je fais taire, pourquoi ce code est correct malgré elle, et qu'est-ce qui supprimerait le
besoin. Un `noqa` qui ne répond qu'à la première est une dette déguisée en décision.

Un code mérite un traitement à part : l'alerte sur un nom indéfini. Elle ne signale pas un
style, elle signale un programme qui ne peut pas s'exécuter, et aucune exception de
configuration ne devrait la couvrir. Mesuré sur le fichier de l'exercice 7, `select` employé sans
avoir été importé sort en `F821`, et c'est la seule alerte du lot que la passe automatique ne
corrigera pas.

<a id="03-exercices"></a>

## Exercices

### Exercice 6 - Justifier les exceptions d'une configuration

Une équipe reprend la configuration de référence sans la relire, y compris ses quatre exceptions
commentées.

1. pour chacune des quatre lignes, nommez la famille de règles et ce que la règle refuse ;
2. écrivez le plus petit fichier Python qui déclenche chacune des quatre, et relevez celles qui
   ne se déclenchent pas ;
3. vérifiez en particulier le commentaire de `N805` : une méthode de classe dont le premier
   paramètre s'appelle `cls` déclenche-t-elle cette règle ?
4. dites ce qu'il faut faire d'une exception qu'aucune ligne de code ne peut déclencher.

<details>
<summary>Corrigé - Exercice 6</summary>

**1. Les quatre lignes.** `B008` relève de flake8-bugbear et refuse un appel de fonction dans
une valeur par défaut. `N805` et `N818` relèvent de pep8-naming : la première exige que le
premier paramètre d'une méthode s'appelle `self`, la seconde qu'un nom d'exception porte le
suffixe `Error`. `UP046` relève de pyupgrade et réclame la syntaxe de générics de Python 3.12 à
la place d'un héritage de `Generic`.

**2. Le fichier qui les déclenche.** Mesuré avec Ruff 0.17.6, sur la configuration de la
section IV privée de ses quatre exceptions :

```python
from typing import Generic, TypeVar

from fastapi import Depends
from sqlmodel import Session

from app.db.session import get_session

T = TypeVar("T")


class ErreurMetier(Exception):
    code = "app"


class Pagination(Generic[T]):
    @classmethod
    def vide(cls) -> "Pagination[T]":
        return cls([])


def lire(session: Session = Depends(get_session)) -> None:
    return None
```

Ce fichier rend trois alertes, et non quatre :

```text
exceptions.py:11:7: N818 Exception name `ErreurMetier` should be named with an Error suffix
exceptions.py:15:18: UP046 Generic class `Pagination` uses `Generic` subclass instead of type parameters
exceptions.py:21:29: B008 Do not perform function call `Depends` in argument defaults; instead, perform the call within the function, or read the default from a module-level singleton variable
Found 3 errors.
```

Rétablies, les quatre exceptions font rendre `All checks passed!` au même fichier : trois
protègent donc quelque chose de mesurable.

**3 et 4. Le cas `N805`.** La règle ne se déclenche pas sur `@classmethod def vide(cls)`. Mesuré
sur un fichier de contrôle, `N805` couvre la méthode d'instance dont le premier paramètre n'est
pas `self` ; une méthode de classe dont le premier paramètre n'est pas `cls` relève de `N804`, que
cette configuration n'ignore pas. Le commentaire désigne donc une règle qui ne peut pas se
déclencher, et une exception que rien ne déclenche se retire : si le cas revient, la mesure le
montrera, et l'exception s'écrira alors avec le code réellement déclenché, ici `N804`.

</details>

### Exercice 7 - Assainir un fichier

Ce service du socle a été écrit vite. La configuration est celle de la section IV, complétée par
`known-first-party`.

```python
import json, os, sys
from datetime import datetime
from typing import List, Optional

import requests

from app.erreurs import ErreurMetier
from app.models import Reservation
from app.models import Salle

# TODO: brancher le vrai service de notification
# resultat = session.exec(requete).all()
# return [r for r in resultat]

MAX_EFFECTIF = 500
PREFIXE = "reservation-service"
    


class SalleIntrouvable(ErreurMetier):
    code = "salle_introuvable"


class CapaciteTropGrande(ErreurMetier):
    code = "capacite_depassee"


class reservationService(object):

    def __init__(self, Session):
        self.Session = Session

    def lister(self, salle_id, debut = None, fin = None):
        requete = select(Reservation).where(Reservation.salle_id == salle_id)
        return list(self.Session.exec(requete).all())

    def verifier_effectif(self, salle, effectif):
        if effectif == None:
            return True
        if salle.capacite > MAX_EFFECTIF == True:
            pass
        if effectif > salle.capacite:
            raise CapaciteTropGrande("capacite depassee")
        else:
            return True

    def Verifier_Annulation(self, reservation, maintenant = datetime.now()):
        if reservation.debut <= maintenant:
            raise ErreurMetier("annulation tardive")
        return False

    def decrire(self, reservations: List[dict]):
        total = 0
        format_titre = lambda r: r.get("titre", "")
        for i in range(len(reservations)):
            total = total + 1
        inutilise = format_titre({})
        return "%s reservations" % total

    def notifier(self, cibles=[], message="reservation modifiee"):
        for l in cibles:
            try:
                requests.post(l, json={"texte": message})
            except requests.RequestException as erreur:
                raise ErreurMetier("notification impossible")
        print ("notifie {} destinataires".format(len(cibles)))

    def journaliser(self, message, niveau="info"):
        ligne = {"niveau": niveau, "message": message, "quand": datetime.now().isoformat(), "prefixe": PREFIXE}
        print (json.dumps(ligne))
        niveau = "debug"  
```

Ruff 0.17.6 rend trente alertes sur ce fichier. Deux portent sur des blancs invisibles à la
lecture : une ligne blanche qui contient des espaces, et une ligne qui finit par deux espaces.

1. lancez la campagne et relevez les alertes, puis lancez `ruff format` seul et dites combien il
   en reste ;
2. lancez `ruff check --fix` puis `ruff check --fix --unsafe-fixes`, et donnez à chaque fois le
   nombre de correctifs appliqués et le nombre d'alertes restantes ;
3. expliquez pourquoi une passe de correctifs peut annoncer plus d'alertes qu'il n'y en avait au
   départ ;
4. traitez ce qui reste, en disant pour chaque alerte si vous corrigez, si vous décidez, ou si
   vous faites taire, et pourquoi.

<details>
<summary>Corrigé - Exercice 7</summary>

**1. Le départ, et le formateur seul.** Les trente alertes se répartissent sur vingt-cinq règles,
dont quatre `F401` et deux `ERA001`. `ruff format` seul en fait disparaître trois : la ligne trop
longue, coupée en un dictionnaire d'une clé par ligne, et les deux blancs invisibles. Mesuré, la
campagne suivante rend `Found 27 errors`.

**2. Les deux passes.** `ruff check --fix` annonce `Found 29 errors (12 fixed, 17 remaining)`,
puis `ruff check --fix --unsafe-fixes` va plus loin : `Found 30 errors (20 fixed, 10 remaining)`.
Aucun de ces totaux ne se déduit des autres, et c'est le premier enseignement de la campagne.

**3. Une alerte, deux correctifs.** Mesuré sur un fichier de deux lignes qui rend
`"%s reservations" % total` : une alerte au départ, `Found 2 errors (2 fixed, 0 remaining)` après
la passe. Le correctif de `UP031` écrit `"{} reservations".format(total)`, que `UP032` refuse, et
qui devient une f-string dans la même passe. Un compte de correctifs ne se lit donc pas comme un
compte de défauts.

**4. Ce qui reste, et ce qu'il faut relire.** Dix alertes subsistent, aucune ne se corrige seule.

- `F821` sur `select` : corriger, l'import manque et le module ne peut pas s'exécuter ;
- `N801` sur `reservationService` et `N803` sur `Session` : corriger en `ReservationService` et
  `session`, les appels du routeur suivant ;
- `N802` sur `Verifier_Annulation` et `B008` sur son défaut : corriger en `verifier_annulation`,
  en remplaçant `maintenant = datetime.now()` par `maintenant: datetime | None = None` ; un
  défaut évalué à l'import fige l'heure de démarrage du module ;
- `ERA001` sur les deux lignes commentées : décider, le `TODO` au-dessus restant parce qu'il dit
  une intention et non un souvenir ;
- `E741` sur `l` : corriger en `cible` ;
- `B904` sur le `raise` du `except` : corriger en `raise ... from erreur`, ce qui conserve la
  cause et sépare le refus métier de la panne réseau ;
- `E501` : le formateur s'en charge.

Trois correctifs automatiques demandent une relecture avant d'être gardés.

- `E712` a écrit `if salle.capacite > MAX_EFFECTIF is True:`, comparaison enchaînée qui ne veut
  rien dire ; le `if` d'origine ne servait à rien, sa branche se réduisant à `pass`, on le
  supprime ;
- `E731` remplace la lambda par une `def` et `F841` transforme l'affectation en appel
  `format_titre({})`, qui s'exécute toujours pour rien : ce code mort se retire ;
- `B007` renomme `i` en `_i` et laisse une boucle qui ne compte que sa propre longueur ;
  `len(reservations)` le dit sans boucle.

Vingt corrections appliquées, dix alertes qui restent, trois correctifs à relire : l'outil traite
la forme, l'humain traite le sens. Le fichier ainsi corrigé rend `All checks passed!` puis
`1 file already formatted`.

</details>

### Exercice 8 - Le message du linter

Voici cinq lignes rendues par `--output-format concise` sur un fichier du socle, dans l'ordre où
elles sortent :

```text
app/services/reservations.py:1:1: E401 [*] Multiple imports on one line
app/services/reservations.py:3:1: UP035 `typing.List` is deprecated, use `list` instead
app/services/reservations.py:44:9: E731 Do not assign a `lambda` expression, use a `def`
app/services/reservations.py:57:9: F841 Local variable `inutilise` is assigned but never used
app/services/reservations.py:69:89: E501 Line too long (111 > 88)
```

1. décomposez la première ligne en ses parties, et dites ce que désigne chacun des trois nombres
   de la position ;
2. dites ce que signifie `[*]` et ce que signifie son absence ;
3. parmi ces cinq alertes, lesquelles un formateur aurait fait disparaître avant que le linter ne
   les voie ?
4. dites laquelle de ces alertes ne se corrige pas sans savoir ce que le code voulait faire, et
   pourquoi.

<details>
<summary>Corrigé - Exercice 8</summary>

**1. La ligne et sa position.** Elle se lit en quatre morceaux : le chemin, la position
`ligne:colonne`, le code de la règle, puis le message. `1:1` désigne la première ligne, première
colonne, parce que l'alerte porte sur le bloc d'imports entier : `E401` signale deux imports sur
une même ligne, et Ruff place le pointeur au début de ce qu'il réprouve. Sur la dernière ligne,
`69:89` désigne la colonne qui dépasse la largeur autorisée.

**2. L'astérisque.** `[*]` annonce un correctif applicable par `--fix`, sans intervention
humaine. Son absence, comme sur `UP035`, `E731`, `F841` et `E501`, veut dire que Ruff a une
suggestion ou n'en a pas, mais qu'il ne l'appliquera pas seul. Une suggestion peut aussi exister
sans être sûre : la note qui l'accompagne le dit, et le correctif n'est alors appliqué qu'avec
`--unsafe-fixes`.

**3. Ce que le formateur aurait enlevé.** `E501` seule. Il coupe la ligne trop longue selon la
largeur écrite dans `[tool.ruff]`, et l'alerte n'existe plus quand le linter passe après lui.
`E401` appartient au linter : le formateur ne réordonne pas les imports et ne les sépare pas,
c'est isort qui le fait, ici sous le code `I001`.

**4. Celle qui demande une lecture.** `E731` : le correctif de Ruff remplace la lambda par une
`def` et laisse l'appel qui suivait, d'où une fonction définie pour rien et un appel qui s'exécute
pour rien. Savoir si ce code devait servir demande de lire l'intention, et l'outil ne la lit pas.
`F841` vient juste après, puisqu'une variable jamais lue peut être un oubli comme un calcul
inutile ; les trois autres se corrigent sans rien décider.

</details>

---

[← Chapitre précédent](02-typage.md) · [Sommaire](Readme.md) · [Chapitre suivant →](04-pre-commit.md)
