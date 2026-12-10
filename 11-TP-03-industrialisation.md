[← Chapitre précédent](10-metriques-alerting.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)

# 11 - TP-03, industrialiser et préparer l'exploitation d'une API

> **Nature :** travail pratique de fin de module · **Notation :** aucune note attribuée · **Chaînage :** départ sur le tag `tp-02`, arrivée sur le tag `tp-03`

## Objectifs

Votre service de réservation répond, et une suite de tests le prouve. Rien de ce que vous avez écrit ne survit pourtant au départ de votre poste : les contrôles ne tournent que sur votre machine, aucun serveur ne les rejoue, aucune image ne porte ce que vous avez livré, et une fois le service démarré personne ne peut dire ce qu'il a fait de la requête qui vient d'échouer. Ce TP, travail pratique de fin de module, ne vous demande pas une route de plus : il vous demande de rendre ce dépôt exploitable par quelqu'un d'autre que vous.

À l'issue de ce TP, vous serez capable de :

- poser un contrôle de style et un contrôle de types qui échouent au bon endroit, et les brancher sur le geste de commit ;
- écrire deux pipelines, l'un qui rejoue ces contrôles et publie un rapport, l'autre qui construit et publie une image étiquetée ;
- revenir à une version livrée sans reconstruire quoi que ce soit, et dire ce que ce retour ne répare pas ;
- écrire un journal structuré qui relie entre elles les lignes d'une même requête ;
- distinguer un service vivant d'un service prêt à recevoir du trafic, et le prouver par deux routes ;
- décrire un service qui se lance d'une commande, puis laisser une note qui dit ce qui n'a pas pu être vérifié.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

## Sommaire

- [I. Le point de départ](#11-i-le-point-de-depart)
- [II. La chaîne de contrôle, du poste au registre](#11-ii-la-chaine-de-controle)
- [III. Les trois jalons](#11-iii-les-trois-jalons)
- [IV. Le livrable](#11-iv-le-livrable)
- [V. Auto-évaluation](#11-v-auto-évaluation)

<a id="11-i-le-point-de-depart"></a>

## I. Le point de départ

Un centre de formation loue ses salles à des groupes extérieurs. Le planning vit dans un tableur partagé : deux personnes y posent la même salle sur la même plage horaire sans le voir, et personne ne sait quelle version fait foi. L'application de réservation reprend ce planning, et c'est elle que ce TP industrialise. Elle existe déjà, elle fonctionne, et vous partez de votre propre dépôt à l'issue du TP précédent, ou du tag `tp-02` fourni.

### A. Le socle, en deux tables et six routes

L'API (interface de programmation applicative) de réservation expose deux ressources sous forme de routes HTTP (HyperText Transfer Protocol) qui échangent du JSON (JavaScript Object Notation).

Table `salle` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `nom` | texte | obligatoire, de 1 à 60 caractères |
| `capacite` | entier | obligatoire, de 1 à 500 |

Table `reservation` :

| Colonne | Type | Contrainte |
| --- | --- | --- |
| `id` | entier | clé primaire, attribuée par la base |
| `salle_id` | entier | clé étrangère vers `salle.id`, obligatoire |
| `debut` | horodatage | obligatoire, avec son décalage horaire |
| `fin` | horodatage | obligatoire, strictement postérieure à `debut` |
| `demandeur` | texte | obligatoire, de 1 à 80 caractères |
| `effectif` | entier | obligatoire, supérieur ou égal à 1 |

Une salle porte plusieurs réservations, une réservation appartient à une seule salle. Une réservation porte elle-même ses bornes, un début et une fin : deux réservations de la même salle ne se chevauchent pas.

| Méthode | Route | Ce qu'elle fait | Succès | Refus |
| --- | --- | --- | --- | --- |
| `GET` | `/salles` | liste les salles | 200 | - |
| `POST` | `/salles` | crée une salle | 201 | 422 |
| `POST` | `/reservations` | réserve une plage dans une salle | 201 | 404, 409, 422 |
| `GET` | `/salles/{salle_id}/reservations` | liste les réservations d'une salle | 200 | 404 |
| `GET` | `/reservations/{reservation_id}` | lit une réservation | 200 | 404 |
| `DELETE` | `/reservations/{reservation_id}` | annule une réservation | 204 | 404, 409 |

Les six routes n'ont aucun préfixe, et ce détail compte : les pipelines et les sondes de ce TP appellent ces chemins tels quels.

### B. Les refus, sous une seule enveloppe

| Situation | Code de statut | Corps | Qui le décide |
| --- | --- | --- | --- |
| La salle ou la réservation désignée n'existe pas | 404 | `detail` | votre code |
| La plage chevauche une réservation de la même salle | 409 | `salle_indisponible` | votre code |
| L'effectif dépasse la capacité de la salle | 409 | `capacite_depassee` | votre code |
| L'annulation vise une réservation dont le début est passé | 409 | `annulation_tardive` | votre code |
| Le corps de la requête est mal formé | 422 | `validation` | le modèle d'entrée |

Les refus métier partagent une enveloppe, deux clés `code` et `message`, plus `details` pour la validation. Le code fait partie du contrat, le message est libre. L'absence fait exception et garde la clé `detail` seule.

### C. L'état du dépôt, et ce qu'il ne fait pas encore

Le dépôt de départ est propre, court et lisible. Ce qu'il ne fait pas, c'est tenir tout seul : chaque contrôle qu'il faudrait vit dans la mémoire de celui qui l'a lancé, et rien ne le rejoue. Ce TP ne le réécrit pas, il dépose des contrôles autour de lui.

| Élément | Ce que le dépôt porte | Ce qui lui manque |
| --- | --- | --- |
| Les tests | une suite rangée, lancée par une commande unique | rien, sinon qu'elle ne tourne que sur votre poste |
| Le typage | des annotations dans les modèles d'échange | un vérificateur, un périmètre, des exceptions écrites |
| Le style | aucune configuration | un linter, un formateur, et la raison de chaque règle écartée |
| Le commit | des messages libres | un crochet local et une convention |
| La livraison | rien | deux pipelines, une image, une étiquette qui ne bouge plus |
| L'exploitation | rien | un journal, deux sondes, un fichier de composition |

Deux tests de fumée accompagnent le socle : l'un liste les réservations, l'autre en crée une. Ils prouvent que l'application s'assemble et que la base accepte une écriture. Aucun des deux n'exerce un refus, et aucun des deux ne dit ce que le service fait quand il tourne depuis une image.

> ℹ️ Non conforme ne veut pas dire mauvais. Le socle est une base saine, et le travail de ce TP est de l'entourer, pas de le refaire. Un jalon qui vous pousse à réécrire les routes est un jalon mal lu.

### D. Le jeu de données de travail

| `nom` | `capacite` |
| --- | --- |
| Atelier | 8 |
| Amphithéâtre | 60 |

| `salle_id` | `debut` | `fin` | `demandeur` | `effectif` |
| --- | --- | --- | --- | --- |
| 1 | `2027-01-11T09:00:00+01:00` | `2027-01-11T11:00:00+01:00` | Groupe A | 6 |
| 1 | `2027-01-11T14:00:00+01:00` | `2027-01-11T17:00:00+01:00` | Groupe B | 8 |
| 2 | `2027-01-12T09:00:00+01:00` | `2027-01-12T12:00:00+01:00` | Groupe C | 40 |

Ce jeu sert à produire les traces que le jalon 3 demande : une requête acceptée, un refus métier, une lecture. Trois lignes de journal et deux états de sonde suffisent à prouver qu'un service est observable, et il faut des appels réels pour les obtenir.

<a id="11-ii-la-chaine-de-controle"></a>

## II. La chaîne de contrôle, du poste au registre

Un dépôt industrialisé se reconnaît à une chose : le chemin qui mène du code écrit au service en marche est balisé, et chaque balise refuse quelque chose. Cette section décrit ce chemin, ce que chaque barrière arrête et ce qu'elle laisse passer. Les trois jalons de la section III le parcourent dans l'ordre.

### A. Le trajet d'un changement

![La chaîne de contrôle d'un changement, du poste de travail au runner, avec les vérifications de chaque étape et celles que le crochet local ne fait pas](assets/chaine-controle.svg)

Le trajet se lit de haut en bas, et son intérêt est qu'aucune barrière ne remplace la suivante. Un crochet local ne voit que ce qu'un commit prépare ; un pipeline voit le dépôt entier mais ignore comment le service se comporte une fois lancé ; une sonde dit que le processus répond, jamais qu'une réservation se crée. Le schéma s'arrête à la porte du déploiement : ce qui vient après, un fichier de composition qui tire l'image du registre, un service qui répond, un journal qui raconte, s'écrit aux deux jalons suivants.

### B. Ce que chaque barrière arrête, et ce qu'elle laisse passer

| Barrière | Ce qu'elle arrête | Ce qu'elle laisse passer |
| --- | --- | --- |
| Le crochet de commit | une ligne mal formée, un type faux, un import mal rangé, dans les fichiers du commit | ce qu'un collègue pousse sans l'avoir installé, et tout ce qui touche plusieurs modules |
| Le pipeline d'intégration | les mêmes défauts sur le dépôt entier, à chaque proposition de modification | ce que la suite ne teste pas, et l'état réel d'un service démarré |
| Le registre d'images | une livraison sans nom, une image qu'on ne saurait pas retrouver | la justesse de ce que l'image fait |
| La sonde | un processus mort, une base illisible | le métier : une sonde verte ne prouve pas qu'une réservation aboutit |
| Le journal | l'incident qu'on ne saurait pas raconter | ce qui n'a pas été écrit, et ce qu'on a décidé de ne pas écrire |

Les deux premières barrières sont celles qu'on appelle l'intégration continue (CI) : l'exécution automatique des contrôles à chaque changement. La troisième relève de la livraison continue (CD), qui va jusqu'à publier ce qui est prêt à être déployé. Les deux dernières n'automatisent rien : elles rendent un service en marche lisible, et c'est par elles qu'on sait ce qui s'est passé plutôt que ce qui aurait dû se passer.

### C. Pourquoi une image, et pas un commit

En exploitation, ce qui tourne est une image, pas un commit. Un `git revert` fabrique un commit qu'il faut reconstruire, tester, étiqueter, publier, puis tirer : le retour arrière dure alors tout le temps du pipeline, au moment précisément où l'on n'a pas ce temps. L'image précédente, elle, existe déjà dans le registre et n'attend qu'un `pull`.

C'est cette raison, et elle seule, qui impose au jalon 2 de publier une image étiquetée. Un pipeline qui teste sans publier laisse le retour arrière sans moyen.

> 💡 Une étiquette ne se réécrit jamais. Repousser une image sous une étiquette déjà publiée rend le retour arrière faux : on croit revenir à une version connue et on récupère autre chose. Une version corrigée prend une nouvelle étiquette, même pour une ligne.

<a id="11-iii-les-trois-jalons"></a>

## III. Les trois jalons

Trois jalons, dans cet ordre, et le troisième ne se commence pas avant que le deuxième ne soit vert. Chacun rend le suivant possible : un hook qui refuse un type faux ne sert à rien si le pipeline ne rejoue pas le même contrôle, et une image publiée ne sert à rien si rien ne l'exécute.

### A. Jalon 1, les contrôles locaux

Le premier jalon installe les contrôles sur le poste, là où ils coûtent le moins cher.

Le typage commence par les modules qui portent les règles métier, puis les modèles, puis les routes. L'ordre suit la valeur du code, pas son volume. Un module converti ne revient pas en arrière : il entre dans le périmètre que la configuration vérifie, et une régression y fait échouer le contrôle au lieu de s'ajouter à une dette invisible.

La configuration vit dans un `pyproject.toml` posé à la racine, et n'y porte que des tables `[tool.*]` : les dépendances restent dans les deux fichiers de requirements, et le fichier sert uniquement à régler les outils. Le défaut doit protéger le code que vous écrirez demain, et l'exception désigner celui que vous n'avez pas encore converti.

```toml
[tool.mypy]
files = ["app"]
strict = false
disallow_untyped_defs = true

[[tool.mypy.overrides]]
# exception temporaire : routes non converties, elles le seront quand les modeles seront stabilises
module = "app.routers.*"
disallow_untyped_defs = false
```

Chaque exception nomme un paquet précis, jamais une expression large, et porte un commentaire qui dit pourquoi elle existe et ce qui la fera disparaître. Une exception sans sortie est une dette que personne ne rembourse. La même règle vaut pour le linter : chaque code écarté dans `ignore` porte, sur sa ligne, la raison de son exception.

Les deux contrôles s'appellent par `python -m` depuis la racine du dépôt, jamais par le nom nu de l'outil, pour que ce soit l'interpréteur du projet qui les exécute :

```bash
python -m ruff check .
python -m ruff format --check .
python -m mypy app
```

Le crochet de commit se déclare dans un `.pre-commit-config.yaml` à la racine, s'installe par `pre-commit install`, et se vérifie sur le dépôt entier par `pre-commit run --all-files`. Trois hooks au moins : le linter, le formateur, et le vérificateur de types. Le premier passage télécharge des environnements isolés, un par outil : derrière un réseau filtré, il peut échouer sur un téléchargement, et ce n'est pas votre fichier qui est faux. Relancer la commande, ou la lancer avec les environnements dès l'installation par `pre-commit install --install-hooks`, règle ce cas-là.

Le jalon se ferme par un commit propre sous convention, et par un seul : un commit qui mélange la configuration du linter, la conversion des types et le crochet ne se relit pas. Plusieurs commits conventionnels, un par intention, disent mieux ce qui a changé et pourquoi.

### B. Jalon 2, deux pipelines

Le deuxième jalon transporte les mêmes contrôles sur un serveur, puis publie ce qui les a passés.

Deux fichiers, et non un fichier à conditions : un workflow d'intégration, un workflow de build et de publication. Le premier se déclenche sur un push et sur une proposition de modification ; le second sur un tag de version, et c'est le tag qui décide qu'une livraison a eu lieu.

L'ordre des étapes du workflow d'intégration n'est pas neutre : une étape qui échoue arrête le job, donc ce qu'on place en tête est ce qu'on voit en premier. Le style d'abord, les types ensuite, les tests en dernier.

| Étape | Commande | Ce qu'elle rend |
| --- | --- | --- |
| Style | `python -m ruff check .` puis `python -m ruff format --check .` | le verdict le plus rapide du lot |
| Types | `python -m mypy app` | le périmètre déclaré dans le `pyproject.toml` |
| Tests | `python -m pytest --cov=app --cov-report=term-missing --cov-report=xml` | le rapport de couverture, en sortie et en fichier |

Le rapport de couverture sort du run en artefact, et il sort même quand la suite échoue : c'est précisément l'exécution dont on veut lire la couverture, puisque c'est celle qui a trouvé quelque chose.

```yaml
      - name: Publier le rapport de couverture
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: couverture
          path: coverage.xml
          if-no-files-found: error
```

Aucun seuil bloquant n'est demandé ici. Un seuil réglé sur un dépôt en cours d'écriture fait échouer le pipeline sur du code qui n'existe pas encore, et pousse à écrire des tests qui traversent des lignes sans rien affirmer. La couverture est publiée, lue, et comparée d'une exécution à l'autre.

Le workflow de livraison demande deux droits, déclarés dans le fichier plutôt que laissés aux valeurs par défaut du dépôt : `contents: read` pour lire le dépôt, `packages: write` pour écrire dans le registre.

```yaml
permissions:
  contents: read
  packages: write
```

L'image se publie dans le registre de GitHub, à l'adresse `ghcr.io`, sous trois étiquettes, chacune avec sa promesse.

| Étiquette | Ce qu'elle dit | Ce qu'elle trompe |
| --- | --- | --- |
| empreinte SHA (Secure Hash Algorithm) du commit | l'image vient de ce commit | rien, mais illisible à l'oral |
| une version, par exemple `1.4.0` | une livraison a été décidée | suppose que l'étiquette ne bouge plus |
| `latest` | la dernière publiée | pointe ailleurs à chaque publication |

La troisième étiquette n'est jamais celle qu'un fichier de composition cite. La procédure de retour arrière, elle, se range dans `preuves/retour-arriere.md` : les étapes dans l'ordre, la commande qui les exécute, la vérification sur le service et non sur le moteur, et ce que ce retour ne répare pas.

### C. Jalon 3, l'exploitation

Le troisième jalon rend le service observable, exécutable d'une commande, et vérifiable par quelqu'un d'autre.

Le journal produit une ligne par événement, en JSON, sur la sortie standard. Une ligne, un événement : aucun formateur ne doit produire un objet replié sur plusieurs lignes, sinon un collecteur compte plusieurs entrées là où il n'y a qu'un geste. Les champs retenus sont ceux qui répondent aux questions qu'on se pose sur un incident : un horodatage avec son décalage, un niveau, le nom du journal, un message court, la méthode, la route, le statut, le temps passé (`duree_ms`), et l'identifiant de corrélation.

Cet identifiant se reprend de l'appelant quand il est conforme, et se génère sinon. Une valeur venue du client est une donnée non fiable : elle n'est acceptée que si elle correspond à `[A-Za-z0-9._-]{1,64}`, et un identifiant neuf est tiré à sa place dans le cas contraire. Il repart dans un en-tête de réponse `X-Request-ID`, pour qu'un utilisateur qui signale une lenteur puisse le citer sans qu'on lui demande l'heure de l'incident.

Deux routes de sonde, deux contrats distincts.

| Route | Question posée | Code quand tout va bien | Code sinon | Ce qu'elle touche |
| --- | --- | --- | --- | --- |
| `GET /health/live` | le processus répond-il | `200` | aucune réponse | rien |
| `GET /health/ready` | peut-on m'envoyer des requêtes | `200` | `503` | la base, en lecture seule |

La vivacité n'a pas de code d'échec, et ce n'est pas un oubli : si le processus ne répond plus, la connexion échoue, ce qui est déjà un verdict. La disponibilité rend `503` et non `500` : elle dit que le service est temporairement indisponible et que la demande peut être retentée.

Le fichier de composition décrit un seul service, puisque la base est un fichier. Il cite une image par son étiquette de version, jamais `latest`, et cette étiquette se règle depuis un fichier de variables non versionné, ce qui rend le retour arrière réversible en une ligne. Le volume est nommé, donc il survit à `docker compose down` ; seul `down -v` le supprime, et cette lettre décide si la base existe encore. La sonde du service passe par `python` et `urllib`, pas par `curl`, absent des images Python allégées.

Le service se lance d'une commande, et cette commande attend qu'il soit sain au lieu de rendre la main sur un conteneur qui n'écoute pas encore :

```bash
docker compose up -d --wait --wait-timeout 60
```

La note de fin de module ferme le jalon. Elle n'est pas un rapport de plus : c'est la page qui permet à quelqu'un qui n'a pas vu votre écran de savoir ce qui a été exécuté et ce qui ne l'a pas été.

> ⚠️ Ce que la salle ne fournit pas toujours. L'énoncé suppose un compte GitHub et un poste qui sait lancer Docker. Sans compte ou sans réseau, les deux fichiers de workflow se livrent quand même, et les mêmes trois commandes de contrôle s'exécutent sur le poste : le lien de run est alors remplacé par leur sortie recopiée. Sans Docker, l'image se construit dans le pipeline et le fichier de composition se livre sans avoir été lancé. Dans les deux cas, la note de fin de module dit ce qui n'a pas pu être exécuté, et la relecture en tient compte : une pièce écrite mais non exécutée n'est pas une pièce absente.

<a id="11-iv-le-livrable"></a>

## IV. Le livrable

Le rendu est votre dépôt du TP précédent, mis à jour : même projet, même contrat, un dépôt qu'on peut exploiter.

### A. L'ossature du dépôt

```text
mon-tp-api/
├── app/
│   ├── main.py
│   ├── conf/
│   ├── db/
│   ├── middlewares/
│   │   └── journal.py
│   ├── models/
│   └── routers/
│       ├── reservations.py
│       ├── salles.py
│       └── sante.py
├── preuves/
│   ├── journal.jsonl
│   ├── retour-arriere.md
│   └── sondes.txt
├── tests/
├── .github/
│   └── workflows/
│       ├── tests.yml
│       └── cd.yml
├── .env.example
├── .gitignore
├── .pre-commit-config.yaml
├── compose.yaml
├── Dockerfile
├── NOTE-FIN-DE-MODULE.md
├── pyproject.toml
├── requirements.txt
└── requirements-dev.txt
```

L'organisation interne de `app/` reste la vôtre. Ce que le rendu exige tient en trois commandes qui doivent fonctionner depuis la racine d'un clone neuf : `python -m app.db.init`, `uvicorn app.main:app` et `python -m pytest`. Les outils ajoutés aux dépendances de développement, le linter, le formateur, le vérificateur de types et `pre-commit`, s'y épinglent comme le reste.

`preuves/journal.jsonl` porte les lignes réellement produites, recopiées telles quelles, une par ligne. `preuves/sondes.txt` porte les deux réponses obtenues, avec le code de statut et le corps. Une preuve qu'on raconte ne prouve rien ; une preuve qu'on recopie se vérifie.

### B. Le contrat, en cases à cocher

**Jalon 1, contrôles locaux.**

- [ ] `python -m mypy app` rend vert sur le périmètre déclaré, et une fonction neuve écrite sans annotation le fait rougir.
- [ ] `python -m ruff check .` et `python -m ruff format --check .` rendent vert, et chaque règle écartée porte dans le fichier la raison de son exception et ce qui la lèvera.
- [ ] `pre-commit install` a posé le crochet, et `pre-commit run --all-files` rend vert sur le dépôt entier.
- [ ] Un fichier laissé mal formaté fait échouer un commit, et si le crochet a été contourné une fois, le message du commit dit pourquoi.
- [ ] L'historique de ce jalon est fait de commits conventionnels, un par intention.

**Jalon 2, deux pipelines.**

- [ ] Le workflow d'intégration lance le style, les types et les tests, dans cet ordre, et publie le rapport de couverture en artefact même quand la suite échoue.
- [ ] Une erreur de typage poussée volontairement fait rougir le run, et le journal du run nomme l'étape fautive.
- [ ] Le workflow de livraison publie une image dans le registre, avec l'empreinte du commit pour étiquette et une étiquette de version qui ne bougera plus.
- [ ] Le fichier de composition tire cette image du registre par son étiquette de version, sans reconstruire.
- [ ] `preuves/retour-arriere.md` décrit les étapes dans l'ordre, la commande qui les exécute, la vérification faite sur le service et non sur le moteur, et ce que ce retour ne répare pas.

**Jalon 3, exploitation.**

- [ ] Chaque requête produit une ligne de journal JSON, et deux lignes de la même requête portent le même identifiant.
- [ ] L'identifiant venu du client est accepté quand il est conforme, remplacé sinon, et il revient dans l'en-tête de réponse.
- [ ] `GET /health/live` rend `200` sans toucher la base, et `GET /health/ready` rend `200` quand la base répond puis `503` quand elle ne répond plus.
- [ ] `docker compose up -d --wait` rend la main sur un service sain, et `POST /reservations` aboutit depuis le conteneur.
- [ ] Ce fichier de composition déclare le volume nommé qui porte la base et la sonde qui appelle la route de vivacité.
- [ ] Aucune ligne de journal ne porte le corps d'une requête ni un en-tête recopié en bloc.

### C. La note de fin de module et le tag

`NOTE-FIN-DE-MODULE.md`, une page, quatre paragraphes, et rien de plus.

Le premier dit ce que le dépôt fait maintenant, en trois lignes, pour quelqu'un qui ne l'a pas vu grandir. Le deuxième dit ce qui a été exécuté et ce qui ne l'a pas été, avec la raison de chaque absence : c'est le paragraphe qui rend le rendu honnête, et celui qu'on lit en premier. Le troisième cite l'étiquette de l'image livrée et l'étiquette vers laquelle on reviendrait. Le quatrième dit ce que vous feriez ensuite, et ce que vous avez laissé en l'état.

Le tag `tp-03` se pose sur le dernier commit du jalon 3, et sur lui seul. C'est de là que repart le travail suivant, et un tag posé au milieu du jalon ferait partir la suite d'un état qui n'a jamais tourné.

> ⚠️ Aucun secret dans le dépôt, aucun dans l'historique. Un fichier `.env` versionné puis supprimé au commit suivant reste lisible dans l'historique : la suppression ne retire rien. Les valeurs qui comptent passent par les réglages du dépôt, le fichier `.env.example` ne porte que des noms de variables, et `docker compose config` affiche les valeurs résolues, donc ne se colle pas dans un ticket.

### D. Facultatif, hors contrat

Deux ajouts, libres, qui n'entrent ni dans le contrat ci-dessus ni dans la grille de la section V, et sur lesquels la relecture ne se prononce pas.

Le premier est un job `pip-audit` dans le workflow d'intégration, qui signale les dépendances connues comme vulnérables. Le second est une matrice de deux versions de Python dans ce même workflow, pour savoir si le dépôt tient sur une version plus ancienne que celle du poste.

Aucun des deux ne se justifie s'il rend le pipeline instable : une matrice qui rougit sur une version que personne n'utilise coûte plus qu'elle n'apprend.

### E. Comment votre rendu sera relu

| Ce qui est regardé | Ce qui le montre |
| --- | --- |
| Les contrôles locaux | les trois commandes rendent vert, et le fichier de configuration dit le périmètre et ses exceptions |
| Le crochet | le fichier de configuration est versionné, le crochet installé, et la passe complète est verte |
| L'historique | des commits conventionnels, un par intention, lisibles dans l'ordre |
| L'intégration continue | un run vert par lien, avec son artefact de couverture téléchargeable |
| La livraison | une image publique dans le registre, sous l'empreinte du commit et sous une étiquette de version |
| Le retour arrière | la procédure est écrite, exécutée une fois, et dit ce qu'elle ne répare pas |
| Le journal | les lignes recopiées sont du JSON valide, une par ligne, et deux d'entre elles partagent un identifiant |
| Les sondes | deux routes, deux codes, et le `503` obtenu sur une base rendue illisible |
| Le service | il se lance d'une commande, attend d'être sain, et une réservation aboutit depuis le conteneur |
| L'honnêteté | la note de fin de module nomme ce qui n'a pas été exécuté, et rien ne le contredit |

La relecture porte sur ce qui est vérifiable avant ce qui est complet : un dépôt qui fait moins et le prouve vaut mieux qu'un dépôt qui annonce tout.

<a id="11-v-auto-évaluation"></a>

## V. Auto-évaluation

Une ligne par pièce du livrable, et la preuve attendue pour chacune. Une case cochée sans sa preuve ne trompe que vous.

- [ ] `pyproject.toml`, table `[tool.mypy]` : preuve, la sortie de `python -m mypy app` recopiée dans la note.
- [ ] `pyproject.toml`, table `[tool.ruff]` : preuve, la sortie de `python -m ruff check .` et de `python -m ruff format --check .`, et le commentaire de chaque code écarté.
- [ ] `.pre-commit-config.yaml` : preuve, la sortie de `pre-commit install` puis celle de `pre-commit run --all-files`.
- [ ] L'historique des trois jalons : preuve, un extrait de `git log --oneline` montrant les messages conventionnels.
- [ ] `.github/workflows/tests.yml` : preuve, le lien d'un run vert et le nom de l'artefact de couverture qui y est attaché.
- [ ] `.github/workflows/cd.yml` : preuve, le lien d'un run vert et les étiquettes de l'image telles que les liste le registre.
- [ ] `Dockerfile` : preuve, l'étiquette de l'image construite, et la route de sonde déclarée dans l'image.
- [ ] `preuves/retour-arriere.md` : preuve, les étapes écrites, et la trace de l'exécution sur le service.
- [ ] `app/middlewares/journal.py` : preuve, `preuves/journal.jsonl` et deux lignes qui partagent le même identifiant.
- [ ] L'en-tête `X-Request-ID` : preuve, une réponse dont l'en-tête reprend l'identifiant envoyé, et une seconde où un identifiant non conforme a été remplacé.
- [ ] `app/routers/sante.py` : preuve, `preuves/sondes.txt` avec le `200` des deux routes et le `503` obtenu sur une base illisible.
- [ ] `compose.yaml` : preuve, la sortie de `docker compose up -d --wait` et celle de `docker compose ps` montrant le service sain.
- [ ] Le dépôt vérifié : preuve, `git ls-files` sans fichier de base, sans `.env`, et une recherche qui ne trouve aucun secret dans l'historique.
- [ ] `NOTE-FIN-DE-MODULE.md` : preuve, le fichier lui-même, et le paragraphe qui nomme ce qui n'a pas été exécuté.
- [ ] Le tag `tp-03` : preuve, `git tag -n` le montre sur le dernier commit du jalon 3.
- [ ] Les deux routes de sonde ne touchent aucune règle métier : preuve, le fichier de la sonde, qui ne lit qu'un `SELECT` de contrôle.
- [ ] Aucune ligne de journal ne porte le corps d'une requête ni un en-tête en bloc : preuve, la recherche faite sur les lignes produites, et la liste des champs que le formateur écrit.
- [ ] Le service répond encore après un `docker compose down` suivi d'un `up` : preuve, une réservation créée avant, relue après, toujours présente.

---

[← Chapitre précédent](10-metriques-alerting.md) · [Sommaire](Readme.md) · [Chapitre suivant →](A-Glossaire-et-ressources.md)
