[← Chapitre précédent](11-TP-03-industrialisation.md) · [Sommaire](Readme.md)

# A - Glossaire et ressources

> **Nature :** annexe de référence · **Usage :** tout au long du cours

Les termes sont définis ici dans le sens que leur donne ce module. Le chapitre
entre parenthèses est celui qui les travaille.

## Glossaire

- **Alerte** : règle qui décide de réveiller quelqu'un à partir d'une mesure, et qui se juge sur ce qu'elle fait faire. Elle porte sur un symptôme subi par l'usager, jamais sur la cause supposée, et n'existe pas sans destinataire. *(chapitre 10)*
- **Annotation de type** : information de type posée sur une variable, un paramètre ou un retour, que l'interpréteur range dans `__annotations__` sans rien convertir ni refuser. C'est un engagement pris par celui qui écrit, que seul un vérificateur relit. *(chapitre 02)*
- **API** (Application Programming Interface) : contrat par lequel un programme en appelle un autre, fait d'adresses, de formes de requête et de réponses attendues. Une route, son corps et son code de retour en forment l'unité, et ce qui n'est pas écrit au contrat n'existe pas pour l'appelant. C'est elle que le module finit par mesurer, une fois qu'elle est en ligne. *(chapitre 10)*
- **Artefact** : fichier ou dossier qu'une exécution de workflow produit et conserve hors du runner, avec son nom, son chemin et sa durée de rétention. Le rapport de couverture en est l'exemple du module : c'est la seule trace chiffrée que l'exécution laisse. *(chapitre 05)*
- **Cache de dépendances** : réutilisation, d'une exécution à l'autre, des paquets déjà téléchargés, dont la clé se calcule sur le contenu des fichiers de dépendances nommés. Une clé qui n'en nomme qu'un restaure un environnement périmé dès que l'autre change. *(chapitre 05)*
- **Commit conventionnel** : message de commit dont la première ligne suit la forme type, portée facultative entre parenthèses, deux-points, description, publiée sous le nom de Conventional Commits 1.0.0. La convention relie le message au numéro de version : `fix` vaut un correctif, `feat` une mineure, une rupture une majeure. *(chapitre 01)*
- **Compose** (*docker compose*) : fichier `compose.yaml` qui écrit une fois, et versionne, la commande de lancement d'un service : image et étiquette, variables, port, volume, sonde et politique de redémarrage. Il rend le retour arrière réglable d'une ligne, par la variable qui porte l'étiquette. *(chapitre 07)*
- **Déclencheur** : clé `on` d'un workflow, qui liste les événements qui le lancent (`push`, `pull_request`, `workflow_dispatch`) et leurs filtres de branches ou de chemins. C'est elle qui décide de tout le reste, y compris du moment où le verdict est rendu. *(chapitre 05)*
- **Dette technique** : raccourci pris aujourd'hui qui fait gagner du temps maintenant et en coûtera davantage plus tard, comme un emprunt. Une dette qui ne dit ni son taux ni son échéance n'en est pas une : elle s'écrit dans le message de commit ou dans un commentaire daté, avec la condition de remboursement. *(chapitre 01)*
- **Donnée personnelle** : donnée qui désigne une personne, au sens du RGPD (Règlement général sur la protection des données) : un nom, une adresse électronique, un numéro de téléphone, une adresse IP (Internet Protocol). Un journal en manipule en permanence sans que personne ne l'ait décidé, d'où la règle de n'écrire que ce qui répond à une question posée. *(chapitre 08)*
- **Étape** (*step*) : commande ou action d'un job, exécutée dans l'ordre, sur le disque partagé du job. La première qui rend un code de sortie non nul arrête le job. *(chapitre 05)*
- **Étiquette d'image** (*tag*) : nom sous lequel une image est publiée dans un registre. Trois suffisent : l'empreinte du commit, qui ne mente jamais ; la version, qui nomme une livraison décidée ; `latest`, qui pointe ailleurs à chaque publication. *(chapitre 06)*
- **Exception de règle** : silence accordé à une règle de lint sur un périmètre nommé, de la ligne au fichier entier en passant par la configuration. Elle ne vaut que si elle porte sa raison et sa portée, et se mesure en la retirant pour voir ce qui sort. *(chapitre 03)*
- **Famille de règles** : groupe de règles de lint rassemblées par provenance, que désigne la lettre initiale de leur code : `F` pour Pyflakes, `E` et `W` pour pycodestyle, `I` pour isort, `UP` pour pyupgrade, `B` pour flake8-bugbear, `D` pour les docstrings, `S` pour flake8-bandit. La lettre dit d'où la règle vient, jamais sa gravité. *(chapitre 03)*
- **Formateur de code** : outil qui réécrit le fichier selon une forme fixe et ne rend rien quand tout va bien (`ruff format`). Il supprime une discussion, pas un défaut : il ne rend pas le code juste, il rend les différences lisibles. *(chapitre 03)*
- **Healthcheck** : bloc qui déclare un contrôle de santé exécuté dans le conteneur, avec son intervalle, son délai d'attente, son nombre d'essais et sa fenêtre de démarrage. Cette fenêtre accorde à la première exécution, celle qui crée la base, un temps dont les échecs ne comptent pas dans le quota. *(chapitre 07)*
- **Hook de commit** : programme que Git exécute juste avant qu'un commit ne soit créé ; si son code de sortie diffère de zéro, le commit n'a pas lieu. Il filtre les oublis, il n'arrête pas quelqu'un de décidé, que `git commit --no-verify` dispense de le lancer. *(chapitre 04)*
- **HTTP** (HyperText Transfer Protocol) : protocole d'échange entre un client et un serveur, dont une requête porte une méthode, une adresse et des en-têtes, et dont une réponse porte un code à trois chiffres. C'est ce code que lit une sonde : 200 pour un service prêt, 503 pour un service qui ne l'est pas, et la nuance entre les deux familles décide de ce qu'on fait de l'instance. *(chapitre 09)*
- **Identifiant de corrélation** (*request id*) : valeur générée ou reprise de l'appelant, portée par toutes les lignes d'une même requête, qui permet de relire un incident comme une histoire au lieu d'une liste. Repris d'un en-tête, il se contrôle en longueur et en jeu de caractères avant d'être écrit. *(chapitre 08)*
- **Image multi-stage** : image construite en plusieurs étages dont seul le dernier est livré, le premier servant à installer et disparaissant ensuite. Le virtualenv construit dans un étage est copié tel quel dans l'autre, à condition que les deux partagent la même image de base et le même chemin absolu. *(chapitre 07)*
- **Intégration continue** (CI, *continuous integration*) : exécution automatique des contrôles à chaque proposition de modification, pour que le verdict appartienne à la machine et non à celui qui a écrit le code. *(chapitre 05)*
- **Job** : ensemble d'étapes exécutées sur une machine, avec un statut pour l'ensemble. Deux jobs sans `needs` partent en parallèle, chacun sur sa machine, et ne partagent rien. *(chapitre 05)*
- **Journal structuré** : journal dont chaque ligne est un objet à champs nommés, rendu en JSON (JavaScript Object Notation), une ligne par événement. Il se compte et se filtre par valeur, là où une ligne de texte libre se relit seulement. *(chapitre 08)*
- **Journalisation** : écriture des lignes qu'un service laisse pour répondre, plus tard, à une question posée par quelqu'un qui n'était pas là. Trois natures de lignes en découlent : le log d'accès, le log applicatif et l'événement de sécurité. *(chapitre 08)*
- **Lint** : analyse du code sans exécution, qui rend une liste de reproches et laisse les fichiers intacts (`ruff check`). Le lint signale et demande une décision, il ne réécrit pas. *(chapitre 03)*
- **Liveness** : premier verdict d'une sonde, celui qui répond à la question "le processus répond-il encore ?". Elle ne teste jamais une dépendance, qu'un redémarrage ne répare pas, et un conteneur dont la vivacité échoue est remplacé par ce qui l'héberge. *(chapitre 09)*
- **Livraison continue** (CD, *continuous delivery*) : publication automatique d'un état déjà accepté, sous forme d'image étiquetée dans un registre. Là où l'intégration répond à une question sur un changement, la livraison répond à une question sur un état, et son déclencheur est un tag, pas une branche. *(chapitre 06)*
- **Métrique** : nombre agrégé dans le temps, qui répond à la question "combien, à quelle fréquence, dans quelle proportion". Elle coûte un volume fixe par série, se garde des mois, et ne raconte aucune requête en particulier. *(chapitre 10)*
- **Middleware** : fonction enregistrée sur l'application, hors du routage, qui reçoit la requête avant le routage et la réponse avant qu'elle ne reparte. Il vaut pour toutes les routes, y compris celles qu'on n'a pas écrites, et s'ajoute en dernier pour voir aussi ce qui est refusé. *(chapitre 08)*
- **Migration** : évolution du schéma décrite dans un script versionné, qui fait passer une base existante d'un état à un autre : ajout d'une colonne, changement de type, déplacement d'une contrainte. Elle se distingue de la création initiale du schéma, qui part d'une base vide, et son numéro se lit dans l'en-tête du fichier SQLite par `PRAGMA user_version`, un entier que rien n'utilise par défaut. *(chapitre 07)*
- **Modèle RED** : trois mesures qui suffisent à décrire ce qu'un service rend, à savoir le débit (Rate), les erreurs (Errors) et la distribution des durées (Duration). Il vient des quatre signaux dorés de Google, dont il retire la saturation, et son angle mort est réel : une lenteur d'origine matérielle ne s'y voit pas directement. *(chapitre 10)*
- **Pré-commit** : cadre qui écrit le script du hook et lui fait exécuter la liste de contrôles déclarée dans `.pre-commit-config.yaml`, sur le contenu indexé seulement. Il ne garantit rien pour un collègue qui clone sans lancer `pre-commit install`, puisque `.git/hooks/` n'est pas versionné. *(chapitre 04)*
- **Qualité logicielle** : jugement porté sur un logiciel, que ce module sépare en deux objets : la qualité du code, c'est-à-dire sa forme, son comportement et le coût du prochain changement, et la qualité du service rendu une fois en ligne, c'est-à-dire sa disponibilité, sa latence et ses erreurs. *(chapitre 01)*
- **Readiness** : second verdict d'une sonde, celui qui répond à la question "peut-on m'envoyer des requêtes ?". Son échec ne tue pas le processus, il le retire de la liste de ceux qui reçoivent le trafic, et son verdict est donc réversible. *(chapitre 09)*
- **Registre d'images** : service qui conserve les images étiquetées et d'où on les tire ; celui du module est le registre de conteneurs de GitHub, `ghcr.io`, où `GITHUB_TOKEN` fournit déjà le droit d'écrire, limité au dépôt et expirant avec le job. Un nom de paquet contenant une majuscule y fait échouer la publication. *(chapitre 06)*
- **Retour arrière** (*rollback*) : remise en service de l'image précédente, déjà présente dans le registre et qu'il suffit de tirer, plutôt que d'un commit reconstruit. Il ne répare ni les données écrites sous la version fautive, ni une incompatibilité de schéma, ni le défaut lui-même : c'est un arrêt de la dégradation. *(chapitre 07)*
- **Revue de code** : moment court où quelqu'un qui n'a pas écrit le changement essaie de le casser avant les utilisateurs. Sa valeur tient à l'ordre des questions posées, pas à sa durée, et une revue qui ne rend que des remarques de forme n'a pas trouvé de défaut : elle n'en a pas cherché. *(chapitre 01)*
- **Runner** : machine sur laquelle un job s'exécute, neuve à chaque exécution et sans rien qui survive d'une exécution à l'autre. C'est de sa disponibilité que dépend le temps d'attente avant qu'un job ne démarre. *(chapitre 05)*
- **Secret** : valeur déclarée dans les réglages du dépôt, de l'organisation ou d'un environnement, appelée par `${{ secrets.NOM }}` et masquée dans les journaux. Ce masquage n'est pas garanti, et le secret n'est disponible que si le workflow le nomme. *(chapitre 05)*
- **Seuil** : valeur au-delà de laquelle une règle d'alerte se déclenche, choisie pour ce qu'elle fait faire et non pour sa rondeur. Un seuil défendable dit sur quoi il porte, sur quelle fenêtre il se mesure et pendant combien de temps la condition doit tenir. *(chapitre 10)*
- **Sonde** : route qui répond à une question sur l'état du service, lue par une machine et jamais affichée à un usager. C'est un contrat avant d'être du code : un chemin, un code de retour, un corps et une durée au-delà de laquelle la réponse ne vaut plus rien ; elle n'écrit rien et ne lève jamais. *(chapitre 09)*
- **Sonde de disponibilité** : la route `/health/ready`, qui peut interroger la base en lecture seule et rend 200 ou 503. Elle décrit l'état que le vocabulaire courant oublie, vivant mais pas prêt, et son échec retire l'instance du trafic au lieu de la tuer. *(chapitre 09)*
- **Typage progressif** : adoption du typage par étapes, réglée par deux décisions prises une fois : un périmètre qui progresse dans l'ordre de la valeur du code, et une configuration dont le défaut protège le code neuf. Le code non converti garde une exception nommée, qui porte sa raison et ce qui la fera disparaître. *(chapitre 02)*
- **Typage statique** : fait de décrire les types dans le code et de les faire vérifier avant exécution, par un programme séparé qui lit le source sans le lancer. Python étant à typage dynamique, le type y appartient à la valeur au moment de l'exécution : le typage statique s'y ajoute par les annotations et le vérificateur. *(chapitre 02)*
- **Variable** : valeur déclarée dans les réglages du dépôt, appelée par `${{ vars.NOM }}` et lisible par quiconque ouvre le dépôt. Une variable d'environnement, elle, se déclare dans le fichier de workflow ou dans un fichier du dépôt, par `${{ env.NOM }}` ou la clé `env`. *(chapitre 05)*
- **Vérificateur de types** : programme séparé, lancé par une commande, qui lit le code source sans l'exécuter et compare chaque usage au type déclaré. Il prouve que le programme ne se contredit pas sur le périmètre qu'on lui donne, jamais qu'il est correct : il ne sait rien de ce qui entre dans le programme. *(chapitre 02)*
- **Versionnement sémantique** (*SemVer*) : numérotation d'une livraison sur son contrat, en majeur pour un changement incompatible, mineur pour un ajout compatible et correctif pour un changement sans effet sur le contrat. L'image et l'API portent le même numéro, et une version ne se réécrit jamais. *(chapitre 07)*
- **Workflow** : fichier que la plateforme lit, ordonne, exécute et journalise, et non un script rangé dans un coin du dépôt. Trois clés le rendent exécutable : `name`, `on` et `jobs`. *(chapitre 05)*
- **YAML** (YAML Ain't Markup Language) : format d'écriture par indentation, où deux espaces de trop changent le sens et où une tabulation fait échouer la lecture. C'est la forme des fichiers de workflow et de `compose.yaml`, ce qui explique qu'une erreur d'indentation se paie d'un workflow qui ne démarre pas. *(chapitre 05)*

## Ressources officielles

Liens consultés le 10 décembre 2026.

### Intégration et livraison continues avec GitHub Actions

- <https://docs.github.com/fr/actions> - documentation générale de GitHub Actions : workflows, jobs, runners et étapes.
- <https://docs.github.com/fr/actions/reference/workflows-and-actions/workflow-syntax> - syntaxe complète du fichier de workflow, clé par clé.
- <https://docs.github.com/fr/actions/how-tos/write-workflows/choose-what-workflows-do/use-secrets> - secrets et variables : déclaration, portée, masquage dans les journaux.
- <https://docs.github.com/fr/packages/working-with-a-github-packages-registry/working-with-the-container-registry> - registre `ghcr.io` : publication, tirage, droits du jeton.

### Contrôles avant commit

- <https://pre-commit.com/> - installation, fichier `.pre-commit-config.yaml` et exécution des hooks.
- <https://pre-commit.com/hooks.html> - liste des hooks maintenus et de leur identifiant.

### Qualité du code Python

- <https://docs.astral.sh/ruff/> - présentation, configuration et intégration de Ruff.
- <https://docs.astral.sh/ruff/rules/> - catalogue des règles, avec leur code et leur famille.
- <https://docs.astral.sh/ruff/formatter/> - formateur, ce qu'il réécrit et ce qu'il laisse tranquille.
- <https://mypy.readthedocs.io/en/stable/> - vérificateur de types : options, configuration stricte et exceptions par paquet.
- <https://docs.pytest.org/en/stable/> - écrire et organiser les tests, que le workflow appelle.
- <https://pytest-cov.readthedocs.io/en/latest/> - rapport de couverture, produit en artefact par l'étape de test.

### Conteneurs et exécution locale

- <https://docs.docker.com/reference/dockerfile/> - référence du `Dockerfile` : étages, utilisateur, `HEALTHCHECK`, port exposé.
- <https://docs.docker.com/reference/compose-file/> - référence du fichier `compose.yaml` : services, `healthcheck`, volumes, `depends_on`.
- <https://docs.docker.com/compose/> - commandes de Docker Compose, dont `up --wait` et `down`.

### Schéma et données

- <https://sqlite.org/lang_altertable.html> - `ALTER TABLE` en SQLite : ce qu'elle accepte et ce qu'elle refuse.
- <https://sqlite.org/pragma.html> - `PRAGMA`, dont `user_version`, le numéro de schéma inscrit dans l'en-tête du fichier.

### Historique et versions

- <https://www.conventionalcommits.org/fr/v1.0.0/> - spécification des commits conventionnels : types, portée, ruptures.
- <https://semver.org/lang/fr/> - versionnage sémantique : majeur, mineur, correctif.

### Métriques et alertes

- <https://prometheus.io/docs/concepts/metric_types/> - compteur, jauge, histogramme et résumé.
- <https://prometheus.io/docs/practices/alerting/> - ce sur quoi alerter : symptôme, seuil, durée.
- <https://grafana.com/blog/the-red-method-how-to-instrument-your-services/> - présentation du modèle RED par Tom Wilkie.

---

[← Chapitre précédent](11-TP-03-industrialisation.md) · [Sommaire](Readme.md)
