# ASGT — All Star Games Tournament

> Application mobile (iOS & Android) pour **composer et suivre** des méga-tournois de jeux vidéo, de façon modulaire et personnalisée.

---

## Présentation

Chaque année, nous organisons un **méga-tournoi** de jeux vidéo : un événement
composé de plusieurs tournois, chacun dédié à un jeu différent. Un classement
général récompense le meilleur concurrent sur l'ensemble de l'événement.

Mais aucune édition ne ressemble à la précédente : tantôt des équipes en duo,
tantôt des joueurs en solo, tantôt un championnat, tantôt un speedrun, avec des
règles qui changent. L'application ne doit donc **pas figer un seul modèle de
tournoi**. Son objectif est de permettre à l'organisateur de **construire son
méga-tournoi à partir de briques configurables**, et aux participants de suivre
et renseigner leurs résultats, les classements étant calculés automatiquement.

Le développement est piloté via un agent de code (**Claude Code**), ce qui en
fait aussi un terrain d'apprentissage de l'approche agentique.

---

## Principe directeur : la modularité

Le cœur du produit est la **composition**. Un méga-tournoi n'est pas un format
imposé, c'est un assemblage de briques que l'organisateur choisit :

**Un méga-tournoi** se compose de :
- **plusieurs tournois**, chacun configurable indépendamment ;
- une **règle de classement général** (ex. somme des places, points cumulés…).

**Chaque tournoi** se configure selon :
- le **jeu** concerné ;
- le **type de concurrent** : *joueur individuel* ou *équipe* (taille variable — duo, trio…) ;
- le **format** : championnat, speedrun, élimination directe, poules… *(extensible)* ;
- les **règles propres au format** (barème de points, départages, etc.).

> **Concept clé — le « concurrent ».** L'unité qui s'affronte est abstraite : un
> concurrent est *soit* un joueur seul, *soit* une équipe. « Solo » et « équipe »
> ne sont donc pas deux applications différentes, mais un simple réglage. Toute la
> logique (matchs, scores, classements) raisonne en « concurrents », jamais en
> « équipes » en dur.

---

## Objectifs

- **Modularité & personnalisation** *(principe directeur)* : composer librement un
  méga-tournoi à partir de briques (type de concurrent, format, règles), sans rester
  bloqué dans un modèle unique.
- **Architecture propre et évolutive** *(scalabilité)* : un cœur métier clairement
  séparé de l'interface et du stockage, pensé pour accueillir de nouveaux formats et
  de nouveaux types de concurrents sans réécriture. Un gros effort est investi dès le
  départ sur ces fondations.
- **Multi-utilisateur** : organisateurs et participants disposent chacun d'un compte.
  Les participants gèrent leur profil et peuvent saisir eux-mêmes leurs résultats.
- **Calcul automatique des classements** : par tournoi et au niveau du méga-tournoi.
- **Multi-plateforme** : iOS et Android depuis une seule base de code.
- **Qualité de code** : code lisible, logique métier critique testée (calcul des
  classements), et documenté.

---

## L'équipe

| Membre | Rôle | Responsabilités | Contact |
|---|---|---|---|
| **Jordan Lefrançois** | Product Owner & Directeur de tournoi | Sélection des jeux, définition des règles des matchs, communication, relation avec les participants. Porte la vision et le contenu de l'événement. | jordan.lefrancois5@gmail.com |
| **Axel Goré** | CTO | Conception technique, architecture, développement de l'application, pilotage de l'agent de code. | axel.gore35@gmail.com |

---

## Documentation

| Document | Contenu |
|---|---|
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Vision, périmètre de la v1 (édition 2026), versions ultérieures. |
| [`docs/TECHNICAL_DOC.md`](docs/TECHNICAL_DOC.md) | Stack technique, architecture, routes API. |
| [`docs/SCM_RULES.md`](docs/SCM_RULES.md) | Stratégie de branches, convention de commits, règles de pull request. |
| [`CLAUDE.md`](CLAUDE.md) | Instructions et conventions destinées à l'agent de code. |

> *Ces documents seront ajoutés au fur et à mesure de la conception.*
