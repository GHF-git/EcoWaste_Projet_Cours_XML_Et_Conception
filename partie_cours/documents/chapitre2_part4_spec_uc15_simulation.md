# Chapitre 2 - Partie 4 : Spécification du Cas d'Utilisation UC15

---

# UC15 : Contrôler la Simulation Temporelle

---

> **⚠️ Note importante** : La simulation temporelle n'est **PAS un acteur** du système. C'est une **fonctionnalité interne de démonstration** qui permet d'accélérer le temps pour visualiser le comportement du système (remplissage des conteneurs, progression des tournées) sans attendre en temps réel. Dans un système de production, cette fonctionnalité serait remplacée par des données réelles provenant de capteurs IoT.

---

## 1. Résumé

Le cas d'utilisation **Contrôler la simulation temporelle** permet au gestionnaire de manipuler le temps virtuel du système à des fins de démonstration et de test. Le gestionnaire peut démarrer, mettre en pause, et ajuster la vitesse d'écoulement du temps simulé. Cette fonctionnalité permet de visualiser en accéléré le remplissage progressif des conteneurs et la progression des tournées de collecte, sans attendre des heures ou des jours en temps réel.

---

## 2. Acteurs

| Type | Acteur | Description |
|------|--------|-------------|
| **Principal** | Gestionnaire (Manager) | Responsable utilisant la simulation pour démonstration |
| **Secondaire** | Timer système | Composant backend gérant les ticks de simulation |

> **Rappel** : Le "Système de Simulation" n'est pas un acteur externe mais un composant technique interne au système EcoWaste Manager.

---

## 3. Pré-conditions

| ID | Pré-condition | Description |
|----|---------------|-------------|
| PRE-01 | Gestionnaire authentifié | L'utilisateur est connecté avec un rôle MANAGER |
| PRE-02 | Système opérationnel | Le backend et le service de simulation sont actifs |
| PRE-03 | Données initialisées | Des conteneurs et potentiellement des routes existent |
| PRE-04 | État simulation connu | L'état actuel (temps, vitesse, running) est récupérable |

---

## 4. Post-conditions

### 4.1 En cas de succès (Démarrage)

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-S01 | Simulation active | Le flag isRunning passe à true |
| POST-S02 | Temps avançant | currentTime s'incrémente selon la vitesse |
| POST-S03 | Conteneurs évoluant | Les fillLevel augmentent progressivement |
| POST-S04 | Routes progressant | Les routes ACTIVE avancent dans leurs stops |

### 4.2 En cas de succès (Arrêt/Pause)

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-P01 | Simulation stoppée | Le flag isRunning passe à false |
| POST-P02 | État préservé | currentTime et fillLevel conservés |

### 4.3 En cas d'échec

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-E01 | État inchangé | La simulation reste dans son état précédent |
| POST-E02 | Message d'erreur | Un message explicatif est affiché |

---

## 5. Scénario Nominal (Flot Principal)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Gestionnaire | Accède au tableau de bord (Dashboard) |
| 2 | Système | Affiche le panneau de contrôle de simulation en haut de page |
| 3 | Système | Affiche l'état actuel : <br/>- Temps simulé (format HH:MM) <br/>- Vitesse actuelle (1x, 2x, 5x, 60x) <br/>- Statut (En cours / En pause) |
| 4 | Gestionnaire | Sélectionne une vitesse de simulation dans le sélecteur |
| 5 | Système | Enregistre la nouvelle vitesse (speedMultiplier) |
| 6 | Gestionnaire | Clique sur le bouton "Démarrer ▶️" |
| 7 | Système | Active la simulation (isRunning = true) |
| 8 | Système | Démarre la boucle de simulation (tick toutes les secondes réelles) |
| 9 | Système | À chaque tick : <br/>- Avance currentTime de (1 seconde × speedMultiplier) <br/>- Calcule deltaTime = speedMultiplier secondes simulées |
| 10 | Système | Pour chaque conteneur : <br/>- fillLevel += fillRate × deltaTime <br/>- Si fillLevel > 100% → fillLevel = 100% |
| 11 | Système | Pour chaque route ACTIVE : <br/>- Avance la route selon le temps simulé <br/>- Si arrêt atteint → Collecte conteneur (fillLevel = 0%) <br/>- Si dernier arrêt → Route passe en COMPLETED |
| 12 | Système | Met à jour l'interface en temps réel (polling ou push) |
| 13 | Gestionnaire | Observe l'évolution du système (carte, tableaux, indicateurs) |
| 14 | Gestionnaire | Clique sur "Pause ⏸️" pour suspendre |
| 15 | Système | Arrête la boucle de simulation (isRunning = false) |
| 16 | Système | Préserve l'état actuel (temps, fillLevel, routes) |

---

## 6. Scénarios Alternatifs

### A1 : Passage en pause (à tout moment après étape 7)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Gestionnaire | Clique sur "Pause ⏸️" |
| *b | Système | Arrête la boucle de simulation |
| *c | Système | Le bouton devient "Reprendre ▶️" |
| *d | Gestionnaire | Peut modifier la vitesse pendant la pause |
| *e | Gestionnaire | Clique sur "Reprendre ▶️" pour continuer |
| *f | - | Retour à l'étape 8 |

### A2 : Changement de vitesse en cours (pendant la simulation)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Gestionnaire | Change le sélecteur de vitesse (ex: 2x → 60x) |
| *b | Système | Applique immédiatement la nouvelle vitesse |
| *c | Système | Le prochain tick utilisera le nouveau multiplicateur |
| *d | - | Simulation continue sans interruption |

### A3 : Avancement manuel du temps (tick manuel)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Gestionnaire | Clique sur "Tick +1" (bouton avancement manuel) |
| *b | Système | Avance le temps d'un tick (1 minute simulée) |
| *c | Système | Met à jour conteneurs et routes pour ce tick |
| *d | Système | Actualise l'affichage |
| *e | - | Simulation reste en pause (si elle l'était) |

### A4 : Réinitialisation du temps (reset)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Gestionnaire | Clique sur "Réinitialiser ⏮️" |
| *b | Système | Demande confirmation |
| *c | Gestionnaire | Confirme |
| *d | Système | Remet currentTime à 00:00 |
| *e | Système | Réinitialise les fillLevel selon configuration initiale |
| *f | Système | Met toutes les routes ACTIVE en PLANNED |

### A5 : Réinitialisation complète des données

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Gestionnaire | Clique sur "Reset données" |
| *b | Système | Demande confirmation "Toutes les données seront réinitialisées" |
| *c | Gestionnaire | Confirme |
| *d | Système | Recharge les données initiales depuis les fichiers de sauvegarde |
| *e | Système | Remet la simulation à l'état initial |

---

## 7. Scénarios d'Exception

### E1 : Service de simulation indisponible (étape 7)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 7a | Système | Impossible de communiquer avec le backend |
| 7b | Système | Affiche : "Service de simulation indisponible" |
| 7c | - | Boutons de contrôle désactivés |

### E2 : Désynchronisation client-serveur (étape 12)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 12a | Système | Le polling échoue plusieurs fois |
| 12b | Système | Affiche un indicateur de déconnexion |
| 12c | Système | Tente de se reconnecter automatiquement |
| 12d | - | Si échec prolongé, propose de rafraîchir la page |

### E3 : Fichier de simulation corrompu

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Système | Erreur lors de la lecture/écriture simulation_state.xml |
| *b | Système | Affiche une erreur technique |
| *c | Système | Propose de réinitialiser l'état de simulation |

---

## 8. Exigences Non Fonctionnelles

### 8.1 Performance

| ID | Exigence | Valeur cible |
|----|----------|--------------|
| ENF-P01 | Intervalle de tick | 1 seconde réelle (configurable) |
| ENF-P02 | Temps de mise à jour | < 500 ms pour affichage |
| ENF-P03 | Charge serveur | Tick léger, pas d'impact majeur |

### 8.2 Fiabilité

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-F01 | Persistance état | L'état de simulation est sauvegardé |
| ENF-F02 | Reprise après arrêt | La simulation reprend où elle s'est arrêtée |
| ENF-F03 | Cohérence données | Les fillLevel et routes sont synchronisés |

### 8.3 Interface utilisateur

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-U01 | Contrôles visibles | Panneau de simulation toujours accessible |
| ENF-U02 | Feedback immédiat | Changement de vitesse instantané |
| ENF-U03 | Indicateur temps | Affichage clair du temps simulé |
| ENF-U04 | Statut visible | État running/paused clairement indiqué |

### 8.4 Temps réel

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-RT01 | Polling | Rafraîchissement automatique toutes les 2 secondes |
| ENF-RT02 | Synchronisation | Dashboard et carte mis à jour ensemble |

---

## 9. Règles Métier

| ID | Règle | Description |
|----|-------|-------------|
| RG14 | Vitesses disponibles | Les multiplicateurs sont : 1x, 2x, 5x, 60x |
| RG15 | Plafond fillLevel | Le taux de remplissage ne peut pas dépasser 100% |
| RG16 | Fin automatique route | Une tournée passe en COMPLETED quand tous les stops sont collectés |
| RG17 | Collecte = reset 0% | Quand un conteneur est collecté, son fillLevel repasse à 0% |
| RG18 | Taux de remplissage | Chaque conteneur a un fillRate (ex: 0.1%/min simulée) |
| RG19 | Temps initial | La simulation démarre à 00:00 (minuit) |
| RG20 | Durée journée | Une journée simulée = 24 heures simulées |
| RG21 | Vitesse 60x | À 60x, 1 minute réelle = 1 heure simulée |

---

## 10. Points d'Extension

### Dépendances (prérequis)

| UC | Relation | Description |
|----|----------|-------------|
| UC01 | Prérequis | Authentification obligatoire |
| UC03 | Contexte | Les conteneurs subissent le remplissage |
| UC08 | Contexte | Les routes actives progressent |

### Intégrations (UC affectés par la simulation)

| UC | Impact | Description |
|----|--------|-------------|
| UC02 | Affichage | Le dashboard affiche l'état temps réel simulé |
| UC03 | Données | Les fillLevel évoluent avec la simulation |
| UC06 | Création | Les routes créées peuvent démarrer en simulation |
| UC07 | Pertinence | Les recommandations changent selon fillLevel |
| UC17-18 | Driver | Le portail driver voit la progression de sa route |
| UC20 | Citizen | La carte citoyen montre les niveaux actualisés |

---

## 11. Modèle de Simulation

### Calcul du remplissage

```
À chaque tick (toutes les 1 seconde réelle) :

deltaTime = speedMultiplier × 1 seconde (en unités simulées)

Pour chaque conteneur :
    fillLevel = fillLevel + (fillRate × deltaTime)
    Si fillLevel > 100% :
        fillLevel = 100%
```

### Exemple avec vitesse 60x

```
Vitesse : 60x
Tick réel : 1 seconde
Temps simulé par tick : 60 secondes = 1 minute

Conteneur avec fillRate = 0.1%/minute :
- Après 1 tick : +0.1%
- Après 60 ticks (1 min réelle) : +6% (équivalent à 1 heure simulée)
- Après 1 heure réelle : +360% plafonné à 100%
```

### Progression des routes

```
À chaque tick :

Pour chaque route ACTIVE :
    timeElapsed = currentTime - route.startTime
    expectedProgress = timeElapsed / route.estimatedDuration
    
    Si expectedProgress >= (currentStopIndex + 1) / totalStops :
        Collecter le conteneur au stop actuel (fillLevel = 0%)
        currentStopIndex++
        
    Si currentStopIndex >= totalStops :
        route.status = COMPLETED
        vehicle.status = AVAILABLE
        employees.status = AVAILABLE
```

---

## 12. Maquette de l'Interface

### Panneau de contrôle (intégré au Dashboard)

```
┌────────────────────────────────────────────────────────────────────────────┐
│ ECOWASTE MANAGER                                              [Déconnexion]│
├────────────────────────────────────────────────────────────────────────────┤
│ ┌────────────────────────────────────────────────────────────────────────┐ │
│ │ 🕐 SIMULATION        Temps: 14:35    Vitesse: [1x][2x][5x][60x]       │ │
│ │                                                                        │ │
│ │ [▶️ Démarrer]  [⏸️ Pause]  [⏮️ Reset]  [+1 Tick]     ● En pause       │ │
│ └────────────────────────────────────────────────────────────────────────┘ │
├─────────┬──────────────────────────────────────────────────────────────────┤
│ MENU    │  TABLEAU DE BORD                                                 │
│─────────│                                                                   │
│►Dashboard│  (Contenu du dashboard mis à jour en temps réel)               │
│─────────│                                                                   │
```

### États des boutons

**Simulation en pause** :
```
[▶️ Démarrer]  [⏸️ Pause]  [⏮️ Reset]  [+1 Tick]     ⚪ En pause
```

**Simulation en cours** :
```
[▶️ Démarrer]  [⏸️ Pause]  [⏮️ Reset]  [+1 Tick]     🟢 En cours (2x)
```

### Visualisation des effets

```
┌─ AVANT SIMULATION ──────────┐    ┌─ APRÈS 10 MIN SIMULÉES ─────┐
│ cont-001: 45% 🟢            │    │ cont-001: 46% 🟢            │
│ cont-002: 78% 🟡            │    │ cont-002: 79% 🟡            │
│ cont-003: 82% 🔴            │    │ cont-003: 83% 🔴            │
│ Route-01: En cours (stop 2) │    │ Route-01: En cours (stop 3) │
└─────────────────────────────┘    └─────────────────────────────┘
```

---

## 13. Diagramme de Séquence

Le diagramme de séquence correspondant à ce cas d'utilisation sera créé dans le fichier `chapitre2_diag07_seq_uc15_simulation.puml`.

---

## 14. Traçabilité

### Vers les besoins fonctionnels

| Besoin | Description | Couverture |
|--------|-------------|:----------:|
| BF-M01 | Visualiser état global en temps réel | ✓ (via simulation) |
| Démo | Fonctionnalité de démonstration | ✓ |

### Vers l'architecture

| Composant | Rôle |
|-----------|------|
| `Dashboard.tsx` | Panneau de contrôle simulation (Frontend) |
| `SimulationControls.tsx` | Composant boutons simulation |
| `SimulationController.java` | API REST `/api/simulation/*` |
| `SimulationService.java` | Logique de simulation (boucle @Scheduled) |
| `simulation_state.xml` | Persistance état simulation |

### Vers les entités

| Entité | Rôle dans UC15 |
|--------|----------------|
| `SimulationState` | currentTime, speedMultiplier, isRunning |
| `WasteContainer` | fillLevel mis à jour par simulation |
| `Route` | currentStopIndex, status mis à jour |

---

## 15. Considérations de Conception

### Pourquoi la simulation n'est pas un acteur ?

1. **Définition UML** : Un acteur est une entité **externe** au système qui interagit avec lui.

2. **La simulation est interne** : C'est un mécanisme technique du système lui-même, pas une entité externe.

3. **Pas d'objectif propre** : La simulation n'a pas de "but" comme un acteur humain. Elle répond aux commandes du gestionnaire.

4. **Analogie** : C'est comme un "mode test" ou "mode démo" du système, pas un utilisateur réel.

### En production

En environnement réel, cette fonctionnalité serait remplacée par :
- **Capteurs IoT** sur les conteneurs (mesure réelle du fillLevel)
- **GPS véhicules** (position réelle, progression réelle)
- **Horloge système** (temps réel, pas simulé)

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Spécification Use Case*
