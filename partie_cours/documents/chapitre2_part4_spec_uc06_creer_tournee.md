# Chapitre 2 - Partie 4 : Spécification du Cas d'Utilisation UC06

---

# UC06 : Créer une Tournée Manuelle

---

## 1. Résumé

Le cas d'utilisation **Créer une tournée manuelle** permet au gestionnaire de planifier une route de collecte de déchets en sélectionnant manuellement les conteneurs à collecter, le véhicule à utiliser et les employés à affecter. Le système calcule automatiquement l'itinéraire optimisé, estime la durée de la tournée et vérifie que la capacité du véhicule est suffisante. Ce cas d'utilisation est au cœur de l'activité opérationnelle du système EcoWaste Manager.

---

## 2. Acteurs

| Type | Acteur | Description |
|------|--------|-------------|
| **Principal** | Gestionnaire (Manager) | Responsable municipal planifiant les tournées de collecte |
| **Secondaire** | Service d'optimisation | Algorithme calculant l'itinéraire optimal (TSP) |
| **Secondaire** | Service de calcul | Composant estimant durée et distance (Haversine) |

---

## 3. Pré-conditions

| ID | Pré-condition | Description |
|----|---------------|-------------|
| PRE-01 | Gestionnaire authentifié | L'utilisateur est connecté avec un rôle MANAGER (UC01 réalisé) |
| PRE-02 | Conteneurs disponibles | Au moins un conteneur existe dans le système |
| PRE-03 | Véhicule disponible | Au moins un véhicule a le statut AVAILABLE |
| PRE-04 | Employés disponibles | Au moins un employé (DRIVER) a le statut AVAILABLE |
| PRE-05 | Configuration municipale | Le centre et rayon de la municipalité sont définis |

---

## 4. Post-conditions

### 4.1 En cas de succès

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-S01 | Tournée créée | Une nouvelle route est enregistrée dans routes.xml |
| POST-S02 | ID généré | Un identifiant unique est attribué à la tournée |
| POST-S03 | Statut PLANNED | La route a le statut PLANNED (prête à démarrer) |
| POST-S04 | Véhicule verrouillé | Le véhicule passe en statut ON_ROUTE |
| POST-S05 | Employés assignés | Les employés sont liés à la route |
| POST-S06 | Conteneurs ordonnés | La liste des stops est ordonnée selon l'itinéraire optimal |

### 4.2 En cas d'échec

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-E01 | Pas de tournée | Aucune route n'est créée |
| POST-E02 | Ressources libres | Le véhicule et les employés restent disponibles |
| POST-E03 | Message d'erreur | Un message explicatif est affiché |

---

## 5. Scénario Nominal (Flot Principal)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Gestionnaire | Accède au menu "Routes & Optimisation" depuis la barre latérale |
| 2 | Système | Affiche la page de gestion des routes avec la carte et les options |
| 3 | Gestionnaire | Clique sur le bouton "Créer une nouvelle route" |
| 4 | Système | Affiche le formulaire de création de tournée |
| 5 | Système | Affiche la liste des conteneurs disponibles avec leur taux de remplissage |
| 6 | Gestionnaire | Consulte les conteneurs triés par niveau de remplissage (critiques en premier) |
| 7 | Gestionnaire | Sélectionne les conteneurs à inclure dans la tournée (checkboxes) |
| 8 | Système | Met à jour le total de poids estimé (somme des fillLevel × capacity) |
| 9 | Système | Affiche la liste des véhicules disponibles (statut AVAILABLE) |
| 10 | Gestionnaire | Sélectionne un véhicule pour la tournée |
| 11 | Système | Affiche la capacité du véhicule et compare avec le poids estimé |
| 12 | Système | Affiche la liste des employés disponibles (DRIVER et COLLECTOR) |
| 13 | Gestionnaire | Sélectionne le chauffeur (DRIVER) obligatoire |
| 14 | Gestionnaire | Sélectionne optionnellement des collecteurs (COLLECTOR) |
| 15 | Système | Calcule l'itinéraire optimal (algorithme du plus proche voisin) |
| 16 | Système | Affiche l'itinéraire sur la carte avec la polyline |
| 17 | Système | Calcule et affiche : <br/>- Distance totale (km) <br/>- Durée estimée <br/>- Économie CO2 estimée |
| 18 | Gestionnaire | Vérifie le récapitulatif de la tournée |
| 19 | Gestionnaire | Clique sur "Créer la tournée" |
| 20 | Système | Valide toutes les données (capacité, disponibilités) |
| 21 | Système | Génère un ID unique pour la route |
| 22 | Système | Enregistre la route dans routes.xml avec statut PLANNED |
| 23 | Système | Met à jour le statut du véhicule → ON_ROUTE |
| 24 | Système | Affiche un message de succès avec le résumé de la tournée |
| 25 | Système | Actualise la liste des routes et la carte |

---

## 6. Scénarios Alternatifs

### A1 : Capacité du véhicule dépassée (étape 11)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 11a | Système | Calcule que le poids estimé > capacité du véhicule |
| 11b | Système | Affiche un avertissement en rouge : "Capacité dépassée de X kg" |
| 11c | Système | Désactive le bouton "Créer la tournée" |
| 11d | Gestionnaire | Doit retirer des conteneurs ou choisir un véhicule plus grand |
| 11e | - | Retour à l'étape 7 ou 10 |

### A2 : Aucun véhicule disponible (étape 9)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 9a | Système | Détecte que tous les véhicules sont ON_ROUTE ou MAINTENANCE |
| 9b | Système | Affiche : "Aucun véhicule disponible actuellement" |
| 9c | Système | Désactive la possibilité de continuer |
| 9d | Gestionnaire | Doit attendre qu'un véhicule se libère |
| 9e | - | Fin du cas d'utilisation (création impossible) |

### A3 : Aucun employé disponible (étape 12)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 12a | Système | Détecte qu'aucun employé DRIVER n'est AVAILABLE |
| 12b | Système | Affiche : "Aucun chauffeur disponible" |
| 12c | Système | Désactive la possibilité de continuer |
| 12d | - | Fin du cas d'utilisation (création impossible) |

### A4 : Aucun conteneur sélectionné (étape 19)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 19a | Système | Détecte qu'aucun conteneur n'a été sélectionné |
| 19b | Système | Affiche l'erreur : "Veuillez sélectionner au moins un conteneur" |
| 19c | - | Retour à l'étape 7 |

### A5 : Utilisation des recommandations (à l'étape 6)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 6a | Gestionnaire | Clique sur "Utiliser les recommandations" |
| 6b | Système | Pré-sélectionne automatiquement les conteneurs critiques (>80%) |
| 6c | Système | Suggère le véhicule avec la capacité adaptée |
| 6d | - | Retour à l'étape 10 |

### A6 : Modification de l'ordre des stops (après étape 16)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 16a | Gestionnaire | Réordonne manuellement les stops par glisser-déposer |
| 16b | Système | Recalcule la distance et la durée avec le nouvel ordre |
| 16c | - | Retour à l'étape 18 |

---

## 7. Scénarios d'Exception

### E1 : Fichier routes.xml inaccessible (étape 22)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 22a | Système | Impossible d'écrire dans routes.xml |
| 22b | Système | Affiche : "Erreur lors de l'enregistrement de la route" |
| 22c | Système | Les données saisies restent dans le formulaire |
| 22d | - | Gestionnaire peut réessayer |

### E2 : Véhicule devenu indisponible (étape 20)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 20a | Système | Lors de la validation, le véhicule a changé de statut |
| 20b | Système | Affiche : "Le véhicule sélectionné n'est plus disponible" |
| 20c | - | Retour à l'étape 9 pour resélectionner |

### E3 : Échec du calcul d'itinéraire (étape 15)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 15a | Système | L'algorithme d'optimisation échoue |
| 15b | Système | Utilise l'ordre de sélection comme ordre par défaut |
| 15c | Système | Affiche un avertissement : "Itinéraire non optimisé" |
| 15d | - | Continue à l'étape 16 avec l'ordre par défaut |

### E4 : Connexion perdue (étape 19)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 19a | Système | Perte de connexion avec le backend |
| 19b | Système | Affiche : "Connexion perdue, veuillez réessayer" |
| 19c | - | Les données saisies sont préservées dans le formulaire |

---

## 8. Exigences Non Fonctionnelles

### 8.1 Performance

| ID | Exigence | Valeur cible |
|----|----------|--------------|
| ENF-P01 | Calcul itinéraire | < 2 secondes pour 20 conteneurs |
| ENF-P02 | Temps de création | < 1 seconde (persistance) |
| ENF-P03 | Chargement formulaire | < 1 seconde |

### 8.2 Utilisabilité

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-U01 | Sélection multiple | Checkboxes pour conteneurs |
| ENF-U02 | Feedback temps réel | Calculs mis à jour à chaque sélection |
| ENF-U03 | Visualisation carte | Aperçu de l'itinéraire avant validation |
| ENF-U04 | Indicateurs visuels | Code couleur pour capacité (vert/orange/rouge) |

### 8.3 Fiabilité

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-F01 | Validation atomique | Création et verrouillage véhicule en transaction |
| ENF-F02 | Cohérence données | Pas de double assignation de véhicule |
| ENF-F03 | Récupération erreur | Données préservées en cas d'échec |

### 8.4 Algorithme d'optimisation

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-A01 | Algorithme | Plus proche voisin (Nearest Neighbor) |
| ENF-A02 | Métrique distance | Formule de Haversine (distance géodésique) |
| ENF-A03 | Point de départ | Centre municipal (depot) |

---

## 9. Règles Métier

| ID | Règle | Description |
|----|-------|-------------|
| RG07 | Minimum conteneurs | Une tournée doit contenir au moins 1 conteneur |
| RG08 | Contrainte capacité | Le poids total estimé ne doit pas dépasser la capacité du véhicule |
| RG09 | Unicité véhicule | Un véhicule ne peut être assigné qu'à une seule tournée active (PLANNED ou ACTIVE) |
| RG10 | Calcul durée | Durée = (distance × 2 min/km) + (nb_conteneurs × 5 min) |
| RG11 | Chauffeur obligatoire | Au moins un employé DRIVER doit être assigné |
| RG12 | Équipe verrouillée | Les employés assignés passent en statut BUSY |
| RG13 | Statut initial | Toute nouvelle route est créée avec le statut PLANNED |
| RG14 | Calcul CO2 | Économie CO2 = distance × 0.12 kg/km (par rapport à non-optimisation) |

---

## 10. Points d'Extension

Le cas d'utilisation UC06 est lié aux cas suivants :

### Dépendances (prérequis)

| UC | Relation | Description |
|----|----------|-------------|
| UC01 | Prérequis | Authentification obligatoire |
| UC03 | Prérequis | Des conteneurs doivent exister |
| UC04 | Prérequis | Des véhicules doivent exister |
| UC05 | Prérequis | Des employés doivent exister |

### Extensions (utilisent UC06)

| UC | Relation | Description |
|----|----------|-------------|
| UC07 | Alternative | Les recommandations pré-remplissent le formulaire |
| UC08 | Suite | La route créée apparaît dans la gestion des tournées |
| UC15 | Intégration | La simulation peut démarrer les routes PLANNED |
| UC17 | Consultation | Le chauffeur voit la route dans son portail |

---

## 11. Maquette de l'Interface

### Page principale

```
┌────────────────────────────────────────────────────────────────────────────┐
│ ECOWASTE MANAGER                                              [Déconnexion]│
├─────────┬──────────────────────────────────────────────────────────────────┤
│ MENU    │  CRÉER UNE NOUVELLE TOURNÉE                                      │
│─────────│──────────────────────────────────────────────────────────────────│
│         │                                                                   │
│ Tableau │  ÉTAPE 1: Sélectionner les conteneurs                           │
│ de bord │  ┌──────────────────────────────────────────────────────────────┐│
│─────────│  │ ☑ cont-001 │ PLASTIC │ 87% 🔴 │ 261 kg              ① ②    ││
│ Employés│  │ ☑ cont-002 │ GLASS   │ 92% 🔴 │ 276 kg               ↑ ↓    ││
│─────────│  │ ☐ cont-003 │ ORGANIC │ 45% 🟢 │ 135 kg                       ││
│ Flotte  │  │ ☑ cont-004 │ PAPER   │ 78% 🟡 │ 234 kg                       ││
│─────────│  └──────────────────────────────────────────────────────────────┘│
│ Conten. │  3 conteneurs sélectionnés | Poids total: 771 kg                 │
│─────────│                                                                   │
│►Routes  │  ÉTAPE 2: Choisir le véhicule                                    │
│─────────│  ┌──────────────────────────────────────────────────────────────┐│
│ Rapports│  │ (•) Camion ABC-123 │ Capacité: 1000 kg │ ✓ Suffisant        ││
│─────────│  │ ( ) Camion DEF-456 │ Capacité: 500 kg  │ ⚠ Capacité dépassée ││
│ Calendr.│  │ ( ) Camion GHI-789 │ Capacité: 2000 kg │ ✓ Suffisant        ││
│─────────│  └──────────────────────────────────────────────────────────────┘│
│ Config. │                                                                   │
│         │  ÉTAPE 3: Assigner l'équipe                                      │
│         │  ┌──────────────────────────────────────────────────────────────┐│
│         │  │ Chauffeur: [Jean Dupont (DRIVER) ▼]                          ││
│         │  │ Collecteur (opt): [Marie Martin (COLLECTOR) ▼]               ││
│         │  └──────────────────────────────────────────────────────────────┘│
│         │                                                                   │
│         │  ÉTAPE 4: Aperçu de l'itinéraire                                 │
│         │  ┌──────────────────────────────────────────────────────────────┐│
│         │  │        [CARTE AVEC POLYLINE DE L'ITINÉRAIRE]                 ││
│         │  │                                                              ││
│         │  │   📍 Départ: Centre Municipal                                ││
│         │  │   1️⃣ → cont-001 (1.2 km)                                     ││
│         │  │   2️⃣ → cont-002 (0.8 km)                                     ││
│         │  │   3️⃣ → cont-004 (1.5 km)                                     ││
│         │  │   🏁 Retour: Centre Municipal (2.1 km)                       ││
│         │  │                                                              ││
│         │  └──────────────────────────────────────────────────────────────┘│
│         │                                                                   │
│         │  📊 RÉCAPITULATIF                                                │
│         │  ┌──────────────────────────────────────────────────────────────┐│
│         │  │ Distance totale: 5.6 km                                      ││
│         │  │ Durée estimée: 26 min (5.6×2 + 3×5)                          ││
│         │  │ Économie CO2: 0.67 kg                                        ││
│         │  │ Poids collecté: 771 kg / 1000 kg                             ││
│         │  └──────────────────────────────────────────────────────────────┘│
│         │                                                                   │
│         │              [Annuler]      [Créer la tournée] ✓                 │
│         │                                                                   │
└─────────┴──────────────────────────────────────────────────────────────────┘
```

---

## 12. Algorithme d'Optimisation

### Calcul de distance (Haversine)

```
distance(p1, p2) = 2 × R × arcsin(√(sin²((lat2-lat1)/2) + cos(lat1)×cos(lat2)×sin²((lon2-lon1)/2)))

où R = 6371 km (rayon de la Terre)
```

### Algorithme du plus proche voisin

```
1. Partir du centre municipal (depot)
2. Tant qu'il reste des conteneurs non visités:
   a. Trouver le conteneur non visité le plus proche
   b. L'ajouter à l'itinéraire
   c. Le marquer comme visité
3. Retourner au depot
```

### Formule de durée

```
Durée (min) = (Distance × 2) + (Nombre de conteneurs × 5)

Exemple: 5.6 km, 3 conteneurs
Durée = (5.6 × 2) + (3 × 5) = 11.2 + 15 = 26.2 min ≈ 26 min
```

---

## 13. Diagramme de Séquence

Le diagramme de séquence correspondant à ce cas d'utilisation sera créé dans le fichier `chapitre2_diag05_seq_uc06_creer_tournee.puml`.

---

## 14. Traçabilité

### Vers les besoins fonctionnels

| Besoin | Description | Couverture |
|--------|-------------|:----------:|
| BF-M05 | Créer et optimiser les routes de collecte | ✓ |
| BF-M01 | Visualiser état global | ✓ (conteneurs critiques) |

### Vers l'architecture

| Composant | Rôle |
|-----------|------|
| `RouteOptimization.tsx` | Page de création de route (Frontend) |
| `RouteController.java` | API REST `/api/routes` (Backend) |
| `RouteRepository.java` | Persistance routes.xml |
| `OptimizationService.java` | Algorithme du plus proche voisin |
| `VehicleRepository.java` | Vérification disponibilité véhicules |
| `EmployeeRepository.java` | Vérification disponibilité employés |

### Vers les entités

| Entité | Rôle dans UC06 |
|--------|----------------|
| `Route` | Entité principale créée |
| `WasteContainer` | Sélection des stops |
| `Vehicle` | Assignation et verrouillage |
| `Employee` | Affectation à l'équipe |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Spécification Use Case*
