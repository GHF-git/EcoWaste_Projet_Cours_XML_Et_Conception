# Chapitre 3 - Partie 6 : Analyse UC06 - Collaboration des Objets

---

# UC06 : Créer une Tournée Manuelle - Analyse Détaillée

---

## 1. Objectif de l'Analyse

L'objectif de cette analyse est d'**identifier les objets** (classes d'analyse) participant à la réalisation du cas d'utilisation UC06 "Créer une tournée manuelle" et de **décrire leurs interactions** selon le modèle BCE (Boundary-Control-Entity).

### Contexte

| Aspect | Description |
|--------|-------------|
| **Cas d'utilisation** | UC06 - Créer une tournée manuelle |
| **Acteur** | Gestionnaire (Manager) |
| **Priorité** | HAUTE (Fonctionnalité métier centrale) |
| **Complexité** | Élevée (algorithmes, validations multiples, transactions) |

---

## 2. Classes Participantes

### 2.1 Classes Frontière (Boundary)

#### InterfaceCreationTournee

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<boundary>>` |
| **Rôle** | Interface de création de tournée avec carte interactive et sélections |
| **Implémentation** | `RouteOptimization.tsx` (React) |

**Responsabilités** :

| Responsabilité | Description |
|----------------|-------------|
| Afficher carte | Carte interactive Leaflet avec marqueurs de conteneurs |
| Sélection conteneurs | Permettre la sélection multiple par clic sur marqueurs |
| Liste véhicules | Afficher dropdown des véhicules disponibles |
| Liste employés | Afficher multi-select des employés disponibles |
| Validation temps réel | Afficher indicateur capacité (poids total vs capacité véhicule) |
| Transmettre création | Envoyer POST /api/routes/manual |
| Afficher résultat | Confirmer succès ou afficher erreur |

**Attributs UI** :

| Attribut | Type | Description |
|----------|------|-------------|
| `conteneursSelectionnes` | List\<String\> | IDs des conteneurs sélectionnés |
| `vehiculeChoisi` | String | ID du véhicule sélectionné |
| `employesChoisis` | List\<String\> | IDs des employés sélectionnés |
| `poidsTotalEstime` | double | Somme des poids estimés |
| `capaciteVehicule` | double | Capacité du véhicule sélectionné |
| `isValid` | boolean | Validation globale des sélections |

---

### 2.2 Classes Contrôle (Control)

#### OptimisateurTournees

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<control>>` |
| **Rôle** | Orchestrer la création complète de la tournée |
| **Implémentation** | `OptimizationService.java` (Spring Boot) |

**Responsabilités** :

| Responsabilité | Description |
|----------------|-------------|
| Valider véhicule | Vérifier disponibilité du véhicule sélectionné |
| Valider employés | Vérifier disponibilité des employés sélectionnés |
| Calculer poids | Calculer le poids total des conteneurs sélectionnés |
| Vérifier capacité | S'assurer que poids total ≤ capacité véhicule |
| Générer RouteStops | Créer les arrêts ordonnés de la tournée |
| Calculer itinéraire | Optimiser l'ordre des arrêts (Nearest Neighbor) |
| Estimer durée | Calculer la durée totale estimée |
| Créer Route | Instancier l'entité Route avec tous les attributs |
| Verrouiller ressources | Mettre véhicule = ON_ROUTE, employés = BUSY |
| Sauvegarder | Persister la route via RouteRepository |

**Opérations** :

| Opération | Signature | Description |
|-----------|-----------|-------------|
| `creerTourneeManuelle` | `(vehicleId, containerIds, employeeIds) → Route` | Point d'entrée principal |
| `validerCapacite` | `(vehicleId, containerIds) → boolean` | Vérifier contrainte capacité |
| `genererRouteStops` | `(containerIds) → List<RouteStop>` | Créer les arrêts |
| `calculerDureeEstimee` | `(routeStops) → int` | Estimer durée en minutes |

---

#### CalculateurDistance

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<control>>` |
| **Rôle** | Calculer les distances géographiques entre deux points GPS |
| **Implémentation** | Méthode privée dans `OptimizationService.java` |

**Responsabilités** :

| Responsabilité | Description |
|----------------|-------------|
| Implémenter Haversine | Appliquer la formule de distance géodésique |
| Calculer distance | Retourner la distance entre deux points GPS |
| Retourner km | Distance en kilomètres |

**Opérations** :

| Opération | Signature | Description |
|-----------|-----------|-------------|
| `calculerDistance` | `(lat1, lon1, lat2, lon2) → double` | Distance en km |

---

#### GestionnaireRessources

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<control>>` |
| **Rôle** | Gérer la disponibilité et le verrouillage des ressources |
| **Implémentation** | Logique dans `VehicleService.java`, `EmployeeService.java` |

**Responsabilités** :

| Responsabilité | Description |
|----------------|-------------|
| Vérifier disponibilité | Vérifier status = AVAILABLE pour véhicule/employés |
| Verrouiller véhicule | Passer vehicle.status = ON_ROUTE |
| Verrouiller employés | Passer employees.status = BUSY |
| Libérer ressources | Rollback en cas d'échec de création |

**Opérations** :

| Opération | Signature | Description |
|-----------|-----------|-------------|
| `verifierDisponibiliteVehicule` | `(vehicleId) → boolean` | Véhicule disponible ? |
| `verifierDisponibiliteEmployes` | `(employeeIds) → boolean` | Tous employés disponibles ? |
| `verrouillerVehicule` | `(vehicleId) → void` | Mettre ON_ROUTE |
| `verrouillerEmployes` | `(employeeIds) → void` | Mettre BUSY |

---

### 2.3 Classes Entité (Entity)

#### WasteContainer

| Attribut | Type | Utilisation UC06 |
|----------|------|------------------|
| `id` | String | Identification du conteneur |
| `latitude` | double | Position pour calcul distance |
| `longitude` | double | Position pour calcul distance |
| `fillLevel` | double | Calcul du poids estimé |
| `capacity` | double | Calcul du poids estimé |
| `municipality` | String | Filtrage par municipalité |

---

#### Vehicle

| Attribut | Type | Utilisation UC06 |
|----------|------|------------------|
| `id` | String | Identification du véhicule |
| `name` | String | Affichage dans dropdown |
| `capacity` | double | Validation capacité |
| `status` | VehicleStatus | Vérification disponibilité |
| `municipality` | String | Filtrage par municipalité |

---

#### Employee

| Attribut | Type | Utilisation UC06 |
|----------|------|------------------|
| `id` | String | Identification de l'employé |
| `name` | String | Affichage dans multi-select |
| `role` | EmployeeRole | Filtrage (DRIVER requis) |
| `status` | EmployeeStatus | Vérification disponibilité |
| `municipality` | String | Filtrage par municipalité |

---

#### Route

| Attribut | Type | Utilisation UC06 |
|----------|------|------------------|
| `id` | String | UUID généré à la création |
| `assignedVehicleId` | String | Référence au véhicule |
| `containerIds` | List\<String\> | Liste des conteneurs |
| `assignedEmployeeIds` | List\<String\> | Liste des employés |
| `status` | RouteStatus | Initialisé à ACTIVE |
| `startTime` | LocalDateTime | Heure de création |
| `estimatedDuration` | int | Durée calculée (minutes) |
| `co2Saved` | double | CO2 économisé estimé |
| `municipality` | String | Municipalité de la tournée |
| `routeStops` | List\<RouteStop\> | Arrêts ordonnés |

---

#### RouteStop

| Attribut | Type | Utilisation UC06 |
|----------|------|------------------|
| `containerId` | String | Référence au conteneur |
| `latitude` | double | Position de l'arrêt |
| `longitude` | double | Position de l'arrêt |
| `completed` | boolean | Initialisé à false |
| `estimatedArrival` | LocalDateTime | Heure d'arrivée estimée |

---

## 3. Scénario Nominal - Séquence d'Interactions

### Phase 1 : Affichage de l'Interface

| Étape | Acteur | Action | Résultat |
|:-----:|--------|--------|----------|
| 1 | Gestionnaire | Accède à `/manager/routes` | Navigation |
| 2 | Système | Crée InterfaceCreationTournee | Composant initialisé |
| 3 | InterfaceCreationTournee | GET /api/containers | Liste conteneurs |
| 4 | InterfaceCreationTournee | GET /api/vehicles?status=AVAILABLE | Véhicules disponibles |
| 5 | InterfaceCreationTournee | GET /api/employees?status=AVAILABLE | Employés disponibles |
| 6 | InterfaceCreationTournee | Affiche carte avec marqueurs | UI prête |

### Phase 2 : Sélection des Conteneurs

| Étape | Acteur | Action | Résultat |
|:-----:|--------|--------|----------|
| 7 | Gestionnaire | Clique sur conteneur 1 (rouge, 85%) | Ajouté à la sélection |
| 8 | Gestionnaire | Clique sur conteneur 2 (orange, 72%) | Ajouté à la sélection |
| 9 | Gestionnaire | Clique sur conteneur 3 (orange, 68%) | Ajouté à la sélection |
| 10 | InterfaceCreationTournee | Met à jour liste sélections | 3 conteneurs sélectionnés |
| 11 | InterfaceCreationTournee | Calcule poids total estimé | `Σ (fillLevel × capacity / 100)` |

**Calcul exemple** :
```
Conteneur 1 : 85% × 300kg = 255 kg
Conteneur 2 : 72% × 300kg = 216 kg
Conteneur 3 : 68% × 300kg = 204 kg
─────────────────────────────────
Poids total estimé : 675 kg
```

### Phase 3 : Sélection du Véhicule

| Étape | Acteur | Action | Résultat |
|:-----:|--------|--------|----------|
| 12 | Gestionnaire | Ouvre dropdown véhicules | Liste affichée |
| 13 | Gestionnaire | Sélectionne "TUN-1234 (5000 kg)" | vehiculeChoisi = "v-uuid-123" |
| 14 | InterfaceCreationTournee | Vérifie 675 kg ≤ 5000 kg | ✓ OK |
| 15 | InterfaceCreationTournee | Affiche indicateur vert | Capacité validée |

### Phase 4 : Sélection des Employés

| Étape | Acteur | Action | Résultat |
|:-----:|--------|--------|----------|
| 16 | Gestionnaire | Ouvre multi-select employés | Liste affichée |
| 17 | Gestionnaire | Sélectionne "Ahmed (DRIVER)" | employé 1 ajouté |
| 18 | Gestionnaire | Sélectionne "Fatma (COLLECTOR)" | employé 2 ajouté |

### Phase 5 : Confirmation et Création

| Étape | Acteur | Action | Données |
|:-----:|--------|--------|---------|
| 19 | Gestionnaire | Clique "Confirmer et Créer" | Submit |
| 20 | InterfaceCreationTournee | Envoie POST /api/routes/manual | Payload JSON |

**Payload** :
```json
{
  "vehicleId": "v-uuid-123",
  "containerIds": ["c-uuid-1", "c-uuid-2", "c-uuid-3"],
  "employeeIds": ["e-uuid-1", "e-uuid-2"]
}
```

### Phase 6 : Validation Backend

| Étape | Émetteur | Message | Récepteur | Résultat |
|:-----:|----------|---------|-----------|----------|
| 21 | RouteController | Reçoit requête | OptimisateurTournees | Délégation |
| 22 | OptimisateurTournees | verifierDisponibiliteVehicule() | GestionnaireRessources | true |
| 23 | GestionnaireRessources | findById(vehicleId) | VehicleRepository | Vehicle |
| 24 | OptimisateurTournees | verifierDisponibiliteEmployes() | GestionnaireRessources | true |
| 25 | GestionnaireRessources | findByIds(employeeIds) | EmployeeRepository | List\<Employee\> |

### Phase 7 : Calcul de Capacité

| Étape | Acteur | Action | Résultat |
|:-----:|--------|--------|----------|
| 26 | OptimisateurTournees | Charge conteneurs | List\<WasteContainer\> |
| 27 | OptimisateurTournees | Filtre par IDs sélectionnés | 3 conteneurs |
| 28 | OptimisateurTournees | Calcule poids total | 675 kg |
| 29 | OptimisateurTournees | Vérifie 675 ≤ 5000 | ✓ Capacité OK |

### Phase 8 : Génération des RouteStops

| Étape | Acteur | Action | Résultat |
|:-----:|--------|--------|----------|
| 30 | OptimisateurTournees | Position initiale = DEPOT | (36.8065, 10.1815) |
| 31 | OptimisateurTournees | Temps initial = simTime | 08:00 |

**Pour chaque conteneur** :

| Étape | Action | Calcul |
|:-----:|--------|--------|
| 32a | calculerDistance(depot, conteneur1) | 2.5 km |
| 32b | tempsTrajet = 2.5 × 2 min | 5 min |
| 32c | tempsCollecte | 5 min |
| 32d | Créer RouteStop(c1, 36.81, 10.18, false, 08:10) | Stop 1 |
| 33a | calculerDistance(c1, conteneur2) | 1.8 km |
| 33b | tempsTrajet = 1.8 × 2 min | 3.6 min |
| 33c | Créer RouteStop(c2, 36.82, 10.19, false, 08:18) | Stop 2 |
| 34a | calculerDistance(c2, conteneur3) | 2.1 km |
| 34b | Créer RouteStop(c3, 36.80, 10.20, false, 08:27) | Stop 3 |

### Phase 9 : Création de la Route

| Étape | Acteur | Action | Valeur |
|:-----:|--------|--------|--------|
| 35 | OptimisateurTournees | Génère UUID | "r-uuid-new" |
| 36 | OptimisateurTournees | Crée Route | Entité complète |

**Route créée** :
```java
Route {
  id: "r-uuid-new",
  assignedVehicleId: "v-uuid-123",
  containerIds: ["c-uuid-1", "c-uuid-2", "c-uuid-3"],
  assignedEmployeeIds: ["e-uuid-1", "e-uuid-2"],
  status: ACTIVE,
  startTime: "2025-12-10T08:00:00",
  estimatedDuration: 27,  // minutes
  co2Saved: 1.5,          // kg (3 × 0.5)
  routeStops: [stop1, stop2, stop3],
  municipality: "Tunis"
}
```

### Phase 10 : Verrouillage des Ressources

| Étape | Émetteur | Message | Action |
|:-----:|----------|---------|--------|
| 37 | OptimisateurTournees | verrouillerVehicule(vehicleId) | GestionnaireRessources |
| 38 | GestionnaireRessources | vehicle.status = ON_ROUTE | Mise à jour |
| 39 | GestionnaireRessources | save(vehicle) | Persistance |
| 40 | OptimisateurTournees | verrouillerEmployes(employeeIds) | GestionnaireRessources |
| 41 | GestionnaireRessources | employees.status = BUSY | Mise à jour |
| 42 | GestionnaireRessources | saveAll(employees) | Persistance |

### Phase 11 : Sauvegarde de la Tournée

| Étape | Émetteur | Message | Résultat |
|:-----:|----------|---------|----------|
| 43 | OptimisateurTournees | save(route) | RouteRepository |
| 44 | RouteRepository | marshall(route) | XML Document |
| 45 | RouteRepository | Écrit dans routes.xml | Persisté |
| 46 | RouteRepository | Retourne Route | Confirmation |

### Phase 12 : Confirmation à l'Utilisateur

| Étape | Émetteur | Message | Résultat |
|:-----:|----------|---------|----------|
| 47 | OptimisateurTournees | Retourne Route (JSON) | RouteController |
| 48 | RouteController | HTTP 201 Created | InterfaceCreationTournee |
| 49 | InterfaceCreationTournee | Affiche "Tournée créée !" | Message succès |
| 50 | InterfaceCreationTournee | Affiche métriques | Durée, Distance, CO2 |
| 51 | InterfaceCreationTournee | Redirige vers onglet Actives | Navigation |

---

## 4. Scénarios Alternatifs

### A1 : Capacité du Véhicule Dépassée

```
Précondition : Étape 29 - poidsTotal > vehicle.capacity

Étapes alternatives :
29a. OptimisateurTournees : poidsTotal (6000 kg) > capacity (5000 kg)
29b. OptimisateurTournees : Throw CapaciteDepasseeException
29c. RouteController : HTTP 400 Bad Request
     Message : "Capacité du véhicule dépassée (6000 kg > 5000 kg)"
29d. InterfaceCreationTournee : Affiche erreur en rouge
29e. Retour à étape 7 (réajuster sélection)
```

### A2 : Véhicule Non Disponible (Concurrence)

```
Précondition : Étape 22 - Vehicle.status != AVAILABLE
(Un autre gestionnaire a pris le véhicule entre temps)

Étapes alternatives :
22a. GestionnaireRessources : vehicle.status = ON_ROUTE
22b. GestionnaireRessources : Retourne false
22c. OptimisateurTournees : HTTP 400 "Véhicule non disponible"
22d. InterfaceCreationTournee : Affiche erreur
22e. InterfaceCreationTournee : Recharge liste véhicules
22f. Retour à étape 12 (nouveau véhicule)
```

### A3 : Employé(s) Non Disponible(s)

```
Précondition : Étape 24 - Un employé a status != AVAILABLE

Étapes alternatives :
24a. GestionnaireRessources : Ahmed.status = BUSY
24b. GestionnaireRessources : Retourne false + liste ["Ahmed"]
24c. OptimisateurTournees : HTTP 400 "Employés non disponibles : Ahmed"
24d. InterfaceCreationTournee : Affiche erreur
24e. InterfaceCreationTournee : Recharge liste employés
24f. Retour à étape 16 (nouveaux employés)
```

### A4 : Aucun Conteneur Sélectionné

```
Précondition : Étape 20 - containerIds.isEmpty()

Étapes alternatives :
20a. OptimisateurTournees : Valide containerIds.size() >= 1
20b. OptimisateurTournees : HTTP 400 "Au moins un conteneur requis"
20c. InterfaceCreationTournee : Affiche erreur
20d. Retour à étape 7 (sélectionner conteneurs)
```

---

## 5. Responsabilités par Classe

| Classe | Responsabilités |
|--------|-----------------|
| **InterfaceCreationTournee** | • Afficher carte interactive avec conteneurs<br>• Gérer sélections multiples (conteneurs, véhicule, employés)<br>• Calculer et afficher validation capacité<br>• Envoyer requête de création<br>• Afficher résultat (succès/erreur) |
| **OptimisateurTournees** | • Orchestrer création complète<br>• Valider disponibilité ressources<br>• Calculer poids total<br>• Générer RouteStops optimisés<br>• Créer entité Route<br>• Coordonner verrouillage ressources<br>• Sauvegarder via Repository |
| **CalculateurDistance** | • Implémenter formule Haversine<br>• Calculer distances GPS en km |
| **GestionnaireRessources** | • Vérifier disponibilité véhicule/employés<br>• Verrouiller ressources (ON_ROUTE, BUSY)<br>• Libérer ressources en cas d'échec |
| **WasteContainer** | • Fournir localisation GPS<br>• Fournir état remplissage (fillLevel, capacity) |
| **Vehicle** | • Fournir capacité maximale<br>• Maintenir statut (AVAILABLE/ON_ROUTE) |
| **Employee** | • Fournir information employé<br>• Maintenir statut (AVAILABLE/BUSY) |
| **Route** | • Stocker configuration tournée<br>• Contenir liste de RouteStops |
| **RouteStop** | • Représenter un arrêt de collecte<br>• Stocker position et état |

---

## 6. Algorithme : Formule de Haversine

```java
/**
 * Calcule la distance entre deux points GPS en kilomètres.
 * Formule de Haversine (distance géodésique).
 */
public double calculerDistance(double lat1, double lon1, double lat2, double lon2) {
    final double R = 6371.0; // Rayon de la Terre en km
    
    double latDistance = Math.toRadians(lat2 - lat1);
    double lonDistance = Math.toRadians(lon2 - lon1);
    
    double a = Math.sin(latDistance / 2) * Math.sin(latDistance / 2)
             + Math.cos(Math.toRadians(lat1)) * Math.cos(Math.toRadians(lat2))
             * Math.sin(lonDistance / 2) * Math.sin(lonDistance / 2);
    
    double c = 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    
    return R * c; // Distance en kilomètres
}
```

---

## 7. Calcul de la Durée Estimée

```java
/**
 * Calcule la durée totale estimée pour une tournée.
 * Formule : durée = Σ (distance × 2 min/km) + (nb_stops × 5 min)
 */
public int calculerDureeEstimee(List<RouteStop> stops, double depotLat, double depotLon) {
    double tempsTotal = 0;
    double currentLat = depotLat;
    double currentLon = depotLon;
    
    for (RouteStop stop : stops) {
        // Temps de trajet
        double distance = calculerDistance(currentLat, currentLon, 
                                           stop.getLatitude(), stop.getLongitude());
        double tempsTrajet = distance * MINUTES_PER_KM; // 2 min/km
        
        // Temps de collecte fixe
        double tempsCollecte = COLLECTION_TIME_MINUTES; // 5 min
        
        tempsTotal += tempsTrajet + tempsCollecte;
        
        // Mise à jour position actuelle
        currentLat = stop.getLatitude();
        currentLon = stop.getLongitude();
    }
    
    return (int) Math.ceil(tempsTotal);
}
```

**Constantes** :
```java
private static final double MINUTES_PER_KM = 2.0;       // Vitesse moyenne 30 km/h
private static final double COLLECTION_TIME_MINUTES = 5; // Temps fixe par conteneur
private static final double CO2_SAVED_PER_CONTAINER = 0.5; // kg économisé
private static final double DEPOT_LAT = 36.8065;
private static final double DEPOT_LON = 10.1815;
```

---

## 8. Notes d'Implémentation

### Frontend (React)

**Fichier** : `RouteOptimization.tsx`

```typescript
// Sélection conteneurs sur carte
const handleContainerClick = (containerId: string) => {
  if (selectedContainers.includes(containerId)) {
    setSelectedContainers(prev => prev.filter(id => id !== containerId));
  } else {
    setSelectedContainers(prev => [...prev, containerId]);
  }
};

// Calcul poids total
const totalWeight = useMemo(() => {
  return containers
    .filter(c => selectedContainers.includes(c.id))
    .reduce((sum, c) => sum + (c.fillLevel * c.capacity / 100), 0);
}, [containers, selectedContainers]);

// Validation capacité
const isCapacityValid = selectedVehicle 
  ? totalWeight <= selectedVehicle.capacity 
  : false;
```

### Backend (Spring Boot)

**Fichier** : `RouteController.java`

```java
@PostMapping("/manual")
public ResponseEntity<Route> createManualRoute(@RequestBody ManualRouteRequest request) {
    try {
        Route route = optimizationService.createManualRoute(
            request.getVehicleId(),
            request.getContainerIds(),
            request.getEmployeeIds()
        );
        return ResponseEntity.status(HttpStatus.CREATED).body(route);
    } catch (CapaciteDepasseeException e) {
        return ResponseEntity.badRequest().body(null);
    } catch (RessourceIndisponibleException e) {
        return ResponseEntity.badRequest().body(null);
    }
}
```

---

## 9. Diagrammes Associés

| Diagramme | Fichier | Description |
|-----------|---------|-------------|
| **Séquence UC06** | `chapitre3_diag05_sequence_uc06_creer_tournee.puml` | Diagramme de séquence détaillé |
| **Classes UC06** | `chapitre3_diag06_classes_analyse_uc06.puml` | Classes participantes |
| **Activité** | (optionnel) | Diagramme d'activité pour l'algorithme |

---

## 10. Traçabilité

### Vers les Exigences

| Classe | Contraintes couvertes |
|--------|----------------------|
| InterfaceCreationTournee | EX-REACT-01, ENF-U01 |
| OptimisateurTournees | CM-ROUTE-01 à 06, CF12, CF13 |
| CalculateurDistance | CF12 (Haversine) |
| GestionnaireRessources | CF15 (véhicule unique) |
| Route | EX-JAXB-01, CF16 |

### Vers l'Architecture

| Classe Analyse | Implémentation |
|----------------|----------------|
| InterfaceCreationTournee | `frontend/src/pages/RouteOptimization.tsx` |
| OptimisateurTournees | `backend/.../service/OptimizationService.java` |
| GestionnaireRessources | `backend/.../service/VehicleService.java`, `EmployeeService.java` |
| Route | `backend/.../model/Route.java` |
| RouteStop | `backend/.../model/RouteStop.java` |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Analyse UC06*
