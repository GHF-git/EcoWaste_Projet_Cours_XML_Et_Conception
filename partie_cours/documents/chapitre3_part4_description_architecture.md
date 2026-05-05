# Chapitre 3 - Partie 4 : Description de l'Architecture

---

## Introduction

Ce document décrit l'**architecture logicielle** complète du système EcoWaste Manager. Il présente les choix architecturaux, l'organisation en couches, les technologies utilisées et les patterns de conception appliqués.

---

## 1. Vue d'Ensemble de l'Architecture

### 1.1 Style Architectural Principal

Le système EcoWaste Manager suit une **architecture 3-tiers client-serveur** :

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         ARCHITECTURE 3-TIERS                            │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐   │
│  │                    TIER 1 : PRÉSENTATION                         │   │
│  │                     Frontend React/TypeScript                    │   │
│  │         • Pages JSX/TSX    • Composants UI    • Services API    │   │
│  └────────────────────────────────┬────────────────────────────────┘   │
│                                   │                                     │
│                          HTTP/REST (JSON)                               │
│                                   │                                     │
│  ┌────────────────────────────────▼────────────────────────────────┐   │
│  │                   TIER 2 : LOGIQUE MÉTIER                        │   │
│  │                    Backend Spring Boot (Java 21)                 │   │
│  │       • Controllers REST    • Services    • Repositories        │   │
│  └────────────────────────────────┬────────────────────────────────┘   │
│                                   │                                     │
│                           JAXB (XML)                                    │
│                                   │                                     │
│  ┌────────────────────────────────▼────────────────────────────────┐   │
│  │                    TIER 3 : PERSISTANCE                          │   │
│  │                      Fichiers XML (JAXB 4.0)                     │   │
│  │     containers.xml | routes.xml | employees.xml | vehicles.xml  │   │
│  └─────────────────────────────────────────────────────────────────┘   │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

| Tier | Responsabilité | Technologie |
|------|----------------|-------------|
| **Tier 1** | Présentation et interface utilisateur | React 19, TypeScript, Vite |
| **Tier 2** | Logique métier et services | Spring Boot 3.2.3, Java 21 |
| **Tier 3** | Persistance des données | JAXB 4.0, fichiers XML |

### 1.2 Pattern Architectural Secondaire

Le système utilise une **architecture en couches (Layered Architecture)** au sein du backend :

```
┌─────────────────────────────────────────────────────────────────┐
│                    ARCHITECTURE EN COUCHES                       │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │    COUCHE PRÉSENTATION (Controller)                       │   │
│  │    @RestController • Endpoints REST • Validation HTTP     │   │
│  └────────────────────────────┬─────────────────────────────┘   │
│                               │                                  │
│  ┌────────────────────────────▼─────────────────────────────┐   │
│  │    COUCHE SERVICE (Business Logic)                        │   │
│  │    @Service • Logique métier • Algorithmes                │   │
│  └────────────────────────────┬─────────────────────────────┘   │
│                               │                                  │
│  ┌────────────────────────────▼─────────────────────────────┐   │
│  │    COUCHE REPOSITORY (Accès Données)                      │   │
│  │    @Repository • CRUD • Marshalling XML                   │   │
│  └────────────────────────────┬─────────────────────────────┘   │
│                               │                                  │
│  ┌────────────────────────────▼─────────────────────────────┐   │
│  │    COUCHE PERSISTANCE (Données)                           │   │
│  │    Fichiers XML • backend/data/*.xml                      │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 2. Architecture Backend (Spring Boot)

### 2.1 Organisation en Couches

#### Couche Controller (Présentation/API)

| Aspect | Description |
|--------|-------------|
| **Rôle** | Exposition des endpoints REST |
| **Technologies** | Spring Web (@RestController, @RequestMapping) |
| **Annotations** | @GetMapping, @PostMapping, @PutMapping, @DeleteMapping |

**Classes principales** :

| Controller | Endpoint Base | Description |
|------------|---------------|-------------|
| `ContainerController` | `/api/containers` | CRUD conteneurs |
| `RouteController` | `/api/routes` | Gestion tournées |
| `EmployeeController` | `/api/employees` | CRUD employés |
| `VehicleController` | `/api/vehicles` | CRUD véhicules |
| `SimulationController` | `/api/simulation` | Contrôle simulation |
| `ReportController` | `/api/reports` | Signalements |
| `MunicipalityController` | `/api/municipalities` | Configuration |
| `ImportExportController` | `/api/import`, `/api/export` | Import/Export XML |

**Responsabilités** :
- Réception des requêtes HTTP
- Validation basique des paramètres
- Délégation au layer Service
- Retour des réponses JSON

**Exemple de code** :

```java
@RestController
@RequestMapping("/api/containers")
public class ContainerController {
    
    @Autowired
    private WasteContainerService containerService;
    
    @GetMapping
    public List<WasteContainer> getAllContainers(
            @RequestParam(required = false) String municipality) {
        return containerService.getAllContainers(municipality);
    }
    
    @PostMapping
    public WasteContainer createContainer(@RequestBody WasteContainer container) {
        return containerService.createContainer(container);
    }
}
```

---

#### Couche Service (Logique Métier)

| Aspect | Description |
|--------|-------------|
| **Rôle** | Implémentation de la logique métier |
| **Technologies** | Spring (@Service) |
| **Injection** | @Autowired pour les dépendances |

**Classes principales** :

| Service | Responsabilité |
|---------|----------------|
| `WasteContainerService` | Logique CRUD conteneurs |
| `VehicleService` | Logique CRUD véhicules |
| `EmployeeService` | Logique CRUD employés |
| `RouteService` | Gestion des tournées |
| `OptimizationService` | Algorithmes d'optimisation |
| `SimulationService` | Boucle de simulation |
| `RouteRecommendationService` | Génération recommandations |
| `StatisticsService` | Calcul des statistiques |
| `MunicipalityService` | Gestion municipalités |

**Responsabilités** :
- Orchestration des opérations complexes
- Validation métier (règles de gestion)
- Implémentation des algorithmes (Haversine, bin-packing)
- Coordination entre repositories

**Exemple d'algorithme (Haversine)** :

```java
@Service
public class OptimizationService {
    
    private static final double EARTH_RADIUS = 6371.0; // km
    
    public double calculateDistance(double lat1, double lon1, 
                                    double lat2, double lon2) {
        double dLat = Math.toRadians(lat2 - lat1);
        double dLon = Math.toRadians(lon2 - lon1);
        
        double a = Math.sin(dLat / 2) * Math.sin(dLat / 2) +
                   Math.cos(Math.toRadians(lat1)) * 
                   Math.cos(Math.toRadians(lat2)) *
                   Math.sin(dLon / 2) * Math.sin(dLon / 2);
        
        double c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
        return EARTH_RADIUS * c;
    }
}
```

---

#### Couche Repository (Accès aux Données)

| Aspect | Description |
|--------|-------------|
| **Rôle** | Abstraction de la persistance |
| **Technologies** | Spring (@Repository) + JAXB |
| **Pattern** | Repository pattern avec interface générique |

**Classes principales** :

| Repository | Entité gérée | Fichier XML |
|------------|--------------|-------------|
| `WasteContainerRepository` | WasteContainer | containers.xml |
| `RouteRepository` | Route | routes.xml |
| `EmployeeRepository` | Employee | employees.xml |
| `VehicleRepository` | Vehicle | vehicles.xml |
| `ReportRepository` | Report | reports.xml |
| `MunicipalitySettingsRepository` | MunicipalitySettings | municipality_settings.xml |

**Interface générique** :

```java
public interface XmlRepository<T> {
    List<T> findAll();
    Optional<T> findById(String id);
    T save(T entity);
    void deleteById(String id);
    void saveAll(List<T> entities);
}
```

**Implémentation JAXB** :

```java
@Repository
public class JAXBRepositoryImpl<T> implements XmlRepository<T> {
    
    private final String filePath;
    private final Class<T> entityClass;
    
    protected synchronized List<T> loadFromFile() {
        try {
            JAXBContext context = JAXBContext.newInstance(WrapperClass.class);
            Unmarshaller unmarshaller = context.createUnmarshaller();
            WrapperClass wrapper = (WrapperClass) unmarshaller.unmarshal(
                new File(filePath));
            return wrapper.getItems();
        } catch (JAXBException e) {
            return new ArrayList<>();
        }
    }
    
    protected synchronized void saveToFile(List<T> entities) {
        try {
            JAXBContext context = JAXBContext.newInstance(WrapperClass.class);
            Marshaller marshaller = context.createMarshaller();
            marshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, true);
            marshaller.marshal(new WrapperClass(entities), new File(filePath));
        } catch (JAXBException e) {
            throw new RuntimeException("Erreur sauvegarde XML", e);
        }
    }
}
```

**Responsabilités** :
- CRUD sur fichiers XML
- Marshalling (Java → XML)
- Unmarshalling (XML → Java)
- Thread-safety (synchronized)

---

#### Couche Model (Entités)

| Aspect | Description |
|--------|-------------|
| **Rôle** | Représentation des données métier |
| **Technologies** | JAXB (@XmlRootElement, @XmlAccessorType) |
| **Persistance** | Sérialisation XML automatique |

**Classes principales** :

| Entité | Description |
|--------|-------------|
| `WasteContainer` | Conteneur de déchets |
| `Route` | Tournée de collecte |
| `RouteStop` | Arrêt dans une tournée |
| `Vehicle` | Véhicule de collecte |
| `Employee` | Employé (chauffeur, collecteur) |
| `Report` | Signalement citoyen |
| `MunicipalitySettings` | Configuration municipalité |

**Exemple d'entité JAXB** :

```java
@XmlRootElement(name = "wasteContainer")
@XmlAccessorType(XmlAccessType.FIELD)
public class WasteContainer {
    
    private String id;
    
    @XmlElement(name = "latitude")
    private double latitude;
    
    @XmlElement(name = "longitude")
    private double longitude;
    
    @XmlElement(name = "type")
    private WasteType type;
    
    @XmlElement(name = "fillLevel")
    private double fillLevel;
    
    // Getters et Setters...
}
```

### 2.2 Configuration et Transversal

#### Configuration Spring

| Fichier | Contenu |
|---------|---------|
| `application.properties` | Port serveur, nom application |
| `WebConfig.java` | Configuration CORS |
| `DataInitializer.java` | Données de seed initiales |

**Exemple application.properties** :

```properties
server.port=8080
spring.application.name=ecowaste-manager
```

**Exemple WebConfig (CORS)** :

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "DELETE")
                .allowCredentials(true);
    }
}
```

---

## 3. Architecture Frontend (React)

### 3.1 Organisation Modulaire

```
frontend/src/
├── pages/                 # Pages de l'application
│   ├── LoginPage.tsx
│   ├── Containers.tsx
│   ├── RouteOptimization.tsx
│   ├── Fleet.tsx
│   ├── Employees.tsx
│   ├── Settings.tsx
│   ├── driver/
│   │   └── DriverDashboard.tsx
│   └── citizen/
│       └── CitizenPortal.tsx
│
├── components/            # Composants réutilisables
│   ├── Sidebar.tsx
│   ├── Dashboard.tsx
│   ├── DriverLayout.tsx
│   └── CitizenLayout.tsx
│
├── services/              # Communication API
│   └── api.ts
│
├── contexts/              # État global
│   ├── ThemeContext.tsx
│   └── LanguageContext.tsx
│
├── types/                 # Interfaces TypeScript
│   ├── Container.ts
│   ├── Route.ts
│   └── Vehicle.ts
│
└── utils/                 # Utilitaires
    └── helpers.ts
```

#### Pages

| Aspect | Description |
|--------|-------------|
| **Rôle** | Composants de niveau page |
| **Technologies** | React 19, TypeScript, React Router |
| **Responsabilités** | Structure globale de chaque écran |

#### Components

| Aspect | Description |
|--------|-------------|
| **Rôle** | Composants réutilisables |
| **Exemples** | Sidebar, DataTable, MapComponent |
| **Responsabilités** | Éléments UI modulaires |

#### Services

| Aspect | Description |
|--------|-------------|
| **Rôle** | Communication avec backend |
| **Fichier** | `services/api.ts` |
| **Technologies** | Axios |

**Exemple service API** :

```typescript
import axios from 'axios';

const API_BASE_URL = 'http://localhost:8080/api';

const api = axios.create({
  baseURL: API_BASE_URL,
  headers: {
    'Content-Type': 'application/json',
  },
});

export const containerService = {
  getAll: (municipality?: string) => 
    api.get('/containers', { params: { municipality } }),
  create: (container: Container) => 
    api.post('/containers', container),
  update: (id: string, container: Container) => 
    api.put(`/containers/${id}`, container),
  delete: (id: string) => 
    api.delete(`/containers/${id}`),
};
```

#### Contexts

| Context | Rôle |
|---------|------|
| `ThemeContext` | Gestion thème clair/sombre |
| `LanguageContext` | Gestion i18n (FR/EN) |

### 3.2 Routing Multi-Portail

```
┌─────────────────────────────────────────────────────────────────┐
│                     ARCHITECTURE DE ROUTING                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  /login ──────────────────────► LoginPage                       │
│                                                                  │
│  /manager/* ──────────────────► ManagerLayout (Authentifié)     │
│    ├── /manager/dashboard ────► Dashboard                       │
│    ├── /manager/containers ───► Containers                      │
│    ├── /manager/routes ───────► RouteOptimization               │
│    ├── /manager/fleet ────────► Fleet                           │
│    ├── /manager/employees ────► Employees                       │
│    └── /manager/settings ─────► Settings                        │
│                                                                  │
│  /driver/* ───────────────────► DriverLayout (Authentifié)      │
│    ├── /driver ───────────────► DriverDashboard                 │
│    └── /driver/history ───────► DriverHistory                   │
│                                                                  │
│  /citizen/* ──────────────────► CitizenLayout (Public)          │
│    ├── /citizen ──────────────► CitizenPortal                   │
│    ├── /citizen/reports ──────► MyReports                       │
│    └── /citizen/community ────► Community                       │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 4. Communication Frontend-Backend

### 4.1 Protocol REST/JSON

| Aspect | Valeur |
|--------|--------|
| **Protocol** | HTTP/HTTPS |
| **Format données** | JSON |
| **Base URL** | `http://localhost:8080/api` |

**Endpoints principaux** :

| Méthode | Endpoint | Description |
|---------|----------|-------------|
| GET | `/api/containers` | Liste des conteneurs |
| POST | `/api/containers` | Création conteneur |
| PUT | `/api/containers/{id}` | Modification conteneur |
| DELETE | `/api/containers/{id}` | Suppression conteneur |
| POST | `/api/routes/manual` | Création tournée manuelle |
| POST | `/api/routes/recommend` | Génération recommandations |
| POST | `/api/simulation/start/{speed}` | Démarrage simulation |
| POST | `/api/simulation/stop` | Arrêt simulation |
| GET | `/api/simulation/status` | État simulation |

### 4.2 Gestion des Sessions

| Aspect | Description |
|--------|-------------|
| **Storage** | localStorage |
| **Données** | role, driverId, municipality |
| **Validation** | Côté frontend uniquement |

> **⚠️ Note** : Pour ce projet académique, l'authentification est simplifiée (pas de JWT). En production, une solution sécurisée serait nécessaire.

---

## 5. Persistance des Données

### 5.1 Choix Technologique : XML + JAXB

#### Justification

| Raison | Explication |
|--------|-------------|
| **Exigence académique** | Cours "XML et Sérialisation de Données" |
| **Pédagogique** | Démonstration complète de JAXB |
| **Lisibilité** | Format XML lisible et éditable |
| **Portabilité** | Fichiers indépendants du système |

#### Avantages

- Démonstration de marshalling/unmarshalling
- Format lisible par humains
- Pas de configuration base de données
- Schéma implicite via annotations Java

#### Limitations

| Limitation | Impact |
|------------|--------|
| Scalabilité | Non adapté à >10,000 entités |
| Performance | Chargement complet en mémoire |
| Requêtes | Pas de requêtes complexes (joins) |
| Concurrence | Thread-safety manuelle (synchronized) |

### 5.2 Structure des Fichiers

```
backend/data/
├── containers.xml           # List<WasteContainer>
├── routes.xml               # List<Route>
├── employees.xml            # List<Employee>
├── vehicles.xml             # List<Vehicle>
├── reports.xml              # List<Report>
└── municipality_settings.xml # List<MunicipalitySettings>
```

### 5.3 Exemple de Sérialisation JAXB

**Objet Java** :

```java
@XmlRootElement(name = "wasteContainer")
public class WasteContainer {
    private String id = "uuid-123-456";
    private double latitude = 36.8065;
    private double longitude = 10.1815;
    private WasteType type = WasteType.PLASTIC;
    private double fillLevel = 65.0;
}
```

**XML Résultant** :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ns2:data xmlns:ns2="http://ecowaste.manager/schema">
    <wasteContainer>
        <id>uuid-123-456</id>
        <latitude>36.8065</latitude>
        <longitude>10.1815</longitude>
        <type>PLASTIC</type>
        <fillLevel>65.0</fillLevel>
    </wasteContainer>
</ns2:data>
```

---

## 6. Patterns et Principes de Conception

### 6.1 Design Patterns Utilisés

| Pattern | Utilisation |
|---------|-------------|
| **Repository Pattern** | Abstraction de la persistance XML |
| **Dependency Injection** | Spring IoC Container (@Autowired) |
| **MVC** | Model (JAXB) - View (React) - Controller (REST) |
| **Generic Programming** | `JAXBRepositoryImpl<T>` |
| **Singleton** | Services Spring (scope par défaut) |
| **Observer** | React Context pour état global |

### 6.2 Principes SOLID

| Principe | Application |
|----------|-------------|
| **Single Responsibility** | Séparation Controller/Service/Repository |
| **Open/Closed** | Extension via héritage sans modification |
| **Liskov Substitution** | Interfaces Repository interchangeables |
| **Interface Segregation** | Interfaces spécifiques par domaine |
| **Dependency Inversion** | Dépendance sur interfaces XmlRepository |

---

## 7. Scalabilité et Évolutions Futures

### 7.1 Limitations Actuelles

| Aspect | Limitation |
|--------|------------|
| **Volume données** | XML non adapté à >10,000 entités |
| **Cache** | Pas de mise en cache implémentée |
| **Temps réel** | Polling HTTP (pas de WebSockets) |
| **Sécurité** | Authentification simplifiée |

### 7.2 Pistes d'Amélioration

| Amélioration | Technologie suggérée |
|--------------|---------------------|
| Base de données | PostgreSQL + JPA/Hibernate |
| Cache | Redis |
| Temps réel | WebSockets (Spring WebSocket) |
| Authentification | JWT + Spring Security |
| Scalabilité | Architecture microservices |
| Conteneurisation | Docker + Kubernetes |

---

## 8. Récapitulatif

| Composant | Technologie | Version |
|-----------|-------------|---------|
| **Frontend** | React + TypeScript | 19.x |
| **Backend** | Spring Boot | 3.2.3 |
| **Runtime** | Java | 21 (LTS) |
| **Sérialisation** | JAXB | 4.0.5 |
| **Build Frontend** | Vite | 6.x |
| **Build Backend** | Maven | 3.9+ |
| **Cartographie** | Leaflet.js | 1.9.x |
| **UI Components** | Lucide Icons + shadcn/ui | Latest |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Phase Analyse Architecturale*
