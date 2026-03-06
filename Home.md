# Guide Pratique : Réutilisation des Données de Recherche

> **⏱️TL;DR**
> Ce guide a pour but d'accompagner les étudiants, les encadrants et les spécialistes a la **réutilisation de données de recherche existantes** pour des travaux académiques (séminaires, Bachelor, Master) de manirère pratique.
>
> Au lieu de collecter de nouvelles données lors de vos recherchers, ce guide a pour objectif de vous aider à trouver et exploiter des jeux de données déjà disponibles, tout en respectant les principes FAIR (Findable, Accessible, Interoperable, Reusable).

## Sommaire

1. [Introduction](#1-introduction)
2. [Les 4 Étapes Clés de la Réutilisation](#2-les-4-étapes-clés-de-la-réutilisation)
3. [Rôles et Responsabilités](#3-rôles-et-responsabilités)
4. [Checklist des Critères Minimaux](#4-checklist-des-critères-minimaux)
5. [Exemple Pratique & Jeu de Données (Sample)](#5--exemple-pratique--jeu-de-données-sample)

---

## 1. Introduction

La réutilisation de données de recherche consiste à exploiter des données existantes (sondages, statistiques, images, etc.) pour répondre à de nouvelles questions de recherche.

Cette démarche est fortement encouragée car elle s'inscrit dans les principes **FAIR** :

* **F**indable (Faciles à trouver)
* **A**ccessible (Accessibles)
* **I**nteroperable (Interopérables)
* **R**eusable (Réutilisables)

Cela permet en genéral de gagner du temps, d'accéder à des données difficiles à collecter soi-même. De plus cela peut permettre de faire des analyses comparatives ou de valider des résultats à partir de données indépendantes.

## 2. Les 4 Étapes Clés de la Réutilisation
Pour mener à bien un projet basé sur des données secondaires (réeutilisée), vous pouvez suivre les étapes suivantes :
![Étapes de la réutilisation](etapes-cle-reutilisation.png)

### Étape 1 : Définir la question de recherche

Il existe deux approches principales :

* **Scénario A (De la question aux données) :** Vous formulez d'abord une question de recherche, puis vous cherchez le jeu de données capable d'y répondre.
* **Scénario B (Des données à la question) :** Vous explorez des jeux de données existants et vous développez une question de recherche en fonction de ce qui est disponible.

Dans les cas réels ces deux aproaches sont souvent combinées. L'important est de rester flexible et de s'adapter à ce que vous trouvez.

### Étape 2 : Rechercher les données

La recherche de données s'apparente à une recherche bibliographique. I existe deux principaux types de données :

* **Données publiées :** Accessibles via des dépôts génériques (Zenodo, Dryad), institutionnels (BORIS, ETH Research Collection) ou des moteurs de recherche spécialisés (Google Dataset Search).
* **Données non publiées :** Issues de projets de recherche en cours ou achevés au sein de votre institution. Il faut souvent contacter directement les chercheurs ou les enseignants pour y accéder.

### Étape 3 : Évaluer la qualité des données

Toutes les données trouvées ne sont pas bonnes à prendre. Vous devez toujours analyser le jeu de données pour vérifier s'il est exploitable. Cette évaluation se fait sur trois axes :

1. **Contenu :** Les données sont-elles documentées (présence d'un *Readme* ou d'un dictionnaire de variables) ? Sont-elles brutes ou trop agrégées ?****
2. **Technique :** Avez-vous les logiciels (et les licences) nécessaires pour ouvrir et traiter ces fichiers ?
3. **Juridique :** Avez-vous le droit d'utiliser ces données ? (Vérification des licences, ex: Creative Commons, et des consentements).

### Étape 4 : Analyser, Citer et Publier

Une fois les données validées, vous pouver les analyser pour répondre à votre question de recherche. N'oubliez pas lors de votre travail de respecter les règles de citation et de publication :

* **Citation :** Les données réutilisées sont des sources scientifiques à part entière. Elles doivent figurer dans votre bibliographie avec leur DOI (Digital Object Identifier).
* **Publication :** Si vous modifiez ces données (création de données dérivées), vérifiez les conditions de la licence originale avant de les publier à votre tour.

---

## 3. Rôles et Responsabilités

Dans un projet de réutilisation de données, trois acteurs sont impliqués :

### Étudiant

* Rechercher, évaluer et analyser les données.
* Documenter le processus et justifier les choix méthodologiques.
* Citer les jeux de données utilisés selon les normes académiques (APA, etc.).

### Encadrant

* Guider la formulation de la question de recherche et adapte les exigences à la charge de travail réelle (recherche + nettoyage des données).
* Vérifier que l'étudiant dispose des compétences et des outils nécessaires.
* Aider à interpréter les licences et les consentements, notamment pour les données sensibles.

### Spécialiste (Data Steward, Bibliothécaire, etc.)

* Proposer des formations sur les stratégies de recherche dans les dépôts de données.
* Accompagner étudiants et encadrants dans l'évaluation de la qualité des données et la rédaction de plans de gestion de données (DMP).


## 4. Checklist des critères minimaux pour la réutilisation des données

La checklist suivante est un outils pratique pour aider à évaluer rapidement la pertinence et la qualité d'un jeu de données pour votre projet académique. Elle est structurée en trois catégories : Contenu, Technique et Juridique.

### Recherche de données

* [ ] **Pertinence :** La réutilisation de ce jeu de données est plus utile que la collecte de nouvelles données (gain de temps, conditions non reproductibles).
* [ ] **Originalité (Facultatif) :** L'analyse de ces données apporte une nouvelle contribution scientifique.

### Évaluation de la qualité

#### Contenu

* [ ] **Documentation :** Est ce que le jeu de donnée contient un fichier explicatif (*Readme*, *Codebook*)  pour comprendre les variables et la méthode de collecte.
* [ ] **Niveau d'agrégation :** Les données sont suffisamment non traitées (pas agrégées / calculée) pour permettre l'analyse requise par le projet.
* [ ] **Fiabilité :** La source est crédible et il n'y a pas de suspicion de manipulation.

#### Technique

* [ ] **Accessibilité :** Le jeu de données est accessible via un format standard (CSV, Excel, etc.) et peut être ouvert avec des outils accessibles (Open Source ou gratuits).
* [ ] **Compétences :** L'étudiant possède les connaissances nécessaires pour utiliser le logiciel d'analyse.
* [ ] **Infrastructure :** L'infrastructure nécessaire au stockage et au traitement des données est disponible pour le projet prévu. (espace de stockage, puissance de calcul, etc.)

#### Juridique

* [ ] **Droits d'utilisation :** Les conditions de réutilisation (licences, consentements) sont explicitement énoncées et autorisent le projet.
TODO need to see to explain licenses and consents in more detail

---

## 5. Exemple Pratique & Jeu de Données (Sample)
