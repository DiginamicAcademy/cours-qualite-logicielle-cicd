[Sommaire](Readme.md) · [Chapitre suivant →](02-typage.md)

# 01 - Qualité de code, dette et revue

## Objectifs

Le module précédent a posé la vérification : des scénarios choisis, une suite qui tourne, une recette qui dit ce qui est livré. Il n'a pas dit qui décide qu'un changement est acceptable, ni sur quels critères deux personnes se mettent d'accord. C'est cette question que le présent chapitre traite, parce qu'elle commande tout ce qu'on confiera ensuite à une machine.

À l'issue de ce chapitre, vous serez capable de :

- distinguer une préférence de style, une convention d'équipe et un défaut vérifiable ;
- expliquer ce qu'une dette technique coûte, et pourquoi elle ne se voit pas dans un diff ;
- lire la taille, la complexité, la duplication et la couverture sans en conclure plus qu'elles ne disent ;
- conduire une revue sur cinq questions et formuler une remarque exploitable ;
- écrire un message de commit conventionnel qui dise pourquoi.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Ce qu'on appelle la qualité d'un code](#01-i-ce-quon-appelle-la-qualité-dun-code)
- [II. Mesurer sans se mentir](#01-ii-mesurer-sans-se-mentir)
- [III. Le dépôt de départ, non conforme mais lisible](#01-iii-le-dépôt-de-départ-non-conforme-mais-lisible)
- [IV. Une revue de code qui vérifie quelque chose](#01-iv-une-revue-de-code-qui-vérifie-quelque-chose)
- [V. Des commits qu'on peut relire](#01-v-des-commits-quon-peut-relire)
- [VI. Ce que ce module outille, et ce qu'il n'outille pas](#01-vi-ce-que-ce-module-outille-et-ce-quil-noutille-pas)
- [Exercices](#01-exercices)

<a id="01-i-ce-quon-appelle-la-qualité-dun-code"></a>

## I. Ce qu'on appelle la qualité d'un code

Deux personnes qui trouvent le même fichier de qualité n'ont souvent pas parlé de la même chose : l'une juge la forme, l'autre le comportement, une troisième le coût du prochain changement. Séparer ces jugements est la condition pour qu'une remarque de revue produise un effet plutôt qu'une discussion.

### A. Trois jugements qu'on confond

Une remarque de revue appartient à l'une de trois familles, et chacune se clôt d'une manière différente. Une préférence ne se prouve pas : rien hors le goût ne tranche entre deux guillemets, deux ordres d'arguments, deux façons de nommer une variable locale. Elle se règle par une décision d'équipe, écrite une fois, après quoi elle cesse d'être un sujet.

Une convention est une règle écrite, avec un périmètre. La référence de style du langage, la PEP (Python Enhancement Proposal) numéro 8, en donne l'exemple le plus net : elle fixe la longueur des lignes à 79 caractères, autorise explicitement une équipe à monter jusqu'à 99, et rappelle que les guides propres à un projet priment sur elle en cas de conflit. Le nombre est donc une convention datée, pas une loi.

La hiérarchie qu'annonce PEP 8 mérite d'être retenue telle quelle : la cohérence avec le guide compte, la cohérence dans le projet compte davantage, et la cohérence dans un même module ou une même fonction compte le plus. Une remarque qui cite le guide contre le fichier voisin a donc perdu d'avance, et c'est écrit dans le guide lui-même.

Un défaut, lui, ne se discute pas : il se reproduit. La route annonce la liste des salles et rend une redirection, le refus de capacité sort en 500 au lieu du code `capacite_depassee`, le contrôle écrit pour attraper une fin antérieure au début ne se déclenche jamais. Ces trois cas ont un point commun : ce que le code annonce et ce qu'il fait ont cessé de coïncider.

| Famille | Ce qui la tranche | Ce qui la clôt | Exemple |
| --- | --- | --- | --- |
| Préférence | rien hors le goût | une décision d'équipe, écrite une fois | guillemets simples ou doubles |
| Convention | une règle écrite, avec son périmètre | citer la règle, ou la changer | longueur de ligne |
| Défaut | une reproduction | une correction, et un test qui la tient | une route qui rend 307 au lieu de la liste |

Le tri a une conséquence pratique. Une préférence ne bloque jamais une fusion, une convention ne la bloque que si l'équipe l'a déclarée bloquante, et un défaut la bloque dès qu'il est observable sur le chemin nominal. Sans ce tri, la remarque la plus facile à formuler, celle de forme, prend le temps que méritait la remarque de fond.

> ⚠️ Le style n'est pas un défaut. Une revue qui ne rend que des remarques de forme n'a pas trouvé de défaut : elle n'en a pas cherché.

### B. Ce que la dette technique coûte vraiment

La dette technique est une métaphore financière : un raccourci pris aujourd'hui fait gagner du temps maintenant et en coûtera plus tard, comme un emprunt. Martin Fowler en a proposé en 2009 une lecture qui reste utile, en croisant deux questions : le raccourci était-il délibéré, et était-il prudent ?

| | Délibéré | Accidentel |
| --- | --- | --- |
| Prudent | l'impasse datée, avec sa raison | découvert en écrivant, inévitable |
| Imprudent | "on verra plus tard" | on ne savait pas |

Une dette prudente et délibérée porte une date et une raison : garder SQLite plutôt que PostgreSQL pour un exercice, par exemple, parce que la mise en place coûterait plus qu'elle n'apporte. Une dette imprudente et délibérée n'a que la seconde moitié de la phrase : on sait qu'on coupe, on ne sait pas quand on repaie. La case accidentelle est la plus intéressante, Fowler la juge inévitable y compris pour une bonne équipe, parce qu'on comprend la bonne conception après l'avoir écrite.

Le coût n'apparaît nulle part dans un diff, et c'est ce qui rend la dette difficile à gérer. Un diff montre ce qui change, jamais ce que le changement a coûté à écrire. Le raccourci de janvier et la correction propre de juin produisent des diffs de taille comparable, sur les mêmes fichiers ; seul le temps passé les distingue, et ce temps n'est mesuré par personne.

Ce que la dette prélève tient en trois postes. Le temps de lecture, parce qu'une fonction qui fait quatre choses se relit quatre fois. Le temps de la peur, parce qu'un code dont on ignore ce qu'il garantit se modifie en tremblant, ou pas du tout. Et le temps de la reprise, parce qu'une règle écrite à trois endroits se corrige à deux et reste fausse au troisième.

> 💡 Une dette qui ne dit ni son taux ni son échéance n'est pas une dette. Écrire dans le message de commit, ou dans un commentaire daté, ce qu'on a coupé et à quelle condition on repaie, transforme un raccourci honteux en décision traçable.

<a id="01-ii-mesurer-sans-se-mentir"></a>

## II. Mesurer sans se mentir

Un tableau de bord de qualité se lit comme un thermomètre : il donne une température, jamais la maladie. Quatre mesures reviennent dans à peu près tous les rapports, et savoir ce que chacune compte est ce qui permet de ne pas gouverner sur un chiffre.

### A. Quatre indicateurs et leur portée

Chacune des quatre mesures suivantes est juste. Le problème n'est jamais le calcul, il est la conclusion qu'on en tire.

| Indicateur | Ce qu'il compte | Ce qu'il suppose juste | Ce qu'il laisse passer |
| --- | --- | --- | --- |
| Taille d'une fonction | ses lignes, et ses niveaux d'imbrication | qu'une fonction courte se relit plus vite | une fonction de six lignes qui ment sur ce qu'elle garantit |
| Complexité cyclomatique | les chemins indépendants, un de plus que le nombre de points de décision | que chaque chemin mérite un test | une condition unique, écrite de travers |
| Duplication | les suites de jetons identiques au-delà d'une longueur minimale | qu'un bloc recopié cache un concept partagé | deux blocs différents qui disent la même règle |
| Couverture | les lignes, ou les branches, exécutées par les tests | qu'exécuter revient à vérifier | un test qui appelle la fonction sans rien affirmer |

La taille est la mesure la plus facile à obtenir et la moins chère à comprendre. Elle compte des lignes et, quand l'outil le fait, des niveaux d'imbrication : une fonction de quarante lignes à trois niveaux se relit en trois passes. Ce n'est pas la longueur qui coûte, c'est le nombre de choses qu'il faut garder en tête en même temps, et les deux coïncident souvent sans toujours coïncider.

La complexité cyclomatique, due à Thomas McCabe, compte les chemins indépendants d'une fonction : un, plus le nombre d'endroits où le programme a le choix entre deux suites d'instructions. Un `if` la fait monter d'un, un `and` aussi. Elle dit combien de cas un jeu de tests doit couvrir pour passer partout, ce qui est une information de test bien plus qu'une information de lisibilité.

Un détecteur de duplication compare des suites de jetons identiques et signale celles qui dépassent une longueur minimale. Il trouve le copier-coller, pas la duplication de sens : deux fonctions écrites différemment qui portent la même règle métier lui échappent, et des lignes identiques qui n'ont aucune raison d'être partagées le font crier.

La couverture compte les lignes que les tests ont exécutées, ou les branches qu'ils ont prises. Elle mesure donc l'exécution, pas la vérification, et cette nuance suffit à invalider la plupart des conclusions qu'on en tire.

Aucune de ces quatre mesures n'a de seuil universel, et celles qui circulent, souvent rondes, sont des conventions de circonstance. Ruff, l'analyseur statique le plus répandu en Python, porte la mesure de complexité dans une règle nommée `C901`, dérivée du linter mccabe : elle n'est pas active par défaut, et son seuil se règle par `max-complexity`. Un seuil choisi sans avoir mesuré le dépôt auquel on l'applique est une opinion déguisée en norme.

### B. Ce qu'aucun indicateur ne dit

Aucune des quatre mesures ne lit un nom. Un dépôt dont les fonctions s'appellent `traiter`, `gerer` et `donnees` peut afficher une complexité basse, une duplication nulle et une couverture complète. Il reste un dépôt où personne ne sait, sans ouvrir six fichiers, ce que fait `gerer`.

Aucune ne lit une intention. Deux fonctions de même taille, de même complexité et de même couverture peuvent dire deux choses opposées : l'une refuse une réservation quand la salle est déjà prise, l'autre quand elle ne l'est pas. Le rapport les note pareil, et il a raison de le faire, puisqu'elles se ressemblent.

Aucune ne dit non plus si un test vérifie quelque chose. La forme la plus courante du test qui ne vérifie rien compare la fonction à elle-même.

```python
def test_chevauchement_verifie_par_lui_meme():
    resultat = chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B)
    assert resultat == chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B)
```

Cette assertion est vraie par construction, quelle que soit la valeur rendue. La ligne est donc exécutée, la fonction est donc couverte, et le test ne peut pas échouer : un rapport de couverture le compte comme une ligne de test qui passe.

Un dépôt bien noté peut ainsi rester illisible, et c'est le cas ordinaire, pas l'exception. Les quatre mesures disent une chose utile et étroite, à savoir ce que le dépôt contient de mécaniquement repérable. La question qui compte, savoir si quelqu'un d'autre peut le modifier sans le casser, n'est mesurée par aucune.

<a id="01-iii-le-dépôt-de-départ-non-conforme-mais-lisible"></a>

## III. Le dépôt de départ, non conforme mais lisible

L'application de réservation de salles sert de matière : deux ressources, six routes, quatre refus métier. Avant d'y ajouter des contrôles, il faut savoir ce qu'elle contient, et surtout ce qu'elle ne contient pas encore.

### A. Ce que contient le dépôt de réservation

Une salle porte un nom et une capacité. Une réservation désigne une salle, une date de début, une date de fin, un demandeur et un effectif. Les six routes n'ont pas de préfixe, et les refus métier sortent sous une seule enveloppe, `{code, message}`, avec quatre codes : `salle_deja_connue`, `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.

```text
reservation/
├── app/
│   ├── __init__.py
│   ├── main.py              # crée l'application et monte les routeurs
│   ├── conf/
│   │   ├── __init__.py
│   │   └── settings.py      # paramètres lus dans l'environnement
│   ├── db/
│   │   ├── __init__.py
│   │   ├── session.py       # moteur et dépendance de session
│   │   └── init.py          # création du schéma, appelée à la main
│   ├── models/
│   │   ├── __init__.py
│   │   ├── salle.py         # table et schémas d'échange
│   │   └── reservation.py
│   └── routers/
│       ├── __init__.py
│       ├── salles.py
│       └── reservations.py
├── tests/
│   └── test_reservations.py
├── .env.example
├── .gitignore
├── requirements.txt
└── requirements-dev.txt
```

Chaque dossier a une responsabilité, et rien d'autre.

| Dossier | Responsabilité | Ce qu'il ne fait pas |
| --- | --- | --- |
| `app/routers/` | exposer des routes HTTP | écrire une requête, lire l'environnement |
| `app/models/` | décrire les tables et les schémas d'échange | ouvrir une session, connaître une route |
| `app/db/` | fournir un moteur et une session | contenir des routes ou des règles métier |
| `app/conf/` | lire la configuration | décider quoi faire d'une base absente |

Ce découpage se lit d'un coup d'œil, et c'est sa qualité principale : un routeur expose, un modèle décrit, une session fournit, une configuration lit. Le jour où une route se met à écrire une requête, l'endroit où regarder est connu d'avance.

Deux tests de fumée accompagnent ce socle. L'un appelle la liste des réservations et vérifie le code de statut HTTP (HyperText Transfer Protocol) puis le type de la réponse ; l'autre crée une réservation et vérifie le 201, le `salle_id` rendu et la présence d'un identifiant.

```python
def test_liste_des_reservations():
    reponse = client.get("/reservations")
    assert reponse.status_code == 200
    assert isinstance(reponse.json(), list)


def test_creation_reservation_reussie():
    reponse = client.post(
        "/reservations",
        json={"salle_id": 1, "debut": "2027-01-11T09:00:00",
              "fin": "2027-01-11T12:00:00", "demandeur": "Camille", "effectif": 6},
    )
    assert reponse.status_code == 201
```

Ce que ces deux tests prouvent : l'application s'assemble, le routeur répond, la base accepte une écriture. Ce qu'ils ne prouvent pas : qu'une des trois règles métier fonctionne. Aucun des deux n'exerce un refus, et une règle qui ne se déclenche jamais laisse la suite verte.

> ℹ️ Non conforme ne veut pas dire mauvais. Le dépôt est propre, court et lisible ; ce qui lui manque ne s'ajoute pas en le réécrivant, mais en déposant des contrôles autour de lui.

### B. Trois défauts qui reviennent

Trois défauts se retrouvent, presque à l'identique, dans la majorité des projets écrits sans revue. Ils ont en commun d'être invisibles à l'exécution heureuse et coûteux à l'usage. Un petit module réel, écrit pour un projet précédent, les porte tous les trois.

Le premier est une route qui attrape tout.

```python
@router.post("/", response_model=ClientPublic, status_code=status.HTTP_201_CREATED)
def create_client(data: ClientPost, session: Session = Depends(get_session)):
    """Create a new client."""
    try:
        client = service.create(data=data, session=session)
        return client
    except ValueError as e:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail=str(e))
    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_500_INTERNAL_SERVER_ERROR,
            detail="Failed to create client"
        )
```

Le dernier `except` avale tout ce que le précédent n'a pas su nommer. Une contrainte violée, une clé absente, une règle métier mal placée : tout sort en 500, avec un message qui ne dit rien et une trace que personne ne lit. Le refus légitime devient une panne du serveur, et la panne réelle devient indiscernable du refus.

Le deuxième est une couche qui recopie la suivante.

```python
@staticmethod
def get_all(limit: int, session: Session):
    return repository.get_all(limit=limit, session=session)


@staticmethod
def get_by_id(id: int, session: Session):
    return repository.get_by_id(id=id, session=session)
```

Cette couche ne décide rien, ne valide rien, ne traduit rien : elle recopie la signature du dépôt et appelle la ligne suivante. Son coût n'est pas le vide, c'est le trajet. Un champ ajouté se change dans trois fichiers, et une erreur se relit à trois endroits pour n'être comprise qu'au dernier.

Le troisième est un nom qui masque.

```python
from ..services import ClientService as service

def get_client_by_id(client_id: int, session: Session = Depends(get_session)):
    client = service.get_by_id(id=client_id, session=session)
    if not client:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND,
                            detail=f"Client with ID {client_id} not found")
    return client
```

`service` est une classe, et l'alias la fait passer pour un objet. `id` masque la fonction native, ce qui oblige à écrire `client_id` à côté pour se faire comprendre. `if not client` teste la non-vacuité là où le code veut dire "la ligne n'existe pas" : deux notions qui coïncident aujourd'hui et divergent le jour où un objet se définit comme faux.

Reste la question de la longueur, et le module la règle mieux qu'un seuil. Voici ses deux fonctions les plus longues, dans leur état réel.

```python
@router.patch("/{client_id}", response_model=ClientPublic)
def update_client(
    client_id: int,
    client_data: ClientPatch,
    session: Session = Depends(get_session)
):
    """Update an existing client partially."""
    try:
        client = service.patch(id=client_id, data=client_data, session=session)
        if not client:
            raise HTTPException(
                status_code=status.HTTP_404_NOT_FOUND,
                detail=f"Client with ID {client_id} not found"
            )
        return client
    except ValueError as e:
        raise HTTPException(status_code=status.HTTP_400_BAD_REQUEST, detail=str(e))
```

```python
@staticmethod
def patch(id: int, data: dict, session: Session):
    statement = select(Client).where(Client.client_id == id)
    client = session.exec(statement).first()
    if not client:
        return None

    # Update the client with the provided data
    client = client.sqlmodel_update(data)

    # Commit the changes to the database
    session.add(client)
    session.commit()
    session.refresh(client)
    return client
```

La première fait dix-sept lignes, la seconde quinze : aucune des deux n'est longue au sens d'un seuil, et c'est précisément ce que la section II annonçait. Ce qui les rend coûteuses se compte autrement. La première porte trois responsabilités, traduire une absence en 404, appeler la couche suivante et traduire une erreur en 400, avec trois niveaux d'imbrication dont un `raise` à l'intérieur d'un `try`. La seconde mêle une requête, un test d'absence, une mise à jour, une écriture et une relecture, avec un `session.add` redondant puisque l'objet est déjà rattaché à la session.

La leçon vaut pour les quatre indicateurs : ce qui rend une fonction difficile à relire est le nombre de choses qu'elle fait, pas le nombre de lignes qu'elle occupe. Une fonction de six lignes qui traduit une erreur, valide un champ et écrit en base porte déjà trois responsabilités.

<a id="01-iv-une-revue-de-code-qui-vérifie-quelque-chose"></a>

## IV. Une revue de code qui vérifie quelque chose

Une revue est un moment court où quelqu'un qui n'a pas écrit le changement essaie de le casser avant les utilisateurs. Ce qu'elle vaut ne tient pas au temps qu'elle dure, mais à l'ordre des questions qu'on y pose.

### A. La revue qui rate l'essentiel

Voici comment une revue se passe mal sans qu'aucun participant ne s'en aperçoive. Le changement fait quarante lignes et touche une route. Le relecteur ouvre le diff, voit une docstring en anglais alors que le reste du module est en français, une ligne trop longue, un nom d'argument qui ne veut rien dire. Il écrit trois remarques, toutes justes, et il approuve.

Le `except Exception` qui transforme le refus de capacité en 500 est passé au milieu, et personne ne le verra avant la première réclamation. La raison est mécanique : l'œil juge en une seconde ce qu'il sait déjà juger, et la forme se juge sans contexte. Elle donne l'impression d'avoir travaillé alors que le travail restait à faire.

Ce que la revue aurait dû voir est pourtant écrit dans le même diff, à quelques lignes de là. Un changement qui ajoute une route et attrape toutes les exceptions annonce, par sa seule forme, qu'il va confondre le refus et la panne.

### B. Cinq questions avant de commenter

Cinq questions, dans cet ordre. Elles se posent avant d'écrire la première remarque, et la plupart du temps elles suffisent à trouver le défaut qui compte.

1. Le message dit-il ce que le diff fait ? Un message qui annonce une correction et livre une fonctionnalité prive le relecteur du seul résumé dont il disposait.
2. Que se passe-t-il quand l'entrée est fausse, vide, énorme, ou déjà vue ? C'est là que vivent les quatre refus métier, et c'est ce que les deux tests de fumée ne touchent pas.
3. Chaque nom dit-il ce qu'il contient ? Un nom faux coûte à chaque lecture, et aucune relecture ultérieure ne le corrige.
4. Quel test échouerait si ce code était faux ? Un changement sans test qui puisse échouer n'est pas vérifié, il est seulement écrit.
5. Qu'est-ce qui change hors du fichier touché ? Le contrat d'une route, la forme d'une réponse, une donnée déjà en base : ce sont les effets que le diff ne montre pas.

La forme vient après, ou n'entre pas dans le commentaire. Une équipe qui a écrit sa convention n'a pas besoin de la relire à chaque revue, et un outil la vérifie plus vite et plus régulièrement qu'un humain.

### C. Une remarque exploitable

Une remarque qui fait avancer tient en trois morceaux : ce que je vois et où, ce que cela produit, ce que je propose. Sans le premier, elle est une opinion ; sans le second, elle paraît gratuite ; sans le troisième, elle laisse le travail à celui qui l'a déjà fait.

"C'est sale" ne dit rien : ni où, ni pourquoi, ni quoi faire. "Ici, le `except Exception` transforme le refus de capacité en 500 : le client perd le code `capacite_depassee` et le journal ne garde aucune trace de la règle. Ne peut-on attraper que les exceptions que le code sait traduire ?" se discute en deux minutes et se corrige sans se fâcher.

Deux règles de forme rendent la remarque plus facile à recevoir. On commente le code, jamais la personne. Et on pose une question quand la réponse n'est pas certaine : une question laisse le choix, une injonction le retire. Une remarque bloquante, elle, dit pourquoi elle bloque, sinon elle se lira comme un avis.

Une revue se conclut explicitement. Trois issues, pas quatre : on approuve, on approuve sous réserve d'un point nommé, ou on refuse en disant ce qui manque. Un "à discuter" sans destinataire est une revue qui n'a pas eu lieu.

<a id="01-v-des-commits-quon-peut-relire"></a>

## V. Des commits qu'on peut relire

L'historique d'un dépôt est la seule trace durable de ce qui a changé et de la raison du changement. Sa forme décide de ce qu'une revue pourra vérifier six mois plus tard, quand plus personne ne se souviendra du contexte.

### A. Une convention, pas une police

La convention dite des commits conventionnels, publiée sous le nom de Conventional Commits 1.0.0, impose une forme à la première ligne : un type, une portée facultative entre parenthèses, puis deux-points, une espace et une description. Le corps et les pieds sont facultatifs, séparés par une ligne vide.

```text
<type>[portée]: <description>

[corps facultatif]

[pieds facultatifs]
```

La spécification n'impose que deux types : `feat` pour une fonctionnalité ajoutée, `fix` pour une correction. Elle autorise explicitement les autres, et la liste qui circule le plus (build, chore, ci, docs, style, refactor, perf, test) vient d'une configuration d'outil inspirée de la convention d'Angular, pas du texte de la spécification. La distinction n'est pas une coquetterie : ce qui n'est pas dans la spécification doit être défini par l'équipe, sinon chacun invente son usage de `chore`.

| Type | Usage | Exemple |
| --- | --- | --- |
| `feat` | une fonctionnalité ajoutée | `feat(salles): expose les réservations d'une salle` |
| `fix` | une correction de comportement | `fix(reservations): accepte deux réservations qui se touchent` |
| `refactor` | un changement sans effet observable | `refactor(reservations): sort le test de chevauchement` |
| `test` | un test ajouté ou corrigé | `test(reservations): couvre la capacité dépassée` |
| `docs` | un document, sans effet sur le programme | `docs(glossaire): définit la dette technique` |
| `build` | une dépendance, un empaquetage | `build(deps): ajoute pytest-cov` |
| `chore` | le reste, à définir par l'équipe | `chore(ci): épingle la version de l'action` |

Une rupture de compatibilité se signale d'une seconde manière : un `!` avant les deux-points, ou un pied `BREAKING CHANGE:` en majuscules suivi de la description. Les deux sont admis, et le pied est exigé quand la rupture ne tient pas dans le sujet.

La convention a un intérêt qu'on oublie : elle relie le message au numéro de version. `fix` correspond à un correctif, `feat` à une mineure, une rupture à une majeure, ce que la spécification nomme le versionnage sémantique (SemVer). Un type mal choisi ne salit donc pas seulement l'historique : il fausse la version qui sera publiée. Un préfixe qui ment coûte plus cher qu'un préfixe absent, parce qu'un `fix` qui ajoute une fonctionnalité décale le numéro et trompe le lecteur du journal des changements.

### B. Un message qui dit pourquoi

Le sujet dit ce qui change, le corps dit pourquoi. C'est le corps qui manque dans presque tous les dépôts, et c'est lui qui rend un historique utilisable six mois plus tard.

Un corps utile tient en trois lignes : la situation d'avant, la décision prise, ce qui a été écarté. "Deux réservations qui se suivaient étaient refusées, parce que la comparaison acceptait l'égalité. Les bornes se comparent maintenant en strict, une réservation qui commence à l'heure où l'autre finit étant valide. Le test de chevauchement garde l'ancien cas et couvre le nouveau." Ces trois phrases ne s'écrivent pas pour le relecteur du jour, elles s'écrivent pour celui qui se demandera, dans un an, pourquoi la comparaison est stricte.

La petite unité de changement est la contrepartie de la convention. Un commit qui traite deux sujets oblige à choisir un type pour l'ensemble, et ce type sera faux pour l'un des deux. La spécification le dit à sa manière, dans ses questions fréquentes : quand un changement relève de deux types, il vaut mieux refaire plusieurs commits.

Un commit lisible a trois propriétés vérifiables. Il se relit seul, sans son voisin. Il se comprend sans ouvrir le diff. Et son message reste vrai si le code est relu dans un an. La troisième est la plus dure à tenir, et c'est elle qui distingue un message de circonstance d'un message utile.

<a id="01-vi-ce-que-ce-module-outille-et-ce-quil-noutille-pas"></a>

## VI. Ce que ce module outille, et ce qu'il n'outille pas

Une partie des vérifications de ce chapitre se confie à des outils. Savoir où passe la frontière évite deux erreurs symétriques : croire qu'un outil juge la qualité, et refuser d'automatiser ce qui est mécanique.

### A. Ce qu'un outil constate

Quatre familles de contrôles se mécanisent sans perte. La forme : un analyseur de style repère une ligne trop longue, un import inutilisé, un nom qui ne suit pas la convention du projet. Les types : un vérificateur compare les annotations au code et signale l'appel qui passe une chaîne là où un entier est attendu. Les tests : une campagne dit lesquels passent. Les dépendances : un audit compare les versions installées à une base de vulnérabilités connues.

| Famille | Ce qu'elle constate | Ce qu'elle ne dit pas |
| --- | --- | --- |
| Forme | lignes, imports, noms | si le nom est juste |
| Types | incompatibilités entre annotation et usage | si l'annotation décrit l'intention |
| Tests | ce qui passe, et ce qui échoue | si le test vérifie quelque chose |
| Dépendances | vulnérabilités connues | si l'usage du paquet est sûr |
| Duplication | blocs identiques | si deux blocs veulent dire la même chose |
| Complexité | points de décision | si le découpage a un sens |

Ce qui rend un contrôle mécanisable tient en trois conditions. La règle est décidable, sans interprétation. Son verdict ne dépend pas de l'intention de l'auteur. Et le nombre de fausses alertes reste assez bas pour qu'on ne prenne pas l'habitude de les ignorer. Une règle qui échoue à la troisième condition finit désactivée, et une règle désactivée ne protège plus rien.

Un outil a deux qualités qu'aucune revue n'a : il rend le même verdict pour tout le monde, et il le rend avant l'humain. C'est ce qui déplace la revue. Ce qu'un outil constate n'a plus à être discuté, et le temps gagné revient aux questions qu'aucun outil ne pose.

### B. Ce qui reste humain

Quatre décisions restent hors de portée d'un vérificateur, et ce sont celles qui coûtent le plus cher quand elles sont prises de travers.

1. Le nom. Un outil vérifie qu'un nom suit la convention, jamais qu'il est juste. `traiter` respecte toutes les règles de forme et ne dit rien.
2. L'intention. Aucun contrôle ne dit si le code fait ce que le métier demande. Une route qui rend toujours 200 avec un `ok: false` dans le corps passe l'analyse de forme, celle des types et la couverture.
3. La conception. La frontière entre deux modules, l'endroit où une règle vit, le choix d'une dépendance : ce sont des arbitrages, et un arbitrage se discute.
4. L'usage sûr. Ce qu'une réponse rend au client, ce qu'un journal garde d'une requête, ce qu'un message d'erreur révèle : un vérificateur ne sait pas ce qui est sensible dans ce métier.

La frontière se déplace avec les outils, et c'est normal. Ce qui était une opinion sur la longueur des lignes est devenu une règle mécanique, et ce qui restait un débat sur les types est devenu une vérification. Ce qui ne se déplace pas est le jugement, parce qu'il porte sur ce que le code devrait faire, et qu'aucun outil ne lit un besoin.

D'où la répartition que ce chapitre défend. À la machine, ce qui se décide par une règle écrite ; à la revue, ce qui se décide par un argument. Une équipe qui inverse les deux paie deux fois, en alertes ignorées et en défauts relus sans être vus.

<a id="01-exercices"></a>

## Exercices

### Exercice 1 - Classer six remarques de revue

Six remarques ont été laissées sur le module de la section III. Pour chacune, dites ce qu'elle engage, à savoir une préférence, une convention ou un défaut vérifiable, puis si elle bloque une fusion. Justifiez en une phrase, et nommez pour chaque défaut ce qui l'observe.

1. Le routeur déclare `"/"` sous un préfixe `/clients` : un appel à `/clients` reçoit une redirection 307.
2. Les docstrings et les messages rendus au client sont en anglais.
3. La route de création attrape `Exception` et rend 500.
4. Cette ligne fait 92 caractères.
5. `get_clients` passe `offset=` à `service.get_all`, dont la signature ne l'accepte pas.
6. `if not client` se lirait mieux `if client is None`.

Dites enfin laquelle de ces six remarques un analyseur de style signalerait seul, et laquelle aucun outil ne peut trancher sans une règle écrite par le projet.

<details>
<summary>Corrigé - Exercice 1</summary>

| N° | Famille | Bloque ? | Pourquoi |
| --- | --- | --- | --- |
| 1 | défaut vérifiable | oui | `GET /clients` ne rend pas la liste annoncée : le 307 déplace l'appel vers `/clients/`, et un client qui ne suit pas les redirections ne voit rien. |
| 2 | préférence, ou convention si l'équipe a écrit sa langue | non | Aucune règle extérieure ne tranche la langue des messages. Une fois la langue écrite dans les conventions du projet, la remarque change de famille et reste non bloquante tant que l'équipe ne l'a pas déclarée telle. |
| 3 | défaut vérifiable | oui | Un refus de règle métier sort en 500 : le client perd le code, et la panne réelle devient indiscernable du refus. |
| 4 | convention | non | PEP 8 fixe 79 caractères et admet jusqu'à 99 pour une équipe qui s'accorde sur la limite : la longueur est une convention, pas un défaut, et un dépassement ne bloque pas. Sans limite écrite dans le projet, la même remarque se réduit à une préférence. |
| 5 | défaut vérifiable | oui | Chaque appel lève une `TypeError` et sort en 500, parce que le service ne connaît pas `offset`. |
| 6 | convention de robustesse | non | Les deux formes coïncident pour une ligne de base et divergent pour un objet défini comme faux. C'est une règle à écrire, pas un comportement faux aujourd'hui. |

**Ce qu'un outil signale seul.** La remarque 4, si la longueur de ligne est configurée : la mesure est mécanique et le verdict ne dépend de personne. Il peut aussi signaler la 6, quand une règle de style l'exige, et la 2, quand la langue des messages est outillée.

**Ce qu'aucun outil ne tranche.** La remarque 2, seule dans la liste : la langue d'un message est un choix de projet, et un analyseur de forme n'a rien à en dire. Les trois défauts demandent, eux, un appel réel : la forme d'un `except Exception` se repère à la lecture, l'effet qu'il produit ne se mesure qu'à l'exécution, et c'est un test qui le tient.

**La consigne facultative.** Reprendre les six remarques et les trier par ordre de passage en revue : les trois défauts d'abord, les deux conventions ensuite, la préférence en dernier et seulement si elle coûte quelque chose.

</details>

### Exercice 2 - Trois diffs, trois messages

Voici trois changements faits sur l'application de réservation. Pour chacun, écrivez le message de commit complet, sujet et corps, puis justifiez le type retenu. Dites ensuite quel effet chacun a sur le numéro de version publié.

```diff
--- a/app/routers/salles.py
+++ b/app/routers/salles.py
@@ -6,7 +6,7 @@
 from app.db.session import SessionDep
-from app.models import Salle, SalleRead
+from app.models import Reservation, ReservationRead, Salle, SalleRead
@@ -18,3 +18,10 @@
     session.refresh(salle)
     return salle
+
+
+@router.get("/{salle_id}/reservations", response_model=list[ReservationRead])
+def lister_reservations(salle_id: int, session: SessionDep) -> list[Reservation]:
+    """Rend les réservations d'une salle."""
+    statement = select(Reservation).where(Reservation.salle_id == salle_id)
+    return list(session.exec(statement).all())
```

```diff
--- a/app/services/reservations.py
+++ b/app/services/reservations.py
@@ -10,7 +10,7 @@ def chevauche(
     debut_a: datetime, fin_a: datetime, debut_b: datetime, fin_b: datetime
 ) -> bool:
     """Deux plages se chevauchent si chacune commence avant que l'autre ne finisse."""
-    return debut_a <= fin_b and debut_b <= fin_a
+    return debut_a < fin_b and debut_b < fin_a
```

```diff
--- a/requirements-dev.txt
+++ b/requirements-dev.txt
@@ -1,3 +1,4 @@
 -r requirements.txt
 pytest
 httpx
+pytest-cov
```

<details>
<summary>Corrigé - Exercice 2</summary>

**Premier diff, une route qui n'existait pas.**

```text
feat(salles): expose les réservations d'une salle

La route qui liste les réservations d'une salle manquait : elles ne
s'obtenaient qu'en filtrant la liste complète côté client. Le filtre porte
sur salle_id et rend une liste vide quand la salle n'a aucune réservation.
La pagination reste à écrire, elle n'était pas demandée.
```

Le type est `feat` parce que la spécification le réserve à une fonctionnalité ajoutée, et qu'une route nouvelle en est une. La portée nomme la ressource touchée, pas le fichier : c'est ce qui permet de retrouver les changements d'une ressource en filtrant l'historique. Effet sur la version : une mineure.

**Second diff, deux caractères.**

```text
fix(reservations): accepte deux réservations qui se touchent

Une réservation qui commençait à l'heure où la précédente finissait était
refusée : la comparaison acceptait l'égalité et voyait un chevauchement là
où deux plages se succèdent. Les bornes se comparent maintenant en strict.
Le test de chevauchement garde l'ancien cas et couvre le nouveau.
```

Le type est `fix` parce que le comportement observable était faux au regard de la règle annoncée, et que deux caractères suffisent à le prouver : c'est exactement le genre de correction qu'un diff ne signale pas. Effet sur la version : un correctif.

**Troisième diff, une dépendance de développement.**

```text
build(deps): ajoute pytest-cov à l'outillage de test

La couverture n'était mesurée par aucun outil, alors que le rapport de
couverture fait partie de ce qu'on attend d'une campagne. Le paquet est
ajouté au fichier de développement seul : l'application ne dépend pas de
lui, et l'image de production n'a pas à le porter.
```

Ni `feat` ni `fix` : rien ne change pour l'utilisateur de l'API. `build` vient de la liste recommandée par la configuration d'outil évoquée plus haut, et `chore` convient aussi, à condition que l'équipe ait écrit ce que `chore` couvre. Effet sur la version : aucun.

**La consigne facultative.** Reprendre le second diff et chercher, dans le module de la section III, une correction du même genre, c'est-à-dire un comportement faux qui tient en un opérateur. La comparaison `if not client` en est une candidate, à condition de savoir ce qui rend un objet faux dans ce projet.

</details>

---

[Sommaire](Readme.md) · [Chapitre suivant →](02-typage.md)
