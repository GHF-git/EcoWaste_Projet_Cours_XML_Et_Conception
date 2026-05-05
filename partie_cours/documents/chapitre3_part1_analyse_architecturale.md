# Chapitre 3 - Partie 1 : Analyse Architecturale

---

## Introduction

Ce document présente l'**analyse architecturale** du système EcoWaste Manager selon les principes du **Processus Unifié** (UP). L'objectif est de définir une première ébauche de l'architecture logicielle en identifiant les paquetages et les classes d'analyse en utilisant le modèle de **Jacobson**.

---

## 1. Introduction à l'Analyse Architecturale

### 1.1 Objectifs

L'analyse architecturale vise à :

1. **Définir la structure logicielle** du système avant la conception détaillée
2. **Identifier les responsabilités** de chaque composant
3. **Établir les patterns d'interaction** entre les composants
4. **Préparer la transition** vers la phase de conception

### 1.2 Approche Méthodologique

| Phase | Activité | Livrable |
|-------|----------|----------|
| **Identification** | Repérer les classes d'analyse candidates | Liste des classes |
| **Classification** | Catégoriser selon Jacobson (BCE) | Classes typées |
| **Organisation** | Regrouper en paquetages logiques | Diagramme de paquetages |
| **Validation** | Vérifier les règles de collaboration | Architecture validée |

### 1.3 Modèle BCE de Jacobson

Le modèle **BCE** (Boundary-Control-Entity) de Ivar Jacobson propose trois catégories de classes d'analyse :

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  ACTEUR                                                             │
│     ↓                                                               │
│  ┌─────────┐      ┌─────────┐      ┌─────────┐                     │
│  │ Boundary│ ───► │ Control │ ───► │ Entity  │                     │
│  │    ○─   │      │    ○↻   │      │    ○_   │                     │
│  └─────────┘      └─────────┘      └─────────┘                     │
│   Interface        Logique          Données                         │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Classes d'Analyse de Jacobson

### 2.1 Classes Frontière (Boundary)

#### Définition

Les classes **Boundary** (Frontière) représentent les points d'interaction entre le système et les acteurs externes (humains ou systèmes).

#### Caractéristiques

| Aspect | Description |
|--------|-------------|
| **Rôle** | Interface avec l'extérieur du système |
| **Interactions** | Reçoit les requêtes, présente les résultats |
| **Durée de vie** | Liée à la session utilisateur ou à la requête |
| **Persistance** | Non persistante |

#### Notation UML

```
    ○─
   ╱│╲
    │
```

Représentation alternative : Stéréotype `<<boundary>>`

#### Exemples dans EcoWaste Manager

| Classe Boundary | Description | Acteur concerné |
|-----------------|-------------|-----------------|
| `PageConnexion` | Formulaire d'authentification | Tous |
| `TableauBord` | Interface dashboard gestionnaire | Gestionnaire |
| `PageConteneurs` | Interface CRUD conteneurs | Gestionnaire |
| `PageOptimisation` | Interface création tournées | Gestionnaire |
| `CarteInteractive` | Composant carte Leaflet | Tous |
| `PortailChauffeur` | Interface chauffeur | Chauffeur |
| `PortailCitoyen` | Interface publique | Citoyen |
| `EndpointContainers` | API REST /api/containers | Systèmes externes |
| `EndpointRoutes` | API REST /api/routes | Systèmes externes |

### 2.2 Classes Entité (Entity)

#### Définition

Les classes **Entity** (Entité) représentent les concepts métier persistants du domaine.

#### Caractéristiques

| Aspect | Description |
|--------|-------------|
| **Rôle** | Modéliser les données métier |
| **Persistance** | Persistantes (stockées en XML) |
| **Logique** | Logique métier minimale (getters, setters, validations simples) |
| **Durée de vie** | Indépendante des sessions |

#### Notation UML

```
    ○
   ╱│╲
   ───
```

Représentation alternative : Stéréotype `<<entity>>`

#### Exemples dans EcoWaste Manager

| Classe Entity | Attributs principaux | Fichier XML |
|---------------|---------------------|-------------|
| `WasteContainer` | id, type, capacity, fillLevel, latitude, longitude | `containers.xml` |
| `Vehicle` | id, licensePlate, type, capacity, status | `vehicles.xml` |
| `Employee` | id, firstName, lastName, role, status, email | `employees.xml` |
| `Route` | id, vehicleId, employeeIds, stops, status, startTime | `routes.xml` |
| `Municipality` | id, name, centerLat, centerLng, radius | `municipalities.xml` |
| `Report` | id, type, containerId, description, status, email | `reports.xml` |
| `SimulationState` | currentTime, speedMultiplier, isRunning | `simulation_state.xml` |

#### Attributs Type Entity

```java
@XmlRootElement(name = "container")
public class WasteContainer {
    private String id;                    // UUID
    private WasteType type;               // Enum
    private double capacity;              // kg
    private double fillLevel;             // 0-100%
    private double latitude;              // Coordonnée
    private double longitude;             // Coordonnée
    private double fillRate;              // %/minute simulée
    private String municipalityId;        // Référence
    // Getters, setters, annotations JAXB
}
```

### 2.3 Classes Contrôle (Control)

#### Définition

Les classes **Control** (Contrôle) coordonnent l'exécution des cas d'utilisation et encapsulent la logique métier.

#### Caractéristiques

| Aspect | Description |
|--------|-------------|
| **Rôle** | Orchestrer les interactions entre Boundary et Entity |
| **Logique** | Logique métier complexe, règles de gestion |
| **État** | Généralement sans état propre (stateless) |
| **Durée de vie** | Durée du cas d'utilisation |

#### Notation UML

```
    ↻
   ○
   │
```

Représentation alternative : Stéréotype `<<control>>`

#### Exemples dans EcoWaste Manager

| Classe Control | Responsabilité | UC associés |
|----------------|----------------|-------------|
| `GestionnaireAuthentification` | Valider credentials, créer session | UC01, UC16 |
| `ControleurConteneurs` | CRUD conteneurs, validation géo | UC03 |
| `ControleurVehicules` | CRUD véhicules, gestion statuts | UC04 |
| `ControleurEmployes` | CRUD employés, assignation | UC05 |
| `ControleurOptimisation` | Création et optimisation routes | UC06, UC07, UC08 |
| `ControleurSimulation` | Boucle simulation, mise à jour temps | UC15 |
| `ControleurSignalements` | Traitement des rapports citoyens | UC11, UC21-24 |
| `ControleurImportExport` | Import/export XML | UC13, UC14 |
| `CalculateurHaversine` | Calcul de distances géodésiques | Support |

#### Opérations Type Control

```java
@Service
public class OptimizationService {  // Control
    
    public Route createManualRoute(
        List<String> containerIds,
        String vehicleId,
        List<String> employeeIds
    ) {
        // 1. Valider disponibilité véhicule
        // 2. Valider disponibilité employés
        // 3. Calculer poids total
        // 4. Vérifier capacité
        // 5. Calculer itinéraire optimal
        // 6. Créer et persister la route
        return route;
    }
    
    public List<Route> generateRecommendations() {
        // Algorithme greedy bin-packing
    }
}
```

---

## 3. Règles de Collaboration

Les classes d'analyse suivent des règles strictes de collaboration pour garantir une architecture propre.

### 3.1 Les Quatre Règles Fondamentales

```
┌────────────────────────────────────────────────────────────────────────┐
│                         RÈGLES DE COLLABORATION                        │
├────────────────────────────────────────────────────────────────────────┤
│                                                                        │
│  R1: Acteur ──────────────► Boundary UNIQUEMENT                       │
│                                                                        │
│  R2: Boundary ─────────────► Control (ou autre Boundary)              │
│                                                                        │
│  R3: Control ──────────────► Boundary, Entity, autre Control          │
│                                                                        │
│  R4: Entity ───────────────► Entity UNIQUEMENT                        │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘
```

### 3.2 Détail des Règles

| Règle | Description | Justification |
|-------|-------------|---------------|
| **R1** | Les acteurs interagissent uniquement avec les Boundary | Encapsulation de l'interface |
| **R2** | Les Boundary délèguent aux Control | Séparation présentation/logique |
| **R3** | Les Control coordonnent tout | Point central de logique métier |
| **R4** | Les Entity n'accèdent pas aux Boundary/Control | Indépendance des données |

### 3.3 Diagramme des Interactions Autorisées

```
                    ┌─────────────┐
                    │   ACTEUR    │
                    └──────┬──────┘
                           │ R1
                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    BOUNDARY (Frontière)                               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                   │
│  │ PageLogin   │  │ PageDashboard│  │ EndpointAPI │                   │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                   │
│         └────────────────┼────────────────┘                           │
│                          │ R2                                         │
└──────────────────────────│────────────────────────────────────────────┘
                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    CONTROL (Contrôle)                                 │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                   │
│  │ AuthService │  │ RouteService│  │ SimService  │                   │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘                   │
│         └────────────────┼────────────────┘                           │
│                          │ R3                                         │
└──────────────────────────│────────────────────────────────────────────┘
                           ▼
┌──────────────────────────────────────────────────────────────────────┐
│                    ENTITY (Entité)                                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐                   │
│  │ Container   │◄─┤   Route     │──►│  Vehicle   │                   │
│  └─────────────┘  └─────────────┘  └─────────────┘                   │
│                          ▲ R4                                         │
│                          │                                            │
│                   ┌─────────────┐                                     │
│                   │  Employee   │                                     │
│                   └─────────────┘                                     │
└──────────────────────────────────────────────────────────────────────┘
```

### 3.4 Interactions Interdites

| Depuis | Vers | Pourquoi interdit |
|--------|------|-------------------|
| Acteur | Control | Pas d'accès direct à la logique |
| Acteur | Entity | Pas d'accès direct aux données |
| Boundary | Entity | Éviter couplage présentation/données |
| Entity | Boundary | Entités indépendantes de l'interface |
| Entity | Control | Entités passives, pas de logique |

---

## 4. Application au Projet EcoWaste Manager

### 4.1 Architecture 3-Tiers

Le projet EcoWaste Manager suit une architecture **3-tiers** qui s'aligne naturellement avec le modèle BCE.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         CLIENT (Navigateur)                          │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                    FRONTEND (React)                              ││
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          ││
│  │  │    Pages     │  │  Components  │  │   Services   │ BOUNDARY  ││
│  │  │  (Boundary)  │  │  (Boundary)  │  │  (Boundary)  │          ││
│  │  └──────────────┘  └──────────────┘  └──────────────┘          ││
│  └─────────────────────────────────────────────────────────────────┘│
│                                │                                     │
│                                │ HTTP (REST API)                     │
│                                ▼                                     │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                    BACKEND (Spring Boot)                         ││
│  │                                                                  ││
│  │  ┌──────────────┐                                               ││
│  │  │  Controller  │ BOUNDARY (endpoints REST)                     ││
│  │  └──────┬───────┘                                               ││
│  │         │                                                        ││
│  │  ┌──────▼───────┐                                               ││
│  │  │   Service    │ CONTROL (logique métier)                      ││
│  │  └──────┬───────┘                                               ││
│  │         │                                                        ││
│  │  ┌──────▼───────┐  ┌──────────────┐                             ││
│  │  │  Repository  │  │    Model     │ ENTITY (données)           ││
│  │  └──────┬───────┘  └──────────────┘                             ││
│  │         │                                                        ││
│  └─────────│────────────────────────────────────────────────────────┘│
│            │                                                         │
│            ▼                                                         │
├─────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────────┐│
│  │                    PERSISTANCE (Fichiers XML)                    ││
│  │  containers.xml  vehicles.xml  employees.xml  routes.xml       ││
│  └─────────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────────┘
```

### 4.2 Mapping BCE vers Architecture Technique

| Catégorie BCE | Backend (Spring Boot) | Frontend (React) |
|---------------|----------------------|------------------|
| **Boundary** | `@RestController` | Pages, Components, API Services |
| **Control** | `@Service` | Contexts, Hooks métier |
| **Entity** | `@XmlRootElement` (Models), `@Repository` | - |

### 4.3 Organisation Backend (Spring Boot)

#### Structure des Packages

```
backend/src/main/java/com/ecowaste/manager/
├── controller/          # BOUNDARY (REST endpoints)
│   ├── ContainerController.java
│   ├── VehicleController.java
│   ├── EmployeeController.java
│   ├── RouteController.java
│   ├── SimulationController.java
│   └── ReportController.java
│
├── service/             # CONTROL (logique métier)
│   ├── WasteContainerService.java
│   ├── VehicleService.java
│   ├── EmployeeService.java
│   ├── RouteService.java
│   ├── OptimizationService.java
│   ├── SimulationService.java
│   └── MunicipalityService.java
│
├── repository/          # ENTITY (accès données)
│   ├── WasteContainerRepository.java
│   ├── VehicleRepository.java
│   ├── EmployeeRepository.java
│   ├── RouteRepository.java
│   └── MunicipalityRepository.java
│
└── model/               # ENTITY (modèles JAXB)
    ├── WasteContainer.java
    ├── Vehicle.java
    ├── Employee.java
    ├── Route.java
    ├── Municipality.java
    └── enums/
        ├── WasteType.java
        ├── VehicleStatus.java
        └── RouteStatus.java
```

### 4.4 Organisation Frontend (React)

#### Structure des Dossiers

```
frontend/src/
├── pages/               # BOUNDARY (interfaces utilisateur)
│   ├── Dashboard.tsx
│   ├── Containers.tsx
│   ├── Vehicles.tsx
│   ├── Employees.tsx
│   ├── RouteOptimization.tsx
│   ├── LoginPage.tsx
│   └── citizen/
│       └── CitizenPortal.tsx
│
├── components/          # BOUNDARY (composants réutilisables)
│   ├── MapComponent.tsx
│   ├── DataTable.tsx
│   ├── SimulationControls.tsx
│   └── Sidebar.tsx
│
├── services/            # BOUNDARY (communication API)
│   ├── containerService.ts
│   ├── vehicleService.ts
│   ├── routeService.ts
│   └── simulationService.ts
│
├── contexts/            # CONTROL (gestion d'état)
│   ├── AuthContext.tsx
│   ├── SimulationContext.tsx
│   └── MunicipalityContext.tsx
│
└── types/               # ENTITY (interfaces TypeScript)
    ├── Container.ts
    ├── Vehicle.ts
    └── Route.ts
```

---

## 5. Synthèse

### Tableau Récapitulatif des Classes d'Analyse

| Catégorie | Backend | Frontend | Total |
|-----------|:-------:|:--------:|:-----:|
| **Boundary** | 6 Controllers | 8 Pages + 6 Services | 20 |
| **Control** | 7 Services | 3 Contexts | 10 |
| **Entity** | 6 Models + 5 Repos | 6 Types | 17 |
| **Total** | 24 | 23 | **47** |

### Points Clés

1. **Séparation claire** : Chaque couche a une responsabilité unique
2. **Indépendance des Entity** : Les modèles ne dépendent pas de l'interface
3. **Control centralisé** : La logique métier est dans les Services
4. **Boundary multiple** : Frontend et Backend ont leurs propres Boundary

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Phase Analyse*
