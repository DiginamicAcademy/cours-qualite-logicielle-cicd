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
header: "Module 5 - Qualité logicielle, CI/CD et monitoring"
footer: "![height:20px](assets/Logo-diginamic-color-blk.png)"
---

<!-- _class: lead -->
<!-- _header: "" -->
<!-- _paginate: false -->

# Qualité logicielle, CI/CD et monitoring

## Module 5 - Du contrôle au service observé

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

Le module travaille sur un seul dépôt, celui de l'API de réservation, et ne le remplace jamais.

- Deux ressources, six routes, trois refus métier, une base SQLite.
- La suite de tests du module précédent passe déjà : ce module ne la réécrit pas.
- Chaque chapitre ajoute un contrôle, et le suivant suppose le précédent installé.
- Le TP-03 fait passer ce dépôt par trois jalons, pas par un projet neuf.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 01 - Qualité de code, dette et revue" -->
<!-- _header: "" -->

# 01 - Qualité de code, dette et revue

## Ce qui distingue un défaut d'une préférence

- Ce qu'on appelle la qualité d'un code
- Mesurer sans se mentir
- Une revue de code qui vérifie quelque chose
- Des commits qu'on peut relire

---

## Trois jugements qu'on confond

| Famille | Ce qui la tranche | Ce qu'elle clôt |
| --- | --- | --- |
| Préférence | rien hors le goût | une décision d'équipe, écrite une fois |
| Convention | une règle écrite, avec son périmètre | citer la règle, ou la changer |
| Défaut | une reproduction | une correction, et un test qui la tient |

Une préférence ne bloque jamais une fusion. Une convention ne la bloque que si l'équipe l'a déclarée bloquante. Un défaut la bloque dès qu'il est observable sur le chemin nominal.

> Le style n'est pas un défaut. Une revue qui ne rend que des remarques de forme n'a pas trouvé de défaut : elle n'en a pas cherché.

---

## La dette ne se voit pas dans le diff

- Deux questions la caractérisent : le raccourci était-il délibéré, et était-il prudent.
- Une dette prudente et délibérée porte une date et une raison ; l'imprudente n'a que la première moitié de la phrase.
- Le coût n'apparaît nulle part : le raccourci de janvier et la correction de juin font des diffs de même taille.
- Trois postes : le temps de lecture, le temps de la peur, le temps de la reprise.
- Une dette qui ne dit ni son taux ni son échéance n'est pas une dette.

---

## Ce que l'outil vérifie, ce qui reste humain

- Quatre familles se mécanisent : la forme, les types, les tests, les dépendances.
- Une règle se mécanise si elle est décidable, si son verdict ne dépend pas de l'intention, et si les fausses alertes restent rares.
- Une règle qui échoue à la troisième condition finit désactivée, et une règle désactivée ne protège plus rien.
- Un outil a deux qualités qu'aucune revue n'a : le même verdict pour tout le monde, et avant l'humain.
- Restent humains le nom, l'intention, la conception et l'usage sûr.
- À la machine ce qui se décide par une règle écrite ; à la revue ce qui se décide par un argument.

---

## Quatre indicateurs, et la conclusion qu'on en tire

| Indicateur | Ce qu'il compte | Ce qu'il laisse passer |
| --- | --- | --- |
| Taille d'une fonction | ses lignes, ses niveaux d'imbrication | une fonction de six lignes qui fait quatre choses |
| Complexité cyclomatique | les chemins indépendants | une condition unique, écrite de travers |
| Duplication | les suites de jetons identiques | deux blocs différents qui portent la même règle |
| Couverture | les lignes ou les branches exécutées | un test qui appelle la fonction sans rien affirmer |

- Le calcul est juste dans les quatre cas : c'est la conclusion qu'on en tire qui trompe.
- La complexité vient de Thomas McCabe : un de plus que le nombre de points de décision, un `if` en ajoute un, un `and` aussi.
- Ruff la porte sous le code `C901`, inactive par défaut, réglée par `max-complexity`.
- Aucune des quatre n'a de seuil universel : les chiffres ronds qui circulent sont des conventions de circonstance, et un seuil posé sans avoir mesuré le dépôt est une opinion déguisée en norme.

---

## Ce qu'aucun indicateur ne lit

- Le nom : un dépôt dont les fonctions s'appellent `traiter`, `gerer` et `donnees` peut afficher une complexité basse, une duplication nulle et une couverture complète.
- L'intention : deux fonctions de même taille, l'une qui refuse quand la salle est déjà prise, l'autre quand elle ne l'est pas, sont notées pareil.
- Le test qui ne vérifie rien : une assertion vraie par construction, comptée comme une ligne couverte.

```python
def test_chevauchement_verifie_par_lui_meme():
    resultat = chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B)
    assert resultat == chevauche(DEBUT_A, FIN_A, DEBUT_B, FIN_B)
```

- Un dépôt bien noté peut rester illisible, et c'est le cas ordinaire, pas l'exception.

---

## Le dépôt de départ, non conforme mais lisible

- Une salle porte un nom et une capacité ; une réservation désigne une salle, un début, une fin, un demandeur et un effectif.
- Six routes sans préfixe, une seule enveloppe de refus `{code, message}`, quatre codes : `salle_deja_connue`, `salle_indisponible`, `capacite_depassee`, `annulation_tardive`.

| Dossier | Responsabilité | Ce qu'il ne fait pas |
| --- | --- | --- |
| `app/routers/` | exposer des routes HTTP | écrire une requête, lire l'environnement |
| `app/models/` | décrire les tables et les schémas | ouvrir une session, connaître une route |
| `app/db/` | fournir un moteur et une session | porter une règle métier |
| `app/conf/` | lire la configuration | décider quoi faire d'une base absente |

- Deux tests de fumée : la liste rend 200 et une liste, la création rend 201, le `salle_id` et un identifiant.
- Aucun des deux n'exerce un refus : les trois règles métier ne sont pas couvertes, et une règle qui ne se déclenche jamais laisse la suite verte.

---

## Trois défauts qui reviennent

- Une route qui attrape tout : le dernier `except Exception` avale ce que le précédent n'a pas su nommer, et le refus légitime sort en 500, indiscernable d'une panne.
- Une couche qui recopie la suivante : elle ne décide rien, ne valide rien, ne traduit rien, et un champ ajouté se change dans trois fichiers.
- Un nom qui masque : `from ..services import ClientService as service` fait passer une classe pour un objet, `id` cache la fonction native, `if not client` teste la vacuité là où le code veut dire que la ligne n'existe pas.
- La longueur ne tranche rien : dix-sept lignes portant trois responsabilités coûtent plus qu'une fonction longue qui n'en fait qu'une.
- Ce qui rend une fonction difficile à relire est le nombre de choses qu'elle fait, pas le nombre de lignes qu'elle occupe.

---

## Cinq questions, dans cet ordre

La forme se juge sans contexte, donc l'œil commence par elle : une revue peut rendre trois remarques de forme justes et approuver un `except Exception` au milieu du diff.

1. Le message dit-il ce que le diff fait ?
2. Que se passe-t-il quand l'entrée est fausse, vide, énorme, ou déjà vue ?
3. Chaque nom dit-il ce qu'il contient ?
4. Quel test échouerait si ce code était faux ?
5. Qu'est-ce qui change hors du fichier touché : un contrat de route, une forme de réponse, une donnée déjà en base ?

- La forme vient après, ou n'entre pas dans le commentaire : une convention écrite n'a pas à être relue à chaque revue, et un outil la vérifie plus vite.

---

## Une remarque exploitable, une revue qui conclut

- Trois morceaux : ce que je vois et où, ce que cela produit, ce que je propose.
- Sans le premier, c'est une opinion ; sans le second, elle paraît gratuite ; sans le troisième, elle laisse le travail à celui qui l'a déjà fait.
- On commente le code, jamais la personne, et on pose une question quand la réponse n'est pas certaine : une question laisse le choix, une injonction le retire.
- Une remarque bloquante dit pourquoi elle bloque, sinon elle se lira comme un avis.
- Trois issues, pas quatre : on approuve, on approuve sous réserve d'un point nommé, ou on refuse en disant ce qui manque. Un "à discuter" sans destinataire est une revue qui n'a pas eu lieu.

---

## Une convention de commit, pas une police

```text
<type>[portée]: <description>

[corps facultatif]

[pieds facultatifs]
```

- Conventional Commits 1.0.0 n'impose que `feat` et `fix` ; la liste qui circule, `build`, `chore`, `ci`, `docs`, `style`, `refactor`, `perf`, `test`, vient d'une configuration inspirée d'Angular, et ce qui n'est pas dans la spécification doit être défini par l'équipe.
- Une rupture se signale d'un `!` avant les deux-points, ou d'un pied `BREAKING CHANGE:` en majuscules.
- Le type relie le message au numéro de version : `fix` pour un correctif, `feat` pour une mineure, une rupture pour une majeure. Un `fix` qui ajoute une fonctionnalité décale le numéro.

---

## Un message qui dit pourquoi

- Le sujet dit ce qui change, le corps dit pourquoi : c'est le corps qui manque dans presque tous les dépôts.
- Trois lignes suffisent : la situation d'avant, la décision prise, ce qui a été écarté.
- Trois propriétés vérifiables : le commit se relit seul, il se comprend sans ouvrir le diff, et son message reste vrai si le code est relu dans un an.
- Un commit qui traite deux sujets oblige à choisir un type pour l'ensemble, et ce type sera faux pour l'un des deux : plusieurs commits valent mieux.

---

<!-- _class: exercise -->

## Exercices du chapitre 01

Énoncés et corrigés : [exercices 1 et 2](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/01-qualite-code.md#01-exercices).

- 1\. Classer six remarques de revue : famille, ce qui la clôt, ce qu'on répond.
- 2\. Trois diffs, trois messages : dire ce que la dette a coûté et quand on repaie.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 02 - Typage statique avec Python" -->
<!-- _header: "" -->

# 02 - Typage statique avec Python

## Une annotation ne protège pas, un vérificateur si

- Une annotation n'est pas un contrôle
- Annoter ce qui compte
- Lire un message de vérificateur
- Ce que le typage ne prouve pas

---

## Une annotation ne contrôle rien à l'exécution

- Python range une annotation dans `__annotations__` et ne la vérifie jamais : aucune valeur n'est convertie, aucune n'est refusée.
- Le type appartient à la valeur, pas à la variable : `salle_id: str = 12` passe, et `nom_affiche(None)` rend `None` sans lever.
- Une annotation est un engagement que personne ne vérifie à l'exécution.
- L'engagement n'est pas vide : un éditeur le lit, et Pydantic construit ses validations dessus.
- Une annotation fausse agit quand même, ailleurs et plus tard.
- Le vérificateur est un autre programme : il lit le code sans l'exécuter et compare chaque usage au type déclaré.

---

## Annoter les signatures qui comptent

```python
def capacite_restante(salle: Salle, reservations: Sequence[Reservation]) -> int:
    return salle.capacite - sum(r.effectif for r in reservations)


def trouver(reservation_id: int, session: Session) -> Reservation | None:
    return session.get(Reservation, reservation_id)


def annuler(reservation: Reservation, session: Session) -> None:
    session.delete(reservation)
```

- Une signature complète dit ce que la fonction accepte et ce qu'elle rend.
- Le retour est le plus souvent oublié, et c'est lui qui attrape les défauts.
- `Reservation | None` oblige chaque appelant à choisir quoi faire de l'absence.
- On ne devine pas un type de retour, on le lit dans le corps.

---

## Lire un message de vérificateur

```text
app/services/reservations.py:57: error: Item "None" of "Reservation | None" has no attribute "demandeur"  [union-attr]
app/routes/salles.py:23: error: Missing return statement  [return]
app/services/reservations.py:74: error: Need type annotation for "conflits"  [var-annotated]
```

- La forme ne change pas : un chemin, une ligne, un niveau, un texte, puis le code de l'erreur entre crochets.
- Le lire du code d'erreur vers le code source donne la cause ; le lire jusqu'au mot correctif empile les `cast`.

---

## Ce qu'un vérificateur en fait

```bash
python -m mypy app
```

- Il lit le code sans l'exécuter et compare chaque usage au type déclaré : il ne prouve pas que le programme est correct, il prouve qu'il ne se contredit pas, sur le périmètre qu'on lui donne.
- Le périmètre se choisit : la commande désigne des fichiers ou un dossier, et ce qui reste dehors n'est pas examiné.
- Une fonction sans annotation n'est pas vérifiée par défaut, d'où un dépôt ancien qui ne rend presque aucune erreur au premier lancement. `--disallow-untyped-defs` transforme cette tolérance en refus.
- Les types des bibliothèques tierces ne se devinent pas : sans eux, l'import est déclaré manquant et le contrôle continue sans rien vérifier de ce qui en vient.
- Aucune annotation ne dit qu'une capacité est positive, qu'une fin suit un début, qu'une salle est libre : ces règles portent sur des valeurs, et les valeurs se vérifient à l'exécution.

---

## Collections et absences

| Écriture | Ce qu'elle dit | Ce qu'on oublie |
| --- | --- | --- |
| `list[str]` | une liste de chaînes | qu'elle peut être vide |
| `dict[str, int]` | des clés et des valeurs typées | que la clé peut manquer |
| `tuple[int, str]` | deux positions, dans cet ordre | qu'un tuple de longueur variable se type `tuple[int, ...]` |
| `set[str]` | un ensemble de chaînes | qu'il perd l'ordre et les doublons |
| `Sequence[str]` | de quoi itérer et indexer | qu'on ne peut plus ajouter |

- `dict.get` et une lecture de base rendent une valeur ou `None`, ce qui se déclare `X | None` : le vérificateur exige alors que l'absence soit traitée avant tout usage.
- Un `assert reservation is not None` fait taire le message et laisse la panne à l'exécution : une réservation inconnue est un cas d'usage, pas une hypothèse.
- Depuis Python 3.10 on écrit `str | None` au lieu de `Optional[str]`, depuis 3.9 `list[str]` au lieu de `List[str]` ; le socle est en 3.12.

---

## `Literal` et `TypedDict` quand `str` ne suffit pas

```python
CodeErreur = Literal["salle_deja_connue", "salle_indisponible",
                     "capacite_depassee", "annulation_tardive"]


class CorpsErreur(TypedDict):
    code: CodeErreur
    message: str
```

- Appelée avec `"salle_indisponnible"`, la fonction est refusée avant l'exécution : le message nomme l'argument fautif, puis la liste des quatre valeurs admises.
- `TypedDict` rend le même service sur les clés, et refuse un dictionnaire qui en porterait une de trop ou une de moins.
- Un `Literal` se modifie dans le code : une liste de codes venue d'une configuration ou d'une base reste `str` et se valide à l'exécution.
- `TypedDict` ne vérifie rien à l'exécution : un dictionnaire construit dynamiquement lui ressemble sans lui obéir.

---

## Les trois causes qui reviennent

- Le code entre crochets sert à trois choses : chercher la documentation de la famille, taire un message précis par `# type: ignore[union-attr]` plutôt qu'un `# type: ignore` nu qui masque aussi les erreurs suivantes, et désactiver une famille dans la configuration.
- Une absence oubliée, famille `union-attr` : la valeur peut être `None` et le code l'utilise comme si elle existait. Un `cast` ou un `assert` ferme le message et laisse la panne.
- Un retour implicite, famille `return` : une branche se termine sans rien rendre. Le message apparaît presque toujours après l'ajout de l'annotation de retour : le défaut était là, personne ne le regardait.
- Un type trop large : collection vide au contenu inconnu, `dict[str, Any]` qui traverse trois couches. Message `Need type annotation`, ou aucun message du tout.
- La troisième est la plus coûteuse parce qu'elle est silencieuse : le contrôle passe, le code est faux à l'exécution.

---

## Un périmètre qui progresse

- Un dépôt qui produit soudain trois cents erreurs ne se corrige pas : il se contourne, et le contrôle est désactivé dans la semaine.
- L'ordre de conversion suit la valeur du code, non son volume : les services d'abord, fonctions presque pures dont les règles métier sont ce qu'un vérificateur sait confronter ; puis les modèles, puis les routes, puis les tests, qui se typeront quand le reste sera fait.
- Le progrès se mesure sans se raconter : le compte d'erreurs du périmètre, et le compte de fonctions non annotées qu'il reste.
- Un module converti ne revient pas en arrière : il rejoint la liste de ce que la configuration vérifie, et une régression y fait échouer le contrôle au lieu de s'ajouter à une dette invisible.
- On annote les signatures et les structures qui circulent, pas les variables locales : une fonction de trente lignes typée sur ses deux bords reste lisible, et ses appels sont vérifiés.

---

## Une configuration qui échoue au bon endroit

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

- mypy est retenu : plus lent que pyright, mais sa configuration de référence est écrite, et le contrôle avant commit l'appelle déjà.
- `python_version` fixe la version de référence, non celle du poste : un contrôle qui suit la machine donne deux résultats pour un même commit.
- `disallow_untyped_defs = true` est le levier : une fonction sans annotation devient une erreur, donc le code neuf ne peut plus être écrit sans types.
- Une exception porte sa sortie : chaque `overrides` nomme un paquet précis et dit ce qui le fera disparaître.
- L'inverse, un défaut permissif et des exceptions strictes, protège le passé et laisse passer tout le neuf.

---

## Ce qui vient du réseau, et le seul `cast` défendable

- Entre l'octet reçu et le modèle, rien n'a de type : l'annotation décrit ce que le programme attend, jamais ce qu'il reçoit.
- Un client peut envoyer une chaîne là où un entier est attendu : c'est Pydantic qui refuse, pas le vérificateur.
- `cast` sert à dire au vérificateur ce qu'on a déjà vérifié ailleurs, et le commentaire dit où la vérification a eu lieu.
- `cast` ne convertit rien : il déclare un type sans le vérifier et déplace la responsabilité sur celui qui l'écrit.
- `ReservationCreate.model_validate(donnees)` valide, lui, et rend un objet conforme en le prouvant.
- La règle : `cast` là où la vérification a eu lieu et n'est pas visible du vérificateur, jamais là où elle n'a pas eu lieu.

---

## Les erreurs qui restent, et la frontière du cadre

- Le type d'une valeur peut être juste et sa valeur fausse : un effectif entier qui dépasse la capacité de la salle, une salle déjà prise sur la même plage. Le code métier tranche avec `capacite_depassee` ou `salle_indisponible`.
- Trois situations produisent l'essentiel des pannes qui passent un contrôle vert : une règle de valeur que le type ne sait pas exprimer, un état partagé qui change entre la lecture et l'écriture, une dépendance dont le comportement est faux.
- Ce qu'on n'annote pas : le corps brut de la requête, les champs d'un modèle qui portent déjà leur annotation, les objets injectés par le cadre (`Session`, `Request`, `BackgroundTasks`).
- Ce qu'on annote, parce que le contrat s'y perd : la signature des fonctions de service, le type de retour des routes que FastAPI lit pour documenter et filtrer, les structures qui traversent plusieurs couches.
- Annoter par-dessus Pydantic et SQLModel ne vérifie rien de plus et crée un second endroit à corriger.

---

<!-- _class: exercise -->

## Exercices du chapitre 02

Énoncés et corrigés : [exercices 3 à 5](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/02-typage.md#02-exercices).

- 3\. Annoter cinq signatures, dont les retours.
- 4\. Trois erreurs de vérificateur, trois causes à nommer.
- 5\. Échouer sur le code neuf : régler le périmètre pour protéger le code de demain.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 03 - Lint et formatage avec Ruff" -->
<!-- _header: "" -->

# 03 - Lint et formatage avec Ruff

## Sortir le style du débat

- Deux gestes différents sous un même outil
- Choisir les règles qu'on active
- Formater sans débat
- Une configuration réelle et ce qu'elle dit

---

## Le lint signale, le formateur réécrit

- `ruff check` énumère ce qui cloche et laisse les fichiers intacts ; `ruff format` réécrit et ne rend rien.
- Un linter demande une décision, un formateur la prend pour vous.
- Lancer le lint d'abord, c'est discuter de lignes que le formateur aurait réécrites.

| Code de sortie | Signification |
| --- | --- |
| 0 | aucune alerte, ou toutes corrigées automatiquement |
| 1 | des alertes subsistent |
| 2 | configuration ou options invalides |

- Un pipeline qui confond une alerte et une configuration cassée apprend à ses lecteurs à ignorer le rouge.

---

## Une exception se justifie dans le fichier

```toml
[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "B", "ERA"]
ignore = [
    "B008",   # Depends() dans une valeur par defaut : FastAPI la lit
    "N818",   # AppException : le suffixe Exception suffit
]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101", "E501"]
```

- Chaque code écarté porte, sur sa ligne, la raison de son exception.
- Un `ignore` posé sur une famille absente de `select` ne fait rien, et c'est le piège d'une configuration recopiée.
- Le fichier ne porte que des tables `[tool.*]` : la configuration d'un côté, le projet de l'autre.

---

## Un outil qui en remplace plusieurs

Ruff réimplémente en Rust plus de neuf cents règles, dont la plupart reprennent celles de Flake8 et de ses greffons, d'isort, de pydocstyle et de pyupgrade. La lettre d'un code dit sa provenance, pas sa gravité.

| Préfixe | Origine | Ce qu'elle attrape, prise sur le socle |
| --- | --- | --- |
| `F` | Pyflakes | un import inutilisé, un nom employé sans être défini |
| `E`, `W` | pycodestyle | ligne trop longue, blanc en fin de ligne, `== None` |
| `I` | isort | un bloc d'imports mal trié ou mal groupé |
| `N` | pep8-naming | une classe en minuscules, un argument en majuscules |
| `UP` | pyupgrade | `List` au lieu de `list`, le format `%` |
| `B` | flake8-bugbear | une valeur par défaut mutable, un `raise` sans `from` |
| `ERA` | eradicate | du code laissé en commentaire |

- `F401` et `E501` sortent dans la même liste, alors que l'un empêche de comprendre le fichier et l'autre se corrige seul.
- Ce que Ruff ne fait pas borne le chapitre : il ne vérifie pas les types, ne lit pas les versions installées, et ne comprend pas l'intention.

---

## Les familles utiles, et pourquoi pas toutes

- Le jeu par défaut n'est pas vide : `F`, `E`, `B`, `UP` et `RUF` sont déjà actifs, et la composition grandit au fil des versions : la règle ajoutée demain arrive sans préavis.
- Écrire `select` rend le jeu explicite ; les huit familles du socle forment un ensemble tenable, sans réclamer d'arbitrage à chaque ligne.
- Les docstrings relèvent de la famille `D`, reprise de pydocstyle : elle vérifie la présence et la forme, pas la véracité. Le socle les écrit courtes, en français, et n'active pas `D` ; l'activer obligera à choisir entre `D203` et `D211`.
- `select = ["ALL"]` active aussi les règles instables et celles qui se contredisent : le dépôt se met à échouer un matin pour une règle que personne n'a lue.
- Une règle qu'on ne peut pas satisfaire finit en `noqa`, et un fichier semé de `noqa` ne se relit plus : le bruit est la monnaie avec laquelle on paie l'attention du relecteur.
- La famille `S`, reprise de flake8-bandit, penche vers le faux positif : `S101` signale tout `assert`, fondé en production et absurde dans un test. Un contrôle de sécurité se décide famille par famille, et ne remplace pas un audit.

---

## Formater supprime une discussion, pas un défaut

- Le formateur de Ruff est conçu comme un remplacement direct de Black : sur un dépôt déjà formaté par Black, plus de 99,9 pour cent des lignes sortent identiques.
- Sa surface de configuration est volontairement minuscule : largeur de ligne, style de guillemets, indentation, fins de ligne. Un formateur qui laisse choisir devient un sujet de revue.
- La docstring échappe à la réécriture : il ne remanie pas sa prose, seulement les exemples de code qu'elle contient, et si l'option est activée.
- La largeur écrite une fois dans `[tool.ruff]` est lue par le linter comme par le formateur : deux valeurs, deux fichiers, et un dépôt impossible à rendre propre.
- Une première passe touche presque tous les fichiers : mélangée à une correction, elle rend le diff illisible. Un commit de mise en forme seule, puis un commit de correction, et `git blame` reste utilisable.
- `ruff format --diff` montre ce que le formateur changerait avant d'écrire.

---

## Lire un pyproject.toml de référence

```toml
[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.lint]
select = ["E", "F", "W", "I", "N", "UP", "B", "ERA"]
ignore = [
    "B008",   # Depends() dans une valeur par defaut : FastAPI la lit
    "N805",   # cls dans les validators Pydantic
    "N818",   # AppException : le suffixe Exception suffit
    "UP046",  # Generic[T] impose par Pydantic v2
]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101", "E501"]
```

- `target-version` décide quelles règles de modernisation s'appliquent : sur `py312`, `UP046` réclame la syntaxe de génériques de 3.12 ; la même configuration écrite pour `py39` ne poserait pas la question.
- `select` puis `ignore` se lisent dans cet ordre : huit familles actives, quatre codes retirés. Un `ignore` qui porte sur une famille absente de `select` ne fait rien, et c'est le piège le plus courant d'une configuration recopiée.
- Le `per-file-ignores` qui cite `S101` ne protège rien tant que la famille `S` n'est pas retenue.
- Le fichier ne porte que des tables `[tool.*]` : ni métadonnée de projet, ni nom de paquet.

---

## Où poser la configuration

- À la racine du dépôt, un seul fichier : toutes les commandes lancées depuis ce dossier en héritent.
- Ruff remonte aussi les `pyproject.toml` parents et sait en hériter, le plus proche l'emportant : deux fichiers, deux comportements, et le second ne se voit pas.

```toml
[tool.ruff.lint.isort]
known-first-party = ["app"]
```

- Sans cette ligne, `from app.models import Reservation` se range dans le même bloc que `requests` : l'outil ne peut pas deviner que `app` est le code du projet et le traite comme une dépendance externe.
- Avec elle, `app` ouvre son propre bloc, après les paquets tiers : le classement ne dit pas seulement l'ordre, il dit ce qui appartient au projet.

---

## Quatre formes de silence, et leur portée

| Forme | Portée | Quand elle se défend |
| --- | --- | --- |
| `# noqa: F401` | la ligne, pour le code cité | faux positif connu, code juste |
| `# noqa` | la ligne, pour toutes les règles | presque jamais |
| `# ruff: ignore[B008]` | la ligne logique, posée au-dessus | signature longue qu'on ne veut pas découper |
| `# ruff: file-ignore[F401]` | le fichier entier | module de réexport |

- La préférence va de haut en bas : corriger, puis un `noqa` avec son code et sa raison, puis une exception de configuration, jamais un silence sans code.
- Une forme étroite coûte une ligne à écrire et se relit ; une forme large coûte une relecture entière.
- Le `noqa` oublié ment deux fois : il ne protège plus rien et cache la prochaine alerte du même code. `RUF100` le signale, `--fix` le retire, `--extend-select RUF100` ajoute ce contrôle à une campagne.
- `F821`, un nom indéfini, ne signale pas un style mais un programme qui ne peut pas s'exécuter : aucune exception de configuration ne devrait le couvrir.

---

## Le `noqa` qui ne dit rien

- Le `noqa` sans code est celui qu'on écrit dans l'urgence, et le seul dont on ne peut plus rien dire six mois plus tard : il couvre toutes les règles de sa ligne, y compris celles qui n'existaient pas quand il a été posé.
- Trois questions le précèdent, et une seule réponse affirmative suffit à l'écrire : quelle règle je fais taire, pourquoi ce code est correct malgré elle, qu'est-ce qui supprimerait le besoin.
- Un `noqa` qui ne répond qu'à la première est une dette déguisée en décision.

---

<!-- _class: exercise -->

## Exercices du chapitre 03

Énoncés et corrigés : [exercices 6 à 8](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/03-lint-format.md#03-exercices).

- 6\. Justifier les exceptions d'une configuration, ligne par ligne.
- 7\. Assainir un fichier : formater, puis relire ce qui reste.
- 8\. Le message du linter : dire ce qu'il reproche et ce qu'il ignore.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 04 - pre-commit et contrôles avant commit" -->
<!-- _header: "" -->

# 04 - pre-commit et contrôles avant commit

## Le contrôle le plus proche du code

- Le commit comme dernier point de contrôle
- Le fichier de configuration
- Choisir ce qui va dans un hook
- Installer, réparer, contourner

---

## Le commit est le dernier point de contrôle

![h:220](assets/chaine-controle.svg)

- Ce que le hook refuse n'entre pas dans l'historique, et ne se discute plus en revue.
- Ce qu'il laisse passer, le pipeline le reprend : le runner ne connaît ni le cache ni le poste.
- Un hook contourné par `--no-verify` ne protège plus rien, d'où le même contrôle rejoué sur le serveur.

---

## Le fichier de configuration, ligne par ligne

```yaml
repos:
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
        additional_dependencies: [pydantic>=2, sqlmodel]
        stages: [pre-push]
```

- `repo` et `rev` disent où le code se trouve ; `id` dit lequel des hooks de ce dépôt on veut.
- `additional_dependencies` fait voir les classes du projet à un vérificateur, au lieu de le laisser à l'aveugle.
- `stages: [pre-push]` sort un contrôle lent du commit, et suppose `pre-commit install --hook-type pre-push`.

---

## Ce que ce bloc a installé

- Un tri des remarques : la préférence se tranche une fois, le défaut se reproduit.
- Un vérificateur de types sur un périmètre déclaré, avec des exceptions qui disent quand elles sortent.
- Un linter et un formateur derrière une configuration unique, relue et justifiée.
- Un hook qui refuse au commit ce que le pipeline refuserait une heure plus tard.

---

## Ce qu'un hook examine, et ce qu'il ne peut pas

- pre-commit ne contrôle que le contenu indexé, et met de côté les modifications non indexées le temps de la passe : ce qu'il constate porte sur ce qui entrerait réellement dans l'historique.
- `.git/hooks/` n'est pas versionné : un dépôt cloné n'a aucun hook tant que personne n'a lancé `pre-commit install`. Ce qui circule est le fichier de configuration et la commande qui l'applique.
- Le contournement : `git commit --no-verify` saute le crochet, la variable `SKIP` écarte des hooks nommés, et ni l'un ni l'autre ne laisse de trace par lui-même.
- Le périmètre : un hook local ne voit que ce qu'un commit local prépare, et ne dit rien de la justesse du code, puisqu'aucun test n'y tourne.
- Pourquoi pas un crochet serveur : il appartient à celui qui héberge, et une plateforme comme GitHub n'en donne pas la main sur le dépôt d'un client. Le couple praticable est un crochet local qui prévient tôt, et une CI qui tranche ensuite.

---

## Les clés du fichier de configuration

| Clé | Ce qu'elle change |
| --- | --- |
| `args` | arguments ajoutés à la commande du hook, par exemple `--fix` |
| `additional_dependencies` | paquets installés dans l'environnement du hook |
| `files` et `exclude` | restreignent le hook par expression régulière, sur le chemin |
| `stages` | choisissent le crochet concerné : `pre-commit`, `pre-push` ou `manual` |
| `always_run` | exécute le hook même quand aucun fichier ne correspond |

- `files` et `exclude` sont des expressions régulières cherchées dans le chemin relatif, pas des motifs glob : un point y vaut n'importe quel caractère, `^` ancre le début.
- `additional_dependencies` fait voir les classes du projet à un vérificateur, au lieu de le laisser à l'aveugle.
- `stages: [pre-push]` suppose `pre-commit install --hook-type pre-push` : sans cette commande, le hook existe dans le fichier et ne tourne jamais.
- Un dépôt peut être `local` : pre-commit exécute alors une commande du projet, pour un contrôle qui n'a pas d'implémentation publiée.
- Au-dessus de `repos`, les mêmes clés valent pour tout le fichier : `exclude`, `fail_fast`, `default_language_version`, `minimum_pre_commit_version`.

---

## Épingler, jamais suivre

- `rev` désigne la révision à laquelle le dépôt de hooks est cloné : une étiquette comme `v6.0.0` fige un contenu, un nom de branche ne désigne rien de tel.
- Deux postes qui installent à une semaine d'intervalle obtiendraient deux chaînes différentes, mêmes fichiers et verdicts différents : la pire situation pour diagnostiquer un échec.
- Le coût assumé : une rev fixée n'attrape pas les règles publiées après elle. Il se paie d'une commande et d'un commit, `pre-commit autoupdate`.
- `--freeze` remplace l'étiquette par l'empreinte du commit qu'elle désigne : plus verbeux, strictement immuable.
- Dans le diff, seules les lignes `rev` changent ; ce qui a réellement changé est dans l'outil, et c'est la passe complète lancée juste après qui le dit.
- `mirrors-mypy` publie une étiquette par version de mypy : la rev suit la version du vérificateur, pas celle d'un emballage.

---

## La contrainte de vitesse

- Un hook s'exécute pendant qu'on attend : une fraction de seconde ne se remarque pas, quelques secondes agacent, au-delà d'une dizaine de secondes on cherche comment passer à côté.
- La conséquence pratique est une répartition : ce qui est instantané reste dans le hook, ce qui demande une analyse complète du projet part en CI.
- Le calcul se fait sur la journée, pas sur le commit : deux secondes quinze fois se supportent, vingt secondes cinq fois font installer `--no-verify` dans un alias. C'est l'interruption qui use, pas la durée.
- Sur un dépôt ancien, une chaîne installée telle quelle produit des centaines d'échecs le premier jour, et un échec qu'on n'a pas causé est un échec qu'on n'a pas envie de corriger.
- La méthode qui tient : la chaîne sur le code neuf, l'ancien hors de portée par un `exclude` explicite, et on resserre au fil des retouches.

---

## Les six hooks du socle, et leur ordre

| Hook | Ce qu'il fait | Effet |
| --- | --- | --- |
| `trailing-whitespace` | retire les espaces en fin de ligne | réécrit le fichier |
| `end-of-file-fixer` | garantit un seul retour à la ligne final | réécrit le fichier |
| `check-yaml` | vérifie qu'un YAML se lit | signale |
| `detect-private-key` | cherche un bloc de clé privée | signale |
| `ruff-check` | lint, avec `--fix` sur le code corrigeable | réécrit ou signale |
| `ruff-format` | reformate | réécrit le fichier |

- L'ordre n'est pas décoratif : les correcteurs triviaux passent d'abord parce qu'ils sont instantanés, puis le lint corrige, puis le formateur écrit en dernier, si bien qu'aucune mise en forme ne reste à refaire au commit suivant.
- L'identifiant publié par ruff-pre-commit est `ruff-check` ; `ruff` subsiste comme alias de compatibilité, ce qui explique les configurations plus anciennes.
- Un hook qui réécrit échoue volontairement : `- files were modified by this hook`, puis `Fixing notes.md`, puis un `git add` et un second commit qui ne contient que des `Passed`.

---

## Trois hooks voisins, et le leurre du secret

- Le dépôt `pre-commit-hooks`, épinglé en `v6.0.0`, en publie d'autres : c'est de lui que viennent `trailing-whitespace`, `end-of-file-fixer`, `check-yaml` et `detect-private-key`.
- `check-added-large-files` refuse un fichier au-dessus d'un seuil, 500 kilooctets par défaut : c'est le `app.db` oublié qu'il attrape, pas un défaut de code.
- `check-merge-conflict` refuse un fichier qui porte encore `<<<<<<<` ou `=======`, et `name-tests-test` vérifie la forme du nom de fichier de test, `test_*.py` par défaut : il attrape le fichier mal nommé que pytest ignore, celui qui rend `no tests ran` sur une suite qu'on croyait passée.
- `detect-private-key` reconnaît un bloc de clé privée par son en-tête, pas un jeton collé dans un fichier de configuration : le filtre qui protège reste `.gitignore`, et un secret poussé une fois se remplace.
- Un hook qui vérifie la forme d'un fichier ne dit rien de son contenu : ces contrôles arrêtent des oublis, jamais une erreur de logique.

---

## Ce qui part en CI, et ce qu'on y gagne

- Trois familles restent dehors : les tests, qui demandent une base et du temps ; la construction de l'image, qui demande un démon Docker et plusieurs minutes ; l'audit des dépendances, dont le résultat dépend d'une base qui change sans nous.
- La règle de répartition : ce qui doit être garanti va en CI, parce qu'un job ne se saute pas tout seul ; ce qui doit être commode reste en local, parce que le retour y est le plus rapide.
- La CI lance `pre-commit run --all-files`, donc exactement la configuration du dépôt, aux mêmes revs, sans réinstallation ni interprétation.
- Sur un gros dépôt, `pre-commit run --from-ref origin/HEAD --to-ref HEAD` limite la passe aux fichiers modifiés.
- Deux détails séparent une CI utile d'une CI énervante : conserver `~/.cache/pre-commit`, sans quoi les environnements se réinstallent à chaque passage, et `--show-diff-on-failure`, qui affiche la différence que les correcteurs auraient écrite.

---

## Installer, puis passer une première fois

```bash
pre-commit install
pre-commit run --all-files
```

```text
pre-commit installed at .git/hooks/pre-commit
[INFO] Initializing environment for https://github.com/pre-commit/pre-commit-hooks.
[INFO] Once installed this environment will be reused.
```

- Ce que la commande écrit n'est pas versionné : la même ligne figure dans la procédure du projet, sinon un collègue clone et travaille sans contrôle, sans aucun signal.
- Les environnements vivent dans `~/.cache/pre-commit`, déplaçables par `PRE_COMMIT_HOME` ; `pre-commit install --install-hooks` fait le script et les environnements d'un coup.
- `install-hooks` pour une machine de CI, `uninstall` pour retirer le déclencheur en gardant le fichier, `clean` pour vider un cache corrompu, `gc` pour les dépôts devenus inutiles.
- Le premier passage révèle d'un coup la dette de forme : il mérite un commit à lui seul, `style: passer la chaîne sur le dépôt entier`.

---

## Un hook qui bloque à tort

- Trois situations se ressemblent et demandent trois réponses : le vrai défaut se corrige, le faux positif s'écarte par une exception étroite et motivée, le blocage légitime mais gênant se règle par la portée.
- La sortie se lit dans l'ordre : le nom du hook, le fichier touché, puis `- files were modified by this hook`.
- pre-commit met de côté les modifications non indexées le temps de la passe : `[WARNING] Unstaged files detected.`, puis `[INFO] Stashing unstaged files to <dossier de cache>/patch`.
- Un `AM` dans `git status` dit tout : la version indexée a été ajoutée, puis le fichier a été réécrit sur le disque, si bien que les deux versions diffèrent.
- Réparer ne veut jamais dire désactiver : retirer un hook du fichier commun supprime le contrôle pour tout le monde, y compris les fichiers où il servait.
- Une exception se commente avec la raison, pas la constatation, et un contrôle trop lent se déplace en `pre-push` plutôt que de s'éteindre.

---

## Contourner un hook, et laisser une trace

- `git commit --no-verify` saute la totalité du crochet et n'affiche rien ; `SKIP=trailing-whitespace,end-of-file-fixer` écarte des hooks nommés, et le reste de la chaîne s'exécute en affichant `Skipped`.
- Trois cas le justifient, et trois seulement : l'outil est momentanément inutilisable, on intervient en urgence sur une panne, le fichier en cours n'a aucun sens pour le hook.
- Aucun de ces trois cas ne dit que le contrôle est mauvais : ils disent que le moment ne convient pas.
- Ce qui le rend acceptable est la trace : le message du commit dit ce qui n'a pas été vérifié, pourquoi, et quand la vérification sera rattrapée, et `pre-commit run --all-files` passe avant le push.
- Deux pratiques ferment la porte : `SKIP` posé dans le profil du shell, qui rend un hook silencieusement inactif sur toute la journée, et le retrait d'un hook du fichier commun sans ligne d'explication.

---

<!-- _class: exercise -->

## Exercices du chapitre 04

Énoncés et corrigés : [exercices 9 et 10](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/04-pre-commit.md#04-exercices).

- 9\. Écrire la configuration du socle : trois hooks au moins, et leurs raisons.
- 10\. Le hook qui bloque à tort : diagnostiquer, réparer, décider de le garder.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 05 - Premier pipeline GitHub Actions" -->
<!-- _header: "" -->

# 05 - Premier pipeline GitHub Actions : intégration continue

## Ce que la machine refait sans nous

- Anatomie d'un workflow
- Les déclencheurs qu'on utilise vraiment
- Secrets, variables et contexte
- Lire un échec

---

## Anatomie d'un workflow

```yaml
# .github/workflows/tests.yml
name: Tests
on: [push, pull_request]
jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - run: python -m pip install -r requirements.txt -r requirements-dev.txt
      - name: Lancer la suite
        run: python -m pytest
```

- Seul `.github/workflows/` est lu, et seulement les `.yml` : posé ailleurs, le fichier n'existe pas, sans erreur.
- `name` s'affiche, `on` déclenche, `jobs` contient le travail.
- Un job est une machine et un statut, une étape une commande, le runner une machine neuve à chaque exécution.
- Le disque se partage d'une étape à la suivante, l'environnement non.

---

## Déclencheurs : ce qui lance quoi

- `push` à chaque envoi sur les branches listées ; `pull_request` à l'ouverture, à chaque envoi et à la réouverture.
- Une exécution `pull_request` porte sur le résultat de la fusion : une branche peut être verte et sa fusion non.
- `workflow_dispatch` ajoute un bouton, et seulement depuis la version du fichier présente sur la branche principale.
- `paths` et `paths-ignore` évitent de faire tourner la suite sur une faute de frappe.
- Un filtre sur un contrôle obligatoire bloque les fusions : aucun statut n'arrive, et la fusion attend.
- `[skip ci]` écarte un run : utile pour la documentation, dangereux dès que c'est du code.

---

## Secrets et contexte

| Ce que c'est | Comment on la lit | Masquée dans les journaux |
| --- | --- | --- |
| un secret | `${{ secrets.NOM }}` | oui |
| une variable | `${{ vars.NOM }}` | non |
| une variable d'environnement | `${{ env.NOM }}` | non |

- Un secret n'est disponible que si le workflow le nomme : GitHub ne l'injecte pas de sa propre initiative.
- Le masquage n'est pas garanti : une valeur encodée, coupée ou recomposée n'est plus reconnue.
- `GITHUB_TOKEN` est créé à chaque exécution ; déclarer `permissions: contents: read` limite ce qu'il peut faire.
- Aucun secret sur une ligne de commande, aucun fichier d'environnement dans un artefact.

---

## Un échec lisible

- Nommer la famille avant d'ouvrir le journal : chemin, syntaxe, permission, secret, cache.
- Un run qui n'a aucune étape rouge n'a jamais démarré : c'est la famille de la syntaxe.
- Une étape sans `name` apparaît sous sa ligne de commande tronquée, et c'est cette ligne qu'on lit en premier.
- Une commande qui finit par un tube rend le code de la dernière : un `tee` vers un fichier rend zéro quand les tests échouent.
- Un `|| true` neutralise le contrôle qu'on vient d'écrire, et une étape qui ne peut pas échouer ne vérifie rien.
- `continue-on-error: true` laisse le job rouge sans bloquer : pour ce qui dépend du jour, et avec quelqu'un qui le lit.

---

## Quatre mots, quatre portées

| Mot | Ce qu'il délimite | Ce qui est partagé |
| --- | --- | --- |
| workflow | un fichier, un ensemble de jobs | rien entre deux workflows |
| job | une machine et un statut | ce job seulement |
| étape | une commande ou une action | le disque du job, d'une étape à la suivante |
| runner | la machine virtuelle, neuve à chaque exécution | rien d'une exécution à l'autre |

- Deux jobs sans `needs` partent en parallèle, chacun sur sa machine : un fichier écrit par le premier n'existe pas chez le second, d'où les artefacts.
- Dans un job, la première étape qui rend un code de sortie non nul arrête tout.
- Le disque se partage d'une étape à la suivante, l'environnement non : une variable exportée n'existe plus, il faut l'écrire dans le fichier d'environnement que le runner relit.
- Versions relevées le 10 décembre 2026 : `actions/checkout` 7.0.1, `actions/setup-python` 7.1.0, `actions/upload-artifact` 7.0.2. Le fichier n'écrit que l'étiquette majeure, `@v7`, qui suit la branche et reçoit ses correctifs.

---

## Le workflow existant, et ce qu'on y lit

- Trois blocs : le nom, le déclencheur, un job `tests` de quatre étapes.
- `actions/checkout@v7` copie le dépôt dans le répertoire de travail du runner ; `actions/setup-python@v7` installe la version demandée, 3.12, et la place en tête du chemin.
- L'installation nomme les deux fichiers de dépendances, `requirements.txt` et `requirements-dev.txt`.
- L'installation passe par `python -m pip`, et non par `pip` seul : la forme avec `-m` désigne le pip de l'interpréteur qui vient d'être installé, quand la forme courte dépend de l'ordre du `PATH`.
- La suite est lancée par `python -m pytest`, ce qui ajoute la racine du dépôt au chemin d'import : `from app.main import app` fonctionne sans installer le projet comme paquet.

---

## Ajouter le typage et le lint

```yaml
      - name: Vérifier le style
        run: |
          python -m ruff check .
          python -m ruff format --check .
      - name: Vérifier les types
        run: python -m mypy app
```

- Aucune étape d'installation ne s'ajoute : les deux outils sont des modules Python, appelés par `python -m` dans l'environnement du job.
- L'ordre n'est pas neutre : une étape qui échoue arrête le job. `ruff check` répond en moins d'une seconde, la vérification des types en quelques secondes, la suite en dizaines : les contrôles rapides en tête font tomber un run fautif avant qu'il ait payé les dépendances de test et le lancement complet.
- Le prix assumé : une faute de style masque une régression de test, ce qui reste acceptable quand la faute se corrige en une minute.
- Une étape par outil donne un statut par outil ; une étape unique oblige à lire le journal pour savoir lequel a parlé.
- `ruff` et `mypy` doivent figurer dans `requirements-dev.txt` : les hooks les installent dans un environnement isolé, et le job ne connaît que ce fichier.

---

## Publier un rapport, et le relire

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

- `if: always()` fait publier le rapport même quand la suite échoue : c'est précisément le run dont on veut lire la couverture.
- `retention-days: 7` : un rapport plus vieux n'arbitre plus rien, et la valeur par défaut du dépôt est plus longue.
- `if-no-files-found` vaut `warn` par défaut, ce qui laisse un run vert publier un artefact absent ; `error` transforme l'oubli en échec.
- Aucun `--cov-fail-under` n'est posé : réglé sur un dépôt qui s'écrit, il fait échouer le pipeline sur du code qui n'existe pas encore et pousse à écrire des tests qui traversent des lignes sans rien vérifier.

---

## Un run qui dure

```yaml
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: |
            requirements.txt
            requirements-dev.txt
```

- La clé du cache se dérive du contenu des fichiers nommés : n'en nommer qu'un fait restaurer un environnement périmé dès que l'autre change.
- La sortie `cache-hit` dit si un cache a été restauré, et c'est ce qu'on lit pour savoir si un run lent l'est à cause du cache.
- Un cache est propre à une branche : celui de la branche principale sert aux propositions qui la visent, pas l'inverse.
- Quatre postes font la durée : l'installation à froid, la suite et surtout les tests qui ouvrent une base, l'attente qu'un runner se libère, et une étape d'entretien comme la mise à jour de pip.
- Une matrice multiplie tout ce qui précède, et trois jobs font trois installations des mêmes dépendances : séparer n'a de sens que si les contrôles demandent des machines ou des droits différents.

---

## La famille d'échec, avant le message

| Famille | Ce qu'on voit | Premier réflexe |
| --- | --- | --- |
| chemin | une étape ne trouve pas un fichier qui existe | comparer le répertoire de travail du job à l'arborescence, et la casse des noms |
| syntaxe | le workflow n'a jamais démarré | relire l'indentation et les guillemets |
| permission | l'étape tourne, puis un appel est refusé | relire `permissions` et la portée du jeton |
| secret | une valeur arrive vide, et l'échec survient loin de sa cause | vérifier que le secret est nommé et qu'il existe à cet endroit |
| cache | l'étape passe, plus lentement, ou restaure un état périmé | regarder `cache-hit` et les fichiers qui composent la clé |

- La syntaxe se reconnaît à un signe qui ne trompe pas : aucune étape rouge, parce qu'aucune n'a commencé. Une indentation décalée d'une espace suffit, et le message désigne une ligne voisine de la faute.
- La permission se reconnaît à un appel qui échoue alors que tout le reste passe : sur une proposition, commenter ou publier demande un droit que `contents: read` n'accorde pas.

---

## Faire échouer tôt, et avertir sans échouer

- L'ordre des étapes : le contrôle le plus rapide d'abord, pour que l'exécution tombe sans avoir payé les suivants.
- Le nom des étapes : une étape sans `name` apparaît sous sa ligne de commande tronquée, et c'est le nom qu'on lit en premier sur un run rouge.
- Une commande qui finit par un tube rend le code de la dernière : suivre la suite d'un `tee` vers un fichier rend zéro quand les tests échouent. Déclarer `shell: bash` ajoute `-eo pipefail` et rend le premier échec du tube visible.
- Un `|| true` en fin de ligne neutralise le contrôle qu'on vient d'écrire, et une étape qui ne peut pas échouer ne vérifie rien.
- `continue-on-error: true` laisse le job rouge sans que l'exécution le soit : pour l'audit des dépendances, dont le résultat dépend d'une base qui change sans nous, et avec quelqu'un de nommé qui le lit.
- Deux contrôles ne se tolèrent jamais : la suite de tests et la vérification des types sur le code neuf. Le seuil de couverture s'affiche et ne décide pas.

---

## Un secret transformé n'est plus masqué

- GitHub masque la valeur des secrets écrits dans les journaux, et sa documentation ajoute la phrase qui compte : ce masquage n'est pas garanti, et le runner ne peut masquer que les secrets employés dans le job courant.
- Trois transformations suffisent à le contourner : une valeur encodée, coupée en deux morceaux ou recomposée caractère par caractère n'est plus reconnue comme le secret d'origine.
- Un secret lu par un job et réécrit par un autre n'est pas masqué chez le second, et une valeur écrite dans un fichier puis publiée en artefact ne traverse aucun journal.
- Aucune étape n'affiche un secret, ni par une commande d'affichage, ni par une liste d'environnement, ni par un message d'erreur qui recopie la configuration.
- Aucun secret sur une ligne de commande, où il apparaît dans la liste des processus et dans l'erreur qui suit ; aucun fichier d'environnement dans un artefact.
- Un jeton personnel ne remplace pas `GITHUB_TOKEN` : le premier survit à l'exécution, le second non.

---

<!-- _class: exercise -->

## Exercices du chapitre 05

Énoncés et corrigés : [exercices 11 à 13](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/05-github-actions-ci.md#05-exercices).

- 11\. Lire un pipeline GitLab : mêmes gestes, autre vocabulaire.
- 12\. Trois runs rouges, trois familles : nommer avant d'ouvrir le journal.
- 13\. Typage et lint en CI : compléter le workflow de la suite de tests.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 06 - Second pipeline : build et publication" -->
<!-- _header: "" -->

# 06 - Second pipeline GitHub Actions : build et préparation du déploiement

## Livrer n'est pas intégrer

- Deux pipelines, et non un pipeline à conditions
- Construire et publier une image
- Livrer sur un tag
- Ce qui garde un build reproductible

---

## Deux pipelines, deux moments

![h:210](assets/deux-pipelines.svg)

| Moment | Question posée | Déclencheur | Ce qui sort du run |
| --- | --- | --- | --- |
| Intégration continue | Ce changement peut-il être fusionné | `pull_request` | un verdict, aucun livrable |
| Livraison continue | Que publie-t-on de cet état | `push` sur un tag | une image étiquetée |

- Un fichier unique à conditions ne dit plus, à la lecture d'un run, quel chemin a été suivi.

---

## Publier une image sans écraser

```yaml
permissions:
  contents: read
  packages: write
```

```yaml
- name: Connexion au registre
  uses: docker/login-action@v4
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

- `packages: write` est le droit qui manque le plus souvent : sans lui, la connexion réussit et la publication est refusée.
- `GITHUB_TOKEN` est fourni à chaque job, limité au dépôt, et expire avec lui : aucun secret à faire tourner.
- Un paquet publié depuis ailleurs et non relié au dépôt refuse le push : l'étiquette `org.opencontainers.image.source` le relie.

---

## Le coût d'un pipeline unique

- La version tentante garde un seul job et pose une condition par étape : `if: github.event_name == 'pull_request'` sur les tests, `if: startsWith(github.ref, 'refs/tags/')` sur la publication.
- Les permissions se déclarent par job, jamais par étape : le job porte `packages: write` sur chaque exécution, y compris celles qui ne publient rien, et une permission qu'on n'utilise pas reste ouverte à tout ce que le job exécute.
- Un run rouge ne dit plus quel moment a échoué : les deux questions sont mélangées dans une liste d'étapes, et le diagnostic commence par la lecture des conditions.
- Chaque étape réclame sa condition, et la première oubliée fait tenter une connexion au registre sur une contribution extérieure, dont le jeton est en lecture seule : le run échoue pour une raison qui n'a rien à voir avec le code proposé.

---

## Étiqueter sans écraser

| Étiquette | Ce qu'elle dit | Ce qu'elle permet | Ce qu'elle trompe |
| --- | --- | --- | --- |
| empreinte du commit | l'image vient de ce commit | revenir à un commit exact | rien, mais illisible à l'oral |
| `v1.4.0` | une livraison a été décidée | nommer une version, la citer | suppose que le tag ne bouge pas |
| `latest` | la dernière publiée | tirer sans connaître de numéro | pointe ailleurs à chaque publication |

- `github.sha` fait quarante caractères hexadécimaux : c'est l'étiquette la plus précise du lot et la seule qui ne mente jamais, elle désigne un contenu et pas une intention.
- `docker/build-push-action@v7` porte les trois dans `tags`, une ligne par étiquette, avec `context: .` et `push: true`.
- Le nom du paquet se choisit une fois, réutilisé partout, écrit en minuscules, et il ne se déduit pas du nom du dépôt : une majuscule fait échouer la publication avec `invalid reference format: repository name must be lowercase`.
- Dans un run déclenché par un tag, `github.ref_name` vaut `v1.4.0` ; sur un push de branche il vaudrait `main`, et une branche n'est pas une version.

---

## Vérifier que c'est publié

- Un run vert prouve que chaque étape a rendu zéro, pas qu'une image existe : une étape écartée par une condition, un `push` resté à `false`, une connexion faite au mauvais registre, et le run est vert sans livrable.
- Le digest : la publication rend une empreinte de contenu dans `steps.publication.outputs.digest`, que la dernière étape écrit dans le résumé. Il commence par `sha256:` et désigne les octets, là où l'étiquette peut désigner autre chose le lendemain.
- Le tirage explicite depuis un poste : sur un paquet privé, `docker login ghcr.io` avec un jeton portant la lecture des paquets, puis `docker pull ghcr.io/diginamic/reservation@sha256:...`, qui rend `Status: Downloaded newer image for ...`. Un refus est une réponse aussi utile.
- La page du paquet : ses versions, leurs étiquettes, leur visibilité et leur lien avec le dépôt. Une première publication y apparaît en privé, comportement par défaut du registre qui surprend.
- Une image tirée par son digest est reproductible six mois plus tard, une image tirée par `latest` ne l'est pas : le digest appartient au compte rendu de livraison, l'étiquette au confort.

---

## Le tag comme décision

- Un commit est une étape de l'histoire, une branche est une ligne qui avance, un tag est un nom posé sur un commit : il ne bouge pas tout seul, il porte une date et un auteur, et le poser est un geste humain.
- `git tag -a v1.4.0 -m "réservation : annulation tardive et capacité"`, puis `git push origin v1.4.0` : un tag créé localement n'existe pas pour le dépôt distant, donc aucun workflow ne le voit, et le push d'une branche ne pousse pas les tags.
- Le geste se pose sur la branche principale, après fusion, par la personne qui décide de ce qui est publié.
- Une version se choisit selon l'effet du changement : correctif pour une réparation, mineure pour un ajout compatible, majeure pour une rupture du contrat de l'API.
- La release est un autre objet, attaché au tag, que le pipeline n'attend pas.

---

## Ce qu'un tag ne garantit pas

- Un tag ne dit pas que les tests sont passés sur ce commit : il peut être posé sur un commit jamais vérifié, et rien ne l'en empêche.
- Il ne dit pas que l'image correspond au commit : le build a lieu après le tag, avec l'image de base et les dépendances du moment, qui changent.
- Il n'est pas immuable : `git tag -f` suivi d'un push forcé remplace le nom, et un `docker push` sur une étiquette déjà publiée remplace la référence. Seul le digest est immuable.
- Il ne dit pas qui avait le droit : une règle de protection sur les tags, au motif `v*`, restreint qui peut en créer ; sans elle, le tag est une convention d'équipe, pas un contrôle.

---

## Environnement et approbations

- Un environnement est un nom posé sur une cible de déploiement : le job s'y rattache par `environment: production`, et les règles s'appliquent avant qu'il ne démarre et avant qu'il n'accède aux secrets de l'environnement.
- Trois règles utiles, choisies dans les réglages du dépôt et non dans le YAML : une liste de relecteurs obligatoires, dont un seul approbateur suffit ; un délai d'attente avant exécution ; une liste de branches et de tags autorisés.
- Un job qui ne nomme pas l'environnement ne peut pas lire ses secrets, et un job qui le nomme ne les obtient qu'après le passage des règles : c'est la différence avec un secret de dépôt, lisible par tous les workflows.
- Un compte gratuit ne configure des environnements que sur un dépôt public, et l'approbation par relecteur n'existe alors pas sur un dépôt privé.
- L'environnement ne protège pas le fichier de workflow : un compte qui peut écrire dans le dépôt peut retirer la ligne `environment:` et publier sans approbation. Ce qui protège réellement est la protection de branche et la règle sur les tags.

---

## Ce qui reste hors périmètre

- Le pipeline s'arrête au registre : aucune machine n'est jointe, aucun conteneur n'est lancé ailleurs que sur un poste, et rien de ce chapitre ne déploie pour de vrai.
- Cinq lignes manqueraient pour franchir le pas : une machine joignable, un mode d'accès et un secret pour s'y connecter, un transfert de configuration distinct de l'image, une migration de base exécutée au bon moment, un moyen de constater que le service répond après le démarrage.
- S'y ajoutent le chiffrement des échanges et la journalisation du déploiement lui-même.
- Ces lignes sont nommées pour que l'absence de flèche entre le registre et une machine soit une décision lisible, pas un oubli.

---

## Un build reproductible

- `FROM python:3.12-slim` désigne une image qui change : la version mineure de Python y est fixée, le correctif et les paquets du système ne le sont pas. Construit en janvier et en juin, le même Dockerfile produit deux images différentes.
- L'épinglage se fait par digest, et le digest se lit avant de l'écrire : `docker buildx imagetools inspect python:3.12-slim` rend une ligne `Digest: sha256:...`, que la ligne `FROM` reprend après le signe arobase.
- `fastapi>=0.115` laisse pip choisir à chaque build ; les versions se fixent avec `==`, et `pip freeze` produit la liste exacte d'un environnement qui fonctionne.
- Le prix est réel : une mise à jour demande un commit, ce qui est précisément ce qu'on demande à une livraison.

---

## Ce que le runner a que le poste n'a pas

| Ce qui diffère | Ce que cela provoque |
| --- | --- |
| Aucun cache de construction | build plus long, et une étape manquante apparaît |
| Aucune variable de votre shell | une configuration lue dans l'environnement n'arrive pas |
| Aucun fichier local | une base SQLite remplie sur le poste est vide sur le runner |
| Aucun terminal interactif | une commande qui attend une saisie bloque jusqu'au délai |
| Système de fichiers sensible à la casse | un import qui marche sous Windows échoue sous Linux |
| Fuseau et langue par défaut | un tri ou une date dépendant de la locale changent |
| Réseau coupé du réseau local | un service appelé chez vous est injoignable |
| Processeur 64 bits d'une autre famille | une image construite pour un autre processeur ne démarre pas |

- `from app.Models import Salle` fonctionne sous Windows ou macOS, qui ne distinguent pas `Models` de `models`, et échoue sur le runner qui distingue : la panne la plus fréquente des premiers pipelines, sans rapport avec le code.

---

<!-- _class: exercise -->

## Exercices du chapitre 06

Énoncés et corrigés : [exercices 14 et 15](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/06-github-actions-cd.md#06-exercices).

- 14\. Le workflow de build : droits, connexion, publication.
- 15\. L'étiquette qui écrase : retrouver ce qui a été publié.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 07 - Construire, versionner, revenir arrière" -->
<!-- _header: "" -->

# 07 - Construire, versionner, préparer le déploiement et revenir arrière

## Ce qu'on livre vraiment

- Une image de production n'est pas celle du poste
- Versionner ce qu'on livre
- Migration et données
- Revenir arrière

---

## Multi-stage : un builder, un runtime

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.12-slim AS runtime
COPY --from=builder /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY . .
USER app
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- `COPY . .` fait entrer le `.venv`, le `.env` et la base : des secrets dans un artefact qui circule.
- Le code copié avant les dépendances fait réinstaller à chaque virgule corrigée.
- Sans `USER`, le processus tourne en `root`.
- Seul le dernier étage devient l'image : le premier construit et disparaît.

---

## Trois étiquettes suffisent

| Étiquette | Ce qu'elle rend possible | Ce qu'elle risque |
| --- | --- | --- |
| `sha-a1b2c3d` | relier une image à un état exact du code | illisible à la main |
| `1.4.0` | nommer une livraison, revenir dessus | aucune, si on ne la réécrit jamais |
| `latest` | essayer rapidement | deux machines lancent deux codes |

- Le `sha` est la seule étiquette qui réponde sans ambiguïté à la question "quel code tourne".
- Une version ne se réécrit jamais : deux images sous `1.4.0` rendent la question définitivement sans réponse.
- L'API se numérote sur son contrat : majeur pour une rupture, mineur pour un ajout, correctif sans effet.
- L'image et l'API portent le même numéro, sinon personne ne tient le tableau de correspondance.

---

## Le retour arrière est une image, pas un commit

```bash
printf 'IMAGE_TAG=1.3.0\n' > .env
docker compose pull api
docker compose up -d --wait --wait-timeout 60
```

- `git revert` fabrique un commit à reconstruire, tester, étiqueter, publier : le repli dure le temps du pipeline.
- L'image précédente existe déjà dans le registre et n'attend qu'un `pull`.
- Le retour rétablit aussi le défaut que la version corrigeait : c'est un arrêt de la dégradation, pas une réparation.
- Les données écrites sous la version fautive restent, et une migration incompatible fait échouer le repli.
- Pendant un incident, `docker compose down` suffit ; `down -v` détruit le volume, donc la base.

---

## Ce que ce bloc a livré

- Deux pipelines séparés : un verdict sur chaque changement, une image sur chaque tag.
- Une image en deux étages, sans le `.venv` ni le `.env`, exécutée par un utilisateur non privilégié.
- Trois étiquettes, une seule qui ne bouge pas, et une version qui suit le contrat de l'API.
- Une procédure de repli écrite, déjà exécutée une fois, qui dit ce qu'elle ne répare pas.

---

## Un utilisateur qui n'est pas root

- Par défaut, un conteneur exécute son processus sous l'identifiant 0, celui du superutilisateur, qui peut écrire partout et possède les fichiers qu'il crée dans un volume.
- Quatre lignes créent un compte de système, lui donnent `/app` et `/data`, puis basculent dessus par `USER app` : un défaut d'exécution ne permet plus d'écrire dans les bibliothèques installées ni d'installer un paquet, et le processus écrit toujours dans `/data`.
- `docker run --rm --entrypoint id <image>` rend une sortie du genre `uid=999(app) gid=999(app)` : le numéro dépend de l'image de base, ce qui compte est le nom, `app`.
- `--entrypoint id` remplace la commande de l'image pour cet appel seul ; sans lui, le conteneur démarre le serveur et la commande n'affiche rien d'utile.
- Un volume nommé créé par Docker appartient à `root` si le `Dockerfile` ne crée pas `/data` avant de basculer de compte : l'API échoue alors à ouvrir sa base, avec un message d'autorisation qui ne parle pas de Docker.

---

## Une version qui veut dire quelque chose

Une API se numérote sur son contrat, c'est-à-dire sur ce que l'appelant a le droit d'attendre : les six routes, les champs des corps, les codes de statut, et l'enveloppe d'erreur `{code, message}` avec ses quatre codes métier.

| Changement | Numéro | Exemple sur le socle |
| --- | --- | --- |
| incompatible pour l'appelant | majeur | renommer `capacite` en `places` |
| ajout compatible | mineur | ajouter `GET /salles/{id}/reservations` |
| sans effet sur le contrat | correctif | répondre `capacite_depassee` au lieu de `salle_indisponible` |

- L'image et l'API portent le même numéro, sinon il faut un tableau pour rapprocher les deux et personne ne le tient à jour.
- Un changement majeur se prépare : une route qu'on retire est d'abord dépréciée, le temps que les appelants suivent.
- Pour qu'une image porte sa version autrement que par son adresse : `ARG VERSION=dev` puis `LABEL org.opencontainers.image.version="${VERSION}"`, que `docker inspect --format` relit sur le conteneur en service.
- Une version ne se réécrit pas : pousser deux images sous `1.4.0` est accepté par un registre et rend la question "quelle image est 1.4.0 ?" définitivement sans réponse.

---

## Un service, un volume, une variable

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

- `image` cite une étiquette, jamais `latest`, et `${IMAGE_TAG:-1.4.0}` la rend réglable depuis un `.env` sans toucher au fichier versionné : le retour arrière devient une ligne.
- `volumes` déclare un volume nommé, qui survit à `docker compose down` ; seul `down -v` le supprime. Une liaison de répertoire ferait l'inverse : le fichier vivrait sur l'hôte, avec ses droits et ses sauvegardes à gérer à la main.
- `env_file` charge la configuration qui n'appartient pas au code, en clair, et `docker compose config` l'affiche résolue : un `compose config` collé dans un ticket publié un secret.

---

## Trois réglages qui décident à l'exécution

- `env_file: .env` charge la configuration qui n'appartient pas au code, en clair, et `docker compose config` l'affiche résolue : un `compose config` collé dans un ticket publié un secret.
- `environment` sert à ce qui doit être écrit dans le fichier versionné, comme le chemin de la base dans le volume ; `env_file` à ce qui n'y a pas sa place.
- `restart: on-failure:3` borne les redémarrages : un conteneur qui échoue en boucle s'arrête au troisième plutôt que de tourner indéfiniment, et `docker compose ps` montre alors un état stable au lieu d'un compteur qui monte.
- `ports` publie `8000:8000` et rend le service joignable depuis l'hôte ; dans un réseau de plusieurs services, les autres l'appellent par son nom, sans passer par le port publié.
- `name: reservations` nomme le projet, donc le préfixe des conteneurs et des volumes : sans lui, c'est le nom du répertoire qui décide, et le volume change si on clone ailleurs.

---

## Attendre que ce soit prêt

- L'attente entre deux services s'écrit d'ordinaire `depends_on` avec `condition: service_healthy` : un service démarre quand la sonde de l'autre passe au vert.
- Ici `api` est seul, donc l'attente est portée par l'entrée du conteneur, qui migre avant de servir : la sonde reste rouge tant que rien n'écoute sur le port, ce qui est exactement l'état pendant la migration.
- `docker compose up -d --wait --wait-timeout 60` bloque jusqu'à ce que le service soit sain, au lieu de rendre la main sur un conteneur qui n'a pas encore ouvert sa base. Un `sleep 5` attendrait cinq secondes même quand la migration en prend trente.
- La sonde du fichier : `test: ["CMD", "python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/health/live', timeout=2)"]`, avec `interval: 10s`, `timeout: 3s`, `retries: 3` et `start_period: 20s`.
- Elle n'emploie pas `curl`, absent de l'image `slim` : elle passe par `python` et `urllib`, déjà présents.
- Une sonde ne prouve pas que l'application fonctionne : elle prouve qu'une route de santé répond, pas que `POST /reservations` réserve quoi que ce soit.

---

## Ce qui casse entre deux versions

- `SQLModel.metadata.create_all` crée les tables absentes et ne touche jamais à une table existante : un champ ajouté à un modèle ne modifie rien sur une base déjà remplie, et le décalage apparaît au premier `INSERT`, pas au démarrage.

| Changement | Version précédente | Migration applicable |
| --- | --- | --- |
| colonne ajoutée avec valeur par défaut | lit et écrit sans la connaître | `ALTER TABLE ... ADD COLUMN ... DEFAULT` |
| colonne renommée ou supprimée | ne peut plus lire | reconstruction de table |
| contrainte resserrée | ne peut plus écrire | reconstruction de table |

- Ce que SQLite répond alors : l'insertion passe quand la colonne a une valeur par défaut, `no such column: effectif` quand elle a été renommée, `NOT NULL constraint failed` quand la contrainte a été resserrée.
- `ALTER TABLE ... ADD COLUMN ... NOT NULL` sans valeur par défaut y est même refusé, avec `Cannot add a NOT NULL column with default value NULL` : la forme qui casse le retour arrière ne s'écrit pas par mégarde.
- La règle de conception tient en un mot, élargir puis resserrer : une colonne s'ajoute avec une valeur par défaut, l'ancienne image continue de fonctionner, le resserrement vient plus tard.

---

## Une migration simple, sans outil lourd

- SQLite inscrit un entier dans l'en-tête de son fichier, lisible par `PRAGMA user_version`, que rien n'utilise par défaut : il suffit de s'en servir comme numéro de schéma.

```python
MIGRATIONS = {1: "ALTER TABLE reservation ADD COLUMN participants TEXT NOT NULL DEFAULT '[]'"}

def migre() -> None:
    SQLModel.metadata.create_all(engine)
    depart = version_en_base()          # PRAGMA user_version
    for numero in sorted(n for n in MIGRATIONS if n > depart):
        with engine.begin() as connexion:
            connexion.execute(text(MIGRATIONS[numero]))
            connexion.execute(text(f"PRAGMA user_version = {numero}"))
```

- Les deux instructions d'une migration sont dans la même transaction : une interruption au milieu annule la colonne et le numéro ensemble, et la migration se rejoue au redémarrage.
- La sauvegarde précède la migration, et elle ne s'écrit pas avec `cp` : une copie pendant une écriture peut saisir un état intermédiaire.

---

## Sauvegarder avant de migrer, et le prouver

- L'instantané cohérent passe par `depuis.backup(vers)` du module `sqlite3`, qui travaille même quand la base sert, là où une copie de fichier peut saisir une écriture à moitié faite.
- Une sauvegarde dont personne n'a vérifié la lecture n'est pas une sauvegarde : `PRAGMA integrity_check` rend `ok`, et le compte de lignes se compare avant et après la migration.
- Dans `entrypoint.sh`, `set -eu` interrompt au premier échec au lieu de laisser le serveur démarrer sur une base incomplète.
- `exec uvicorn` remplace le shell : le serveur devient le processus principal du conteneur et reçoit le signal d'arrêt.
- Sans `exec`, le shell reste le processus principal, le signal se perd, et `docker compose stop` attend dix secondes avant un `SIGKILL` qui coupe les requêtes en cours.

---

## Une procédure écrite et essayée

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

- La quatrième étape vérifie sur le service, pas sur Docker : un `POST /reservations` sur une salle libre, puis un `GET /reservations/{id}` sur celle qu'on vient de créer.
- La cinquième n'a lieu que si une migration est passée entre-temps : restaurer la sauvegarde de l'entrée du conteneur, et l'écrire au compte rendu, puisque cette étape perd les écritures de l'intervalle.
- Pendant un incident, `docker compose down` suffit et `down -v` détruit le volume, donc la base, donc la possibilité même de restaurer : les deux commandes diffèrent d'une lettre.
- Chacune produit une information dont la suivante a besoin, et c'est ce qui rend la procédure utilisable à froid.

---

## Ce qui n'est pas au programme

- Aucune étape du chapitre ne parle à une autre machine : le registre reçoit une image, et rien ne la tire ailleurs que sur le poste qui la construit.
- Déployer pour de vrai ajouterait une machine cible joignable avec un moyen d'authentification pour le pipeline, un emplacement de données qui survit à la machine et non un volume local, et une fenêtre de maintenance, parce qu'un redémarrage coupe les requêtes en cours.
- Un proxy en terminaison TLS, qui porte le certificat et route le nom de domaine vers le conteneur : sans lui, rien n'est chiffré sur le réseau et le port 8000 est exposé tel quel.
- Une sauvegarde qui quitte la machine, et une restauration déjà essayée : une copie sur le même disque disparaît avec le disque, et une restauration jamais exécutée n'est qu'une intention.
- Une supervision avec un destinataire : une métrique, un seuil, une alerte, et quelqu'un que l'alerte réveille. Sans le dernier terme, la panne est découverte par un utilisateur.

---

<!-- _class: exercise -->

## Exercices du chapitre 07

Énoncés et corrigés : [exercices 16 à 18](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/07-build-deploiement.md#07-exercices).

- 16\. L'image multi-stage : la construire, puis lire sa taille.
- 17\. Attendre que le schéma soit là : migration avant serveur.
- 18\. La procédure de repli : l'écrire, puis l'exécuter une fois.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 08 - Journalisation par middleware" -->
<!-- _header: "" -->

# 08 - Journalisation par middleware

## Ce qu'un journal doit permettre de répondre

- Ce qu'un journal doit permettre de répondre
- Un middleware dans FastAPI
- Corréler les événements
- Ce qui ne doit jamais apparaître

---

## Trois questions qu'un journal doit permettre

- Que s'est-il passé, sur quelle route, et avec quel résultat.
- Pour qui, et depuis où.
- Combien de temps cela a-t-il pris, et cela recommence-t-il.

| Ligne | Écrite par | Ce qu'elle permet de répondre |
| --- | --- | --- |
| Accès | un middleware, une ligne par requête | quelle route, quel statut, en combien de temps |
| Applicatif | le code métier, aux points de décision | quelle règle s'est appliquée, sur quelle ressource |
| Sécurité | le contrôle d'accès, la limitation de débit | qui a tenté quoi, et si le refus est prononcé |

Un nom de champ est un contrat : renommer `statut` en `status` casse les recherches écrites avant, sans qu'aucun test ne tombe.

---

## Le middleware, et la durée qu'il mesure

```python
async def journaliser(request: Request, call_next) -> Response:
    debut = time.perf_counter()
    reponse = await call_next(request)
    journal.info(
        "requete traitee",
        extra={
            "route": request.url.path,
            "statut": reponse.status_code,
            "duree_ms": int((time.perf_counter() - debut) * 1000),
        },
    )
    return reponse
```

- `perf_counter` mesure un temps monotone ; `time.time` peut reculer et faire apparaître une durée négative.
- Le compteur démarre à la première instruction, sinon la durée exclut le travail qu'on voulait mesurer.
- Un entier de millisecondes se compare et se trie ; un flottant produit des lignes incomparables.
- Cette version n'écrit rien quand le service lève : l'exception remonte sans passer par la ligne qui suit.

---

## Un cas de fuite, et sa correction

```text
INFO validation echouee POST /auth/login corps={"email": "camille.martin@example.org", "password": <saisi>}
WARNING validation echouee route=/auth/login champs=en_email,en_password
```

- Le corps d'une requête ne s'écrit jamais : on veut les noms des champs fautifs, pas leurs valeurs.
- Les en-têtes ne s'écrivent pas en bloc : `Authorization` et `Cookie` sont des secrets par construction.
- Masquer par liste d'autorisation, jamais par liste d'interdiction : cinq champs nommés, courts, relus en revue.
- Une adresse IP est une donnée personnelle ; masquer sa partie terminale garde le réseau et perd la machine.

---

## Ce qu'un `print` ne permet pas

- Un `print` fait exactement une chose : écrire une chaîne sur la sortie standard. Il ne porte ni niveau, ni horodatage, ni nom d'émetteur, et il ne s'éteint pas.
- Il ne se filtre pas : sans niveau, la seule façon de taire une ligne en production est de supprimer le `print`, c'est-à-dire de modifier le code.
- Il ne dit pas qui parle : dans un service d'une dizaine de modules, la chaîne seule ne dit pas si la ligne vient du middleware, du service de réservation ou du contrôle d'accès.
- Il ne se compte pas : une ligne libre se relit, elle ne s'agrège pas.
- Sur `2027-01-19 10:12:04 POST /reservations 201 (7ms)`, combien de requêtes ont échoué ? Un `grep " 500 "` compte aussi celles qui ont duré 500 millisecondes et les corps qui contiennent 500. Sur un statut rangé dans un champ, la même question se répond par une comparaison de valeur.

---

## Une ligne, un événement, des champs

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

- Ce qui n'a rien à y faire : l'URL complète avec sa chaîne de requête, qui peut porter une valeur qu'on ne veut pas conserver ; les en-têtes en bloc ; le corps de la requête.

---

## Ce qu'un journal ne doit pas écrire, et à quel niveau

- L'agent utilisateur remplit le fichier sans jamais répondre à une question : sa variété est infinie, et il ne dit rien de ce qui s'est passé.
- Le niveau décide de ce qui existe : `INFO` pour les accès et les refus métier, `WARNING` pour ce qui est anormal sans être fatal, `ERROR` pour ce qui a interrompu une requête.
- Passer une route en `DEBUG` en production ne rend pas le journal plus utile : elle le remplit, et la ligne qu'on cherchera se noie dans celles qu'on n'a pas demandées.
- Sur un volume trop haut, la réponse n'est pas de baisser le niveau mais de ne pas écrire : une sonde de santé appelée toutes les dix secondes sort du middleware avant même la mesure.
- Si le volume reste ingérable, la ligne s'écrit une fois sur N et le dit, par un champ `echantillon: 10` : sans ce champ, le lecteur compte un dixième des requêtes en croyant les compter toutes.
- Aucun formateur ne produit un objet replié sur plusieurs lignes : les collecteurs lisent ligne par ligne, et une entrée de dix lignes compte pour dix.

---

## Le formateur, et la sortie

- `logging` sépare ce qui est journalisé de la façon dont il est rendu : une sous-classe de `logging.Formatter` décide de la forme, et le même enregistrement peut partir en JSON sur la sortie standard et en texte lisible dans un fichier.
- Les champs supplémentaires arrivent par le paramètre `extra`, que le formateur relit par `getattr(record, champ, None)` et ignore quand ils sont absents : la même classe sert pour une ligne d'accès et pour une ligne métier.
- `ensure_ascii=False` garde les accents lisibles au lieu de les rendre en séquences d'échappement, et `formatException` range la trace dans le champ `exception`.
- Un piège se paie à la première requête, pas au démarrage : `journal.info("essai", extra={"message": "valeur"})` lève `KeyError: "Attempt to overwrite 'message' in LogRecord"`, et il en va de même pour `name`, `levelname` et `asctime`. Un nom propre au domaine, `statut` ou `request_id`, passe.
- La sortie va sur la sortie standard : le conteneur la capture, l'outil d'exploitation la relit, et un fichier de journal dans le conteneur demanderait en plus une rotation, une purge et un volume.
- Mesuré : 263, 265 et 263 caractères selon la requête, soit un quart de kilooctet, et 260 kilooctets à mille requêtes. Une exception tient dans la même ligne, ses retours à la ligne échappés par JSON.

---

## Un identifiant par requête

- Généré, il vient de `uuid.uuid4().hex`, un identifiant de 32 caractères hexadécimaux, sans tiret et sans dépendance : il garantit l'unicité mais ne relie rien hors du service.
- Repris de l'appelant, il arrive dans un en-tête `X-Request-ID` posé par un proxy inverse ou par un autre service, et le même identifiant traverse alors toute la chaîne : c'est la seule façon de suivre une requête d'un bout à l'autre d'un système.
- Reprendre a un prix, et c'est le point qu'on oublie : une valeur venue du client est une donnée non fiable. Écrite telle quelle, elle peut mesurer quatre mille caractères, contenir un retour à la ligne qui fabrique une fausse entrée, ou recopier un fragment de JSON.
- La parade tient en deux contrôles appliqués avant l'écriture, la longueur et le jeu de caractères : une valeur acceptée si elle correspond à `[A-Za-z0-9._-]{1,64}`, un identifiant généré sinon.

---

## Le faire circuler

- Le middleware connaît l'identifiant, le service ne le connaît pas ; le transmettre en paramètre à travers chaque fonction modifierait toutes les signatures pour une préoccupation qui n'a rien à voir avec le domaine.
- Une `ContextVar` porte une valeur propre à la tâche asynchrone en cours : deux requêtes simultanées ne voient jamais l'identifiant l'une de l'autre, contrairement à une variable de module partagée.
- Un `logging.Filter` qui pose `record.request_id` s'attache au gestionnaire, une fois, et non à chaque appel : toutes les lignes écrites pendant la requête portent l'identifiant, y compris celles du service de réservation, sans qu'il ait à en connaître l'existence.
- La valeur se pose au début du middleware, qui garde le jeton rendu par `set`, et se remet à sa valeur précédente par `reset(jeton)` dans un `finally`, après l'écriture de la ligne d'accès. Sans ce `reset`, l'identifiant se retrouve sur les lignes d'une tâche de fond qui n'a rien demandé.
- L'identifiant repart dans un en-tête de réponse `X-Request-ID` : un utilisateur qui signale une lenteur le cite, et on retrouve ses lignes exactes sans lui demander l'heure de l'incident.

---

## Les données personnelles

- Une adresse IP est une donnée personnelle au sens du RGPD, comme un nom, une adresse électronique ou un numéro de téléphone : le journal d'un service en manipule donc en permanence, sans que personne ne l'ait décidé.
- Chaque réservation du socle porte un `demandeur`, qui est un nom de personne : écrire `demandeur=Camille Martin` met une donnée nominative dans un fichier que personne n'audite, pour répondre à une question qui n'a rien à voir avec le diagnostic d'une panne.
- La règle de travail est de n'écrire que ce qui répond à une question posée : une ligne d'accès répond à quelle route, quel statut, combien de temps, et n'a pas besoin du nom du demandeur ni du contenu de sa réservation.
- Quand le service est authentifié, un identifiant technique remplace le nom et remplit le même rôle ; quand il ne l'est pas, comme ici, la bonne réponse est de ne rien écrire.
- Un journal est souvent moins protégé que la base qu'il décrit : pas de contrôle d'accès, pas de chiffrement, une durée de conservation décidée par défaut.

---

## Anonymiser plutôt que supprimer

```python
def anonymise_ip(ip: str | None) -> str:
    """Masque la partie terminale d'une adresse IP."""
    if not ip:
        return "inconnu"
    if ":" in ip:
        return ":".join(ip.split(":")[:4]) + "::"
    parties = ip.split(".")
    return f"{parties[0]}.{parties[1]}.{parties[2]}.0" if len(parties) == 4 else ip
```

- Supprimer l'adresse entière règle le problème de confidentialité et en crée un autre : on ne distingue plus un client qui martèle une route d'un millier de clients qui la consultent, et c'est pourtant la première question qu'on se pose devant une panne de charge.
- Masquer la partie terminale garde le réseau, qui est ce qui diagnostique, et perd ce qui désigne une machine : `192.168.1.37` devient `192.168.1.0`, et une adresse IPv6 garde ses quatre premiers groupes suivis de `::`.
- Une adresse absente rend `inconnu`, et une forme inattendue est rendue telle quelle plutôt que de lever une exception dans le chemin d'une requête.

---

<!-- _class: exercise -->

## Exercices du chapitre 08

Énoncés et corrigés : [exercices 19 à 21](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/08-journalisation-middleware.md#08-exercices).

- 19\. Trouver la fuite : la ligne qui publie ce qu'elle ne devrait pas.
- 20\. La ligne JSON : une par requête, avec l'échec compris.
- 21\. L'identifiant qui relie : le poser, le propager, le remettre.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 09 - Healthchecks et disponibilité" -->
<!-- _header: "" -->

# 09 - Healthchecks et disponibilité

## Vivant n'est pas prêt

- Vivant n'est pas prêt
- Deux routes, deux contrats
- Brancher la sonde sur Docker
- Ce qu'une sonde ne remplace pas

---

## Vivant n'est pas prêt

![h:220](assets/sondes-liveness-readiness.svg)

- La vivacité demande si le processus répond encore : elle attrape un serveur figé, et rien d'autre.
- Une vivacité qui interroge la base tue le service : redémarrer ne répare pas une dépendance absente.
- La disponibilité demande si l'on peut envoyer des requêtes : son verdict retire du trafic, il ne tue pas.
- Vivant, pas prêt : un conteneur qui migre avant de servir répond 503, et c'est une information juste.

---

## Brancher une sonde sur Docker

```dockerfile
HEALTHCHECK --interval=10s --timeout=3s --start-period=30s --retries=3 \
    CMD python -c "import urllib.request as u; \
        u.urlopen('http://127.0.0.1:8000/health/live')"
```

- Le contrôle tourne dans le conteneur : `127.0.0.1` et le port interne, jamais le port publié.
- `python:3.12-slim` n'a ni `curl` ni `wget` : la forme `python -c` évite d'ajouter une dépendance et une surface d'attaque.
- Sans `--start-period`, un service qui crée ses tables est déclaré mort avant d'avoir fini de naître.
- Docker ne redémarre pas un conteneur `unhealthy` : `docker ps` affiche `Up 3 minutes (unhealthy)` et rien d'autre.

---

## La sonde qui tue le service

- Écrire une seule sonde pour les deux questions se paie dans cet ordre : elle interroge la base, la base répond mal, la sonde échoue, l'hébergeur tue le conteneur, le conteneur redémarre et réinterroge la même base.
- Le cycle s'aggrave à chaque tour : chaque redémarrage rejoue la migration, qui prend un verrou en écriture sur le fichier de base et ralentit les instances survivantes. Les journaux se remplissent de démarrages, et la panne d'une dépendance devient une panne de l'API.
- Un conteneur dont la vivacité échoue n'est remplacé que si l'hébergeur sait le faire : un orchestrateur le remplace, Docker seul se contente de le marquer `unhealthy` et le laisse tourner.
- Le piège de temps : par défaut la fenêtre de démarrage vaut zéro, le contrôle passe toutes les trente secondes, et trois échecs consécutifs concluent. Un service qui a besoin d'une minute pour créer ses tables est donc déclaré mort avant d'avoir fini de naître.
- La fenêtre de démarrage existe exactement pour cela : les échecs qu'elle contient ne comptent pas dans le quota.

---

## Le contrat de chaque route

| Route | Question | Code quand tout va bien | Code sinon | Ce qu'elle touche |
| --- | --- | --- | --- | --- |
| `GET /health/live` | le processus répond-il ? | 200 | aucune réponse | rien |
| `GET /health/ready` | peut-on m'envoyer des requêtes ? | 200 | 503 | la base, en lecture seule |

- La vivacité n'a pas de code d'échec, et ce n'est pas un oubli : si le processus ne répond plus, la connexion échoue ou expire, ce qui est déjà un verdict. Lui faire rendre un code supposerait qu'il est encore capable de l'écrire.
- La disponibilité rend 503, et non 500 : le 500 dit qu'une requête a échoué à cause du serveur, le 503 dit que le service est temporairement indisponible et que la demande peut être retentée.
- Le modèle `EtatSante`, avec ses deux champs `statut` et `base`, reste le contrat unique des deux issues : le paramètre `reponse: Response` ne change que le code de statut, et la documentation automatique l'affiche une fois pour toutes.
- Ce corps ne reprend pas l'enveloppe `{code, message}` du métier : une sonde est lue par une machine, et son échec n'est pas un refus métier.
- Un corps de sonde est souvent public : il ne doit nommer aucune adresse de base, aucune version, aucune trace d'exécution. `base: indisponible` suffit à un répartiteur de charge.

---

## Ce qu'une sonde a le droit de faire

- Une sonde s'exécute en boucle, indéfiniment, sur chaque instance, y compris quand le service est déjà chargé : ce régime particulier interdit trois choses.
- Aucune écriture : une sonde qui insère une ligne de contrôle, vide un cache ou purge un fichier transforme la surveillance en générateur de charge, et laisse des traces dans les données qu'on croyait propres.
- Aucun calcul lourd : une requête qui balaie une table ajoute du travail précisément au moment où le service est lent, donc la sonde échoue à cause de sa propre lenteur et le diagnostic tourne en rond.
- Aucune exception non attrapée : une sonde qui lève rend 500, ce qui est un autre code, un autre sens, et une trace d'exécution dans le journal à chaque passage.
- La vérification retenue est la plus petite possible : `SELECT 1` sur une connexion déjà prête, dans la limite de temps du protocole.
- Sur SQLite, l'attente par défaut avant d'abandonner sur un fichier verrouillé est de cinq secondes : déjà trop long pour une sonde appelée toutes les dix secondes, et cela se règle à la création du moteur, pas dans la route.

---

## `HEALTHCHECK` : cinq options, un verdict

| Option | Valeur par défaut | Ce qu'elle règle |
| --- | --- | --- |
| `--interval` | 30s | temps entre deux contrôles |
| `--timeout` | 30s | durée au-delà de laquelle un contrôle compte comme échec |
| `--start-period` | 0s | fenêtre de démarrage dont les échecs ne comptent pas |
| `--start-interval` | 5s | cadence des contrôles pendant cette fenêtre |
| `--retries` | 3 | nombre d'échecs consécutifs avant de conclure |

- Le code de sortie fait le verdict : 0 pour un conteneur sain, 1 pour un conteneur malade, 2 réservé et à ne pas employer.
- Seule la dernière instruction `HEALTHCHECK` prend effet, et `HEALTHCHECK NONE` désactive celle qu'une image de base aurait laissée : une sonde héritée sans le savoir est une sonde qu'on n'a pas relue.
- Quand `curl` est présent, il s'emploie avec `-f`, faute de quoi le programme sort avec le code 0 sur une réponse 500 et la sonde passe au vert alors que le service rend des erreurs.
- Installer un client HTTP pour la seule sonde ajoute une dépendance et une surface d'attaque à l'image : c'est pourquoi les images `slim` passent par `python -c`.

---

## `healthcheck` et `depends_on` dans le compose

- Le fichier de composition reprend les mêmes réglages sous d'autres noms, et sa déclaration remplace celle de l'image : la fenêtre de démarrage troque son trait d'union contre un souligné, `--start-period` devenant `start_period`, et `disable: true` correspond à `HEALTHCHECK NONE`.
- En forme longue, `depends_on` accepte trois conditions : `service_started`, qui est la valeur par défaut, `service_healthy` et `service_completed_successfully`.
- Seule la deuxième consulte une sonde, et elle n'attend que le démarrage : Compose évalue la condition une fois, puis ne retire pas le service dépendant si la dépendance tombe malade plus tard. Un `depends_on` mal compris se prend pour une surveillance continue qu'il n'est pas.
- Ici le motif ne s'applique pas, et il vaut mieux le dire que le contourner : la base est un fichier SQLite, pas un service, donc `condition: service_healthy` n'a aucune cible. L'attente est portée par la commande du conteneur, qui exécute `python -m app.db.init` avant de lancer le serveur.
- Pendant cette migration, `/health/live` répond déjà et `/health/ready` répond 503 : l'état vivant mais pas prêt est observable de l'extérieur, sans qu'un conteneur ait à attendre l'autre.
- La directive s'exerce vraiment sur une variante à deux services : un service `migrate` ponctuel, attendu par `api` en `service_completed_successfully`.

---

## Ce qu'une sonde ne remplace pas

- Un 200 ne dit rien de la qualité de ce qui est rendu : une route peut répondre correctement une liste vide parce qu'une requête a silencieusement porté sur la mauvaise table, et une sonde verte ne verra rien, puisqu'elle n'appelle pas cette route.
- Le même angle mort vaut pour la durée : une sonde qui tolère trois secondes avant de conclure déclare sain un service qui met deux secondes à rendre une réponse attendue en trois cents millisecondes.
- La latence se mesure, elle ne se sonde pas : c'est une série de valeurs, pas un verdict binaire.
- Trois instruments, trois lecteurs : la sonde est lue par la plateforme, qui en tire une décision mécanique ; le journal est lu par une personne, à la recherche d'une requête précise et de son identifiant ; la métrique est lue par un seuil, parce qu'elle agrège et se compare dans le temps.
- Conséquence pratique, héritée du chapitre précédent : une sonde appelée toutes les dix secondes sur chaque instance remplit le journal d'accès de lignes sans intérêt. Le chemin de santé s'en filtre, et ne reste en journal applicatif que quand la sonde rend 503, parce que c'est alors un fait et non du bruit.

---

<!-- _class: exercise -->

## Exercices du chapitre 09

Énoncés et corrigés : [exercices 22 et 23](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/09-healthchecks.md#09-exercices).

- 22\. Les deux sondes : deux routes, deux contrats, deux réactions.
- 23\. Vivant mais pas prêt : rendre l'état observable de l'extérieur.

---

<!-- _class: intercalaire -->
<!-- header: "Module 5 · 10 - Métriques et alerting" -->
<!-- _header: "" -->

# 10 - Métriques et alerting : perspectives

## Ce qu'on saurait faire ensuite

- Logs, métriques et traces : rôles différents
- Méthode RED : taux, erreurs, durée
- Compteur, jauge et histogramme
- Règle d'alerte : symptôme, seuil, durée, destinataire

---

## Le modèle RED, en trois axes

![h:200](assets/modele-red.svg)

| Axe | Question posée | Ce qu'il ne dit pas |
| --- | --- | --- |
| Débit | le service est-il sollicité, et à quel rythme | si les réponses sont bonnes |
| Erreurs | quelle part des requêtes échoue | si le service est lent |
| Durée | combien de temps attend l'usager | pourquoi il attend |

- Quand une seule mesure doit être posée, c'est la durée : un tableau vert peut cacher une attente de trois secondes.
- Les trois refus métier ne sont pas des erreurs : une salle déjà prise est un fonctionnement normal.

---

## D'un seuil à une alerte utile

- Un seuil rond, du type 80 %, ne se déclenche jamais, ou tous les jours jusqu'à ce que plus personne ne le lise.
- Trois questions avant de le poser : seuil de quoi, sur quelle fenêtre, pendant combien de temps.
- Alerter sur le symptôme, pas sur la cause : un seuil de processeur se déclenche pendant une compilation.
- Une règle sans destinataire n'existe pas : Prometheus évalue, Alertmanager groupe et envoie.
- Le message porte ce qui est cassé et où, depuis quand, la première vérification et le lien vers la procédure.
- `for: 10m` interdit de sonner sur une pointe.

---

## Trois signaux, trois questions

| Signal | Question à laquelle il répond | Forme | Coût |
| --- | --- | --- | --- |
| journal | que s'est-il passé sur cette requête précise ? | lignes horodatées, texte ou JSON | proportionnel au trafic |
| métrique | combien, à quelle fréquence, dans quelle proportion ? | nombres agrégés dans le temps | fixe par série, quel que soit le trafic |
| trace | par où la requête est-elle passée, et où le temps s'est perdu ? | arbre de segments horodatés | proportionnel au trafic, échantillonné |

- La question décide du signal : une réservation échouée pour un usager se cherche dans le journal avec son identifiant de corrélation ; une lenteur qui touche une route entière se voit dans une distribution de durées ; un appel qui traverse trois services se lit dans une trace.
- L'identifiant de corrélation est le fil : une ligne de journal le porte, une trace aussi. Une métrique ne le porte pas et ne le peut pas, elle compte des milliers de requêtes à la fois, et c'est pourquoi un tableau de bord ne remplace pas un journal.
- La trace se paie au volume et se règle par échantillonnage : une requête sur cent, ou seulement celles qui dépassent un seuil de durée. L'échantillon garde les cas intéressants et perd la vue d'ensemble.
- Sur une application à un seul service, la trace apprend peu : elle prend son sens le jour où l'API interroge un service de facturation ou une file de messages.

---

## Agréger, garder, et ce que cela coûte

- Le journal du chapitre précédent porte déjà la durée et le statut, en JSON : ces lignes répondent à la question "que s'est-il passé", pas à la question "combien".
- Poser la question à un journal coûte un parcours complet : sur une heure de trafic c'est un script, sur un mois une base de données, sur un trimestre un projet.
- La même question posée à un histogramme coûte une soustraction : les durées sont rangées dans des seaux à l'écriture, et le nombre de requêtes au-dessus d'une seconde est déjà compté.
- Un journal se garde des jours, une métrique agrégée se garde des mois : quelques octets par point, et un point toutes les quinze secondes suffit à décrire une tendance.
- Une ligne pèse quelques centaines d'octets : à 200 requêtes par minute, 288 000 lignes par jour, 8,6 millions sur un mois, et environ 3,5 milliards d'octets à 400 octets par ligne.
- La conséquence n'est pas d'écrire moins mais d'écrire autre chose : le journal garde ce qui est rare et explicatif, la métrique ce qui est fréquent et sans intérêt pris une ligne à la fois. Un journal qui porte tout le trafic finit échantillonné ou purgé pour tenir dans le disque, souvent le jour où l'on en a besoin.

---

## Compteur, jauge, histogramme, résumé

| Type | Sens de variation | Ce qu'il mesure | Comment on le lit |
| --- | --- | --- | --- |
| compteur | croît seulement, repart de zéro au redémarrage | un total cumulé | par sa vitesse : `rate()` ou `increase()` |
| jauge | monte et descend librement | une valeur instantanée | telle quelle |
| histogramme | croît, rangé par seaux de valeur | une distribution | par ses seaux, puis `histogram_quantile()` |
| résumé | croît, quantiles calculés dans le processus | une distribution, quantiles figés | par ses quantiles, non agrégeables |

- Un compteur ne décroît jamais, sauf remise à zéro du processus, et c'est cette remise à zéro que `rate()` sait reconnaître ; son nom porte le suffixe `_total`.
- `increase(nom[5m])` rend le nombre d'événements sur cinq minutes, `rate(nom[5m])` ce nombre divisé par la durée : une fenêtre de cinq minutes avec une confirmation de dix est le réglage courant.
- Une jauge porte une valeur du moment : requêtes en cours, taille du fichier SQLite, nombre de salles. Relevée toutes les quinze secondes, elle ne dit rien des pointes entre deux relevés.
- Le résumé calcule ses quantiles dans le processus, ce qui interdit de les additionner entre deux instances : la moyenne de deux 95e centiles n'est pas le 95e centile de l'ensemble. Sur plusieurs conteneurs, c'est rédhibitoire, et l'histogramme le remplace.

---

## Les seaux, et ce qu'on en lit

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

- Les comptes sont cumulatifs : le seau `le="0.5"` contient aussi les requêtes du seau `le="0.1"`, et `+Inf` vaut exactement `_count`. Lire chaque seau comme sa tranche donne une distribution fausse et parfaitement crédible.
- Trois séries sortent d'une même mesure : les comptes cumulés par borne, la somme des valeurs observées, et le nombre total d'observations.
- Les bornes se fixent à l'instrumentation, pas au moment de la requête, et doivent encadrer les valeurs qui intéressent : une dizaine suffit, serrées là où se joue la décision, souvent autour de la seconde.
- Sur l'API : 0,05, 0,1, 0,25, 0,5, 1, 2,5 et 5 secondes, plus la borne `+Inf` obligatoire. Au-delà de 5 secondes, un seul seau suffit, parce qu'un histogramme n'a pas à distinguer huit secondes de quarante.
- `histogram_quantile(0.95, ...)` interpole à l'intérieur du seau qui contient le quantile : un 95e centile annoncé à 480 millisecondes sur un seau qui va de 0,1 à 0,5 est une estimation, pas une mesure.

---

## Ce qu'un quantile ne dit pas

- Un 95e centile à 900 millisecondes signifie que 5 % des requêtes ont attendu plus, sans dire combien de temps : les pires cas peuvent être à quatre secondes comme à quarante. Pour voir la queue d'une distribution, on lit les seaux ou on ajoute un quantile plus haut.
- Une moyenne cache exactement ce qu'on cherche : sur mille requêtes dont dix durent trente secondes, elle reste sous la seconde, et l'usager qui attend trente secondes n'apparaît nulle part.
- C'est pourquoi les tableaux de bord sérieux affichent une médiane, un 95e et un 99e centile, et presque jamais une moyenne seule.
- Un quantile calculé sur trop peu de requêtes est du bruit : sur une route appelée trois fois en cinq minutes, le 99e centile est la plus lente des trois, et une alerte posée dessus se déclenche au hasard.
- Le remède n'est pas statistique : une alerte de durée se pose sur une route à trafic réel, ou sur une fenêtre assez longue pour contenir assez de requêtes.

---

## Le format d'exposition, et qui tire quoi

L'application n'envoie pas ses métriques : Prometheus vient les chercher à intervalle régulier, sur une route conventionnellement nommée `/metrics`. Une application arrêtée ne produit rien, et la courbe s'arrête au lieu de tomber à zéro.

```text
# HELP http_requests_total Nombre de requetes HTTP servies.
# TYPE http_requests_total counter
http_requests_total{route="/salles",methode="GET",statut="200"} 412
http_requests_total{route="/reservations",methode="POST",statut="201"} 198
http_requests_total{route="/reservations/{id}",methode="DELETE",statut="200"} 34
```

- Le format est du texte, une ligne par échantillon, annoncé en `Content-Type: text/plain; version=0.0.4`, avec un en-tête `# HELP` pour la description et un `# TYPE` pour le type.
- Une même combinaison de nom et d'étiquettes ne s'écrit qu'une fois par réponse : deux lignes identiques rendent la collecte indéfinie.
- Le nom décrit ce qu'on mesure, avec son unité quand elle existe : `_seconds`, `_total`, `_bytes`. La valeur est un flottant seul, et une étiquette qui porte du texte libre n'est pas une mesure, c'est un journal déguisé.
- La route se déclare `include_in_schema=False` et rend `media_type="text/plain; version=0.0.4"`, sans bibliothèque : le format est du texte, deux fonctions suffisent.
- `/metrics` décrit la structure de l'API : routes, volumes, taux d'erreur. Exposée sur l'internet, elle rend public ce que personne n'a besoin de savoir : elle reste en réseau interne, ou derrière une authentification.

---

## Étiquettes et cardinalité

Une étiquette ne décore pas une métrique : elle la multiplie. Chaque valeur distincte crée une série séparée, avec son stockage, son index et son coût de calcul, et c'est la première cause de plateforme de métriques qui s'écroule.

- Le calcul de tête sur l'API : six routes, un statut par réponse, trois familles de statut réellement observables, soit dix-huit séries. L'identifiant de réservation, avec deux mille réservations dans l'année, en demande trente-six mille. Le chemin brut au lieu du gabarit, et le nombre cesse d'avoir une borne.

| Étiquette | Cardinalité | Verdict |
| --- | --- | --- |
| `route` en gabarit (`/reservations/{id}`) | six valeurs | admise |
| `methode` | trois valeurs | admise |
| `statut` | une dizaine de codes | admise |
| chemin brut de la requête | une valeur par ressource appelée | interdite |
| identifiant de réservation, de salle, d'usager | une valeur par objet | interdite |
| adresse client, adresse courriel | illimitée, et donnée personnelle | interdite |

- Le gabarit se construit à la déclaration de la route, pas en réécrivant l'URL après coup avec une expression régulière fragile.

---

## Ce qu'une étiquette a le droit de décrire

- Une valeur qui vient de l'usager n'entre jamais dans une étiquette, pour la raison de confidentialité du chapitre précédent, doublée d'une raison de volume.
- Une étiquette utile découpe une mesure en catégories sur lesquelles on agit : `route` dit quelle route ralentit, `statut` distingue une erreur de service d'un refus métier.
- Le nom de la machine n'a d'intérêt que le jour où deux instances se comportent différemment, ce qui est rare et se diagnostique aussi bien sans étiquette dédiée.
- Une étiquette qui porte du texte libre n'est pas une mesure, c'est un journal déguisé : dans le format d'exposition, la valeur est un flottant seul.
- La règle de travail tient en une phrase : une étiquette par question à laquelle on veut pouvoir répondre, aucune par information qu'on aimerait avoir sous la main.

---

## Ce que l'API exposerait

```python
REQUETES = "http_requests_total"               # compteur, {route, methode, statut}
DUREES = "http_request_duration_seconds"       # histogramme, {route}
EN_COURS = "http_requests_inprogress"          # jauge, {route}
RESERVATIONS_ACTIVES = "reservations_actives"  # jauge, sans etiquette
```

- `http_requests_total` porte le débit et le taux d'erreur, lus sur deux sélecteurs différents du même compteur.
- `http_request_duration_seconds` porte la durée par route et non par statut : une distribution coupée en dix-huit morceaux ne contient plus assez d'observations pour dire quoi que ce soit.
- `http_requests_inprogress` porte la saturation du service, celle qui manque au modèle RED.
- `reservations_actives` compte les réservations en cours à chaque collecte, sans étiquette : c'est le signal qui distingue une API vivante d'une API qui répond sans plus rien avoir à servir, cas réel après une migration ratée.
- Le point d'appel se pose dans le middleware qui mesure déjà la durée pour le journal, et le gabarit vient de `request.scope.get("route")` puis de son attribut `path`, jamais de `request.url.path`.
- Une requête sans route reconnue, un 404, retombe sur une étiquette fixe `sans-route` et non sur le chemin demandé, qui vient d'un inconnu : c'est cette ligne qui empêche la cardinalité d'exploser.

---

## Un message, un destinataire

- Une règle d'alerte sans destinataire n'existe pas : Prometheus évalue les règles et laisse les alertes en attente, c'est Alertmanager qui les groupe, les atténue et les envoie à un canal. Configurer le premier sans le second revient à écrire une lettre sans adresse.
- `group_by: [alertname]` rassemble les alertes qui partagent un nom, `group_wait: 30s` laisse trente secondes aux voisines pour arriver dans le même message, et `repeat_interval: 4h` décide de la relance tant que la condition tient.
- Sans relance, une alerte ignorée le premier jour reste ignorée le troisième ; et le destinataire est un canal d'équipe, jamais la boîte personnelle d'une personne absente.
- Le message se juge sur ce qu'il permet de faire sans réfléchir : ce qui est cassé et où, depuis quand, la première chose à vérifier, et le lien vers la procédure.
- La règle s'écrit avec une `expr` qui porte sur un symptôme, un `for: 10m` qui interdit de sonner sur une pointe, et des `annotations` qui contiennent de quoi agir, dont `resume`, `premiere_verification` et `procedure`.
- Un message qui annonce "durée élevée" sans nommer la route oblige la personne réveillée à commencer par une enquête.

---

## Les pièces entre la mesure et la personne

| Pièce | Rôle | Ce qu'elle n'est pas |
| --- | --- | --- |
| collecte | interroger `/metrics` à intervalle régulier et horodater les points | un agent qui comprend le métier |
| stockage | garder les séries dans une base de séries temporelles, avec une durée de rétention | une archive de conformité |
| affichage | dessiner des courbes et des tableaux sur ces séries | un outil de diagnostic |
| distribution des alertes | grouper, atténuer et envoyer les alertes vers un canal | un système de tickets |

- La rétention est le réglage qui compte le plus au début, parce que c'est lui qui décide du disque : une série relevée toutes les quinze secondes produit 5 760 points par jour, soit 172 800 sur un mois, peu pour une série et beaucoup pour trente mille. Un mois suffit à diagnostiquer ; l'historique de l'année relève d'un bilan et ne se garde pas dans la même base.

---

## Un tableau de bord qui tient en un écran

- Un tableau de bord se conçoit pour le moment où on le consulte : quelqu'un cherche à savoir si le service va bien, en moins de dix secondes. Cela impose une contrainte de forme, pas de goût.
- Quatre panneaux, une ligne : le débit par une somme de `rate()`, les erreurs par le rapport entre erreurs et total, la durée par trois quantiles, 50e, 95e et 99e, la saturation par la jauge des requêtes en cours.
- Un intervalle par défaut d'une heure, et les seuils tracés en pointillés sur la même courbe que la mesure : la comparaison se fait à l'œil, sans calcul.
- Une page qui demande de faire défiler pendant un incident n'est pas un tableau de bord, c'est un rapport.
- Le reste va ailleurs : courbes par route, histogrammes détaillés, usage des ressources sont des vues de diagnostic, ouvertes après qu'une alerte a désigné un coupable.
- Chaque pièce ajoute un service à exploiter, sauvegarder et surveiller, et ce que le chapitre n'installe pas suppose des objectifs de niveau de service écrits, une astreinte organisée, une politique de rétention et un disque dimensionné : une pile montée puis abandonnée n'apprend rien.

---

<!-- _class: exercise -->

## Exercice du chapitre 10

Énoncé et corrigé : [exercice 24](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/10-metriques-alerting.md#10-exercices).

- 24\. Une métrique, un seuil, un message : choisir les trois et justifier le destinataire.

---

## Le TP-03, en trois jalons

- Jalon 1, les contrôles locaux : typage des modules critiques, `pyproject.toml`, Ruff et ses exceptions, hooks installés, un commit par intention.
- Jalon 2, deux pipelines : intégration complétée, build et publication d'une image étiquetée, procédure de retour arrière écrite.
- Jalon 3, l'exploitation : journal structuré avec identifiant de corrélation, deux sondes, un `compose.yaml` à un service.
- Le troisième jalon ne se commence pas avant que le deuxième ne soit vert.
- Énoncé : [TP-03, industrialiser et préparer l'exploitation d'une API](https://github.com/DiginamicAcademy/cours-qualite-logicielle-cicd/blob/main/11-TP-03-industrialisation.md)

---

## Le point de départ du TP-03

- Le rendu est votre dépôt du TP précédent, mis à jour : même projet, même contrat, un dépôt qu'on peut exploiter.
- Deux tables et six routes. `salle` porte un `nom` de 1 à 60 caractères et une `capacite` de 1 à 500 ; `reservation` porte `salle_id`, `debut`, `fin`, `demandeur` et `effectif`, avec une fin strictement postérieure au début.
- Six routes : `GET /salles`, `POST /salles`, `POST /reservations`, `GET /salles/{salle_id}/reservations`, `GET /reservations/{reservation_id}`, `DELETE /reservations/{reservation_id}`.
- Les refus tiennent sous une enveloppe unique : 404 pour une ressource absente, 409 avec `salle_indisponible`, `capacite_depassee` ou `annulation_tardive`, 422 pour un corps mal formé décidé par le modèle d'entrée.
- Le jeu de données de travail porte deux salles, Atelier en 8 places et Amphithéâtre en 60, et trois réservations réparties sur les 11 et 12 janvier 2027.
- Il sert à produire les traces du jalon 3 : une requête acceptée, un refus métier, une lecture. Trois lignes de journal et deux états de sonde suffisent à prouver qu'un service est observable, et il faut des appels réels pour les obtenir.
- Ce qui manque au départ : un vérificateur et son périmètre, une configuration de style, et une suite qui ne tourne que sur votre poste.

---

## La chaîne de contrôle, et ce que chaque barrière laisse passer

| Barrière | Ce qu'elle arrête | Ce qu'elle laisse passer |
| --- | --- | --- |
| le crochet de commit | une ligne mal formée, un type faux, un import mal rangé, dans les fichiers du commit | ce qu'un collègue pousse sans l'avoir installé |
| le pipeline d'intégration | les mêmes défauts sur le dépôt entier, à chaque proposition | ce que la suite ne teste pas |
| le registre d'images | une livraison sans nom, une image qu'on ne saurait pas retrouver | la justesse de ce que l'image fait |
| la sonde | un processus mort, une base illisible | le métier : une sonde verte ne prouve pas qu'une réservation aboutit |
| le journal | l'incident qu'on ne saurait pas raconter | ce qui n'a pas été écrit |

- Aucune barrière ne remplace la suivante : un crochet ne voit que ce qu'un commit prépare, un pipeline voit le dépôt entier mais ignore l'état d'un service lancé, une sonde dit que le processus répond et jamais qu'une réservation se crée. C'est pourquoi le TP les empile au lieu d'en choisir une.
- Les deux premières sont l'intégration continue, la troisième relève de la livraison continue. Les deux dernières n'automatisent rien : elles rendent un service en marche lisible.

---

## Une image, pas un commit

- En exploitation, ce qui tourne est une image, pas un commit : c'est ce qui décide de la forme du livrable du jalon 2.
- Un `git revert` fabrique un commit qu'il faut reconstruire, tester, étiqueter, publier puis tirer : le retour arrière dure alors tout le temps du pipeline, au moment précisément où l'on n'a pas ce temps.
- L'image précédente existe déjà dans le registre et n'attend qu'un `pull` : c'est cette raison, et elle seule, qui impose de publier une image étiquetée.
- Un pipeline qui teste sans publier laisse le retour arrière sans moyen.
- Une étiquette ne se réécrit jamais : repousser une image sous une étiquette déjà publiée rend le retour arrière faux, puisqu'on croit revenir à une version connue et qu'on récupère autre chose. Une version corrigée prend une nouvelle étiquette, même pour une ligne.

---

## Le livrable, et comment il sera relu

- Trois commandes doivent fonctionner depuis la racine d'un clone neuf : `python -m app.db.init`, `uvicorn app.main:app` et `python -m pytest`.
- `preuves/journal.jsonl` porte les lignes réellement produites, recopiées telles quelles, une par ligne ; `preuves/sondes.txt` porte les deux réponses obtenues, avec le code de statut et le corps ; `preuves/retour-arriere.md` décrit les étapes dans l'ordre, la vérification faite sur le service et ce que le retour ne répare pas. Une preuve qu'on raconte ne prouve rien, une preuve qu'on recopie se vérifie.
- `NOTE-FIN-DE-MODULE.md` tient en une page et quatre paragraphes : ce que le dépôt fait maintenant, ce qui a été exécuté et ce qui ne l'a pas été avec la raison de chaque absence, l'étiquette de l'image livrée et celle vers laquelle on reviendrait, ce qu'on ferait ensuite. Le deuxième est celui qu'on lit en premier.
- Le tag `tp-03` se pose sur le dernier commit du jalon 3, et sur lui seul : un tag posé au milieu du jalon ferait repartir la suite d'un état qui n'a jamais tourné.
- La relecture porte sur ce qui est vérifiable avant ce qui est complet : un dépôt qui fait moins et le prouve vaut mieux qu'un dépôt qui annonce tout. Elle regarde les contrôles locaux, le crochet, l'historique, un run vert par lien, l'image publique, la procédure de retour, le journal recopié, les deux codes de sonde et l'honnêteté de la note.
- Aucun secret dans le dépôt, aucun dans l'historique : un `.env` versionné puis supprimé reste lisible au commit suivant, `.env.example` ne porte que des noms de variables, et `docker compose config` affiche les valeurs résolues, donc ne se colle pas dans un ticket.

---

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- Un défaut se reproduit, une préférence se tranche, une convention se cite.
- Les contrôles mécaniques tournent sans nous : au commit, puis sur un runner.
- Une image se construit en deux étages, s'étiquette, et se remplace sans reconstruire.
- Un service s'observe par son journal, ses sondes et trois axes de mesure.
- La suite du parcours : OWASP et la sécurité des applications et des API.
