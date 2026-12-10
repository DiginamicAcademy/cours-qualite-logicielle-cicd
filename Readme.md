<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/Logo-diginamic-color-blk.png">
    <img src="assets/Logo-diginamic-color.svg" alt="Diginamic Formation" width="358">
  </picture>
</p>

# Qualité logicielle, CI/CD et monitoring

Module de 3 jours du parcours API Python, pour le titre de Concepteur
développeur d'applications (CDA, RNCP37873).

## Objectifs

À l'issue de ce module, vous serez capable de :

- **distinguer** un défaut d'une préférence, et défendre une revue de code qui vérifie quelque chose ;
- **typer** une base de code progressivement, sans tout réécrire, et lire ce qu'un vérificateur de types refuse ;
- **outiller** un dépôt de contrôles reproductibles, du hook de commit au pipeline ;
- **automatiser** l'intégration et la livraison, du test au registre d'images, avec une procédure de retour arrière ;
- **exploiter** l'application : journal structuré corrélé, sondes de vivacité et de disponibilité, métrique qui déclenche une alerte utile.

## Sommaire

| # | Chapitre | # | Chapitre |
| --- | --- | --- | --- |
| 01 | [Qualité de code, dette et revue](01-qualite-code.md) | 07 | [Construire, versionner, préparer le déploiement et revenir arrière](07-build-deploiement.md) |
| 02 | [Typage statique avec Python](02-typage.md) | 08 | [Journalisation par middleware](08-journalisation-middleware.md) |
| 03 | [Lint et formatage avec Ruff](03-lint-format.md) | 09 | [Healthchecks et disponibilité](09-healthchecks.md) |
| 04 | [pre-commit et contrôles avant commit](04-pre-commit.md) | 10 | [Métriques et alerting : perspectives](10-metriques-alerting.md) |
| 05 | [Premier pipeline GitHub Actions : intégration continue](05-github-actions-ci.md) | A | [Glossaire et ressources](A-Glossaire-et-ressources.md) |
| 06 | [Second pipeline GitHub Actions : build et préparation du déploiement](06-github-actions-cd.md) | | |

### Et après les chapitres

|  | Support |
| --- | --- |
| 🟢 | [TP-03, industrialiser et préparer l'exploitation d'une API](11-TP-03-industrialisation.md) |

## Organisation

- Durée : 3 jours.
- Modalité : mixte (présentiel ou distanciel).
- Encadrement : formateur.
- Auteur : Robin Hotton (robinhotton).

## Prérequis

Les modules Python pour les API et Tests logiciels avec Python, ou un niveau
équivalent, sont nécessaires : savoir écrire une API REST avec FastAPI, la
brancher sur une base SQLite avec SQLModel, et disposer d'une suite de tests
pytest qui passe.

Le module ne repart pas d'un projet neuf : chacun industrialise le dépôt de l'API
de réservation construit dans les journées précédentes. Le socle tient en deux
ressources, `salle` et `reservation`, et six routes, sans préfixe.

- **Python 3.12 ou plus récent.** Les exemples du cours sont écrits pour cette version.
- **Un compte GitHub**, pour les pipelines des chapitres 05, 06 et le TP. Un dépôt
  public suffit ; les offres gratuites couvrent les minutes nécessaires.
- **Docker**, facultatif : les chapitres 07 et 09 s'en servent pour construire et
  lancer l'image, et chacun dit comment poursuivre sans lui.

## Ce que le module ne couvre pas

Ni Kubernetes, ni traçage distribué, ni installation d'une pile de journaux ou de
Prometheus et Grafana, ni déploiement vers un hébergeur distant. Ces sujets sont
nommés là où ils se situent, sans être mis en oeuvre.
