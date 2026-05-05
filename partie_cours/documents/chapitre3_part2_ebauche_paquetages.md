# Chapitre 3 - Partie 2 : Ébauche des Paquetages d'Analyse

---

## Introduction

Ce document présente l'**organisation en paquetages** du système EcoWaste Manager selon les principes de l'analyse du Processus Unifié. Les paquetages regroupent les classes d'analyse selon leurs responsabilités fonctionnelles et leurs interdépendances.

---

## 1. Vue d'Ensemble des Paquetages

Le système EcoWaste Manager est organisé en **7 paquetages principaux** qui correspondent aux domaines fonctionnels identifiés lors de l'analyse des besoins.

### Diagramme Synthétique

```
┌───────────────────────────────────────────────────────────────────────────┐
│                        ECOWASTE MANAGER                                   │
├───────────────────────────────────────────────────────────────────────────┤
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │                   PKG_AUTH : Authentification                        │  │
│  └──────────────────────────────┬──────────────────────────────────────┘  │
│                                 │                                         │
│      ┌──────────────────────────┼──────────────────────────────┐          │
│      │                          │                              │          │
│      ▼                          ▼                              ▼          │
│  ┌────────────────┐   ┌────────────────────┐   ┌─────────────────────┐   │
│  │ PKG_RESOURCES  │   │ PKG_OPTIMIZATION   │   │ PKG_DRIVER_PORTAL  │   │
│  │ Gestion Ress.  │──►│ Optimisation       │◄──│ Portail Chauffeur  │   │
│  └───────┬────────┘   └─────────┬──────────┘   └─────────────────────┘   │
│          │                      │                                         │
│          │              ┌───────▼────────┐                                │
│          │              │ PKG_SIMULATION │                                │
│          │              │ Simulation     │                                │
│          │              └────────────────┘                                │
│          │                                                                │
│          ▼                                                                │
│  ┌─────────────────────┐                                                  │
│  │ PKG_CITIZEN_PORTAL  │                                                  │
│  │ Portail Citoyen     │                                                  │
│  └─────────────────────┘                                                  │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │              PKG_PERSISTENCE : Import/Export (Transverse)            │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
└───────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Description des Paquetages

### 2.1 Paquetage PKG_AUTH : Authentification et Sécurité

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | PKG_AUTH |
| **Nom complet** | Authentification et Sécurité |
| **Responsabilité** | Gestion de l'authentification et des autorisations par rôle |
| **Stéréotype** | `<<subsystem>>` |

#### Classes Principales

| Catégorie | Classe | Description |
|-----------|--------|-------------|
| **Boundary** | `InterfaceConnexion` | Page de login (frontend) |
| **Boundary** | `FormulaireLogin` | Composant formulaire credentials |
| **Boundary** | `EndpointAuthentification` | API REST /api/auth |
| **Control** | `GestionnaireAuthentification` | Validation credentials, création session |
| **Control** | `ValidateurCredentials` | Vérification identifiant/mot de passe |
| **Entity** | `Utilisateur` | Extension de Employee pour auth |
| **Entity** | `Session` | Données de session utilisateur |

#### Dépendances

| Direction | Paquetage cible | Nature |
|-----------|-----------------|--------|
| **Aucune** | - | Paquetage indépendant (racine) |

#### Cas d'Utilisation Couverts

- UC01 : S'authentifier (Gestionnaire)
- UC16 : S'authentifier (Employé)

---

### 2.2 Paquetage PKG_RESOURCES : Gestion des Ressources

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | PKG_RESOURCES |
| **Nom complet** | Gestion des Ressources |
| **Responsabilité** | CRUD des conteneurs, véhicules et employés |
| **Stéréotype** | `<<subsystem>>` |

#### Classes Principales

| Catégorie | Classe | Description |
|-----------|--------|-------------|
| **Boundary** | `InterfaceGestionConteneurs` | Page CRUD conteneurs |
| **Boundary** | `InterfaceGestionVehicules` | Page CRUD véhicules |
| **Boundary** | `InterfaceGestionEmployes` | Page CRUD employés |
| **Boundary** | `EndpointContainers` | API REST /api/containers |
| **Boundary** | `EndpointVehicles` | API REST /api/vehicles |
| **Boundary** | `EndpointEmployees` | API REST /api/employees |
| **Control** | `GestionnaireConteneurs` | Logique métier conteneurs |
| **Control** | `GestionnaireVehicules` | Logique métier véhicules |
| **Control** | `GestionnaireEmployes` | Logique métier employés |
| **Control** | `ValidateurLocalisation` | Validation Haversine |
| **Entity** | `WasteContainer` | Entité conteneur JAXB |
| **Entity** | `Vehicle` | Entité véhicule JAXB |
| **Entity** | `Employee` | Entité employé JAXB |
| **Entity** | `Municipality` | Entité municipalité JAXB |

#### Dépendances

| Direction | Paquetage cible | Nature |
|-----------|-----------------|--------|
| **Entrante** | PKG_AUTH | Authentification requise |
| **Entrante** | PKG_PERSISTENCE | Persistance XML |

#### Cas d'Utilisation Couverts

- UC03 : Gérer les conteneurs (CRUD)
- UC04 : Gérer les véhicules (CRUD)
- UC05 : Gérer les employés (CRUD)
- UC12 : Configurer les paramètres (municipalités)

---

### 2.3 Paquetage PKG_OPTIMIZATION : Optimisation et Planification

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | PKG_OPTIMIZATION |
| **Nom complet** | Optimisation et Planification |
| **Responsabilité** | Création, optimisation et gestion des tournées |
| **Stéréotype** | `<<subsystem>>` |

#### Classes Principales

| Catégorie | Classe | Description |
|-----------|--------|-------------|
| **Boundary** | `InterfaceCreationTournee` | Page création route manuelle |
| **Boundary** | `InterfaceRecommandations` | Onglet recommandations |
| **Boundary** | `InterfaceGestionTournees` | Liste des tournées |
| **Boundary** | `EndpointRoutes` | API REST /api/routes |
| **Control** | `OptimisateurTournees` | Algorithme d'optimisation TSP |
| **Control** | `CalculateurDistance` | Calcul Haversine |
| **Control** | `GenerateurRecommandations` | Algorithme bin-packing |
| **Control** | `ValidateurCapacite` | Vérification contraintes |
| **Entity** | `Route` | Entité tournée JAXB |
| **Entity** | `RouteStop` | Arrêt dans une tournée |
| **Entity** | `Itineraire` | Séquence ordonnée de stops |

#### Dépendances

| Direction | Paquetage cible | Nature |
|-----------|-----------------|--------|
| **Entrante** | PKG_AUTH | Authentification requise |
| **Entrante** | PKG_RESOURCES | Accès conteneurs, véhicules, employés |
| **Entrante** | PKG_PERSISTENCE | Persistance des routes |

#### Cas d'Utilisation Couverts

- UC06 : Créer une tournée manuelle
- UC07 : Consulter les recommandations de tournées
- UC08 : Gérer les tournées
- UC09 : Consulter l'historique des collectes
- UC10 : Consulter les statistiques

---

### 2.4 Paquetage PKG_SIMULATION : Simulation et Contrôle Temporel

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | PKG_SIMULATION |
| **Nom complet** | Simulation et Contrôle Temporel |
| **Responsabilité** | Gestion du temps simulé et mise à jour automatique des états |
| **Stéréotype** | `<<subsystem>>` |

> **⚠️ Rappel Important** : La simulation est une **fonctionnalité de DÉMONSTRATION** pour le professeur. Ce n'est PAS un acteur du système réel. Elle permet d'accélérer le temps pour visualiser le remplissage des conteneurs et la progression des tournées.

#### Classes Principales

| Catégorie | Classe | Description |
|-----------|--------|-------------|
| **Boundary** | `PanneauControleSimulation` | Contrôles UI (play/pause/vitesse) |
| **Boundary** | `EndpointSimulation` | API REST /api/simulation |
| **Control** | `MoteurSimulation` | Boucle de simulation (@Scheduled) |
| **Control** | `GestionnaireTemps` | Gestion currentTime, speedMultiplier |
| **Control** | `MiseAJourEtats` | Mise à jour fillLevel, progression routes |
| **Entity** | `ConfigurationSimulation` | Paramètres de simulation |
| **Entity** | `EtatTemporel` | État courant (temps, vitesse, running) |

#### Dépendances

| Direction | Paquetage cible | Nature |
|-----------|-----------------|--------|
| **Entrante** | PKG_AUTH | Authentification requise |
| **Entrante** | PKG_RESOURCES | Mise à jour des fillLevel |
| **Entrante** | PKG_OPTIMIZATION | Progression des routes |
| **Entrante** | PKG_PERSISTENCE | Persistance état simulation |

#### Cas d'Utilisation Couverts

- UC15 : Contrôler la simulation temporelle

---

### 2.5 Paquetage PKG_DRIVER_PORTAL : Portail Chauffeur

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | PKG_DRIVER_PORTAL |
| **Nom complet** | Portail Chauffeur |
| **Responsabilité** | Interfaces et fonctionnalités pour les chauffeurs/collecteurs |
| **Stéréotype** | `<<subsystem>>` |

#### Classes Principales

| Catégorie | Classe | Description |
|-----------|--------|-------------|
| **Boundary** | `TableauBordChauffeur` | Dashboard chauffeur |
| **Boundary** | `VueTourneeActive` | Affichage de la route en cours |
| **Boundary** | `InterfaceHistoriqueChauffeur` | Liste des tournées passées |
| **Control** | `GestionnaireTourneeChauffeur` | Logique spécifique chauffeur |
| **Control** | `CalculateurProgressionTournee` | Suivi progression temps réel |
| **Entity** | `TourneeAssignee` | Tournée vue par le chauffeur |
| **Entity** | `ProgressionCollecte` | État d'avancement |

#### Dépendances

| Direction | Paquetage cible | Nature |
|-----------|-----------------|--------|
| **Entrante** | PKG_AUTH | Authentification chauffeur |
| **Entrante** | PKG_OPTIMIZATION | Accès aux routes assignées |

#### Cas d'Utilisation Couverts

- UC17 : Consulter ses tournées assignées
- UC18 : Suivre la progression d'une tournée
- UC19 : Consulter son historique de collectes

---

### 2.6 Paquetage PKG_CITIZEN_PORTAL : Portail Citoyen

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | PKG_CITIZEN_PORTAL |
| **Nom complet** | Portail Citoyen |
| **Responsabilité** | Interfaces publiques et gestion des signalements citoyens |
| **Stéréotype** | `<<subsystem>>` |

#### Classes Principales

| Catégorie | Classe | Description |
|-----------|--------|-------------|
| **Boundary** | `CartePublique` | Carte Leaflet conteneurs publique |
| **Boundary** | `FormulaireSignalement` | Formulaire de signalement |
| **Boundary** | `InterfaceMesSignalements` | Liste signalements du citoyen |
| **Boundary** | `EndpointReports` | API REST /api/reports |
| **Control** | `GestionnaireSignalements` | Traitement des signalements |
| **Control** | `ValidateurSignalement` | Validation des données |
| **Entity** | `Signalement` (Report) | Entité signalement JAXB |
| **Entity** | `LocalisationCitoyenne` | Position géographique |

#### Dépendances

| Direction | Paquetage cible | Nature |
|-----------|-----------------|--------|
| **Entrante** | PKG_RESOURCES | Lecture des conteneurs (publique) |
| **Entrante** | PKG_PERSISTENCE | Persistance signalements |

> **Note** : Le portail citoyen n'a **pas de dépendance** vers PKG_AUTH car l'accès à la carte est public.

#### Cas d'Utilisation Couverts

- UC20 : Consulter la carte des conteneurs
- UC21 : Signaler un débordement de conteneur
- UC22 : Signaler un dysfonctionnement
- UC23 : Demander l'installation d'un nouveau conteneur
- UC24 : Consulter ses signalements
- UC25 : Consulter les statistiques communautaires
- UC11 : Gérer les signalements (côté gestionnaire)

---

### 2.7 Paquetage PKG_PERSISTENCE : Import/Export et Persistance

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | PKG_PERSISTENCE |
| **Nom complet** | Import/Export et Persistance |
| **Responsabilité** | Sérialisation XML (JAXB), import/export de données |
| **Stéréotype** | `<<subsystem>>` (Transverse) |

#### Classes Principales

| Catégorie | Classe | Description |
|-----------|--------|-------------|
| **Boundary** | `InterfaceImportExport` | Page import/export |
| **Boundary** | `EndpointImportExport` | API REST /api/import, /api/export |
| **Control** | `MarshallerXML` | Sérialisation vers XML |
| **Control** | `UnmarshallerXML` | Désérialisation depuis XML |
| **Control** | `ValidateurXML` | Validation structure XML |
| **Control** | `GestionnaireRepository` | Abstraction accès données |
| **Entity** | *Toutes entités JAXB* | Annotations @XmlRootElement |

#### Technologie

| Aspect | Valeur |
|--------|--------|
| **Bibliothèque** | JAXB 4.0.5 (Jakarta XML Binding) |
| **Format** | XML UTF-8 |
| **Stockage** | Fichiers dans `backend/data/` |

#### Fichiers de Données

| Fichier | Entité gérée |
|---------|--------------|
| `containers.xml` | WasteContainer |
| `vehicles.xml` | Vehicle |
| `employees.xml` | Employee |
| `routes.xml` | Route |
| `municipalities.xml` | Municipality |
| `reports.xml` | Report |
| `simulation_state.xml` | SimulationState |

#### Dépendances

| Direction | Paquetage cible | Nature |
|-----------|-----------------|--------|
| **Sortante** | Tous les paquetages | Fournit la persistance |

> **Note** : Ce paquetage est **transverse** - il est utilisé par tous les autres paquetages pour persister et récupérer les données.

#### Cas d'Utilisation Couverts

- UC13 : Importer des données XML
- UC14 : Exporter des données XML

---

## 3. Diagramme de Dépendances entre Paquetages

### Description Textuelle

```
┌───────────────────┐
│    PKG_AUTH       │◄────────────────────────────────────┐
│ (Authentification)│                                     │
└─────────┬─────────┘                                     │
          │                                               │
          │ <<use>>                                       │
          ▼                                               │
┌───────────────────┐       ┌─────────────────────┐      │
│  PKG_RESOURCES    │◄──────│  PKG_OPTIMIZATION   │      │
│(Gestion Ressources)│ <<use>>│(Optimisation)      │      │
└─────────┬─────────┘       └──────────┬──────────┘      │
          │                            │                  │
          │ <<use>>                    │ <<use>>          │
          ▼                            ▼                  │
┌───────────────────┐       ┌─────────────────────┐      │
│PKG_CITIZEN_PORTAL │       │   PKG_SIMULATION    │──────┘
│ (Portail Citoyen) │       │   (Simulation)      │
└───────────────────┘       └─────────────────────┘
                                       │
                                       │ <<use>>
                                       ▼
                            ┌─────────────────────┐
                            │ PKG_DRIVER_PORTAL   │
                            │(Portail Chauffeur)  │
                            └─────────────────────┘

┌─────────────────────────────────────────────────────────┐
│              PKG_PERSISTENCE (Transverse)               │
│                   <<use>> par tous                      │
└─────────────────────────────────────────────────────────┘
```

### Matrice de Dépendances

| Paquetage ↓ dépend de → | AUTH | RESOURCES | OPTIM | SIMUL | DRIVER | CITIZEN | PERSIST |
|-------------------------|:----:|:---------:|:-----:|:-----:|:------:|:-------:|:-------:|
| **PKG_AUTH** | - | - | - | - | - | - | ✓ |
| **PKG_RESOURCES** | ✓ | - | - | - | - | - | ✓ |
| **PKG_OPTIMIZATION** | ✓ | ✓ | - | - | - | - | ✓ |
| **PKG_SIMULATION** | ✓ | ✓ | ✓ | - | - | - | ✓ |
| **PKG_DRIVER_PORTAL** | ✓ | - | ✓ | - | - | - | - |
| **PKG_CITIZEN_PORTAL** | - | ✓ | - | - | - | - | ✓ |
| **PKG_PERSISTENCE** | - | - | - | - | - | - | - |

---

## 4. Justification de l'Organisation

### 4.1 Cohésion Forte

Chaque paquetage regroupe des classes **fortement liées** par leur responsabilité fonctionnelle.

| Paquetage | Cohésion | Justification |
|-----------|----------|---------------|
| PKG_AUTH | Fonctionnelle | Toutes les classes liées à l'authentification |
| PKG_RESOURCES | Fonctionnelle | CRUD des entités métier principales |
| PKG_OPTIMIZATION | Fonctionnelle | Logique d'optimisation des routes |
| PKG_SIMULATION | Fonctionnelle | Mécanisme de démonstration temps simulé |
| PKG_DRIVER_PORTAL | Fonctionnelle | Interface utilisateur chauffeur |
| PKG_CITIZEN_PORTAL | Fonctionnelle | Interface publique citoyenne |
| PKG_PERSISTENCE | Séquentielle | Toutes opérations de persistance |

### 4.2 Couplage Faible

Les dépendances entre paquetages sont **minimales** et **unidirectionnelles**.

| Critère | Statut | Justification |
|---------|--------|---------------|
| Pas de cycles | ✓ | Graphe de dépendances acyclique |
| Dépendances descendantes | ✓ | De haut niveau vers bas niveau |
| Interfaces explicites | ✓ | Communication via Boundary (API REST) |

### 4.3 Réutilisabilité

Les paquetages peuvent être **réutilisés** indépendamment.

| Paquetage | Potentiel de réutilisation |
|-----------|---------------------------|
| PKG_AUTH | Générique pour tout système avec authentification |
| PKG_RESOURCES | Adaptable à d'autres domaines avec CRUD |
| PKG_OPTIMIZATION | Algorithmes réutilisables pour TSP/bin-packing |
| PKG_PERSISTENCE | Framework JAXB réutilisable |

### 4.4 Maintenabilité

La séparation claire facilite la **maintenance** et l'**évolution**.

| Scénario d'évolution | Paquetage impacté | Impact limité |
|---------------------|-------------------|---------------|
| Ajout nouveau type de conteneur | PKG_RESOURCES | Oui |
| Nouvel algorithme d'optimisation | PKG_OPTIMIZATION | Oui |
| Ajout interface mobile | Nouveau PKG_MOBILE | Oui (faible couplage) |
| Migration vers base de données | PKG_PERSISTENCE | Oui (abstraction) |

---

## 5. Synthèse

### Tableau Récapitulatif

| Paquetage | Classes | UC couverts | Type |
|-----------|:-------:|:-----------:|------|
| PKG_AUTH | 7 | UC01, UC16 | Transverse |
| PKG_RESOURCES | 14 | UC03-05, UC12 | Métier |
| PKG_OPTIMIZATION | 11 | UC06-10 | Métier |
| PKG_SIMULATION | 7 | UC15 | Support |
| PKG_DRIVER_PORTAL | 7 | UC17-19 | Interface |
| PKG_CITIZEN_PORTAL | 8 | UC11, UC20-25 | Interface |
| PKG_PERSISTENCE | 6 | UC13-14 | Transverse |
| **Total** | **60** | **25** | |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Phase Analyse*
