# Chapitre 2 : Spécification Textuelle - UC03 : Créer une Tournée Manuelle

## Informations Générales

| Élément | Description |
|---------|-------------|
| **Identifiant** | UC03 |
| **Nom** | Créer une tournée manuelle |
| **Acteur Principal** | Administrateur |
| **Priorité** | Haute |
| **Pré-conditions** | - L'administrateur est authentifié<br>- Au moins un véhicule est disponible<br>- Au moins 2 employés sont disponibles<br>- Au moins un conteneur nécessite une collecte |
| **Post-conditions** | - La tournée est créée avec statut SCHEDULED ou ACTIVE<br>- Les ressources sont marquées comme BUSY |

---

## Description

Ce cas d'utilisation permet à l'administrateur de créer manuellement une tournée de collecte en sélectionnant les conteneurs à collecter, le véhicule à utiliser, et les employés assignés. Il peut planifier la tournée pour plus tard ou la démarrer immédiatement.

---

## Scénario Principal (Nominal)

| Étape | Acteur | Système |
|-------|--------|---------|
| 1 | L'administrateur accède à la page "Optimisation" | Le système affiche les ressources disponibles |
| 2 | L'administrateur sélectionne les conteneurs à collecter | Le système met à jour la sélection (indicateur visuel) |
| 3 | L'administrateur sélectionne un véhicule | Le système vérifie la disponibilité |
| 4 | L'administrateur sélectionne 2 employés | Le système vérifie la disponibilité |
| 5 | L'administrateur clique sur "Confirmer & Démarrer" | Le système affiche la modale de planification |
| 6 | L'administrateur choisit l'option de démarrage (Maintenant, +1h, +2h, Personnalisé) | - |
| 7 | L'administrateur confirme la planification | Le système valide la cohérence des données |
| 8 | - | Le système crée la Route avec les RouteStops |
| 9 | - | Le système calcule la durée estimée et l'heure d'arrivée à chaque arrêt |
| 10 | - | Le système marque le véhicule et les employés comme BUSY |
| 11 | - | Le système affiche un message de succès |

---

## Scénarios Alternatifs

### Alternative 3a : Véhicule indisponible
| Étape | Description |
|-------|-------------|
| 3a.1 | Tous les véhicules sont en cours d'utilisation |
| 3a.2 | Le système affiche "Aucun véhicule disponible" |
| 3a.3 | L'administrateur doit attendre ou annuler |

### Alternative 4a : Employés insuffisants
| Étape | Description |
|-------|-------------|
| 4a.1 | Moins de 2 employés sont disponibles |
| 4a.2 | Le système désactive le bouton de confirmation |
| 4a.3 | Message : "2 employés requis minimum" |

### Alternative 7a : Capacité dépassée
| Étape | Description |
|-------|-------------|
| 7a.1 | Le volume total des conteneurs dépasse la capacité du véhicule |
| 7a.2 | Le système affiche une alerte avec les valeurs |
| 7a.3 | L'administrateur doit réduire la sélection |

### Alternative 6a : Démarrage immédiat
| Étape | Description |
|-------|-------------|
| 6a.1 | L'administrateur sélectionne "Maintenant" |
| 6a.2 | La tournée passe directement en statut ACTIVE |
| 6a.3 | L'heure de départ est l'heure courante de simulation |

### Alternative 6b : Planification future
| Étape | Description |
|-------|-------------|
| 6b.1 | L'administrateur sélectionne +1h, +2h ou Personnalisé |
| 6b.2 | La tournée est créée avec statut SCHEDULED |
| 6b.3 | Le système activera automatiquement la tournée à l'heure prévue |

---

## Données de la Tournée (Route)

| Attribut | Type | Description |
|----------|------|-------------|
| id | String | Identifiant unique (R-xxxxxx) |
| assignedVehicleId | String | ID du véhicule assigné |
| containerIds | List<String> | Liste des conteneurs à collecter |
| assignedEmployeeIds | List<String> | Liste des employés (2 requis) |
| status | String | PLANNED, SCHEDULED, ACTIVE, COMPLETED |
| scheduledStartTime | String | Heure de départ planifiée (ISO DateTime) |
| startTime | String | Heure de départ effective |
| estimatedDuration | long | Durée estimée en minutes |
| routeStops | List<RouteStop> | Arrêts avec coordonnées et heures |
| co2Saved | double | CO2 économisé (kg) |
| co2Emitted | double | CO2 émis (kg) |
| municipality | String | Municipalité |

---

## Calcul des Arrêts (RouteStop)

Pour chaque conteneur sélectionné, le système génère un RouteStop :

| Attribut | Calcul |
|----------|--------|
| containerId | ID du conteneur |
| latitude/longitude | Coordonnées du conteneur |
| estimatedArrival | Basé sur la distance depuis l'arrêt précédent (vitesse moyenne 30 km/h) |
| completed | false (initialement) |

---

## Règles de Gestion

| ID | Règle |
|----|-------|
| RG01 | Exactement 2 employés sont requis par tournée |
| RG02 | Le volume total ne doit pas dépasser la capacité du véhicule |
| RG03 | Les conteneurs sélectionnés doivent avoir un niveau > 50% |
| RG04 | Une tournée planifiée peut être annulée jusqu'à 5 minutes avant le départ |
| RG05 | La durée estimée = (distance totale / 30 km/h) + (5 min × nombre de conteneurs) |

---

## Maquette IHM - Sélection des Ressources

```
┌─────────────────────────────────────────────────────────────────────┐
│  OPTIMISATION DES ITINÉRAIRES                [Stratégie Optimisée] │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│  ① SÉLECTIONNER LES CONTENEURS            [Auto-Remplir (3)]       │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐                   │
│  │ C-415f  │ │ C-8a2b  │ │ C-1c3d  │ │ C-9e4f  │                   │
│  │ GLASS   │ │ PLASTIC │ │ ORGANIC │ │ GENERAL │                   │
│  │  85%    │ │  72%    │ │  91%    │ │  55%    │                   │
│  │   ✓     │ │   ✓     │ │   ✓     │ │         │                   │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘                   │
│                                                                      │
│  ② SÉLECTIONNER LE VÉHICULE                                         │
│  ┌────────────────────────────────────────────────────┐             │
│  │  🚛 TUN-1234   │  Disponible  │  2000 kg  │   ✓   │             │
│  └────────────────────────────────────────────────────┘             │
│                                                                      │
│  ③ SÉLECTIONNER LES EMPLOYÉS (2 requis)                            │
│  ┌──────────────────┐  ┌──────────────────┐                         │
│  │ 👤 Leila Mansour │  │ 👤 Fatma Zahra   │                         │
│  │    DRIVER ✓      │  │    COLLECTOR ✓   │                         │
│  └──────────────────┘  └──────────────────┘                         │
│                                                                      │
│  ┌────────────────────────────────────────────────────────────────┐ │
│  │              CONFIRMER & DÉMARRER L'ITINÉRAIRE                 │ │
│  └────────────────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────────────────┘
```

## Maquette IHM - Modale de Planification

```
┌─────────────────────────────────────────────────┐
│          PLANIFIER LA TOURNÉE                   │
├─────────────────────────────────────────────────┤
│                                                  │
│  Quand démarrer cette tournée ?                 │
│                                                  │
│  ○ Maintenant                                   │
│  ● +1 Heure                                     │
│  ○ +2 Heures                                    │
│  ○ Personnalisé : [____:____]                   │
│                                                  │
│  ┌─────────────────────────────────────────┐    │
│  │  📅 Démarrage estimé : 14:30            │    │
│  └─────────────────────────────────────────┘    │
│                                                  │
│  [Annuler]              [Confirmer la Planification] │
└─────────────────────────────────────────────────┘
```

---

*Fin de la spécification UC03*
