[← Chapitre précédent](07-build-deploiement.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-healthchecks.md)

# 08 - Journalisation par middleware

## Objectifs

Le chapitre précédent a construit une image, un `compose.yaml` et une procédure de retour arrière : le service démarre, se laisse interroger, et se remplace. Il reste à savoir ce qu'il fait, et ce qu'il faisait hier à la même heure. Sans journal, un incident se constate et ne s'explique pas.

À l'issue de ce chapitre, vous serez capable de :

- expliquer ce qu'un journal doit permettre de répondre, et ce qu'un `print` ne permet pas ;
- écrire un middleware qui mesure la durée d'une requête ;
- produire une ligne de journal structurée, un événement par ligne ;
- faire circuler un identifiant de corrélation et le renvoyer au client ;
- reconnaître une fuite de secret ou de donnée personnelle dans un journal.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions. Les sorties de ce chapitre ont été obtenues avec Python 3.13.5 et la bibliothèque standard seule, sans le framework installé : la ligne de journal de la section III vient du formateur du chapitre exécuté seul, et non d'une application en service. Le texte d'un message de journal dépend de la version qui l'écrit, et peut changer d'une version à l'autre.

## Sommaire

- [I. Ce qu'un journal doit permettre de répondre](#08-i-ce-quun-journal-doit-permettre-de-répondre)
- [II. Un middleware dans FastAPI](#08-ii-un-middleware-dans-fastapi)
- [III. Un journal structuré](#08-iii-un-journal-structuré)
- [IV. Corréler les événements](#08-iv-corréler-les-événements)
- [V. Ce qui ne doit jamais apparaître](#08-v-ce-qui-ne-doit-jamais-apparaître)
- [Exercices](#08-exercices)

<a id="08-i-ce-quun-journal-doit-permettre-de-répondre"></a>

## I. Ce qu'un journal doit permettre de répondre

Un journal ne sert pas à écrire ce qui s'est passé, il sert à répondre à une question posée plus tard, par quelqu'un qui n'était pas là. La forme, l'emplacement et le niveau de détail découlent tous de cette seule contrainte, et non du confort de celui qui écrit la ligne.

### A. Trois questions, un format

Les questions auxquelles un journal répond vraiment sont peu nombreuses, et ce ne sont pas celles qu'on se pose en écrivant le code.

1. Que s'est-il passé, sur quelle route, et avec quel résultat ?
2. Pour qui, et depuis où ?
3. Combien de temps cela a-t-il pris, et cela recommence-t-il ?

Un service écrit en réalité trois natures de lignes, qui ne se lisent pas au même moment et ne coûtent pas le même volume.

| Ligne | Écrite par | Ce qu'elle permet de répondre |
| --- | --- | --- |
| log d'accès | un middleware, une ligne par requête | quelle route, quel statut, en combien de temps |
| log applicatif | le code métier, aux points de décision | quelle règle s'est appliquée, sur quelle ressource |
| événement de sécurité | le contrôle d'accès, la limitation de débit | qui a tenté quoi, et si le refus a été prononcé |

Les trois ont la même exigence : un champ porte toujours le même nom et la même nature, quelle que soit la route qui l'a écrit. C'est ce qui distingue un journal d'une collection de phrases. Une question comme "combien de requêtes ont rendu un 500 dans la dernière heure" se répond par un filtre sur une valeur si le résultat est rangé dans un champ, et par une expression régulière fragile s'il est noyé dans du texte.

Le corollaire est une contrainte de conception : un nom de champ est un contrat. Renommer `statut` en `status` à mi-parcours casse toutes les recherches écrites avant, sans qu'aucun test ne tombe.

### B. Ce qu'un `print` ne permet pas

Un `print` fait exactement une chose : écrire une chaîne sur la sortie standard. Il ne porte ni niveau, ni horodatage, ni nom d'émetteur, et il ne s'éteint pas.

Trois conséquences, dans l'ordre de gravité.

1. Il ne se filtre pas. Sans niveau, la seule façon de taire une ligne en production est de supprimer le `print`, c'est-à-dire de modifier le code. Une ligne qui ne peut pas être désactivée sera supprimée un jour par quelqu'un qui n'osera pas la remettre.
2. Il ne dit pas qui parle. Dans un service qui compte une dizaine de modules, la chaîne seule ne dit pas si la ligne vient du middleware, du service de réservation ou du contrôle d'accès.
3. Il ne se compte pas. Une ligne libre se relit, elle ne s'agrège pas.

Le troisième point se démontre. Voici une ligne de texte libre, du genre qu'un `print` produit :

```text
2027-01-19 10:12:04 POST /reservations 201 (7ms)
```

Combien de requêtes ont échoué ? Un `grep " 500 "` semble répondre, sauf qu'il compte aussi les requêtes ayant duré 500 millisecondes, et un corps de réponse qui contient la valeur 500. La même question, sur une ligne où le statut est un champ nommé, se répond par une comparaison de valeur et non par une recherche de motif.

> ⚠️ Un journal n'est pas une trace de débogage. Une ligne écrite pour soi pendant qu'on cherche un défaut n'a pas à rester ; une ligne qui reste engage son auteur, parce qu'elle sera lue hors contexte, des mois plus tard, par quelqu'un qui ne pourra pas poser la question.

<a id="08-ii-un-middleware-dans-fastapi"></a>

## II. Un middleware dans FastAPI

Un log d'accès doit être écrit une fois, au même endroit, pour toutes les routes, y compris celles qu'on n'a pas écrites. Dans FastAPI, cet endroit unique est un middleware.

![Le cycle d'une requête dans le middleware : entrée, identifiant de corrélation, traitement, mesure de la durée, écriture de la ligne, réponse au client](assets/cycle-requete-log.svg)

### A. Le point d'insertion

Un middleware est une fonction qui reçoit la requête avant le routage, appelle l'application, puis reçoit la réponse avant qu'elle ne reparte. Il s'enregistre sur l'application, pas sur une route, et vaut donc pour les six routes de l'API (Application Programming Interface) comme pour celles qu'on ajoutera plus tard.

Ce qu'il voit et ce qu'il ne voit pas se déduit de sa position, en dehors du routage.

| Ce que le middleware voit | Ce qu'il ne voit pas |
| --- | --- |
| la méthode, le chemin, les en-têtes, l'adresse du client | la fonction de route qui va s'exécuter |
| la réponse, son statut et ses en-têtes | les dépendances résolues, l'utilisateur authentifié |
| le corps, s'il le lit, au prix de le consommer | ce qui s'est décidé à l'intérieur du service |

L'enregistrement a un effet de bord qui surprend : l'ordre compte, et le dernier middleware ajouté est le plus externe, donc celui qui s'exécute en premier. Un middleware d'authentification ajouté après celui du journal rejettera donc une requête sans qu'aucune ligne d'accès ne soit écrite, puisque le journal ne sera jamais atteint. Pour voir tout ce qui entre, y compris ce qui est refusé, le journal s'ajoute en dernier.

Reste un cas qui décide de la suite, celui de l'échec. Une erreur de validation Pydantic est convertie en réponse 422 par FastAPI : le middleware la reçoit comme une réponse ordinaire et peut la journaliser. Une exception non traitée, elle, remonte à travers le middleware sans passer par la ligne qui suit l'appel : si le code mesure après `await call_next(request)`, une requête qui plante ne produit aucune ligne. C'est exactement celle dont on a besoin.

### B. Mesurer sans fausser

Trois décisions, et aucune n'est neutre.

1. L'horloge. `time.perf_counter()` mesure un temps monotone, insensible à un ajustement d'horloge ; `time.time()` peut reculer sous l'effet d'une synchronisation réseau et faire apparaître une durée négative, qui ressemble à un défaut du middleware alors que la machine a bougé.
2. Le point de départ. Le compteur démarre à la première instruction de la fonction, avant toute lecture d'en-tête, sans quoi la durée mesurée exclut le travail qu'on voulait mesurer.
3. La conversion. `int((fin - debut) * 1000)` donne des millisecondes entières, comparables et triables, là où un flottant produit des lignes qui ne se comparent plus.

```python
# app/middlewares/journal.py
import logging
import time

from fastapi import Request, Response

journal = logging.getLogger("app.acces")


async def journaliser(request: Request, call_next) -> Response:
    """Ecrit une ligne d'acces par requete, avec sa duree."""
    debut = time.perf_counter()
    reponse = await call_next(request)
    duree_ms = int((time.perf_counter() - debut) * 1000)
    journal.info(
        "requete traitee",
        extra={
            "methode": request.method,
            "route": request.url.path,
            "statut": reponse.status_code,
            "duree_ms": duree_ms,
        },
    )
    return reponse
```

Sans enregistrement, cette fonction existe et ne s'exécute jamais : le module reste
importable, mais FastAPI ne la connaît pas, et aucune requête ne la traverse. Le lien se
fait une fois, dans `main.py`, et non dans le module du middleware, qui n'a ainsi pas
besoin de connaître l'application :

```python
# app/main.py
from starlette.middleware.base import BaseHTTPMiddleware

from app.middlewares.journal import journaliser

app.add_middleware(BaseHTTPMiddleware, dispatch=journaliser)
```

Cette version suffit à mesurer, elle ne suffit pas à tout voir : elle n'écrit aucune ligne quand le service lève une exception, pour la raison exposée à la section précédente. Une couche d'essai règle le cas en journalisant l'échec puis en relançant l'exception, et l'exercice 20 l'écrit en entier.

Une dernière limite, à connaître pour ne pas accuser le middleware : la durée mesurée va de l'entrée dans le middleware au moment où l'objet réponse est prêt, pas jusqu'à ce que le client ait tout reçu. Sur une réponse ordinaire l'écart est négligeable, sur une réponse en flux il ne l'est plus, et un client lent n'apparaît nulle part.

<a id="08-iii-un-journal-structuré"></a>

## III. Un journal structuré

Une ligne de texte libre se lit, elle ne se compte pas. Le format qui se compte range chaque information dans un champ nommé et produit une ligne par événement, en JSON (JavaScript Object Notation), que tout outil sait relire sans grammaire à réinventer.

### A. Un événement, une ligne, des champs

Le choix des champs se déduit des trois questions de la section I : chaque champ répond à l'une d'elles, ou ne sert à rien.

| Champ | Contenu | À quoi il sert |
| --- | --- | --- |
| `horodatage` | date avec son décalage horaire | ordonner deux lignes, comparer deux machines |
| `niveau` | `INFO`, `WARNING`, `ERROR` | filtrer sans supprimer |
| `logger` | `app.acces`, `app.reservations` | retrouver l'émetteur |
| `message` | nom court de l'événement | l'index de lecture |
| `methode`, `route` | `POST`, `/reservations` | quelle route a été appelée |
| `statut` | `201`, `404`, `422`, `500` | quel résultat a été rendu |
| `duree_ms` | entier | combien de temps cela a pris |
| `request_id` | identifiant de corrélation | relier les lignes d'une même requête |
| `ip` | adresse pseudonymisée | d'où venait l'appel |
| `code` | `salle_indisponible`, `capacite_depassee` | quelle règle a refusé |

Ce qui n'a rien à y faire est aussi net : l'URL complète avec sa chaîne de requête, qui peut porter une valeur qu'on ne veut pas conserver ; les en-têtes en bloc ; le corps de la requête ; et l'agent utilisateur, dont la variété est telle qu'il remplit le fichier de journal sans jamais répondre à une question.

Le `niveau` mérite un mot de plus, parce qu'il décide de ce qui existe. `INFO` pour les lignes d'accès et les refus métier, `WARNING` pour ce qui est anormal sans être fatal, `ERROR` pour ce qui a interrompu une requête. Passer une route en `DEBUG` en production ne rend pas le journal plus utile : elle le remplit, et la ligne qu'on cherchera se noiera dans celles qu'on n'a pas demandées.

Sur un volume qui reste trop haut, la réponse n'est pas de baisser le niveau mais de ne pas écrire. Une sonde de santé appelée toutes les dix secondes n'apporte rien au journal : son chemin sort du middleware avant même la mesure. Et si le volume reste ingérable, la ligne s'écrit une fois sur N et le dit, par un champ `echantillon: 10` ; sans ce champ, le lecteur compte un dixième des requêtes en croyant les compter toutes.

Une ligne, un événement. Aucun formateur ne doit produire un objet JSON replié sur plusieurs lignes ni un dictionnaire imprimé en entier : les collecteurs de journaux lisent ligne par ligne, et une entrée de dix lignes compte pour dix.

### B. Le formateur, et la sortie

La bibliothèque `logging` sépare ce qui est journalisé, l'enregistrement, de la façon dont il est rendu, le formateur du gestionnaire. Un même enregistrement peut donc partir en JSON sur la sortie standard et en texte lisible dans un fichier, sans que le code métier change d'une ligne.

La forme se décide dans une sous-classe de `logging.Formatter` :

```python
# app/journal_formateur.py
import json
import logging
from datetime import datetime

CHAMPS = ("methode", "route", "statut", "duree_ms", "request_id", "ip", "code")


class FormateurJSON(logging.Formatter):
    """Rend un evenement de journal sous forme d'une ligne JSON."""

    def format(self, record: logging.LogRecord) -> str:
        entree = {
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

Les champs supplémentaires arrivent par le paramètre `extra` de l'appel, qui les pose comme attributs de l'enregistrement ; le formateur les relit par `getattr` et ignore ceux qui sont absents, ce qui permet la même classe pour une ligne d'accès et pour une ligne métier. `ensure_ascii=False` garde les accents lisibles au lieu de les rendre en séquences d'échappement.

Un piège se paie à la première requête, pas au démarrage : un nom déjà porté par l'enregistrement est refusé à l'appel. Mesuré sur cette version de Python, `journal.info("essai", extra={"message": "valeur"})` lève `KeyError: "Attempt to overwrite 'message' in LogRecord"`, et il en va de même pour `name`, `levelname` et `asctime`. Un nom propre au domaine, `statut` ou `request_id`, passe sans difficulté.

La sortie, elle, va sur la sortie standard. Le conteneur la capture, l'outil d'exploitation la relit, et un fichier de journal écrit dans le conteneur demanderait en plus une rotation, une purge et un volume. Une date avec décalage horaire suffit à rendre la ligne lisible par un humain comme par un outil.

Voici la ligne obtenue, sur une requête de création acceptée :

```json
{
  "horodatage": "2026-12-10T09:11:15.671+01:00",
  "niveau": "INFO",
  "logger": "app.acces",
  "message": "requete traitee",
  "methode": "POST",
  "route": "/reservations",
  "statut": 201,
  "duree_ms": 7,
  "request_id": "4f2c1d9a7b3e4c60a1d8e5f2b7c93a10",
  "ip": "82.64.12.0"
}
```

Le formateur l'écrit d'un seul tenant, 263 caractères mesurés, et le repli ci-dessus n'existe que pour la lecture. Trois requêtes successives mesurent 263, 265 et 263 caractères, soit un quart de kilo-octet par requête : à mille requêtes, la même mesure donne 260 kilo-octets, ce qui explique qu'une route appelée en boucle finisse par coûter plus cher en journal qu'en traitement.

Le traitement des exceptions tient dans la même ligne : le contenu du champ `exception` garde ses retours à la ligne échappés par JSON, si bien qu'un débogage complet occupe un seul enregistrement. Mesuré sur une exception volontaire, la sortie compte une ligne et le champ est présent.

<a id="08-iv-corréler-les-événements"></a>

## IV. Corréler les événements

Une requête produit plusieurs lignes : celle du middleware, celle du service qui refuse une réservation faute de place, celle de la base qui a mis huit secondes. Sans rien qui les relie, un incident se lit comme une liste et non comme une histoire.

### A. Un identifiant par requête

L'identifiant se génère ou se reprend, et le choix se tranche sur ce qu'on veut démontrer.

Généré, il vient de `uuid.uuid4().hex`, un UUID (Universally Unique Identifier) de 32 caractères hexadécimaux, sans tiret et sans dépendance. Il garantit l'unicité mais ne relie rien hors du service : un appelant qui interroge deux services verra deux identifiants distincts pour un seul geste.

Repris de l'appelant, il arrive dans un en-tête `X-Request-ID` posé par un proxy inverse ou par un autre service, et le même identifiant traverse alors toute la chaîne. C'est la seule façon de suivre une requête d'un bout à l'autre d'un système.

Le reprendre a un prix, et c'est le point qu'on oublie : une valeur venue du client est une donnée non fiable. Écrite telle quelle dans un journal, elle peut mesurer quatre mille caractères, contenir un retour à la ligne qui fabrique une fausse entrée, ou recopier un fragment de JSON. La parade tient en deux contrôles, la longueur et le jeu de caractères, appliqués avant l'écriture : une valeur acceptée si elle correspond à `[A-Za-z0-9._-]{1,64}`, un identifiant généré sinon.

### B. Le faire circuler

Le middleware connaît l'identifiant, le service ne le connaît pas. Le transmettre en paramètre à travers chaque fonction modifierait toutes les signatures pour une préoccupation qui n'a rien à voir avec le domaine.

La bibliothèque standard offre le mécanisme adapté : une `ContextVar`, dont la valeur est propre à la tâche asynchrone en cours. Deux requêtes simultanées ne voient jamais l'identifiant l'une de l'autre, contrairement à une variable de module partagée.

```python
# app/journal_contexte.py
import contextvars
import logging

request_id: contextvars.ContextVar[str] = contextvars.ContextVar("request_id", default="-")


class InjecteIdentifiant(logging.Filter):
    """Ajoute l'identifiant de correlation a chaque enregistrement."""

    def filter(self, record: logging.LogRecord) -> bool:
        record.request_id = request_id.get()
        return True
```

Le filtre s'attache au gestionnaire, une fois, et non à chaque appel : toutes les lignes écrites pendant la requête portent alors l'identifiant, y compris celles du service de réservation, sans que ce service ait à en connaître l'existence.

La discipline tient en deux gestes. La valeur se pose au début du middleware, qui garde le jeton rendu par `set` ; elle se remet à sa valeur précédente par `reset(jeton)` dans un `finally`, après l'écriture de la ligne d'accès. Sans ce `reset`, l'identifiant survit à la requête et se retrouve sur les lignes d'une tâche de fond qui n'a rien demandé.

Le dernier geste est tourné vers l'extérieur : l'identifiant repart dans un en-tête de réponse `X-Request-ID`. Un utilisateur qui signale une lenteur peut alors citer cet identifiant, et on retrouve ses lignes exactes sans lui demander l'heure de l'incident, ni son adresse.

<a id="08-v-ce-qui-ne-doit-jamais-apparaître"></a>

## V. Ce qui ne doit jamais apparaître

Une ligne de journal est écrite une fois et lue longtemps : recopiée dans un agrégateur, sauvegardée, parfois transmise à un tiers. Ce qui y entre reste plus longtemps que ce qu'on croit, et ne s'efface pas d'un `git revert`.

### A. Le cas de la fuite

Le schéma se répète toujours de la même façon. Un gestionnaire d'erreurs de validation écrit le corps de la requête pour diagnostiquer un 422, parfois tronqué à quelques milliers de caractères, avec les erreurs complètes de Pydantic. La réponse rendue au client est propre ; le journal ne l'est pas. Sur une requête malformée vers une route d'authentification, le corps porte le mot de passe saisi, et le diagnostic le recopie.

Trois règles suffisent à fermer le cas.

1. Ne jamais écrire le corps d'une requête. Ce qu'on veut savoir d'un refus de validation, ce sont les noms des champs fautifs, pas leurs valeurs.
2. Ne jamais écrire les en-têtes en bloc. `Authorization` et `Cookie` sont des secrets par construction, et un en-tête recopié en entier les publie.
3. Masquer par liste d'autorisation, jamais par liste d'interdiction. Une liste d'interdiction nomme `password`, `token`, `secret` et laisse passer `pwd`, `mot_de_passe`, `api_key`, `access_token`. Une liste d'autorisation nomme les cinq champs qu'on a décidé d'écrire, elle est courte, close, et se relit en revue.

La correction est plus courte que la faute. Les deux lignes ci-dessous sont un extrait de journal : les valeurs sensibles y sont remplacées par leur marqueur.

```text
2027-01-19 10:14:02 INFO validation echouee POST /auth/login corps={"email": "camille.martin@example.org", "password": <saisi>}
2027-01-19 10:14:02 WARNING validation echouee route=/auth/login champs=en_email,en_password
```

La première ligne publie le mot de passe tel qu'il a été saisi ; la seconde nomme les champs en défaut, ce qui suffit à corriger l'appel. Le nom du champ fautif est une information de diagnostic, sa valeur n'en est jamais une.

> ⚠️ Un journal est souvent moins protégé que la base qu'il décrit. Pas de contrôle d'accès, pas de chiffrement, une durée de conservation décidée par défaut : une donnée qu'on n'oserait pas mettre dans une réponse n'a pas sa place dans une ligne.

### B. Les données personnelles

Une adresse IP (Internet Protocol) est une donnée personnelle au sens du RGPD (Règlement général sur la protection des données), comme un nom, une adresse électronique ou un numéro de téléphone. Le journal d'un service en manipule donc en permanence, sans que personne ne l'ait décidé.

Le socle applicatif en porte un exemple net : chaque réservation porte un `demandeur`, qui est un nom de personne. Écrire `demandeur=Camille Martin` dans une ligne met une donnée nominative dans un fichier que personne n'audite, pour répondre à une question, "qui a réservé", qui n'a rien à voir avec le diagnostic d'une panne.

La règle de travail est de n'écrire que ce qui répond à une question posée. Une ligne d'accès répond à "quelle route, quel statut, combien de temps" ; elle n'a pas besoin du nom du demandeur, ni de son adresse électronique, ni du contenu de sa réservation. Quand le service est authentifié, un identifiant technique remplace le nom et remplit le même rôle. Quand il ne l'est pas, comme ici, la bonne réponse est de ne rien écrire.

### C. Anonymiser plutôt que supprimer

Supprimer l'adresse IP entière règle le problème de confidentialité et en crée un autre : on ne distingue plus un client qui martèle une route d'un millier de clients qui la consultent, et c'est pourtant la première question qu'on se pose devant une panne de charge.

Masquer la partie terminale garde le réseau, qui est ce qui diagnostique, et perd ce qui désigne une machine. La fonction tient en quelques lignes :

```python
# app/middlewares/adresse.py
def anonymise_ip(ip: str | None) -> str:
    """Masque la partie terminale d'une adresse IP."""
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

Les sorties mesurées sont celles qu'on attend : `82.64.12.37` devient `82.64.12.0`, `192.168.1.42` devient `192.168.1.0`, une adresse IPv6 longue devient ses quatre premiers groupes suivis de `::`, et une adresse absente devient `inconnu`.

La limite vaut d'être dite, parce qu'elle est souvent passée sous silence : masquer le dernier octet d'une adresse IPv4 conserve vingt-quatre bits de réseau, et chez un petit fournisseur d'accès ce préfixe peut encore désigner quelques abonnés. Ce n'est pas une anonymisation au sens juridique, c'est un compromis entre ce qui sert au diagnostic et ce qui expose. Le remplacer par une empreinte stable, calculée sur l'adresse et un secret conservé à part, donne le même service sans réversibilité immédiate.

<a id="08-exercices"></a>

## Exercices

### Exercice 19 - Trouver la fuite

Trois lignes de journal ont été relevées sur un service de réservation. Ce sont des extraits : les valeurs sensibles y sont remplacées par leur marqueur.

```text
2027-01-19 10:14:02 INFO validation echouee POST /auth/login corps={"email": "camille.martin@example.org", "password": <saisi>}
2027-01-19 10:14:07 WARNING reservation refusee code=salle_indisponible demandeur=Camille Martin ip=82.64.12.37
2027-01-19 10:14:11 ERROR requete en echec Authorization: Bearer <jeton>
```

1. nommez, pour chaque ligne, ce qui ne devrait pas y être ;
2. dites quelle règle chacune enfreint ;
3. proposez la ligne corrigée, en gardant ce qui sert au diagnostic ;
4. ajoutez, pour la troisième ligne, un défaut qui n'a rien à voir avec la confidentialité.

<details>
<summary>Corrigé - Exercice 19</summary>

**1 et 2. Ce qui ne devrait pas y être, et la règle enfreinte.**

La première ligne contient le corps de la requête, donc le mot de passe saisi, et l'adresse électronique avec lui. Elle enfreint la règle du corps jamais journalisé : le corps d'une requête malformée vers une route d'authentification porte les identifiants saisis, et le diagnostic d'un 422 n'en a pas besoin.

La deuxième contient un nom de personne et une adresse IPv4 complète. Elle enfreint la règle des données personnelles : le `demandeur` est une donnée nominative, et l'adresse complète désigne une machine, donc souvent une personne. Aucune des deux ne sert à comprendre un refus `salle_indisponible`.

La troisième contient l'en-tête `Authorization`. Elle enfreint la règle des en-têtes jamais recopiés : un jeton porteur vaut un mot de passe, et quiconque lit le journal peut s'en servir jusqu'à son expiration.

**3. Les lignes corrigées.**

```text
2027-01-19 10:14:02 WARNING validation echouee route=/auth/login champs=en_email,en_password
2027-01-19 10:14:07 WARNING reservation refusee code=salle_indisponible route=/reservations ip=82.64.12.0
2027-01-19 10:14:11 ERROR requete en echec route=/reservations statut=500 authentifie=oui
```

Le nom du champ fautif remplace le contenu du corps ; le refus métier garde son code, qui est l'information utile, et perd le nom du demandeur ; l'adresse est masquée sur son dernier octet ; et le jeton cède la place à un simple indicateur d'authentification. Le niveau passe de `INFO` à `WARNING` dans les deux premières lignes : un refus de validation et un refus métier sont des anomalies vues par le service, pas le déroulement ordinaire d'une requête réussie.

**4. Le défaut de forme de la troisième ligne.** Elle annonce une erreur sans route, sans statut ni durée : c'est une ligne d'échec qui ne permet pas de retrouver la requête, alors que c'est précisément le moment où l'on en a besoin. La version corrigée porte `route` et `statut`, et la durée viendrait du middleware.

</details>

### Exercice 20 - La ligne JSON

Le socle n'a pas de journal d'accès. Écrivez le middleware qui produit une ligne structurée par requête, avec la méthode, le chemin, le statut et la durée, et le formateur qui la rend en JSON.

1. écrivez le formateur, et dites où se décide la forme de la ligne ;
2. écrivez le middleware, en veillant à ce qu'une exception non traitée produise quand même une ligne ;
3. donnez la ligne obtenue pour un `GET /reservations/42` qui rend 404 ;
4. dites ce que produit un appel dont les champs supplémentaires nomment `message`.

<details>
<summary>Corrigé - Exercice 20</summary>

**1. Le formateur.** C'est la classe `FormateurJSON` de la section III.B : elle hérite de `logging.Formatter`, remplit un dictionnaire, relit les champs par `getattr` et rend `json.dumps(..., ensure_ascii=False)`. La forme de la ligne se décide là, et nulle part ailleurs : le code métier appelle `journal.info` avec des champs, il ne connaît pas la forme de sortie. Le gestionnaire reçoit ce formateur une fois, au démarrage.

**2. Le middleware, cas d'échec compris.**

```python
# app/middlewares/journal.py
import logging
import time

from fastapi import Request, Response

journal = logging.getLogger("app.acces")


async def journaliser(request: Request, call_next) -> Response:
    """Ecrit une ligne d'acces par requete, y compris quand le service echoue."""
    debut = time.perf_counter()
    try:
        reponse = await call_next(request)
    except Exception:
        duree_ms = int((time.perf_counter() - debut) * 1000)
        journal.exception(
            "requete en echec",
            extra={
                "methode": request.method,
                "route": request.url.path,
                "statut": 500,
                "duree_ms": duree_ms,
            },
        )
        raise
    duree_ms = int((time.perf_counter() - debut) * 1000)
    journal.info(
        "requete traitee",
        extra={
            "methode": request.method,
            "route": request.url.path,
            "statut": reponse.status_code,
            "duree_ms": duree_ms,
        },
    )
    return reponse
```

Le `raise` est la partie qu'on oublie : journaliser puis relancer rend la ligne sans avaler l'erreur, et l'application continue de rendre un 500 au client. `journal.exception` ajoute le débogage au champ `exception`, sur la même ligne.

**3. La ligne d'un 404.** La requête rend un statut, pas une exception : c'est la branche nominale qui s'exécute, et la ligne porte les mêmes champs que celle de la section III, à trois valeurs près. En voici les trois champs qui changent, extraits de la ligne :

```text
"methode": "GET",
"route": "/reservations/42",
"statut": 404
```

Le reste est identique, et la ligne mesure 265 caractères sur notre relevé. Un 404 journalisé en `INFO` est un choix assumé : c'est un résultat rendu au client, pas une anomalie du service. Un 404 qui revient mille fois par heure se voit alors comme un chiffre, ce qui est le but.

**4. Un champ nommé `message`.** L'appel lève `KeyError: "Attempt to overwrite 'message' in LogRecord"`, et l'erreur arrive à la première requête, pas au démarrage : le service démarre vert et échoue en production. Le nom `message` est réservé, comme `name`, `levelname` et `asctime`. Renommer le champ, par exemple en `evenement`, suffit.

</details>

### Exercice 21 - L'identifiant qui relie

Le middleware de l'exercice 20 produit une ligne, mais rien ne relie les lignes d'une même requête entre elles.

1. ajoutez un identifiant de corrélation : reprenez `X-Request-ID` quand l'appelant en fournit un, générez-le sinon ;
2. rendez-le disponible dans toutes les lignes écrites pendant la requête, sans modifier les signatures du service ;
3. renvoyez-le au client ;
4. dites ce que vous vérifiez sur la valeur reçue, et ce qui arrive si vous ne vérifiez rien.

<details>
<summary>Corrigé - Exercice 21</summary>

**1 et 3. L'identifiant choisi, posé et rendu au client.**

```python
# app/middlewares/journal.py
import re
import uuid

from fastapi import Request

from app.journal_contexte import request_id

IDENTIFIANT_VALIDE = re.compile(r"[A-Za-z0-9._-]{1,64}")


def identifiant_de(request: Request) -> str:
    """Reprend l'identifiant de l'appelant s'il est acceptable, en genere un sinon."""
    fourni = request.headers.get("X-Request-ID", "")
    if IDENTIFIANT_VALIDE.fullmatch(fourni):
        return fourni
    return uuid.uuid4().hex
```

Dans le corps du middleware, le jeton se garde puis se rend :

```python
identifiant = identifiant_de(request)
jeton = request_id.set(identifiant)
try:
    reponse = await call_next(request)
    journal.info("requete traitee", extra={...})
    reponse.headers["X-Request-ID"] = identifiant
    return reponse
finally:
    request_id.reset(jeton)
```

Le `reset` est dans un `finally` : il s'exécute après que la valeur de retour est calculée, donc la ligne d'accès porte bien l'identifiant, et la tâche suivante ne l'hérite pas.

**2. La disponibilité dans toutes les lignes.** Le filtre `InjecteIdentifiant` de la section IV.B, attaché une fois au gestionnaire, pose `request_id` sur chaque enregistrement, y compris ceux du service de réservation. Aucune signature ne change : le service écrit `journal.info("reservation refusee", extra={"code": "salle_indisponible"})` et la ligne sort avec l'identifiant de la requête en cours.

**4. Ce qu'on vérifie, et ce qui arrive sinon.** On vérifie la longueur, soixante-quatre caractères au plus, et le jeu de caractères, lettres, chiffres, point, tiret et tiret bas. Sans ces deux contrôles, un appelant écrit ce qu'il veut dans le journal : quatre mille caractères qui déplacent la ligne d'accès, un retour à la ligne qui fabrique une entrée supplémentaire ressemblant à une vraie, ou un fragment de JSON qui casse la lecture de l'outil. Un identifiant fourni est une donnée d'entrée comme une autre.

</details>

---

[← Chapitre précédent](07-build-deploiement.md) · [Sommaire](Readme.md) · [Chapitre suivant →](09-healthchecks.md)
