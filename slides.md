---
marp: true
theme: default
style: |
  section {
    background: #121114;
    color: #ccc;
    font-size: 20px;
    padding: 60px;
    font-family: "Segoe UI", "Noto Sans", sans-serif;
  }
  h1, h2, h3 { color: #8393f0; }
  h1 { font-size: 50px; }
  h2 { font-size: 34px; }
  h3 { font-size: 26px; }
  strong { color: inherit; font-weight: 700; }
  table { font-size: 0.85em; }
  section img { max-height: 360px; }
  section pre { font-size: 0.9em; }
  section .glossaire { position: absolute; left: 150px; right: 90px; bottom: 31px; font-size: 0.6em; line-height: 1.2; color: #c8c4d0; text-align: center; }
  section tr, section td { background-color: transparent !important; }
  section th { background-color: #272133 !important; font-weight: bolder; }
  th { color: #8393f0; }
  pre { background: #17151a; color: #ccc; }
  pre code, pre code.hljs, .hljs { color: inherit !important; }
  blockquote { border-left: 4px solid #67b26f; padding-left: 16px; color: inherit; opacity: 0.9; font-style: normal; }
  header { color: inherit; opacity: 0.7; font-size: 0.6em; }
  section.lead { justify-content: center; text-align: center; }
  section.lead h1 { font-size: 60px; }
  section.lead h2 { font-size: 26px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.statement { justify-content: center; }
  section.statement h1 { font-size: 44px; }
  section.intercalaire { justify-content: center; text-align: center; }
  section.intercalaire h1 { font-size: 42px; }
  section.intercalaire h2 { font-size: 24px; color: inherit; opacity: 0.72; font-weight: normal; }
  section.intercalaire ul { font-size: 0.8em; text-align: left; display: inline-block; margin: 1.2em auto 0; }
  section.exercise { border-top: 10px solid #4a90d9; }
  section.correction { border-top: 10px solid #67b26f; }
  .hljs-keyword, .hljs-built_in { color: #8261f1; }
  .hljs-string { color: #298b52; }
  .hljs-number { color: #d24e45; }
  .hljs-comment { color: #717c88; }
  .hljs-title, .hljs-function { color: #9d6d0e; }
  .hljs-type, .hljs-params { color: #118797; }
paginate: true
header: "Qualité logicielle, CI/CD et monitoring"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# Qualité logicielle, CI/CD et monitoring

## Du contrôle au service observé

---

<!-- _class: statement -->
<!-- _header: "" -->

# Un contrôle qui n'est pas exécuté n'existe pas.

Un linter qu'on lance à la main, une sonde que personne n'interroge, un seuil que personne ne lit : le geste est écrit, la garantie n'est pas là.

---

## Ce que couvre ce module

- Trier une remarque de revue, et nommer une dette au lieu de la subir.
- Rendre mécaniques les contrôles qui le supportent : types, style, format.
- Exécuter ces contrôles sans nous : au commit, puis sur un serveur.
- Observer le service après la livraison : journal, sondes, métriques, alerte.

---

## Le programme du module

| # | Chapitre | Ce qu'il traite |
| --- | --- | --- |
| 01 | Qualité de code, dette et revue | préférence, convention, défaut |
| 02 | Typage statique avec Python | annoter ce qui compte, lire un message |
| 03 | Lint et formatage avec Ruff | un verdict mécanique sur le style |
| 04 | pre-commit et contrôles avant commit | le contrôle au plus près du code |
| 05 | Premier pipeline GitHub Actions | anatomie, déclencheurs, secrets |
| 06 | Second pipeline : build et publication | construire une image, l'étiqueter |
| 07 | Construire, versionner, revenir arrière | multi-stage, version, repli |
| 08 | Journalisation par middleware | une ligne par requête, corrélation |
| 09 | Healthchecks et disponibilité | vivant n'est pas prêt |
| 10 | Métriques et alerting | trois axes, une alerte utile |

- TP-03 : industrialiser et préparer l'exploitation de l'API de réservation
- Glossaire et ressources du module

---

## Un dépôt, un fil conducteur

Le module travaille sur un **seul dépôt**, celui de l'API de réservation, et ne le **remplace jamais**.

- Deux ressources, six routes, quatre refus métier, une base SQLite.
- La suite de tests du module précédent passe déjà : ce module ne la réécrit pas.
- Chaque chapitre ajoute un contrôle, et le suivant suppose le précédent installé.
- Le TP-03 fait passer ce dépôt par trois jalons, pas par un projet neuf.

---

<!-- _class: intercalaire -->
<!-- header: "01 - Qualité de code, dette et revue" -->
<!-- _header: "" -->

# 01 - Qualité de code, dette et revue



---

## I. Trois jugements qu'on confond

| Famille | Ce qui la tranche | Ce qui la clôt |
| --- | --- | --- |
| Préférence | rien hors le goût | une décision d'équipe, écrite une fois |
| Convention | une règle écrite, avec son périmètre | citer la règle, ou la changer |
| Défaut | une reproduction | une correction, et un test qui la tient |

- Un défaut **bloque** une fusion dès qu'il est visible sur le chemin nominal.
- Une préférence ne bloque jamais ; une convention, seulement si elle est **déclarée telle**.

---

## II. La dette ne se voit pas dans le diff

Deux questions la caractérisent : le raccourci était-il **délibéré**, et était-il **prudent**.

| | Délibéré | Accidentel |
| --- | --- | --- |
| Prudent | l'impasse datée, avec sa raison | découvert en écrivant, inévitable |
| Imprudent | "on verra plus tard" | on ne savait pas |

Le raccourci de janvier et sa correction de juin font des diffs de même taille : seul le temps passé les distingue, et personne ne le mesure.

---

## III. Ce que la dette prélève

| Poste | Ce qui le fait grandir |
| --- | --- |
| Temps de lecture | une fonction qui fait quatre choses se relit quatre fois |
| Temps de la peur | un code dont on ignore les garanties se modifie en tremblant |
| Temps de la reprise | une règle écrite à trois endroits se corrige à deux |

Une dette qui ne dit ni son taux ni son échéance n'est pas une dette : c'est un **raccourci**.

---

## IV. Ce que la machine constate, ce qui reste à l'humain

![Un changement part à l'outil quand une règle écrite peut le trancher, et revient à la revue sinon](assets/deck/m5c01-frontiere.svg)

- Quatre familles se mécanisent : la forme, les types, les tests, les dépendances.
- Un outil rend le **même verdict** pour tout le monde, et il le rend **avant** l'humain.

---

## V. Trois conditions pour mécaniser une règle

- La règle est décidable, sans interprétation.
- Son verdict ne dépend pas de l'intention de l'auteur.
- Les fausses alertes restent rares, sinon on cesse de les lire.

Une règle qui échoue à la troisième condition finit **désactivée**, et ne protège plus rien.

---

## VI. Ce qui reste humain

| Ce qui reste | Pourquoi aucun outil ne le tranche |
| --- | --- |
| Le nom | il vérifie la convention, jamais si le nom est juste |
| L'intention | aucun contrôle ne lit ce que le métier demande |
| La conception | la frontière entre deux modules est un arbitrage |
| L'usage sûr | ce qu'une réponse révèle, ce qu'un journal garde |

À la machine ce qui se décide par une **règle écrite** ; à la revue ce qui se décide par un **argument**.

---

## VII. Quatre indicateurs, et la conclusion qu'on en tire

| Indicateur | Ce qu'il compte | Ce qu'il laisse passer |
| --- | --- | --- |
| Taille d'une fonction | ses lignes, ses niveaux d'imbrication | une fonction de six lignes qui fait quatre choses |
| Complexité cyclomatique | les chemins indépendants | une condition unique, écrite de travers |
| Duplication | les suites de jetons identiques | deux blocs différents qui portent la même règle |
| Couverture | les lignes ou les branches exécutées | un test qui appelle la fonction sans rien affirmer |

Le calcul est **juste** dans les quatre cas : c'est la **conclusion** qu'on en tire qui trompe.

---

## VIII. La complexité se compte, elle ne se juge pas

```python
from datetime import datetime


def chevauche(debut_a: datetime, fin_a: datetime, debut_b: datetime, fin_b: datetime) -> bool:
    """Deux plages se chevauchent si chacune commence avant que l'autre ne finisse."""
    return debut_a < fin_b and debut_b < fin_a
```

- La formule : un, plus le nombre de points de décision, donc 3 ici.
- Un `if` en ajoute un, un `and` aussi.
- Ruff la porte sous le code `C901`, inactive par défaut, réglée par `max-complexity`.

Aucune des quatre mesures n'a de **seuil universel** : un seuil posé sans avoir mesuré le dépôt est une **opinion** déguisée en norme.
<div class="glossaire"><strong>Ruff</strong> : linter et formateur Python, qui remplace Flake8 et Black réunis.</div>

<!--
Le formateur tape la fonction dans l'IDE et fait compter le chemin à la main, comparaison par comparaison, avant d'annoncer le résultat.
Il fait remarquer qu'un seul and suffit à faire monter le nombre, et demande combien de chemins restent si l'on ajoute un cas en début de plage.
Le piège est de croire que le chiffre juge le code : il ne fait que compter, et le seuil reste une décision d'équipe, prise une fois et écrite.
-->

---

## IX. Ce qu'aucun indicateur ne lit

- Le nom : des fonctions `traiter`, `gerer`, `donnees` passent tous les seuils.
- L'intention : deux fonctions opposées, de même taille, sont notées pareil.
- Un dépôt bien noté peut rester **illisible**, et c'est le cas **ordinaire**, pas l'exception.

---

## X. Le test qui ne vérifie rien

```python
def test_chevauchement_verifie_par_lui_meme():
    resultat = chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B)
    assert resultat == chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B)
```

- L'assertion est vraie par construction, quelle que soit la valeur rendue.
- La ligne est donc exécutée, la fonction couverte, et le test ne peut **pas échouer**.

---

## XI. Le dépôt de réservation de salles

![Les routeurs passent par la session de app/db, les modèles décrivent ce que l'un et l'autre manipulent](assets/deck/m5c01-couches.svg)

- Une salle porte un nom et une capacité.
- Une réservation désigne une salle, un début, une fin, un demandeur et un effectif.
- Six routes sans préfixe, une seule enveloppe de refus `{code, message}`.

---

## XII. Chaque dossier, une responsabilité

| Dossier | Responsabilité | Ce qu'il ne fait pas |
| --- | --- | --- |
| `app/routers/` | exposer des routes HTTP | écrire une requête, lire l'environnement |
| `app/models/` | décrire les tables et les schémas | ouvrir une session, connaître une route |
| `app/db/` | fournir un moteur et une session | porter une règle métier |
| `app/conf/` | lire la configuration | décider quoi faire d'une base absente |

Un routeur expose, un modèle décrit, une session fournit, une configuration lit.
<div class="glossaire"><strong>HTTP</strong> : HyperText Transfer Protocol, protocole de requête et de réponse sans état où une méthode dit l'intention.</div>

---

## XIII. Deux tests de fumée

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

- Ce qu'ils prouvent : l'application s'assemble, le routeur répond, la base écrit.

<!--
Le formateur exécute les deux tests devant le groupe, verts du premier coup, puis demande lequel des deux contrôle une règle métier.
La réponse est aucun, et c'est le sujet de la diapositive : ce qui est prouvé, c'est que l'application s'assemble.
Faire chercher au groupe la requête qui ferait sortir un 409, et laisser la question ouverte jusqu'au chapitre suivant.
Le piège est de lire une suite verte comme une garantie de justesse.
-->

---

## XIV. Ce qu'aucun des deux ne prouve

![Les deux tests couvrent le chemin nominal, aucun des refus métier n'est exercé](assets/deck/m5c01-tests-fumee.svg)

- Une règle qui ne se déclenche jamais laisse la suite verte.
- Non conforme ne veut pas dire mauvais : le dépôt est propre, court, lisible.
- Ce qui manque ne s'ajoute pas **en réécrivant**, mais **en déposant des contrôles autour**.

---

## XV. Une route qui attrape tout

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

- Le dernier `except` **avale** ce que le précédent n'a pas su nommer.
- Le refus légitime sort en 500, indiscernable d'une panne du serveur.

<!--
Le formateur lit la route à voix haute et demande ce que fait le dernier except, puis laisse le groupe chercher.
Il provoque un refus métier et laisse le groupe chercher pourquoi le client reçoit une erreur de serveur.
Demander quel code le client doit recevoir et qui doit le décider, la route ou le service.
Le piège est l'ordre des blocs : un except Exception placé plus haut avale tout ce que les suivants auraient nommé.
-->

---

## XVI. Une couche qui recopie la suivante

```python
@staticmethod
def get_all(limit: int, session: Session):
    return repository.get_all(limit=limit, session=session)


@staticmethod
def get_by_id(id: int, session: Session):
    return repository.get_by_id(id=id, session=session)
```

- Elle ne décide rien, ne valide rien, ne traduit rien : elle **recopie** la ligne suivante.
- Un champ ajouté se change dans trois fichiers, une erreur se relit à trois endroits.

<!--
Montrer les deux méthodes côte à côte et demander ce qu'elles décident : la réponse attendue est rien, elles transmettent.
Faire compter au groupe les fichiers à toucher pour ajouter un champ, puis demander ce que la couche apporte si elle ne traduit ni ne valide.
Le piège est de la garder par habitude d'architecture : une couche sans décision coûte une relecture à chaque évolution.
-->

---

## XVII. Un nom qui masque

```python
from ..services import ClientService as service

def get_client_by_id(client_id: int, session: Session = Depends(get_session)):
    client = service.get_by_id(id=client_id, session=session)
    if not client:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND,
                            detail=f"Client with ID {client_id} not found")
    return client
```

- L'alias fait passer une classe pour un objet.
- `id` masque la fonction native, d'où le `client_id` écrit à côté pour se faire comprendre.
- `if not client` teste la **vacuité** là où le code veut dire que la ligne n'existe pas.

<!--
Le formateur lit la ligne d'alias et demande ce que désigne service : le groupe répond souvent une instance, alors que c'est une classe.
Faire chercher au groupe l'appel qui, sur la même ligne, emploie un nom identique à celui de la classe.
Demander ce que teste if not client, et en quoi cela diffère d'une absence de ligne en base.
Le piège est silencieux : le code fonctionne, seule la lecture coûte, et elle coûte à chaque passage.
-->

---

## XVIII. La longueur ne tranche rien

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

- Ce qui pèse ici n'est pas la longueur : la fonction fait cinq choses.
- Ce qui pèse est le **nombre de choses** qu'elle fait, pas le **nombre de lignes**.
- `session.add` est redondant : l'objet est déjà rattaché à la session.

<!--
Le formateur fait compter les lignes, puis les choses faites, et les deux nombres ne racontent pas la même histoire.
Il fait relire les deux commentaires anglais, qui répètent le code au lieu de dire pourquoi.
Demander au groupe de nommer les cinq responsabilités, puis ce qu'apporte session.add alors que l'objet est déjà rattaché.
Le piège est de couper la fonction en deux pour faire tomber le compte de lignes, ce qui ne retire aucune responsabilité.
-->

---

## XIX. La revue qui rate l'essentiel

> Le style n'est **pas un défaut**. Une revue qui ne rend que des remarques de forme n'a pas trouvé de défaut : elle **n'en a pas cherché**.

- L'œil juge d'abord la forme, qu'il sait juger sans contexte.
- Un `except Exception` passe inaperçu dans le diff, jusqu'à la réclamation.

---

## XX. Cinq questions, dans cet ordre

![Les cinq questions s'enchaînent, du message au hors-fichier, la forme venant en dernier](assets/deck/m5c01-cinq-questions.svg)

- Une convention écrite n'a pas à être relue à chaque revue.
- Un outil la vérifie plus vite et plus régulièrement qu'un humain.

---

## XXI. Une remarque exploitable

- Ce que je vois, et où : sans lui, c'est une opinion.
- Ce que cela produit : sans lui, la remarque paraît gratuite.
- Ce que je propose : sans lui, le travail reste à celui qui l'a déjà fait.

On commente le **code**, jamais la **personne**, et on pose une question quand on n'est pas certain.

---

## XXII. Trois issues, pas quatre

- On approuve.
- On approuve sous réserve d'un point nommé.
- On refuse en disant ce qui manque.

Un "à discuter" sans destinataire est une revue qui **n'a pas eu lieu**.

---

## XXIII. Une convention de commit, pas une police

```text
<type>[portée]: <description>

[corps facultatif]

[pieds facultatifs]
```

- Conventional Commits 1.0.0 n'impose que `feat` et `fix`.
- La liste qui circule vient d'une **configuration** inspirée d'Angular, pas du **texte**.
- Une rupture se signale d'un `!` avant les deux-points, ou d'un pied `BREAKING CHANGE:`.

---

## XXIV. Le type relie le message au numéro de version

| Type | Usage | Effet sur la version |
| --- | --- | --- |
| `fix` | une correction de comportement | un correctif |
| `feat` | une fonctionnalité ajoutée | une mineure |
| `!` ou `BREAKING CHANGE` | une rupture de compatibilité | une majeure |

Un `fix` qui ajoute une fonctionnalité **décale le numéro** et trompe le lecteur du journal des changements.

---

## XXV. Un message qui dit pourquoi

- Le sujet dit ce qui change, le corps dit **pourquoi** : c'est lui qui **manque partout**.
- Trois lignes suffisent : la situation d'avant, la décision, ce qui a été écarté.

Un commit lisible se relit seul, se comprend sans ouvrir le diff, et reste vrai dans un an.

---

## XXVI. Un commit, un sujet

- Un commit qui traite deux sujets oblige à choisir un **type faux** pour l'un des deux.
- La spécification le dit elle-même : deux types, deux commits.

---

<!-- _class: exercise -->

## XXVII. Exercices du chapitre 01

Énoncés et corrigés : [exercices 1 et 2](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/01-qualite-code.md#01-exercices).

- 1\. Classer six remarques de revue : famille, ce qui la clôt, ce qu'on répond.
- 2\. Trois diffs, trois messages : dire ce que la dette a coûté et quand on repaie.

---

<!-- _class: intercalaire -->
<!-- header: "02 - Typage statique avec Python" -->
<!-- _header: "" -->

# 02 - Typage statique avec Python




---

## I. L'interpréteur range l'annotation, il ne la vérifie pas

```python
salle_id: str = 12          # aucune erreur : 12 reste un entier


def nom_affiche(nom: str) -> str:
    return nom


nom_affiche(None)           # rend None, sans lever quoi que ce soit
```

- L'annotation est rangée dans `__annotations__`, évaluée à la définition.
- Aucune valeur n'est convertie, aucune n'est refusée.
- Le type appartient à la **valeur**, pas à la **variable**.

<!--
Le formateur exécute le fichier tel quel, sans erreur, alors qu'une chaîne attendue porte un entier.
Il fait afficher __annotations__ pour montrer que la valeur y est rangée et que rien ne la contrôle à l'exécution.
Demander au groupe ce que produit l'appel avec une valeur absente, et quel programme lirait cette annotation.
Le piège est de conclure que l'annotation ne sert à rien : c'est un autre programme qui la lit, et c'est la diapositive suivante.
-->

---

## II. Deux programmes lisent la même annotation

![Le vérificateur compare le code à ses annotations avant l'exécution, l'interpréteur range l'annotation et n'en fait rien](assets/deck/m5c02-deux-lecteurs.svg)

- L'éditeur l'affiche, Pydantic bâtit ses validations dessus : l'engagement n'est pas vide.
- Une annotation fausse agit quand même, ailleurs et plus tard.
- Le vérificateur lit le code sans l'exécuter et compare chaque usage au type déclaré.
<div class="glossaire"><strong>Pydantic</strong> : bibliothèque qui valide et sérialise à partir des annotations de type.</div>

---

## III. Ce qu'il compare, et ce qu'il ne compare pas

| Question posée au code | Le vérificateur | À l'exécution |
| --- | --- | --- |
| La fonction peut-elle rendre autre chose ? | oui, sur le chemin qu'il lit | seulement si ce chemin est pris |
| Cette valeur peut-elle être absente ici ? | oui, et il le dit | seulement quand elle l'est |
| Cette valeur est-elle dans les bornes ? | non, jamais | oui, si le code le vérifie |

Aucune annotation ne dit qu'une capacité est positive, qu'une fin suit un début.

---

## IV. Où une annotation rapporte

- Typer un dépôt entier d'un coup n'est ni utile ni tenable.
- Une valeur entre dans une fonction, en **sort** : c'est là qu'un désaccord coûte.
- Une valeur traverse deux couches : service, route, modèle.
- Variables locales et boucles s'infèrent toutes seules.

---

## V. Une signature complète dit ce qu'elle rend

```python
# app/services/reservations.py
from collections.abc import Sequence

from sqlmodel import Session

from app.models.reservation import Reservation
from app.models.salle import Salle


def capacite_restante(salle: Salle, reservations: Sequence[Reservation]) -> int:
    return salle.capacite - sum(r.effectif for r in reservations)


def trouver(reservation_id: int, session: Session) -> Reservation | None:
    return session.get(Reservation, reservation_id)
```

- Le retour est le plus souvent **oublié**, et c'est lui qui **attrape les défauts**.
- `trouver` rend `Reservation | None` : `session.get` rend `None` si la ligne manque.

<!--
Le formateur tape la signature et s'arrête sur le retour, en demandant ce que le groupe aurait écrit spontanément : presque toujours int.
Faire constater que trouver rend Reservation | None, et que session.get rend None sur une ligne absente.
Demander quelle ligne casse chez l'appelant si le retour annoncé est faux.
Le piège est l'oubli du retour : il laisse le vérificateur muet et l'appelant exposé, et c'est l'erreur la plus fréquente de la conversion d'un dépôt.
-->

---

## VI. `-> None` ne s'oublie pas

```python
# app/services/reservations.py
def annuler(reservation: Reservation, session: Session) -> None:
    session.delete(reservation)
    session.commit()
```

- `annuler` rend `None` parce que son corps ne rend rien.
- L'écrire le dit ; l'oublier laisse croire à un retour.
- `annuler(...).id` devient une erreur avant l'exécution, pas en production.

---

## VII. `Sequence` en paramètre, un type concret en retour

| Endroit | Écriture | Ce que ça change |
| --- | --- | --- |
| Paramètre | `Sequence[Reservation]` | accepte liste et tuple, interdit de modifier |
| Retour | `list[Reservation]` | l'appelant sait ce qu'il manipule |

- `Any` n'est pas neutre : il suspend le contrôle ici et sur tout ce qui en dépend.
- Aucune fonction de ce socle n'a besoin d'un `TypeVar` : chacune porte un type précis.

---

## VIII. Un message, une forme qui ne change pas

```text
app/services/reservations.py:57: error: Item "None" of "Reservation | None" has no attribute "demandeur"  [union-attr]
app/services/reservations.py:63: error: Missing return statement  [return]
app/services/reservations.py:74: error: Need type annotation for "conflits"  [var-annotated]
```

- Toujours le même ordre : chemin, ligne, niveau, texte, code entre crochets.
- Une ligne `note:` peut suivre pour préciser ou proposer une direction.

---

## IX. Le lire du code d'erreur vers le code source

![Un message de vérificateur se lit en quatre parties, du chemin au code entre crochets qui nomme la famille et donc la cause](assets/deck/m5c02-anatomie-message.svg)

- Le lire jusqu'au mot correctif empile les `cast` et les `assert`.
- Le vérificateur dit **où la contradiction se voit**, jamais **où elle naît**.

---

## X. Le code entre crochets sert trois fois

- Chercher la documentation de la famille, pas du message.
- Taire un message précis : `# type: ignore[union-attr]`.
- Désactiver une famille entière dans la configuration.
- Nu, un `# type: ignore` masque aussi les erreurs suivantes.

---

## XI. Le lancer, et ce qu'il laisse dehors

```bash
python -m mypy app
```

- Le périmètre se choisit : ce qui reste dehors n'est pas examiné.
- Sans annotation, une fonction passe ; `--disallow-untyped-defs` la refuse.
- Sans les types d'une bibliothèque, l'import est déclaré manquant, le contrôle continue.
<div class="glossaire"><strong>mypy</strong> : vérificateur de types statiques : il lit les annotations et refuse ce qui ne tient pas.</div>

---

## XII. Une collection se type par son contenu

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Écriture | Ce qu'elle dit | Ce qu'on oublie |
| --- | --- | --- |
| `list[str]` | une liste de chaînes | qu'elle peut être vide |
| `dict[str, int]` | des clés et des valeurs typées | que la clé peut manquer |
| `tuple[int, str]` | deux positions, dans cet ordre | qu'un tuple variable se type `tuple[int, ...]` |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Écriture | Ce qu'elle dit | Ce qu'on oublie |
| --- | --- | --- |
| `set[str]` | un ensemble de chaînes | qu'il perd l'ordre et les doublons |
| `Sequence[str]` | de quoi itérer et indexer | qu'on ne peut plus ajouter |

</div>

</div>

- Depuis 3.10 on écrit `str | None` au lieu de `Optional[str]`, depuis 3.9 `list[str]`.
- Le socle est en 3.12 : la forme courte est celle qu'on écrit.

---

## XIII. L'absence se déclare, `assert` la cache

```python
# app/services/reservations.py
def demandeur_de(reservation_id: int, session: Session) -> str:
    reservation = session.get(Reservation, reservation_id)
    if reservation is None:
        raise LookupError(f"reservation {reservation_id} inconnue")
    return reservation.demandeur
```

- `dict.get` et la lecture en base rendent `X | None` : le vérificateur exige le cas.
- `assert reservation is not None` fait **taire** le message et **laisse la panne**.
- Une réservation inconnue est un cas d'usage, pas une hypothèse.
- `LookupError` n'est pas une réponse HTTP : la traduction s'écrit dans la route.

<!--
Le formateur remplace le raise par un assert sous les yeux du groupe : le message du vérificateur disparaît, la panne reste.
Il fait lancer le code avec python -O pour montrer que l'assert disparaît alors entièrement à l'exécution.
Demander ce qu'un appelant reçoit aujourd'hui quand l'identifiant n'existe pas, et où cette absence devient une réponse.
Le piège est la traduction : LookupError ne sort pas telle quelle, c'est la route qui la nomme en refus.
-->

---

## XIV. Quand `str` accepte tout, même une faute de frappe

```python
from typing import Literal, TypedDict

CodeErreur = Literal["salle_deja_connue", "salle_indisponible", "capacite_depassee", "annulation_tardive"]


class CorpsErreur(TypedDict):
    code: CodeErreur
    message: str


def enveloppe(code: CodeErreur, message: str) -> CorpsErreur:
    return {"code": code, "message": message}
```

- Appelée avec `"salle_indisponnible"`, la fonction est refusée avant l'exécution.

<!--
Le formateur introduit volontairement une faute de frappe dans le code d'erreur et fait tourner le vérificateur devant le groupe.
Le message nomme l'argument fautif puis les quatre valeurs admises : c'est la démonstration la plus parlante du chapitre.
Demander ce que coûterait la même faute sans Literal, et à quel moment elle apparaîtrait.
Le piège est de croire que la liste se met à jour seule quand un code est ajouté au service : c'est un oubli de maintenance, pas une erreur de syntaxe.
-->

---

## XV. Ce qu'ils ferment, ce qu'ils ne ferment pas

| Type | Il refuse | Sa limite |
| --- | --- | --- |
| `Literal` | une valeur hors de la liste | la liste vit dans le code |
| `TypedDict` | une clé de trop ou de moins | rien n'est vérifié à l'exécution |

- Le message nomme l'argument fautif, puis les quatre valeurs admises.
- Une liste de codes venue d'une configuration reste `str`, validée à l'exécution.

---

## XVI. Trois causes, trois correctifs

| Message | La cause | Le correctif utile |
| --- | --- | --- |
| `union-attr` | une absence oubliée | traiter le cas manquant |
| `return` | un retour implicite sur une branche | rendre dans tous les cas |
| `var-annotated` | un type trop large | typer la collection vide |

- Le message `return` apparaît presque toujours après l'ajout du type de retour.
- La troisième cause est silencieuse : le contrôle passe, le code est faux.

---

## XVII. Un périmètre qui progresse

![L'ordre de conversion va des services aux tests, et chaque paquet converti retire une exception jusqu'au défaut strict](assets/deck/m5c02-perimetre.svg)

- Un dépôt qui produit soudain trois cents erreurs se contourne, et le contrôle meurt.
- L'ordre suit la **valeur** du code, non son **volume**.
- Les services d'abord : fonctions presque pures, leurs règles métier se confrontent.

---

## XVIII. Le progrès se mesure, il ne se raconte pas

- Deux nombres : le compte d'erreurs, le compte de fonctions non annotées.
- Un module converti ne revient pas en arrière : il entre dans la configuration.
- On annote les **bords**, pas les variables locales : signatures et structures.

---

## XIX. Une configuration qui échoue au bon endroit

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

- `pyproject.toml` ne porte que des tables `[tool.*]` ; les dépendances restent ailleurs.
- mypy est retenu : plus lent que pyright, mais sa configuration est déjà écrite.

<!--
Le formateur lance le vérificateur sur le projet tel qu'il est, ajoute le bloc overrides, puis relance : le compte change sous les yeux du groupe.
Il fait lire le commentaire posé au-dessus de l'exception et demande ce qui la fera disparaître.
Question à poser : que se passe-t-il si le motif de l'overrides est plus large que le paquet visé ?
Le piège est l'inversion : une exception posée sur tout le dépôt protège le code ancien et laisse passer le neuf.
-->

---

## XX. Chaque ligne porte une décision

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Clé | Ce qu'elle décide |
| --- | --- |
| `python_version` | la version de référence, pas celle du poste |
| `files` | le périmètre examiné |
| `disallow_untyped_defs` | une fonction non annotée devient une erreur |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Clé | Ce qu'elle décide |
| --- | --- |
| `ignore_missing_imports` | un angle mort assumé sur les bibliothèques |
| `plugins` | le greffon Pydantic, sans lequel les modèles sont flous |

</div>

</div>

- `strict = false` écarte les contrôles bruyants, `warn_return_any` en tête.

---

## XXI. Une exception porte sa sortie

- Un `overrides` nomme un paquet précis, jamais une expression large.
- Il dit pourquoi il existe et ce qui le fera disparaître.
- L'inverse **protège le passé** et **laisse passer le neuf** : l'erreur la plus fréquente.

> Une exception sans sortie est une dette que personne ne rembourse.

---

## XXII. Ce qui entre dans le programme n'a pas de type

![Des octets au modèle Pydantic puis au service : le vérificateur ne voit rien avant le modèle, c'est Pydantic qui refuse](assets/deck/m5c02-frontiere-reseau.svg)

- L'annotation décrit ce que le programme **attend**, jamais ce qu'il **reçoit**.
- Un client peut envoyer une chaîne là où un entier est attendu.

---

## XXIII. Le seul `cast` défendable

```python
from typing import cast

from app.models.reservation import ReservationCreate

CACHE: dict[str, object] = {}       # alimenté uniquement par une validation réussie


def relire(cle: str) -> ReservationCreate:
    charge = CACHE[cle]
    return cast(ReservationCreate, charge)
```

- Le `cast` ne vaut que là où la vérification a eu lieu, et le commentaire dit où.
- Il ne convertit rien : il déclare, et déplace la responsabilité sur qui l'écrit.
- `ReservationCreate.model_validate(donnees)` valide, lui, et rend un objet conforme.

<!--
Le formateur montre le cache typé object, puis le cast qui le ramène au modèle, et demande qui contrôle le type, et à quel moment.
La réponse est dans le commentaire, pas dans le code, et c'est précisément ce qui rend ce cast défendable.
Demander ce qui se passerait si l'objet rangé dans le cache était d'un autre type : rien ne le signalerait à cet endroit.
Le piège est de le poser partout pour faire taire le vérificateur, ce qui rend les vraies contradictions invisibles.
-->

---

## XXIV. Le type juste, la valeur fausse

- Un effectif entier peut dépasser la capacité de la salle : **le type est bon**.
- Une salle déjà prise sur la même plage a de bons types et viole la règle.
- Le code métier tranche : `capacite_depassee`, `salle_indisponible`.

---

## XXV. Trois pannes qui passent un contrôle vert

- Une règle de valeur que le type ne sait pas exprimer : une capacité positive.
- Un état partagé qui change entre la lecture et l'écriture.
- Une dépendance dont le type est juste et le comportement faux.

---

## XXVI. La frontière du cadre

| On n'annote pas | On annote |
| --- | --- |
| le corps brut de la requête | la signature des fonctions de service |
| les champs d'un modèle, déjà annotés | le type de retour des routes, lu par FastAPI |
| `Session`, `Request`, `BackgroundTasks` | les structures qui traversent des couches |

- Annoter par-dessus ne vérifie rien de plus et duplique la règle à deux endroits.
<div class="glossaire"><strong>FastAPI</strong> : cadre d'API web pour Python, bâti sur Starlette et Pydantic.</div>

---

<!-- _class: exercise -->

## XXVII. Exercices du chapitre 02

Énoncés et corrigés : [exercices 3 à 5](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/02-typage.md#02-exercices).

- 3\. Annoter cinq signatures, dont les retours.
- 4\. Trois erreurs de vérificateur, trois causes à nommer.
- 5\. Échouer sur le code neuf : régler le périmètre pour protéger le code de demain.

---

<!-- _class: intercalaire -->
<!-- header: "03 - Lint et formatage avec Ruff" -->
<!-- _header: "" -->

# 03 - Lint et formatage avec Ruff




---

## I. Deux gestes, deux effets

![Le lint lit le fichier et rend des reproches ; le formateur réécrit le fichier et ne dit rien quand tout va bien](assets/deck/m5c03-deux-gestes.svg)

- `ruff check` énumère ce qui cloche et laisse les fichiers intacts.
- `ruff format` réécrit et ne rend rien.
- Un linter **demande une décision**, un formateur **la prend pour vous**.

---

## II. Le code de sortie, seule chose qu'un pipeline regarde

| Code | Signification |
| --- | --- |
| 0 | aucune alerte, ou toutes corrigées automatiquement |
| 1 | des alertes subsistent |
| 2 | configuration ou options invalides, ou arrêt sur une erreur interne |

- Une alerte est un fait sur le code, une configuration invalide un fait sur le contrôle.
- Confondre les deux apprend à ses lecteurs à ignorer le rouge.

---

## III. Formater d'abord, discuter ensuite

![Sur le fichier de l'exercice 7, le formateur seul fait tomber les alertes de trente à vingt-sept](assets/deck/m5c03-ordre-des-gestes.svg)

- Ce qu'il supprime : un espace avant une parenthèse, des blancs en fin de ligne, un dictionnaire coupé en une clé par ligne.
- Lancer le lint **d'abord**, c'est discuter de lignes que le formateur aurait réécrites.

---

## IV. Une exception se justifie, ou se retire

```toml
[tool.ruff.lint]
ignore = [
    "B008",   # Depends() dans une valeur par defaut : FastAPI la lit
    "N805",   # cls dans les validators Pydantic
    "N818",   # ErreurMetier : nom français assumé, la règle exige un suffixe Error
    "UP046",  # Generic[T] impose par Pydantic v2
]
```

- `B008` se déclenche sur `def lire(session: Session = Depends(get_session))` : l'exception est juste.
- `N818` se déclenche : `ErreurMetier` ne finit pas par `Error`.
- Le nom français s'assume : la raison s'écrit comme un choix, sur la ligne.
- `N805` désigne une règle qui ne peut pas se déclencher : une méthode de classe relève de `N804`.

> Une exception s'écrit avec sa raison, sur sa ligne, puis se mesure : retirez-la et regardez ce qui sort.

<!--
Le formateur lit les quatre exceptions une par une et demande, pour chacune, la ligne de code qui la déclenche.
Laisser le groupe chercher laquelle des quatre ne protège rien ici, au lieu de la nommer.
Faire remarquer que la raison est écrite sur la même ligne que le code, et non dans un ticket ou un journal de décisions.
Le piège est l'exception recopiée d'un autre projet, qui ne protège rien ici et donne l'illusion d'une configuration réfléchie.
-->

---

## V. Un outil qui en remplace plusieurs

Ruff réimplémente en Rust plus de neuf cents règles, reprises de Flake8, d'isort, de pydocstyle et de pyupgrade.

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Préfixe | Origine | Ce qu'elle attrape sur le socle |
| --- | --- | --- |
| `F` | Pyflakes | un import inutilisé, un nom employé sans être défini |
| `E`, `W` | pycodestyle | une ligne trop longue, un blanc en fin de ligne, `== None` |
| `I` | isort | un bloc d'imports mal trié ou mal groupé |
| `N` | pep8-naming | une classe en minuscules, un argument en majuscules |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Préfixe | Origine | Ce qu'elle attrape sur le socle |
| --- | --- | --- |
| `UP` | pyupgrade | `List` au lieu de `list`, le format `%` |
| `B` | flake8-bugbear | une valeur par défaut mutable, un `raise` sans `from` |
| `ERA` | eradicate | du code laissé en commentaire |

</div>

</div>

- La lettre d'un code dit sa **provenance**, pas sa **gravité**.

---

## VI. Ce que Ruff ne fait pas

- Il ne vérifie pas les types : une annotation fausse le laisse muet.
- Il ne lit pas les versions installées.
- Il ne comprend pas l'intention : sur une fonction dont le nom ment, rien.
- `F401` et `E501` sortent ensemble : l'un empêche de comprendre, l'autre se corrige seul.

---

## VII. Le jeu par défaut n'est pas vide

- `F`, `E`, `B`, `UP` et `RUF` sont actifs sans un mot de configuration.
- La composition grandit au fil des versions : la règle ajoutée demain arrive sans préavis.
- Écrire `select` rend le jeu explicite.

---

## VIII. Un ensemble tenable, sauf les docstrings

- Les huit familles du socle forment un ensemble tenable pour ce code.
- `D`, reprise de pydocstyle, vérifie la présence et la forme, pas la véracité.
- L'activer impose de choisir entre `D203` et `D211`.

---

## IX. select = ["ALL"] n'est pas une réponse

- Il active les règles **instables** et celles qui **se contredisent**.
- Chaque mise à jour en ajoute : le dépôt échoue un matin pour une règle que personne n'a lue.

---

## X. Le bruit est la monnaie de l'attention

- Une règle qu'on ne peut satisfaire finit en `noqa` ; un fichier semé de `noqa` ne se relit plus.
- `S` penche vers le faux positif : `S101` signale tout `assert`, absurde dans un test.
- Un contrôle de sécurité se décide famille par famille, et ne remplace pas un audit.

---

## XI. Un remplacement de Black, une surface minuscule

- Sur un dépôt déjà formaté par Black, plus de 99,9 pour cent des lignes sortent identiques.
- Quatre réglages seulement, dont la largeur, écrite une fois pour le linter et le formateur.
- Un formateur qui laisse choisir devient un sujet de revue.

---

## XII. Formater supprime une discussion, pas un défaut

- Il ne rend pas le code juste : il rend les différences **lisibles**.
- La moitié des remarques de revue portent sur des espaces.
- La docstring échappe à la réécriture, sauf les exemples de code, si l'option est activée.

---

## XIII. Deux commits, pas un

- Une première passe touche presque tous les fichiers : mêlée à une correction, le diff ne se relit plus.
- Un commit de mise en forme, puis un commit de correction : `git blame` reste utilisable.
- `ruff format --diff` montre avant d'écrire ce que le formateur changerait.

---

## XIV. Lire un pyproject.toml de référence

La configuration que porte le socle, écrite pour Python 3.12 et un code rangé sous `app/`.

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

<!--
Le formateur lit le fichier de haut en bas et s'arrête sur select puis ignore, en demandant dans quel ordre ils s'appliquent.
Il fait chercher au groupe la famille absente de select mais citée dans la section des exceptions par fichiers.
Question à poser : ce fichier couvre-t-il les fichiers de tests, et par quelle ligne ?
Le piège est de recopier le bloc sans vérifier que chaque code cité appartient à une famille réellement active.
-->

---

## XV. select puis ignore

- `select` puis `ignore` se lisent dans cet ordre : huit familles actives, quatre codes retirés.
- Un `ignore` qui porte sur une famille absente de `select` ne fait rien.
- Le fichier ne porte que des tables `[tool.*]` : la configuration d'un côté, le projet de l'autre.

---

## XVI. Deux pièges de la configuration recopiée

- `per-file-ignores` cite `S101` : sans la famille `S`, il ne protège rien.
- `target-version` décide des modernisations : sur `py312`, `UP046` réclame la syntaxe de 3.12.

---

## XVII. Un seul fichier, à la racine

![La configuration de la racine couvre le dépôt ; un second pyproject.toml dans un sous-dossier l'emporte pour ses fichiers et rien ne le signale](assets/deck/m5c03-config-racine.svg)

- Toutes les commandes lancées depuis ce dossier en héritent.
- Ruff remonte aussi les `pyproject.toml` parents, le plus proche l'emportant.
- Deux fichiers, deux comportements, et le second ne se voit pas.

---

## XVIII. Dire à l'outil ce qui appartient au projet

```toml
[tool.ruff.lint.isort]
known-first-party = ["app"]
```

- Sans cette ligne, `from app.models import Reservation` se range dans le même bloc que `requests`.
- L'outil ne peut pas deviner que `app` est le code du projet.
- Avec elle, `app` ouvre son propre bloc : le classement dit ce qui appartient au projet.

---

## XIX. Quatre formes de silence, et leur portée

| Forme | Portée | Quand elle se défend |
| --- | --- | --- |
| `# noqa: F401` | la ligne, pour le code cité | faux positif connu |
| `# noqa` | la ligne, toutes règles | presque jamais |
| `# ruff: ignore[B008]` | la ligne logique, au-dessus | signature trop longue |
| `# ruff: file-ignore[F401]` | le fichier entier | module de réexport |

- Corriger d'abord, puis un `noqa` avec son code et sa raison.
- Une exception de configuration ensuite, jamais un silence sans code.
- Une forme **étroite** coûte une ligne et se relit ; une forme **large** coûte une relecture entière.

---

## XX. Le `noqa` oublié ment deux fois

- Il ne protège plus rien, et il cache la prochaine alerte du même code.
- `RUF100` le signale, `--fix` le retire, `--extend-select RUF100` l'ajoute à une campagne.
- `F821` ne signale pas un style : un nom indéfini ne s'exécute pas, et aucune exception ne devrait le couvrir.

---

## XXI. Le `noqa` qui ne dit rien

- Sans code, il couvre toutes les règles de sa ligne, même celles qui n'existaient pas encore.
- Trois questions le précèdent : quelle règle, pourquoi ce code est correct, qu'est-ce qui supprimerait le besoin.
- Un `noqa` qui ne répond qu'à la première est une **dette déguisée en décision**.

---

<!-- _class: exercise -->

## XXII. Exercices du chapitre 03

Énoncés et corrigés : [exercices 6 à 8](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/03-lint-format.md#03-exercices).

- 6\. Justifier les exceptions d'une configuration, ligne par ligne.
- 7\. Assainir un fichier : formater, puis relire ce qui reste.
- 8\. Le message du linter : dire ce qu'il reproche et ce qu'il ignore.

---

<!-- _class: intercalaire -->
<!-- header: "04 - pre-commit et contrôles avant commit" -->
<!-- _header: "" -->

# 04 - pre-commit et contrôles avant commit



---

## I. Le commit est le dernier point de contrôle

![La chaîne d'une modification, du poste au déploiement, et la frontière où la garantie change de camp](assets/deck/m5c04-frontiere.svg)

- Un défaut trouvé pendant l'écriture coûte une correction ; après livraison, une analyse.
- Ce que le hook refuse n'entre pas dans l'historique, et ne se discute plus en revue.
- Ce qu'il laisse passer, la CI le reprend : elle ne connaît ni le cache ni le poste.
<div class="glossaire"><strong>CI</strong> : Continuous Integration, intégration continue : les contrôles s'exécutent à chaque poussée.</div>

---

## II. Ce que le hook regarde : l'index

- Git lance `.git/hooks/pre-commit` juste avant de créer le commit.
- Un code de sortie non nul, et le commit n'a pas lieu.
- Il ne contrôle que le contenu indexé, jamais le fichier à moitié fini.
- Le reste du répertoire est mis de côté le temps de la passe.

---

## III. Quatre limites, et la plus importante

| Limite | Ce qu'il faut en conclure |
| --- | --- |
| `.git/hooks/` n'est pas versionné | aucun hook avant `pre-commit install` |
| `--no-verify` et `SKIP` | le contournement ne laisse aucune trace |
| aucun test n'y tourne | rien sur la justesse du code |
| pas de crochet serveur, GitHub n'en donne pas la main | un hook local qui prévient, une CI qui tranche |

Un contrôle qui n'existe que sur votre machine est **une habitude, pas un contrôle d'équipe**.

---

## IV. Ce que la revue y gagne

- Ce que le hook attrape ne se discute plus en revue.
- Une espace en fin de ligne n'est pas un sujet de relecture.
- L'attention va là où un outil ne voit rien : une règle métier, un nom de champ.

---

## V. Un fichier, à la racine du dépôt

![Trois niveaux : le fichier, une entrée par dépôt de hooks, puis la liste des identifiants retenus](assets/deck/m5c04-anatomie.svg)

- Une chaîne montée à la main vit dans la mémoire de celui qui l'a montée.
- `.pre-commit-config.yaml` est la **seule description partageable** de ce qui est vérifié.
- Un relecteur y lit ce que le commit subit, avant de lire le code.

---

## VI. La configuration du socle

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
```

- `repo` et `rev` disent où le code se trouve, `id` lequel des hooks on veut.
- Un dépôt publie des dizaines de hooks : on ne déclare que ceux qu'on a décidés.
- Un dépôt `local` exécute une commande du projet : contrôle sans implémentation publiée.

<!--
Le formateur tape le fichier et lance la chaîne sur un dépôt neuf : les six hooks passent dans l'ordre écrit.
Il fait remarquer que chaque entrée nomme un dépôt et une révision, et demande ce que changerait un nom de branche à la place.
Question à poser : que se passe-t-il sur un poste qui n'a pas lancé l'installation ?
Le piège est de croire que le fichier suffit à protéger : sans installation, le contrôle n'existe pas sur la machine.
-->

---

## VII. Les clés d'un hook

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Clé | Ce qu'elle change |
| --- | --- |
| `args` | arguments ajoutés à la commande, par exemple `--fix` |
| `additional_dependencies` | paquets installés dans l'environnement du hook |
| `files`, `exclude` | restreignent le hook, par expression régulière sur le chemin |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Clé | Ce qu'elle change |
| --- | --- |
| `stages` | choisissent le crochet : `pre-commit`, `pre-push`, `manual` |
| `always_run` | exécute le hook même sans fichier correspondant |

</div>

</div>

Les mêmes clés existent au-dessus de `repos`, avec une portée qui vaut pour tout le fichier.

---

## VIII. Un vérificateur qui voit le projet

```yaml
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v2.4.1
    hooks:
      - id: mypy
        additional_dependencies:
          - pydantic>=2
          - sqlmodel
        stages: [pre-push]
```

- `additional_dependencies` installe des paquets dans l'environnement du hook.
- C'est ce qui fait voir les classes du projet au vérificateur de types.
- `stages: [pre-push]` sort un contrôle lent du commit.
- Sans `pre-commit install --hook-type pre-push`, ce hook **ne tourne jamais**.

<!--
Le formateur ajoute les deux dépendances et relance le hook : sans elles, le vérificateur ne voit pas les classes du projet.
Il fait lire la ligne de stages et demande pourquoi ce contrôle ne peut pas rester au commit.
Question à poser : quelle commande faut-il lancer pour que ce crochet existe sur le poste ?
Le piège est de déclarer pre-push sans installer ce crochet : le hook ne tourne alors jamais, et personne ne s'en aperçoit.
-->

---

## IX. `files` et `exclude`

- Des expressions régulières cherchées dans le chemin relatif, pas des motifs glob.
- Un point y vaut n'importe quel caractère ; `^` ancre le début du chemin.
- Un `exclude` de hook vaut pour ce hook ; à la racine, il vaut pour tout.

---

## X. Épingler, jamais suivre

- `rev` désigne la révision à laquelle le dépôt de hooks est cloné.
- `v6.0.0` **fige** un contenu ; un nom de branche **ne fige rien**.
- Deux postes installés à une semaine d'intervalle auraient deux chaînes.
- Mêmes fichiers, verdicts différents : la pire situation pour diagnostiquer.

---

## XI. Le coût d'une rev figée

- Une rev figée n'attrape pas les règles publiées après elle.
- Elle se paie d'une commande et d'un commit : `pre-commit autoupdate`.
- `--freeze` remplace l'étiquette par l'empreinte du commit.
- `mirrors-mypy` publie une étiquette par version de mypy.

---

## XII. La contrainte de vitesse

- Un hook s'exécute pendant qu'on attend.
- Quelques secondes agacent ; au-delà d'une dizaine, on cherche à passer à côté.
- Le calcul se fait sur la journée : c'est l'**interruption** qui use, pas la durée.
- Vingt secondes cinq fois par jour s'installent en réflexe de contournement.

---

## XIII. Sur un dépôt qui a déjà vécu

- Une chaîne installée telle quelle produit des centaines d'échecs le premier jour.
- Un échec qu'on n'a pas causé est un échec qu'on n'a pas envie de corriger.
- La chaîne sur le code neuf, l'ancien derrière un `exclude` explicite, et on resserre.

---

## XIV. Les six hooks du socle

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Hook | Ce qu'il fait | Effet |
| --- | --- | --- |
| `trailing-whitespace` | retire les espaces en fin de ligne | réécrit |
| `end-of-file-fixer` | garantit un seul retour à la ligne final | réécrit |
| `check-yaml` | vérifie qu'un YAML se lit | signale |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Hook | Ce qu'il fait | Effet |
| --- | --- | --- |
| `detect-private-key` | cherche un bloc de clé privée | signale |
| `ruff-check` | lint, avec `--fix` sur le corrigeable | réécrit ou signale |
| `ruff-format` | reformate | réécrit |

</div>

</div>

L'ordre **n'est pas décoratif** : les correcteurs instantanés, puis le lint, puis le formateur qui écrit en dernier.

---

## XV. Trois hooks voisins

| Hook | Ce qu'il attrape |
| --- | --- |
| `check-added-large-files` | un fichier au-delà de 500 kilooctets, par défaut |
| `check-merge-conflict` | un fichier qui porte encore `<<<<<<<` ou `=======` |
| `name-tests-test` | le fichier de test mal nommé, que pytest ignore |

Ces contrôles arrêtent des **oublis**, jamais une **erreur de logique**.
<div class="glossaire"><strong>pytest</strong> : outil de test Python : il découvre les fichiers test_*.py et exécute leurs fonctions.</div>

---

## XVI. Le leurre du secret

- `detect-private-key` reconnaît un bloc de clé privée par son en-tête.
- Il ne voit pas un jeton collé dans un fichier de configuration.

> Un secret poussé une fois est un secret **à remplacer**, pas à effacer.

---

## XVII. Ce qui reste, ce qui part en CI

| Contrôle | Où | Pourquoi |
| --- | --- | --- |
| forme, lint, format | au commit | le retour est immédiat |
| tests | en CI | demandent une base et du temps |
| image Docker | en CI | demandent un démon et des minutes |
| audit des dépendances | en CI | dépendent d'une base qui bouge |

Ce qui doit être **garanti** va en CI : un job ne se saute pas tout seul. Ce qui doit être **commode** reste local, où le retour est immédiat.

---

## XVIII. La même chaîne des deux côtés

```bash
pre-commit run --all-files
pre-commit run --from-ref origin/HEAD --to-ref HEAD
```

- La CI applique la configuration du dépôt, aux mêmes revs, sans réinstallation.
- Sans `~/.cache/pre-commit` conservé, les environnements se réinstallent à chaque passage.
- `--show-diff-on-failure` affiche la différence que les correcteurs auraient écrite.
- Deux chaînes ne divergent que si une rev a bougé : la cause se lit dans le fichier.

---

## XIX. Installer, puis passer une première fois

```bash
pre-commit install
pre-commit run --all-files
```

```text
pre-commit installed at .git/hooks/pre-commit
[INFO] Initializing environment for https://github.com/pre-commit/pre-commit-hooks.
[INFO] Once installed this environment will be reused.
```

- Ce que la commande écrit n'est pas versionné : la ligne figure au Readme du projet.
- Un collègue qui clone sans la lancer travaille sans contrôle, sans aucun signal.

---

## XX. Quatre gestes autour de l'installation

| Commande | Ce qu'elle fait |
| --- | --- |
| `install --install-hooks` | le script et les environnements d'un coup |
| `install-hooks` | les environnements seuls, pour une machine de CI |
| `uninstall` | retire le déclencheur, garde le fichier |
| `clean`, `gc` | vide un cache corrompu, retire les dépôts inutiles |

Les environnements vivent dans `~/.cache/pre-commit`, déplaçables par `PRE_COMMIT_HOME`.

---

## XXI. Le premier passage révèle la dette

- Le premier passage sur tout le dépôt est le plus lent : il installe les environnements.
- Il révèle d'un coup la dette de forme accumulée avant la chaîne.
- Elle mérite un commit à elle seule : `style: passer la chaîne sur le dépôt entier`.
- Le second passage ne rend que des `Passed` : c'est le point de départ.

```text
trim trailing whitespace.................................................Passed
fix end of files.........................................................Passed
check yaml...............................................................Passed
detect private key.......................................................Passed
ruff check...............................................................Passed
ruff format..............................................................Passed
```

<!--
Le formateur lance les contrôles sur l'ensemble du dépôt et laisse la sortie défiler : c'est souvent long, et c'est le seul moment où la dette de forme se voit d'un coup.
Il fait comparer le premier passage et le second, et demande au groupe pourquoi le second est presque silencieux.
Question à poser : dans quel commit cette passe doit-elle partir, et pourquoi pas avec la correction en cours ?
Le piège est de mêler cette passe à une correction : le diff devient illisible et la relecture est perdue.
-->

---

## XXII. Un hook qui réécrit échoue exprès

```bash
git add notes.md
git commit -m "docs: ajouter une note de passage"
```

```text
trim trailing whitespace.................................................Failed
- hook id: trailing-whitespace
- exit code: 1
- files were modified by this hook

Fixing notes.md
```

- Le commit est refusé pendant que la correction est appliquée sur le disque.
- L'auteur voit ce qui a changé, au lieu de le découvrir au commit suivant.

<!--
Le formateur provoque l'échec devant le groupe et fait lire la sortie ligne par ligne : le fichier a été modifié, le commit est refusé.
Il fait constater que le fichier est corrigé sur le disque, et non perdu.
Demander ce qu'il reste à faire pour que le même commit aboutisse, et laisser le groupe énoncer les deux gestes.
Le piège est de conclure que le hook est cassé : il a fait son travail, c'est l'auteur qui doit relire avant d'indexer.
-->

---

## XXIII. Le tour complet d'un hook qui corrige

![Le commit refusé, la correction lue, indexée, puis rejouée : le même commit aboutit au second passage](assets/deck/m5c04-cycle-blocage.svg)

- `AM` dans `git status` : version indexée ajoutée, puis fichier réécrit sur le disque.
- Les autres modifications du répertoire sont mises de côté, puis remises en place.
- La suite est un `git diff`, un `git add`, puis le même commit.
- Rien n'est perdu, et rien n'est entré dans l'historique.

---

## XXIV. Un hook qui bloque à tort

| Situation | La réponse |
| --- | --- |
| le vrai défaut | corriger, sans discussion |
| le faux positif | une exception étroite, écrite avec sa raison |
| le blocage légitime mais gênant | changer la portée du contrôle |

Réparer **ne veut jamais dire désactiver** : retirer un hook du fichier commun le supprime pour tout le monde.

---

## XXV. L'exception et le déplacement

- La sortie se lit dans l'ordre : hook, fichier, `files were modified`.
- Une exception se commente avec la raison, pas avec la constatation.
- Un contrôle trop lent passe en `pre-push` **plutôt que de s'éteindre**.

---

## XXVI. Contourner un hook

```bash
SKIP=trailing-whitespace,end-of-file-fixer git commit -m "docs: ajouter une note de passage"
```

```text
trim trailing whitespace................................................Skipped
fix end of files........................................................Skipped
check yaml...........................................(no files to check)Skipped
detect private key.......................................................Passed
ruff check...........................................(no files to check)Skipped
ruff format..............................................................Passed
```

- `--no-verify` saute tout le crochet et n'affiche rien ; `SKIP` écarte des hooks nommés.
- Trois cas le justifient : outil inutilisable, urgence sur une panne, fichier hors de portée.

<!--
Le formateur lance la commande et fait lire la sortie en entier : certains hooks sautent, d'autres passent, un troisième ne s'exécute pas faute de fichier.
C'est l'occasion de distinguer proprement l'état sauté de l'état passé, souvent confondus à la lecture rapide.
Demander au groupe quels sont les trois cas qui justifient un contournement, et quel mot les distingue d'une habitude.
Le piège est la différence entre la variable posée devant la commande, qui laisse une trace lisible, et l'option qui n'affiche rien du tout.
-->

---

## XXVII. La trace dans le message

```text
interruption: livrer le correctif de capacite avant la revue

La chaine de hooks n'a pas pu etre installee sur le poste de permanence,
l'environnement du lint reste introuvable. Passe complete relancee avant
le push, et le point est note dans la proposition de modification.
```

- Trois choses : ce qui n'a pas été vérifié, pourquoi, quand il sera rattrapé.
- Un message qui constate seulement que le hook a été sauté ne laisse aucune prise.

---

## XXVIII. Ce qui rend le contournement acceptable

![Deux leviers de contournement, deux portées, et la trace qui rend le geste relisible](assets/deck/m5c04-contournement.svg)

- Aucun des trois cas ne dit que le contrôle est mauvais : le moment ne convient pas.
- `pre-commit run --all-files` passe avant le push.
- Deux pratiques ferment la porte : `SKIP` dans le profil du shell, un hook retiré sans motif.

---

<!-- _class: exercise -->

## XXIX. Exercices du chapitre 04

Énoncés et corrigés : [exercices 9 et 10](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/04-pre-commit.md#04-exercices).

- 9\. Écrire la configuration du socle : trois hooks au moins, et leurs raisons.
- 10\. Le hook qui bloque à tort : diagnostiquer, réparer, décider de le garder.

---

<!-- _class: intercalaire -->
<!-- header: "05 - Premier pipeline GitHub Actions" -->
<!-- _header: "" -->

# 05 - Premier pipeline GitHub Actions : intégration continue



---

## I. Ce que le hook local ne couvre pas

![Du commit au verdict : le hook juge un poste, le workflow juge la fusion](assets/deck/m5c05-chaine-controle.svg)

- Le hook local rend les contrôles obligatoires sur le poste qui l'a installé.
- Il ne dit rien des autres postes, ni d'une proposition avant sa fusion.
- Le workflow transporte les mêmes contrôles sur une machine **que personne ne configure**.

---

## II. Le seul emplacement que GitHub lit

- GitHub ne lit que `.github/workflows/`, à la racine du dépôt.
- Seuls les fichiers `.yml` et `.yaml` qu'il contient sont exécutés.
- Posé ailleurs, le fichier n'existe pas : aucune erreur, aucune exécution.

---

## III. Trois clés, et le fichier tourne

```yaml
# .github/workflows/tests.yml
name: Tests

on: [push, pull_request]

jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
      - name: Installer les dépendances
        run: python -m pip install -r requirements.txt -r requirements-dev.txt
      - name: Lancer la suite
        run: python -m pytest
```

- `name` s'affiche, `on` déclenche, `jobs` contient le travail.
- Sans `name`, GitHub affiche le chemin du fichier à la place.

<!--
Le formateur écrit le fichier en trois blocs et le pousse : le run apparaît dans l'onglet des actions.
Il fait supprimer la clé de nom pour montrer ce que l'onglet affiche à la place, et demande au groupe lequel des deux il préfère lire en cas d'échec.
Demander à quoi sert chaque étape, et laquelle pourrait être supprimée sans rien perdre.
Le piège est l'indentation : un workflow mal indenté ne démarre pas, et aucun message d'erreur ne le dit dans l'onglet.
-->

---

## IV. Quatre mots, quatre portées

| Mot | Ce qu'il délimite | Ce qui est partagé |
| --- | --- | --- |
| workflow | un fichier, un ensemble de jobs | rien entre deux workflows |
| job | une machine et un statut | ce job seulement |
| étape | une commande ou une action | le disque du job, d'une étape à la suivante |
| runner | la machine virtuelle, neuve à chaque exécution | rien d'une exécution à l'autre |

- Les confondre coûte une heure de recherche à chaque panne.

---

## V. Une machine par job, un disque par job

![Un workflow contient des jobs, un job contient des étapes, chaque job tourne sur un runner neuf](assets/deck/m5c05-anatomie.svg)

- Deux jobs sans `needs` partent **en parallèle**, chacun sur sa machine.
- Un fichier écrit par le premier n'existe pas chez le second, d'où les artefacts.
- Une variable exportée ne survit pas : il faut l'écrire au fichier d'environnement.

---

## VI. Une étiquette majeure n'est pas une version figée

| Action | Version relevée le 10 décembre 2026 | Écrite dans le fichier |
| --- | --- | --- |
| `actions/checkout` | 7.0.1 | `@v7` |
| `actions/setup-python` | 7.1.0 | `@v7` |
| `actions/upload-artifact` | 7.0.2 | `@v7` |

- `@v7` suit la branche majeure et reçoit ses correctifs sans que le fichier change.
- Un condensat de commit fige davantage, au prix d'une ligne que personne ne relit.

---

## VII. Deux déclencheurs, deux mesures

![Le push mesure une branche, le pull_request mesure le résultat de la fusion](assets/deck/m5c05-deux-declencheurs.svg)

- `push` s'exécute à chaque envoi, sur les branches listées ; sur toutes sans liste.
- `pull_request` s'exécute à l'ouverture, à chaque envoi et à la réouverture.
- Les deux ne mesurent pas la même chose : **une branche verte peut donner une fusion rouge**.

---

## VIII. Le bouton, et le commit qu'on écarte

- `workflow_dispatch` ajoute un bouton, à condition de le déclarer dans `on`.
- Le bouton n'existe que depuis la version du fichier présente sur la branche principale.
- `[skip ci]` écarte une exécution : utile pour la documentation, **jamais pour du code**.

---

## IX. Ce qui ne doit pas déclencher le pipeline

- Un dépôt mêle code et documentation : `paths` et `paths-ignore` trient ce qui déclenche.
- Filtré, un contrôle obligatoire ne rend aucun statut, et la fusion attend indéfiniment.
- Si le statut conditionne la fusion, ne filtrez pas ses chemins : laissez-le rendre vert.

---

## X. Trois blocs, quatre étapes

- Le fichier tient en un nom, un déclencheur et un job `tests` de quatre étapes.
- `actions/checkout@v7` copie le dépôt dans le répertoire de travail du runner.
- `actions/setup-python@v7` installe 3.12 et la place en tête du chemin.
- L'installation nomme les deux fichiers de dépendances.

---

## XI. Deux détails qu'on lit plutôt que survoler

- `python -m pip` désigne le pip de l'interpréteur installé, `pip` seul dépend du `PATH`.
- `python -m pytest` ajoute la racine du dépôt au chemin d'import.
- `from app.main import app` fonctionne alors sans installer le projet comme paquet.

---

## XII. Ajouter le typage et le lint

```yaml
      - name: Vérifier le style
        run: |
          python -m ruff check .
          python -m ruff format --check .
      - name: Vérifier les types
        run: python -m mypy app
```

- Aucune étape d'installation ne s'ajoute : les deux outils sont des modules Python.
- Une étape par outil donne un statut par outil ; une étape unique oblige à lire le journal.

<!--
Le formateur ajoute les deux étapes au job existant et relance la suite devant le groupe.
Il fait constater que les deux outils sont déjà présents dans l'environnement du job, parce que le projet les y a mis.
Demander pourquoi une étape par outil plutôt qu'une commande unique, et ce que le groupe préfère lire après un échec.
Le piège est l'environnement du runner : il ne connaît que le fichier de dépendances, et l'outil doit y figurer.
-->

---

## XIII. L'ordre des étapes décide de ce qu'on voit d'abord

- Une étape qui échoue arrête le job : l'ordre choisit ce qui tombe en premier.
- `ruff check` répond en moins d'une seconde, la suite en dizaines de secondes.
- Le prix : une faute de style masque une régression de test, corrigée en une minute.

---

## XIV. Le hook local ne remplit pas l'environnement du job

- pre-commit installe chaque outil dans un environnement isolé, propre au hook.
- Le job ne connaît que `requirements-dev.txt` : `ruff` et `mypy` doivent y figurer.
- Sans eux, le run s'arrête sur un module introuvable, là où tout marchait la veille.

---

## XV. Publier un rapport, et le relire

```yaml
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

- `if: always()` publie le rapport même quand la suite échoue : c'est le run à lire.
- `retention-days: 7` : un rapport plus vieux n'arbitre plus rien.

<!--
Le formateur lance le job et ouvre l'artefact à la fin : le rapport n'a d'intérêt que relu, et c'est justement le run rouge qu'on vient lire.
Il fait remarquer la condition qui publie même en échec, sans quoi le rapport manque exactement quand il compte.
Demander ce que changerait le réglage de comportement quand aucun fichier n'est trouvé.
Le piège est de transformer le rapport en verdict : aucun seuil n'est posé ici, et c'est un choix assumé.
-->

---

## XVI. Le rapport n'est pas un verdict

- `if-no-files-found: error` transforme l'oubli en échec, `warn` le laisse passer.
- Aucun `--cov-fail-under` : réglé sur un dépôt qui s'écrit, il échoue sur du code absent.
- Un seuil pousse à écrire des tests qui **traversent des lignes sans rien vérifier**.

---

## XVII. Secret, variable, variable d'environnement

| Ce que c'est | Où on l'écrit | Comment on la lit | Masquée dans les journaux |
| --- | --- | --- | --- |
| un secret | réglages du dépôt, de l'organisation ou d'un environnement | `${{ secrets.NOM }}` | oui |
| une variable | réglages du dépôt | `${{ vars.NOM }}` | non |
| une variable d'environnement | le fichier de workflow, ou un fichier du dépôt | `${{ env.NOM }}`, ou la clé `env` | non |

- Un secret n'est disponible que si le workflow le nomme : GitHub ne l'injecte pas.
- Une valeur en clair rangée dans `vars` reste lisible par quiconque ouvre le dépôt.

---

## XVIII. GITHUB_TOKEN, et ce qu'on lui accorde

```yaml
permissions:
  contents: read
```

- Le jeton est créé à chaque exécution, et expire avec elle.
- Sans déclaration, il prend les droits par défaut du dépôt, plus larges.
- Déclaré au niveau du workflow, le bloc vaut pour tous les jobs et se resserre job par job.

---

## XIX. Un secret transformé n'est plus masqué

![Le masquage cherche la chaîne exacte ; une valeur transformée ou un artefact y échappe](assets/deck/m5c05-masquage.svg)

- Le masquage n'est pas garanti, et ne couvre que les secrets employés dans le job courant.
- Aucun secret sur une ligne de commande : il apparaît dans la liste des processus.
- Un jeton personnel **survit** à l'exécution, `GITHUB_TOKEN` **non**.

---

## XX. Mettre les dépendances en cache

```yaml
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: |
            requirements.txt
            requirements-dev.txt
```

- Le téléchargement des dépendances domine une exécution à froid.
- Nommer les fichiers, c'est décider sur quoi la clé du cache se calcule.

<!--
Le formateur relance le job deux fois et compare les durées : le second run va nettement plus vite.
Il fait nommer les deux fichiers de dépendances, puis demande ce que devient le cache quand l'un d'eux change.
Question à poser : que se passe-t-il si l'on n'en nomme qu'un seul, et à quel moment le cache devient faux ?
Le piège est de croire le cache acquis : un fichier modifié le périme sans prévenir, et le run redevient lent pour une raison légitime.
-->

---

## XXI. Le cycle du cache

![La clé se dérive du contenu des fichiers nommés ; sans correspondance, l'installation repart à froid](assets/deck/m5c05-cache.svg)

- N'en nommer qu'un fait restaurer un environnement périmé dès que l'autre change.
- La sortie `cache-hit` sépare un run lent d'un cache froid.
- Un cache est propre à une branche : la principale sert aux propositions, pas l'inverse.

---

## XXII. Ce qui rallonge un run sans qu'on le voie

- L'installation à froid, tant que le cache est vide.
- La suite, surtout ses tests qui ouvrent une base ou appellent une route.
- L'attente qu'un runner se libère, visible sur la liste et non dans le détail.
- Une étape d'entretien, comme la mise à jour de pip, que personne ne relit.

---

## XXIII. Matrice et nombre de jobs

- Une matrice de versions multiplie tout par son nombre de lignes.
- Sur un socle à une seule version de Python, elle double la durée pour un gain nul.
- Trois jobs, c'est trois installations des mêmes dépendances.
- Séparer ne vaut que si les contrôles demandent des machines ou des droits différents.

---

## XXIV. La famille d'échec, avant le message

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Famille | Ce qu'on voit | Premier réflexe |
| --- | --- | --- |
| chemin | une étape ne trouve pas un fichier qui existe | comparer le répertoire de travail à l'arborescence, et la casse |
| syntaxe | le workflow n'a jamais démarré | relire l'indentation et les guillemets |
| permission | l'étape tourne, puis un appel est refusé | relire `permissions` et la portée du jeton |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Famille | Ce qu'on voit | Premier réflexe |
| --- | --- | --- |
| secret | une valeur arrive vide, et l'échec survient loin de sa cause | vérifier que le secret est nommé et qu'il existe |
| cache | l'étape passe, plus lentement, ou restaure un état périmé | regarder `cache-hit` et les fichiers de la clé |

</div>

</div>

---

## XXV. Deux familles qu'on lit sans journal

- Syntaxe : aucune étape rouge, parce qu'aucune n'a commencé.
- Permission : le job tourne, tout passe, puis un appel est refusé.
- Sur une proposition, commenter demande un droit que `contents: read` n'accorde pas.

---

## XXVI. Le nom de l'étape est ce qu'on lit en premier

- Une étape sans `name` s'affiche sous sa commande tronquée.
- Une étape nommée s'affiche sous une phrase, et c'est cette phrase qu'on lit d'abord.

---

## XXVII. Ce qui rend un rouge muet

- Une commande qui finit par un tube rend le code de la dernière.
- Un `tee` vers un fichier rend zéro quand les tests échouent.
- `shell: bash` ajoute `-eo pipefail` : le premier échec du tube devient visible.
- Un `|| true` en fin de ligne **neutralise** le contrôle qu'on vient d'écrire.

---

## XXVIII. Avertir n'est pas échouer

```yaml
  audit:
    runs-on: ubuntu-latest
    continue-on-error: true
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
      - run: python -m pip install pip-audit
      - run: python -m pip-audit --requirement requirements.txt
```

- L'audit interroge une base de vulnérabilités qui change sans qu'aucune ligne ne bouge.
- `continue-on-error: true` rend le job rouge sans que l'exécution le soit.
- Un job toléré qu'on ne consulte jamais est un **décor** : mieux vaut le supprimer.

<!--
Le formateur fait tourner le job d'audit et montre qu'il apparaît en rouge sans rendre l'exécution rouge.
Il demande au groupe qui regarde ce job, et à quelle fréquence, avant de laisser la réponse venir.
Question à poser : combien de temps un avertissement que personne n'ouvre reste-t-il utile ?
Le piège est l'accumulation de jobs tolérés : ils donnent l'impression d'un pipeline complet sans rien garantir.
-->

---

## XXIX. Deux contrôles ne se tolèrent jamais

- La suite de tests et la vérification des types sur le code neuf.
- Le seuil de couverture s'affiche et ne décide pas.

> Un pipeline qui les laisse passer en avertissement **ne prouve plus rien**.

---

<!-- _class: exercise -->

## XXX. Exercices du chapitre 05

Énoncés et corrigés : [exercices 11 à 13](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/05-github-actions-ci.md#05-exercices).

- 11\. Lire un pipeline GitLab : mêmes gestes, autre vocabulaire.
- 12\. Trois runs rouges, trois familles : nommer avant d'ouvrir le journal.
- 13\. Typage et lint en CI : compléter le workflow de la suite de tests.

---

<!-- _class: intercalaire -->
<!-- header: "06 - Second pipeline : build et publication" -->
<!-- _header: "" -->

# 06 - Second pipeline GitHub Actions : build et préparation du déploiement



---

## I. Deux pipelines, deux moments

![Un changement proposé rend un verdict ; un tag déclenche une construction publiée au registre, la flèche vers une machine restant en pointillé](assets/deck/m5c06-deux-pipelines.svg)

| Moment | Question posée | Déclencheur | Ce qui sort du run |
| --- | --- | --- | --- |
| Intégration continue | ce changement peut-il être fusionné | `pull_request` | un verdict, aucun livrable |
| Livraison continue | que publie-t-on de cet état | `push` sur un tag | une image étiquetée |

---

## II. Le second fichier, et son déclencheur

```yaml
# .github/workflows/cd.yml
name: Livraison

on:
  push:
    tags:
      - "v*"
```

- `tags` filtre sur le nom du tag : pousser `main` ne déclenche rien.
- Publier à chaque fusion donne une image par fusion, qu'aucune décision ne nomme.

<!--
Le formateur pousse sur la branche principale puis pose un tag, et montre que seul le tag déclenche quelque chose.
Il fait modifier le motif du filtre pour montrer qu'une branche ordinaire ne retient plus rien.
Demander ce que produirait un motif plus large, et ce que le registre contiendrait au bout d'un mois.
Le piège est de publier à chaque fusion : le registre se remplit d'images qu'aucune décision ne nomme.
-->

---

## III. Le coût d'un pipeline unique

```yaml
jobs:
  tout:
    permissions:
      contents: read
      packages: write
    steps:
      - run: python -m pytest
        if: github.event_name == 'pull_request'
      - uses: docker/login-action@v4
        if: startsWith(github.ref, 'refs/tags/')
```

- Un fichier unique à conditions ne dit plus, à la lecture, quel chemin a suivi.
- Une condition oubliée fait tenter une connexion au registre à une contribution extérieure.

<!--
Le formateur lit le fichier à voix haute et demande quel chemin a suivi le dernier run : la réponse oblige à reconstituer les conditions.
Il fait constater que la permission d'écrire reste ouverte même quand le job ne publie rien.
Question à poser : qu'est-ce qu'une contribution extérieure peut déclencher dans ce fichier ?
Le piège est la condition oubliée : une branche non fiable tente alors une connexion au registre.
-->

---

## IV. Trois coûts, tous lisibles dans le fichier

- Les permissions se déclarent **par job, jamais par étape**.
- Une permission inutilisée reste ouverte à tout ce que le job exécute.
- Un run rouge ne dit plus quel moment a échoué.
- Le jeton d'une contribution extérieure est en lecture seule.

---

## V. Un droit d'écrire, pas un secret à créer

![Deux permissions et ce que chacune ouvre ; sans packages: write la connexion réussit et la publication est refusée](assets/deck/m5c06-droits.svg)

- `ghcr.io` est le registre de GitHub : le jeton nécessaire existe déjà.
- `GITHUB_TOKEN` est fourni à chaque job, borné au dépôt, expiré avec le job.
- Aucun secret à créer, donc aucun à faire tourner.

---

## VI. Se connecter depuis le runner

```yaml
permissions:
  contents: read      # lire le dépôt, pour checkout
  packages: write     # écrire dans le registre
```

```yaml
- name: Connexion au registre
  uses: docker/login-action@v4
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

- Sans `packages: write`, la connexion réussit et la publication est **refusée**.
- `github.actor` ne décide de rien : le jeton porte les droits.

<!--
Le formateur montre le bloc de permissions puis l'étape de connexion, et demande lequel des deux porte réellement le droit.
La connexion réussit sans la permission d'écriture, c'est la publication qui est refusée : le faire constater vaut mieux que l'annoncer.
Demander qui décide vraiment de l'autorisation ici, et ce qu'il resterait à créer comme secret pour y arriver.
Le piège est de chercher un secret là où il suffit d'un droit, ce qui ajoute une rotation à maintenir pour rien.
-->

---

## VII. Le paquet qui refuse le push

- Un paquet du même nom, publié ailleurs et non relié, refuse `GITHUB_TOKEN`.
- L'étiquette `org.opencontainers.image.source` du Dockerfile le relie au dépôt.
- La publication est refusée alors que tout le reste est correct.

---

## VIII. Trois étiquettes, trois promesses

| Étiquette | Ce qu'elle dit | Ce qu'elle trompe |
| --- | --- | --- |
| empreinte du commit | l'image vient de ce commit | rien, mais illisible à l'oral |
| `v1.4.0` | une livraison a été décidée | suppose que le tag ne bouge pas |
| `latest` | la dernière publiée | pointe ailleurs à chaque publication |

- L'empreinte du commit fait quarante caractères hexadécimaux : elle désigne un contenu.

---

## IX. `build-push-action` porte les trois

```yaml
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
```

- `env.IMAGE` se déclare une fois en tête de fichier, puis se réutilise.
- Dans un run sur tag, `github.ref_name` vaut `v1.4.0` ; sur une branche, `main`.
- Une branche **n'est pas une version** : d'où un déclencheur qui ne retient que les tags.

<!--
Le formateur fait lire les trois étiquettes posées par la même étape et demande, pour chacune, ce qu'elle promet au lecteur.
Il fait constater que le nom de référence vaut le tag sur un tag, et la branche sur une branche.
Question à poser : quelle étiquette un humain peut-il citer sans hésiter, et laquelle trompe à la deuxième publication ?
Le piège est de lire la plus récente comme une version : elle pointe ailleurs à chaque envoi, sans que le fichier change.
-->

---

## X. Le nom du paquet ne se déduit pas du dépôt

- Le nom se choisit une fois, s'écrit en minuscules, se réutilise partout.
- Une majuscule fait échouer la publication : le registre veut un nom en minuscules.
- `invalid reference format: repository name must be lowercase`, dit le message.

---

## XI. Un run vert ne prouve pas qu'une image existe

- Une étape écartée par une condition : le run est vert, rien n'est publié.
- Un `push` resté à `false` construit l'image sans la pousser.
- Une connexion faite au mauvais registre ne publie nulle part.

---

## XII. Le digest, seule preuve du contenu

- La publication rend une empreinte de contenu dans `steps.publication.outputs.digest`.
- Cette empreinte commence par `sha256:` et désigne les octets, pas une intention.
- Une image tirée par son digest est **reproductible** six mois plus tard, `latest` non.

---

## XIII. Prouver depuis un poste

```bash
docker login ghcr.io
docker pull ghcr.io/diginamic/reservation@sha256:0f1c2e9a5b7d4c3e8a6f0b2d1c9e7a5b3d8f6c4e2a0b9d7c5e3f1a8b6d4c2e0f
```

- Un tirage réussi rend `Status: Downloaded newer image for ...` ; un refus est une réponse.
- La page du paquet montre ses versions, leurs étiquettes et leur visibilité.
- Une première publication y apparaît en privé, sans que personne ne l'ait demandé.

---

## XIV. Le tag est un nom posé sur un commit

![Un commit est une étape de l'histoire, une branche avance, un tag nomme un commit sans le déplacer](assets/deck/m5c06-trois-noms.svg)

- Il ne bouge pas tout seul, il porte une date et un auteur.
- Le poser est un geste humain, sur la branche principale, après fusion.

---

## XV. Poser le tag, puis le pousser

```bash
git tag -a v1.4.0 -m "réservation : annulation tardive et capacité"
git push origin v1.4.0
```

- Un tag créé localement n'existe pas pour le dépôt distant : aucun workflow ne le voit.
- Pousser une branche ne pousse pas ses tags.

---

## XVI. Choisir le numéro de version

- Correctif pour une réparation, mineure pour un ajout compatible.
- Majeure pour une rupture du contrat de l'API.
- La release est un objet attaché au tag, que le pipeline n'attend pas.
<div class="glossaire"><strong>API</strong> : Application Programming Interface, l'interface de programmation qu'un programme expose à un autre sous contrat.</div>

---

## XVII. Ce qu'un tag ne garantit pas

| Ce qu'il ne dit pas | Pourquoi, et ce qui reste vrai |
| --- | --- |
| que les tests sont passés | il peut être posé sur un commit jamais vérifié |
| que l'image correspond | le build a lieu après, avec l'image de base du moment |
| qu'il est immuable | `git tag -f` et un push forcé remplacent le nom |
| qui avait le droit | sans règle `v*`, c'est une convention d'équipe |

Seul le digest est **immuable**.

---

## XVIII. Un environnement retient un job

![Le job se rattache à un environnement ; ses règles passent avant le démarrage et avant les secrets](assets/deck/m5c06-environnement.svg)

- `environment: production` : les règles s'appliquent avant que le job ne démarre.
- Un job qui ne nomme pas l'environnement **ne peut pas lire ses secrets**.

---

## XIX. Trois règles, choisies hors du YAML

- Une liste de relecteurs obligatoires, dont un seul approbateur suffit.
- Un délai d'attente avant exécution.
- Une liste de branches et de tags autorisés à déployer.
- Un compte gratuit ne configure un environnement que sur un dépôt public.

---

## XX. Ce que l'environnement ne protège pas

> Un compte qui peut écrire dans le dépôt peut **retirer la ligne `environment:`** et publier sans approbation.

- Ce qui protège réellement : la protection de branche et la règle sur les tags.
- Un secret de dépôt, lui, est lisible par tous les workflows.

---

## XXI. Ce qui reste hors périmètre

Le pipeline s'arrête au registre : aucune machine n'est jointe, rien ne déploie pour de vrai.

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Ce qui manquerait | Ce que cela sert |
| --- | --- |
| une machine joignable | recevoir le conteneur |
| un mode d'accès et un secret | entrer sur cette machine |
| une configuration distincte de l'image | la changer sans reconstruire |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Ce qui manquerait | Ce que cela sert |
| --- | --- |
| une migration de base | créer le schéma au bon moment |
| une sonde après démarrage | constater que le service répond |

</div>

</div>

S'y ajoutent le chiffrement des échanges et la journalisation du déploiement.

---

## XXII. Ce qui garde un build reproductible

![Une image de base qui change et des dépendances ouvertes produisent deux images du même commit ; le digest et les versions exactes les figent](assets/deck/m5c06-reproductible.svg)

- Rejoué sur le même commit, un build reproductible produit la même image.
- Rien dans un workflow ne l'obtient par soi-même : **tout dépend de ce qu'on a épinglé**.

---

## XXIII. Épingler l'image de base

- `FROM python:3.12-slim` fixe la version mineure, pas le correctif ni les paquets.
- `docker buildx imagetools inspect python:3.12-slim` rend la ligne `Digest: sha256:...`.
- La ligne `FROM` reprend ce digest après le signe arobase.

---

## XXIV. Épingler les dépendances

- `fastapi>=0.115` laisse pip choisir à chaque build : un mois plus tard, autre chose.
- Les versions se fixent avec `==`, et `pip freeze` donne la liste qui fonctionne.
- Le prix est réel : une mise à jour demande un commit, ce qu'une livraison doit demander.

---

## XXV. Ce que le runner n'a pas

Un runner hébergé est une machine neuve à chaque exécution.

| Ce qui manque | Ce que cela provoque |
| --- | --- |
| aucun cache de construction | build plus long, une étape manquante apparaît |
| aucune variable de votre shell | la configuration lue dans l'environnement manque |
| aucun fichier local | la base SQLite du poste est vide sur le runner |
| aucun terminal interactif | une commande qui attend une saisie bloque |
<div class="glossaire"><strong>SQLite</strong> : moteur SQL sans serveur : la base est un fichier.</div>

---

## XXVI. Un environnement différent du vôtre

| Ce qui diffère | Ce que cela provoque |
| --- | --- |
| système de fichiers sensible à la casse | un import qui marche sous Windows échoue |
| fuseau et langue par défaut | un tri ou une date dépendant de la locale changent |
| réseau coupé du réseau local | un service appelé chez vous est injoignable |
| processeur 64 bits d'une autre famille | une image construite ailleurs ne démarre pas |

---

## XXVII. La casse, la panne la plus fréquente

- `from app.Models import Salle` passe sous Windows, qui ne distingue pas la casse.
- Le runner distingue `Models` de `models`, et l'import échoue.
- Sans rapport avec le code : la **panne la plus fréquente** des premiers pipelines.

---

<!-- _class: exercise -->

## XXVIII. Exercices du chapitre 06

Énoncés et corrigés : [exercices 14 et 15](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/06-github-actions-cd.md#06-exercices).

- 14\. Le workflow de build : droits, connexion, publication.
- 15\. L'étiquette qui écrase : retrouver ce qui a été publié.

---

<!-- _class: intercalaire -->
<!-- header: "07 - Construire, versionner, revenir arrière" -->
<!-- _header: "" -->

# 07 - Construire, versionner, préparer le déploiement et revenir arrière



---

## I. Ce qu'une image porte

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY . .
RUN pip install --no-cache-dir -r requirements.txt -r requirements-dev.txt
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- `COPY . .` fait entrer `.venv`, `.env` et la base dans un artefact qui circule.
- `requirements-dev.txt` installe `pytest`, `ruff` et `mypy` dans l'image livrée.
- Le code est copié avant les dépendances : corriger une virgule réinstalle tout.
- Sans `USER`, le processus tourne sous l'identifiant 0, celui du superutilisateur.

---

## II. Deux étages, un seul livré

![Le builder installe les dépendances dans un virtualenv, l'étage runtime reprend ce virtualenv, et seul lui devient l'image](assets/deck/m5c07-deux-etages.svg)

- Seul le dernier étage devient l'image, le premier construit puis disparaît.
- Installer et exécuter sont deux métiers, donc deux étages dans un fichier.

---

## III. Le fichier à deux étages

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt

FROM python:3.12-slim AS runtime
RUN groupadd --system app && useradd --system --gid app app \
    && mkdir -p /data /data/sauvegardes && chown -R app:app /data
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY --chown=app:app app ./app
COPY --chown=app:app entrypoint.sh ./entrypoint.sh
USER app
ENTRYPOINT ["sh", "./entrypoint.sh"]
```

- Le virtualenv est copié tel quel, depuis le même chemin `/opt/venv`.
- Un chemin différent laisserait ses scripts pointer un interpréteur absent.
- `PYTHONUNBUFFERED=1` évite de perdre les dernières lignes d'un arrêt brutal.

<!--
Le formateur construit l'image et fait comparer sa taille avec celle du chapitre précédent.
Il fait suivre le virtualenv d'un étage à l'autre et demande pourquoi le chemin doit rester identique de part et d'autre.
Question à poser : que se passe-t-il si l'interpréteur du second étage n'est pas celui du premier ?
Le piège est l'ordre des copies : le code copié avant les dépendances fait réinstaller à chaque correction d'une virgule.
-->

---

## IV. Un utilisateur qui n'est pas root

- Par défaut, le conteneur lance son processus sous l'identifiant 0, qui écrit partout.
- Quatre lignes créent le compte, lui donnent `/app` et `/data`, puis basculent dessus.
- Un défaut d'exécution n'écrit plus dans les bibliothèques installées.
- `--entrypoint id` remplace la commande de l'image pour cet appel seul.

```bash
docker run --rm --entrypoint id ghcr.io/diginamicacademy/cours-qualite-logicielle-cicd-api:1.4.0
# uid=999(app) gid=999(app) : le numéro dépend de l'image de base, le nom compte
```

---

## V. Le volume appartient à qui le crée

- Un volume nommé naît en `root` si `/data` n'existe pas avant `USER app`.
- L'API échoue à ouvrir sa base, sur un message d'autorisation qui ne parle pas de Docker.
- D'où les deux `mkdir` et `chown` du `Dockerfile`, avant de changer de compte.

```dockerfile
RUN mkdir -p /data /data/sauvegardes && chown -R app:app /data
```

---

## VI. Une image a une adresse, pas un nom

```text
ghcr.io/diginamicacademy/cours-qualite-logicielle-cicd-api:1.4.0
```

- Registre : `ghcr.io`, l'endroit où l'image est stockée.
- Dépôt : `cours-qualite-logicielle-cicd-api`, le nom dans ce registre.
- Étiquette : `1.4.0`, ce qui désigne une image précise dans ce dépôt.
- C'est l'adresse qu'on écrit dans le fichier, et qu'on tape le jour du repli.

---

## VII. Trois étiquettes suffisent

| Étiquette | D'où elle vient | Ce qu'elle rend possible | Ce qu'elle risque |
| --- | --- | --- | --- |
| `sha-a1b2c3d` | du commit construit | relier une image à un état exact du code | illisible à la main |
| `1.4.0` | d'une décision humaine | nommer une livraison, revenir dessus | aucune, si on ne la réécrit jamais |
| `latest` | du dernier build | essayer rapidement | deux machines lancent deux codes |

- Le `sha` est la seule étiquette qui réponde sans ambiguïté à "quel code tourne".
- Deux personnes qui tirent `latest` à dix minutes d'intervalle lancent deux versions.

---

## VIII. Une version ne se réécrit pas

- Deux images sous `1.4.0` rendent la question définitivement sans réponse.
- L'image et l'API portent le même numéro, sinon un tableau doit rapprocher les deux.
- Un changement majeur se prépare : la route est dépréciée avant d'être retirée.

```dockerfile
ARG VERSION=dev
LABEL org.opencontainers.image.version="${VERSION}"
```

---

## IX. Une API se numérote sur son contrat

Le contrat, c'est ce que l'appelant **a le droit d'attendre** : les six routes, les champs des corps, les codes de statut, l'enveloppe d'erreur `{code, message}` avec ses quatre codes métier.

| Changement | Numéro | Exemple sur le socle |
| --- | --- | --- |
| incompatible pour l'appelant | majeur | renommer `capacite` en `places` |
| ajout compatible | mineur | ajouter `GET /salles/{id}/reservations` |
| sans effet sur le contrat | correctif | répondre `capacite_depassee` au lieu de `salle_indisponible` |

---

## X. Un fichier qui remplace un `docker run`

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
    restart: on-failure:3

volumes:
  donnees:
```

- `${IMAGE_TAG:-1.4.0}` règle la version depuis un `.env`, hors du fichier versionné.

<!--
Le formateur écrit le fichier et lance la pile, puis fait lire la ligne de version paramétrée.
Il demande où vit la valeur qui règle cette version, et ce qui la rend invisible dans le diff.
Question à poser : que se passe-t-il si le fichier d'environnement manque sur une autre machine ?
Le piège est de versionner ce fichier pour aller plus vite : il publie alors la configuration, et parfois un secret.
-->

---

## XI. Ce que le volume garde

![Le volume nommé survit à un down, disparaît avec down -v, et une liaison de répertoire déplace le fichier sur l'hôte](assets/deck/m5c07-volume.svg)

- Un volume nommé survit à `docker compose down` ; seul `down -v` le supprime.
- Une liaison de répertoire ferait vivre le fichier sur l'hôte.
- Droits et sauvegardes seraient alors à gérer à la main.

---

## XII. La configuration n'appartient pas au code

| | `env_file: .env` | `environment:` |
| --- | --- | --- |
| Ce qu'on y met | ce qui n'a pas sa place dans le dépôt | ce qui doit être versionné |
| Où on le lit | dans un fichier en clair, hors du dépôt | dans `compose.yaml` |
| Ce que ça risque | `docker compose config` l'affiche résolu | rien, il est déjà dans le dépôt |

- Un `compose config` collé dans un ticket publié un secret.

---

## XIII. Trois réglages qui décident à l'exécution

| Réglage | Ce qu'il décide |
| --- | --- |
| `restart: on-failure:3` | trois tentatives, puis arrêt ; `docker compose ps` montre un état stable |
| `ports: "8000:8000"` | joignable depuis l'hôte ; le réseau interne appelle le service par son nom |
| `name: reservations` | le préfixe des conteneurs et des volumes, au lieu du nom du répertoire |

---

## XIV. Attendre que ce soit prêt

![Pendant la sauvegarde et la migration, rien n'écoute sur le port : la sonde reste rouge jusqu'à ce qu'uvicorn écoute](assets/deck/m5c07-sonde.svg)

- L'attente est portée par l'entrée du conteneur, qui migre avant de servir.
- Entre deux services, elle s'écrirait `depends_on` avec `condition: service_healthy`.
- `docker compose up -d --wait --wait-timeout 60` bloque jusqu'à l'état sain.
- `sleep 5` attendrait cinq secondes **même quand la migration en prend trente**.

---

## XV. Une sonde ne prouve pas que l'application marche

```yaml
    healthcheck:
      test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"]
      interval: 10s
      timeout: 3s
      retries: 3
      start_period: 20s
```

- `curl` est absent de l'image `slim` : la sonde passe par `python` et `urllib`.
- `start_period` couvre la première exécution, celle qui crée la base.
- Elle prouve qu'une route de santé répond, pas que `POST /reservations` réserve.

<!--
Le formateur montre la sonde qui interroge la route de santé et demande ce qu'elle n'appelle jamais : aucune route métier.
Il fait constater l'absence de client HTTP dans l'image allégée, d'où la forme en python.
Demander ce qui se passe au tout premier lancement, avant que la base existe, et pourquoi un réglage est prévu pour ce cas.
Le piège est de prendre un conteneur sain pour un service juste : la question du métier n'est pas posée.
-->

---

## XVI. Ce qui casse entre deux versions

- `create_all` crée les tables absentes, et ne touche jamais une table existante.
- Le décalage n'apparaît pas au démarrage, il apparaît **au premier `INSERT`**.

| Changement | Version précédente | Migration applicable |
| --- | --- | --- |
| colonne ajoutée avec valeur par défaut | lit et écrit sans la connaître | `ALTER TABLE ... ADD COLUMN ... DEFAULT` |
| colonne renommée ou supprimée | ne peut plus lire | reconstruction de table |
| contrainte resserrée | ne peut plus écrire | reconstruction de table |

---

## XVII. Ce que SQLite répond

| Ce qu'on observe | Cause |
| --- | --- |
| l'insertion passe | la colonne ajoutée a une valeur par défaut |
| `no such column: effectif` | la colonne a été renommée |
| `NOT NULL constraint failed` | la contrainte a été resserrée |
| `Cannot add a NOT NULL column with default value NULL` | l'altération est refusée d'office |

- C'est ce qui transforme un retour arrière en restauration de données.

---

## XVIII. Élargir, puis resserrer

![La colonne s'ajoute avec une valeur par défaut, les deux versions coexistent, le resserrement vient plus tard](assets/deck/m5c07-elargir-resserrer.svg)

- Une colonne s'ajoute avec une valeur par défaut, l'ancienne image continue de fonctionner.
- Le resserrement vient quand plus personne ne sert l'ancienne version.
- La forme qui casse le repli ne s'écrit pas par mégarde : SQLite refuse l'altération.

---

## XIX. Le numéro de schéma est déjà là

- SQLite inscrit un entier dans l'en-tête de son fichier, lisible par `PRAGMA user_version`.
- Rien ne l'utilise par défaut : il suffit de s'en servir comme numéro de schéma.

```python
from sqlalchemy import text
from app.db import engine


def version_en_base() -> int:
    """Rend le numéro de schéma inscrit dans l'en-tête du fichier SQLite."""
    with engine.connect() as connexion:
        return connexion.execute(text("PRAGMA user_version")).scalar_one()
```
<div class="glossaire"><strong>PRAGMA</strong> : instruction SQLite qui règle un comportement du moteur pour la connexion.</div>

<!--
Le formateur ouvre le fichier de base et lit l'entier inscrit dans son en-tête par l'instruction du moteur.
Il fait constater que le moteur n'en fait aucun usage de lui-même : la place est libre, déjà prévue et déjà persistée.
Demander au groupe ce qu'il faudrait écrire pour l'exploiter comme repère de version, et où ce repère se rangerait.
Le piège est d'ajouter une table de version avant d'avoir regardé ce que le moteur offre déjà.
-->

---

## XX. Appliquer ce qui manque

```python
from sqlalchemy import text
from sqlmodel import SQLModel

from app import models  # noqa: F401 : enregistre les tables auprès de SQLModel
from app.db import engine
from app.migrations import MIGRATIONS, version_en_base


def migre() -> None:
    SQLModel.metadata.create_all(engine)
    depart = version_en_base()
    for numero in sorted(n for n in MIGRATIONS if n > depart):
        with engine.begin() as connexion:
            connexion.execute(text(MIGRATIONS[numero]))
            # PRAGMA n'accepte pas de paramètre lié : le numéro vient de MIGRATIONS.
            connexion.execute(text(f"PRAGMA user_version = {numero}"))
```

- Les deux instructions sont dans la même transaction.
- Une interruption annule la colonne et le numéro ensemble, et la migration se rejoue.
<div class="glossaire"><strong>SQLModel</strong> : bibliothèque qui réunit modèle Pydantic et table SQLAlchemy.</div>

<!--
Le formateur fait jouer la migration sur une base à l'ancien numéro, puis la rejoue : la seconde fois ne fait rien.
Il fait remarquer que la colonne et le numéro sont dans la même transaction, et demande ce que cela garantit.
Question à poser : que se passe-t-il si le processus est interrompu entre les deux instructions ?
Le piège est la ligne où ce nombre entre dans le texte de la requête : une valeur venue de l'extérieur s'y glisserait sans contrôle.
-->

---

## XXI. La copie de fichier n'est pas un instantané

- Une copie `cp` pendant une écriture peut saisir un état intermédiaire.
- Le fichier saisi ainsi peut ne plus s'ouvrir.
- `depuis.backup(vers)` du module `sqlite3` travaille même quand la base sert.

---

## XXII. Une sauvegarde se vérifie

- Une sauvegarde dont personne n'a vérifié la lecture **n'est pas une sauvegarde**.
- `PRAGMA integrity_check` rend `ok` quand le fichier est sain.
- Le compte de lignes se compare avant et après la migration.

---

## XXIII. L'entrée du conteneur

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

- `set -eu` interrompt au premier échec, au lieu de servir sur une base incomplète.
- `exec` fait d'`uvicorn` le processus principal, donc celui qui reçoit le signal d'arrêt.
- Sans `exec`, `docker compose stop` attend dix secondes avant un `SIGKILL`.

<!--
Le formateur lance le conteneur et fait lire l'ordre des trois gestes : sauvegarde, migration, serveur.
Il s'arrête sur l'arrêt au premier échec et demande ce qui se passerait sans lui sur une migration ratée.
Question à poser : quel processus reçoit le signal d'arrêt, et qu'est-ce que le exec change à cette réponse ?
Le piège est l'arrêt qui attend dix secondes avant de tuer : sans exec, le shell reste en tête et le service ne reçoit rien.
-->

---

## XXIV. Le retour arrière est une image, pas un commit

![git revert impose de reconstruire, tester et republier ; l'image précédente n'attend qu'un pull](assets/deck/m5c07-retour-arriere.svg)

- `git revert` fabrique un commit à reconstruire, tester, étiqueter, publier.
- L'image précédente existe déjà dans le registre et **n'attend qu'un `pull`**.
- Revenir rétablit aussi le défaut que la version corrigeait.

---

## XXV. Ce que le retour ne répare pas

- Les données écrites sous la version fautive : une ligne supprimée ne revient pas.
- L'incompatibilité de schéma : le repli échoue, la restauration prend le relais.
- Le défaut lui-même : c'est **un arrêt de la dégradation**, pas une réparation.

---

## XXVI. Une procédure écrite et essayée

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

- La quatrième vérifie sur le service : `POST` puis `GET /reservations/{id}`.
- La cinquième ne sert qu'après une migration, et perd les écritures de l'intervalle.
- `down` suffit pendant un incident ; `down -v` **détruit le volume, donc la base**.
- Chacune produit une information dont la suivante a besoin.

<!--
Le formateur déroule la procédure devant le groupe, dans l'ordre, et fait noter ce que chaque commande prouve.
Il fait constater qu'aucune ne dit où l'on revient sans avoir nommé la version courante auparavant.
Demander ce que la restauration coûte si la migration a déjà tourné, et ce que cela implique pour les données écrites entre-temps.
Le piège est la commande qui détruit le volume : elle supprime la base, et ce n'est pas un retour arrière.
-->

---

## XXVII. Rien ne quitte le poste

- Aucune étape du chapitre ne parle à une autre machine.
- Le registre reçoit une image, et rien ne la tire ailleurs que d'ici.
- Déployer demanderait une machine cible et une authentification pour le pipeline.
- Et une fenêtre de maintenance : un redémarrage coupe les requêtes.

---

## XXVIII. Ce qu'il faudrait en plus

| Ce qui manque | Ce que ça change |
| --- | --- |
| un proxy en terminaison TLS | sans lui, rien n'est chiffré et le port 8000 est exposé tel quel |
| une sauvegarde hors de la machine | une copie sur le même disque disparaît avec le disque |
| une restauration déjà essayée | une restauration jamais exécutée n'est qu'une intention |
| une supervision avec un destinataire | sans destinataire, la panne est découverte par un utilisateur |

---

<!-- _class: exercise -->

## XXIX. Exercices du chapitre 07

Énoncés et corrigés : [exercices 16 à 18](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/07-build-deploiement.md#07-exercices).

- 16\. L'image multi-stage : la construire, puis lire sa taille.
- 17\. Attendre que le schéma soit là : migration avant serveur.
- 18\. La procédure de repli : l'écrire, puis l'exécuter une fois.

---

<!-- _class: intercalaire -->
<!-- header: "08 - Journalisation par middleware" -->
<!-- _header: "" -->

# 08 - Journalisation par middleware



---

## I. Un journal répond à une question posée plus tard

- Il ne raconte pas le présent : il sert à répondre, **des mois après**.
- La question vient de quelqu'un qui n'était pas là pour la poser.
- Forme et niveau de détail découlent de cette contrainte.

> Sans journal, un incident se constate et ne s'explique pas.

---

## II. Trois questions, et rien d'autre

- Que s'est-il passé, sur quelle route, et avec quel résultat ?
- Pour qui, et depuis où ?
- Combien de temps cela a-t-il pris, et cela recommence-t-il ?

---

## III. Trois natures de lignes, un seul format

| Ligne | Écrite par | Ce qu'elle permet de répondre |
| --- | --- | --- |
| Accès | un middleware, une ligne par requête | quelle route, quel statut, en combien de temps |
| Applicatif | le code métier, aux points de décision | quelle règle s'est appliquée, sur quelle ressource |
| Sécurité | le contrôle d'accès, la limitation de débit | qui a tenté quoi, et si le refus est prononcé |

---

## IV. Un nom de champ est un contrat

- Renommer `statut` en `status` casse les recherches écrites avant.
- Aucun test ne tombe : la panne est dans **l'exploitation**, pas dans le code.
- Un statut rangé dans un champ se compte ; noyé dans du texte, il se cherche.

---

## V. Ce qu'un `print` ne permet pas

- Ni niveau, ni horodatage, ni nom d'émetteur : il ne s'éteint pas.
- Il ne se filtre pas : taire une ligne demande de toucher au code.
- Il ne dit pas qui parle : dix modules écrivent la même chaîne anonyme.
- Il ne se compte pas : une ligne libre se relit, elle ne s'agrège pas.

---

## VI. Une ligne libre ne se compte pas

```text
2027-01-19 10:12:04 POST /reservations 201 (7ms)
```

- Combien de requêtes ont échoué ? `grep " 500 "` semble répondre.
- Il compte aussi les requêtes de 500 millisecondes et les corps qui portent 500.
- Sur un statut rangé dans un champ, la question se répond par une comparaison.

---

## VII. Un middleware, une ligne pour toutes les routes

- Il reçoit la requête avant le routage et la réponse avant le départ.
- Il s'enregistre sur l'application, **pas sur une route** : six routes, une ligne.
- Il voit la méthode, le chemin, les en-têtes et le statut, pas la fonction exécutée.

---

## VIII. Le cycle, et l'endroit où la durée se mesure

![Le client entre dans le middleware, la durée démarre, le service traite, la ligne s'écrit au retour](assets/deck/m5c08-cycle-requete.svg)

---

## IX. L'ordre d'ajout décide de ce qu'on voit

![Le journal enveloppe le contrôle d'accès, qui ne peut donc pas refuser sans laisser de ligne](assets/deck/m5c08-ordre-middlewares.svg)

- Le dernier ajouté est le plus externe, donc celui qui s'exécute en premier.
- Un contrôle d'accès ajouté après lui refuse sans qu'aucune ligne ne soit écrite.

---

## X. Une exception ne passe pas par la ligne qui suit

![Sur une exception, la fonction sort avant l'écriture : la requête en échec ne laisse aucune ligne](assets/deck/m5c08-echec-muet.svg)

- Une erreur de validation Pydantic devient une réponse 422 : elle est journalisée.
- Une exception non traitée remonte à travers le middleware, sans ligne d'accès.
- Celle dont on a besoin est justement celle-là : journaliser l'échec, puis le relancer.

---

## XI. Trois décisions de mesure, aucune neutre

| Décision | Ce que l'autre choix produit |
| --- | --- |
| `time.perf_counter()` | `time.time()` recule à une synchronisation réseau : durée négative |
| compteur à la première instruction | la durée exclut le travail qu'on voulait mesurer |
| millisecondes entières | un flottant produit des lignes qui ne se comparent plus |

---

## XII. Le middleware, et sa ligne d'accès

```python
import logging
import time

from fastapi import Request, Response

journal = logging.getLogger("app.acces")


async def journaliser(request: Request, call_next) -> Response:
    """Ecrit une ligne d'acces par requete, avec sa duree."""
    debut = time.perf_counter()
    reponse = await call_next(request)
```

- La durée s'arrête quand la réponse est prête, **pas quand le client l'a reçue**.

<!--
Le formateur tape la fonction jusqu'au retour de l'appel, puis s'arrête : rien n'est encore écrit, et c'est volontaire.
Il fait nommer les deux points de mesure, puis demande ce qui se passerait si l'un des deux était déplacé après l'écriture.
Demander au groupe ce que contiendra le dictionnaire de champs, et lesquels serviraient à répondre à une question posée des mois plus tard.
Le piège est de lire ce chiffre comme la vitesse de l'application : il mesure le service, vu depuis le milieu de la chaîne, pas le parcours de l'usager.
-->

---

## La ligne d'accès, et ses quatre champs

```python
    champs = {
        "methode": request.method,
        "route": request.url.path,
        "statut": reponse.status_code,
        "duree_ms": int((time.perf_counter() - debut) * 1000),
    }
    journal.info("requete traitee", extra=champs)
    return reponse
```

<!--
La suite de la même fonction : le dictionnaire, l'écriture, le retour, que le formateur colle sous le bloc précédent dans le même fichier.
Il fait nommer les quatre champs et demande lequel manque pour relier cette ligne à celles d'une même requête.
Faire remarquer que le dictionnaire passé en complément range chaque valeur dans un champ, au lieu de la noyer dans le message.
Le piège est d'y mettre le chemin complet de l'adresse : il multiplie les valeurs distinctes et se paie à la mesure, plus tard.
-->

---

## XIII. Rien ne s'exécute sans l'enregistrement

```python
# app/main.py
from starlette.middleware.base import BaseHTTPMiddleware

from app.middlewares.journal import journaliser

app.add_middleware(BaseHTTPMiddleware, dispatch=journaliser)
```

- Sans cette ligne, la fonction existe et ne s'exécute jamais : aucune requête.
- Le lien se fait dans `main.py` : le middleware n'a pas à connaître l'application.

<!--
Le formateur définit la fonction, lance l'application et fait constater qu'aucune ligne n'apparaît : la fonction existe et n'est jamais appelée.
Il ajoute alors la ligne d'enregistrement et rejoue la requête devant le groupe.
Demander où cette ligne doit vivre, et pourquoi elle n'appartient pas au module du middleware lui-même.
Le piège est de chercher la panne dans le journal : sans enregistrement, rien n'est écrit du tout, et le silence se lit comme une absence de trafic.
-->

---

## XIV. Une ligne, un événement

- Un collecteur lit ligne par ligne : une entrée de dix lignes compte pour dix.
- L'URL complète, les en-têtes en bloc et le corps n'ont rien à y faire.
- L'agent utilisateur remplit le fichier sans jamais répondre à une question.
<div class="glossaire"><strong>URL</strong> : Uniform Resource Locator, adresse d'une ressource : schéma, hôte, chemin, paramètres.</div>

---

## XV. Le niveau décide de ce qui existe

- `INFO` pour les accès, `WARNING` pour l'anormal, `ERROR` pour l'interruption.
- Une route en `DEBUG` en production remplit le journal sans l'enrichir.
- Volume trop haut : la sonde de santé sort avant même la mesure.
- Volume ingérable : une ligne sur N, champ `echantillon: 10`.

---

## XVI. La forme se décide dans le formateur

```python
import json
import logging
from datetime import datetime

CHAMPS = ("methode", "route", "statut", "duree_ms", "request_id", "ip", "code")


class FormateurJSON(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        quand = datetime.fromtimestamp(record.created).astimezone()
        entree = {
            "horodatage": quand.isoformat(timespec="milliseconds"),
            "niveau": record.levelname,
            "logger": record.name,
            "message": record.getMessage(),
        }
```

- La forme change ici ; le code métier, lui, ne connaît que ses champs.

<!--
Le formateur définit la liste des champs puis la classe, et demande au groupe à quel endroit du projet chacun de ces deux blocs vit.
Il demande où se décide le format final, et fait nommer la ligne qui le produit.
Question à poser : que se passe-t-il si un champ de la liste est absent de l'enregistrement ?
Le piège est d'écrire la forme au moment de l'appel, ce qui la disperse dans tout le code et la rend impossible à changer d'un seul endroit.
-->

---

## Les champs recopiés, puis la ligne rendue

```python
        for champ in CHAMPS:
            if (valeur := getattr(record, champ, None)) is not None:
                entree[champ] = valeur
        return json.dumps(entree, ensure_ascii=False)
```

---

## XVII. La ligne obtenue, sur une création acceptée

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

- `ensure_ascii=False` garde les accents lisibles au lieu de les échapper.
- Un seul tenant : 263 caractères mesurés, un quart de kilo-octet par requête.
- Un refus y ajoute `code` : quelle règle a refusé, en un mot.

<!--
Le formateur fait lire une ligne réelle et demande combien de questions elle répond : la route, le statut, la durée, l'identifiant.
Il attire l'attention sur la taille d'un seul tenant, puis laisse le groupe calculer ce que cela donne sur un mois à deux cents requêtes par minute.
Demander ce qu'ajouterait un refus dans la même ligne, et quel champ le distingue d'une erreur.
Le piège est le corps de la requête : il n'est pas là, et il ne doit jamais y être.
-->

---

## XVIII. Un nom réservé se paie à la première requête

```python
journal.info("essai", extra={"message": "valeur"})
```

- `KeyError: "Attempt to overwrite 'message' in LogRecord"`, au premier appel.
- `name`, `levelname` et `asctime` sont réservés de la même façon.
- Un nom du domaine, `statut` ou `request_id`, passe sans difficulté.
- Le service démarre vert et échoue en production : rien ne se voit avant.

---

## XIX. Un identifiant généré ne relie rien hors du service

| Généré | Repris de l'appelant |
| --- | --- |
| `uuid.uuid4().hex`, 32 caractères hexadécimaux | un en-tête `X-Request-ID` posé par un proxy |
| unique, sans dépendance, dans un seul service | le même identifiant traverse toute la chaîne |
| ne relie rien hors du service | seule façon de suivre un geste de bout en bout |

---

## XX. Reprendre à un prix : la valeur vient du client

- Écrite telle quelle, quatre mille caractères possibles.
- Un retour à la ligne dans la valeur fabrique une fausse entrée.
- Un fragment de JSON recopié casse la lecture de l'outil.
- Deux contrôles avant l'écriture : la longueur et le jeu de caractères.
<div class="glossaire"><strong>JSON</strong> : JavaScript Object Notation, format texte à six types de valeur que l'API échange.</div>

---

## XXI. L'identifiant accepté, sinon généré

```python
import re
import uuid

from fastapi import Request

IDENTIFIANT_VALIDE = re.compile(r"[A-Za-z0-9._-]{1,64}")


def identifiant_de(request: Request) -> str:
    """Reprend l'identifiant de l'appelant s'il est acceptable, en genere un sinon."""
    fourni = request.headers.get("X-Request-ID", "")
    if IDENTIFIANT_VALIDE.fullmatch(fourni):
        return fourni
    return uuid.uuid4().hex
```

- Un identifiant fourni est une donnée d'entrée comme une autre.

<!--
Le formateur pose l'en-tête à la main dans un client et montre l'identifiant repris tel quel dans les lignes suivantes.
Il fait envoyer une valeur trop longue ou porteuse de caractères interdits, et fait constater que le repli génère un identifiant neuf.
Demander pourquoi une valeur fournie par l'appelant mérite le même contrôle que le corps de la requête.
Le piège est de la reprendre sans contrôle : elle finit écrite dans chaque ligne du journal, et parfois dans un fichier de traces.
-->

---

## XXII. Faire circuler sans changer les signatures

![L'en-tête reçu est contrôlé, posé dans la ContextVar, ajouté à chaque ligne, puis remis à zéro](assets/deck/m5c08-identifiant-circulation.svg)

- Une `ContextVar` est propre à la tâche asynchrone : deux requêtes ne se voient pas.

---

## XXIII. Une `ContextVar`, et un filtre sur le gestionnaire

```python
import contextvars
import logging

request_id: contextvars.ContextVar[str] = contextvars.ContextVar("request_id", default="-")


class InjecteIdentifiant(logging.Filter):
    """Ajoute l'identifiant de correlation a chaque enregistrement."""

    def filter(self, record: logging.LogRecord) -> bool:
        record.request_id = request_id.get()
        return True
```

- Le filtre s'attache une fois au gestionnaire, pas à chaque appel.
- Sans le `reset` du `finally`, une tâche de fond hérite de l'identifiant.
- L'identifiant repart dans un en-tête `X-Request-ID` que l'utilisateur peut citer.

<!--
Le formateur montre la variable de contexte et le filtre, puis demande pourquoi le filtre s'attache une seule fois et non à chaque appel.
Il fait suivre la valeur jusqu'à l'en-tête rendu à l'utilisateur, qui peut alors la citer au support.
Question à poser : que se passe-t-il si la remise à zéro du bloc de nettoyage manque ?
Le piège est la tâche de fond, qui hérite alors de l'identifiant d'une requête déjà terminée.
-->

---

## XXIV. Le cas de la fuite, et sa correction

```text
INFO validation echouee POST /auth/login corps={"email": "camille.martin@example.org", "password": <saisi>}
WARNING validation echouee route=/auth/login champs=en_email,en_password
```

- Le corps d'une requête ne s'écrit jamais : on veut les noms des champs fautifs.
- Les en-têtes ne s'écrivent pas en bloc : `Authorization` et `Cookie` sont des secrets.
- Masquer **par liste d'autorisation**, jamais par liste d'interdiction.

---

## XXV. Le journal manipule des données personnelles

- Une adresse IP est une donnée personnelle au sens du RGPD.
- Chaque réservation porte un `demandeur`, qui est un nom de personne.
- Ce nom met une donnée nominative dans un fichier non audité.
- N'écrire que ce qui répond à une question : route, statut, durée.

---

## XXVI. Anonymiser plutôt que supprimer

- Supprimer l'adresse empêche de distinguer un client qui martèle.
- Masquer la fin garde le réseau et perd ce qui désigne la machine.
- Vingt-quatre bits conservés **ne font pas une anonymisation** au sens juridique.
- Une empreinte calculée avec un secret gardé à part sert autant.

---

## XXVII. La fonction, et ses sorties

```python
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

- `82.64.12.37` devient `82.64.12.0` ; `192.168.1.42` devient `192.168.1.0`.
- Une adresse absente rend `inconnu`, une forme inattendue est rendue telle quelle.

<!--
Le formateur fait tourner la fonction sur trois entrées : une adresse IPv4, une IPv6 et une valeur absente.
Il fait passer une valeur qui n'est ni l'une ni l'autre des deux formes traitées, et demande si le résultat obtenu est un choix ou un oubli.
Demander au groupe ce que la fonction garantit, puis ce qu'elle ne garantit pas au sens juridique.
Le piège est de présenter ce masquage comme une anonymisation : la partie conservée suffit souvent à désigner une machine, et le texte le dit.
-->

---

<!-- _class: exercise -->

## XXVIII. Exercices du chapitre 08

Énoncés et corrigés : [exercices 19 à 21](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/08-journalisation-middleware.md#08-exercices).

- 19\. Trouver la fuite : la ligne qui publie ce qu'elle ne devrait pas.
- 20\. La ligne JSON : une par requête, avec l'échec compris.
- 21\. L'identifiant qui relie : le poser, le propager, le remettre.

---

<!-- _class: intercalaire -->
<!-- header: "09 - Healthchecks et disponibilité" -->
<!-- _header: "" -->

# 09 - Healthchecks et disponibilité



---

## I. Un processus démarré n'est pas un service disponible

![La vivacité ne touche rien et fait remplacer le conteneur ; la disponibilité lit la base et retire l'instance du trafic](assets/deck/m5c09-deux-sondes.svg)

- Entre les deux, il y a un schéma à créer, un port à écouter, un cache à remplir.
- C'est cette durée, où il tourne sans rendre service, que les sondes rendent visible.

---

## II. Vivant, pas prêt

![Trois états : le serveur écoute avant que la base ne soit prête, puis la disponibilité passe au vert et peut revenir à 503](assets/deck/m5c09-etats.svg)

- Un conteneur qui démarre tourne, **ne doit pas recevoir de trafic**, et rien n'est cassé.
- Une disponibilité à 503 pendant vingt secondes au démarrage n'est pas une panne.

---

## III. La sonde qui tue le service

![Le cycle : une sonde unique interroge la base, l'hébergeur tue, le redémarrage rejoue la migration et reverrouille la base](assets/deck/m5c09-boucle-redemarrage.svg)

- Une vivacité qui interroge la base **tue le service** : redémarrer ne répare rien.
- Le cycle s'aggrave à chaque tour, et la panne d'une dépendance devient une panne de l'API.

---

## IV. Le piège de temps

- Par défaut : démarrage sans fenêtre, contrôle toutes les 30 s, trois échecs.
- Un service qui met une minute à créer ses tables est déclaré mort avant de naître.
- La fenêtre de démarrage les absorbe : ses échecs ne comptent pas dans le quota.

---

## V. Qui agit sur le verdict

![Trois lecteurs du verdict : Docker marque, l'orchestrateur remplace, le compose évalue une fois au démarrage](assets/deck/m5c09-qui-agit.svg)

> Une sonde que personne n'écoute ne coûte que du bruit.

---

## VI. Deux routes, deux contrats

| Route | Question | Code quand tout va bien | Code sinon | Ce qu'elle touche |
| --- | --- | --- | --- | --- |
| `GET /health/live` | le processus répond-il ? | 200 | aucune réponse | rien |
| `GET /health/ready` | peut-on m'envoyer des requêtes ? | 200 | 503 | la base, en lecture seule |

---

## VII. Pourquoi la vivacité n'a aucun code d'échec

- Si le processus ne répond plus, la connexion échoue ou expire : c'est déjà un verdict.
- Lui faire rendre un code supposerait qu'il est encore capable de l'écrire.
- 503 et non 500 : le service est indisponible un moment, la demande est retentée.

---

## VIII. Le contrat minimal et la route de vivacité

```python
# app/routers/sante.py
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

```

<!--
Le formateur tape le début du fichier de santé et s'arrête après le modèle, en demandant ce que ce modèle sert à couvrir.
Il fait remarquer qu'un seul contrat portera les deux issues, celle qui va bien et celle qui se dégrade.
Demander au groupe ce que la route de vivacité touche, et ce qu'elle ne touche volontairement pas.
Le piège est d'interroger la base ici : on ferait tuer le service pour une panne qui ne le concerne pas.
-->

---

## La route de vivacité, ligne par ligne

```python
@router.get("/health/live", response_model=EtatSante)
def vivant() -> EtatSante:
    """Le processus répond. Aucune dépendance n'est interrogée ici."""
    return EtatSante(statut="ok")
```

---

## IX. La route de disponibilité, et son 503

```python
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

- `reponse: Response` ne change que le code : `EtatSante` reste le contrat des deux issues.
- `SELECT 1` sur une connexion déjà prête : la plus petite vérification possible.

<!--
Le formateur arrête la base, appelle la route et montre le 503 rendu avec un corps conforme au contrat.
Il fait remarquer que la réponse ne sert qu'à changer le code, jamais la forme, ce qui laisse un seul contrat à lire.
Demander ce que le répartiteur de charge fait d'un 503, puis ce qu'il ferait d'un 500.
Le piège est de laisser l'exception remonter : la sonde rendrait alors un code qu'aucun de ses lecteurs n'attend.
-->

---

## X. Pas l'enveloppe d'erreur du métier

- Une sonde est lue par une machine, jamais affichée à un usager.
- Son échec **n'est pas un refus métier** : personne n'a demandé une réservation.
- Un corps de sonde est public : aucune adresse de base, aucune version.
- `base: indisponible` suffit à un répartiteur de charge.

---

## XI. Trois choses qu'une sonde n'a pas le droit de faire

- Aucune écriture : elle transformerait la surveillance en générateur de charge.
- Aucun calcul lourd : elle échouerait à cause de sa propre lenteur.
- Aucune exception non attrapée : elle rendrait 500, un autre code, un autre sens.

---

## XII. Une sonde tourne en boucle, même service chargé

- Ce régime est ce qui interdit les trois gestes précédents.
- Sur SQLite, l'attente par défaut sur un fichier verrouillé est de cinq secondes.
- Trop long pour une sonde appelée toutes les dix secondes.
- Cela se règle **à la création du moteur, pas dans la route**.

---

## XIII. La sonde dans l'image, et qui la lance

```dockerfile
# image python:3.12-slim, application servie sur le port 8000
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
    CMD python -c "import urllib.request; \
        urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- Le contrôle tourne dans le conteneur : `127.0.0.1`, le port interne, jamais l'hôte.
- Le code de sortie fait le verdict : 0 pour un conteneur sain, 1 malade, 2 réservé.

<!--
Le formateur construit l'image puis interroge l'inspection du conteneur pour lire l'état de santé et son historique.
Il fait arrêter le processus pour montrer le verdict passer au rouge et le compteur d'échecs remonter.
Demander au groupe combien de temps le verdict met à changer, et ce que cela implique pour une alerte posée dessus.
Le piège est de viser la machine hôte depuis le conteneur : l'intérieur ne la voit pas, et la sonde échouerait pour une adresse.
-->

---

## XIV. Cinq options, un verdict

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Option | Valeur par défaut | Ce qu'elle règle |
| --- | --- | --- |
| `--interval` | 30s | temps entre deux contrôles |
| `--timeout` | 30s | durée au-delà de laquelle un contrôle compte comme échec |
| `--start-period` | 0s | fenêtre de démarrage dont les échecs ne comptent pas |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Option | Valeur par défaut | Ce qu'elle règle |
| --- | --- | --- |
| `--start-interval` | 5s | cadence des contrôles pendant cette fenêtre |
| `--retries` | 3 | nombre d'échecs consécutifs avant de conclure |

</div>

</div>

---

## XV. Pas de client HTTP dans une image `slim`

- `python:3.12-slim` n'a ni `curl` ni `wget` : d'où la forme `python -c`.
- Installer un client HTTP pour la sonde ajoute une dépendance et une surface d'attaque.
- Quand `curl` est présent, il s'emploie avec `-f`, **sinon il sort en 0 sur un 500**.

---

## XVI. Une sonde héritée est une sonde qu'on n'a pas relue

- Seule la dernière instruction `HEALTHCHECK` prend effet.
- `HEALTHCHECK NONE` désactive celle qu'une image de base aurait laissée.

---

## XVII. Le compose reprend les mêmes réglages

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| `Dockerfile` | `compose.yaml` |
| --- | --- |
| `--interval` | `interval` |
| `--timeout` | `timeout` |
| `--start-period` | `start_period` |

</div>

<div style="flex: 1 1 0; min-width: 0">

| `Dockerfile` | `compose.yaml` |
| --- | --- |
| `--start-interval` | `start_interval` |
| `--retries` | `retries` |
| `HEALTHCHECK NONE` | `disable: true` |

</div>

</div>

La déclaration du compose remplace celle de l'image.

---

## XVIII. `depends_on` en forme longue : trois conditions

| Condition | Ce qu'elle attend |
| --- | --- |
| `service_started` | que le conteneur soit lancé, valeur par défaut |
| `service_healthy` | que sa sonde passe : seule condition qui consulte une sonde |
| `service_completed_successfully` | qu'il se termine sans erreur |

---

## XIX. `depends_on` n'est pas une surveillance

- Compose évalue la condition **une fois**, puis ne retire rien si la dépendance tombe malade.
- Ici, aucune cible : la base est un fichier SQLite, pas un service.
- L'attente est portée par la commande : `python -m app.db.init`, puis le serveur.
- Le port n'ouvre donc qu'après la migration : ni vivant ni prêt, vu du dehors.

---

## XX. Vivant mais pas prêt se voit au redémarrage

- Cet état suppose un serveur qui répond déjà et une base qui ne suit plus.
- Ici, il s'observe quand un autre processus tient le fichier SQLite en écriture.

---

## XXI. Un 200 ne dit rien de la justesse

- Une route peut rendre une liste vide parce que la requête a porté sur la mauvaise table.
- La sonde verte ne verra rien : elle n'appelle pas cette route.
- Son contrat porte sur **la capacité à répondre**, pas sur la justesse du contenu.

---

## XXII. La latence se mesure, elle ne se sonde pas

- Une sonde qui tolère trois secondes déclare sain un service qui met deux secondes.
- La latence est une série de valeurs, pas un verdict binaire.

---

## XXIII. Trois instruments, trois lecteurs

![La sonde est lue par la plateforme, le journal par une personne, la métrique par un seuil](assets/deck/m5c09-trois-lecteurs.svg)

---

## XXIV. Le chemin de santé quitte le journal d'accès

- Une sonde toutes les dix secondes par instance remplit le journal d'accès.
- Le chemin de santé s'en filtre, et n'y revient que sur un 503 : un fait.

---

<!-- _class: exercise -->

## XXV. Exercices du chapitre 09

Énoncés et corrigés : [exercices 22 et 23](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/09-healthchecks.md#09-exercices).

- 22\. Les deux sondes : deux routes, deux contrats, deux réactions.
- 23\. Vivant mais pas prêt : rendre l'état observable de l'extérieur.

---

<!-- _class: intercalaire -->
<!-- header: "10 - Métriques et alerting" -->
<!-- _header: "" -->

# 10 - Métriques et alerting : perspectives



---

## I. Le modèle RED, en trois axes

![Les quatre angles du modèle RED, dont la saturation h:200](assets/modele-red.svg)

| Axe | Question posée | Ce qu'il ne dit pas |
| --- | --- | --- |
| débit | le service est-il sollicité | si les réponses sont bonnes |
| erreurs | quelle part des requêtes échoue | si le service est lent |
| durée | combien de temps attend l'usager | pourquoi il attend |

Les trois se lisent ensemble : **un débit stable peut recouvrir 30 % d'erreurs**.

---

## II. Quand une seule mesure est posée, c'est la durée

- Une réponse à 200 en trois secondes reste une réponse à 200.
- Pour l'usager qui clique deux fois, c'est une panne.
- Le débit ne devient lisible qu'une fois la durée connue.
- Un tableau vert peut cacher une dégradation que tout le monde ressent.

---

## III. Les refus métier ne sont pas des erreurs

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Réponse du service | Code | Est-ce une panne |
| --- | --- | --- |
| une salle déjà connue | 409 | non |
| une salle déjà prise | 409 | non |
| un effectif au-dessus de la capacité | 409 | non |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Réponse du service | Code | Est-ce une panne |
| --- | --- | --- |
| une annulation hors délai | 409 | non |
| une exception non rattrapée | 5xx | oui |

</div>

</div>

Le taux d'erreur compte ce que le service n'a pas su produire.

---

## IV. La saturation, l'angle mort de RED

- RED garde trois des quatre signaux dorés de Google.
- La saturation se mesure **sur la ressource, pas sur le service**.
- Une jauge de requêtes en cours ou de fichier complète RED sans le doubler.
- Un service peut ralentir pour une raison que RED ne montrera jamais.

---

## V. Un seuil rond ne veut rien dire

- 80 % ne se déclenche jamais, ou tous les jours jusqu'à l'indifférence.
- Un seuil se choisit pour **la décision qu'il provoque**, pas pour sa valeur.
- À deux secondes, il dit : au-delà, l'usager recommence son geste.
- À cinquante millisecondes, il sonne toujours et n'apprend rien.

---

## VI. Trois questions avant de poser un seuil

| Question | Ce qu'elle fixe | Réponse courante |
| --- | --- | --- |
| seuil de quoi | la mesure et la route visée | un 95e centile de lecture |
| sur quelle fenêtre | ce que la mesure regarde | cinq minutes glissantes |
| pendant combien de temps | ce qui fait une tendance | dix minutes de confirmation |

Une minute bondit au premier refus, une heure absorbe un incident entier.

---

## VII. Alerter sur le symptôme, pas sur la cause

| Sur quoi on alerte | Ce qui se passe | Ce que fait la personne |
| --- | --- | --- |
| plus de 2 % d'erreurs depuis dix minutes | des usagers sont refusés | elle cherche la cause |
| 95e centile au-dessus de deux secondes | des usagers attendent | elle cherche la cause |
| processeur au-dessus de 80 % | peut-être rien | elle regarde, puis se recouche |

Une alerte de cause consomme la même attention et apprend à ignorer les autres.

---

## VIII. Une règle sans destinataire n'existe pas

- Prometheus évalue les règles et laisse les alertes en attente.
- Alertmanager les groupe, les atténue et les envoie à un canal.
- Le destinataire est un canal d'équipe, **jamais une boîte personnelle**.
- Le premier sans le second, c'est une lettre sans adresse.

---

## IX. Trois signaux, trois questions

| Signal | Question | Forme | Coût |
| --- | --- | --- | --- |
| journal | que s'est-il passé sur cette requête | lignes horodatées | proportionnel au trafic |
| métrique | combien, dans quelle proportion | nombres agrégés | fixe par série |
| trace | où le temps s'est perdu | segments horodatés | échantillonné |

La question décide du signal, et aucun des trois ne remplace les autres.

---

## X. L'identifiant de corrélation est le fil

![Le journal et la trace portent le même identifiant ; la métrique ne peut pas le porter](assets/deck/m5c10-trois-signaux.svg)

- Une ligne de journal le porte, une trace aussi.
- C'est lui qui mène d'une alerte à la requête qui l'a provoquée.
- Une métrique compte des milliers de requêtes et **n'en raconte aucune**.

---

## XI. Ce qu'une trace coûte

- La trace se paie au volume et se règle par échantillonnage.
- Une requête sur cent, ou seulement celles qui dépassent un seuil.
- L'échantillon garde les cas intéressants et perd la vue d'ensemble.
- Sur un service unique, elle apprend peu : elle sert dès le deuxième service.

---

## XII. Un journal ne compte pas

- Le middleware du chapitre précédent écrit déjà statut et durée en JSON.
- Ces lignes disent ce qui s'est passé, **jamais combien de fois**.
- Compter demande de lire chaque ligne et d'extraire un champ.
- Une heure : un script ; un mois : une base ; un trimestre : un projet.

---

## XIII. La même question, posée à un histogramme

- Les durées sont rangées en seaux au moment de l'écriture.
- Le nombre au-dessus d'une seconde est déjà compté.
- La réponse est une soustraction, pas un parcours de chaque ligne.
- Un point toutes les quinze secondes décrit une tendance.

---

## XIV. Ce qu'un journal coûte quand on le garde

| Échelle | Calcul | Résultat |
| --- | --- | --- |
| une ligne | quelques centaines d'octets | environ 400 octets |
| un jour | 200 requêtes par minute | 288 000 lignes |
| un mois | trente jours | 8,6 millions de lignes |
| un mois en octets | 400 octets par ligne | environ 3,5 milliards |

Il se garde, à condition de le vouloir : disque, sauvegarde, moteur de recherche.

---

## XV. Écrire autre chose, pas écrire moins

- Le journal garde le rare et l'explicatif : erreurs, refus, parcours.
- La métrique garde ce qui est fréquent : un statut, une durée, un comptage.
- Un journal qui porte tout le trafic finit échantillonné ou purgé.
- Le choix se fait à la conception, pas sous le disque plein.

---

## XVI. Quatre types, quatre façons de lire

| Type | Sens de variation | Comment on le lit |
| --- | --- | --- |
| compteur | croît, repart de zéro au redémarrage | par sa vitesse : `rate()` |
| jauge | monte et descend librement | telle quelle |
| histogramme | croît, rangé par seaux de valeur | ses seaux, puis un quantile |
| résumé | quantiles calculés dans le processus | ses quantiles, non agrégeables |

Un mauvais type **ne casse rien** : il donne des chiffres faux.

---

## XVII. Lire un compteur : une vitesse, pas un total

```text
increase(http_requests_total[5m])   # les evenements de cinq minutes
rate(http_requests_total[5m])       # le meme nombre, divise par la duree
```

- Il ne décroît jamais, sauf remise à zéro du processus, et `rate()` la reconnaît.
- Fenêtre trop courte, la courbe saute ; trop longue, l'alerte arrive après coup.
- Cinq minutes de fenêtre, dix de confirmation : le réglage courant.

---

## XVIII. Une jauge dit l'instant, et rien entre deux relevés

- Requêtes en cours, taille du fichier SQLite, nombre de salles.
- Elle se lit directement, sans transformation.
- Relevée toutes les quinze secondes, elle ignore la pointe intermédiaire.
- Une valeur qui monte ne dit pas à elle seule que le service souffre.

---

## XIX. Un résumé ne s'additionne pas

- Ses quantiles sont calculés dans le processus, donc figés.
- La moyenne de deux 95e centiles **n'est pas** le 95e centile de l'ensemble.
- Sur une API déployée en plusieurs conteneurs, le défaut est rédhibitoire.
- L'histogramme le remplace, parce que ses seaux, eux, s'additionnent.

---

## XX. Ce qu'un histogramme écrit

```text
# HELP http_request_duration_seconds Duree des requetes HTTP servies.
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{route="/reservations/{id}",le="0.1"} 1794
http_request_duration_seconds_bucket{route="/reservations/{id}",le="0.5"} 1858
http_request_duration_seconds_bucket{route="/reservations/{id}",le="1.0"} 1866
http_request_duration_seconds_bucket{route="/reservations/{id}",le="+Inf"} 1868
http_request_duration_seconds_sum{route="/reservations/{id}"} 92.4
http_request_duration_seconds_count{route="/reservations/{id}"} 1868
```

Trois séries pour une même mesure : les comptes par borne, la somme, le nombre.

<!--
Le formateur fait lire le corps et demande combien de séries portent la même mesure.
Il fait constater que les seuils sont nommés par leur borne, et que le dernier vaut l'infini, donc le compte total.
Demander au groupe comment lire une durée au 95e centile à partir de ces seaux, et pourquoi c'est une estimation.
Le piège est de lire chaque seuil comme une tranche : ils se contiennent les uns les autres, et la distribution obtenue serait fausse tout en restant crédible.
-->

---

## XXI. Les seaux sont cumulatifs

![Chaque seau contient les précédents, et le seau plus l'infini vaut exactement le nombre total d'observations](assets/deck/m5c10-seaux-cumulatifs.svg)

- `le="0.5"` contient aussi les requêtes de `le="0.1"`, et `+Inf` vaut `_count`.
- Lire chaque seau comme sa tranche donne une distribution **fausse et crédible**.

---

## XXII. Choisir les bornes

- Elles se fixent à l'instrumentation, pas au moment de la requête.
- Sur l'API : 0,05, 0,1, 0,25, 0,5, 1, 2,5 et 5 secondes, plus `+Inf`.
- Une dizaine suffit, serrées là où se joue la décision : autour de la seconde.
- `histogram_quantile` interpole dans le seau : 480 ms est une estimation.

---

## XXIII. Ce qu'un 95e centile ne dit pas

- Cinq pour cent des requêtes ont attendu plus, sans dire combien.
- Les pires cas peuvent être à quatre secondes comme à quarante.
- Pour voir la queue, on lit les seaux ou un quantile plus haut.
- Un 95e centile toutes routes confondues est tiré par la plus fréquentée.

---

## XXIV. Une moyenne cache exactement ce qu'on cherche

![Mille requêtes dont dix très lentes : la moyenne reste basse, les centiles gardent la queue](assets/deck/m5c10-moyenne-quantile.svg)

- Sur mille requêtes dont dix durent trente secondes, elle reste sous la seconde.
- Les tableaux de bord sérieux affichent médiane, 95e et 99e, **rarement une moyenne**.

---

## XXV. Un quantile sur trop peu de requêtes est du bruit

- Sur une route appelée trois fois en cinq minutes, le 99e est la plus lente.
- Une alerte posée dessus se déclenche au hasard.
- Le remède n'est pas statistique : une route à trafic réel.
- Ou une fenêtre assez longue pour contenir assez de requêtes.

---

## XXVI. Prometheus vient chercher, l'application n'envoie rien

![L'application expose, Prometheus tire et évalue, Alertmanager relaie vers un canal](assets/deck/m5c10-collecte-tirage.svg)

- La collecte interroge `/metrics` à intervalle régulier et horodate les points.
- Une application arrêtée ne produit rien : la courbe s'arrête au lieu de tomber.

---

## XXVII. Une ligne par échantillon, en texte

```text
# HELP http_requests_total Nombre de requetes HTTP servies.
# TYPE http_requests_total counter
http_requests_total{route="/salles",methode="GET",statut="200"} 412
http_requests_total{route="/reservations",methode="POST",statut="201"} 198
http_requests_total{route="/reservations/{id}",methode="DELETE",statut="200"} 34
```

`# HELP` décrit, `# TYPE` déclare, le corps s'annonce en `text/plain; version=0.0.4`.

---

## XXVIII. Trois règles qui rendent le format lisible

- Une combinaison de nom et d'étiquettes ne s'écrit qu'une fois par réponse.
- Deux lignes identiques rendent la collecte indéfinie.
- Le nom porte son unité : `_seconds`, `_total`, `_bytes`.
- Une étiquette qui porte du texte libre est un **journal déguisé**.

---

## XXIX. Compter, sans dépendance externe

```python
# app/metrics.py : le compteur, sans bibliotheque.
from threading import Lock

_COMPTEURS: dict[tuple[str, tuple[tuple[str, str], ...]], int] = {}
_VERROU = Lock()


def incrementer(nom: str, etiquettes: dict[str, str]) -> None:
    """Ajoute un au compteur designe par son nom et ses etiquettes triees."""
    cle = (nom, tuple(sorted(etiquettes.items())))
    with _VERROU:
        _COMPTEURS[cle] = _COMPTEURS.get(cle, 0) + 1
```

- Sans le verrou, deux requêtes simultanées perdent une incrémentation, sans erreur.

<!--
Le formateur écrit le compteur sans bibliothèque et demande ce qui manque pour que deux requêtes simultanées ne perdent pas d'incrémentation.
Il fait constater que la clé trie les étiquettes, sans quoi deux ordres d'appel feraient deux séries distinctes pour la même mesure.
Question à poser : que devient ce dictionnaire au redémarrage du processus, et est-ce grave ici ?
Le piège est le verrou oublié : il ne provoque aucune erreur, il fausse les comptes en silence.
-->

---

## XXX. Rendre, à la suite du compteur

```python
# app/metrics.py : rendre le corps attendu par une collecte.
def rendre() -> str:
    """Rend le corps texte attendu par une collecte Prometheus."""
    lignes: list[str] = []
    for (nom, etiquettes), valeur in sorted(_COMPTEURS.items()):
        paires = ",".join(f'{c}="{v}"' for c, v in etiquettes)
        lignes.append(f"{nom}{{{paires}}} {valeur}")
    return "\n".join(lignes) + "\n"
```

- Le format est du texte : deux fonctions suffisent, aucune bibliothèque cliente.

<!--
Le formateur ajoute la fonction de rendu et fait relire les lignes produites à voix haute, une par une.
Il fait remarquer l'ordre trié, qui rend la sortie stable et comparable d'une collecte à l'autre.
Demander ce qu'ajouterait un en-tête de type, et pourquoi la collecte s'en sert avant de lire le corps.
Le piège est le format : une virgule de trop ou une accolade mal fermée fait rejeter le corps, souvent sans message utile.
-->

---

## XXXI. La route qui sert les mesures

```python
# app/routes/metrics.py
from fastapi import APIRouter, Response

from app.metrics import rendre

router = APIRouter()


@router.get("/metrics", include_in_schema=False)
def metriques() -> Response:
    """Rend les mesures au format texte attendu par la collecte."""
    return Response(content=rendre(), media_type="text/plain; version=0.0.4")
```

- `include_in_schema=False` : la route ne paraît pas dans la documentation.
- Elle décrit les routes, les volumes et le taux d'erreur de l'API.
- Exposée sur l'internet, elle rend public ce que personne n'a besoin de savoir.

<!--
Le formateur ouvre la route dans un navigateur et montre le corps texte servi tel quel.
Il fait remarquer l'option qui retire la route de la documentation, et demande ce que cela évite.
Question à poser : que voit un inconnu qui atteint cette adresse depuis l'extérieur ?
Le piège est de la laisser ouverte : ce qu'elle publie suffit à cartographier le service, et sert autant l'exploitant que l'attaquant.
-->

---

## XXXII. Une étiquette ne décore pas, elle multiplie

- Chaque valeur distincte crée une série, avec son stockage et son index.
- La cardinalité est ce produit, et c'est elle qui **fait tomber une plateforme**.
- Une valeur qui vient de l'usager n'entre jamais dans une étiquette.

---

## XXXIII. Le calcul de tête sur l'API

![Six routes et trois familles de statut tiennent en dix-huit séries ; un identifiant par objet n'a plus de borne](assets/deck/m5c10-cardinalite.svg)

- Six routes, trois familles de statut : dix-huit séries.
- Un identifiant de réservation sur deux mille objets : trente-six mille séries.
- Le chemin brut au lieu du gabarit : le nombre **cesse d'avoir une borne**.

---

## XXXIV. Ce qu'une étiquette a le droit de porter

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Étiquette | Cardinalité | Verdict |
| --- | --- | --- |
| `route` en gabarit | six valeurs | admise |
| `methode` | trois valeurs | admise |
| `statut` | une dizaine de codes | admise |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Étiquette | Cardinalité | Verdict |
| --- | --- | --- |
| chemin brut | une valeur par ressource | interdite |
| identifiant de réservation | une valeur par objet | interdite |
| adresse client ou courriel | illimitée, et personnelle | interdite |

</div>

</div>

Le gabarit se construit à la déclaration de la route.

---

## XXXV. Une étiquette par question à laquelle on peut répondre

- `route` dit quelle route ralentit, `statut` distingue une erreur d'un refus.
- Le nom de la machine n'intéresse que si deux instances diffèrent.
- Une étiquette par question, **aucune par information qu'on aimerait avoir**.

---

## XXXVI. Trois métriques couvrent RED, une quatrième le métier

```python
# app/metrics.py : les noms et les etiquettes, sans l'instrumentation.
REQUETES = "http_requests_total"                 # compteur, {route, methode, statut}
DUREES = "http_request_duration_seconds"         # histogramme, {route}
EN_COURS = "http_requests_inprogress"            # jauge, {route}
RESERVATIONS_ACTIVES = "reservations_actives"    # jauge, sans etiquette
```

- La durée est découpée par route, jamais par statut.

---

## XXXVII. Ce que chaque métrique porte

| Métrique | Type | Étiquettes | Ce qu'elle apporte |
| --- | --- | --- | --- |
| `http_requests_total` | compteur | route, methode, statut | débit et taux d'erreur |
| `http_request_duration_seconds` | histogramme | route | la durée, non coupée par statut |
| `http_requests_inprogress` | jauge | route | la saturation absente de RED |
| `reservations_actives` | jauge | aucune | une API vivante, pas juste qui répond |

`reservations_actives` compte les réservations en cours à chaque collecte.

---

## XXXVIII. Le point d'appel, dans le middleware

```python
# app/middlewares/metriques.py
from time import perf_counter

from starlette.requests import Request

from app.metrics import DUREES, REQUETES, incrementer, observer


async def mesurer_requete(request: Request, call_next):
    debut = perf_counter()
    reponse = await call_next(request)
    route = request.scope.get("route")
    gabarit = route.path if route is not None else "sans-route"
    incrementer(REQUETES, {"route": gabarit, "methode": request.method,
                           "statut": str(reponse.status_code)})
    observer(DUREES, {"route": gabarit}, perf_counter() - debut)
    return reponse
```

<!--
Le formateur branche le middleware et relance la collecte pour faire apparaître les séries.
Il fait suivre la ligne qui lit la route reconnue, et demande la différence avec le chemin réellement appelé.
Demander ce qui arrive sur une réponse 404, où aucune route n'a été reconnue.
Le piège est d'utiliser l'adresse brute : le nombre de séries cesse alors d'avoir une borne, et la plateforme tombe pour cette raison.
-->

---

## XXXIX. Le gabarit vient de la route reconnue

- `request.scope.get("route").path` rend le gabarit, pas le chemin appelé.
- Un 404 n'a pas de route : l'étiquette retombe sur `sans-route`.
- `request.url.path` ferait entrer un chemin d'inconnu dans l'étiquette.
- Cette ligne empêche la cardinalité d'exploser.

---

## XL. Une règle évaluée n'est pas une alerte reçue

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

- `group_by` rassemble les alertes qui partagent un nom.
- `group_wait: 30s` laisse arriver les voisines dans le même message.
- `repeat_interval: 4h` relance tant que la condition tient.
- Sans relance, une alerte ignorée le premier jour le reste le troisième.

<!--
Le formateur fait lire le fichier, puis demande où l'alerte est effectivement envoyée : la réponse est dans le destinataire, pas dans la règle.
Il fait remarquer le regroupement et le délai d'attente, qui évitent un message par alerte.
Question à poser : que se passe-t-il sans intervalle de répétition, sur une condition qui dure trois jours ?
Le piège est une règle parfaite sans destinataire : elle s'évalue, reste en attente, et personne n'apprend rien.
-->

---

## XLI. La règle, écrite pour être lue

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
          resume: "95e centile au-dessus de 2 s sur GET /reservations/{id}"
          premiere_verification: "verrous sur le fichier SQLite"
          procedure: "https://exemple.invalid/runbook/reservations-lentes"
```

<!--
Le formateur lit l'expression du symptôme jusqu'au seuil et fait nommer ce qu'elle mesure : une durée vue par l'usager, pas l'état d'une machine.
Il fait remarquer le délai de confirmation, qui interdit de sonner sur une pointe de trafic.
Demander au groupe ce qu'un lecteur pressé trouve dans les annotations, et ce qu'il ferait sans elles.
Le piège est d'y écrire une consigne vague : sans première vérification ni procédure, l'alerte ne fait que réveiller quelqu'un.
-->

---

## XLII. Ce que la règle donne à voir

- L'expression porte sur un symptôme : la durée vue par l'usager.
- `for: 10m` interdit de sonner sur une pointe de trafic.
- Les annotations contiennent de quoi agir, sans quoi l'alerte est du bruit.
- Le message dit ce qui est cassé et où, depuis quand, et la première vérification.

---

## XLIII. Les pièces entre la mesure et la personne

| Pièce | Rôle | Ce qu'elle n'est pas |
| --- | --- | --- |
| collecte | interroger `/metrics` et horodater | un agent qui comprend le métier |
| stockage | garder les séries, avec une rétention | une archive de conformité |
| affichage | dessiner des courbes | un outil de diagnostic |
| distribution | grouper et envoyer les alertes | un système de tickets |

Chaque pièce ajoute un service à exploiter, sauvegarder et surveiller.

---

## XLIV. La rétention décide du disque

- Une série relevée toutes les quinze secondes : 5 760 points par jour.
- 172 800 points sur un mois, beaucoup pour trente mille séries.
- Un mois suffit à diagnostiquer ; l'année relève d'un bilan.
- Une pile montée puis abandonnée n'apprend rien.

---

## XLV. Quatre panneaux, une ligne

| Panneau | Requête | Ce qu'on y lit |
| --- | --- | --- |
| débit | somme des `rate()` par route | la charge et son changement de forme |
| erreurs | rapport entre erreurs et total | la part réellement refusée |
| durée | trois quantiles : 50e, 95e, 99e | l'attente ordinaire et sa queue |
| saturation | jauge des requêtes en cours | l'embouteillage, avant la panne |

Un intervalle d'une heure par défaut, les seuils tracés sur la même courbe.

---

## XLVI. Une page, dix secondes

- Le tableau se conçoit pour le moment où on le consulte, pas pour sa beauté.
- Une page qui demande de faire défiler pendant un incident est un rapport.
- Courbes par route et histogrammes détaillés sont des vues de diagnostic.
- Elles s'ouvrent après qu'une alerte a désigné un coupable.

---

## XLVII. Ce que le chapitre n'installe pas

- Un service de métriques suppose des objectifs de service écrits.
- Puis une astreinte, une rétention, un disque dimensionné.
- Aucun de ces quatre sujets n'appartient à trois jours de cours.
- Ce qui reste : agréger le journal, garder la sonde.

---

<!-- _class: exercise -->

## XLVIII. Exercice du chapitre 10

Énoncé et corrigé : [exercice 24](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/10-metriques-alerting.md#10-exercices).

- 24\. Une métrique, un seuil, un message : choisir les trois et justifier le destinataire.

---

## XLIX. Le TP-03, en trois jalons

| Jalon | Ce qui est livré | Ce qui le clôt |
| --- | --- | --- |
| 1 | typage, `pyproject.toml`, Ruff, hooks | les contrôles passent en local |
| 2 | deux pipelines, image étiquetée, retour arrière | l'intégration est verte |
| 3 | journal corrélé, deux sondes, un `compose.yaml` | le jalon 2 est vert |

Énoncé : [TP-03, industrialiser et préparer l'exploitation d'une API](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/11-TP-03-industrialisation.md)

---

## L. Le point de départ du TP-03

- Le rendu est votre dépôt du TP précédent, mis à jour.
- Même projet, même contrat : deux tables, six routes.
- Les refus tiennent sous une enveloppe unique : 404, 409, 422.
- Il sert à produire les traces du jalon 3, par des appels réels.

---

## LI. Les six routes du contrat

```text
GET    /salles
POST   /salles
POST   /reservations
GET    /salles/{salle_id}/reservations
GET    /reservations/{reservation_id}
DELETE /reservations/{reservation_id}
```

<!--
Le formateur fait recopier les six lignes et demande quelles sont les deux ressources, et combien de routes chacune porte.
Il fait remarquer l'absence de préfixe et le gabarit entre accolades des deux routes de lecture.
Demander au groupe où se trouve la création d'une réservation, et pourquoi elle ne dépend pas de la salle dans l'adresse.
Le piège est de ranger la lecture des réservations d'une salle sous la ressource réservation : l'adresse dit le contraire.
-->

---

## LII. Deux tables, deux jeux de contraintes

| Table | Colonnes | Contrainte |
| --- | --- | --- |
| `salle` | `nom`, `capacite` | nom de 1 à 60 caractères, capacite de 1 à 500 |
| `reservation` | `salle_id`, `debut`, `fin`, `demandeur`, `effectif` | une fin strictement postérieure au début |

---

## LIII. Le jeu de données du TP

- Deux salles : Atelier en 8 places, Amphithéâtre en 60.
- Trois réservations réparties sur les 11 et 12 janvier 2027.
- Trois appels suffisent : une requête acceptée, un refus métier, une lecture.
- Ce qui manque au départ : un vérificateur, une configuration de style, une suite portable.

---

## LIV. La chaîne de contrôle, et ce que chaque barrière laisse passer

<div style="display: flex; gap: 1.5em; align-items: flex-start">

<div style="flex: 1 1 0; min-width: 0">

| Barrière | Ce qu'elle arrête | Ce qu'elle laisse passer |
| --- | --- | --- |
| crochet de commit | un type faux, un import mal rangé | ce qu'un collègue pousse sans l'installer |
| pipeline d'intégration | les mêmes défauts, sur tout le dépôt | ce que la suite ne teste pas |
| registre d'images | une livraison qu'on ne saurait retrouver | la justesse de ce que l'image fait |

</div>

<div style="flex: 1 1 0; min-width: 0">

| Barrière | Ce qu'elle arrête | Ce qu'elle laisse passer |
| --- | --- | --- |
| sonde | un processus mort, une base illisible | le métier : une réservation aboutit |
| journal | l'incident qu'on ne saurait raconter | ce qui n'a pas été écrit |

</div>

</div>

---

## LV. Aucune barrière ne remplace la suivante

- Un crochet ne voit que ce qu'un commit prépare.
- Un pipeline voit le dépôt, jamais l'état d'un service lancé.
- Une sonde dit que le processus répond, pas qu'une réservation se crée.
- Les deux premières sont l'intégration continue, la troisième la livraison.

---

## LVI. Une image, pas un commit

- En exploitation, ce qui tourne est **une image, pas un commit**.
- Un `git revert` fabrique un commit qu'il faut reconstruire, tester, étiqueter.
- L'image précédente est déjà au registre et n'attend qu'un `pull`.
- Une étiquette ne se réécrit jamais : le retour arrière deviendrait faux.

---

## LVII. Trois commandes, trois preuves

```text
python -m app.db.init
uvicorn app.main:app
python -m pytest
```

- Elles fonctionnent depuis la racine d'un clone neuf.
- `preuves/journal.jsonl` porte les lignes recopiées telles quelles.
- `preuves/sondes.txt` porte les deux réponses, code et corps.
- `preuves/retour-arriere.md` dit ce que le retour ne répare pas.

---

## LVIII. La note de fin de module

- `NOTE-FIN-DE-MODULE.md` tient en une page et quatre paragraphes.
- Ce que le dépôt fait, ce qui a été exécuté, ce qui ne l'a pas été et pourquoi.
- L'étiquette livrée, celle vers laquelle on reviendrait, ce qu'on ferait ensuite.
- Le deuxième paragraphe est celui qu'on lit en premier.

---

## LIX. La relecture, et les secrets

- Le tag `tp-03` se pose sur le dernier commit du jalon 3, et sur lui seul.
- Un dépôt qui **fait moins et le prouve** vaut mieux qu'un dépôt qui annonce tout.
- Aucun secret dans le dépôt ni dans l'historique.
- `docker compose config` affiche les valeurs résolues : ne se colle pas.

---

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- Un défaut se reproduit, une préférence se tranche, une convention se cite.
- Les contrôles mécaniques tournent sans nous : au commit, puis sur un runner.
- Une image se construit en deux étages, s'étiquette, et se remplace sans reconstruire.
- Un service s'observe par son journal, ses sondes et trois axes de mesure.
- La suite du parcours : OWASP et la sécurité des applications et des API.
