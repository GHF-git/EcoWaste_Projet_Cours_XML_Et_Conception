# Chapitre 3 - Partie 5 : Exigences et Contraintes d'Élaboration

---

## Introduction

Ce document recense les **exigences techniques** et **contraintes d'implémentation** identifiées pendant la phase d'élaboration du projet EcoWaste Manager. Chaque exigence et contrainte possède un identifiant unique pour faciliter la traçabilité.

---

## 1. Exigences Techniques

### 1.1 Exigences sur JAXB

| ID | Exigence | Description |
|----|----------|-------------|
| **EX-JAXB-01** | Annotation @XmlRootElement | Toutes les entités persistantes doivent être annotées avec @XmlRootElement pour permettre la sérialisation XML automatique |
| **EX-JAXB-02** | Accesseur de champs | Utilisation de @XmlAccessorType(XmlAccessType.FIELD) pour accès direct aux champs |
| **EX-JAXB-03** | Wrapper pour listes | Les listes d'entités doivent être encapsulées dans une classe Wrapper (JAXB nécessite un élément racine unique) |
| **EX-JAXB-04** | Version Jakarta 4.0 | Utilisation de Jakarta XML Bind API 4.0.5 compatible Java 21 |

#### Classes concernées par EX-JAXB-01

```java
@XmlRootElement(name = "wasteContainer")
public class WasteContainer { ... }

@XmlRootElement(name = "route")
public class Route { ... }

@XmlRootElement(name = "vehicle")
public class Vehicle { ... }

@XmlRootElement(name = "employee")
public class Employee { ... }

@XmlRootElement(name = "report")
public class Report { ... }

@XmlRootElement(name = "municipalitySettings")
public class MunicipalitySettings { ... }
```

#### Implémentation EX-JAXB-03 (Wrapper)

```java
@XmlRootElement(name = "data")
public class DataWrapper<T> {
    private List<T> items = new ArrayList<>();
    
    @XmlElement(name = "item")
    public List<T> getItems() { return items; }
    public void setItems(List<T> items) { this.items = items; }
}
```

---

### 1.2 Exigences sur Spring Boot

| ID | Exigence | Description |
|----|----------|-------------|
| **EX-SPRING-01** | Version 3.2.3 | Spring Boot 3.2.3 pour compatibilité Java 21 et Jakarta EE |
| **EX-SPRING-02** | Annotations REST | Utilisation des annotations standards (@RestController, @GetMapping, etc.) |
| **EX-SPRING-03** | Configuration CORS | CORS configuré pour développement local (localhost:5173) |
| **EX-SPRING-04** | Injection de dépendances | Utilisation de @Autowired pour l'injection de dépendances |
| **EX-SPRING-05** | Stéréotypes Spring | Respect des stéréotypes (@Controller, @Service, @Repository) |

#### Configuration CORS (EX-SPRING-03)

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/api/**")
                .allowedOrigins("http://localhost:5173")
                .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS")
                .allowedHeaders("*")
                .allowCredentials(true);
    }
}
```

---

### 1.3 Exigences sur React

| ID | Exigence | Description |
|----|----------|-------------|
| **EX-REACT-01** | TypeScript obligatoire | React 19 avec TypeScript pour type-safety et maintenabilité |
| **EX-REACT-02** | Bundler Vite | Vite 6.x comme bundler pour performance et HMR |
| **EX-REACT-03** | TailwindCSS | TailwindCSS pour styling utility-first |
| **EX-REACT-04** | React Router | React Router v6+ pour navigation multi-portail |
| **EX-REACT-05** | Axios | Axios pour les appels HTTP |

---

## 2. Contraintes d'Implémentation

### 2.1 Contraintes de Performance

| ID | Contrainte | Impact | Mitigation |
|----|------------|--------|------------|
| **CI-PERF-01** | Thread-safety repositories | Sérialisation des accès XML | Méthodes `synchronized` dans JAXBRepositoryImpl |
| **CI-PERF-02** | Chargement complet XML | Pas de pagination au niveau fichier | Pagination côté application (frontend) |
| **CI-PERF-03** | Polling simulation | Latence de 5 secondes | WebSockets en évolution future |
| **CI-PERF-04** | Calculs géographiques | Haversine sur chaque requête | Cache de distances en évolution future |

#### Implémentation CI-PERF-01 (Thread-safety)

```java
@Repository
public class JAXBRepositoryImpl<T> {
    
    protected synchronized List<T> loadFromFile() {
        // Lecture thread-safe du fichier XML
    }
    
    protected synchronized void saveToFile(List<T> entities) {
        // Écriture thread-safe du fichier XML
    }
}
```

---

### 2.2 Contraintes de Sécurité (Contexte Démonstration)

| ID | Contrainte | Justification | Note Production |
|----|------------|---------------|-----------------|
| **CI-SEC-01** | Authentification simplifiée | Projet académique | Spring Security + JWT + BCrypt |
| **CI-SEC-02** | Validation minimale entrées | Démonstration fonctionnelle | Bean Validation (@Valid) |
| **CI-SEC-03** | Storage localStorage | Simplicité pour démo | HttpOnly cookies + sessions |
| **CI-SEC-04** | Credentials hardcodés | Démonstration rapide | Base de données sécurisée |

#### Credentials de Démonstration (CI-SEC-04)

| Utilisateur | Mot de passe | Rôle |
|-------------|--------------|------|
| `manager` | `admin` | MANAGER |
| `citizen` | `citizen` | CITIZEN |
| `driver` | `driver` | DRIVER |

> **⚠️ AVERTISSEMENT** : Ces credentials sont UNIQUEMENT pour démonstration académique. En production, utiliser une gestion sécurisée des utilisateurs.

---

### 2.3 Contraintes de Données

| ID | Contrainte | Format | Exemple |
|----|------------|--------|---------|
| **CI-DATA-01** | IDs en UUID | `UUID.randomUUID().toString()` | `"a1b2c3d4-e5f6-7890-abcd-ef1234567890"` |
| **CI-DATA-02** | Dates ISO-8601 | `LocalDateTime.toString()` | `"2025-12-10T15:30:00"` |
| **CI-DATA-03** | Coordonnées GPS | double (decimal degrees) | latitude: `36.8065`, longitude: `10.1815` |
| **CI-DATA-04** | Pourcentages | double [0, 100] | fillLevel: `75.5` |
| **CI-DATA-05** | Capacités | double (kg) | capacity: `300.0` |

#### Plages de Coordonnées (CI-DATA-03)

| Coordonnée | Plage valide |
|------------|--------------|
| Latitude | -90.0 à +90.0 |
| Longitude | -180.0 à +180.0 |

---

## 3. Contraintes de Déploiement

### 3.1 Environnement de Développement

| ID | Contrainte | Valeur | Vérification |
|----|------------|--------|--------------|
| **CD-DEV-01** | JDK requis | Java 21 LTS | `java -version` |
| **CD-DEV-02** | Node.js requis | Node.js 18+ | `node -v` |
| **CD-DEV-03** | Maven requis | Maven 3.9+ | `mvn -v` |
| **CD-DEV-04** | Port backend | 8080 | `application.properties` |
| **CD-DEV-05** | Port frontend | 5173 | `vite.config.ts` |

### 3.2 Structure de Déploiement

| ID | Composant | Format | Commande |
|----|-----------|--------|----------|
| **CD-DEPLOY-01** | Backend | JAR exécutable | `mvn spring-boot:run` ou `java -jar target/manager-0.0.1-SNAPSHOT.jar` |
| **CD-DEPLOY-02** | Frontend | Static assets | `npm run build` → dossier `dist/` |
| **CD-DEPLOY-03** | Données | Fichiers XML | Dossier `backend/data/` |

### 3.3 Ordre de Démarrage

1. **Backend** : Démarrer en premier (port 8080)
2. **Frontend** : Démarrer après le backend (port 5173)
3. **Navigateur** : Accéder à `http://localhost:5173`

---

## 4. Contraintes Métier

### 4.1 Règles de Gestion des Conteneurs

| ID | Règle | Valeur |
|----|-------|--------|
| **CM-CONT-01** | Capacité par défaut | 300 kg |
| **CM-CONT-02** | Plage fillLevel | 0% à 100% |
| **CM-CONT-03** | Localisation | Dans le rayon de la municipalité |
| **CM-CONT-04** | Types autorisés | PLASTIC, ORGANIC, GLASS, PAPER, GENERAL |
| **CM-CONT-05** | fillRate par défaut | 0.5% par minute simulée |

### 4.2 Règles de Gestion des Tournées

| ID | Règle | Formule/Valeur |
|----|-------|----------------|
| **CM-ROUTE-01** | Minimum conteneurs | ≥ 1 conteneur par tournée |
| **CM-ROUTE-02** | Capacité véhicule | Poids total estimé ≤ capacité véhicule |
| **CM-ROUTE-03** | Unicité véhicule | 1 véhicule = 1 seule tournée ACTIVE |
| **CM-ROUTE-04** | Calcul durée | `durée = (distance_km × 2) + (nb_conteneurs × 5)` minutes |
| **CM-ROUTE-05** | Calcul distance | Formule de Haversine (distance géodésique) |
| **CM-ROUTE-06** | Estimation CO2 | `co2 = distance_km × 2.5` kg économisés |

#### Formule de Haversine (CM-ROUTE-05)

```
a = sin²(Δlat/2) + cos(lat1) × cos(lat2) × sin²(Δlon/2)
c = 2 × atan2(√a, √(1-a))
distance = R × c   (R = 6371 km)
```

### 4.3 Règles de Simulation

| ID | Règle | Valeur/Formule |
|----|-------|----------------|
| **CM-SIM-01** | Vitesses disponibles | 1x, 2x, 5x, 60x |
| **CM-SIM-02** | Fréquence tick | 5 secondes réelles |
| **CM-SIM-03** | Évolution fillLevel | `fillLevel += fillRate × (speedMultiplier × 5/60)` |
| **CM-SIM-04** | Plafond fillLevel | Maximum 100% |
| **CM-SIM-05** | Reset après collecte | fillLevel = 0% |
| **CM-SIM-06** | Complétion tournée | Quand durée estimée écoulée |

---

## 5. Exigences de Documentation

### 5.1 Documentation Code

| ID | Exigence | Description |
|----|----------|-------------|
| **ED-CODE-01** | Javadoc Backend | Classes et méthodes publiques Java documentées |
| **ED-CODE-02** | JSDoc Frontend | Fonctions TypeScript complexes documentées |
| **ED-CODE-03** | README.md | Fichier README dans chaque sous-projet |

### 5.2 Documentation Utilisateur

| ID | Exigence | Fichier |
|----|----------|---------|
| **ED-USER-01** | Credentials démo | `LOGIN_CREDENTIALS.md` |
| **ED-USER-02** | Installation | Instructions dans README |
| **ED-USER-03** | Guide rapide | Premiers pas avec l'application |

### 5.3 Documentation Technique

| ID | Exigence | Livrable |
|----|----------|----------|
| **ED-TECH-01** | Architecture détaillée | `version_3.md` |
| **ED-TECH-02** | Diagrammes UML | Fichiers `.puml` et `.png` |
| **ED-TECH-03** | Documentation académique | Dossier `partie_cours/` |

---

## 6. Contraintes de Qualité

### 6.1 Lisibilité du Code

| ID | Contrainte | Standard |
|----|------------|----------|
| **CQ-01** | Nommage Java | camelCase pour variables/méthodes, PascalCase pour classes |
| **CQ-02** | Nommage React | PascalCase pour composants, camelCase pour fonctions |
| **CQ-03** | Taille fichiers | < 500 lignes par fichier |
| **CQ-04** | Taille fonctions | < 50 lignes par fonction |
| **CQ-05** | Indentation | 4 espaces (Java), 2 espaces (TypeScript) |

### 6.2 Maintenabilité

| ID | Contrainte | Application |
|----|------------|-------------|
| **CQ-06** | Single Responsibility | Chaque classe = une responsabilité unique |
| **CQ-07** | Couplage faible | Dépendances minimales entre modules |
| **CQ-08** | Cohésion forte | Classes liées dans le même paquetage |
| **CQ-09** | DRY | Pas de duplication de code |

### 6.3 Testabilité

| ID | Contrainte | Moyen |
|----|------------|-------|
| **CQ-10** | Injection dépendances | @Autowired pour mocking |
| **CQ-11** | Logique dans Services | Pas de logique métier dans Controllers |
| **CQ-12** | Séparation données/UI | Entités indépendantes de la présentation |

---

## 7. Tableau Récapitulatif

### Statistiques par Catégorie

| Catégorie | Nombre | Identifiants |
|-----------|:------:|--------------|
| Exigences JAXB | 4 | EX-JAXB-01 à 04 |
| Exigences Spring | 5 | EX-SPRING-01 à 05 |
| Exigences React | 5 | EX-REACT-01 à 05 |
| Contraintes Performance | 4 | CI-PERF-01 à 04 |
| Contraintes Sécurité | 4 | CI-SEC-01 à 04 |
| Contraintes Données | 5 | CI-DATA-01 à 05 |
| Contraintes Déploiement | 8 | CD-DEV/DEPLOY |
| Contraintes Métier Conteneurs | 5 | CM-CONT-01 à 05 |
| Contraintes Métier Tournées | 6 | CM-ROUTE-01 à 06 |
| Contraintes Métier Simulation | 6 | CM-SIM-01 à 06 |
| Exigences Documentation | 9 | ED-CODE/USER/TECH |
| Contraintes Qualité | 12 | CQ-01 à 12 |
| **TOTAL** | **73** | |

---

## 8. Matrice de Traçabilité

### Exigences → Composants

| Exigence | Composants impactés |
|----------|---------------------|
| EX-JAXB-* | Model/*.java, Repository/*.java |
| EX-SPRING-* | Controller/*.java, Service/*.java |
| EX-REACT-* | frontend/src/**/*.tsx |
| CI-PERF-* | JAXBRepositoryImpl.java |
| CM-ROUTE-* | OptimizationService.java, RouteService.java |
| CM-SIM-* | SimulationService.java |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Phase Élaboration*
