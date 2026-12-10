[← Chapitre précédent](04-pre-commit.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-github-actions-cd.md)

# 05 - Premier pipeline GitHub Actions : intégration continue

## Objectifs

Le hook local a rendu les contrôles obligatoires sur le poste de celui qui l'a installé. Il ne dit rien des autres postes, et rien d'une proposition de modification avant sa fusion. Un fichier de workflow transporte ces mêmes contrôles sur une machine que personne ne configure à la main, et rend le verdict lisible par tous.

À l'issue de ce chapitre, vous serez capable de :

- décrire les événements, les jobs, les étapes et le runner d'un workflow, et ce que chacun délimite ;
- compléter le workflow de tests par le lint et la vérification des types, sans réinstaller les dépendances une troisième fois ;
- publier un rapport en artefact et le relire après coup ;
- distinguer un secret d'une variable, et reconnaître le cas où un secret ressort malgré le masquage ;
- lire un run, c'est-à-dire une exécution, en nommant la famille d'échec avant de lire le message ;
- dire ce qui doit faire échouer un pipeline et ce qui doit seulement avertir.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Anatomie d'un workflow](#05-i-anatomie-dun-workflow)
- [II. Les déclencheurs qu'on utilise vraiment](#05-ii-les-déclencheurs-quon-utilise-vraiment)
- [III. Le workflow existant, lu puis complété](#05-iii-le-workflow-existant-lu-puis-complété)
- [IV. Secrets, variables et contexte](#05-iv-secrets-variables-et-contexte)
- [V. Un run qui dure, un run qui parle](#05-v-un-run-qui-dure-un-run-qui-parle)
- [VI. Lire un échec](#05-vi-lire-un-échec)
- [Exercices](#05-exercices)

<a id="05-i-anatomie-dun-workflow"></a>

## I. Anatomie d'un workflow

Un workflow n'est pas un script rangé dans un coin du dépôt : c'est un objet que GitHub lit, ordonne, exécute et journalise. Chaque mot du fichier délimite une portée, et une panne se cherche d'abord dans la portée où elle est née.

![La chaîne de contrôle d'un changement, du poste de travail au runner, avec les vérifications de chaque étape et celles que le hook local ne fait pas](assets/chaine-controle.svg)

### A. Emplacement, nom, déclencheur

GitHub ne lit que le dossier `.github/workflows/` à la racine du dépôt, et seulement les fichiers `.yml` ou `.yaml` qu'il contient. Un fichier posé ailleurs n'est jamais lu, sans erreur ni avertissement : il n'apparaît pas dans la liste des exécutions, et rien ne le signale.

Trois clés suffisent à rendre un fichier exécutable. `name` donne le nom affiché du workflow ; sans elle, GitHub affiche le chemin du fichier. `on` liste les événements qui le déclenchent, et c'est la clé qui décide de tout le reste. `jobs` contient le travail.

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

Les versions d'actions citées dans ce chapitre ont été relevées le 10 décembre 2026 sur les dépôts officiels : `actions/checkout` en 7.0.1, `actions/setup-python` en 7.1.0, `actions/upload-artifact` en 7.0.2. Le fichier n'écrit pourtant que l'étiquette majeure, `@v7`.

> ℹ️ Une étiquette majeure n'est pas une version figée. `@v7` suit la branche majeure 7 et reçoit ses correctifs sans que le fichier change, ce qui est le comportement voulu pour une action d'infrastructure. Un condensat de commit, écrit à la place de l'étiquette, fige davantage, au prix d'une ligne que personne ne relit.

### B. Jobs, étapes, runner

Quatre mots décrivent l'exécution, et les confondre coûte une heure de recherche à chaque panne.

| Mot | Ce qu'il délimite | Ce qui est partagé |
| --- | --- | --- |
| workflow | un fichier, un ensemble de jobs | rien entre deux workflows |
| job | une machine et un statut | ce job seulement |
| étape | une commande ou une action | le disque du job, d'une étape à la suivante |
| runner | la machine virtuelle, neuve à chaque exécution | rien d'une exécution à l'autre |

Deux jobs sans `needs` partent en parallèle, chacun sur sa machine. Un fichier écrit par le premier n'existe pas chez le second : c'est la raison d'être des artefacts, traités en section III. À l'intérieur d'un job, les étapes s'exécutent dans l'ordre, et la première qui rend un code de sortie non nul arrête le job.

Le disque se partage d'une étape à la suivante, l'environnement non. Une variable exportée dans une étape n'existe plus dans la suivante ; pour la transmettre, il faut l'écrire dans le fichier d'environnement que le runner relit à chaque étape.

<a id="05-ii-les-déclencheurs-quon-utilise-vraiment"></a>

## II. Les déclencheurs qu'on utilise vraiment

Un pipeline qui tourne trop ne coûte pas seulement des minutes : il produit des exécutions qu'on ne lit plus, et une exécution qu'on ne lit plus ne protège rien. Le choix des événements est donc un choix de confiance dans le résultat.

### A. Trois déclencheurs : push, pull_request et workflow_dispatch

`push` exécute le workflow à chaque envoi sur les branches listées ; sans liste, sur toutes. `pull_request` l'exécute à l'ouverture d'une proposition de modification, à chaque nouvel envoi dessus, et à sa réouverture.

Les deux ne mesurent pas la même chose. Une exécution `pull_request` porte sur le résultat de la fusion de la branche avec celle qu'elle vise, pas sur la branche seule : une proposition verte dit que la fusion est verte, et une branche peut être verte sans que sa fusion le soit.

`workflow_dispatch` ajoute un bouton dans l'interface. Il n'apparaît que si la clé est déclarée, et seulement depuis la version du fichier présente sur la branche principale : un bouton ajouté dans une proposition de modification n'existe pas tant que la proposition n'est pas fusionnée.

### B. Ce qui ne doit pas déclencher le pipeline

Un dépôt mêle du code et de la documentation. Faire tourner la suite sur une correction de faute de frappe use des minutes et brouille l'historique. Deux filtres répondent à cela : `paths-ignore` écarte des chemins, `paths` restreint à ceux qui comptent.

Le filtre a un piège qui coûte une demi-journée la première fois. Une vérification déclarée obligatoire sur une branche protégée doit rendre un statut pour que la fusion soit autorisée. Si le workflow qui la porte est filtré par `paths`, une modification qui ne touche aucun des chemins listés n'exécute rien, aucun statut n'arrive, et la fusion attend indéfiniment une vérification qui ne viendra jamais.

> ⚠️ Un filtre sur un contrôle obligatoire bloque les fusions. Si le statut du workflow conditionne la fusion, ne filtrez pas ses chemins : laissez-le tourner et rendre vert en quelques secondes.

Une mention `[skip ci]` dans le message de commit écarte aussi l'exécution. Elle est utile pour un commit de documentation, et dangereuse dès qu'elle sert à faire passer une modification de code.

<a id="05-iii-le-workflow-existant-lu-puis-complété"></a>

## III. Le workflow existant, lu puis complété

La suite de tests dispose déjà d'un workflow minimal : il installe les dépendances et lance pytest. Le compléter demande de le lire d'abord, puis de décider où poser les contrôles qui manquent.

### A. Ce que fait le workflow existant

Le fichier tient en trois blocs : le nom, le déclencheur, et un job nommé `tests` qui porte quatre étapes. `actions/checkout@v7` copie le dépôt dans le répertoire de travail du runner. `actions/setup-python@v7` installe la version demandée, 3.12, et la place en tête du chemin. L'installation nomme les deux fichiers de dépendances, `requirements.txt` et `requirements-dev.txt`. La dernière étape lance `python -m pytest`.

Deux détails de ce fichier méritent d'être lus plutôt que survolés. L'installation passe par `python -m pip`, et non par `pip` seul : la forme avec `-m` désigne le pip de l'interpréteur qui vient d'être installé, quand la forme courte dépend de l'ordre du `PATH` sur la machine. Et la suite est lancée par `python -m pytest`, ce qui ajoute la racine du dépôt au chemin d'import : `from app.main import app` fonctionne sans installer le projet comme paquet.

### B. Ajouter le typage et le lint

Les deux contrôles s'ajoutent en deux étapes, entre l'installation et la suite de tests. Aucune étape d'installation ne s'ajoute : les deux outils sont des modules Python, appelés par `python -m` dans l'environnement du job.

```yaml
      - name: Vérifier le style
        run: |
          python -m ruff check .
          python -m ruff format --check .
      - name: Vérifier les types
        run: python -m mypy app
```

L'ordre n'est pas neutre. Une étape qui échoue arrête le job, donc l'ordre décide de ce qu'on voit en premier. `ruff check` rend son verdict en moins d'une seconde sur un dépôt de cette taille, la vérification des types en quelques secondes, la suite en dizaines de secondes : placer les deux contrôles rapides en tête fait tomber une exécution fautive avant qu'elle ait payé l'installation des dépendances de test et le lancement complet de la suite. Le prix est qu'une faute de style masque une régression de test, ce qui reste acceptable quand la faute se corrige en une minute.

Ces trois commandes pourraient tenir dans une seule étape, et c'est un choix à assumer. Une étape par outil donne un statut par outil dans l'interface ; une étape unique donne un seul statut et oblige à lire le journal pour savoir lequel a parlé. Le regroupement retenu suit la même règle : le linter et le formateur répondent à la même question et partagent une étape, la vérification des types en occupe une autre.

Il reste un point qui ne se voit pas dans le fichier de workflow. Les hooks locaux installent chaque outil dans un environnement isolé, propre à pre-commit : `ruff` et `mypy` peuvent parfaitement fonctionner au commit et manquer au job, parce que le job ne connaît que `requirements-dev.txt`. Les deux outils doivent donc y figurer, à côté de pytest, sous peine d'un premier run qui s'arrête sur un module introuvable, sur une machine où tout marchait la veille.

### C. Publier un rapport et le relire

Le rapport de couverture est la seule trace chiffrée que l'exécution laisse. Il se produit dans l'étape de test et sort du run en artefact.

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

`if: always()` fait publier le rapport même quand la suite échoue : c'est précisément l'exécution dont on veut lire la couverture, puisque c'est celle qui a trouvé quelque chose.

Quatre paramètres méritent une phrase. `name` est le nom sous lequel l'artefact se télécharge. `path` désigne un fichier, un dossier ou un motif. `retention-days` fixe la durée de conservation, sept jours ici : un rapport de couverture plus vieux n'arbitre plus rien, et la valeur par défaut du dépôt est plus longue. `if-no-files-found` vaut `warn` par défaut, ce qui laisse une exécution verte publier un artefact absent ; `error` transforme l'oubli en échec, et c'est ce qu'on veut d'un fichier dont l'existence est le seul intérêt de l'étape.

> 💡 Le rapport n'est pas un verdict. Une exécution verte peut afficher 41 pour cent de couverture sans que rien ne cloche, et c'est voulu : le rapport informe la lecture, il ne décide pas de la fusion.

Aucun seuil bloquant n'est posé ici. Un `--cov-fail-under` réglé sur un dépôt en cours d'écriture fait échouer le pipeline sur du code qui n'existe pas encore, et pousse à écrire des tests qui traversent des lignes sans rien vérifier. La couverture est publiée et comparée d'une exécution à l'autre ; le jour où un seuil devient utile, il se pose sur un périmètre stable, pas sur l'ensemble d'un dépôt qui bouge.

<a id="05-iv-secrets-variables-et-contexte"></a>

## IV. Secrets, variables et contexte

Un pipeline reçoit trois sortes de valeurs : celles qu'on écrit dans le fichier, celles qu'on range dans les réglages du dépôt en clair, et celles qu'on y range chiffrées. Une seule des trois est masquée dans les journaux, et le masquage n'est pas une garantie.

### A. Un secret, une variable, un contexte

| Ce que c'est | Où on l'écrit | Comment on la lit | Masquée dans les journaux |
| --- | --- | --- | --- |
| un secret | réglages du dépôt, de l'organisation ou d'un environnement | `${{ secrets.NOM }}` | oui |
| une variable | réglages du dépôt | `${{ vars.NOM }}` | non |
| une variable d'environnement | dans le fichier de workflow, ou dans un fichier du dépôt | `${{ env.NOM }}`, ou la clé `env` | non |

Un secret n'est disponible que si le workflow le nomme : GitHub ne l'injecte pas dans l'environnement du job de sa propre initiative, et un outil qui lit les variables d'environnement ne trouve rien tant qu'aucune étape ne l'a exporté.

`GITHUB_TOKEN` fait exception. Il est créé à chaque exécution, il expire avec elle, et il est joignable par `${{ secrets.GITHUB_TOKEN }}` comme par le contexte `github.token`. Une action peut donc l'atteindre même quand le workflow ne le lui passe pas, ce qui impose de déclarer ce qu'elle a le droit d'en faire :

```yaml
permissions:
  contents: read
```

Déclaré au niveau du workflow, ce bloc vaut pour tous ses jobs et se resserre encore job par job. C'est la seule façon de garantir qu'une étape ne dispose pas d'un droit d'écriture dont elle n'a pas besoin, puisque sans déclaration le jeton prend les droits par défaut du dépôt, plus larges.

GitLab CI (intégration continue) range la même idée autrement : une variable y porte une case de masquage, et cette case s'applique à une variable ordinaire. GitHub n'a pas d'équivalent, parce que le masquage est attaché à un secret et non à une valeur. Une valeur en clair rangée dans `vars` reste lisible par quiconque ouvre le dépôt.

### B. Un secret qui fuit dans un log

GitHub masque automatiquement la valeur des secrets écrits dans les journaux d'exécution. La documentation officielle ajoute la phrase qui compte : ce masquage n'est pas garanti, et le runner ne peut masquer que les secrets employés dans le job courant.

Trois transformations suffisent à le contourner. Une valeur encodée, coupée en deux morceaux ou recomposée caractère par caractère n'est plus reconnue comme le secret d'origine. Un secret lu par un job et réécrit par un autre n'est pas masqué chez le second. Et une valeur écrite dans un fichier puis publiée en artefact ne traverse aucun journal : le masquage ne s'y applique pas du tout.

> ⚠️ Un secret transformé n'est plus masqué. Écrire une valeur encodée, découpée ou recomposée revient à la publier, puisque le masquage cherche la chaîne exacte.

La règle pratique tient en quatre lignes. Aucune étape n'affiche un secret, ni par une commande d'affichage, ni par une liste d'environnement, ni par un message d'erreur qui recopie la configuration. Aucun secret ne passe par une ligne de commande, où il apparaît dans la liste des processus et dans le message d'erreur qui suit. Un artefact ne contient jamais un fichier d'environnement. Et un jeton personnel ne remplace pas `GITHUB_TOKEN` : le premier survit à l'exécution, le second non.

<a id="05-v-un-run-qui-dure-un-run-qui-parle"></a>

## V. Un run qui dure, un run qui parle

Un pipeline de dix minutes qu'on consulte se lit ; un pipeline de quarante minutes qu'on contourne ne protège plus rien. La durée s'obtient en cachant ce qui se répète, et la lisibilité en nommant ce qui échoue.

### A. Mettre les dépendances en cache

Le téléchargement des dépendances domine une exécution à froid. `actions/setup-python` sait le mettre en cache pour pip, à condition de lui dire sur quels fichiers la clé se calcule.

```yaml
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: |
            requirements.txt
            requirements-dev.txt
```

La clé du cache se dérive du contenu des fichiers nommés. N'en nommer qu'un fait restaurer un environnement périmé dès que l'autre change : les dépendances de test évoluent, la clé ne bouge pas, et le job réutilise une version qui ne correspond plus aux fichiers. Nommer les deux est donc le minimum, et l'oubli se manifeste par un échec difficile à relier à sa cause sur une dépendance pourtant déclarée.

La sortie `cache-hit` de l'action dit si un cache a été restauré ou non : c'est ce qu'on lit pour savoir si une exécution lente l'est à cause du cache ou d'autre chose.

Un cache est propre à une branche. Celui de la branche principale sert aux propositions de modification qui la visent, ce qui rend leur premier envoi rapide ; celui d'une proposition ne remonte pas vers la branche principale.

### B. Ce qui rallonge un run sans qu'on le voie

Quatre postes expliquent presque toutes les durées, et aucun ne se devine.

L'installation vient en tête tant que le cache est froid : c'est elle qu'on mesure d'abord. Vient ensuite la suite de tests, dont la durée dépend surtout des tests qui ouvrent une base ou appellent une route, plus que du nombre total de tests. Restent deux postes qu'on oublie parce qu'ils ne sont pas dans une étape : le temps d'attente avant qu'un runner se libère, visible sur la liste des exécutions et non dans leur détail, et le coût d'une étape d'entretien comme la mise à jour de pip, qui ajoute un aller-retour réseau à chaque exécution pour une version que personne ne relit.

Une matrice de versions multiplie tout ce qui précède par son nombre de lignes. Sur un socle qui ne vise qu'une version de Python, elle double la durée pour un gain nul ; elle devient utile le jour où le projet annonce deux versions minimales, et pas avant.

Le nombre de jobs compte autant. Trois jobs, c'est trois installations des mêmes dépendances : séparer un job n'a de sens que si les contrôles demandent des machines ou des droits différents. Tant que ce n'est pas le cas, un seul job complet coûte moins cher et donne un statut unique.

<a id="05-vi-lire-un-échec"></a>

## VI. Lire un échec

Un run rouge n'est pas un message d'erreur, c'est un état. Le nommer par sa famille avant d'ouvrir le journal évite de chercher un défaut de code là où le fichier n'a même pas été lu.

### A. La famille d'échec avant le message

Cinq familles couvrent presque tous les cas, et deux d'entre elles ne dépendent pas du code du tout.

| Famille | Ce qu'on voit | Premier réflexe |
| --- | --- | --- |
| chemin | une étape ne trouve pas un fichier qui existe dans le dépôt | comparer le répertoire de travail du job à l'arborescence réelle, et la casse des noms |
| syntaxe | le workflow n'a jamais démarré, GitHub signale une erreur sur le fichier | relire l'indentation et les guillemets avant tout le reste |
| permission | l'étape tourne, puis un appel est refusé | relire le bloc `permissions` du job et la portée du jeton |
| secret | une valeur arrive vide, et l'échec survient loin de sa cause | vérifier que le secret est nommé dans le workflow et qu'il existe à cet endroit |
| cache | l'étape passe, mais plus lentement, ou restaure un environnement périmé | regarder la sortie `cache-hit` et les fichiers qui composent la clé |

La famille de la syntaxe se reconnaît à un signe qui ne trompe pas : l'exécution n'a aucune étape rouge, parce qu'aucune étape n'a commencé. Une indentation décalée d'une espace dans un fichier YAML (YAML Ain't Markup Language) suffit à cela, et le message rendu désigne une ligne voisine de la faute plutôt que la faute elle-même.

La famille de la permission se reconnaît à un appel qui échoue alors que tout le reste passe : le jeton existe, mais le droit manque. Sur une proposition de modification, commenter ou publier demande un droit que `contents: read` n'accorde pas.

### B. Faire échouer tôt et clairement

Trois détails décident de la vitesse à laquelle un échec se comprend.

Le premier est l'ordre des étapes, réglé en section III : le contrôle le plus rapide d'abord, pour que l'exécution tombe sans avoir payé les suivants.

Le second est le nom des étapes. Une étape sans `name` apparaît sous sa ligne de commande brute, tronquée dans l'interface ; une étape nommée apparaît sous une phrase, et c'est cette phrase qu'on lit dans la liste des exécutions comme dans une revue.

> 💡 Le nom de l'étape est ce qu'on lit en premier sur un run rouge. Une étape nommée "Vérifier les types" économise la lecture du journal ; une étape nommée "Run" l'impose.

Le troisième est le silence des tubes et des tolérances. Une commande qui termine par un tube rend le code de sortie de la dernière commande du tube, donc faire suivre la suite d'un `tee` vers un fichier rend zéro même quand les tests échouent ; déclarer `shell: bash` ajoute `-eo pipefail` et rend le premier échec du tube visible. De même, un `|| true` en fin de ligne neutralise le contrôle qu'on vient d'écrire, et une étape qui ne peut pas échouer est une étape qui ne vérifie rien.

### C. Avertir n'est pas échouer

Un contrôle dont le résultat dépend du jour ne doit pas décider de la fusion. L'audit des dépendances en est le cas d'école : il interroge une base de vulnérabilités qui change sans qu'aucune ligne du dépôt ne bouge, et le rendre bloquant suffit à transformer une matinée ordinaire en pipeline rouge que personne n'a causé.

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

`continue-on-error: true` laisse le job rouge sans que l'exécution le soit : le résultat reste visible, la fusion n'est pas bloquée. Le pendant de cette tolérance est une obligation de lecture, et c'est là que le mécanisme se retourne. Un job toléré qu'on ne consulte jamais est un décor, et mieux vaut le supprimer que de l'afficher. La règle tenable est de nommer qui le lit, et à quelle fréquence.

Deux contrôles ne se tolèrent jamais : la suite de tests et la vérification des types sur le code neuf. Ce sont eux qui portent la promesse de la suite de tests, et un pipeline qui les laisse passer en avertissement ne prouve plus rien. Le seuil de couverture relève de la même logique que l'audit : il s'affiche et ne décide pas.

<a id="05-exercices"></a>

## Exercices

### Exercice 11 - Lire un pipeline GitLab

Ce fichier outille un dépôt en GitLab CI. Il n'est pas à traduire mot pour mot.

```yaml
stages:
  - test
  - audit

test:
  stage: test
  image: python:3.13-slim
  variables:
    APP_VERSION: "0.0.0"
    LOG_LEVEL: "WARNING"
  before_script:
    - pip install -e ".[dev]" -q
  script:
    - pytest tests/ -v

audit-deps:
  stage: audit
  image: python:3.13-slim
  before_script:
    - pip install pip-audit -q
  script:
    - pip-audit --skip-editable
  allow_failure: false
```

1. pour chacune des clés `stages`, `stage`, `image`, `variables`, `before_script`, `script` et `allow_failure`, nommez l'équivalent GitHub Actions, ou dites qu'il n'y en a pas ;
2. `runs-on` n'apparaît nulle part dans ce fichier, et le fichier est valide chez GitLab ; dites pourquoi, et ce que GitHub demande à la place ;
3. citez deux choses que ce fichier ne fait pas et qui manquent pour en faire un pipeline de livraison.

<details>
<summary>Corrigé - Exercice 11</summary>

**1. Les clés, une par une.**

| Clé GitLab | Équivalent GitHub Actions | Ce qui change |
| --- | --- | --- |
| `stages` | `needs`, déclaré dans un job | pas d'étages nommés : l'ordre naît des dépendances, et un job sans `needs` part en parallèle |
| `stage: test` | rien | un job sans `needs` est un point de départ |
| `image: python:3.13-slim` | `runs-on: ubuntu-latest` puis `actions/setup-python` | le runner est une machine, donc Python s'installe dans une étape ; la clé `container` permet aussi d'exécuter le job dans une image |
| `variables:` | `env:`, au workflow, au job ou à l'étape | portées plus fines, héritage différent |
| `before_script:` | des étapes `run:` en tête de job | pas de bloc global : la répétition se règle par un script versionné |
| `script:` | `run:` | transposition littérale, même shell, mêmes commandes |
| `allow_failure: false` | rien, c'est le comportement par défaut | l'intention inverse s'écrit `continue-on-error: true` |

**2. L'absence de `runs-on`.** Chez GitLab, chaque job s'exécute dans un conteneur, et la clé `image` fournit l'environnement : il n'y a pas de machine à désigner. Chez GitHub, un job tourne sur une machine virtuelle, et `runs-on` est obligatoire ; sans cette clé le fichier est invalide et rien ne démarre. La clé `container` reproduit le modèle GitLab, au prix d'une image à entretenir ; `runs-on` avec `actions/setup-python` est plus simple et suffit ici, où la version se fixe par `python-version` et vaut 3.12 pour ce socle, quand le fichier GitLab annonce une image 3.13.

**3. Ce qui manque pour livrer.** Le fichier ne construit ni ne publie d'image, et ne prépare aucun déploiement : il ne peut donc pas servir de modèle pour la livraison, seulement pour les contrôles. Il ne déclare pas non plus ce qui le déclenche ni sur quelles branches, ce qui revient à exécuter les deux jobs à chaque envoi. Un troisième point mérite d'être dit : `allow_failure: false` sur l'audit rend le pipeline dépendant d'une base de vulnérabilités qui change sans le dépôt, ce qui est un choix à discuter plutôt qu'à recopier.

</details>

### Exercice 12 - Trois runs rouges, trois familles

Trois workflows différents échouent. Pour chacun, nommez la famille d'échec, la cause et la correction, sans lire de journal.

Extrait A :

```yaml
steps:
  - uses: actions/checkout@v7
  - uses: actions/setup-python@v7
    with:
      python-version: "3.12"
     cache: pip
```

Extrait B. Le dépôt place `app/`, `tests/`, `requirements.txt` et `requirements-dev.txt` à sa racine. L'étape d'installation est rouge, et son journal dit qu'il ne trouve pas `requirements-dev.txt`.

```yaml
    defaults:
      run:
        working-directory: api
    steps:
      - uses: actions/checkout@v7
      - name: Installer les dépendances
        run: python -m pip install -r requirements.txt -r requirements-dev.txt
```

Extrait C :

```yaml
on:
  pull_request:

permissions:
  contents: read

jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - name: Commenter la proposition
        run: gh pr comment ${{ github.event.number }} --body "Contrôles terminés"
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

<details>
<summary>Corrigé - Exercice 12</summary>

**A. Famille syntaxe.** `cache` est décalée d'une espace de trop : elle n'est plus au niveau de `python-version`, et le fichier n'est plus du YAML valide. Aucune étape ne démarre, l'erreur est signalée sur le fichier et la ligne indiquée est voisine de la faute. La correction aligne `cache` sous `python-version` :

```yaml
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip
```

**B. Famille chemin.** `working-directory: api` place toutes les étapes du job dans un dossier `api` qui n'existe pas dans le dépôt. `actions/checkout` copie bien le dépôt, mais les commandes suivantes le cherchent un niveau plus bas ; le fichier de dépendances est donc introuvable alors qu'il est présent. La correction supprime la clé, ou la règle sur `.` :

```yaml
    defaults:
      run:
        working-directory: .
    steps:
      - uses: actions/checkout@v7
```

**C. Famille permission.** `contents: read` suffit à lire le dépôt et à cloner, pas à écrire un commentaire sur une proposition de modification. Le jeton existe, l'appel est refusé. La correction accorde le droit au seul job qui en a besoin :

```yaml
jobs:
  tests:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write
```

</details>

### Exercice 13 - Typage et lint en CI

Voici le workflow de tests tel qu'il est à l'issue de la section V, avant l'ajout des
contrôles :

```yaml
jobs:
  tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-python@v7
        with:
          python-version: "3.12"
          cache: pip
          cache-dependency-path: |
            requirements.txt
            requirements-dev.txt
      - name: Installer les dépendances
        run: python -m pip install -r requirements.txt -r requirements-dev.txt
      - name: Lancer la suite
        run: python -m pytest --cov=app --cov-report=term-missing
```

`requirements-dev.txt` contient aujourd'hui `pytest`, `pytest-cov` et `pre-commit`.

1. ajoutez les deux étapes de contrôle, avec leur nom et leur position, sans ajouter d'installation ;
2. dites ce qu'il faut ajouter à `requirements-dev.txt`, et pourquoi un hook local qui fonctionne ne garantit pas que le job trouvera l'outil ;
3. dites ce qui se passe si les deux étapes sont placées après la suite de tests, puis pourquoi ce choix reste défendable.

<details>
<summary>Corrigé - Exercice 13</summary>

**1. Les deux étapes, entre l'installation et la suite.**

```yaml
      - name: Installer les dépendances
        run: python -m pip install -r requirements.txt -r requirements-dev.txt
      - name: Vérifier le style
        run: |
          python -m ruff check .
          python -m ruff format --check .
      - name: Vérifier les types
        run: python -m mypy app
      - name: Lancer la suite
        run: python -m pytest --cov=app --cov-report=term-missing
```

Aucune étape d'installation n'est ajoutée : les deux outils s'installent avec les dépendances dès qu'ils figurent au fichier lu par l'étape d'installation (question 2), et s'appellent ensuite par `python -m` dans l'environnement du job. Deux commandes de style dans une seule étape, parce que le formateur et le linter répondent à la même question et que leur séparation multiplierait les étapes sans rien apprendre.

**2. Ce que le fichier de dépendances doit porter.** Il manque `ruff` et `mypy` :

```text
pytest
pytest-cov
pre-commit
ruff
mypy
```

Un hook local ne les y met pas, parce que pre-commit construit un environnement isolé par dépôt de hooks : l'outil y est installé pour le hook, pas pour le job. Le commit passe, la vérification des types passe, et le premier run s'arrête sur un module que l'environnement du job ne contient pas.

**3. L'ordre inverse.** Placées après la suite, les deux étapes ne s'exécutent que si les tests passent : une faute de style n'apparaît qu'au bout de dizaines de secondes, et une exécution rouge sur les tests ne dit rien du style. Ce choix se défend quand le lint arrive sur un dépôt existant et que la priorité est de voir les tests d'abord, ou quand une étape de style très lente risquerait de masquer une régression. Il se paie en durée d'attente à chaque faute de forme, ce qui est le cas le plus fréquent sur un dépôt neuf.

</details>

---

[← Chapitre précédent](04-pre-commit.md) · [Sommaire](Readme.md) · [Chapitre suivant →](06-github-actions-cd.md)
