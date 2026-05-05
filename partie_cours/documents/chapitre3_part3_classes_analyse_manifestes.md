# Chapitre 3 - Partie 3 : Classes d'Analyse Manifestes

---

## 1. Introduction

Les **classes d'analyse manifestes** sont les classes identifiées dès la phase d'analyse architecturale car leur existence est **évidente** à partir des cas d'utilisation et du domaine métier. Elles constituent le squelette du modèle d'analyse et seront raffinées lors de la conception.

Ce document présente les classes principales classées selon les **3 stéréotypes de Jacobson** :
- **Entity** (E) : Classes représentant les données métier persistantes
- **Control** (C) : Classes encapsulant la logique métier
- **Boundary** (B) : Classes d'interface avec les acteurs

---

## 2. Classes Entité (Entity)

Les classes Entity représentent les concepts métier persistants du domaine. Dans EcoWaste Manager, elles sont annotées `@XmlRootElement` pour la persistance JAXB.

---

### E01 : WasteContainer (Conteneur)

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | E01 |
| **Nom** | WasteContainer |
| **Stéréotype** | `<<entity>>` |
| **Responsabilité** | Représenter un conteneur de déchets dans le système |
| **Persistance** | XML via JAXB (`containers.xml`) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `id` | String | Identifiant unique (UUID) |
| `latitude` | double | Coordonnée GPS latitude |
| `longitude` | double | Coordonnée GPS longitude |
| `type` | WasteType | Type de déchet (PLASTIC, ORGANIC, GLASS, PAPER, GENERAL) |
| `fillLevel` | double | Taux de remplissage (0-100%) |
| `fillRate` | double | Taux de remplissage par minute simulée |
| `capacity` | double | Capacité maximale en kg |
| `lastCollection` | LocalDateTime | Date de dernière collecte |
| `municipality` | String | Municipalité d'appartenance |

#### Associations

| Association | Multiplicité | Classe liée | Description |
|-------------|--------------|-------------|-------------|
| `collectéPar` | 0..* | Route | Un conteneur peut être dans plusieurs routes |
| `situéDans` | 1 | Municipality | Un conteneur appartient à une municipalité |

---

### E02 : Route (Tournée)

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | E02 |
| **Nom** | Route |
| **Stéréotype** | `<<entity>>` |
| **Responsabilité** | Représenter une tournée de collecte planifiée ou active |
| **Persistance** | XML via JAXB (`routes.xml`) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `id` | String | Identifiant unique (UUID) |
| `assignedVehicleId` | String | ID du véhicule assigné |
| `containerIds` | List\<String\> | Liste des IDs de conteneurs |
| `assignedEmployeeIds` | List\<String\> | IDs des employés assignés |
| `status` | RouteStatus | Statut (PLANNED, ACTIVE, COMPLETED, PAUSED) |
| `startTime` | LocalDateTime | Heure de départ prévue |
| `estimatedDuration` | int | Durée estimée en minutes |
| `co2Saved` | double | CO2 économisé en kg |
| `municipality` | String | Municipalité concernée |

#### Associations

| Association | Multiplicité | Classe liée | Description |
|-------------|--------------|-------------|-------------|
| `utilise` | 1 | Vehicle | Une route utilise un véhicule |
| `assigne` | 1..* | Employee | Une route assigne des employés |
| `collecte` | 1..* | WasteContainer | Une route collecte des conteneurs |
| `contient` | 1..* | RouteStop | Une route contient des arrêts ordonnés |

---

### E03 : RouteStop (Arrêt de Tournée)

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | E03 |
| **Nom** | RouteStop |
| **Stéréotype** | `<<entity>>` |
| **Responsabilité** | Représenter un arrêt dans une tournée |
| **Persistance** | Embarqué dans Route (XML) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `containerId` | String | ID du conteneur à collecter |
| `latitude` | double | Coordonnée GPS latitude |
| `longitude` | double | Coordonnée GPS longitude |
| `completed` | boolean | Arrêt collecté ou non |
| `estimatedArrival` | LocalDateTime | Heure d'arrivée estimée |

#### Associations

| Association | Multiplicité | Classe liée | Description |
|-------------|--------------|-------------|-------------|
| `appartientA` | 1 | Route | Un stop appartient à une route |
| `reference` | 1 | WasteContainer | Un stop référence un conteneur |

---

### E04 : Vehicle (Véhicule)

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | E04 |
| **Nom** | Vehicle |
| **Stéréotype** | `<<entity>>` |
| **Responsabilité** | Représenter un véhicule de collecte |
| **Persistance** | XML via JAXB (`vehicles.xml`) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `id` | String | Identifiant unique (UUID) |
| `name` | String | Nom/immatriculation du véhicule |
| `type` | VehicleType | Type (COMPACTOR_TRUCK, PICKUP, etc.) |
| `capacity` | double | Capacité maximale en kg |
| `status` | VehicleStatus | Statut (AVAILABLE, ON_ROUTE, MAINTENANCE) |
| `municipality` | String | Municipalité d'attache |

#### Associations

| Association | Multiplicité | Classe liée | Description |
|-------------|--------------|-------------|-------------|
| `assignéA` | 0..1 | Route | Un véhicule peut être assigné à une route |

---

### E05 : Employee (Employé)

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | E05 |
| **Nom** | Employee |
| **Stéréotype** | `<<entity>>` |
| **Responsabilité** | Représenter un employé (chauffeur, collecteur, gestionnaire) |
| **Persistance** | XML via JAXB (`employees.xml`) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `id` | String | Identifiant unique (UUID) |
| `name` | String | Nom complet |
| `role` | EmployeeRole | Rôle (MANAGER, DRIVER, COLLECTOR) |
| `status` | EmployeeStatus | Statut (AVAILABLE, BUSY, OFF_DUTY) |
| `email` | String | Adresse email |
| `phone` | String | Numéro de téléphone |
| `degree` | String | Diplôme/qualification |
| `password` | String | Mot de passe (hashé en production) |
| `municipality` | String | Municipalité d'attache |

#### Associations

| Association | Multiplicité | Classe liée | Description |
|-------------|--------------|-------------|-------------|
| `assignéA` | 0..* | Route | Un employé peut être assigné à plusieurs routes |

---

### E06 : Report (Signalement)

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | E06 |
| **Nom** | Report |
| **Stéréotype** | `<<entity>>` |
| **Responsabilité** | Représenter un signalement citoyen |
| **Persistance** | XML via JAXB (`reports.xml`) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `id` | String | Identifiant unique (UUID) |
| `type` | ReportType | Type (NEW_CONTAINER, CONTAINER_OVERFLOW, CONTAINER_ISSUE) |
| `description` | String | Description du problème |
| `latitude` | double | Coordonnée GPS latitude |
| `longitude` | double | Coordonnée GPS longitude |
| `status` | ReportStatus | Statut (PENDING, APPROVED, REJECTED, RESOLVED) |
| `submittedAt` | LocalDateTime | Date de soumission |
| `email` | String | Email du citoyen (pour suivi) |
| `municipality` | String | Municipalité concernée |

#### Associations

| Association | Multiplicité | Classe liée | Description |
|-------------|--------------|-------------|-------------|
| `soumisPar` | 1 | Citoyen (externe) | Un signalement est soumis par un citoyen |

---

### E07 : MunicipalitySettings (Configuration Municipalité)

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | E07 |
| **Nom** | MunicipalitySettings |
| **Stéréotype** | `<<entity>>` |
| **Responsabilité** | Stocker la configuration géographique d'une municipalité |
| **Persistance** | XML via JAXB (`municipalities.xml`) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `id` | String | Identifiant unique |
| `name` | String | Nom de la municipalité |
| `centerLatitude` | double | Latitude du centre |
| `centerLongitude` | double | Longitude du centre |
| `radiusKm` | double | Rayon de couverture en km |

---

## 3. Classes Contrôle (Control)

Les classes Control encapsulent la logique métier et coordonnent les interactions entre les classes Boundary et Entity.

---

### C01 : GestionnaireAuthentification

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | C01 |
| **Nom** | GestionnaireAuthentification |
| **Stéréotype** | `<<control>>` |
| **Responsabilité** | Gérer l'authentification et les sessions utilisateur |
| **UC associés** | UC01, UC16 |

#### Opérations

| Opération | Paramètres | Retour | Description |
|-----------|------------|--------|-------------|
| `authentifier` | username: String, password: String | Session | Authentifie un utilisateur |
| `validerCredentials` | username: String, password: String | boolean | Vérifie la validité des credentials |
| `identifierRole` | username: String | String | Retourne le rôle de l'utilisateur |
| `creerSession` | user: Employee | Session | Crée une nouvelle session |

---

### C02 : GestionnaireConteneurs

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | C02 |
| **Nom** | GestionnaireConteneurs |
| **Stéréotype** | `<<control>>` |
| **Responsabilité** | Opérations CRUD sur les conteneurs |
| **UC associés** | UC03 |

#### Opérations

| Opération | Paramètres | Retour | Description |
|-----------|------------|--------|-------------|
| `listerConteneurs` | municipality: String | List\<WasteContainer\> | Liste tous les conteneurs |
| `creerConteneur` | container: WasteContainer | WasteContainer | Crée un nouveau conteneur |
| `modifierConteneur` | id: String, container: WasteContainer | WasteContainer | Modifie un conteneur |
| `supprimerConteneur` | id: String | void | Supprime un conteneur |
| `validerLocalisation` | lat: double, lon: double, municipality: String | boolean | Vérifie que la position est dans le rayon |

---

### C03 : OptimisateurTournees

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | C03 |
| **Nom** | OptimisateurTournees |
| **Stéréotype** | `<<control>>` |
| **Responsabilité** | Création et optimisation des tournées |
| **UC associés** | UC06 |

#### Opérations

| Opération | Paramètres | Retour | Description |
|-----------|------------|--------|-------------|
| `creerTourneeManuelle` | vehicleId: String, containerIds: List, employeeIds: List | Route | Crée une tournée manuelle |
| `calculerDistance` | lat1: double, lon1: double, lat2: double, lon2: double | double | Calcul Haversine |
| `calculerDuree` | distance: double, nbContainers: int | int | Estime la durée |
| `validerCapacite` | vehicleId: String, containerIds: List | boolean | Vérifie la capacité |
| `genererStops` | containerIds: List | List\<RouteStop\> | Génère les arrêts ordonnés |
| `optimiserItineraire` | stops: List\<RouteStop\> | List\<RouteStop\> | Algorithme plus proche voisin |

---

### C04 : GenerateurRecommandations

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | C04 |
| **Nom** | GenerateurRecommandations |
| **Stéréotype** | `<<control>>` |
| **Responsabilité** | Générer des recommandations de tournées optimisées |
| **UC associés** | UC07 |

#### Opérations

| Opération | Paramètres | Retour | Description |
|-----------|------------|--------|-------------|
| `genererRecommandations` | municipality: String | List\<Route\> | Génère les recommandations |
| `identifierConteneursUrgents` | municipality: String | List\<WasteContainer\> | Conteneurs >80% |
| `appliquerAlgorithmeBinPacking` | containers: List, vehicles: List | List\<Route\> | Algorithme greedy |
| `calculerMetriques` | route: Route | RouteMetrics | Calcule distance, durée, CO2 |

---

### C05 : MoteurSimulation

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | C05 |
| **Nom** | MoteurSimulation |
| **Stéréotype** | `<<control>>` |
| **Responsabilité** | Gérer le temps simulé et les mises à jour automatiques |
| **UC associés** | UC15 |

> **⚠️ Note** : Fonctionnalité de **DÉMONSTRATION** pour le professeur. Pas un acteur du système réel.

#### Opérations

| Opération | Paramètres | Retour | Description |
|-----------|------------|--------|-------------|
| `demarrerSimulation` | speed: int | void | Démarre la simulation |
| `pauseSimulation` | - | void | Met en pause |
| `avancerTemps` | - | void | Avance d'un tick |
| `mettreAJourRemplissageConteneurs` | - | void | Actualise les fillLevel |
| `verifierProgressionTournees` | - | void | Avance les routes actives |
| `completerTourneesFinies` | - | void | Marque COMPLETED les routes terminées |

---

### C06 : GestionnaireSignalements

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | C06 |
| **Nom** | GestionnaireSignalements |
| **Stéréotype** | `<<control>>` |
| **Responsabilité** | Gérer les signalements citoyens |
| **UC associés** | UC11, UC21, UC22, UC23 |

#### Opérations

| Opération | Paramètres | Retour | Description |
|-----------|------------|--------|-------------|
| `creerSignalement` | report: Report | Report | Crée un signalement |
| `listerSignalements` | status: String | List\<Report\> | Liste les signalements |
| `approuverSignalement` | id: String | Report | Approuve un signalement |
| `rejeterSignalement` | id: String | Report | Rejette un signalement |
| `traiterDemandeNouveauConteneur` | report: Report | WasteContainer | Crée un conteneur suite à demande |

---

### C07 : MarshallerXML / UnmarshallerXML

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | C07 |
| **Nom** | MarshallerXML / UnmarshallerXML |
| **Stéréotype** | `<<control>>` |
| **Responsabilité** | Sérialisation/désérialisation XML avec JAXB |
| **UC associés** | UC13, UC14 |

#### Opérations

| Opération | Paramètres | Retour | Description |
|-----------|------------|--------|-------------|
| `sauvegarderEntites` | entities: List, filePath: String | void | Marshalling vers XML |
| `chargerEntites` | filePath: String, classType: Class | List\<Entity\> | Unmarshalling depuis XML |
| `validerFormatXML` | file: File | boolean | Valide la structure XML |

---

## 4. Classes Frontière (Boundary)

Les classes Boundary représentent les interfaces avec les acteurs (interfaces utilisateur et API).

---

### B01 : InterfaceConnexion

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | B01 |
| **Nom** | InterfaceConnexion |
| **Stéréotype** | `<<boundary>>` |
| **Responsabilité** | Page de connexion (frontend) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `username` | String | Input identifiant |
| `password` | String | Input mot de passe |
| `errorMessage` | String | Message d'erreur affiché |

#### Opérations

| Opération | Description |
|-----------|-------------|
| `afficherFormulaire()` | Affiche le formulaire de login |
| `validerSaisie()` | Valide les champs avant envoi |
| `envoyerCredentials()` | Envoie les credentials au Control |
| `afficherErreur(message)` | Affiche un message d'erreur |

#### Flux d'Interaction

```
Acteur → B01 (InterfaceConnexion) → C01 (GestionnaireAuthentification) → E05 (Employee)
```

---

### B02 : InterfaceGestionConteneurs

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | B02 |
| **Nom** | InterfaceGestionConteneurs |
| **Stéréotype** | `<<boundary>>` |
| **Responsabilité** | Interface CRUD conteneurs (page React Containers.tsx) |

#### Opérations

| Opération | Description |
|-----------|-------------|
| `afficherListe()` | Affiche le tableau des conteneurs |
| `afficherFormulaireAjout()` | Ouvre le modal d'ajout |
| `envoyerCreation(container)` | Crée un conteneur |
| `envoyerModification(id, container)` | Modifie un conteneur |
| `envoyerSuppression(id)` | Supprime un conteneur |

#### Flux d'Interaction

```
Gestionnaire → B02 → C02 (GestionnaireConteneurs) → E01 (WasteContainer)
```

---

### B03 : InterfaceCreationTournee

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | B03 |
| **Nom** | InterfaceCreationTournee |
| **Stéréotype** | `<<boundary>>` |
| **Responsabilité** | Page de création manuelle de tournée (RouteOptimization.tsx) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `conteneursSelectionnes` | List\<String\> | IDs des conteneurs sélectionnés |
| `vehiculeChoisi` | String | ID du véhicule |
| `employesChoisis` | List\<String\> | IDs des employés |

#### Opérations

| Opération | Description |
|-----------|-------------|
| `afficherCarteSelection()` | Carte cliquable pour sélection |
| `afficherListeVehicules()` | Dropdown véhicules disponibles |
| `afficherListeEmployes()` | Multi-select employés |
| `envoyerCreationTournee()` | Crée la tournée |

#### Flux d'Interaction

```
Gestionnaire → B03 → C03 (OptimisateurTournees) → E02 (Route)
```

---

### B04 : PanneauControleSimulation

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | B04 |
| **Nom** | PanneauControleSimulation |
| **Stéréotype** | `<<boundary>>` |
| **Responsabilité** | Interface de contrôle de la simulation (SimulationControls.tsx) |

#### Attributs

| Nom | Type | Description |
|-----|------|-------------|
| `vitesseActuelle` | int | Multiplicateur de vitesse (1, 2, 5, 60) |
| `tempsSimule` | LocalDateTime | Temps simulé actuel |
| `enCours` | boolean | Simulation en cours ou en pause |

#### Opérations

| Opération | Description |
|-----------|-------------|
| `demarrer(speed)` | Démarre la simulation |
| `pause()` | Met en pause |
| `changerVitesse(speed)` | Change la vitesse |
| `afficherTempsSimule()` | Affiche HH:MM simulé |

#### Flux d'Interaction

```
Gestionnaire → B04 → C05 (MoteurSimulation)
```

---

### B05 : TableauBordChauffeur

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | B05 |
| **Nom** | TableauBordChauffeur |
| **Stéréotype** | `<<boundary>>` |
| **Responsabilité** | Tableau de bord du chauffeur (DriverDashboard.tsx) |

#### Opérations

| Opération | Description |
|-----------|-------------|
| `afficherTourneeActive()` | Affiche la route assignée |
| `afficherItineraire()` | Carte avec polyline |
| `afficherProgression()` | Barre de progression X/Y |

#### Flux d'Interaction

```
Chauffeur → B05 → (lecture) E02 (Route)
```

---

### B06 : CartePublique

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | B06 |
| **Nom** | CartePublique |
| **Stéréotype** | `<<boundary>>` |
| **Responsabilité** | Carte interactive pour citoyens (CitizenPortal.tsx) |

#### Opérations

| Opération | Description |
|-----------|-------------|
| `afficherCarte()` | Initialise Leaflet |
| `afficherMarqueurs()` | Ajoute les marqueurs colorés |
| `afficherPopup(containerId)` | Popup de détail |
| `filtrerParType(type)` | Filtre les marqueurs |

#### Flux d'Interaction

```
Citoyen → B06 → (lecture) E01 (WasteContainer)
```

---

### B07 : FormulaireSignalement

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | B07 |
| **Nom** | FormulaireSignalement |
| **Stéréotype** | `<<boundary>>` |
| **Responsabilité** | Formulaire de signalement citoyen |

#### Opérations

| Opération | Description |
|-----------|-------------|
| `afficherFormulaire()` | Affiche les champs |
| `validerSaisie()` | Valide avant envoi |
| `envoyerSignalement()` | Soumet le signalement |

#### Flux d'Interaction

```
Citoyen → B07 → C06 (GestionnaireSignalements) → E06 (Report)
```

---

### B08 : ControllerREST

#### Fiche d'Identité

| Attribut | Valeur |
|----------|--------|
| **Identifiant** | B08 |
| **Nom** | ControllerREST (ContainerController, RouteController, etc.) |
| **Stéréotype** | `<<boundary>>` |
| **Responsabilité** | Points d'entrée API REST (backend Spring Boot) |

#### Endpoints Principaux

| Controller | Endpoint | Méthodes |
|------------|----------|----------|
| ContainerController | `/api/containers` | GET, POST, PUT, DELETE |
| VehicleController | `/api/vehicles` | GET, POST, PUT, DELETE |
| EmployeeController | `/api/employees` | GET, POST, PUT, DELETE |
| RouteController | `/api/routes` | GET, POST, PUT, DELETE |
| SimulationController | `/api/simulation` | GET, POST |
| ReportController | `/api/reports` | GET, POST, PUT |

#### Flux d'Interaction

```
Frontend (HTTP/JSON) → B08 (REST Controllers) → Services (Control) → Repositories → XML
```

---

## 5. Tableau Récapitulatif

### Classes Entity

| ID | Nom | Persistance | UC |
|----|-----|-------------|-----|
| E01 | WasteContainer | containers.xml | UC03, UC06, UC20 |
| E02 | Route | routes.xml | UC06-09, UC17-18 |
| E03 | RouteStop | routes.xml (embarqué) | UC06 |
| E04 | Vehicle | vehicles.xml | UC04, UC06 |
| E05 | Employee | employees.xml | UC01, UC05, UC16 |
| E06 | Report | reports.xml | UC11, UC21-24 |
| E07 | MunicipalitySettings | municipalities.xml | UC12 |

### Classes Control

| ID | Nom | UC principaux |
|----|-----|---------------|
| C01 | GestionnaireAuthentification | UC01, UC16 |
| C02 | GestionnaireConteneurs | UC03 |
| C03 | OptimisateurTournees | UC06 |
| C04 | GenerateurRecommandations | UC07 |
| C05 | MoteurSimulation | UC15 |
| C06 | GestionnaireSignalements | UC11, UC21-24 |
| C07 | MarshallerXML | UC13, UC14 |

### Classes Boundary

| ID | Nom | Portail |
|----|-----|---------|
| B01 | InterfaceConnexion | Tous |
| B02 | InterfaceGestionConteneurs | Gestionnaire |
| B03 | InterfaceCreationTournee | Gestionnaire |
| B04 | PanneauControleSimulation | Gestionnaire |
| B05 | TableauBordChauffeur | Chauffeur |
| B06 | CartePublique | Citoyen |
| B07 | FormulaireSignalement | Citoyen |
| B08 | ControllerREST | Backend |

---

## 6. Règles de Nommage et Conventions

| Type | Convention | Exemple |
|------|------------|---------|
| **Entités** | Nom singulier, anglais | WasteContainer, Route |
| **Contrôles** | Préfixe action | Gestionnaire, Optimisateur, Générateur, Moteur |
| **Frontières** | Préfixe UI | Interface, Panneau, Formulaire, Tableau |
| **Attributs** | camelCase | fillLevel, assignedVehicleId |
| **Persistance** | Annotation | @XmlRootElement |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Phase Analyse*
