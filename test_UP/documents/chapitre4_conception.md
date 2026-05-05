# Chapitre 4 : Conception et Implémentation (Phase Construction UP)

## 4.1 Modèle Conceptuel

### Vue d'Ensemble du Domaine

Le modèle conceptuel d'EcoWaste Manager repose sur les entités métier suivantes et leurs interrelations :

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           MODÈLE CONCEPTUEL                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│   ┌──────────┐        utilise         ┌──────────┐                          │
│   │ Vehicle  │◄───────────────────────│  Route   │                          │
│   └──────────┘                        └────┬─────┘                          │
│        │                                   │                                 │
│        │                                   │ assigne                         │
│        │                                   ▼                                 │
│        │                            ┌──────────┐                            │
│        │                            │ Employee │                            │
│        │                            └──────────┘                            │
│        │                                   │                                 │
│        │                                   │ géré par                        │
│        │                                   ▼                                 │
│        │      collecte              ┌──────────┐        gère                │
│        └───────────────────────────►│  Admin   │◄───────────────────┐       │
│                                     └──────────┘                     │       │
│                                          │                           │       │
│              ┌───────────────────────────┼───────────────────────────┤       │
│              │                           │                           │       │
│              ▼                           ▼                           ▼       │
│       ┌──────────────┐            ┌──────────┐              ┌────────────┐  │
│       │WasteContainer│            │  Report  │              │Municipality│  │
│       └──────────────┘            └──────────┘              │  Settings  │  │
│                                        ▲                    └────────────┘  │
│                                        │                                     │
│                                        │ signale                             │
│                                        │                                     │
│                                   ┌──────────┐                              │
│                                   │ Citizen  │                              │
│                                   └──────────┘                              │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 4.2 Vues Statiques

### Relations entre Entités

| Entité Source | Relation | Entité Cible | Cardinalité |
|---------------|----------|--------------|-------------|
| Route | utilise | Vehicle | N:1 |
| Route | assigne | Employee | N:2 |
| Route | collecte | WasteContainer | N:M |
| Route | contient | RouteStop | 1:N |
| Admin | gère | Vehicle | 1:N |
| Admin | gère | Employee | 1:N |
| Admin | gère | WasteContainer | 1:N |
| Admin | traite | Report | 1:N |
| Citizen | signale | Report | 1:N |

### Attributs Clés par Entité

| Entité | Clé Primaire | Attributs Principaux |
|--------|--------------|----------------------|
| Route | id (UUID) | status, scheduledStartTime, estimatedDuration |
| Vehicle | id (UUID) | plateNumber, status, capacity |
| Employee | id (UUID) | name, role, status, email |
| WasteContainer | id (UUID) | type, fillLevel, latitude, longitude |
| Admin | id (UUID) | username, municipality |
| Report | id (UUID) | type, status, timestamp |

---

## 4.3 Vues Dynamiques

### Flux de Données Principal

```
1. SURVEILLANCE
   Conteneurs → [fillLevel augmente] → Seuil atteint (>50%)

2. PLANIFICATION
   Admin → [sélectionne ressources] → Route créée (SCHEDULED)

3. ACTIVATION
   SimulationService → [heure atteinte] → Route (ACTIVE)

4. EXÉCUTION
   Route → [progression] → RouteStops vidés

5. COMPLÉTION
   Route (COMPLETED) → [libération ressources] → Véhicule/Employés (AVAILABLE)
```

---

## 4.4 Conception Architecturale selon UP

### Organisation en Couches

| Couche | Responsabilité | Technologies |
|--------|----------------|--------------|
| **Présentation** | Interface utilisateur, validation côté client | React, TypeScript |
| **Application** | Orchestration des cas d'utilisation | Spring Controllers |
| **Domaine** | Logique métier, règles de gestion | Spring Services |
| **Infrastructure** | Persistance, communication | JAXB, XML Files |

### Packages Backend

```
com.ecowaste.manager
├── config/
│   ├── WebConfig.java          # Configuration CORS
│   └── JaxbConfig.java         # Configuration JAXB
├── controller/
│   ├── AdminController.java
│   ├── ContainerController.java
│   ├── EmployeeController.java
│   ├── VehicleController.java
│   ├── RouteController.java
│   ├── ReportController.java
│   ├── SimulationController.java
│   ├── MunicipalityController.java
│   └── ImportExportController.java
├── service/
│   ├── SimulationService.java
│   ├── OptimizationService.java
│   ├── RouteRecommendationService.java
│   ├── MunicipalityService.java
│   └── StatisticsService.java
├── repository/
│   ├── AdminRepository.java
│   ├── ContainerRepository.java
│   ├── EmployeeRepository.java
│   ├── VehicleRepository.java
│   ├── RouteRepository.java
│   └── ReportRepository.java
└── model/
    ├── Admin.java
    ├── Employee.java
    ├── Vehicle.java
    ├── VehicleStatus.java
    ├── WasteContainer.java
    ├── WasteType.java
    ├── Route.java
    ├── RouteStop.java
    ├── Report.java
    └── MunicipalitySettings.java
```

### Packages Frontend

```
frontend/src/
├── components/
│   ├── Dashboard.tsx
│   ├── Sidebar.tsx
│   ├── Header.tsx
│   └── ...
├── pages/
│   ├── LoginPage.tsx
│   ├── RouteOptimization.tsx
│   ├── Containers.tsx
│   ├── Fleet.tsx
│   ├── Employees.tsx
│   ├── DriverDashboard.tsx
│   ├── CitizenPortal.tsx
│   └── ...
├── services/
│   └── api.ts
├── contexts/
│   └── LanguageContext.tsx
└── i18n/
    └── translations.ts
```

---

## 4.5 Validation des Modèles

### Cohérence des Données

| Règle | Validation |
|-------|------------|
| Unicité des IDs | UUID généré automatiquement |
| Intégrité référentielle | Vérification avant suppression |
| Contrainte de capacité | Calcul dynamique frontend + backend |
| Contrainte 2 employés | Validation obligatoire |

### Tests de Validation

| Type | Couverture |
|------|------------|
| Unitaires | Services, Repositories |
| Intégration | Controllers (API REST) |
| E2E | Flux complets (frontend → backend) |

---

*Fin du Chapitre 4 - Conception*
