# Chapitre 3 : Analyse (Phase d'Élaboration UP)

## 3.1 Analyse Architecturale

### Vue d'Ensemble

Le système EcoWaste Manager adopte une **architecture en couches** suivant le pattern MVC (Model-View-Controller) adapté aux technologies web modernes.

```
┌─────────────────────────────────────────────────────────────────────┐
│                         FRONTEND (React)                             │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐   │
│  │  Pages  │  │Component│  │Services │  │ Contexts│  │  Utils  │   │
│  └─────────┘  └─────────┘  └─────────┘  └─────────┘  └─────────┘   │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ HTTP/REST (JSON)
┌───────────────────────────────▼─────────────────────────────────────┐
│                         BACKEND (Spring Boot)                        │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                      COUCHE CONTRÔLEUR                       │    │
│  │  AdminController │ ContainerController │ RouteController │...│    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                       COUCHE SERVICE                         │    │
│  │  SimulationService │ OptimizationService │ RouteRecommend...│    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                      COUCHE REPOSITORY                       │    │
│  │  JAXBRepositoryImpl<T> │ ContainerRepo │ RouteRepo │ ...    │    │
│  └─────────────────────────────────────────────────────────────┘    │
│  ┌─────────────────────────────────────────────────────────────┐    │
│  │                       COUCHE MODÈLE                          │    │
│  │  Route │ Vehicle │ Employee │ WasteContainer │ Report │ ... │    │
│  └─────────────────────────────────────────────────────────────┘    │
└───────────────────────────────┬─────────────────────────────────────┘
                                │ JAXB (XML)
┌───────────────────────────────▼─────────────────────────────────────┐
│                      PERSISTANCE (Fichiers XML)                      │
│  containers.xml │ vehicles.xml │ employees.xml │ routes.xml │ ...  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 3.2 Ébauche des Classes d'Analyse Manifestes

### Classes Entités (Entity)

| Classe | Stéréotype | Description |
|--------|------------|-------------|
| **Route** | <<entity>> | Représente une tournée de collecte |
| **WasteContainer** | <<entity>> | Représente un conteneur à déchets |
| **Vehicle** | <<entity>> | Représente un véhicule de la flotte |
| **Employee** | <<entity>> | Représente un employé (chauffeur/collecteur) |
| **Admin** | <<entity>> | Représente un administrateur |
| **Report** | <<entity>> | Représente un signalement |
| **RouteStop** | <<entity>> | Représente un arrêt dans une tournée |

### Classes Frontière (Boundary)

| Classe | Stéréotype | Description |
|--------|------------|-------------|
| **LoginPage** | <<boundary>> | Interface de connexion |
| **Dashboard** | <<boundary>> | Tableau de bord administrateur |
| **RouteOptimization** | <<boundary>> | Interface de création de tournées |
| **DriverDashboard** | <<boundary>> | Interface chauffeur |
| **CitizenPortal** | <<boundary>> | Portail citoyen |
| **ContainersPage** | <<boundary>> | Gestion des conteneurs |

### Classes Contrôle (Control)

| Classe | Stéréotype | Description |
|--------|------------|-------------|
| **AdminController** | <<control>> | Gestion authentification admin |
| **RouteController** | <<control>> | Gestion des tournées |
| **ContainerController** | <<control>> | Gestion des conteneurs |
| **SimulationService** | <<control>> | Logique de simulation |
| **RouteRecommendationService** | <<control>> | Génération de tournées optimisées |

---

## 3.3 Ébauche des Paquetages d'Analyse

### Structure des Paquetages

```
EcoWaste Manager
├── 📦 Authentification
│   ├── Admin
│   ├── Employee
│   ├── LoginPage
│   └── AdminController
│
├── 📦 Gestion des Ressources
│   ├── WasteContainer
│   ├── Vehicle
│   ├── Employee
│   ├── ContainersPage
│   ├── Fleet
│   ├── Employees
│   └── Controllers (Container, Vehicle, Employee)
│
├── 📦 Gestion des Tournées
│   ├── Route
│   ├── RouteStop
│   ├── RouteOptimization
│   ├── RouteController
│   ├── OptimizationService
│   └── RouteRecommendationService
│
├── 📦 Exécution des Tournées
│   ├── DriverDashboard
│   ├── DriverHistory
│   └── SimulationService
│
├── 📦 Gestion des Signalements
│   ├── Report
│   ├── CitizenPortal
│   ├── ReportsPage
│   └── ReportController
│
└── 📦 Configuration
    ├── MunicipalitySettings
    ├── Settings
    └── ImportExportController
```

---

## 3.4 Description de l'Architecture

### Couche Présentation (Frontend)

**Technologies** : React 18, TypeScript, Vite, TailwindCSS, Framer Motion

| Composant | Rôle |
|-----------|------|
| **Pages** | Écrans principaux de l'application |
| **Components** | Composants réutilisables (Dashboard, Sidebar, etc.) |
| **Services/api.ts** | Appels HTTP vers le backend |
| **Contexts** | Gestion d'état partagé (LanguageContext) |

### Couche Métier (Backend)

**Technologies** : Spring Boot 3, Java 17, JAXB

| Composant | Rôle |
|-----------|------|
| **Controllers** | Points d'entrée REST API |
| **Services** | Logique métier complexe |
| **Repositories** | Accès aux données XML |
| **Models** | Objets métier annotés JAXB |

### Couche Persistance

**Technologies** : JAXB, Fichiers XML

| Fichier | Contenu |
|---------|---------|
| containers.xml | Liste des conteneurs |
| vehicles.xml | Flotte de véhicules |
| employees.xml | Personnel |
| routes.xml | Tournées |
| reports.xml | Signalements |
| admins.xml | Administrateurs |

---

## 3.5 Exigences Techniques

### Backend
- Java 17+ (LTS)
- Spring Boot 3.x
- JAXB pour sérialisation XML
- CORS configuré pour le frontend

### Frontend
- Node.js 18+
- React 18 avec TypeScript
- Vite comme bundler
- Axios pour les requêtes HTTP

### Communication
- API RESTful
- Format JSON pour les échanges
- Proxy Vite vers localhost:8080

---

*Fin de l'Analyse Architecturale*
