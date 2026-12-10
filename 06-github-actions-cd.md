[← Chapitre précédent](05-github-actions-ci.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-build-deploiement.md)

# 06 - Second pipeline GitHub Actions : build et préparation du déploiement

## Objectifs

Le premier pipeline vérifie une proposition de modification, et il ne produit aucun livrable :
un run vert dit qu'un changement peut être fusionné, pas qu'une image existe. Entre ce verdict
et une version publiée, il manque un build, un registre et une étiquette qui désigne quelque
chose de précis.

À l'issue de ce chapitre, vous serez capable de :

- expliquer pourquoi deux workflows séparent deux moments ;
- vous connecter à un registre depuis un runner et y pousser une image ;
- étiqueter une image de trois façons et dire ce que chacune sert ;
- déclencher une livraison sur un tag plutôt que sur chaque push ;
- reconnaître ce qu'un tag ne garantit pas.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

> ℹ️ Versions relevées. Les versions des actions citées ici ont été relevées le 10 décembre
> 2026 sur les dépôts officiels : `actions/checkout` en 7.0.1, `actions/setup-python` en 7.1.0,
> `docker/login-action` en 4.8.0, `docker/build-push-action` en 7.4.0. Un message d'échec cite
> parfois une de ces versions, et il change avec elle.

## Sommaire

- [I. Deux pipelines, et non un pipeline à conditions](#06-i-deux-pipelines-et-non-un-pipeline-à-conditions)
- [II. Construire et publier une image](#06-ii-construire-et-publier-une-image)
- [III. Livrer sur un tag](#06-iii-livrer-sur-un-tag)
- [IV. Environnements et approbations](#06-iv-environnements-et-approbations)
- [V. Ce qui garde un build reproductible](#06-v-ce-qui-garde-un-build-reproductible)
- [Exercices](#06-exercices)

<a id="06-i-deux-pipelines-et-non-un-pipeline-à-conditions"></a>

## I. Deux pipelines, et non un pipeline à conditions

Un fichier unique peut porter les deux moments en garnissant chaque étape d'une condition, mais
plus rien ne dit alors, à la lecture d'un run, quel chemin a été suivi ni ce qu'il garantit.

### A. Deux moments, deux déclencheurs

L'intégration continue (CI) répond à une question sur un changement, la livraison continue
(CD, de l'anglais continuous delivery) répond à une question sur un état déjà accepté. Les deux
questions ne se posent pas au même instant, donc les déclencheurs diffèrent.

| Moment | Question posée | Déclencheur | Ce qui sort du run |
| --- | --- | --- | --- |
| Intégration continue | Ce changement peut-il être fusionné | `pull_request` | un verdict, aucun livrable |
| Livraison continue | Que publie-t-on de cet état | `push` sur un tag | une image étiquetée dans un registre |

Le premier fichier, `.github/workflows/ci.yml`, a été écrit pour la vérification. Le second est
un fichier distinct, dans le même dossier, au format YAML (texte indenté, extension `.yml`). Son
déclencheur tient en quatre lignes.

```yaml
# .github/workflows/cd.yml
name: Livraison

on:
  push:
    tags:
      - "v*"
```

La clé `tags` filtre sur le nom du tag, pas sur la branche : un push sur `main` ne déclenche
rien, un tag `v1.4.0` déclenche. Un dépôt peut aussi publier à chaque fusion sur sa branche
principale ; ce choix produit une image par fusion, dont aucune n'est nommée par une décision,
et il sera repris en section III pour être écarté.

![Deux colonnes de déclenchement, la chaîne de contrôles d'un côté, la construction et le registre de l'autre, et la boîte de déploiement laissée en pointillé avec la raison](assets/deux-pipelines.svg)

L'image ci-dessus montre ce que le second workflow fait, et surtout ce qu'il ne fait pas : la
flèche entre le registre et une machine d'exécution n'existe pas. Le pipeline s'arrête à la
publication.

### B. Le coût d'un pipeline unique

La version tentante garde un seul job et pose une condition par étape.

```yaml
jobs:
  tout:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - run: python -m pytest
        if: github.event_name == 'pull_request'
      - uses: docker/login-action@v4
        if: startsWith(github.ref, 'refs/tags/')
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
```

Trois coûts, tous vérifiables à la lecture. Les permissions se déclarent par job, jamais par
étape : le job ci-dessus porte `packages: write` sur chaque exécution, y compris celles qui ne
publient rien, et une permission qu'on n'utilise pas reste ouverte à tout ce que le job exécute.

Un run rouge ne dit plus quel moment a échoué : les deux questions sont mélangées dans une liste
d'étapes, et le diagnostic commence par la lecture des conditions.

Chaque étape réclame enfin sa condition. La première oubliée fait tenter une connexion au registre
sur une contribution extérieure, dont le jeton est en lecture seule : le run échoue pour une
raison qui n'a rien à voir avec le code proposé.

<a id="06-ii-construire-et-publier-une-image"></a>

## II. Construire et publier une image

Publier une image depuis une machine qui n'est pas la vôtre demande trois choses distinctes :
un droit d'écrire dans un registre, un nom que le registre accepte, et une preuve que ce qui a
été poussé est bien ce qu'on croit.

### A. Se connecter au registre

Le registre retenu est celui de GitHub, à l'adresse `ghcr.io`. Il a un avantage décisif sur un
compte séparé : le jeton nécessaire existe déjà. `GITHUB_TOKEN` est fourni à chaque job, limité
au dépôt qui l'exécute, et il expire avec le job. Aucun secret à créer, donc aucun secret à faire
tourner.

Ce jeton ne peut publier que si le job le lui permet, et deux droits suffisent : `contents: read`
pour lire le dépôt, `packages: write` pour écrire dans le registre. Sans le second, la connexion
réussit et la publication est refusée, avec un message qui parle d'autorisation et pas de mot de
passe. Déclarer ces droits au niveau du workflow plutôt que de compter sur les valeurs par défaut
du dépôt évite de dépendre d'un réglage que personne ne relit.

```yaml
- name: Connexion au registre
  uses: docker/login-action@v4
  with:
    registry: ghcr.io
    username: ${{ github.actor }}
    password: ${{ secrets.GITHUB_TOKEN }}
```

`github.actor` est le compte qui a déclenché le run. La valeur ne décide de rien : c'est le jeton
qui porte les droits, et le nom d'utilisateur sert à la forme de l'authentification.

Un piège documenté de ce registre mérite d'être connu avant de le rencontrer. Si un paquet du
même nom a déjà été publié depuis un autre endroit et n'a pas été relié à ce dépôt,
`GITHUB_TOKEN` n'a pas le droit d'y pousser, et la publication est refusée alors que tout le reste
est correct. Le remède est l'étiquette `org.opencontainers.image.source` dans le Dockerfile, qui
relie le paquet au dépôt dont il vient.

### B. Étiqueter sans écraser

Une image publiée sans étiquette n'est pas retrouvable. Une image publiée sous une étiquette
unique n'est pas comparable. Trois étiquettes suffisent, à condition de savoir ce que chacune
promet.

| Étiquette | Ce qu'elle dit | Ce qu'elle permet | Ce qu'elle trompe |
| --- | --- | --- | --- |
| empreinte du commit | l'image vient de ce commit | revenir à un commit exact | rien, mais illisible à l'oral |
| `v1.4.0` | une livraison a été décidée | nommer une version, la citer | suppose que le tag ne bouge pas |
| `latest` | la dernière publiée | tirer sans connaître de numéro | pointe ailleurs à chaque publication |

L'empreinte SHA (Secure Hash Algorithm) du commit fait quarante caractères hexadécimaux. C'est
l'étiquette la plus précise du lot et la seule qui ne mente jamais : elle désigne un contenu, pas
une intention.

```yaml
- name: Construire et publier
  id: publication
  uses: docker/build-push-action@v7
  with:
    context: .
    push: true
    tags: |
      ghcr.io/diginamic/reservation:${{ github.sha }}
      ghcr.io/diginamic/reservation:${{ github.ref_name }}
      ghcr.io/diginamic/reservation:latest
```

Le troisième nom de chaque ligne est le nom du paquet dans le registre, choisi une fois et
réutilisé partout. Il ne se déduit pas du nom du dépôt, et il doit être écrit en minuscules : un
nom d'organisation qui contient une majuscule, pris tel quel, fait échouer la publication avec le
message `invalid reference format: repository name must be lowercase`. C'est la panne la plus
fréquente de ce chapitre, et elle ne vient pas du code.

Dans un run déclenché par un tag, `github.ref_name` vaut le nom du tag, donc `v1.4.0` ; sur un
push de branche, il vaudrait `main`. Une branche n'est pas une version, et c'est l'une des raisons
pour lesquelles le déclencheur de la section I ne retient que les tags.

### C. Vérifier que c'est publié

Un run vert prouve que chaque étape a rendu zéro. Il ne prouve pas qu'une image existe : une
étape écartée par une condition, un `push` resté à `false`, une connexion faite au mauvais
registre, et le run est vert sans livrable. Trois vérifications, de la moins coûteuse à la plus
convaincante.

La première tient dans le run : la publication rend une empreinte de contenu, le digest, dans sa
sortie `digest`, que la dernière étape du fichier complet écrit dans le résumé. Ce digest commence
par `sha256:` et désigne les octets, là où l'étiquette peut désigner autre chose le lendemain.

La deuxième se fait depuis un poste, par un tirage explicite ; sur un paquet privé,
l'authentification précède, avec un jeton personnel classique portant le droit de lecture des
paquets.

```bash
docker login ghcr.io
docker pull ghcr.io/diginamic/reservation@sha256:0f1c2e9a5b7d4c3e8a6f0b2d1c9e7a5b3d8f6c4e2a0b9d7c5e3f1a8b6d4c2e0f
```

Un tirage réussi rend une ligne de la forme `Status: Downloaded newer image for ...`, et un
tirage refusé est une réponse aussi utile : le paquet est privé, ou le nom ne correspond pas.

> 💡 L'empreinte plutôt que l'étiquette. Une image tirée par son digest est reproductible six mois
> plus tard ; une image tirée par `latest` ne l'est pas. Le digest appartient au compte rendu de
> livraison, l'étiquette au confort.

La troisième vérification est la page du paquet : ses versions, leurs étiquettes, leur visibilité
et leur lien avec le dépôt. Une première publication y apparaît en privé, comportement par défaut
du registre qui surprend quand on croyait publier pour l'extérieur.

```yaml
# .github/workflows/cd.yml, dans son entier
name: Livraison

on:
  push:
    tags:
      - "v*"

env:
  IMAGE: ghcr.io/diginamic/reservation

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - name: Récupérer le code
        uses: actions/checkout@v7

      - name: Connexion au registre
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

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

      - name: Publier l'empreinte
        run: |
          echo "image publiée : ${{ steps.publication.outputs.digest }}"
```

<a id="06-iii-livrer-sur-un-tag"></a>

## III. Livrer sur un tag

Un tag est la seule chose, dans un dépôt Git, qui nomme un état sans le déplacer. C'est ce qui
en fait un déclencheur de livraison, et c'est aussi ce qui impose de savoir ce qu'il garantit.

### A. Le tag comme décision

Un commit est une étape de l'histoire, une branche est une ligne qui avance, un tag est un nom
posé sur un commit. Il ne bouge pas tout seul, il porte une date et un auteur, et le poser est un
geste humain, à un instant choisi.

```bash
git tag -a v1.4.0 -m "réservation : annulation tardive et capacité"
git push origin v1.4.0
```

La seconde commande n'est pas décorative : un tag créé localement n'existe pas pour le dépôt
distant, donc aucun workflow ne le voit, et le push d'une branche ne pousse pas les tags.

Ce geste se pose sur la branche principale, après fusion, par la personne qui décide de ce qui est
publié. Une version se choisit selon l'effet du changement : correctif pour une réparation, mineure
pour un ajout compatible, majeure pour une rupture du contrat de l'API (interface de programmation
applicative). La release est un autre objet, attaché au tag, que le pipeline n'attend pas.

### B. Ce qu'un tag ne garantit pas

> ⚠️ Un tag ne dit pas que les tests sont passés sur ce commit. Il peut être posé sur un commit
> jamais vérifié, et rien ne l'en empêche.

Trois autres garanties qu'il ne porte pas.

Il ne dit pas que l'image correspond au commit : le build a lieu après le tag, avec l'image de
base et les dépendances du moment, que la section V montre changeantes.

Il n'est pas immuable : `git tag -f` suivi d'un push forcé remplace le nom, et un `docker push` sur
une étiquette déjà publiée remplace la référence. Seul le digest est immuable.

Il ne dit pas qui avait le droit : une règle de protection sur les tags, au motif `v*`, restreint
qui peut en créer ; sans elle, le tag est une convention d'équipe, pas un contrôle.

<a id="06-iv-environnements-et-approbations"></a>

## IV. Environnements et approbations

Une livraison peut passer par une décision humaine sans qu'aucun job manuel ne soit écrit : le
dépôt distant sait retenir un job avant son exécution. Encore faut-il savoir ce que ce mécanisme
retient vraiment.

### A. Environnement, secrets d'environnement

Un environnement est un nom posé sur une cible de déploiement. Un job s'y rattache par une ligne,
`environment: production`, et les règles posées sur cet environnement s'appliquent avant que le
job ne démarre et avant qu'il n'accède aux secrets de l'environnement.

Une règle de protection se choisit dans les réglages du dépôt, pas dans le fichier YAML. Trois
sont utiles ici : une liste de relecteurs obligatoires, dont un seul approbateur suffit à lancer
le job ; un délai d'attente avant exécution ; et une liste de branches et de tags autorisés à
déployer sur cet environnement.

Les secrets d'environnement suivent la même portée : un job qui ne nomme pas l'environnement ne
peut pas les lire, et un job qui le nomme ne les obtient qu'après le passage des règles. C'est la
différence utile avec un secret de dépôt, lisible par tous les workflows.

Une limite de moyens, à connaître avant de chercher pourquoi les réglages sont absents : un compte
gratuit ne configure des environnements que sur un dépôt public, et l'approbation par relecteur
n'existe alors pas sur un dépôt privé.

> ⚠️ L'environnement ne protège pas le fichier de workflow. Un compte qui peut écrire dans le
> dépôt peut ouvrir une branche, retirer la ligne `environment:`, et publier sans approbation. Ce
> qui protège réellement, ici, est la protection de branche et la règle sur les tags.

### B. Ce qui reste hors périmètre

Le pipeline s'arrête au registre. Aucune machine n'est jointe, aucun conteneur n'est lancé
ailleurs que sur un poste, et rien de ce chapitre ne déploie pour de vrai.

Ce qui manquerait pour franchir ce pas tient en cinq lignes : une machine joignable, un mode
d'accès et un secret pour s'y connecter, un transfert de configuration distinct de l'image, une
migration de base exécutée au bon moment, et un moyen de constater que le service répond après le
démarrage. S'y ajoutent le chiffrement des échanges et la journalisation du déploiement lui-même.

Ces cinq lignes sont hors du périmètre du cours, et elles sont nommées pour que l'absence de la
flèche sur le schéma soit une décision lisible, pas un oubli.

<a id="06-v-ce-qui-garde-un-build-reproductible"></a>

## V. Ce qui garde un build reproductible

Un build reproductible, rejoué sur le même commit, produit la même image. Rien dans un workflow ne
l'obtient par soi-même : tout dépend de ce qu'on a épinglé et de l'écart entre le runner et le poste.

### A. Image de base et dépendances

`FROM python:3.12-slim` désigne une image qui change. La version mineure de Python y est fixée,
le correctif et les paquets du système ne le sont pas. Le même Dockerfile, construit en janvier
et en juin, produit deux images différentes, et une étiquette d'empreinte posée sur un commit
désigne alors deux contenus selon la date.

L'épinglage se fait par digest, et le digest se lit avant de l'écrire :
`docker buildx imagetools inspect python:3.12-slim` rend une ligne `Digest: sha256:...`, que la
ligne `FROM` reprend sous la forme `python:3.12-slim` suivi du signe arobase et du digest.

Les dépendances suivent le même raisonnement. Un `requirements.txt` qui écrit `fastapi>=0.115`
laisse pip choisir à chaque build ; le même fichier, un mois plus tard, installe autre chose. Les
versions se fixent avec `==`, et `pip freeze` produit la liste exacte d'un environnement qui
fonctionne. Le prix est réel : une mise à jour demande un commit, ce qui est précisément ce qu'on
demande à une livraison.

### B. Ce que le runner a que le poste n'a pas

Un runner hébergé est une machine neuve à chaque exécution. Cette différence est la première
source d'échecs inexplicables depuis un poste où tout fonctionne.

| Ce qui diffère | Ce que cela provoque |
| --- | --- |
| Aucun cache de construction | build plus long, et une étape manquante apparaît |
| Aucune variable de votre shell | une configuration lue dans l'environnement n'arrive pas |
| Aucun fichier local | une base SQLite remplie sur le poste est vide sur le runner |
| Aucun terminal interactif | une commande qui attend une saisie bloque jusqu'au délai |
| Système de fichiers sensible à la casse | un import qui marche sur Windows échoue sur Linux |
| Fuseau et langue par défaut | un tri ou une date dépendant de la locale changent |
| Réseau coupé de votre réseau local | un service appelé chez vous est injoignable |
| Processeur 64 bits d'une autre famille | une image construite pour un autre processeur ne démarre pas |

La ligne sur la casse mérite un mot : `from app.Models import Salle` fonctionne sur un poste
Windows ou macOS, qui ne distingue pas `Models` de `models`, et échoue sur le runner, qui
distingue. C'est la panne la plus fréquente des premiers pipelines, sans rapport avec le code.

<a id="06-exercices"></a>

## Exercices

### Exercice 14 - Le workflow de build

Le dépôt de l'API contient un `Dockerfile` à la racine, un `requirements.txt` et le workflow
`ci.yml` écrit à l'étape précédente. Il vit dans une organisation dont le nom commence par une
majuscule, et le paquet publié doit s'appeler `reservation`.

1. écrivez `.github/workflows/cd.yml`, déclenché par un tag de la forme `v1.0.0`, qui publie dans
   le registre de GitHub avec le jeton fourni au job ;
2. donnez au job les seules permissions dont il a besoin, et dites ce que chacune autorise ;
3. étiquetez l'image de trois façons : l'empreinte du commit, le nom du tag, et `latest` ;
4. écrivez la commande qui prouve, depuis votre poste, que l'image existe et laquelle c'est ;
5. citez deux raisons pour lesquelles un run vert ne suffit pas à cette preuve.

<details>
<summary>Corrigé - Exercice 14</summary>

**1. Le fichier.**

```yaml
name: Livraison

on:
  push:
    tags:
      - "v*"

env:
  IMAGE: ghcr.io/diginamic/reservation

jobs:
  build:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - name: Récupérer le code
        uses: actions/checkout@v7

      - name: Connexion au registre
        uses: docker/login-action@v4
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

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

      - name: Publier l'empreinte
        run: |
          echo "image publiée : ${{ steps.publication.outputs.digest }}"
```

**2. Les permissions.** `contents: read` donne au job le droit de lire le dépôt, ce dont
`actions/checkout` a besoin. `packages: write` donne le droit d'écrire un paquet dans le registre.
Rien d'autre n'est déclaré, donc rien d'autre n'est accordé.

**3. Les trois étiquettes.** `github.sha` désigne le commit, et ne ment jamais. `github.ref_name`
vaut ici le nom du tag, puisque le déclencheur ne retient que les tags : c'est la version publiée.
`latest` est un repère mobile, utile pour un tirage rapide et trompeur pour une reproduction.

Le nom du paquet est écrit en minuscules dans `IMAGE`. C'est une obligation du registre : le nom
de l'organisation, tel quel, contient une majuscule et ferait échouer la publication avec
`invalid reference format: repository name must be lowercase`.

**4. La preuve.** Sur un paquet privé, l'authentification précède le tirage.

```bash
docker login ghcr.io
docker pull ghcr.io/diginamic/reservation@sha256:0f1c2e9a5b7d4c3e8a6f0b2d1c9e7a5b3d8f6c4e2a0b9d7c5e3f1a8b6d4c2e0f
```

Le tirage rend `Status: Downloaded newer image for ...` et le digest demandé. Un refus est aussi
une réponse : il dit que le nom ne correspond pas, ou que le paquet est privé et que le jeton de
lecture manque.

**5. Deux raisons pour lesquelles un run vert ne prouve rien.** Une étape peut avoir été écartée
par une condition, et le run reste vert sans qu'aucune image ne soit publiée. Un `push` resté à
`false` construit l'image sans la pousser, et là encore le run est vert. Le digest et le tirage
sont les deux seules preuves.

</details>

### Exercice 15 - L'étiquette qui écrase

Reprenez le workflow de la section II, gardez-en le job, les droits et les actions, et changez
seulement son déclencheur pour un push sur la branche principale. Il ne lui reste alors qu'une
ligne d'étiquettes.

```yaml
          tags: ghcr.io/diginamic/reservation:latest
```

La version publiée hier fonctionnait, celle d'aujourd'hui ne démarre pas, et il faut revenir à
hier.

1. dites pourquoi ce fichier rend le retour arrière impossible, en une phrase ;
2. réécrivez la liste des étiquettes pour que le retour arrière soit possible, sans changer le
   déclencheur ;
3. donnez la commande qui lance la version d'hier, une fois la correction en place ;
4. dites ce que devient `latest` après le retour arrière, et pourquoi ce n'est pas un problème.

<details>
<summary>Corrigé - Exercice 15</summary>

**1. Pourquoi le retour est impossible.** Chaque publication écrit sur la même étiquette
`latest`, donc le contenu d'hier est remplacé par celui d'aujourd'hui : plus aucun nom ne désigne
l'image qui fonctionnait.

**2. Les étiquettes corrigées.** Une ligne s'ajoute, et `latest` reste, en dernier.

```yaml
          tags: |
            ghcr.io/diginamic/reservation:${{ github.sha }}
            ghcr.io/diginamic/reservation:latest
```

L'étiquette d'empreinte suffit à revenir, puisqu'elle désigne un commit et ne bouge pas : le
commit d'hier garde son nom. Aucune étiquette de version ne s'ajoute ici, et c'est le point
de l'exercice : sur un déclencheur `push`, il n'existe aucun nom de version à porter, et une
étiquette figée comme `v1.0.0` serait réécrite à chaque envoi, donc exactement l'écrasement
que l'exercice dénonce. La version se nomme dans une livraison décidée par un tag, où
`${{ github.ref_name }}` la donne (section III).

**3. La commande.** L'image d'hier se retrouve par son empreinte, qu'il faut avoir notée au
moment de la publication, ou par la page du paquet dans le dépôt.

```bash
docker pull ghcr.io/diginamic/reservation@sha256:0f1c2e9a5b7d4c3e8a6f0b2d1c9e7a5b3d8f6c4e2a0b9d7c5e3f1a8b6d4c2e0f
docker run --rm -p 8000:8000 ghcr.io/diginamic/reservation@sha256:0f1c2e9a5b7d4c3e8a6f0b2d1c9e7a5b3d8f6c4e2a0b9d7c5e3f1a8b6d4c2e0f
```

Le tirage par digest est le seul geste qui garantit de lancer exactement l'image d'hier.

**4. Ce que devient `latest`.** L'étiquette mobile continue de désigner la dernière image
publiée, celle qui ne démarre pas, jusqu'à la publication suivante. Ce n'est pas un problème
parce qu'aucune procédure de retour n'a le droit de s'appuyer sur elle : le retour se fait par
digest, et `latest` sert seulement à un essai rapide sur un poste.

</details>

---

[← Chapitre précédent](05-github-actions-ci.md) · [Sommaire](Readme.md) · [Chapitre suivant →](07-build-deploiement.md)
