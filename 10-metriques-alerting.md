[← Chapitre précédent](09-healthchecks.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-TP-03-industrialisation.md)

# 10 - Métriques et alerting : perspectives

## Objectifs

Le chapitre précédent a posé une question binaire : le service répond, ou il ne répond pas. Une sonde ne dit ni à quelle fréquence le service refuse, ni combien de temps il met à répondre quand il accepte. Les mesures qui portent ces deux réponses forment le modèle RED (Rate, Errors, Duration, soit débit, erreurs et durée), et ce chapitre traite ce qu'elles apportent, comment on les expose, et à quelle condition l'une d'elles mérite de réveiller quelqu'un.

À l'issue de ce chapitre, vous serez capable de :

- expliquer ce qu'une métrique apporte qu'un journal n'apporte pas ;
- décrire les trois axes du modèle RED sur une API (Application Programming Interface) ;
- distinguer compteur, jauge, histogramme et résumé, et choisir celui qui convient à une mesure ;
- exposer des mesures dans le format lu par Prometheus, avec des étiquettes de cardinalité bornée ;
- écrire une règle d'alerte qui nomme un symptôme, un seuil, une durée et un destinataire ;
- nommer ce qu'il faudrait installer pour aller plus loin, sans l'installer.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Logs, métriques et traces : rôles différents](#10-i-logs-métriques-et-traces-rôles-différents)
- [II. Méthode RED : taux, erreurs, durée](#10-ii-méthode-red-taux-erreurs-durée)
- [III. Compteur, jauge et histogramme](#10-iii-compteur-jauge-et-histogramme)
- [IV. Endpoint Prometheus et étiquettes à cardinalité maîtrisée](#10-iv-endpoint-prometheus-et-étiquettes-à-cardinalité-maîtrisée)
- [V. Règle d'alerte : symptôme, seuil, durée, destinataire](#10-v-règle-dalerte-symptôme-seuil-durée-destinataire)
- [VI. Tableau de bord minimal et limites](#10-vi-tableau-de-bord-minimal-et-limites)
- [Exercices](#10-exercices)

<a id="10-i-logs-métriques-et-traces-rôles-différents"></a>

## I. Logs, métriques et traces : rôles différents

Un service en fonctionnement laisse trois sortes de traces : des lignes de journal, des nombres, et des parcours horodatés. Ce sont trois réponses à trois questions qui n'ont pas la même forme, et le choix de l'une ne remplace jamais les autres.

### A. Trois signaux, trois questions

Un incident se raconte toujours de la même façon : quelque chose s'est dégradé quelque part, et il faut savoir quoi, depuis quand, et pourquoi. Chaque signal en couvre une partie.

| Signal | Question à laquelle il répond | Forme | Coût |
| --- | --- | --- | --- |
| journal (log) | que s'est-il passé sur cette requête précise ? | lignes horodatées, texte ou JSON (JavaScript Object Notation) | proportionnel au trafic |
| métrique (metric) | combien, à quelle fréquence, dans quelle proportion ? | nombres agrégés dans le temps | fixe par série, quel que soit le trafic |
| trace | par où la requête est-elle passée, et où le temps s'est-il perdu ? | arbre de segments horodatés | proportionnel au trafic, échantillonné |

La question décide du signal. Une réservation qui a échoué pour un usager précis se cherche dans le journal, avec l'identifiant de corrélation. Une lenteur qui touche une route entière sans qu'aucune requête ne soit en erreur se voit dans une distribution de durées, pas dans un journal. Un appel qui traverse trois services se lit dans une trace, et dans rien d'autre.

Les trois se relient par un fil, et ce fil est l'identifiant de corrélation. Une ligne de journal le porte, une trace le porte aussi : c'est lui qui permet de passer d'une alerte à la requête qui l'a provoquée. Une métrique, elle, ne le porte pas et ne le peut pas : elle compte des milliers de requêtes à la fois, elle ne raconte aucune d'entre elles. C'est la raison pour laquelle un tableau de bord ne remplace pas un journal, et réciproquement.

La trace se paie au volume, et se règle donc par échantillonnage : on n'enregistre qu'une requête sur cent, ou seulement celles qui dépassent un seuil de durée. L'échantillon garde les cas intéressants et perd la vue d'ensemble, ce qui convient à un diagnostic et ne convient pas à un comptage. C'est une raison de plus pour laquelle une trace ne remplace pas une métrique.

> ℹ️ Sur une application à un seul service, la trace apprend peu. Elle prend tout son sens le jour où l'API interroge un service de facturation ou une file de messages, ce qui n'est pas le cas de l'API de réservation.

### B. Agréger et suivre une tendance

Le journal du chapitre précédent porte déjà la durée et le statut de chaque requête, en JSON, une ligne par appel. Ces lignes répondent à la question "que s'est-il passé", elles ne répondent pas à la question "combien".

Poser la question à un journal coûte un parcours complet. "Combien de requêtes ont dépassé une seconde hier entre 14 heures et 15 heures" demande de lire chaque ligne de cette heure, d'en extraire un champ, de comparer, de compter. Sur une heure de trafic réel, c'est un script ; sur un mois, c'est une base de données ; sur un trimestre, c'est un projet.

La même question posée à un histogramme coûte une soustraction. Les durées sont rangées à l'écriture dans des seaux, et le nombre de requêtes au-dessus d'une seconde est déjà compté, une fois pour toutes, au moment de la réponse.

Le second avantage est la conservation. Un journal se garde des jours, une métrique agrégée se garde des mois : elle pèse quelques octets par point, et un point toutes les quinze secondes suffit à décrire une tendance. La courbe d'il y a six mois existe encore quand la ligne de journal correspondante a été supprimée depuis longtemps.

### C. Le coût d'un journal qu'on garde

Une ligne de journal pèse quelques centaines d'octets. À 200 requêtes par minute, cela fait 288 000 lignes par jour, soit 8,6 millions sur un mois, et environ 3,5 milliards d'octets à 400 octets par ligne. Ce volume se garde, à condition de le vouloir : disque, sauvegarde, moteur de recherche, temps de réponse.

La conséquence pratique n'est pas d'écrire moins, c'est d'écrire autre chose. Le journal garde ce qui est rare et explicatif : erreurs, refus, événements d'un parcours. La métrique garde ce qui est fréquent et sans intérêt pris une ligne à la fois : un statut, une durée, un comptage.

> ⚠️ Un journal qui porte tout le trafic finit par être échantillonné ou purgé pour tenir dans le disque, souvent le jour où l'on en a besoin. Le choix se fait à la conception, pas sous la contrainte du disque plein.

<a id="10-ii-méthode-red-taux-erreurs-durée"></a>

## II. Méthode RED : taux, erreurs, durée

Trois mesures suffisent à décrire ce qu'un service rend à ses usagers. Elles ont été popularisées sous le nom de modèle RED par Tom Wilkie, à l'époque où les architectures se découpaient en nombreux services et où il fallait un tableau de bord par service sans y passer la journée.

![Les quatre angles du modèle RED : débit, erreurs, durée, et la saturation qui reste son angle mort](assets/modele-red.svg)

### A. Ce que chaque axe répond

| Axe | Mesure | Question posée | Ce qu'il ne dit pas |
| --- | --- | --- | --- |
| débit | requêtes par seconde | le service est-il sollicité, et à quel rythme ? | si les réponses sont bonnes |
| erreurs | proportion de réponses en erreur | quelle part des requêtes échoue ? | si le service est lent |
| durée | distribution des temps de réponse | combien de temps attend l'usager ? | pourquoi il attend |

Les trois se lisent ensemble, et chacun cache les deux autres. Un débit stable avec un taux d'erreur à 30 % décrit un service qui répond vite à des requêtes qu'il refuse. Un taux d'erreur nul avec une durée médiane de quatre secondes décrit un service qui répond à tout, trop tard. Une durée correcte et un débit qui s'effondre décrit un service que plus personne n'appelle, ce qui est parfois normal et parfois le symptôme le plus grave.

Le modèle vient des quatre signaux dorés de l'ingénierie de fiabilité de Google : latence, trafic, erreurs, saturation. RED en garde trois et laisse tomber la saturation, c'est-à-dire la mesure des ressources : processeur, mémoire, attentes sur un verrou, espace disque. C'est un choix assumé, et son angle mort est réel : un service peut être lent pour une raison de ressource que RED ne montrera jamais directement.

> 💡 La saturation se mesure sur la ressource, pas sur le service. Une jauge de requêtes en cours ou de taille du fichier de base complète RED sans le doubler.

### B. La durée, premier choix

Quand une seule mesure doit être posée aujourd'hui, c'est la durée.

Le taux d'erreur est le plus facile à croire et le plus rassurant : une réponse à 200 indique que le serveur a fait son travail. Il ne dit rien de l'attente. Une requête servie en trois secondes reste une réponse à 200, et pour l'usager qui clique deux fois, c'est une panne. La durée est le seul axe où un tableau de bord entièrement vert peut cacher une dégradation que tout le monde ressent.

Le débit, lui, ne devient intéressant qu'une fois la durée connue : un débit qui double avec une durée stable est une bonne nouvelle, un débit qui double avec une durée qui double est une saturation en cours.

Un piège attend l'axe des erreurs sur cette API. Les refus métier du contrat, à savoir `salle_deja_connue`, `salle_indisponible`, `capacite_depassee` et `annulation_tardive`, sont des réponses attendues et non des pannes : une salle déjà prise est un fonctionnement normal, pas un défaut du service. Les compter comme des erreurs gonfle le taux, et fait sonner une alerte pour une application qui va bien. Le taux d'erreur compte les réponses que le service n'a pas su produire : statut 5xx, et exceptions non rattrapées.

La bonne nouvelle est que la matière première existe déjà. Le middleware du chapitre précédent mesure la durée de chaque requête pour l'écrire dans le journal ; la même mesure, rangée dans un histogramme au lieu d'une ligne, donne l'axe des durées sans instrumenter deux fois.

<a id="10-iii-compteur-jauge-et-histogramme"></a>

## III. Compteur, jauge et histogramme

Une mesure se range dans un type, et le type décide de la façon dont on la lit. Choisir le mauvais type ne casse rien tout de suite : la métrique s'affiche, puis donne des chiffres faux au premier redémarrage ou à la première moyenne.

### A. Compteur, jauge, histogramme, résumé

| Type | Sens de variation | Ce qu'il mesure | Comment on le lit |
| --- | --- | --- | --- |
| compteur | croît seulement, repart de zéro au redémarrage | un total cumulé | par sa vitesse : `rate()` ou `increase()` |
| jauge | monte et descend librement | une valeur instantanée | telle quelle |
| histogramme | croît, rangé par seaux de valeur | une distribution | par ses seaux, puis `histogram_quantile()` |
| résumé | croît, quantiles calculés dans le processus | une distribution, quantiles figés | par ses quantiles, non agrégeables |

Un compteur ne décroît jamais, sauf remise à zéro du processus, et c'est cette remise à zéro que `rate()` sait reconnaître. Compter les requêtes servies, les erreurs rendues ou les réservations créées relève du compteur, et son nom porte le suffixe `_total`.

Il y a deux façons de lire un compteur, et elles ne disent pas la même chose. `increase(nom[5m])` rend le nombre d'événements sur cinq minutes ; `rate(nom[5m])` rend ce nombre divisé par la durée, soit une valeur par seconde. La fenêtre compte : trop courte, la courbe saute au moindre changement de trafic ; trop longue, elle lisse l'incident et l'alerte arrive après coup. Une fenêtre de cinq minutes, avec une confirmation de dix, est le réglage courant. La remise à zéro du compteur, elle, ne fausse pas le calcul : `rate()` la détecte et reprend, là où une soustraction naïve rendrait un nombre négatif.

Une jauge porte une valeur du moment : requêtes en cours de traitement, taille du fichier SQLite, nombre de salles enregistrées. Elle se lit directement, sans transformation, et c'est aussi ce qui la rend fragile : une jauge relevée toutes les quinze secondes ne dit rien des pointes entre deux relevés.

Un histogramme répond à une question que le compteur ne sait pas formuler : non pas combien de requêtes, mais combien de requêtes au-delà d'une durée. Il coûte plus cher, il se configure, et il est le seul des quatre types à porter une distribution agrégeable.

Le résumé calcule ses quantiles dans le processus, ce qui interdit de les additionner entre deux instances : la moyenne de deux 95e centiles n'est pas le 95e centile de l'ensemble. Sur une API déployée en plusieurs conteneurs, c'est un défaut rédhibitoire. L'histogramme le remplace.

### B. Seaux et quantiles

Un histogramme range chaque observation dans des seaux dont les bornes sont fixées à l'instrumentation, pas au moment de la requête. Trois séries en sortent pour une même mesure : les comptes cumulés par borne, la somme des valeurs observées, et le nombre total d'observations.

```
# HELP http_request_duration_seconds Duree des requetes HTTP servies.
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{route="/reservations/{id}",le="0.1"} 1794
http_request_duration_seconds_bucket{route="/reservations/{id}",le="0.5"} 1858
http_request_duration_seconds_bucket{route="/reservations/{id}",le="1.0"} 1866
http_request_duration_seconds_bucket{route="/reservations/{id}",le="+Inf"} 1868
http_request_duration_seconds_sum{route="/reservations/{id}"} 92.4
http_request_duration_seconds_count{route="/reservations/{id}"} 1868
```

Les comptes sont cumulatifs : le seau `le="0.5"` contient aussi les requêtes du seau `le="0.1"`, et le seau `+Inf` vaut exactement la valeur de `_count`. Une lecture naïve de ces nombres, comme si chaque seau comptait sa tranche, donne une distribution fausse et parfaitement crédible.

Deux propriétés gouvernent le choix des bornes. Elles doivent encadrer les valeurs qui vous intéressent : un histogramme dont tous les seaux sont à zéro ou tous au maximum ne dit rien. Et leur nombre compte : chaque seau est une série de plus, une dizaine suffit, avec des bornes serrées là où se joue la décision, souvent autour de la seconde.

Sur l'API de réservation, une échelle défendable se lit ainsi : 0,05, 0,1, 0,25, 0,5, 1, 2,5 et 5 secondes, plus la borne `+Inf` obligatoire. Les bornes serrées autour de 0,1 et 0,5 décrivent le fonctionnement courant ; celles à 1 et 2,5 attrapent la dégradation qui compte ; au-delà de 5 secondes, un seul seau suffit, parce qu'un histogramme n'a pas besoin de distinguer huit secondes de quarante pour déclencher une alerte.

Le quantile se calcule ensuite à la lecture, par `histogram_quantile(0.95, …)`. Le résultat est une estimation, interpolée à l'intérieur du seau qui contient le quantile : c'est pourquoi des bornes bien placées valent mieux qu'un grand nombre de bornes mal placées. Un 95e centile annoncé à 480 millisecondes sur un seau qui va de 0,1 à 0,5 seconde est une interpolation, pas une mesure.

### C. Ce qu'un quantile ne dit pas

Un 95e centile à 900 millisecondes signifie que 5 % des requêtes ont attendu plus de 900 millisecondes, sans dire combien de temps. Les pires cas peuvent être à quatre secondes comme à quarante. Pour voir la queue d'une distribution, on lit les seaux, ou on ajoute un quantile plus haut.

Une moyenne, elle, cache exactement ce qu'on cherche : sur mille requêtes dont dix durent trente secondes, la moyenne reste sous la seconde, et l'usager qui attend trente secondes n'apparaît nulle part. C'est la raison pour laquelle les tableaux de bord sérieux affichent une médiane, un 95e et un 99e centile, et presque jamais une moyenne seule.

Un quantile calculé sur trop peu de requêtes est du bruit. Sur une route appelée trois fois en cinq minutes, le 99e centile est la plus lente des trois, et une alerte posée dessus se déclenche au hasard. Le remède n'est pas statistique : une alerte de durée se pose sur une route à trafic réel, ou sur une fenêtre assez longue pour contenir assez de requêtes.

<a id="10-iv-endpoint-prometheus-et-étiquettes-à-cardinalité-maîtrisée"></a>

## IV. Endpoint Prometheus et étiquettes à cardinalité maîtrisée

Prometheus est le logiciel libre le plus répandu pour collecter et interroger des métriques. Il impose deux choses à l'application : une route qui rend ses mesures dans un format texte, et des étiquettes qui découpent ces mesures en séries.

### A. Le format d'exposition

Une application n'envoie pas ses métriques, c'est Prometheus qui vient les chercher, à intervalle régulier, sur une route conventionnellement nommée `/metrics`. Ce sens de circulation, appelé collecte par tirage, a une conséquence pratique : une application arrêtée ne produit rien, et la courbe s'arrête au lieu de tomber à zéro.

Le format est du texte, une ligne par échantillon, avec un en-tête `# HELP` pour la description et un `# TYPE` pour le type. L'extrait de la section III en est un exemple complet, valeurs d'illustration comprises. Le serveur l'annonce en `Content-Type: text/plain; version=0.0.4` et le client lit le corps ligne par ligne.

```
# HELP http_requests_total Nombre de requetes HTTP servies.
# TYPE http_requests_total counter
http_requests_total{route="/salles",methode="GET",statut="200"} 412
http_requests_total{route="/reservations",methode="POST",statut="201"} 198
http_requests_total{route="/reservations/{id}",methode="DELETE",statut="200"} 34
```

Trois règles tiennent ce format. Une même combinaison de nom et d'étiquettes ne s'écrit qu'une fois par réponse, et deux lignes identiques rendent la collecte indéfinie. Le nom d'une série décrit ce qu'elle mesure, avec son unité quand elle en a une : `_seconds`, `_total`, `_bytes`. Et la valeur est un flottant, seul ; une étiquette qui porte du texte libre n'est pas une mesure, c'est un journal déguisé.

Écrire cette route ne demande aucune bibliothèque : le format est du texte, et deux fonctions suffisent, l'une pour compter, l'autre pour rendre.

```python
# app/metrics.py : compter et rendre, sans dependance externe.
from threading import Lock

_COMPTEURS: dict[tuple[str, tuple[tuple[str, str], ...]], int] = {}
_VERROU = Lock()


def incrementer(nom: str, etiquettes: dict[str, str]) -> None:
    """Ajoute un au compteur designe par son nom et ses etiquettes triees."""
    cle = (nom, tuple(sorted(etiquettes.items())))
    with _VERROU:
        _COMPTEURS[cle] = _COMPTEURS.get(cle, 0) + 1


def rendre() -> str:
    """Rend le corps texte attendu par une collecte Prometheus."""
    lignes: list[str] = []
    for (nom, etiquettes), valeur in sorted(_COMPTEURS.items()):
        paires = ",".join(f'{c}="{v}"' for c, v in etiquettes)
        lignes.append(f"{nom}{{{paires}}} {valeur}")
    return "\n".join(lignes) + "\n"
```

Le verrou n'est pas décoratif : deux requêtes simultanées qui incrémentent le même compteur sans lui peuvent perdre une incrémentation, et le total devient faux sans qu'aucune erreur n'apparaisse. C'est exactement le genre de défaut qu'une métrique ne signale pas, puisqu'elle est elle-même l'instrument de mesure.

La route, ensuite, est une route comme les autres, à ceci près qu'elle ne rend pas du JSON mais du texte.

```python
# app/routers/metriques.py
from fastapi import APIRouter, Response

from app.metrics import rendre

router = APIRouter()


@router.get("/metrics", include_in_schema=False)
def metriques() -> Response:
    """Rend les mesures au format texte attendu par la collecte."""
    return Response(content=rendre(), media_type="text/plain; version=0.0.4")
```

En production, une bibliothèque cliente fait ce travail, gère la concurrence et le comptage des requêtes en cours ; elle ne change rien au format, qui reste celui de l'extrait texte ci-dessus.

> ⚠️ La route `/metrics` décrit la structure de l'API : routes, volumes, taux d'erreur. Exposée sur l'internet, elle rend public ce que personne n'a besoin de savoir. Elle reste en réseau interne, ou derrière une authentification, ce qui n'est pas le cas des six routes de réservation.

### B. Étiquettes et cardinalité

Une étiquette ne décore pas une métrique : elle la multiplie. Chaque valeur distincte crée une série séparée, avec son stockage, son index et son coût de calcul. La cardinalité est ce produit, et c'est la première cause de plateforme de métriques qui s'écroule.

Le calcul se fait de tête sur l'API de réservation. Six routes, un statut par réponse, trois familles de statut réellement observables : le compteur tient en dix-huit séries. Ajoutez l'identifiant de la réservation, avec deux mille réservations dans l'année, et le même compteur en demande trente-six mille. Ajoutez le chemin brut au lieu du gabarit, et le nombre cesse d'avoir une borne : chaque `/reservations/1234` est une nouvelle route.

| Étiquette | Cardinalité | Verdict |
| --- | --- | --- |
| `route` en gabarit (`/reservations/{id}`) | six valeurs | admise |
| `methode` | trois valeurs | admise |
| `statut` | une dizaine de codes | admise |
| chemin brut de la requête | une valeur par ressource appelée | interdite |
| identifiant de réservation, de salle, d'usager | une valeur par objet | interdite |
| adresse client, adresse courriel | illimitée, et donnée personnelle | interdite |

Deux conséquences. Le gabarit de route se construit à la déclaration de la route, pas en réécrivant l'URL après coup avec une expression régulière fragile. Et une valeur qui vient de l'usager n'entre jamais dans une étiquette, pour la raison de cardinalité du chapitre précédent sur la journalisation, doublée d'une raison de volume.

Une étiquette utile est celle qui découpe une mesure en catégories sur lesquelles on agit. `route` en est une : on sait quelle route ralentit. `statut` en est une : on distingue une erreur de service d'un refus. Le nom de la machine, lui, n'a d'intérêt que le jour où deux instances se comportent différemment, ce qui est rare et se diagnostique aussi bien sans étiquette dédiée.

### C. Ce que l'API de réservation exposerait

Trois métriques suffisent à couvrir RED sur ce contrat, et une quatrième apporte un signal métier que les trois autres ne voient pas.

```python
# app/metrics.py : les noms et les etiquettes, sans l'instrumentation.
REQUETES = "http_requests_total"                 # compteur, {route, methode, statut}
DUREES = "http_request_duration_seconds"         # histogramme, {route}
EN_COURS = "http_requests_inprogress"            # jauge, {route}
RESERVATIONS_ACTIVES = "reservations_actives"    # jauge, sans etiquette
```

`http_requests_total` porte le débit et le taux d'erreur, lus sur deux sélecteurs différents du même compteur. `http_request_duration_seconds` porte la durée, par route et non par statut, parce qu'une distribution coupée en dix-huit morceaux ne contient plus assez d'observations pour dire quoi que ce soit. `http_requests_inprogress` porte la saturation du service, celle qui manque à RED.

`reservations_actives` compte, à chaque collecte, les réservations en cours : une requête sur la base, un nombre, aucune étiquette. C'est le signal qui distingue une API vivante d'une API qui répond à des requêtes sans plus rien avoir à servir, cas rare mais réel après une migration ratée.

Le point d'appel se pose dans le middleware qui mesure déjà la durée pour le journal.

```python
# app/middlewares/metriques.py
from time import perf_counter

from starlette.requests import Request

from app.metrics import DUREES, REQUETES, incrementer, observer


async def mesurer_requete(request: Request, call_next):
    """Compte la requete et range sa duree dans l'histogramme, par route."""
    debut = perf_counter()
    reponse = await call_next(request)
    route = request.scope.get("route")
    gabarit = route.path if route is not None else "sans-route"
    incrementer(
        REQUETES,
        {
            "route": gabarit,
            "methode": request.method,
            "statut": str(reponse.status_code),
        },
    )
    observer(DUREES, {"route": gabarit}, perf_counter() - debut)
    return reponse
```

`request.scope.get("route")` rend la route qui a été reconnue, et son attribut `path` porte le gabarit. Une requête sans route reconnue, un 404, n'en a aucune : elle retombe alors sur une étiquette fixe, et non sur le chemin demandé, qui viendrait d'un inconnu. C'est cette ligne qui empêche la cardinalité d'exploser, et c'est pourquoi elle ne peut pas être remplacée par `request.url.path`. `observer` est la fonction jumelle de `incrementer` : elle range la durée dans les seaux de l'histogramme au lieu d'ajouter un au compteur.

<a id="10-v-règle-dalerte-symptôme-seuil-durée-destinataire"></a>

## V. Règle d'alerte : symptôme, seuil, durée, destinataire

Une métrique ne réveille personne. Entre la mesure et la personne qui doit agir, il y a une règle, et une règle se juge sur ce qu'elle fait faire, pas sur ce qu'elle mesure.

### A. Un seuil qui veut dire quelque chose

Un seuil choisi pour sa valeur ronde, du type 80 %, produit deux comportements également inutiles : il ne se déclenche jamais, ou il se déclenche tous les jours jusqu'à ce que plus personne ne le lise. Un seuil défendable répond à trois questions, et la troisième est celle qu'on oublie.

La première est le seuil de quoi. "Trop d'erreurs" n'est pas une condition : le seuil porte sur une proportion, sur une route donnée, ou sur l'ensemble. Un taux de 2 % d'erreurs sur toutes les routes n'a pas la même gravité selon que la route fautive sert une réservation ou une liste de salles.

La seconde est mesurée sur quelle fenêtre. Un taux calculé sur une minute bondit au premier refus, un taux calculé sur une heure absorbe un incident entier. La fenêtre glissante, celle qui regarde toujours les cinq dernières minutes, est le compromis courant.

La troisième est pendant combien de temps. Un seuil franchi pendant dix secondes est un accident de trafic ; franchi pendant dix minutes, c'est une tendance. C'est ce que porte la durée de confirmation d'une règle : la condition doit tenir, sinon rien ne part.

Un seuil se choisit enfin pour ce qu'il déclenche. Une alerte de durée à deux secondes sur une route de lecture veut dire "au-delà, l'usager recommence son geste". Une alerte de durée à cinquante millisecondes ne veut rien dire : elle sonnerait en permanence, et personne ne saurait quoi en faire. Le chiffre n'a de sens que par la décision qu'il provoque.

### B. Alerter sur le symptôme

Une alerte doit annoncer ce que l'usager subit, pas ce que l'administrateur soupçonne. Un seuil sur l'usage du processeur se déclenche quand une compilation passe par là, et reste muet quand l'API ralentit pour une raison de verrou sur le fichier SQLite. La cause supposée est un mauvais sujet d'alerte, parce qu'une panne arrive souvent par un chemin qu'on n'avait pas prévu.

| Ce sur quoi on alerte | Ce qui se passe | Ce que fait la personne réveillée |
| --- | --- | --- |
| plus de 2 % de réponses en erreur depuis dix minutes | des usagers sont refusés | elle cherche la cause |
| 95e centile au-dessus de deux secondes depuis dix minutes | des usagers attendent | elle cherche la cause |
| processeur au-dessus de 80 % | peut-être rien | elle regarde un tableau de bord, puis se recouche |

La troisième ligne est le cas typique de l'alerte de cause. Elle consomme la même attention qu'une vraie alerte, elle arrive souvent sans dégradation, et son coût réel est ailleurs : à force de se déclencher pour rien, elle apprend à ignorer les deux autres. Une cause se surveille sur un tableau de bord ; une alerte se réserve à ce qui demande une action dans l'heure.

La conséquence n'est pas d'ignorer les causes, c'est de les ranger. Un verrou SQLite qui dure, un disque à 95 %, une erreur d'import au démarrage : tous ces signaux méritent une courbe, et l'un d'eux mérite parfois une alerte de saturation. Mais elle se pose alors sur la conséquence visible, la file d'attente ou la durée, pas sur la cause qu'on suppose.

### C. Un message, un destinataire

Une règle d'alerte sans destinataire n'existe pas. Prometheus évalue les règles et laisse les alertes en attente ; c'est Alertmanager qui les groupe, les atténue et les envoie à un canal : courriel, messagerie d'équipe, astreinte téléphonique. Configurer la première sans le second revient à écrire une lettre sans adresse.

```yaml
route:
  receiver: equipe-api
  group_by: [alertname]
  group_wait: 30s
  repeat_interval: 4h
receivers:
  - name: equipe-api
    webhook_configs:
      - url: "https://exemple.invalid/hooks/alertes"
```

`group_by` rassemble les alertes qui partagent un nom, `group_wait` laisse trente secondes aux voisines pour arriver dans le même message, et `repeat_interval` décide de la relance tant que la condition tient. Sans relance, une alerte ignorée le premier jour reste ignorée le troisième. Et le destinataire est un canal d'équipe, jamais la boîte personnelle d'une personne absente : une alerte qui part vers un bureau vide n'a pas de destinataire.

Le message, lui, se juge sur ce qu'il permet de faire sans réfléchir. Quatre éléments au minimum : ce qui est cassé et où, depuis quand, la première chose à vérifier, et le lien vers la procédure. Un message qui annonce "durée élevée" sans nommer la route oblige la personne réveillée à commencer par une enquête.

```yaml
groups:
  - name: api-reservation
    rules:
      - alert: DureesLentesSurLaLecture
        expr: |
          histogram_quantile(
            0.95,
            sum by (le) (rate(http_request_duration_seconds_bucket{route="/reservations/{id}"}[5m]))
          ) > 2
        for: 10m
        labels:
          severite: haute
        annotations:
          resume: "95e centile au-dessus de 2 s sur GET /reservations/{id} depuis 10 minutes"
          premiere_verification: "Verifier les verrous sur le fichier SQLite et la taille de la table reservation"
          procedure: "https://exemple.invalid/runbook/reservations-lentes"
```

Cette règle n'est pas installée : elle est écrite pour être lue. Trois points s'y vérifient. L'expression porte sur un symptôme, la durée vue par l'usager. `for: 10m` interdit de sonner sur une pointe. Et les annotations contiennent de quoi agir, sans quoi l'alerte serait un bruit de plus.

<a id="10-vi-tableau-de-bord-minimal-et-limites"></a>

## VI. Tableau de bord minimal et limites

Entre la mesure exposée par l'application et la personne qui la regarde, il manque trois pièces. Les nommer suffit à comprendre ce qu'un projet de supervision installe, et pourquoi ce chapitre s'arrête avant.

### A. Trois pièces

| Pièce | Rôle | Ce qu'elle n'est pas |
| --- | --- | --- |
| collecte | interroger `/metrics` à intervalle régulier et horodater les points | un agent qui comprend le métier |
| stockage | garder les séries dans une base de séries temporelles, avec une durée de rétention | une archive de conformité |
| affichage | dessiner des courbes et des tableaux sur ces séries | un outil de diagnostic |
| distribution des alertes | grouper, atténuer et envoyer les alertes vers un canal | un système de tickets |

La durée de rétention est le réglage qui compte le plus au début, parce que c'est lui qui décide du disque. Une série relevée toutes les quinze secondes produit 5 760 points par jour, soit 172 800 sur un mois : peu pour une série, beaucoup pour trente mille. Un mois de rétention suffit à diagnostiquer ; l'historique de l'année n'a d'intérêt que pour un bilan, et ne se garde pas dans la même base.

Chacune de ces pièces ajoute un service à exploiter, sauvegarder, mettre à jour et surveiller. C'est le vrai coût d'une plateforme de supervision, et c'est ce qui justifie de ne pas l'installer pour trois jours de cours : une pile montée puis abandonnée n'apprend rien, une pile lue puis comprise donne les mots pour la choisir plus tard.

### B. Un tableau de bord qui tient en un écran

Un tableau de bord se conçoit pour le moment où on le consulte : quelqu'un cherche à savoir si le service va bien, en moins de dix secondes. Cela impose une contrainte de forme, pas de goût.

| Panneau | Forme de la requête | Ce qu'on y lit |
| --- | --- | --- |
| débit | somme des `rate()` par route | la charge, et son changement de forme |
| erreurs | rapport entre erreurs et total | la part réellement refusée |
| durée | trois quantiles, 50e, 95e et 99e | l'attente ordinaire, et sa queue |
| saturation | jauge des requêtes en cours | l'embouteillage, avant la panne |

Quatre panneaux, une ligne, un intervalle par défaut d'une heure, et les seuils tracés en pointillés sur la même courbe que la mesure. Une page qui demande de faire défiler pendant un incident n'est pas un tableau de bord, c'est un rapport.

Le reste va ailleurs. Les courbes par route, les histogrammes détaillés, l'usage des ressources : ce sont des vues de diagnostic, ouvertes après qu'une alerte a désigné un coupable. Les mélanger à la vue principale fait perdre les dix secondes qui font leur valeur.

### C. Ce que ce chapitre n'installe pas

Aucune pièce de la section A n'est installée ici, et ce n'est pas un oubli de place. Un service de métriques suppose des objectifs de niveau de service écrits, une astreinte organisée, une politique de rétention et un disque dimensionné. Aucun de ces quatre sujets n'appartient à une formation de trois jours sur la qualité logicielle, et les traiter à moitié produirait une plateforme que personne ne maintiendrait.

Ce qui reste à la portée d'un projet réel, et qui se fait sans rien installer, tient en deux gestes. Le journal structuré porte déjà le statut et la durée : une agrégation sur un fichier de journal répond aux trois questions de RED sur un petit volume, et c'est un pont suffisant pour un premier tableau de bord. Et la sonde de disponibilité du chapitre précédent couvre le cas binaire, celui qui compte le plus souvent.

Au-delà, la liste est courte et se lit comme un programme de travail : installer la collecte et le stockage, écrire deux règles d'alerte sur les symptômes, câbler un destinataire, tracer trois courbes sur une page. Ce qui reste hors de portée n'est pas technique : les objectifs de service, la définition de ce qu'est une panne acceptable, et qui répond au téléphone à trois heures du matin.

<a id="10-exercices"></a>

## Exercices

### Exercice 24 - Une métrique, un seuil, un message

L'API de réservation tourne sur SQLite, dans un fichier local, et son journal structuré dit le statut et la durée de chaque requête. Elle n'expose aujourd'hui aucune mesure chiffrée, et personne ne surveille rien.

Pour cet exercice, deux repères sont donnés comme hypothèses et non comme des mesures : un usager abandonne au-delà de deux secondes d'attente, et une lecture d'une réservation qui dépasse 300 millisecondes sur SQLite signale un verrou en cours. Deux durées sont disponibles pour une règle d'alerte : cinq minutes pour la fenêtre d'observation, dix minutes pour la durée de confirmation.

1. Choisissez, entre le débit, le taux d'erreur et la durée, la mesure à exposer en premier. Justifiez en deux phrases, et nommez ce que les deux autres laissent passer.
2. Proposez une condition d'alerte : quelle mesure, sur quelle route, au-delà de quel repère, sur quelle fenêtre et pendant combien de temps.
3. Rédigez le message d'alerte, avec le destinataire et la première vérification demandée.
4. Dites ce que cette alerte ne verra pas, et pourquoi ce trou est acceptable ou non.

<details>
<summary>Corrigé - Exercice 24</summary>

**1. La durée d'abord.** C'est le seul axe où le service peut répondre correctement en étant cassé pour l'usager : une réponse juste au-delà du repère d'attente est une panne que le taux d'erreur ne verra jamais. Le débit ne dit rien non plus sans la durée pour l'interpréter, puisqu'un débit stable recouvre aussi bien un service sain qu'un service que les usagers ont déserté.

**2. La condition d'alerte.** La lecture d'une réservation, `GET /reservations/{id}`, sur le 95e centile des durées, au-delà de deux secondes, sur une fenêtre de cinq minutes, confirmée pendant dix minutes.

```text
histogram_quantile(
  0.95,
  sum by (le) (rate(http_request_duration_seconds_bucket{route="/reservations/{id}"}[5m]))
) > 2
pour 10 minutes
```

Trois choix s'y défendent séparément. Le 95e centile plutôt que la moyenne, parce qu'une minorité de requêtes lentes disparaît dans une moyenne. La route de lecture plutôt que l'ensemble, parce qu'un 95e centile toutes routes confondues est tiré par la plus fréquentée et masque une route rare mais lente. La confirmation de dix minutes plutôt que l'instant, parce que le repère de 300 millisecondes est déjà franchi par une écriture ordinaire : ce qui compte est la persistance d'un verrou, pas son passage.

Un seuil à 300 millisecondes sur la moyenne serait une seconde réponse défendable, à condition de dire ce qu'elle perd : elle ne verrait pas une minorité de requêtes bloquées.

**3. Le message et le destinataire.**

```text
[API reservation] Lecture lente : 95e centile au-dessus de 2 s
Route : GET /reservations/{id}
Depuis : 10 minutes
Premiere verification : verrous sur le fichier SQLite, puis volumetrie de la table reservation
Procedure : <lien vers la procedure>
```

Le destinataire est un canal d'équipe, pas la boîte personnelle d'un développeur : une alerte qui part vers une personne absente n'a pas de destinataire. Le message nomme la route, ce que "durée élevée" seul ne fait pas, et il donne une première action au lieu d'une énigme.

**4. Ce que cette alerte ne verra pas.** Elle ne voit ni les erreurs, ni la saturation, ni les autres routes. Une base devenue illisible rend des erreurs de service en très peu de temps : le 95e centile s'améliore, et l'alerte se tait au pire moment. Le trou est acceptable à une condition, que le taux d'erreur soit surveillé par une seconde règle, sur les mêmes dix minutes de confirmation. Une plateforme de supervision se juge sur la couverture de ses angles morts, pas sur la finesse d'une de ses courbes.

</details>

---

[← Chapitre précédent](09-healthchecks.md) · [Sommaire](Readme.md) · [Chapitre suivant →](11-TP-03-industrialisation.md)
