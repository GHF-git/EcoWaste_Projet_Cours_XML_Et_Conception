# Chapitre 2 - Partie 4 : Spécification du Cas d'Utilisation UC07

---

# UC07 : Consulter les Recommandations de Tournées

---

## 1. Résumé

Le cas d'utilisation **Consulter les recommandations de tournées** permet au gestionnaire d'obtenir des propositions de tournées générées automatiquement par le système. L'algorithme analyse l'état actuel des conteneurs, identifie ceux qui nécessitent une collecte urgente (>80% de remplissage), et propose des regroupements optimaux en fonction des véhicules disponibles et de leur capacité. Ce cas d'utilisation facilite la prise de décision en fournissant des tournées pré-calculées avec estimation des distances, durées et économies de CO2.

---

## 2. Acteurs

| Type | Acteur | Description |
|------|--------|-------------|
| **Principal** | Gestionnaire (Manager) | Responsable municipal consultant les recommandations |
| **Secondaire** | Service de recommandation | Algorithme d'optimisation bin-packing |
| **Secondaire** | Service de calcul | Composant calculant distances et durées (Haversine) |

---

## 3. Pré-conditions

| ID | Pré-condition | Description |
|----|---------------|-------------|
| PRE-01 | Gestionnaire authentifié | L'utilisateur est connecté avec un rôle MANAGER (UC01 réalisé) |
| PRE-02 | Conteneurs existants | Le système contient au moins un conteneur |
| PRE-03 | Véhicules existants | Au moins un véhicule est enregistré dans le système |
| PRE-04 | Employés existants | Au moins un employé DRIVER est disponible |
| PRE-05 | Données à jour | Les niveaux de remplissage des conteneurs sont actualisés |

---

## 4. Post-conditions

### 4.1 En cas de succès

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-S01 | Recommandations générées | Une liste de tournées recommandées est affichée |
| POST-S02 | Métriques calculées | Chaque tournée a distance, durée et CO2 estimés |
| POST-S03 | Aucune modification | Les données système ne sont pas modifiées |
| POST-S04 | Options disponibles | Le gestionnaire peut accepter ou modifier les propositions |

### 4.2 En cas d'échec

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-E01 | Message informatif | Un message explique pourquoi aucune recommandation n'est possible |
| POST-E02 | Alternatives proposées | Le système suggère des actions (ex: libérer des véhicules) |

---

## 5. Scénario Nominal (Flot Principal)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Gestionnaire | Accède à la page "Routes & Optimisation" |
| 2 | Système | Affiche l'onglet "Recommandations" |
| 3 | Gestionnaire | Clique sur "Générer des recommandations" |
| 4 | Système | Charge les données actuelles : <br/>- Tous les conteneurs avec leur fillLevel <br/>- Tous les véhicules avec leur statut <br/>- Tous les employés avec leur statut |
| 5 | Système | Identifie les conteneurs urgents (fillLevel ≥ 80%) |
| 6 | Système | Trie les conteneurs par priorité décroissante (fillLevel élevé d'abord) |
| 7 | Système | Liste les véhicules disponibles (statut AVAILABLE) |
| 8 | Système | Pour chaque véhicule disponible, applique l'algorithme greedy : |
| 8.1 | Système | - Initialise une route vide pour ce véhicule |
| 8.2 | Système | - Parcourt les conteneurs prioritaires non encore assignés |
| 8.3 | Système | - Ajoute le conteneur si poids total ≤ capacité véhicule |
| 8.4 | Système | - Répète jusqu'à capacité atteinte ou plus de conteneurs |
| 9 | Système | Pour chaque route générée, calcule l'itinéraire optimal (plus proche voisin) |
| 10 | Système | Calcule les métriques de chaque route : <br/>- Distance totale (km) <br/>- Durée estimée (min) <br/>- Conteneurs collectés <br/>- Économie CO2 (kg) |
| 11 | Système | Affiche la liste des tournées recommandées sous forme de cards |
| 12 | Gestionnaire | Consulte les recommandations proposées |
| 13 | Gestionnaire | Peut cliquer sur une recommandation pour voir le détail |
| 14 | Système | Affiche la carte avec l'itinéraire et la liste des stops |
| 15 | Gestionnaire | Peut accepter une recommandation pour créer la tournée |
| 16 | - | Si acceptation : Bascule vers UC06 avec données pré-remplies |

---

## 6. Scénarios Alternatifs

### A1 : Aucun conteneur urgent (>80%) (étape 5)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 5a | Système | Détecte qu'aucun conteneur n'a un fillLevel ≥ 80% |
| 5b | Système | Affiche un message informatif : <br/>"Aucun conteneur n'est actuellement critique. Tous les niveaux sont sous 80%." |
| 5c | Système | Propose d'abaisser le seuil à 50% (option) |
| 5d | Gestionnaire | Peut accepter le seuil réduit ou quitter |
| 5e | - | Si seuil réduit, retour à l'étape 5 avec nouveau seuil |

### A2 : Aucun véhicule disponible (étape 7)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 7a | Système | Détecte que tous les véhicules sont ON_ROUTE ou MAINTENANCE |
| 7b | Système | Affiche : "Aucun véhicule disponible. Attendez la fin des tournées en cours." |
| 7c | Système | Affiche la liste des véhicules occupés avec leur tournée |
| 7d | - | Fin du cas d'utilisation |

### A3 : Capacité insuffisante pour tous les conteneurs urgents (étape 8)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 8a | Système | Détecte que tous les véhicules sont pleins mais des conteneurs restent |
| 8b | Système | Génère les routes avec les conteneurs pris |
| 8c | Système | Affiche un avertissement : <br/>"X conteneurs urgents n'ont pas pu être inclus (capacité totale insuffisante)" |
| 8d | Gestionnaire | Peut créer les tournées partielles |

### A4 : Modification d'une recommandation (après étape 15)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 15a | Gestionnaire | Clique sur "Modifier" au lieu de "Accepter" |
| 15b | Système | Ouvre UC06 avec les données pré-remplies mais éditables |
| 15c | Gestionnaire | Peut ajouter/retirer des conteneurs, changer le véhicule |
| 15d | - | Suite dans UC06 |

### A5 : Rafraîchir les données (à tout moment)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Gestionnaire | Clique sur "Rafraîchir" ou recharge la page |
| *b | Système | Recharge les données à jour (fillLevel, statuts) |
| *c | Système | Recalcule les recommandations |
| *d | - | Retour à l'étape 5 |

### A6 : Appliquer un filtre sur les types de conteneurs (avant étape 5)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 3a | Gestionnaire | Sélectionne un filtre par type (ex: PLASTIC seulement) |
| 3b | Système | Ne considère que les conteneurs du type sélectionné |
| 3c | - | Retour à l'étape 5 avec conteneurs filtrés |

---

## 7. Scénarios d'Exception

### E1 : Timeout du calcul d'optimisation (étape 9)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 9a | Système | Le calcul dépasse le délai maximal (10 secondes) |
| 9b | Système | Interrompt le calcul |
| 9c | Système | Affiche les routes déjà calculées avec un message : <br/>"Calcul interrompu. Résultats partiels affichés." |

### E2 : Fichiers XML inaccessibles (étape 4)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 4a | Système | Impossible de charger containers.xml ou vehicles.xml |
| 4b | Système | Affiche : "Erreur de chargement des données" |
| 4c | - | Fin du cas d'utilisation |

### E3 : Aucun employé DRIVER disponible (implicite)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Système | Génère les routes mais signale le manque de chauffeurs |
| *b | Système | Avertissement : "Aucun chauffeur disponible - Les routes ne pourront pas démarrer" |
| *c | Gestionnaire | Peut accepter les routes (assignation chauffeur ultérieure) |

---

## 8. Exigences Non Fonctionnelles

### 8.1 Performance

| ID | Exigence | Valeur cible |
|----|----------|--------------|
| ENF-P01 | Temps de calcul total | < 5 secondes pour 100 conteneurs |
| ENF-P02 | Temps d'affichage | < 1 seconde après calcul |
| ENF-P03 | Nombre max de routes | 10 routes recommandées maximum |

### 8.2 Utilisabilité

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-U01 | Présentation claire | Cards avec métriques visibles |
| ENF-U02 | Comparaison aisée | Métriques standardisées pour chaque route |
| ENF-U03 | Actions rapides | Boutons Accepter/Modifier directement accessibles |
| ENF-U04 | Carte interactive | Visualisation de chaque route sur demande |

### 8.3 Algorithme

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-A01 | Stratégie | Greedy bin-packing (glouton) |
| ENF-A02 | Priorité | Conteneurs les plus remplis traités en premier |
| ENF-A03 | Optimisation itinéraire | Plus proche voisin (TSP heuristique) |
| ENF-A04 | Qualité solution | Pas d'optimalité garantie, solution acceptable |

### 8.4 Précision des estimations

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-E01 | Distance | Formule Haversine, précision ±5% |
| ENF-E02 | Durée | Formule (distance × 2) + (stops × 5), ±15% |
| ENF-E03 | CO2 | Estimation forfaitaire, valeur indicative |

---

## 9. Règles Métier

| ID | Règle | Description |
|----|-------|-------------|
| RG11 | Seuil priorité | Les conteneurs avec fillLevel ≥ 80% sont considérés urgents |
| RG12 | Objectif optimisation | Minimiser la distance totale parcourue |
| RG13 | Estimation CO2 | Économie CO2 = 0.5 kg par conteneur collecté |
| RG14 | Tri priorité | Les conteneurs sont triés par fillLevel décroissant |
| RG15 | Véhicule premier | Les véhicules de plus grande capacité sont remplis en premier |
| RG16 | Contrainte capacité | Poids total des conteneurs ≤ Capacité du véhicule |
| RG17 | Poids estimé | Poids conteneur = fillLevel × capacité (ex: 80% × 300kg = 240kg) |
| RG18 | Recommandation non contraignante | Les recommandations n'engagent pas le gestionnaire |

---

## 10. Points d'Extension

### Dépendances (prérequis)

| UC | Relation | Description |
|----|----------|-------------|
| UC01 | Prérequis | Authentification obligatoire |
| UC03 | Prérequis | Des conteneurs doivent exister |
| UC04 | Prérequis | Des véhicules doivent exister |

### Extensions (utilisent UC07)

| UC | Relation | Description |
|----|----------|-------------|
| UC06 | Suite | L'acceptation crée une tournée (données pré-remplies) |
| UC15 | Contexte | La simulation fait évoluer les fillLevel, actualisant les recommandations |

---

## 11. Algorithme Greedy Bin-Packing

### Description

L'algorithme **greedy bin-packing** (glouton) remplit séquentiellement les "bins" (véhicules) avec les "items" (conteneurs) par ordre de priorité.

### Pseudo-code

```
FONCTION GenererRecommandations()
    conteneurs ← ChargerConteneurs()
    vehicules ← ChargerVehiculesDisponibles()
    recommandations ← []
    
    // Filtrer et trier les conteneurs urgents
    urgents ← FILTRER(conteneurs, c => c.fillLevel >= 80%)
    TRIER(urgents, PAR c.fillLevel DESCENDANT)
    
    // Marquer tous les conteneurs comme non assignés
    nonAssignes ← COPIER(urgents)
    
    // Trier les véhicules par capacité décroissante
    TRIER(vehicules, PAR v.capacite DESCENDANT)
    
    POUR CHAQUE vehicule DANS vehicules
        SI nonAssignes EST VIDE ALORS
            SORTIR
        FIN SI
        
        route ← NouvelleRoute(vehicule)
        poidsTotal ← 0
        
        POUR CHAQUE conteneur DANS nonAssignes
            poidsConteneur ← conteneur.fillLevel × conteneur.capacite
            
            SI poidsTotal + poidsConteneur <= vehicule.capacite ALORS
                route.ajouterStop(conteneur)
                poidsTotal ← poidsTotal + poidsConteneur
                RETIRER(nonAssignes, conteneur)
            FIN SI
        FIN POUR
        
        SI route.stops.taille > 0 ALORS
            route.itineraire ← CalculerItineraireOptimal(route.stops)
            route.distance ← CalculerDistance(route.itineraire)
            route.duree ← (route.distance × 2) + (route.stops.taille × 5)
            route.co2 ← route.stops.taille × 0.5
            recommandations.ajouter(route)
        FIN SI
    FIN POUR
    
    RETOURNER recommandations
FIN FONCTION
```

### Exemple

```
Conteneurs urgents (triés) :
- cont-A : 95% → 285 kg
- cont-B : 88% → 264 kg
- cont-C : 82% → 246 kg
- cont-D : 80% → 240 kg

Véhicules disponibles :
- V1 : capacité 500 kg
- V2 : capacité 300 kg

Résultat :
Route 1 (V1) : cont-A (285kg) + cont-B (264kg) = impossible (549 > 500)
              → cont-A (285kg) + cont-C (246kg) = impossible (531 > 500)
              → cont-A (285kg) seul = 285kg ✓
              
Route 2 (V2) : cont-B (264kg) seul = 264kg ✓

cont-C et cont-D non assignés → Avertissement affiché
```

---

## 12. Maquette de l'Interface

```
┌────────────────────────────────────────────────────────────────────────────┐
│ ECOWASTE MANAGER                                              [Déconnexion]│
├─────────┬──────────────────────────────────────────────────────────────────┤
│ MENU    │  ROUTES & OPTIMISATION                                           │
│─────────│──────────────────────────────────────────────────────────────────│
│         │  [Créer une route] [►Recommandations]                            │
│ Tableau │──────────────────────────────────────────────────────────────────│
│ de bord │                                                                   │
│─────────│  [Générer des recommandations]  [Rafraîchir]                     │
│ Employés│                                                                   │
│─────────│  ┌─ 5 conteneurs urgents détectés (>80%) ─────────────────────┐ │
│ Flotte  │  │                                                             │ │
│─────────│  │ 📊 Capacité totale véhicules : 1500 kg                     │ │
│ Conten. │  │ 📦 Poids total à collecter : 1035 kg                       │ │
│─────────│  │ ✓ Tous les conteneurs urgents peuvent être collectés       │ │
│►Routes  │  └─────────────────────────────────────────────────────────────┘ │
│─────────│                                                                   │
│ Rapports│  ═══════════════════════════════════════════════════════════════ │
│─────────│  RECOMMANDATION 1                                                 │
│ Calendr.│  ┌─────────────────────────────────────────────────────────────┐ │
│─────────│  │ 🚛 Véhicule: Camion ABC-123 (500 kg)                        │ │
│ Config. │  │ 📦 Conteneurs: 2 (cont-A, cont-C)                           │ │
│         │  │ 📍 Distance: 4.2 km                                         │ │
│         │  │ ⏱️  Durée: 18 min                                           │ │
│         │  │ 🌱 CO2 économisé: 1.0 kg                                    │ │
│         │  │                                                             │ │
│         │  │         [Voir détails]  [Modifier]  [Accepter] ✓           │ │
│         │  └─────────────────────────────────────────────────────────────┘ │
│         │                                                                   │
│         │  RECOMMANDATION 2                                                 │
│         │  ┌─────────────────────────────────────────────────────────────┐ │
│         │  │ 🚛 Véhicule: Camion GHI-789 (1000 kg)                       │ │
│         │  │ 📦 Conteneurs: 3 (cont-B, cont-D, cont-E)                   │ │
│         │  │ 📍 Distance: 7.8 km                                         │ │
│         │  │ ⏱️  Durée: 31 min                                           │ │
│         │  │ 🌱 CO2 économisé: 1.5 kg                                    │ │
│         │  │                                                             │ │
│         │  │         [Voir détails]  [Modifier]  [Accepter] ✓           │ │
│         │  └─────────────────────────────────────────────────────────────┘ │
│         │                                                                   │
└─────────┴──────────────────────────────────────────────────────────────────┘
```

### Modal "Voir détails"

```
┌────────────────────────────────────────────────────────────────┐
│             DÉTAILS DE LA RECOMMANDATION 1                     │
│────────────────────────────────────────────────────────────────│
│                                                                 │
│  🚛 Véhicule: Camion ABC-123                                   │
│     Capacité: 500 kg  |  Utilisée: 431 kg (86%)                │
│                                                                 │
│  📋 Itinéraire proposé:                                        │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                                                          │  │
│  │         [CARTE AVEC POLYLINE DE L'ITINÉRAIRE]            │  │
│  │                                                          │  │
│  │   📍 Départ: Centre Municipal                            │  │
│  │   1️⃣ → cont-A (PLASTIC, 95%, 285kg) - 1.5 km             │  │
│  │   2️⃣ → cont-C (ORGANIC, 82%, 246kg) - 1.2 km             │  │
│  │   🏁 Retour: Centre Municipal - 1.5 km                   │  │
│  │                                                          │  │
│  └──────────────────────────────────────────────────────────┘  │
│                                                                 │
│  📊 RÉCAPITULATIF                                              │
│  ───────────────────────────────────────────────────          │
│  Distance totale: 4.2 km                                       │
│  Durée estimée: 18 min                                         │
│  Poids collecté: 431 kg / 500 kg                               │
│  Économie CO2: 1.0 kg                                          │
│                                                                 │
│                 [Fermer]    [Modifier]    [Accepter] ✓         │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## 13. Diagramme de Séquence

Le diagramme de séquence correspondant à ce cas d'utilisation sera créé dans le fichier `chapitre2_diag06_seq_uc07_recommandations.puml`.

---

## 14. Traçabilité

### Vers les besoins fonctionnels

| Besoin | Description | Couverture |
|--------|-------------|:----------:|
| BF-M05 | Optimiser les routes de collecte | ✓ |
| BF-M01 | Visualiser état global | ✓ (conteneurs critiques) |

### Vers l'architecture

| Composant | Rôle |
|-----------|------|
| `RouteOptimization.tsx` | Onglet Recommandations (Frontend) |
| `RouteController.java` | API REST `/api/routes/recommendations` |
| `RouteRecommendationService.java` | Algorithme bin-packing |
| `OptimizationService.java` | Calcul itinéraire optimal |
| `WasteContainerRepository.java` | Lecture des conteneurs |
| `VehicleRepository.java` | Véhicules disponibles |

### Vers les entités

| Entité | Rôle dans UC07 |
|--------|----------------|
| `WasteContainer` | Source des données fillLevel |
| `Vehicle` | Contrainte de capacité |
| `Route` | Structure de la recommandation |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Spécification Use Case*
