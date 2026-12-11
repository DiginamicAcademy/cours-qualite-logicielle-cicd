# Syllabus

## Qualité logicielle, CI/CD et monitoring

### Fiche signalétique

| Rubrique | Contenu |
| --- | --- |
| Intitulé | Qualité logicielle, CI/CD et monitoring |
| Titre visé | Titre professionnel (TP) Concepteur développeur d'applications (RNCP37873), niveau 6, délivré par le ministère du Travail et des Solidarités |
| Blocs travaillés | RNCP37873BC01 - Développer une application sécurisée ; RNCP37873BC03 - Préparer le déploiement d'une application sécurisée. Aucun bloc optionnel n'est visé. |
| Durée | 3 jours, soit 21 heures |
| Modalité | Mixte : la formation peut se dérouler en présentiel, en distanciel ou combiner les deux |
| Encadrement | Formateur ou formatrice, en présentiel ou à distance |

### Public visé

Le module s'adresse aux apprenants du parcours API Python qui préparent le titre professionnel Concepteur développeur d'applications (RNCP37873, niveau 6). Aucun bloc optionnel n'est visé.

### Prérequis

Le module suppose les acquis des modules Python pour les API et Tests logiciels avec Python, ou un niveau équivalent. L'apprenant doit savoir :

- écrire une API REST avec FastAPI ;
- la brancher sur une base SQLite avec SQLModel ;
- disposer d'une suite de tests pytest qui passe ;
- utiliser Python 3.12 ou une version plus récente ;
- disposer d'un compte GitHub, un dépôt public suffisant pour les pipelines.

Docker est facultatif : les chapitres 07 et 09 s'en servent pour construire et lancer l'image, et chacun indique comment poursuivre sans lui.

Le module ne part pas d'un projet neuf : chaque apprenant industrialise le dépôt de l'API de réservation construit dans les journées précédentes. Ce socle comporte deux ressources, salle et reservation, et six routes sans préfixe.

### Objectifs pédagogiques

À l'issue du module, l'apprenant est capable de :

1. distinguer une préférence de style, une convention d'équipe et un défaut vérifiable, et conduire une revue de code qui vérifie quelque chose ;
2. typer progressivement une base de code existante, sans la réécrire, et lire ce qu'un vérificateur de types refuse ;
3. outiller un dépôt de contrôles reproductibles, du hook de commit au pipeline ;
4. automatiser l'intégration et la livraison, du test au registre d'images, avec une procédure de retour arrière ;
5. exploiter l'application : journal structuré corrélé, sondes de vivacité et de disponibilité, métrique qui déclenche une alerte utile.

### Contribution au bloc

Le module travaille les compétences suivantes du référentiel RNCP37873.

| Bloc | Compétence |
| --- | --- |
| RNCP37873BC01 - Développer une application sécurisée | Installer et configurer son environnement de travail en fonction du projet. |
| RNCP37873BC03 - Préparer le déploiement d'une application sécurisée | Préparer et documenter le déploiement d'une application. |
| RNCP37873BC03 - Préparer le déploiement d'une application sécurisée | Contribuer à la mise en production dans une démarche DevOps. |

Les objectifs 2 et 3 installent et configurent les contrôles locaux, du vérificateur de types au hook de commit, et nourrissent la compétence d'installation et de configuration de l'environnement de travail. L'objectif 4 couvre la livraison et la préparation du déploiement, de l'image publiée à la procédure de retour arrière documentée. Les objectifs 3, 4 et 5 nourrissent la contribution à la mise en production dans une démarche DevOps, du pipeline à l'observation du service. L'objectif 1 fournit le jugement qui guide la revue et les commits, en appui des trois compétences.

### Programme minuté

Le module se déroule sur trois journées de 7 heures, de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30.

#### Journée 1 : qualité et contrôles locaux

| Horaire | Phase | Contenu |
| --- | --- | --- |
| 9h00 - 9h15 | Accueil | Présentation du module, du dépôt fil conducteur et des objectifs. |
| 9h15 - 10h30 | Chapitre 01 - Qualité de code, dette et revue | Préférence, convention et défaut ; coût d'une dette technique ; quatre indicateurs ; revue en cinq questions ; commits conventionnels. Exercices 1 et 2. |
| 10h30 - 10h45 | Pause | Sans activité pédagogique. |
| 10h45 - 12h30 | Chapitre 02 - Typage statique avec Python | Annotation et vérificateur ; signatures, collections et types précis ; lecture d'un message ; typage progressif. Exercices 3 à 5. |
| 12h30 - 13h30 | Déjeuner | Pause déjeuner. |
| 13h30 - 14h45 | Chapitre 03 - Lint et formatage avec Ruff | Lint et format ; familles de règles ; configuration dans pyproject.toml ; traitement d'une alerte. Exercices 6 à 8. |
| 14h45 - 15h00 | Pause | Sans activité pédagogique. |
| 15h00 - 16h15 | Chapitre 04 - pre-commit et contrôles avant commit | Hook de commit ; fichier de configuration ; épinglage ; installer, réparer, contourner. Exercices 9 et 10. |
| 16h15 - 17h00 | TP-03, jalon 1 | Contrôles locaux : typage, lint, format et hook de commit sur le dépôt de réservation. |

#### Journée 2 : intégration et livraison continues

| Horaire | Phase | Contenu |
| --- | --- | --- |
| 9h00 - 9h15 | Rappel | Retour sur le jalon 1 et objectifs de la journée. |
| 9h15 - 10h45 | Chapitre 05 - Premier pipeline GitHub Actions : intégration continue | Anatomie d'un fichier de pipeline ; déclencheurs ; style, types et tests ; artefacts ; secrets ; cache ; lecture d'un échec. |
| 10h45 - 11h00 | Pause | Sans activité pédagogique. |
| 11h00 - 12h30 | Chapitre 05, exercices | Exercices 11 à 13 : lire un pipeline, classer trois échecs, ajouter typage et lint. |
| 12h30 - 13h30 | Déjeuner | Pause déjeuner. |
| 13h30 - 14h45 | Chapitre 06 - Second pipeline GitHub Actions : build et préparation du déploiement | Deux pipelines ; connexion à un registre ; trois étiquettes ; livraison sur un tag ; environnements ; reproductibilité. Exercices 14 et 15. |
| 14h45 - 15h00 | Pause | Sans activité pédagogique. |
| 15h00 - 16h15 | Chapitre 07 - Construire, versionner, préparer le déploiement et revenir arrière | Image à deux étages ; utilisateur non privilégié ; fichier de composition ; migration ; procédure de retour arrière. Exercices 16 à 18. |
| 16h15 - 17h00 | TP-03, jalon 2 | Deux pipelines : intégration avec artefact de couverture et livraison d'une image étiquetée. |

#### Journée 3 : exploitation et bilan

| Horaire | Phase | Contenu |
| --- | --- | --- |
| 9h00 - 9h15 | Rappel | Retour sur le jalon 2 et objectifs de la journée. |
| 9h15 - 10h30 | Chapitre 08 - Journalisation par middleware | Journal structuré ; middleware de mesure ; corrélation ; fuites de secrets et de données personnelles. Exercices 19 à 21. |
| 10h30 - 10h45 | Pause | Sans activité pédagogique. |
| 10h45 - 12h00 | Chapitre 09 - Healthchecks et disponibilité | Vivacité et disponibilité ; deux routes de sonde ; branchement sur Docker et le fichier de composition. |
| 12h00 - 12h30 | Chapitre 09, exercices | Exercices 22 et 23 : les deux sondes, et le cas d'un service vivant mais pas prêt. |
| 12h30 - 13h30 | Déjeuner | Pause déjeuner. |
| 13h30 - 14h45 | Chapitre 10 - Métriques et alerting : perspectives | Modèle RED ; types de métriques ; format Prometheus ; cardinalité ; règle d'alerte ; tableau de bord. Exercice 24. |
| 14h45 - 15h00 | Pause | Sans activité pédagogique. |
| 15h00 - 16h00 | TP-03, jalon 3 | Exploitation : journal, sondes, fichier de composition, preuves et note de fin de module. |
| 16h00 - 16h15 | Restitution | Présentation des dépôts et des preuves. |
| 16h15 - 16h45 | QCM formatif | 15 questions sur les chapitres 01 à 10, avec correction commentée et temps non limité. |
| 16h45 - 17h00 | Bilan | Synthèse des objectifs et suites du parcours. |

### Méthodes pédagogiques

- Chaque chapitre part d'un problème du dépôt de réservation, en expose les notions, puis fait écrire ou configurer la réponse.
- Les exercices sont traités en séance et corrigés ; les corrigés détaillés figurent dans le support. Les exercices non traités servent de prolongement en autonomie.
- Le TP-03 sert de fil conducteur : trois jalons, un par journée, sur le même dépôt. Le jalon 3 ne commence pas avant que le jalon 2 ne soit vert.
- La revue de code et les commits conventionnels sont pratiqués dès la première journée.
- Le QCM formatif clôt le module et donne lieu à une correction commentée.
- Le formateur ou la formatrice anime la formation en présentiel ou à distance, selon la modalité retenue.

### Moyens

- Un poste de travail par apprenant, avec Python 3.12 ou une version plus récente.
- Un compte GitHub ; un dépôt public suffit pour les pipelines.
- Docker, facultatif, pour les chapitres 07 et 09.
- Le dépôt de l'API de réservation et sa suite de tests pytest.
- Les dix chapitres, le TP-03, son corrigé, le glossaire et les diapositives du module.
- Un outil d'évaluation en ligne / LMS pour le QCM formatif.
- Une organisation adaptée à la modalité retenue : la formation peut se dérouler en présentiel, en distanciel ou en mode mixte.
- Un formateur ou une formatrice, en présentiel ou à distance, selon la modalité retenue.

### Modalités d'évaluation

L'évaluation du module est formative. Elle ne donne pas lieu à une note au bulletin.

#### QCM formatif

Le QCM comporte 15 questions, dont 12 à choix unique et 3 à réponses multiples, réparties en trois catégories : qualité et contrôles locaux, intégration et livraison continues, observabilité. Il porte sur les chapitres 01 à 10. Une seule tentative est proposée, le temps n'est pas limité et aucune note minimale n'est exigée. La correction commentée est affichée après la tentative. Le QCM se passe dans l'outil d'évaluation en ligne / LMS.

#### TP-03

Le TP-03 ne donne pas lieu à une note. Il est relu sur les trois jalons : les contrôles locaux, les deux pipelines, puis l'exploitation du service. La relecture porte sur les preuves attendues : sorties des commandes de contrôle, historique de commits conventionnels, exécution d'intégration avec son artefact de couverture, image publiée sous une étiquette de version, procédure de retour arrière, lignes de journal corrélées, réponses des deux sondes et fichier de composition qui lance le service. La note de fin de module doit dire ce qui a été exécuté et ce qui ne l'a pas été. Une grille d'auto-évaluation accompagne le rendu. Le corrigé du TP-03 sert de dépôt de référence et de point d'appui pour cette auto-évaluation ; il ne remplace ni les preuves ni la note de fin de module.

### Accessibilité

La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. Le support est écrit et reste lisible hors ligne ; les exemples de code sont fournis dans le dépôt de l'API de réservation. En distanciel, un poste connecté et un navigateur permettent de suivre le support, d'exécuter les commandes et de passer le QCM, avec les outils décrits dans les moyens. Les aménagements individuels sont examinés avec le formateur ou la formatrice avant le début du module.

### Ressources

Le support se compose de dix chapitres, d'un TP, de son corrigé et d'un glossaire. Pour chaque entrée, le résumé dit ce qu'elle apporte et la portée pédagogique indique les objectifs qu'elle sert.

#### 01 - Qualité de code, dette et revue

Le chapitre sépare préférence, convention et défaut, explique ce que coûte une dette technique et lit quatre indicateurs, taille, complexité, duplication et couverture, sans en conclure plus qu'ils ne disent. Il montre ensuite comment conduire une revue sur cinq questions et écrire un message de commit conventionnel.

Portée pédagogique : il porte l'objectif 1, distinguer une préférence de style, une convention d'équipe et un défaut vérifiable, et conduire une revue de code qui vérifie quelque chose. Il prépare aussi l'objectif 3, par la convention de commit qui accompagne les contrôles locaux.

#### 02 - Typage statique avec Python

Le chapitre explique ce qu'une annotation promet à l'exécution et ce qu'un vérificateur peut en déduire, comment annoter les signatures et les collections d'un module existant, comment lire un message de vérificateur et comment adopter le contrôle par périmètre.

Portée pédagogique : il porte l'objectif 2, typer progressivement une base de code existante, sans la réécrire, et lire ce qu'un vérificateur de types refuse. Il fournit la configuration que l'objectif 3 branche ensuite sur le hook de commit et le pipeline.

#### 03 - Lint et formatage avec Ruff

Le chapitre distingue ce qu'un analyseur statique signale de ce qu'un formateur réécrit, choisit les familles de règles utiles au socle de réservation, écrit la configuration dans pyproject.toml et traite une alerte sans la taire.

Portée pédagogique : il complète l'objectif 2, par le contrôle mécanique de la forme, et sert l'objectif 3, en fournissant la configuration que le hook et le pipeline rejouent.

#### 04 - pre-commit et contrôles avant commit

Le chapitre explique ce qu'un hook de commit garantit et ce qu'il ne garantit pas, comment lire et écrire le fichier de configuration de pre-commit, épingler une version, choisir ce qui reste local et réparer un hook qui bloque à tort.

Portée pédagogique : il porte l'objectif 3, outiller un dépôt de contrôles reproductibles au plus près du code. Il montre aussi la frontière entre ce qui reste sur le poste et ce qui part en intégration continue, abordé au chapitre 05.

#### 05 - Premier pipeline GitHub Actions : intégration continue

Le chapitre décrit les événements, les jobs, les étapes et le runner d'un fichier de pipeline, puis complète un pipeline de tests par le lint et la vérification des types, publie un rapport en artefact, distingue un secret d'une variable et lit un échec en nommant sa famille.

Portée pédagogique : il porte l'objectif 3, en transportant les contrôles locaux sur un serveur, et l'objectif 4, en posant la première moitié de la chaîne d'intégration et de livraison.

#### 06 - Second pipeline GitHub Actions : build et préparation du déploiement

Le chapitre sépare intégration et livraison, connecte un runner à un registre, publie une image sous trois étiquettes et déclenche la livraison sur un tag, en disant ce qu'un tag ne garantit pas.

Portée pédagogique : il porte l'objectif 4, automatiser la livraison jusqu'au registre d'images et rendre une version publiée identifiable.

#### 07 - Construire, versionner, préparer le déploiement et revenir arrière

Le chapitre écrit une image à deux étages qui ne livre que ce qui exécute, fait tourner le conteneur sous un compte non privilégié, décrit un fichier de composition à un service, prépare une migration avec sauvegarde et vérification, et borne une procédure de retour arrière.

Portée pédagogique : il porte l'objectif 4, de la construction de l'image à la procédure de retour arrière. Il fournit aussi le service exécutable que les chapitres 08 et 09 rendent observable.

#### 08 - Journalisation par middleware

Le chapitre explique ce qu'un journal doit permettre de répondre, écrit un middleware qui mesure la durée d'une requête, produit une ligne de journal structurée par événement, fait circuler un identifiant de corrélation et reconnaît une fuite de secret ou de donnée personnelle.

Portée pédagogique : il ouvre l'objectif 5, en rendant lisible ce que le service a fait d'une requête. Il relie les lignes d'une même requête, ce que les sondes du chapitre 09 ne disent pas.

#### 09 - Healthchecks et disponibilité

Le chapitre distingue vivacité et disponibilité par la question que chacune pose, écrit deux routes de sonde avec leur contrat et leurs codes, les branche sur un Dockerfile et sur un fichier de composition, et explique ce qu'une sonde ne remplace pas.

Portée pédagogique : il poursuit l'objectif 5, en distinguant un service vivant d'un service prêt à recevoir du trafic. Il relie l'exploitation au fichier de composition construit au chapitre 07.

#### 10 - Métriques et alerting : perspectives

Le chapitre situe journaux, métriques et traces, décrit le modèle RED, distingue compteur, jauge, histogramme et résumé, expose des mesures dans le format lu par Prometheus avec des étiquettes de cardinalité bornée, et écrit une règle d'alerte qui nomme un symptôme, un seuil, une durée et un destinataire.

Portée pédagogique : il ferme l'objectif 5, en passant du journal et de la sonde à la mesure chiffrée et à l'alerte utile. Il nomme aussi ce qu'il faudrait installer pour aller plus loin, sans l'installer.

#### TP-03, industrialiser et préparer l'exploitation d'une API

Le TP industrialise l'API de réservation en trois jalons : contrôles locaux, deux pipelines, puis exploitation avec journal, sondes et fichier de composition. Le rendu est le dépôt mis à jour, accompagné des preuves demandées et d'une note de fin de module qui dit ce qui a été exécuté et ce qui ne l'a pas été.

Portée pédagogique : il mobilise les objectifs 3, 4 et 5 dans un seul dépôt et vérifie qu'ils tiennent ensemble. Il réemploie l'objectif 1 pour les commits et la relecture, et l'objectif 2 pour le périmètre de typage.

#### TP-03, corrigé

Le corrigé donne des fichiers entiers pour les trois jalons, et pour chacun la phrase qui dit ce qu'il garantit et celle qui dit ce qu'il ne garantit pas. Il laisse à l'apprenant les preuves, la note de fin de module et le tag, qui racontent sa propre campagne.

Portée pédagogique : il appuie les objectifs 3, 4 et 5 en rendant explicite l'état attendu du dépôt et en montrant les limites de chaque pièce. Il fournit un point de comparaison pour l'auto-évaluation du TP-03.

#### A - Glossaire et ressources

Le glossaire définit le vocabulaire et les acronymes du module dans le sens que leur donne le cours, avec le chapitre qui les travaille ; il est suivi des ressources officielles consultées. Il sert de référence tout au long des trois journées.

Portée pédagogique : il appuie les cinq objectifs, en donnant à chaque terme la définition employée par les chapitres et le TP.

### Mise à jour

- Dernière mise à jour du syllabus : 11 décembre 2026.
- Version du cours : v0.0.5.
- Référentiel RNCP consulté le 11 décembre 2026 : https://www.francecompetences.fr/recherche/rncp/37873/
