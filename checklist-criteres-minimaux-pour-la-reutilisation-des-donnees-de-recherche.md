
# Liste de contrôle : Critères minimaux pour la réutilisation des données de recherche*

**Version :** V1.0

**Auteurs :** Amira Asfar, Anna Daudrich, Nicolai Hauf, Elena Šimukovič, Simon van Rekum
ZHAW Haute école spécialisée zurichoise, Finance & Services, Bibliothèque universitaire

**Date :** 29.05.2024

**DOI :** 10.5281/zenodo.13235129

**Licence :** Creative Commons Attribution 4.0 International

---

## 1. Remarques préliminaires

### 1.1 Objectif de la liste de contrôle

Cette liste de contrôle sert de guide lors du lancement d'un projet utilisant des données de recherche existantes, telles que des résultats d'enquêtes, des statistiques, des valeurs mesurées, ou des données d'images et de vidéos issues d'autres études. Cela peut être le cas pour un article scientifique ou un travail d'étudiant, par exemple. La liste de contrôle s'adresse aussi bien aux superviseurs qu'aux personnes qui réutilisent directement les données. Elle comprend des étapes générales, les critères minimaux à remplir, ainsi que des informations supplémentaires.

### 1.2 Scénarios initiaux pour la réutilisation des données

Il existe essentiellement deux scénarios pour la réutilisation des données de recherche existantes :

* *Scénario A - De la question de recherche aux données* : Initialement, une question de recherche est formulée, au moins en termes généraux. Il est ensuite déterminé quelles données sont nécessaires pour répondre à cette question.
* *Scénario B - Des données à la question de recherche* : Sur la base des ensembles de données existants, il est déterminé quelle question de recherche peut être traitée à l'aide de ces données.

En pratique, ces deux scénarios ne sont souvent pas clairement distincts. Des éléments des deux approches sont fréquemment combinés. Par exemple, une question de recherche peut d'abord être définie, puis adaptée ou même reformulée en fonction des données disponibles.

### 1.3 Sources de données possibles et stratégies de recherche

Les données publiées comme non publiées se prêtent à une réutilisation. Il existe diverses options pour rechercher des données publiées en ligne. L'aperçu suivant des stratégies de recherche potentielles sert de guide :

* *Rechercher dans les dépôts (Repositories)* : Il y a trois types de dépôts à distinguer :
  * Dépôts génériques (ex. Zenodo, Dryad),
  * Dépôts spécifiques à une discipline (ex. Ag Data Commons, DaSCH),
  * Dépôts institutionnels (ex. ETH Research Collection, portail BORIS).
  Les dépôts contiennent généralement des données collectées dans un contexte académique. Les dépôts pertinents peuvent être trouvés via le répertoire re3data.
* *Utiliser des moteurs de recherche spécialisés* : Les plateformes telles que Google Dataset Search ou BASE n'ont pas leur propre base de données. Elles renvoient aux offres de divers dépôts. Cela permet une recherche en parallèle dans plusieurs dépôts.
* *Recherche documentaire* : Dans de nombreuses publications scientifiques, vous trouverez des liens ou des références vers les ensembles de données sur lesquels se base la publication respective.
* *Consulter les autorités et les organisations* : Les autorités et organisations compétentes qui collectent des données statistiques (par exemple, l'Office fédéral de la statistique, l'Office fédéral de la sécurité alimentaire et des affaires vétérinaires, ou Reporters sans frontières) peuvent également être des sources utiles.
* *Utiliser des plateformes gérées par la communauté* : Sur des plateformes comme Kaggle ou GitHub, des data scientists et des développeurs informatiques fournissent des données et du code.

**Les données non publiées** peuvent, par exemple, provenir des sources suivantes :

* Propres projets de recherche (achevés)
* Collaborations (de recherche) : (par exemple, données fournies par des partenaires de projet tels qu'un hôpital ou un partenaire industriel)
* Contacts (de recherche) : (par exemple, collègues de recherche à l'institut ou à l'université)

---

### 2. Liste de contrôle

Un projet de réutilisation de données de recherche existantes commence généralement par deux étapes : la recherche de données et le contrôle qualité (voir sections [2.1](#21-recherche-de-données) et [2.2](#22-évaluation-de-la-qualité)). La première étape consiste à rechercher les données requises (voir section [1.3](#13-sources-de-données-possibles-et-stratégies-de-recherche)). Après une recherche de données fructueuse, la deuxième étape consiste à vérifier si l'ensemble de données trouvé est fondamentalement adapté à la réutilisation. Il ne s'agit que d'une évaluation initiale. La question de savoir si les données conviennent à l'analyse dans le cadre du projet prévu ne pourra être déterminée avec certitude qu'au cours de la réalisation du projet. Ces deux étapes — la recherche de données et le contrôle qualité — sont énumérées dans la liste de contrôle suivante. Celle-ci définit les critères minimaux à remplir ainsi que des informations complémentaires.

#### 2.1 Recherche de données

* [ ] **Les données requises sont disponibles**
* [ ] **La réutilisation des ensembles de données existants est plus judicieuse et opportune que la collecte de vos propres données dans le cadre du projet prévu.**
  
  *Remarque : C'est le cas, par exemple, si les conditions de test ne sont pas reproductibles, si la collecte de données nécessite des ressources en temps considérables, ou si l'objectif est de fournir aux étudiants des connaissances sur la réutilisation des données.*
* [ ] **Répondre à la question de recherche sur la base des données disponibles apporte une contribution scientifique originale.** *(facultatif)*
  
  *Remarque : Pour les travaux d'étudiants ou d'autres études qui ne visent pas à apporter une contribution novatrice à la recherche (par exemple, les études de réplication), le respect de ce critère est facultatif.*

---

#### 2.2 Évaluation de la qualité

**Aspects liés au contenu : Les informations disponibles sont suffisantes et crédibles concernant l'interprétabilité des données.**

* [ ] **La documentation disponible est suffisante pour comprendre et interpréter les données.**
  
  *Remarque : Les données ne sont généralement pas explicites en elles-mêmes. Pour les comprendre, des informations supplémentaires sont nécessaires, telles que des détails sur les méthodes et les instruments utilisés pour collecter les données ou des notes explicatives sur les variables. Ces informations peuvent être documentées dans les métadonnées ou dans des fichiers séparés (par exemple, un fichier README ou un livre de codes). Si la documentation est manquante ou insuffisante, il est conseillé de contacter les auteurs des données pour obtenir des éclaircissements supplémentaires.*
* [ ] **Les données n'ont été traitées et agrégées que dans la mesure nécessaire pour qu'elles soient interprétées selon les exigences du projet prévu.**
  
  *Remarque : Pour répondre à la question de recherche pertinente, l'accès aux données brutes est souvent nécessaire. Les informations contenues dans les ensembles de données traités (par exemple, en raison de l'anonymisation des données brutes) sont souvent insuffisantes. Dans de tels cas, il est conseillé de contacter les auteurs des données et de demander l'accès aux données brutes ou moins agrégées.*
* [ ] **La crédibilité et la fiabilité des données sont assurées.**
  
  *Remarque : Lors de la réutilisation de données, il est essentiel de s'assurer qu'elles sont crédibles et fiables. Ceci est nécessaire pour garantir la qualité et la fiabilité des résultats scientifiques qui en découlent. La crédibilité des données ne peut pas toujours être déterminée lors de l'inspection initiale. Cependant, certains indices peuvent semer le doute sur la fiabilité des données. Les exemples incluent une réputation douteuse de la source de données, des soupçons de manipulation non autorisée de données (par exemple, en raison de modèles de données presque parfaits ou inhabituels, de modifications infondées des conditions de test, de valeurs extrêmement élevées ou faibles), ainsi qu'un manque de transparence ou de documentation sur la collecte des données.*

---

**Aspects techniques : La réutilisabilité technique des données est garantie.**

* [ ] **Le logiciel permettant d'ouvrir et de modifier les données est disponible ou peut faire l'objet d'une licence.**
  
  *Remarque : L'utilisation de certains logiciels nécessite l'achat d'une licence. Les universités achètent souvent des licences pour des logiciels propriétaires afin que leurs membres puissent utiliser ces programmes gratuitement. Cependant, il existe souvent des alternatives open source à ces logiciels propriétaires qui sont disponibles gratuitement, telles que PSPP au lieu de SPSS et GIMP au lieu d'Adobe Photoshop.*
* [ ] **Des connaissances spécialisées sont requises pour utiliser ce logiciel.**
  
  *Remarque : Les étudiants, par exemple, manquent souvent de connaissances spécialisées en matière de logiciels. Par conséquent, les superviseurs doivent souvent effectuer un travail préliminaire en préparant eux-mêmes l'ensemble de données pour une analyse plus approfondie. Cela prend souvent beaucoup de temps.*
* [ ] **L'infrastructure nécessaire au stockage et au traitement des données est disponible pour le projet prévu.**
  
  *Remarque : Dans certains cas, la quantité de données peut être importante, nécessitant une puissance de calcul élevée. Dans de tels cas, il est conseillé de contacter les centres de services compétents de votre institution (par exemple, les services informatiques/TIC) ou la communauté de spécialistes pour obtenir de l'aide.*

---

**Aspects juridiques : La réutilisation est autorisée.**

* [ ] **Les conditions dans lesquelles les données peuvent être réutilisées sont explicitement énoncées.**
  
  *Remarque : Pour les données publiées, les conditions d'utilisation se trouvent, par exemple, dans les accords de licence, les mentions légales ou les « Conditions générales » sur les sites Web des fournisseurs de données. Pour les données non publiées, les conditions de réutilisation sont souvent spécifiées dans divers accords (par exemple, un consentement éclairé ou des contrats avec des partenaires industriels). En cas d'incertitudes, il est conseillé de contacter le service juridique de votre institution ou les auteurs des données.*
