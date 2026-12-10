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

![h:230](assets/chaine-controle.svg)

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

![h:230](assets/sondes-liveness-readiness.svg)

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

<!-- _class: lead -->
<!-- _header: "" -->

# Ce qu'on emporte

- Un défaut se reproduit, une préférence se tranche, une convention se cite.
- Les contrôles mécaniques tournent sans nous : au commit, puis sur un runner.
- Une image se construit en deux étages, s'étiquette, et se remplace sans reconstruire.
- Un service s'observe par son journal, ses sondes et trois axes de mesure.
- La suite du parcours : OWASP et la sécurité des applications et des API.
