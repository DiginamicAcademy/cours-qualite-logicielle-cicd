[← Chapitre précédent](03-lint-format.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-github-actions-ci.md)

# 04 - pre-commit et contrôles avant commit

## Objectifs

Le chapitre précédent a écrit la configuration de Ruff dans le projet ; elle ne s'applique encore qu'à qui pense à la lancer. Un contrôle qui dépend de la mémoire de chacun ne contrôle rien, et le seul moment où l'on peut encore l'imposer est celui où le changement entre dans l'historique : le commit.

À l'issue de ce chapitre, vous serez capable de :

- expliquer ce qu'un hook local garantit et ce qu'il ne garantit pas ;
- lire et écrire un `.pre-commit-config.yaml`, et dire ce que chaque clé y fait ;
- épingler une version de hook et justifier ce choix ;
- décider ce qui reste local et ce qui part en intégration continue ;
- réparer un hook qui bloque à tort sans désactiver le contrôle.

> 📖 Vocabulaire et acronymes : [glossaire du cours](A-Glossaire-et-ressources.md).

Les sorties citées dans ce chapitre ont été obtenues avec pre-commit 4.7.0, pre-commit-hooks v6.0.0 et ruff-pre-commit v0.17.6. Un message d'outil change de forme et de formulation d'une version à l'autre : les revs épinglées ci-dessous sont celles du socle, et ce sont elles qui rendent ces sorties reproductibles.

## Sommaire

- [I. Le commit comme dernier point de contrôle](#04-i-le-commit-comme-dernier-point-de-contrôle)
- [II. Le fichier de configuration](#04-ii-le-fichier-de-configuration)
- [III. Choisir ce qui va dans un hook](#04-iii-choisir-ce-qui-va-dans-un-hook)
- [IV. Installer, réparer, contourner](#04-iv-installer-réparer-contourner)
- [Exercices](#04-exercices)

<a id="04-i-le-commit-comme-dernier-point-de-contrôle"></a>

## I. Le commit comme dernier point de contrôle

Un défaut trouvé pendant qu'on écrit coûte une correction. Trouvé en revue, il coûte la correction, un aller-retour et une relecture. Trouvé après livraison, il coûte une analyse, une reproduction et une explication à quelqu'un que le défaut a touché. Entre ces trois moments, il y en a un qui est le moins cher de tous : celui où le changement est encore petit, encore frais dans la tête de son auteur, et pas encore visible des autres.

### A. Ce qu'un hook garantit

Un hook, ou crochet Git, est un programme que Git exécute à un moment précis de son déroulé. Celui qui nous intéresse est le `pre-commit`, lancé juste avant qu'un commit ne soit créé : Git appelle le script `.git/hooks/pre-commit` et, si ce script sort avec un code différent de zéro, le commit n'a pas lieu. pre-commit est le cadre qui écrit ce script et lui fait exécuter la liste de contrôles déclarée dans un fichier du dépôt.

Ce que le hook examine mérite une phrase exacte : pre-commit ne contrôle que le contenu indexé, et il met de côté les modifications non indexées le temps de la passe. Autrement dit, ce qu'il constate porte sur ce qui entrerait réellement dans l'historique, jamais sur un fichier à moitié fini.

La garantie tient alors en une ligne : ce que la chaîne vérifie ne peut plus entrer dans l'historique sans avoir été vu. On l'observe sur un cas minuscule. Un fichier est ajouté avec une ligne qui finit par deux espaces, puis indexé, et le commit est tenté.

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

fix end of files.........................................................Failed
- hook id: end-of-file-fixer
- exit code: 1
- files were modified by this hook

Fixing notes.md
```

Le commit n'a pas eu lieu, et l'historique ne porte rien de ce passage. La différence avec un contrôle lancé à la main n'est pas la rigueur du contrôle, c'est le moment : ici, il n'y a pas de fenêtre pendant laquelle on peut oublier de le lancer.

Reste une objection raisonnable : pourquoi ne pas contrôler sur le serveur, là où personne ne pourrait passer outre ? Parce que le crochet serveur appartient à celui qui héberge le dépôt : il existe dans un Git administré, et une plateforme d'hébergement comme GitHub n'en donne pas la main sur le dépôt d'un client. Le couple praticable est donc celui-ci, un crochet local qui prévient tôt, et un service d'intégration continue qui tranche ensuite, à l'endroit où plus personne ne décide seul.

### B. Ce qu'il ne garantit pas

Trois limites, et la deuxième est la plus importante à comprendre.

La première tient au lieu où Git range ses crochets : `.git/hooks/` n'est pas versionné. Un dépôt cloné n'a donc aucun hook tant que personne n'a lancé l'installation ; ce qui circule, c'est le fichier de configuration et la commande qui l'applique, pas le hook lui-même. Un contrôle qui n'existe que sur votre machine n'est pas un contrôle d'équipe, c'est une habitude personnelle.

La deuxième est le contournement. Git accepte `git commit --no-verify`, qui saute le crochet sans rien demander, et pre-commit accepte une variable `SKIP` qui écarte nommément un ou plusieurs hooks. Les deux sont documentés, les deux servent parfois, et aucun des deux ne laisse de trace par lui-même. Un hook filtre les oublis, il n'arrête pas quelqu'un de décidé.

La troisième est le périmètre. Un hook local ne voit que ce qu'un commit local prépare ; il ne dit rien de la justesse du code, puisqu'aucun test n'y tourne, ni de ce qu'un collègue poussera sans l'avoir installé. C'est exactement le trou que comble l'intégration continue (CI), c'est-à-dire l'exécution des mêmes contrôles sur un serveur, à chaque proposition de modification.

Il reste un bénéfice qui ne se mesure pas en défauts évités, et qui compte pourtant autant : ce que le hook attrape ne se discute plus en revue. Une espace en fin de ligne, un import inutilisé, un retour à la ligne manquant sont des sujets qu'un relecteur n'a plus à formuler, et l'attention qu'il ne dépense pas là, il la dépense sur ce qu'un outil ne verra jamais : la justesse d'une règle métier, la forme d'une route, le nom d'un champ. C'est l'argument qui fait accepter une chaîne de hooks dans une équipe, plus sûrement que la propreté de l'historique.

> ℹ️ Local et collectif. Le hook rend le défaut visible au bon moment pour son auteur ; la CI le rend impossible à ignorer pour tout le monde. Les deux ne se remplacent pas, ils se complètent, et l'ordre de lecture va du local vers le collectif.

La figure ci-dessous place les deux moments l'un par rapport à l'autre, avec la frontière qui les sépare et, de chaque côté, ce que l'on peut attendre de chacun.

![La chaîne de contrôle d'une modification en cinq maillons, de l'édition au déploiement, séparée par la frontière entre le poste de développement et le serveur, avec deux colonnes qui disent ce que les crochets locaux ne font pas et ce que la CI garantit à la place](assets/chaine-controle.svg)

<a id="04-ii-le-fichier-de-configuration"></a>

## II. Le fichier de configuration

Une chaîne de contrôles qu'on installe à la main ne se reproduit pas : elle vit dans la mémoire de celui qui l'a montée. Le fichier `.pre-commit-config.yaml`, à la racine du dépôt, est la seule description partageable de ce que le hook exécute, et c'est ce fichier qu'un relecteur lit pour savoir ce qui est vérifié.

### A. Anatomie

La structure tient en trois niveaux : une liste `repos`, une entrée par dépôt de hooks, puis une liste `hooks` par entrée. Chaque entrée de dépôt porte une adresse `repo`, une révision `rev` et ses hooks ; chaque hook porte un identifiant `id` et, si besoin, des clés facultatives.

L'identifiant `id` est le nom que le dépôt de hooks publie dans son propre fichier de déclaration ; `repo` et `rev` disent où le code se trouve, `id` dit lequel des hooks de ce dépôt on veut. Un même dépôt en publie plusieurs dizaines, et l'on n'en déclare que ceux dont on a décidé qu'ils valaient leur place dans chaque commit. La clé `name` permet de renommer l'affichage d'un hook, ce qui sert quand on déclare deux fois le même identifiant avec des arguments différents.

Voici la configuration du socle, celle que les exercices construisent. Elle couvre deux dépôts : les crochets génériques de `pre-commit-hooks`, puis Ruff.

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

Les clés facultatives d'un hook sont peu nombreuses, et chacune répond à un besoin réel.

| Clé | Ce qu'elle change |
| --- | --- |
| `args` | arguments ajoutés à la commande du hook, par exemple `--fix` |
| `additional_dependencies` | paquets installés dans l'environnement du hook, pour un vérificateur qui a besoin du projet |
| `files` et `exclude` | restreignent le hook par expression régulière, sur le chemin |
| `stages` | choisissent le ou les crochets Git concernés, `pre-commit`, `pre-push` ou `manual` |
| `always_run` | exécute le hook même quand aucun fichier ne correspond |

`files` et `exclude` sont des expressions régulières cherchées dans le chemin relatif au dépôt, et non des motifs de type glob : un point y vaut n'importe quel caractère, et le `^` ancre le début du chemin. Les deux se combinent, et un hook peut aussi être restreint par type de fichier, ce que le dépôt de hooks déclare lui-même pour éviter qu'un contrôle Python s'applique à un fichier YAML (YAML Ain't Markup Language, un format de configuration par indentation).

Deux de ces clés méritent un exemple, parce qu'elles décident de ce qu'un hook peut vraiment vérifier. `additional_dependencies` installe des paquets dans l'environnement du hook : c'est ce qui permet à un vérificateur de types de voir les classes du projet au lieu de travailler à l'aveugle. `stages` choisit le crochet Git qui déclenche le hook, et c'est l'échappatoire honnête quand un contrôle est trop lent pour le commit.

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

Le dépôt `mirrors-mypy` publie une étiquette par version de mypy : la rev suit donc la version du vérificateur, et non celle d'un emballage. Un hook déclaré en `pre-push` ne s'exécute que si ce crochet a été installé, ce que fait `pre-commit install --hook-type pre-push` ; sans cette commande, le hook existe dans le fichier et ne tourne jamais, ce qui est le genre de silence qu'on met des semaines à remarquer.

Un dépôt de hooks peut aussi être `local` : pre-commit exécute alors une commande du projet plutôt qu'un dépôt distant, ce qui sert aux contrôles qui n'ont pas d'implémentation publiée, comme la vérification qu'un fichier de migration porte bien son numéro. La contrepartie est la même qu'ailleurs, la commande doit tenir dans le temps d'un commit et sortir en erreur quand elle échoue.

Au-dessus de `repos`, la même famille de clés existe à l'échelle du fichier : `exclude` et `files` s'appliquent alors à tous les dépôts, `fail_fast` arrête à la première erreur, `default_language_version` fixe la version d'un langage pour les hooks qui n'en imposent pas, et `minimum_pre_commit_version` refuse de tourner sur un pre-commit trop ancien. La différence entre un `exclude` global et un `exclude` de hook est une différence de portée, et c'est elle qui décide de ce qu'une exception protège vraiment.

### B. Épingler, jamais suivre

`rev` désigne la révision à laquelle le dépôt de hooks est cloné. Une étiquette comme `v6.0.0` désigne un contenu figé ; un nom de branche ne désigne rien de tel. Deux postes qui installent la chaîne à une semaine d'intervalle obtiendraient alors deux chaînes différentes, avec les mêmes fichiers de configuration et des verdicts différents, ce qui est la pire des situations pour diagnostiquer un échec.

L'épinglage a un coût assumé : une rev fixée n'attrape pas les règles publiées après elle. Ce coût se paie en une commande et un commit, `pre-commit autoupdate`, qui réécrit les revs vers les dernières versions disponibles. L'option `--freeze` remplace l'étiquette par l'empreinte du commit qu'elle désigne, ce qui rend la configuration plus verbeuse et strictement immuable.

La mise à jour se relit comme n'importe quel changement de dépendance : elle peut réveiller des alertes sur du code qui était vert, et c'est justement l'intérêt de le découvrir dans un commit dédié plutôt qu'au milieu d'une correction fonctionnelle. Une rev qui vieillit ne casse rien ; elle cesse simplement de rattraper ce qui a changé dans l'outil.

Dans le diff de la mise à jour, seules les lignes `rev` changent, ce qui rend la relecture courte. Ce qui a réellement changé est dans l'outil, et c'est la passe complète qui le dit : on la lance juste après, sur tout le dépôt, avant d'ouvrir le commit. Si le résultat demande du travail, la mise à jour se poursuit dans le même commit plutôt que de rester à moitié faite sur une machine et absente du dépôt.

<a id="04-iii-choisir-ce-qui-va-dans-un-hook"></a>

## III. Choisir ce qui va dans un hook

Tout ce qui se vérifie n'a pas sa place dans un hook, et le critère n'est pas la valeur du contrôle mais son coût. Ce coût n'est pas payé une fois : il est payé à chaque commit, par chaque personne, pendant toute la vie du dépôt.

### A. La contrainte de vitesse

Un hook s'exécute pendant que l'on attend. Une fraction de seconde ne se remarque pas ; quelques secondes s'anticipent et agacent un peu ; au-delà d'une dizaine de secondes, on commence à chercher comment passer à côté. Cette gradation n'est pas une mesure, c'est une règle de travail, et elle se vérifie sur les comportements plutôt que sur un chronomètre.

La conséquence pratique est une répartition : ce qui est instantané reste dans le hook, ce qui demande une analyse complète du projet part en CI. Un vérificateur de types sur un projet de trois fichiers tient dans un hook ; sur un projet de six mille lignes il ne tient plus, et le hook devient la raison pour laquelle l'équipe désactive la chaîne entière.

Le calcul se fait sur la journée, pas sur le commit. Une chaîne qui coûte deux secondes et s'exécute quinze fois par jour coûte une demi-minute de patience, ce qui se supporte ; la même chaîne à vingt secondes coûte cinq minutes d'attente réparties en autant d'interruptions, et c'est le genre de friction qui fait installer `--no-verify` dans un alias. Le total compte moins que la répétition : c'est l'interruption qui use, pas la durée.

Le volet social compte autant que le volet technique. Une chaîne installée telle quelle sur un dépôt ancien produit des centaines d'échecs le premier jour, et un échec qu'on n'a pas causé est un échec qu'on n'a pas envie de corriger. La méthode qui tient est progressive : on installe la chaîne sur le code neuf, on laisse l'ancien hors de portée par un `exclude` explicite, et on resserre au fil des retouches. Une exception écrite et datée se relit ; une chaîne qu'on a cessé de lancer, non.

### B. Les hooks du socle

La chaîne du socle tient en deux dépôts et six hooks, et chacun a un travail distinct.

| Hook | Ce qu'il fait | Effet |
| --- | --- | --- |
| `trailing-whitespace` | retire les espaces en fin de ligne | réécrit le fichier |
| `end-of-file-fixer` | garantit un seul retour à la ligne final | réécrit le fichier |
| `check-yaml` | vérifie qu'un YAML se lit | signale |
| `detect-private-key` | cherche un bloc de clé privée | signale |
| `ruff-check` | lint, avec `--fix` sur le code corrigeable | réécrit ou signale |
| `ruff-format` | reformate | réécrit le fichier |

L'ordre n'est pas décoratif. Les correcteurs triviaux passent d'abord parce qu'ils sont instantanés, puis le lint qui corrige, et le formateur en dernier : ainsi les derniers octets écrits sont ceux du formateur, et une correction de lint ne laisse pas une mise en forme à refaire au commit suivant. L'identifiant publié par ruff-pre-commit est `ruff-check` ; `ruff` subsiste comme alias de compatibilité, ce qui explique les configurations plus anciennes écrites avec cet identifiant.

Un hook qui réécrit un fichier échoue, et c'est volontaire : le commit est refusé pendant que la correction est appliquée sur le disque, si bien que l'auteur voit ce qui a changé au lieu de le découvrir plus tard. La sortie citée plus haut le dit en deux lignes, `- files were modified by this hook` puis `Fixing notes.md`. Ce que l'on refait ensuite est un `git add` et un second `git commit`, et la sortie du second passage ne contient que des `Passed`.

Cette manière de faire a une conséquence sur la revue, et c'est elle qui justifie l'ordre des hooks. Les correcteurs de forme passent avant le formateur, donc le dernier état écrit est homogène ; un relecteur ne voit jamais un fichier réécrit deux fois dans le même commit, ni deux conventions de mise en forme qui se contredisent selon l'ordre d'exécution.

Le même dépôt publie beaucoup d'autres hooks, dont trois valent d'être connus sans être indispensables au socle. `check-added-large-files` refuse un fichier au-delà d'un poids donné : c'est la parade au fichier `app.db` de développement ou au jeu de données oublié, qu'on ne retire plus de l'historique une fois qu'il y est entré. `check-merge-conflict` détecte un marqueur de conflit laissé dans un fichier, faute qui se relit mal et se cherche longtemps. `name-tests-test` vérifie qu'un fichier de test porte bien le nom que pytest attend, ce qui évite la campagne qui annonce `no tests ran` sans avoir rien exécuté.

Chaque hook ajouté est une règle que toute l'équipe accepte, et six en font déjà une liste. Le critère d'entrée d'un septième n'est pas sa qualité mais l'expérience : on l'ajoute après l'avoir vu attraper quelque chose, dans un commit qui dit quoi.

> ⚠️ Un hook ne garde pas les secrets. `detect-private-key` reconnaît les blocs de clé privée, pas un jeton d'accès collé dans un fichier de configuration, ni un mot de passe écrit en clair dans un module de réglages. Le filtre qui protège réellement reste `.gitignore` et la discipline de ne jamais indexer un fichier d'environnement ; et un secret qui a été poussé une fois est un secret à remplacer, pas à effacer.

### C. Ce qui part en CI

Trois familles de contrôles restent dehors, pour trois raisons différentes. Les tests sortent parce qu'ils demandent une base et du temps ; la construction de l'image sort parce qu'elle demande un démon Docker et plusieurs minutes ; l'audit des dépendances sort parce que son résultat dépend d'une base de vulnérabilités qui change sans nous, et qu'un hook qui échoue au hasard sera désactivé.

La règle de répartition tient en deux phrases. Ce qui doit être garanti va en CI, parce qu'un job ne se saute pas tout seul ; ce qui doit être commode reste en local, parce que c'est là que le retour est le plus rapide. Le hook raccourcit la boucle, la CI ferme la porte.

Techniquement, les deux chaînes sont la même : la CI lance `pre-commit run --all-files`, qui applique exactement la configuration du dépôt, sans réinstallation ni interprétation. Sur un gros dépôt, l'invocation `pre-commit run --from-ref origin/HEAD --to-ref HEAD` limite la passe aux fichiers modifiés, ce qui suffit quand la branche principale est déjà propre.

Deux détails séparent une CI qui rend service d'une CI qui énerve. Le premier est le cache : une exécution neuve réinstalle les environnements de hooks, et la même dépense revient à chaque passage si le dossier `~/.cache/pre-commit` n'est pas conservé entre deux exécutions. Le second est le diagnostic : `--show-diff-on-failure` affiche, après l'échec, la différence que les correcteurs auraient écrite, ce qui évite de renvoyer l'auteur vers une reproduction locale pour comprendre un refus.

Les deux chaînes ne peuvent pas se contredire tant que la CI lit le même fichier et les mêmes revs : elle installe les mêmes dépôts de hooks, aux mêmes étiquettes, et applique les mêmes règles. L'écart n'apparaît que si quelqu'un met à jour sa machine sans enregistrer la nouvelle rev dans le fichier, ou si la CI suit une version flottante ; dans les deux cas, la cause se lit dans le fichier, pas dans les journaux.

<a id="04-iv-installer-réparer-contourner"></a>

## IV. Installer, réparer, contourner

Une chaîne de hooks neuve échoue toujours la première fois, et c'est normal : c'est le moment où elle rencontre du code écrit avant elle. Ce qui distingue une installation qui tient d'une installation abandonnée n'est donc pas l'absence d'échecs, c'est la façon de traiter les trois cas qui reviennent : le premier passage, le blocage injustifié, le contournement.

### A. Première installation et premier passage

pre-commit est un outil de développement, pas une dépendance d'exécution : il se place dans `requirements-dev.txt`, à côté de pytest, ou s'installe seul. Son installation dans le dépôt est une commande, et elle écrit un script.

```bash
pre-commit install
```

```text
pre-commit installed at .git/hooks/pre-commit
```

Ce que cette commande vient d'écrire n'est pas versionné, et c'est la raison pour laquelle la même ligne figure dans la procédure d'installation du projet. Un collègue qui clone et ne la lance pas travaille sans contrôle, sans qu'aucun signal ne l'en avertisse.

Cette procédure tient en trois lignes, et elle a sa place dans le Readme plutôt que dans la mémoire de l'équipe :

- installer les dépendances de développement, puisque pre-commit y figure ;
- lancer `pre-commit install`, qui branche le crochet sur ce clone ;
- lancer une passe complète une première fois, pour voir ce que la chaîne dit du code déjà présent.

Le premier passage sur tout le dépôt est le plus lent, parce qu'il installe les environnements.

```bash
pre-commit run --all-files
```

```text
[INFO] Initializing environment for https://github.com/pre-commit/pre-commit-hooks.
[INFO] Initializing environment for https://github.com/astral-sh/ruff-pre-commit.
[INFO] Installing environment for https://github.com/pre-commit/pre-commit-hooks.
[INFO] Once installed this environment will be reused.
[INFO] This may take a few minutes...
```

Ces environnements vivent dans `~/.cache/pre-commit`, réutilisés d'un passage à l'autre, et l'emplacement se déplace avec la variable `PRE_COMMIT_HOME` sur une machine où le cache est ailleurs. Pour ne pas payer l'installation au premier commit, `pre-commit install --install-hooks` installe le script et les environnements dans la même commande.

Trois autres gestes complètent l'installation, et chacun répond à un moment précis. `pre-commit install-hooks` installe les environnements sans toucher au script, ce qui convient à une machine d'intégration continue, qui n'a aucun crochet à poser. `pre-commit uninstall` retire le script de `.git/hooks/`, et c'est ce qu'on tape quand une chaîne fausse gêne le travail : le fichier de configuration reste, seul le déclencheur s'en va, et la réinstallation est immédiate. `pre-commit clean` vide le cache des dépôts et des environnements, à réserver au cas où une installation est corrompue ; `pre-commit gc` fait le ménage des seuls dépôts devenus inutiles.

> 💡 Le premier passage se paie une fois. Il révèle d'un coup la dette de forme accumulée avant la chaîne, et cette révélation mérite un commit à elle seule : un `style: passer la chaîne sur le dépôt entier` se relit ligne à ligne, se saute au besoin, et n'embrouille pas la correction fonctionnelle écrite le même jour.

Une fois les corrections appliquées et indexées, le second passage ne rend que des `Passed`, et c'est cette sortie qui sert de point de départ pour la suite.

```text
trim trailing whitespace.................................................Passed
fix end of files.........................................................Passed
check yaml...............................................................Passed
detect private key.......................................................Passed
ruff check...............................................................Passed
ruff format..............................................................Passed
```

### B. Un hook qui bloque à tort

Trois situations se ressemblent et demandent trois réponses. Le vrai défaut se corrige, sans discussion. Le faux positif s'écarte par une exception étroite, écrite dans le fichier de configuration avec sa raison. Le blocage légitime mais gênant se règle par la portée : le hook reste actif sur tout le dépôt sauf là où il n'a pas de sens, et l'exception est visible pour qui relira le fichier.

Le cas le plus déroutant est celui où le commit échoue alors que l'auteur n'a rien fait de mal. La sortie, elle, est explicite si on la lit dans l'ordre : le nom du hook, le fichier touché, la ligne `- files were modified by this hook`. Le dépôt de travail, lui, montre l'état réel, et c'est là qu'il faut regarder.

Un détail rassurant mérite d'être connu avant d'être découvert. Quand le répertoire contient d'autres modifications non indexées, pre-commit les met de côté le temps de la passe et les remet en place ensuite ; la sortie l'annonce deux fois, avec le même chemin de sauvegarde.

```text
[WARNING] Unstaged files detected.
[INFO] Stashing unstaged files to <dossier de cache>/patch...
```

```text
$ git status --short
 M app/main.py
AM notes.md
 M tests/fixtures/corps_attendu.txt
```

Le `AM` de `notes.md` dit tout : la version indexée a été ajoutée, puis le fichier a été réécrit sur le disque, si bien que les deux versions diffèrent. Rien n'est perdu, rien n'est entré dans l'historique, et la suite est un `git diff` pour lire ce que le hook a corrigé, un `git add` pour l'accepter, puis un second commit.

Réparer ne veut jamais dire désactiver. Retirer un hook du fichier commun parce qu'il gêne sur un fichier, c'est supprimer le contrôle pour tout le monde, y compris pour les fichiers où il servait.

Une exception se commente dans le fichier, sur la ligne qui la porte, avec la raison et non la constatation. `# reference comparee octet pour octet` dit à un futur relecteur pourquoi cette porte existe et ce qu'il faut vérifier avant de la fermer ; `# ne marche pas sinon` ne dit rien et sera supprimé par le premier qui n'ose pas demander.

Entre le hook qui bloque à chaque commit et le hook qu'on supprime, il existe une position intermédiaire, et c'est souvent la bonne : garder le contrôle et changer son moment. Un vérificateur de types trop lent pour le commit se déclare en `pre-push` ; il continue de passer avant que le travail ne quitte la machine, et il cesse de s'intercaler entre l'auteur et ses vingt commits de la matinée. La règle de choix reste la même que partout dans ce chapitre : on déplace le contrôle, on ne l'éteint pas.

### C. Contourner un hook, et le tracer

Deux leviers existent, et ils n'ont pas la même portée. `git commit --no-verify` saute la totalité du crochet et n'affiche rien : aucune ligne de hook, aucun verdict, le commit passe. La variable `SKIP` de pre-commit écarte des hooks nommés, séparés par des virgules, et le reste de la chaîne s'exécute.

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

Contourner se justifie dans trois cas, et trois seulement : l'outil est momentanément inutilisable, par exemple quand l'environnement d'un hook ne peut pas être récupéré ; on intervient en urgence sur une panne et le premier commit doit partir maintenant ; le fichier en cours n'a aucun sens pour le hook, comme une archive binaire. Aucun de ces trois cas ne dit que le contrôle est mauvais, ils disent seulement que le moment ne convient pas.

Ce qui rend le contournement acceptable ou non, c'est la trace qu'il laisse. Un commit écrit sans hook porte la raison dans son message, ou dans la proposition de modification qui l'accompagne, et la passe complète est rattrapée avant le push par `pre-commit run --all-files`. Sans cette trace, la personne suivante voit un historique qui contient exactement ce que la chaîne interdit, sans savoir pourquoi, et la première conclusion sera que la chaîne ne sert à rien.

```text
interruption: livrer le correctif de capacite avant la revue

La chaine de hooks n'a pas pu etre installee sur le poste de permanence,
l'environnement du lint reste introuvable. Passe complete relancee avant
le push, et le point est note dans la proposition de modification.
```

Le message dit trois choses, et c'est ce qu'on attend de lui : ce qui n'a pas été vérifié, pourquoi, et quand la vérification sera rattrapée. Un message qui se contente de constater que le hook a été sauté ne laisse aucune prise à la personne qui relira dans trois mois.

Deux pratiques ferment la porte pour de bon : la variable `SKIP` posée dans le profil du shell, qui rend un hook silencieusement inactif sur toutes les commandes de la journée ; et le retrait d'un hook du fichier commun sans ligne d'explication, qui prive un futur lecteur du motif. Dans les deux cas, ce n'est pas le hook qui est en cause, c'est la mémoire de celui qui l'a installé.

Ce qui remplace cette mémoire est une phrase dans la documentation du projet, du genre : un commit sans hook se justifie dans son message, et la passe complète est relancée avant le push. Une convention écrite se discute, s'amende et se transmet ; une convention tacite se perd au premier changement d'équipe, et ce qui reste est un historique incohérent dont personne ne connaît la cause.

<a id="04-exercices"></a>

## Exercices

### Exercice 9 - Écrire la configuration du socle

Le dépôt de réservation n'a aucun hook. Il a un dossier `app/`, un dossier `tests/`, un `requirements-dev.txt` qui contient pytest et httpx, et la configuration de Ruff écrite au chapitre précédent.

1. écrivez un `.pre-commit-config.yaml` de trois hooks au moins, dont `ruff-check` avec `--fix` et `ruff-format`, en épinglant chaque `rev` ;
2. installez le hook, lancez une passe sur tout le dépôt, et relevez quels hooks passent et lesquels échouent ;
3. ajoutez un fichier qui contient une ligne terminée par deux espaces et pas de retour à la ligne final, indexez-le, puis tentez un commit : notez ce que Git répond, ce que contient le répertoire de travail après l'échec, et l'état que rend `git status --short` ;
4. terminez ce commit ;
5. dites ce qu'un collègue doit taper après un clone, et ce qui se passe s'il ne le fait pas.

<details>
<summary>Corrigé - Exercice 9</summary>

**1. La configuration.** Deux dépôts suffisent pour ces quatre hooks, et les revs sont celles du cours.

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: end-of-file-fixer
      - id: trailing-whitespace
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.17.6
    hooks:
      - id: ruff-check
        args: [--fix]
      - id: ruff-format
```

Les quatre hooks de ce fichier comptent pour trois familles : deux correcteurs de forme, un lint, un formateur. Ajouter `check-yaml` et `detect-private-key` ne coûte rien en durée et se justifie dès que le dépôt contient des fichiers YAML et des clés qui n'ont rien à faire dans un dépôt.

**2. L'installation et la première passe.** Les deux commandes, puis leur sortie. Le nombre de fichiers corrigés dépend du dépôt, la forme des lignes non.

```text
$ pre-commit install
pre-commit installed at .git/hooks/pre-commit

$ pre-commit run --all-files
trim trailing whitespace.................................................Failed
- hook id: trailing-whitespace
- exit code: 1
- files were modified by this hook

Fixing app/main.py

fix end of files.........................................................Passed
ruff check...............................................................Failed
- hook id: ruff-check
- files were modified by this hook

Found 2 errors (2 fixed, 0 remaining).

ruff format..............................................................Passed
```

Un hook qui échoue sans rien réécrire signale un défaut à corriger à la main, comme `ruff-check` quand une règle n'est pas corrigeable automatiquement. Un hook qui échoue en réécrivant a déjà fait le travail et attend un `git add`. Un hook qui affiche `Skipped` avec la mention `(no files to check)` n'a rien à examiner dans ce commit : ce n'est ni un succès ni un échec, et c'est ce que rend `check-yaml` sur un commit qui ne touche aucun fichier YAML.

**3. Le commit bloqué.** L'échec est immédiat, et le message attendu de Git n'apparaît pas : le crochet sort en erreur avant, et pre-commit affiche son propre rapport.

```text
trim trailing whitespace.................................................Failed
- hook id: trailing-whitespace
- exit code: 1
- files were modified by this hook

Fixing notes.md
```

Dans le répertoire de travail, le fichier est corrigé ; dans l'index, il ne l'est pas. `git status --short` rend `AM notes.md`, où le `A` rappelle l'ajout déjà indexé et le `M` la modification postérieure du hook. Le commit attend donc deux gestes, pas un réglage.

**4. Terminer.** `git add notes.md` puis le même `git commit` ; la seconde passe rend des `Passed` et le commit aboutit. Rien n'a été contourné, rien n'a été perdu.

**5. Après un clone.** Le collègue doit taper `pip install -r requirements-dev.txt`, puisque pre-commit y figure, puis `pre-commit install`. S'il ne le fait pas, son dépôt n'a aucun crochet : ses commits passeront sans contrôle, et `git status` ne dira rien, puisque `.git/hooks/` ne fait pas partie du suivi de version. La mention de la commande dans le Readme du projet est ce qui rend cette étape collective plutôt que personnelle.

</details>

### Exercice 10 - Le hook qui bloque à tort

La suite de tests compare octet pour octet le corps rendu par une route avec un fichier de référence, `tests/fixtures/corps_attendu.txt`. Ce fichier se termine par une espace et n'a pas de retour à la ligne final, et c'est volontaire : c'est exactement ce que la route rend, et le test est vert.

La chaîne installée couvre la totalité du dépôt : deux correcteurs de forme, un lint avec `--fix` et un formateur. Au premier commit qui touche ce fichier, deux hooks le réécrivent, le test devient rouge, et le commit échoue.

1. nommez les deux hooks responsables et dites ce que chacun a changé ;
2. écrivez la modification de configuration qui garde le contrôle sur tout le dépôt sauf sur ce dossier, et dites à quel niveau l'exclusion se pose ;
3. expliquez pourquoi `git commit --no-verify` n'est pas la réponse ici, et ce qu'il coûterait au commit suivant ;
4. donnez l'expression qui épargne `tests/fixtures/` à la racine du dépôt sans épargner `app/tests/fixtures/` ;
5. dites ce que vous feriez si trois dossiers sans rapport avaient besoin de la même exemption.

<details>
<summary>Corrigé - Exercice 10</summary>

**1. Les deux hooks.** `trailing-whitespace` a retiré l'espace finale, `end-of-file-fixer` a ajouté le retour à la ligne manquant. Aucun des deux n'a mal travaillé : ils appliquent leur règle, et cette règle est fausse pour un fichier de référence dont le contenu exact est la donnée.

**2. L'exclusion, au niveau du hook.** Chaque hook concerné reçoit son `exclude`, ce qui laisse les autres actifs sur le dossier.

```yaml
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v6.0.0
    hooks:
      - id: trailing-whitespace
        exclude: ^tests/fixtures/  # reference comparee octet pour octet
      - id: end-of-file-fixer
        exclude: ^tests/fixtures/
```

Un `exclude` placé dans un hook ne vaut que pour ce hook ; un `exclude` placé à la racine du fichier vaudrait pour tous les dépôts déclarés, y compris pour Ruff, qui n'a rien à voir avec la question. C'est la portée étroite qui rend l'exception lisible : elle dit précisément ce qu'elle protège.

**3. Le contournement.** `--no-verify` ne saute pas deux hooks, il saute le crochet entier : le commit passerait avec le fichier de référence intact, mais aussi avec tout ce que les quatre autres hooks auraient signalé. Le coût n'est pas à ce commit, il est au suivant : le geste est le même dans les deux cas, et il s'installe comme réflexe. L'exception de configuration, elle, se paie une fois et se relit.

**4. L'expression ancrée.** `^tests/fixtures/`. Le motif est cherché n'importe où dans le chemin, donc `tests/fixtures/` sans `^` épargnerait aussi `app/tests/fixtures/` ; le `^` fixe le début du chemin, c'est-à-dire la racine du dépôt. La même logique vaut pour `files`, qui restreint au lieu d'exclure.

**5. Plusieurs dossiers.** Une alternative suffit tant qu'elle reste courte : `^(tests/fixtures|donnees/exemples)/`. Au-delà de deux ou trois entrées, la question change de nature : si beaucoup de fichiers ont besoin d'échapper au même hook, c'est la règle qui est mal placée, ou la nature de ces fichiers qui doit être revue. Un fichier de référence à octets exacts est une exception légitime ; une collection de fichiers mal terminés est un défaut qu'on préfère ne pas voir.

Une variante évite l'exception : faire comparer au test le corps normalisé, espaces de fin retirées et retour à la ligne final ignoré. Elle convient quand l'exactitude des octets n'est pas ce que le test cherche à prouver, et elle rend le dossier ordinaire. L'exception de configuration reste préférable quand les octets sont précisément l'objet du test.

</details>

---

[← Chapitre précédent](03-lint-format.md) · [Sommaire](Readme.md) · [Chapitre suivant →](05-github-actions-ci.md)
