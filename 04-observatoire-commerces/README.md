
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0B192C,50:163B65,100:087E8B&amp;height=220&amp;section=header&amp;text=Observatoire%20des%20commerces&amp;fontSize=35&amp;fontColor=FFFFFF&amp;fontAlignY=38&amp;desc=Ziguinchor%20%7C%20Collecte%20terrain%20et%20SIG&amp;descSize=18&amp;descAlignY=60" alt="Observatoire des commerces de Ziguinchor">

<h3>ACQUISITION TERRAIN · BASES DE DONNÉES · CARTOGRAPHIE MOBILE</h3>

Recensement, géolocalisation et gestion des activités commerciales de Ziguinchor

![Auteur](https://img.shields.io/badge/Auteur-Moro%20Mamadou%20SANE-163B65?style=for-the-badge)
![Territoire](https://img.shields.io/badge/Territoire-Ziguinchor-087E8B?style=for-the-badge)
![Référence](https://img.shields.io/badge/Contexte%20territorial-2020-163B65?style=for-the-badge)

![QGIS](https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=flat-square)
![QField](https://img.shields.io/badge/QField-80C342?style=flat-square)
![GPS](https://img.shields.io/badge/GPS%20%2F%20GNSS-087E8B?style=flat-square)
![SQL](https://img.shields.io/badge/SQL-163B65?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

<a href="../README.md">
<img src="https://img.shields.io/badge/Retour%20aux%20r%C3%A9alisations-163B65?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Retour aux réalisations">
</a>

</div>

---

## 01. Présentation du projet

Le projet porte sur la conception et la mise en œuvre d'un système
d'information géographique dédié au recensement, à la localisation
et à la gestion des activités commerciales de la commune de Ziguinchor.

Il associe l'acquisition de données terrain par GPS/GNSS,
la cartographie mobile, l'administration de bases de données
spatiales, le contrôle qualité et l'analyse territoriale.

### Fiche d'identification

| Élément | Description |
|---|---|
| Intitulé | Recensement et gestion SIG des activités commerciales |
| Territoire | Commune de Ziguinchor, Sénégal |
| Contexte de référence | Expérience municipale de 2020 |
| Auteur | Moro Mamadou SANE |
| Domaine | Cartographie et ingénierie des données géographiques |
| Nature | Projet technique de portfolio |
| Environnement | QGIS, PostgreSQL, PostGIS, QField |
| Projection | WGS 84 / UTM zone 28N |
| Code EPSG | 32628 |
| État | En cours de réalisation |

---

## 02. Sommaire

- [Contexte et enjeux](#03-contexte-et-enjeux)
- [Objectifs](#04-objectifs)
- [Périmètre géographique](#05-périmètre-géographique)
- [Architecture technique](#06-architecture-technique)
- [Modélisation des données](#07-modélisation-des-données)
- [Collecte terrain](#08-collecte-terrain)
- [Intégration des données](#09-intégration-des-données)
- [Contrôle qualité](#10-contrôle-qualité)
- [Analyses spatiales](#11-analyses-spatiales)
- [Livrables](#12-livrables)
- [Organisation du projet](#13-organisation-du-projet)
- [Suivi de réalisation](#14-suivi-de-réalisation)

---

## 03. Contexte et enjeux

La connaissance du tissu commercial constitue un enjeu important
pour l'aménagement urbain, le développement économique local
et la gestion de l'espace public.

La diversité des activités commerciales et leur répartition
dans les différents quartiers de Ziguinchor nécessitent
un dispositif de collecte et de gestion des informations
géographiques structuré et évolutif.

Le projet vise à centraliser ces informations dans un référentiel
géographique permettant leur consultation, leur actualisation
et leur exploitation à des fins d'analyse territoriale.

### Enjeux territoriaux

- Connaissance du tissu économique local.
- Localisation des établissements commerciaux.
- Analyse de la répartition des activités par quartier.
- Identification des concentrations commerciales.
- Gestion et suivi de l'occupation de l'espace urbain.
- Production d'informations d'aide à la décision.

---

## 04. Objectifs

### Objectif général

Concevoir un système d'information géographique permettant
le recensement, la gestion et la valorisation des activités
commerciales de Ziguinchor.

### Objectifs opérationnels

- Constituer un référentiel géographique des commerces.
- Concevoir une base de données relationnelle et spatiale.
- Déployer un dispositif de collecte mobile avec QField.
- Acquérir les coordonnées géographiques par GPS/GNSS.
- Standardiser les formulaires de collecte.
- Intégrer et consolider les relevés terrain.
- Automatiser les contrôles de conformité.
- Produire des analyses spatiales et statistiques.
- Réaliser des cartographies thématiques.
- Documenter les procédures d'actualisation des données.

---

## 05. Périmètre géographique

### Zone d'étude

Commune de Ziguinchor, située dans le sud du Sénégal.

Le périmètre d'étude couvre les différents quartiers
de la commune, sous réserve de validation des limites
géographiques de référence.

### Typologie des activités commerciales

| Catégorie | Activités concernées |
|---|---|
| Alimentation | Boutiques, supérettes, boulangeries |
| Restauration | Restaurants, cafés, dibiteries |
| Santé | Pharmacies et commerces médicaux |
| Habillement | Vêtements, chaussures, tissus |
| Services | Téléphonie, banques, transfert d'argent |
| Artisanat | Couture, coiffure, menuiserie |
| Équipements | Quincailleries, électronique |
| Automobile | Garages, stations-service, pièces détachées |
| Marchés | Étalages et commerces de marché |
| Autres | Activités commerciales diverses |

### Données géographiques de référence

| Donnée | Géométrie | Source envisagée |
|---|---|---|
| Limite communale | Polygone | Données administratives |
| Quartiers | Polygone | Référentiels territoriaux |
| Voirie | Ligne | OpenStreetMap |
| Bâtiments | Polygone | OpenStreetMap |
| Commerces | Point | Collecte terrain et données ouvertes |
| Marchés | Point / Polygone | Collecte et référentiels |

---

## 06. Architecture technique

```mermaid
flowchart TD

    A["Données géographiques de référence"]
    B["PostgreSQL / PostGIS"]
    C["Configuration du projet QGIS"]
    D["Formulaires de collecte"]
    E["QField - Collecte mobile"]
    F["GPS / GNSS"]
    G["Synchronisation des relevés"]
    H["Contrôle qualité SQL et QGIS"]
    I["Référentiel commercial validé"]
    J["Analyses spatiales"]
    K["Cartographies thématiques"]
    L["Indicateurs et reporting"]

    A --> B
    B --> C
    C --> D
    D --> E
    F --> E
    E --> G
    G --> H
    H --> I
    I --> B
    I --> J
    J --> K
    J --> L

    style B fill:#336791,color:#ffffff
    style C fill:#589632,color:#ffffff
    style E fill:#087E8B,color:#ffffff
    style I fill:#163B65,color:#ffffff
```

### Environnement technique

| Outil | Fonction |
|---|---|
| PostgreSQL | Administration de la base de données |
| PostGIS | Stockage et traitement spatial |
| pgAdmin | Administration et requêtes SQL |
| QGIS | Configuration, traitement et cartographie |
| QFieldSync | Préparation et synchronisation du projet mobile |
| QField | Acquisition des données terrain |
| GPS/GNSS | Positionnement géographique |
| SQL | Requêtes et contrôle qualité |
| Python | Automatisation des traitements |

---

## 07. Modélisation des données

### Modèle relationnel prévisionnel

```mermaid
erDiagram

    CATEGORIES ||--o{ COMMERCES : classifie
    QUARTIERS ||--o{ COMMERCES : localise
    COMMERCES ||--o{ RELEVES : possede
    ENQUETEURS ||--o{ RELEVES : realise
    RELEVES ||--o{ PHOTOS : contient
    COMMERCES ||--o{ ANOMALIES : concerne

    CATEGORIES {
        integer id_categorie PK
        string libelle
        string description
    }

    QUARTIERS {
        integer id_quartier PK
        string nom_quartier
        geometry geom
    }

    COMMERCES {
        uuid id_commerce PK
        integer id_categorie FK
        integer id_quartier FK
        string nom_commerce
        string activite
        string statut
        geometry geom
    }

    ENQUETEURS {
        integer id_enqueteur PK
        string code_agent
    }

    RELEVES {
        uuid id_releve PK
        uuid id_commerce FK
        integer id_enqueteur FK
        datetime date_collecte
        float precision_gps
        string observations
    }

    PHOTOS {
        uuid id_photo PK
        uuid id_releve FK
        string chemin_photo
    }

    ANOMALIES {
        uuid id_anomalie PK
        uuid id_commerce FK
        string type_anomalie
        string statut
    }
```

### Dictionnaire des données

| Attribut | Type | Description |
|---|---|---|
| id_commerce | UUID | Identifiant unique |
| nom_commerce | Texte | Enseigne commerciale |
| id_categorie | Entier | Catégorie commerciale |
| activite | Texte | Activité principale |
| id_quartier | Entier | Quartier de localisation |
| adresse | Texte | Adresse ou repère |
| type_installation | Texte | Boutique, kiosque, étal |
| statut | Texte | État de l'activité |
| date_collecte | Horodatage | Date du relevé |
| precision_gps | Décimal | Précision estimée en mètres |
| observations | Texte | Informations complémentaires |
| statut_validation | Texte | État du contrôle qualité |
| geom | Point | Localisation du commerce |

---

## 08. Collecte terrain

### Préparation du projet QGIS

- Connexion à la base PostgreSQL/PostGIS.
- Chargement des couches géographiques.
- Configuration des styles et symbologies.
- Création des formulaires attributaires.
- Configuration des listes déroulantes.
- Définition des contraintes de saisie.
- Paramétrage des valeurs automatiques.
- Configuration des pièces jointes photographiques.
- Préparation du projet mobile avec QFieldSync.

### Acquisition des données avec QField

```mermaid
flowchart TD

    A["Ouverture du projet mobile"]
    B["Acquisition de la position GPS"]
    C["Vérification de la précision"]
    D["Création du point commerce"]
    E["Renseignement des attributs"]
    F["Prise de photographie autorisée"]
    G["Enregistrement du relevé"]
    H["Synchronisation des données"]

    A --> B --> C --> D --> E --> F --> G --> H
```

### Informations collectées

- Localisation géographique.
- Nom et catégorie du commerce.
- Activité principale.
- Type d'installation.
- Statut d'activité.
- Adresse ou repère géographique.
- Date de collecte.
- Précision du positionnement.
- Photographies autorisées.
- Observations terrain.

### Illustrations

Les captures du projet QGIS, des formulaires QField
et des tests d'acquisition seront intégrées après
la configuration du dispositif de collecte.

---

## 09. Intégration des données

Les relevés issus du dispositif mobile seront intégrés
dans le référentiel PostgreSQL/PostGIS après vérification.

### Chaîne d'intégration

1. Récupération des données collectées.
2. Vérification des identifiants.
3. Contrôle du système de coordonnées.
4. Vérification des attributs.
5. Contrôle de la précision du positionnement.
6. Identification des doublons potentiels.
7. Affectation spatiale des quartiers.
8. Validation des relevés.
9. Intégration dans le référentiel central.

---

## 10. Contrôle qualité

| Contrôle | Méthode |
|---|---|
| Unicité des identifiants | Contraintes SQL |
| Complétude attributaire | Requêtes SQL |
| Conformité des catégories | Clés étrangères |
| Validité géométrique | Fonctions PostGIS |
| Localisation dans la commune | Analyse spatiale |
| Affectation aux quartiers | Jointure spatiale |
| Doublons potentiels | Analyse de proximité |
| Précision GPS | Contrôle des métadonnées |
| Traçabilité des corrections | Table des anomalies |

```mermaid
flowchart TD

    A["Relevés terrain"]
    B["Contrôles géométriques"]
    C["Contrôles attributaires"]
    D{"Données conformes ?"}
    E["Enregistrement des anomalies"]
    F["Correction"]
    G["Validation"]
    H["Référentiel final"]

    A --> B --> C --> D
    D -->|Non| E --> F --> B
    D -->|Oui| G --> H
```

---

## 11. Analyses spatiales

Les traitements envisagés permettront de produire
des indicateurs relatifs à la distribution spatiale
des activités commerciales.

| Analyse | Résultat attendu |
|---|---|
| Répartition par catégorie | Typologie commerciale |
| Répartition par quartier | Statistiques territoriales |
| Analyse de densité | Concentrations commerciales |
| Analyse de proximité | Relations avec la voirie |
| Analyse d'accessibilité | Accessibilité aux commerces |
| Suivi des relevés | Indicateurs de collecte |
| Suivi des anomalies | Indicateurs de qualité |

### Productions cartographiques

- Carte de localisation de la zone d'étude.
- Carte générale des activités commerciales.
- Carte des commerces par catégorie.
- Carte de densité commerciale.
- Carte de répartition par quartier.
- Carte de suivi de la collecte terrain.
- Carte de contrôle qualité.
- Carte d'accessibilité commerciale.

---

## 12. Livrables

| Référence | Livrable |
|---|---|
| LIV-01 | Cahier des charges |
| LIV-02 | Modèle conceptuel de données |
| LIV-03 | Modèle logique de données |
| LIV-04 | Dictionnaire des données |
| LIV-05 | Scripts SQL |
| LIV-06 | Base PostgreSQL/PostGIS |
| LIV-07 | Projet QGIS |
| LIV-08 | Projet mobile QField |
| LIV-09 | Guide de collecte |
| LIV-10 | Rapport de contrôle qualité |
| LIV-11 | Scripts Python |
| LIV-12 | Analyses spatiales |
| LIV-13 | Atlas cartographique |
| LIV-14 | Tableau de bord |
| LIV-15 | Documentation technique |

---

## 13. Organisation du projet

```text
04-observatoire-commerces/
│
├── README.md
├── 01-cahier-des-charges/
├── 02-donnees-sources/
├── 03-modelisation/
├── 04-postgresql-postgis/
│   ├── 01-creation-base.sql
│   ├── 02-creation-tables.sql
│   ├── 03-referentiels.sql
│   ├── 04-contraintes.sql
│   └── 05-vues.sql
│
├── 05-projet-qgis/
├── 06-collecte-qfield/
├── 07-integration-donnees/
├── 08-controle-qualite/
├── 09-scripts-python/
├── 10-analyses-spatiales/
├── 11-cartographies/
├── 12-tableaux-de-bord/
├── 13-documentation/
└── illustrations/
```

---

## 14. Suivi de réalisation

- [x] Définition du contexte et des objectifs
- [x] Architecture fonctionnelle prévisionnelle
- [ ] Cahier des charges détaillé
- [ ] Acquisition des données sources
- [ ] Validation du modèle de données
- [ ] Création de la base PostgreSQL/PostGIS
- [ ] Configuration du projet QGIS
- [ ] Configuration des formulaires
- [ ] Déploiement QField
- [ ] Tests de collecte GPS/GNSS
- [ ] Intégration des relevés
- [ ] Contrôle qualité
- [ ] Analyses spatiales
- [ ] Production cartographique
- [ ] Tableau de bord
- [ ] Documentation finale

---

## 15. Traçabilité et diffusion des données

Ce projet technique de portfolio s'inscrit dans le prolongement
des compétences acquises durant mon expérience municipale
à Ziguinchor en 2020.

Les nouveaux développements, les tests de collecte et les
productions cartographiques sont réalisés dans le cadre
de la constitution actuelle du portfolio.

Les données ouvertes, les données de test et les éventuels
relevés terrain seront identifiés séparément.

Les informations personnelles et les photographies non
autorisées ne seront pas diffusées dans le dépôt public.

---

<div align="center">

### Moro Mamadou SANE

**Géomaticien | Chargé de projets SIG**

Cartographie · Réseaux · Data · Automatisation

<a href="mailto:moromamadousane1998@gmail.com">
<img src="https://img.shields.io/badge/Email-087E8B?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email">
</a>

<a href="https://github.com/Moromamadou">
<img src="https://img.shields.io/badge/GitHub-163B65?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub">
</a>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0B192C,50:163B65,100:087E8B&amp;height=100&amp;section=footer" alt="Footer">

</div>
