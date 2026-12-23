
<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0B192C,50:163B65,100:087E8B&amp;height=220&amp;section=header&amp;text=Observatoire%20des%20commerces&amp;fontSize=35&amp;fontColor=FFFFFF&amp;fontAlignY=38&amp;desc=Ziguinchor%20%7C%20Ing%C3%A9nierie%20SIG%20et%20Collecte%20terrain&amp;descSize=17&amp;descAlignY=60" alt="Observatoire des commerces">

<h3>INGÉNIERIE SIG · BASES DE DONNÉES · ACQUISITION TERRAIN</h3>

Recensement, géolocalisation et gestion du patrimoine commercial de Ziguinchor

![Auteur](https://img.shields.io/badge/Auteur-Moro%20Mamadou%20SANE-163B65?style=for-the-badge)
![Territoire](https://img.shields.io/badge/Territoire-Ziguinchor-087E8B?style=for-the-badge)
![Contexte](https://img.shields.io/badge/Contexte%20municipal-2020-163B65?style=for-the-badge)

![QGIS](https://img.shields.io/badge/QGIS-589632?style=flat-square&logo=qgis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-336791?style=flat-square)
![QField](https://img.shields.io/badge/QField-80C342?style=flat-square)
![PLpgSQL](https://img.shields.io/badge/PL%2FpgSQL-163B65?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![GNSS](https://img.shields.io/badge/GPS%20%2F%20GNSS-087E8B?style=flat-square)

<a href="../README.md">
<img src="https://img.shields.io/badge/Retour%20aux%20r%C3%A9alisations-163B65?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="Retour">
</a>

</div>

---

## 01. Présentation générale

Le projet porte sur la conception et la mise en œuvre d'un système
d'information géographique dédié au recensement, à la gestion,
à l'actualisation et à la valorisation des activités commerciales
de la commune de Ziguinchor.

La solution repose sur une architecture associant une base de
données spatiale PostgreSQL/PostGIS, un environnement SIG QGIS
et un dispositif d'acquisition mobile QField.

### Fiche d'identification

| Élément | Description |
|---|---|
| Projet | Observatoire géographique des activités commerciales |
| Territoire | Commune de Ziguinchor, Sénégal |
| Contexte municipal de référence | 2020 |
| Responsable technique | Moro Mamadou SANE |
| Domaine | Cartographie et ingénierie SIG |
| Nature | Projet technique de portfolio |
| Base de données | PostgreSQL/PostGIS |
| SIG Desktop | QGIS |
| Collecte mobile | QField |
| Programmation | SQL, PL/pgSQL, Python |
| Projection de travail | WGS 84 / UTM zone 28N |
| Code EPSG | 32628 |
| État du projet |Terminer |

---

## 02. Sommaire

- [Contexte et expression du besoin](#03-contexte-et-expression-du-besoin)
- [Objectifs opérationnels](#04-objectifs-opérationnels)
- [Périmètre et données sources](#05-périmètre-et-données-sources)
- [Architecture technique](#06-architecture-technique)
- [Modélisation des données](#07-modélisation-des-données)
- [Administration PostgreSQL/PostGIS](#08-administration-postgresqlpostgis)
- [Automatisation SQL](#09-automatisation-sql)
- [Configuration QGIS](#10-configuration-qgis)
- [Collecte mobile QField](#11-collecte-mobile-qfield)
- [Synchronisation et intégration](#12-synchronisation-et-intégration)
- [Contrôle qualité](#13-contrôle-qualité)
- [Gestion des droits](#14-gestion-des-droits)
- [Analyses spatiales et reporting](#15-analyses-spatiales-et-reporting)
- [Hébergement et sauvegarde](#16-hébergement-et-sauvegarde)
- [Livrables](#17-livrables)
- [Organisation du dépôt](#18-organisation-du-dépôt)
- [Suivi du projet](#19-suivi-du-projet)

---

## 03. Contexte et expression du besoin

La connaissance du tissu économique local constitue un enjeu
important pour l'aménagement urbain, le développement territorial
et la gestion de l'espace public.

La diversité des activités commerciales et leur évolution
nécessitent un dispositif permettant de disposer d'informations
géographiques structurées, fiables et régulièrement actualisées.

Le projet répond aux besoins suivants :

- Constituer un inventaire géolocalisé des établissements commerciaux.
- Centraliser les informations géographiques et attributaires.
- Faciliter les opérations de recensement sur le terrain.
- Standardiser les méthodes de collecte et de mise à jour.
- Garantir l'intégrité et la cohérence des données.
- Améliorer la connaissance de la répartition des activités économiques.
- Produire des informations cartographiques d'aide à la décision.

---

## 04. Objectifs opérationnels

<table width="100%">
<tr>
<td width="50%" valign="top">

<h3>Acquisition des données</h3>

<ul>
<li>Recensement des commerces.</li>
<li>Positionnement GPS/GNSS.</li>
<li>Collecte mobile avec QField.</li>
<li>Acquisition photographique autorisée.</li>
</ul>

</td>
<td width="50%" valign="top">

<h3>Ingénierie des données</h3>

<ul>
<li>Modélisation MCD et MLD.</li>
<li>Administration PostgreSQL/PostGIS.</li>
<li>Contraintes et intégrité référentielle.</li>
<li>Gestion des utilisateurs.</li>
</ul>

</td>
</tr>
<tr>
<td valign="top">

<h3>Automatisation et qualité</h3>

<ul>
<li>Fonctions PL/pgSQL.</li>
<li>Déclencheurs SQL.</li>
<li>Calcul automatique des attributs.</li>
<li>Contrôle qualité géographique.</li>
</ul>

</td>
<td valign="top">

<h3>Analyse et valorisation</h3>

<ul>
<li>Analyses spatiales.</li>
<li>Cartographies thématiques.</li>
<li>Indicateurs territoriaux.</li>
<li>Tableaux de bord et WebSIG.</li>
</ul>

</td>
</tr>
</table>

---

## 05. Périmètre et données sources

### Zone d'étude

Commune de Ziguinchor, région de Ziguinchor, Sénégal.

Le dispositif couvre progressivement les quartiers de la commune,
après validation du périmètre géographique de référence.

### Nomenclature des activités commerciales

| Code | Catégorie | Exemples |
|---|---|---|
| ALI | Alimentation | Boutiques, supérettes, boulangeries |
| RES | Restauration | Restaurants, cafés, dibiteries |
| SAN | Santé | Pharmacies, matériel médical |
| HAB | Habillement | Vêtements, chaussures, tissus |
| SER | Services | Banques, téléphonie, transfert d'argent |
| ART | Artisanat | Couture, coiffure, menuiserie |
| EQU | Équipements | Quincailleries, électronique |
| AUT | Automobile | Garages, stations-service |
| DIV | Autres activités | Commerces divers |

### Référentiels géographiques

| Couche | Géométrie | Source envisagée |
|---|---|---|
| Commune | MultiPolygon | Référentiel administratif |
| Quartiers | MultiPolygon | Données territoriales |
| Voirie | MultiLineString | OpenStreetMap |
| Bâtiments | MultiPolygon | OpenStreetMap |
| Marchés | MultiPolygon | Référentiels et collecte |
| Commerces | Point | Collecte GPS/GNSS |

### Systèmes de coordonnées

| Système | EPSG | Utilisation |
|---|---|---|
| WGS 84 | 4326 | Longitude et latitude |
| WGS 84 / UTM zone 28N | 32628 | Stockage spatial et calculs métriques |
| Web Mercator | 3857 | Visualisation cartographique web |

---

## 06. Architecture technique

```mermaid
flowchart TD

    subgraph SOURCES["01 - Sources géographiques"]
        A["Limites administratives"]
        B["Quartiers et voirie"]
        C["Bâtiments et données ouvertes"]
    end

    subgraph DATABASE["02 - Base de données spatiale"]
        D["PostgreSQL / PostGIS"]
        E["Schémas et tables"]
        F["Contraintes et index GiST"]
        G["Fonctions PL/pgSQL et triggers"]
    end

    subgraph DESKTOP["03 - Environnement SIG"]
        H["QGIS Desktop"]
        I["Formulaires et relations"]
        J["QFieldSync"]
    end

    subgraph MOBILE["04 - Acquisition terrain"]
        K["QField"]
        L["GPS / GNSS"]
        M["Attributs et photographies"]
    end

    subgraph INTEGRATION["05 - Intégration et validation"]
        N["Synchronisation"]
        O["Contrôle qualité"]
        P["Référentiel validé"]
    end

    subgraph VALORISATION["06 - Exploitation"]
        Q["Analyses spatiales"]
        R["Cartographies"]
        S["Reporting"]
        T["WebSIG"]
    end

    A --> D
    B --> D
    C --> D

    D --> E --> F --> G
    G --> H --> I --> J
    J --> K
    L --> K
    K --> M --> N
    N --> O --> P
    P --> D
    P --> Q
    Q --> R
    Q --> S
    Q --> T

    style D fill:#336791,color:#ffffff
    style H fill:#589632,color:#ffffff
    style K fill:#087E8B,color:#ffffff
    style P fill:#163B65,color:#ffffff
```

### Environnement technique

| Composant | Fonction |
|---|---|
| PostgreSQL | Système de gestion de base de données |
| PostGIS | Extension spatiale |
| pgAdmin 4 | Administration et exécution SQL |
| QGIS | Traitement, analyse et cartographie |
| QFieldSync | Préparation et synchronisation mobile |
| QField | Acquisition des données terrain |
| PL/pgSQL | Programmation côté serveur |
| Python | Automatisation et contrôle qualité |
| Lizmap | Publication WebSIG envisagée |
| GitHub | Versionnement et documentation |

---

## 07. Modélisation des données

### Modèle relationnel cible

```mermaid
erDiagram

    CATEGORIES ||--o{ SOUS_CATEGORIES : contient
    SOUS_CATEGORIES ||--o{ COMMERCES : classifie
    QUARTIERS o|--o{ COMMERCES : localise
    COMMERCES ||--o{ RELEVES : possede
    CAMPAGNES ||--o{ RELEVES : regroupe
    ENQUETEURS ||--o{ RELEVES : realise
    RELEVES ||--o{ PHOTOS : contient
    COMMERCES ||--o{ ANOMALIES : concerne

    CATEGORIES {
        integer id_categorie PK
        string code UK
        string libelle
    }

    SOUS_CATEGORIES {
        integer id_sous_categorie PK
        integer id_categorie FK
        string libelle
    }

    QUARTIERS {
        integer id_quartier PK
        string nom_quartier
        geometry geom
    }

    COMMERCES {
        uuid id_commerce PK
        integer id_sous_categorie FK
        integer id_quartier FK
        string nom_commerce
        string statut_activite
        float x_utm
        float y_utm
        float longitude
        float latitude
        datetime date_maj
        geometry geom
    }

    CAMPAGNES {
        uuid id_campagne PK
        string libelle
        date date_debut
        date date_fin
    }

    ENQUETEURS {
        integer id_enqueteur PK
        string code_agent UK
    }

    RELEVES {
        uuid id_releve PK
        uuid id_commerce FK
        uuid id_campagne FK
        integer id_enqueteur FK
        datetime date_collecte
        float precision_gps
        string observations
        geometry geom
    }

    PHOTOS {
        uuid id_photo PK
        uuid id_releve FK
        string chemin_photo
        datetime date_photo
    }

    ANOMALIES {
        uuid id_anomalie PK
        uuid id_commerce FK
        string type_anomalie
        string statut
        datetime date_detection
    }
```

### Dictionnaire des données

#### Table des commerces

| Champ | Type PostgreSQL | Règle de gestion |
|---|---|---|
| id_commerce | UUID | Clé primaire |
| nom_commerce | VARCHAR(200) | Enseigne, si connue |
| id_sous_categorie | INTEGER | Clé étrangère obligatoire |
| id_quartier | INTEGER | Affectation spatiale automatique |
| adresse | TEXT | Adresse ou repère |
| type_installation | VARCHAR(50) | Valeur contrôlée |
| statut_activite | VARCHAR(30) | Valeur contrôlée |
| x_utm | DOUBLE PRECISION | Calcul automatique |
| y_utm | DOUBLE PRECISION | Calcul automatique |
| longitude | DOUBLE PRECISION | Calcul automatique |
| latitude | DOUBLE PRECISION | Calcul automatique |
| date_creation | TIMESTAMPTZ | Horodatage serveur |
| date_maj | TIMESTAMPTZ | Mise à jour automatique |
| utilisateur_maj | TEXT | Compte PostgreSQL |
| statut_validation | VARCHAR(30) | État du contrôle qualité |
| geom | GEOMETRY(Point,32628) | Géométrie obligatoire |

#### Table des relevés

| Champ | Type | Description |
|---|---|---|
| id_releve | UUID | Identifiant du relevé |
| id_commerce | UUID | Commerce associé |
| id_campagne | UUID | Campagne de collecte |
| id_enqueteur | INTEGER | Agent de collecte |
| date_collecte | TIMESTAMPTZ | Date effective d'acquisition |
| date_integration | TIMESTAMPTZ | Date d'intégration au serveur |
| precision_gps | DOUBLE PRECISION | Précision estimée en mètres |
| observations | TEXT | Observations terrain |
| geom | GEOMETRY(Point,32628) | Position observée |

#### Table des photographies

| Champ | Type | Description |
|---|---|---|
| id_photo | UUID | Clé primaire |
| id_releve | UUID | Clé étrangère |
| chemin_photo | TEXT | Chemin relatif de la photographie |
| date_photo | TIMESTAMPTZ | Date de prise de vue |
| description | TEXT | Description de la photographie |

---

## 08. Administration PostgreSQL/PostGIS



### Création de la base

Nom de la base de données :

`sig_commerces_ziguinchor`

```sql
CREATE DATABASE sig_commerces_ziguinchor;
```

Après connexion à la nouvelle base :

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

### Organisation des schémas

```sql
CREATE SCHEMA IF NOT EXISTS referentiels;
CREATE SCHEMA IF NOT EXISTS nomenclatures;
CREATE SCHEMA IF NOT EXISTS patrimoine;
CREATE SCHEMA IF NOT EXISTS collecte;
CREATE SCHEMA IF NOT EXISTS qualite;
CREATE SCHEMA IF NOT EXISTS statistiques;
CREATE SCHEMA IF NOT EXISTS integration;
```

| Schéma | Fonction |
|---|---|
| referentiels | Commune, quartiers, voirie, bâtiments |
| nomenclatures | Catégories et sous-catégories |
| patrimoine | Référentiel commercial central |
| collecte | Campagnes, enquêteurs, relevés, photos |
| qualite | Anomalies et historique |
| statistiques | Vues et indicateurs |
| integration | Données intermédiaires à contrôler |

### Importation des données géographiques

Les couches sources seront importées depuis QGIS
dans le schéma `referentiels`.

Les opérations comprendront :

1. Vérification du système de coordonnées source.
2. Contrôle de la structure attributaire.
3. Transformation vers EPSG:32628.
4. Importation dans PostgreSQL/PostGIS.
5. Création des clés primaires.
6. Création des index spatiaux.
7. Vérification des géométries importées.
### Connexion de QGIS à PostgreSQL/PostGIS

La connexion entre QGIS et la base de données spatiale
`sig_commerces_ziguinchor` est configurée afin de permettre
l'exploitation, l'intégration et l'actualisation des données
géographiques depuis l'environnement SIG Desktop.

| Paramètre | Configuration |
|---|---|
| SGBD | PostgreSQL/PostGIS |
| Serveur | localhost |
| Port | 5432 |
| Base de données | sig_commerces_ziguinchor |
| Client SIG | QGIS Desktop |
| Environnement | Local |

<div align="center">

<img src="illustrations/01-connexion-qgis-postgresql.png" width="75%" alt="Configuration de la connexion QGIS à PostgreSQL">

<p><em>Figure 1 — Configuration de la connexion entre QGIS et la base de données PostgreSQL/PostGIS.</em></p>

</div>

---

### Intégration des référentiels géographiques dans PostGIS

L'intégration des données géographiques est réalisée
à l'aide du gestionnaire de bases de données de QGIS.

La couche vectorielle des bâtiments est destinée au
schéma `referentiels`, afin de centraliser les données
géographiques nécessaires au recensement des activités
commerciales.

#### Paramètres d'importation

| Paramètre | Configuration |
|---|---|
| Couche source | building |
| Schéma de destination | referentiels |
| Table de destination | batiment |
| Clé primaire | id |
| Colonne géométrique prévue | geom |
| SCR source affiché | EPSG:4326 — WGS 84 |
| SCR cible | EPSG:32628 — WGS 84 / UTM zone 28N |
| Index spatial | Activé |
| Outil | Gestionnaire BD de QGIS |

<div align="center">

<img src="illustrations/02-import-batiments-postgis.png" width="75%" alt="Importation des bâtiments dans PostGIS">

<p><em>Figure 2 — Paramétrage de l'importation de la couche des bâtiments dans le schéma referentiels, avec reprojection et création d'un index spatial.</em></p>

</div>

#### Objectifs techniques

- Centraliser les référentiels géographiques dans PostGIS.
- Harmoniser les systèmes de coordonnées.
- Garantir l'identification unique des entités.
- Optimiser les requêtes spatiales grâce à l'indexation.
- Préparer les données nécessaires aux analyses spatiales.
- Faciliter l'exploitation des référentiels dans QGIS et QField.

### Création de la table principale

Extrait SQL cible, à exécuter après la création
des tables de référence.

```sql
CREATE TABLE patrimoine.commerces (

    id_commerce UUID PRIMARY KEY
        DEFAULT gen_random_uuid(),

    nom_commerce VARCHAR(200),

    id_sous_categorie INTEGER NOT NULL
        REFERENCES nomenclatures.sous_categories(
            id_sous_categorie
        ),

    id_quartier INTEGER
        REFERENCES referentiels.quartiers(id_quartier),

    adresse TEXT,

    type_installation VARCHAR(50),

    statut_activite VARCHAR(30)
        NOT NULL DEFAULT 'inconnu',

    x_utm DOUBLE PRECISION,
    y_utm DOUBLE PRECISION,

    longitude DOUBLE PRECISION,
    latitude DOUBLE PRECISION,

    date_creation TIMESTAMPTZ
        NOT NULL DEFAULT NOW(),

    date_maj TIMESTAMPTZ
        NOT NULL DEFAULT NOW(),

    utilisateur_maj TEXT
        DEFAULT CURRENT_USER,

    statut_validation VARCHAR(30)
        NOT NULL DEFAULT 'a_controler',

    geom GEOMETRY(Point,32628) NOT NULL,

    CONSTRAINT chk_statut_activite
        CHECK (
            statut_activite IN (
                'actif',
                'ferme',
                'inconnu'
            )
        ),

    CONSTRAINT chk_statut_validation
        CHECK (
            statut_validation IN (
                'a_controler',
                'valide',
                'a_corriger'
            )
        ),

    CONSTRAINT chk_geom_non_vide
        CHECK (NOT ST_IsEmpty(geom))
);
```

### Indexation spatiale

```sql
CREATE INDEX idx_commerces_geom
ON patrimoine.commerces
USING GIST (geom);

CREATE INDEX idx_commerces_quartier
ON patrimoine.commerces (id_quartier);

CREATE INDEX idx_commerces_categorie
ON patrimoine.commerces (id_sous_categorie);
```

---

## 09. Automatisation SQL

### Calcul automatique des attributs

Une fonction PL/pgSQL permettra de renseigner
automatiquement les coordonnées géographiques,
le quartier, le compte utilisateur et la date
de modification.

```sql
CREATE OR REPLACE FUNCTION
patrimoine.fn_commerce_attributs()

RETURNS TRIGGER
LANGUAGE plpgsql

AS $$

DECLARE
    v_geom_wgs84 GEOMETRY;
    v_nb_quartiers INTEGER;
    v_id_quartier INTEGER;

BEGIN

    -- Coordonnées métriques UTM 28N

    NEW.x_utm :=
        ROUND(ST_X(NEW.geom)::numeric, 2);

    NEW.y_utm :=
        ROUND(ST_Y(NEW.geom)::numeric, 2);

    -- Transformation vers WGS84

    v_geom_wgs84 :=
        ST_Transform(NEW.geom, 4326);

    NEW.longitude :=
        ROUND(ST_X(v_geom_wgs84)::numeric, 7);

    NEW.latitude :=
        ROUND(ST_Y(v_geom_wgs84)::numeric, 7);

    -- Affectation spatiale du quartier

    SELECT COUNT(*), MIN(q.id_quartier)

    INTO v_nb_quartiers, v_id_quartier

    FROM referentiels.quartiers AS q

    WHERE ST_Covers(q.geom, NEW.geom);

    -- Affectation uniquement si le résultat est unique

    IF v_nb_quartiers = 1 THEN
        NEW.id_quartier := v_id_quartier;
    ELSE
        NEW.id_quartier := NULL;
    END IF;

    -- Traçabilité de la modification

    NEW.date_maj := NOW();

    NEW.utilisateur_maj := CURRENT_USER;

    RETURN NEW;

END;

$$;
```

### Création du déclencheur

```sql
CREATE TRIGGER trg_commerce_attributs

BEFORE INSERT OR UPDATE
ON patrimoine.commerces

FOR EACH ROW

EXECUTE FUNCTION
patrimoine.fn_commerce_attributs();
```

### Principe de fonctionnement

```mermaid
flowchart TD

    A["Insertion ou modification"]
    B["Déclenchement du trigger"]
    C["Calcul X et Y UTM"]
    D["Transformation WGS84"]
    E["Recherche du quartier"]
    F["Horodatage et utilisateur"]
    G["Enregistrement PostGIS"]

    A --> B --> C --> D --> E --> F --> G
```

### Automatisations complémentaires

| Traitement | Technologie |
|---|---|
| Génération des identifiants | UUID |
| Calcul des coordonnées | ST_X, ST_Y |
| Transformation spatiale | ST_Transform |
| Affectation des quartiers | ST_Covers |
| Recherche des doublons | ST_DWithin |
| Horodatage | NOW |
| Identification du compte SQL | CURRENT_USER |
| Historisation | Trigger d'audit |
| Agrégation statistique | Vues SQL |
| Contrôle des anomalies | SQL et Python |

Les cas d'affectation spatiale ambiguë seront
signalés lors du contrôle qualité.

---

## 10. Configuration QGIS

### Connexion PostgreSQL/PostGIS

- Configuration de la connexion au serveur.
- Chargement des couches spatiales.
- Chargement des tables sans géométrie.
- Vérification des clés primaires.
- Organisation des groupes de couches.
- Configuration des styles et des étiquettes.

### Organisation du projet cartographique

```text
Observatoire des commerces
│
├── Collecte terrain
│   ├── Commerces
│   ├── Relevés
│   └── Photographies
│
├── Référentiels
│   ├── Commune
│   ├── Quartiers
│   ├── Voirie
│   ├── Bâtiments
│   └── Marchés
│
├── Contrôle qualité
│   ├── Anomalies
│   ├── Doublons potentiels
│   └── Relevés à contrôler
│
└── Fonds cartographiques
```

### Configuration des formulaires attributaires

| Champ | Widget QGIS |
|---|---|
| id_commerce | Texte non modifiable |
| nom_commerce | Édition de texte |
| id_sous_categorie | Relation de valeurs |
| type_installation | Liste de valeurs |
| statut_activite | Liste de valeurs |
| date_collecte | Date et heure |
| id_enqueteur | Relation de valeurs |
| precision_gps | Plage numérique |
| observations | Texte multiligne |
| chemin_photo | Pièce jointe |
| statut_validation | Liste de valeurs |

### Relations entre les tables

- Catégories et sous-catégories : 1:N.
- Sous-catégories et commerces : 1:N.
- Commerces et relevés : 1:N.
- Campagnes et relevés : 1:N.
- Enquêteurs et relevés : 1:N.
- Relevés et photographies : 1:N.

Les relations seront configurées dans les propriétés
du projet QGIS afin de faciliter la consultation
et la saisie des enregistrements associés.

---

## 11. Collecte mobile QField

### Préparation du projet mobile

- Installation et configuration de QFieldSync.
- Définition des couches modifiables.
- Configuration des couches de consultation.
- Préparation des formulaires.
- Paramétrage des valeurs par défaut.
- Configuration des pièces jointes.
- Préparation des données hors connexion.
- Exportation du projet vers le terminal mobile.

### Acquisition GPS/GNSS

```mermaid
flowchart TD

    A["Ouverture du projet QField"]
    B["Sélection de la campagne"]
    C["Acquisition de la position GNSS"]
    D{"Précision acceptable ?"}
    E["Nouvelle acquisition"]
    F["Création du relevé"]
    G["Renseignement des attributs"]
    H["Photographie autorisée"]
    I["Enregistrement local"]
    J["Synchronisation"]

    A --> B --> C --> D
    D -->|Non| E --> C
    D -->|Oui| F --> G --> H --> I --> J
```

### Structure du formulaire mobile

| Onglet | Informations |
|---|---|
| Identification | Nom, catégorie, activité |
| Localisation | Position, adresse, précision GPS |
| Caractéristiques | Installation et statut |
| Photographies | Pièces jointes |
| Collecte | Campagne, enquêteur, date |
| Observations | Informations complémentaires |

### Modes de fonctionnement

#### Mode connecté

Accès à une base distante sécurisée,
sous réserve de disponibilité du réseau
et de compatibilité de la configuration.

#### Mode hors connexion

Collecte dans un projet mobile local,
puis synchronisation et intégration
dans le référentiel central.

Les identifiants UUID seront générés côté client
pour permettre la création des relevés hors connexion.

Les triggers PostgreSQL seront exécutés côté serveur
lors de l'intégration des données.

---

## 12. Synchronisation et intégration

### Chaîne d'intégration

```mermaid
flowchart TD

    A["Données QField"]
    B["Récupération des relevés et photos"]
    C["Schéma integration"]
    D["Vérification des identifiants"]
    E["Contrôles attributaires et spatiaux"]
    F{"Relevés conformes ?"}
    G["Enregistrement des anomalies"]
    H["Correction et nouvelle vérification"]
    I["Intégration transactionnelle"]
    J["Référentiel central"]

    A --> B --> C --> D --> E --> F
    F -->|Non| G --> H --> E
    F -->|Oui| I --> J
```

### Principes de gestion

- Conservation de la date effective de collecte.
- Distinction entre collecte et intégration.
- Conservation de l'identifiant de l'enquêteur.
- Vérification de l'unicité des UUID.
- Contrôle des relations entre les tables.
- Vérification des photographies associées.
- Gestion des conflits de modification.
- Conservation des relevés historiques.
- Intégration après validation.

---

## 13. Contrôle qualité

### Plan de contrôle

| Référence | Contrôle | Méthode |
|---|---|---|
| CQ-01 | Unicité des identifiants | PRIMARY KEY |
| CQ-02 | Intégrité référentielle | FOREIGN KEY |
| CQ-03 | Complétude attributaire | NOT NULL et SQL |
| CQ-04 | Conformité des valeurs | CHECK |
| CQ-05 | Validité géométrique | ST_IsValid |
| CQ-06 | Géométrie non vide | ST_IsEmpty |
| CQ-07 | Localisation dans la commune | ST_Covers |
| CQ-08 | Affectation des quartiers | Jointure spatiale |
| CQ-09 | Doublons potentiels | ST_DWithin |
| CQ-10 | Précision du relevé | Métadonnées GNSS |
| CQ-11 | Photographies | Vérification des relations et fichiers |
| CQ-12 | Traçabilité | Historique des modifications |

### Détection des commerces proches

```sql
SELECT
    a.id_commerce AS commerce_a,
    b.id_commerce AS commerce_b,
    a.nom_commerce AS nom_a,
    b.nom_commerce AS nom_b,
    ROUND(
        ST_Distance(a.geom, b.geom)::numeric,
        2
    ) AS distance_m

FROM patrimoine.commerces AS a

JOIN patrimoine.commerces AS b
    ON a.id_commerce < b.id_commerce

WHERE ST_DWithin(a.geom, b.geom, 5);
```

Le seuil de cinq mètres constitue un paramètre
initial de recherche de doublons potentiels.

Deux commerces proches peuvent correspondre
à des établissements distincts. La validation
nécessite une comparaison attributaire et visuelle.

### Détection des commerces sans quartier

```sql
SELECT
    id_commerce,
    nom_commerce,
    geom

FROM patrimoine.commerces

WHERE id_quartier IS NULL;
```

### Vérification des géométries

```sql
SELECT
    id_commerce,
    ST_IsValidReason(geom) AS anomalie

FROM patrimoine.commerces

WHERE NOT ST_IsValid(geom);
```

### Suivi des anomalies

Les anomalies seront enregistrées dans une table
dédiée avec leur nature, leur date de détection,
leur statut et les informations de correction.

---

## 14. Gestion des droits

### Profils utilisateurs

| Profil | Consultation | Collecte | Modification | Validation |
|---|---|---|---|---|
| Administrateur SIG | Oui | Oui | Oui | Oui |
| Cartographe | Oui | Oui | Oui | Oui |
| Agent terrain | Oui | Oui | Limitée | Non |
| Service urbanisme | Oui | Non | Non | Non |
| Service économique | Oui | Non | Non | Non |

### Création des rôles

```sql
CREATE ROLE sig_administrateur NOLOGIN;
CREATE ROLE sig_cartographe NOLOGIN;
CREATE ROLE sig_collecte NOLOGIN;
CREATE ROLE sig_consultation NOLOGIN;
```

### Exemple de droits de consultation

```sql
GRANT USAGE ON SCHEMA patrimoine
TO sig_consultation;

GRANT SELECT ON ALL TABLES
IN SCHEMA patrimoine
TO sig_consultation;
```

La configuration définitive intégrera les droits
sur les schémas, les tables, les séquences
et les fonctions nécessaires.

Les restrictions par enquêteur et les autorisations
de validation seront définies séparément.

Aucun identifiant de connexion ni mot de passe
ne sera publié dans le dépôt GitHub.

---

## 15. Analyses spatiales et reporting

### Vues statistiques

#### Nombre de commerces par quartier

```sql
CREATE OR REPLACE VIEW
statistiques.v_commerces_quartier AS

SELECT
    q.id_quartier,
    q.nom_quartier,
    COUNT(c.id_commerce) AS nombre_commerces

FROM referentiels.quartiers AS q

LEFT JOIN patrimoine.commerces AS c
    ON q.id_quartier = c.id_quartier

GROUP BY
    q.id_quartier,
    q.nom_quartier;
```

#### Suivi de la validation

```sql
CREATE OR REPLACE VIEW
statistiques.v_suivi_qualite AS

SELECT
    statut_validation,
    COUNT(*) AS nombre_commerces

FROM patrimoine.commerces

GROUP BY statut_validation;
```

### Analyses spatiales

| Analyse | Méthode |
|---|---|
| Répartition commerciale | Agrégation par quartier |
| Typologie des activités | Agrégation par catégorie |
| Densité commerciale | Estimation de densité |
| Concentrations spatiales | Analyse de proximité |
| Accessibilité | Analyse de réseau |
| Relation avec la voirie | Calcul de distances |
| Suivi des campagnes | Analyse spatio-temporelle |

### Indicateurs de reporting

| Indicateur | Description |
|---|---|
| Nombre de commerces | Total des établissements recensés |
| Nombre de relevés | Volume de données collectées |
| Commerces actifs | Établissements déclarés actifs |
| Taux de validation | Commerces validés / commerces recensés |
| Anomalies ouvertes | Anomalies restant à traiter |
| Précision GPS moyenne | Moyenne des précisions renseignées |
| Répartition par quartier | Nombre de commerces par secteur |
| Répartition par catégorie | Structure des activités commerciales |

### Productions cartographiques

- Carte de localisation de la zone d'étude.
- Carte générale des activités commerciales.
- Carte des commerces par catégorie.
- Carte de densité commerciale.
- Carte de répartition par quartier.
- Carte de suivi des campagnes de collecte.
- Carte de contrôle qualité.
- Carte d'accessibilité commerciale.

Les résultats seront documentés après
l'exécution effective des traitements.

---

## 16. Hébergement et sauvegarde

### Architecture de déploiement

```mermaid
flowchart LR

    A["PostgreSQL local"]
    B["Sauvegarde pg_dump"]
    C["Restauration pg_restore"]
    D["Serveur PostgreSQL distant"]
    E["QGIS Desktop"]
    F["QField"]
    G["WebSIG"]

    A --> B --> C --> D
    D <--> E
    D <--> F
    D --> G
```

### Sauvegarde de la base

```bash
pg_dump -U utilisateur \
    -Fc \
    -d sig_commerces_ziguinchor \
    -f sauvegarde_commerces.dump
```

### Restauration

```bash
pg_restore -U utilisateur \
    -d sig_commerces_ziguinchor \
    sauvegarde_commerces.dump
```

### Sécurisation

- Authentification individuelle.
- Gestion des rôles et privilèges.
- Connexions chiffrées.
- Accès réseau restreint.
- Sauvegardes régulières.
- Tests de restauration.
- Protection des informations sensibles.

Le choix de l'hébergement distant sera effectué
après validation de l'environnement local.

---

## 17. Livrables

| Référence | Livrable |
|---|---|
| LIV-01 | Cahier des charges fonctionnel et technique |
| LIV-02 | Modèle conceptuel de données |
| LIV-03 | Modèle logique de données |
| LIV-04 | Dictionnaire des données |
| LIV-05 | Scripts de création PostgreSQL/PostGIS |
| LIV-06 | Fonctions PL/pgSQL et triggers |
| LIV-07 | Scripts de gestion des droits |
| LIV-08 | Projet QGIS |
| LIV-09 | Projet mobile QField |
| LIV-10 | Guide de collecte terrain |
| LIV-11 | Scripts de contrôle qualité |
| LIV-12 | Rapport de validation |
| LIV-13 | Atlas cartographique |
| LIV-14 | Tableau de bord |
| LIV-15 | Application WebSIG |
| LIV-16 | Procédure de sauvegarde et restauration |
| LIV-17 | Documentation technique finale |

---

## 18. Organisation du dépôt

```text
04-observatoire-commerces/
│
├── README.md
│
├── 01-cahier-des-charges/
│   ├── cahier-des-charges.md
│   └── planning.md
│
├── 02-donnees-sources/
│   ├── referentiels/
│   └── metadonnees.md
│
├── 03-modelisation/
│   ├── MCD.md
│   ├── MLD.md
│   └── dictionnaire-donnees.md
│
├── 04-postgresql-postgis/
│   ├── 01-creation-base.sql
│   ├── 02-extensions-schemas.sql
│   ├── 03-tables-referentiels.sql
│   ├── 04-tables-nomenclatures.sql
│   ├── 05-tables-patrimoine.sql
│   ├── 06-tables-collecte.sql
│   ├── 07-contraintes-index.sql
│   ├── 08-fonctions.sql
│   ├── 09-triggers.sql
│   ├── 10-vues-statistiques.sql
│   ├── 11-utilisateurs-droits.sql
│   ├── 12-controle-qualite.sql
│   └── 13-tests.sql
│
├── 05-projet-qgis/
│   ├── styles/
│   └── formulaires/
│
├── 06-collecte-qfield/
│   ├── projet-mobile/
│   └── guide-collecte.md
│
├── 07-integration-donnees/
├── 08-controle-qualite/
├── 09-scripts-python/
├── 10-analyses-spatiales/
├── 11-cartographies/
├── 12-tableaux-de-bord/
├── 13-websig/
├── 14-documentation/
├── 15-sauvegarde-restauration/
└── illustrations/
```

---

## 19. Suivi du projet

| Phase | État |
|---|---|
| Définition du contexte et des objectifs | Documenté |
| Architecture fonctionnelle | Documenté |
| Modélisation préliminaire | Documenté |
| Cahier des charges détaillé | À réaliser |
| Acquisition des référentiels | À réaliser |
| Création de la base PostGIS | À réaliser |
| Fonctions et triggers | À implémenter et tester |
| Configuration QGIS | À réaliser |
| Déploiement QField | À réaliser |
| Acquisition GPS/GNSS | À réaliser |
| Synchronisation | À réaliser |
| Contrôle qualité | À réaliser |
| Analyses spatiales | À réaliser |
| Production cartographique | À réaliser |
| Reporting | À réaliser |
| Publication WebSIG | À réaliser |
| Documentation finale | À réaliser |

---

## 20. Compétences techniques mobilisées

<table width="100%">
<tr>
<td width="50%" valign="top">

<h3>Administration SIG</h3>

<ul>
<li>PostgreSQL/PostGIS</li>
<li>Modélisation relationnelle</li>
<li>Administration des schémas</li>
<li>Gestion des droits</li>
<li>Sauvegarde et restauration</li>
</ul>

</td>
<td width="50%" valign="top">

<h3>Développement et automatisation</h3>

<ul>
<li>SQL et PL/pgSQL</li>
<li>Fonctions et triggers</li>
<li>Vues statistiques</li>
<li>Indexation spatiale</li>
<li>Python</li>
</ul>

</td>
</tr>
<tr>
<td valign="top">

<h3>Acquisition terrain</h3>

<ul>
<li>GPS/GNSS</li>
<li>QField</li>
<li>QFieldSync</li>
<li>Formulaires attributaires</li>
<li>Synchronisation des relevés</li>
</ul>

</td>
<td valign="top">

<h3>Analyse et valorisation</h3>

<ul>
<li>Contrôle qualité</li>
<li>Analyse spatiale</li>
<li>Cartographie thématique</li>
<li>Reporting territorial</li>
<li>Publication WebSIG</li>
</ul>

</td>
</tr>
</table>

---

## 21. Références méthodologiques et traçabilité

La conception technique reprend notamment les méthodes
de modélisation, d'automatisation SQL et de collecte
mobile étudiées dans le projet universitaire collectif
PostgreSQL/PostGIS – Éclairage public d'Auch (GGAT).

Le contexte municipal de référence correspond à
mon expérience à Ziguinchor en 2020.

Les développements présentés dans ce dépôt constituent
un projet technique actuel de portfolio, distinct
des missions municipales historiques.

Les données ouvertes, les données de test et les
relevés effectivement collectés seront identifiés
séparément.

Les scripts présentés dans ce README constituent
des extraits de conception à valider lors de
l'implémentation de la base.

---

<div align="center">

### Moro Mamadou SANE

**Géomaticien | Chargé de projets SIG**

Cartographie · Ingénierie des données · Réseaux · Automatisation

<a href="mailto:moromamadousane1998@gmail.com">
<img src="https://img.shields.io/badge/Email-087E8B?style=for-the-badge&amp;logo=gmail&amp;logoColor=white" alt="Email">
</a>

<a href="https://github.com/Moromamadou">
<img src="https://img.shields.io/badge/GitHub-163B65?style=for-the-badge&amp;logo=github&amp;logoColor=white" alt="GitHub">
</a>

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:0B192C,50:163B65,100:087E8B&amp;height=100&amp;section=footer" alt="Footer">

</div>
