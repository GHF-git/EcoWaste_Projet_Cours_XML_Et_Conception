# Chapitre 2 - Partie 4 : Spécification du Cas d'Utilisation UC20

---

# UC20 : Consulter la Carte des Conteneurs (Portail Citoyen)

---

## 1. Résumé

Le cas d'utilisation **Consulter la carte des conteneurs** permet aux citoyens d'accéder à une carte interactive affichant la localisation et l'état de tous les conteneurs de déchets de la municipalité. Cette fonctionnalité est publique et accessible **sans authentification** via le portail citoyen. Les citoyens peuvent visualiser les niveaux de remplissage (code couleur), filtrer par type de déchet, et obtenir des informations sur chaque conteneur pour planifier leur dépôt de déchets.

---

## 2. Acteurs

| Type | Acteur | Description |
|------|--------|-------------|
| **Principal** | Citoyen (Citizen) | Habitant de la municipalité consultant les conteneurs |
| **Secondaire** | Service cartographique | Composant Leaflet affichant la carte (OpenStreetMap) |

---

## 3. Pré-conditions

| ID | Pré-condition | Description |
|----|---------------|-------------|
| PRE-01 | Portail accessible | Le portail citoyen est opérationnel |
| PRE-02 | Données conteneurs | La base de données des conteneurs est accessible |
| PRE-03 | Service carte | Le service cartographique (Leaflet/OSM) est disponible |
| PRE-04 | Navigateur compatible | Le citoyen utilise un navigateur moderne supportant Leaflet |

> **Note** : Aucune authentification n'est requise pour ce cas d'utilisation.

---

## 4. Post-conditions

### 4.1 En cas de succès

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-S01 | Carte affichée | La carte interactive est visible avec les conteneurs |
| POST-S02 | Données à jour | Les niveaux de remplissage reflètent l'état actuel |
| POST-S03 | Navigation possible | Le citoyen peut interagir avec la carte |

### 4.2 En cas d'échec

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-E01 | Message d'erreur | Un message explicatif est affiché |
| POST-E02 | Alternative proposée | Une liste non cartographique peut être affichée |

---

## 5. Scénario Nominal (Flot Principal)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Citoyen | Accède à l'URL du portail citoyen (ex: /citizen-portal) |
| 2 | Système | Charge la page du portail citoyen |
| 3 | Système | Initialise la carte Leaflet centrée sur la municipalité |
| 4 | Système | Charge la liste des conteneurs depuis le backend |
| 5 | Système | Affiche les marqueurs sur la carte avec code couleur : <br/>- 🟢 Vert : fillLevel < 50% <br/>- 🟡 Orange : 50% ≤ fillLevel < 80% <br/>- 🔴 Rouge : fillLevel ≥ 80% |
| 6 | Citoyen | Visualise la carte avec tous les conteneurs |
| 7 | Citoyen | Utilise les contrôles de zoom (+/-) pour ajuster la vue |
| 8 | Citoyen | Fait glisser la carte pour explorer la zone |
| 9 | Citoyen | Clique sur un marqueur de conteneur |
| 10 | Système | Affiche une popup avec les détails : <br/>- Type de déchet (icône + texte) <br/>- Taux de remplissage actuel (%) <br/>- Adresse approximative <br/>- Statut (disponible/bientôt plein/plein) |
| 11 | Citoyen | Ferme la popup |
| 12 | Citoyen | Peut choisir un filtre par type de déchet |
| 13 | Système | Filtre les marqueurs affichés selon le type sélectionné |

---

## 6. Scénarios Alternatifs

### A1 : Géolocalisation activée (avant étape 3)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 2a | Système | Demande l'autorisation de géolocalisation au navigateur |
| 2b | Citoyen | Accepte la géolocalisation |
| 2c | Système | Récupère la position GPS du citoyen |
| 2d | Système | Centre la carte sur la position du citoyen |
| 2e | Système | Affiche un marqueur "Vous êtes ici" |
| 2f | - | Retour à l'étape 4 |

### A2 : Géolocalisation refusée ou indisponible

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 2a | Citoyen | Refuse la géolocalisation OU navigateur bloque |
| 2b | Système | Utilise le centre par défaut (centre municipal) |
| 2c | - | Retour à l'étape 3 avec centre par défaut |

### A3 : Aucun conteneur dans la zone affichée (après étape 8)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 8a | Citoyen | Navigue vers une zone sans conteneurs |
| 8b | Système | Affiche un message discret : "Aucun conteneur dans cette zone" |
| 8c | Système | Propose de revenir au centre municipal |

### A4 : Filtrage par type (à l'étape 12)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 12a | Citoyen | Sélectionne un filtre (ex: "PLASTIC") |
| 12b | Système | Masque les marqueurs des autres types |
| 12c | Système | N'affiche que les conteneurs plastique |
| 12d | Système | Met à jour le compteur de résultats |

### A5 : Recherche par adresse

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Citoyen | Utilise la barre de recherche d'adresse |
| *b | Citoyen | Saisit une adresse ou un lieu |
| *c | Système | Géocode l'adresse (via Nominatim/OSM) |
| *d | Système | Centre la carte sur l'adresse trouvée |
| *e | Système | Affiche les conteneurs à proximité |

### A6 : Affichage de la légende

| Étape | Acteur | Action |
|:-----:|--------|--------|
| *a | Citoyen | Clique sur l'icône légende (?) |
| *b | Système | Affiche une légende explicative : <br/>- Code couleur (vert/orange/rouge) <br/>- Icônes par type de déchet |

---

## 7. Scénarios d'Exception

### E1 : Service cartographique indisponible (étape 3)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 3a | Système | Impossible de charger les tuiles OpenStreetMap |
| 3b | Système | Affiche un fond gris avec message d'erreur |
| 3c | Système | Propose une vue liste alternative (sans carte) |

### E2 : Données conteneurs indisponibles (étape 4)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 4a | Système | L'API backend ne répond pas |
| 4b | Système | Affiche : "Données temporairement indisponibles" |
| 4c | Système | Propose de réessayer (bouton rafraîchir) |

### E3 : Navigateur non compatible

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 2a | Système | Détecte un navigateur très ancien |
| 2b | Système | Affiche un message recommandant un navigateur moderne |
| 2c | Système | Propose une version simplifiée (liste statique) |

---

## 8. Exigences Non Fonctionnelles

### 8.1 Performance

| ID | Exigence | Valeur cible |
|----|----------|--------------|
| ENF-P01 | Chargement carte | < 3 secondes |
| ENF-P02 | Chargement marqueurs | < 1 seconde pour 500 conteneurs |
| ENF-P03 | Réactivité pan/zoom | Fluide (60 fps) |
| ENF-P04 | Affichage popup | < 200 ms après clic |

### 8.2 Utilisabilité

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-U01 | Responsive | Adapté mobile, tablette, desktop |
| ENF-U02 | Touch-friendly | Gestes tactiles sur mobile |
| ENF-U03 | Accessibilité | Contraste couleurs suffisant |
| ENF-U04 | Intuitivité | Navigation standard Leaflet |

### 8.3 Accessibilité publique

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-A01 | Pas d'authentification | Accès libre sans compte |
| ENF-A02 | Multilingue | Interface en français (extensible) |
| ENF-A03 | Mode daltonien | Icônes distinctives en plus des couleurs |

### 8.4 Sécurité

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-S01 | Données limitées | Pas d'accès aux données sensibles |
| ENF-S02 | Lecture seule | Aucune modification possible |
| ENF-S03 | Rate limiting | Protection contre abus |

---

## 9. Règles Métier

| ID | Règle | Description |
|----|-------|-------------|
| RG18 | Code couleur vert | Conteneurs avec fillLevel < 50% affichés en vert (disponibles) |
| RG18b | Code couleur orange | Conteneurs avec 50% ≤ fillLevel < 80% affichés en orange (remplissage moyen) |
| RG18c | Code couleur rouge | Conteneurs avec fillLevel ≥ 80% affichés en rouge (bientôt pleins) |
| RG19 | Données publiques seulement | Le citoyen ne voit PAS : tournées en cours, véhicules, employés |
| RG20 | Centrage par défaut | La carte est centrée sur le centre municipal défini |
| RG21 | Zoom par défaut | Le niveau de zoom initial montre tous les conteneurs |
| RG22 | Types affichables | Tous les types sont affichables : PLASTIC, GLASS, ORGANIC, PAPER, GENERAL |
| RG23 | Mise à jour | Les données sont les plus récentes disponibles (dernier tick simulation) |

---

## 10. Points d'Extension

### Extensions directes (depuis UC20)

| UC | Relation | Description |
|----|----------|-------------|
| UC21 | Extension | Le citoyen peut signaler un débordement depuis la popup |
| UC22 | Extension | Le citoyen peut signaler un dysfonctionnement |
| UC23 | Extension | Le citoyen peut demander un nouveau conteneur (via formulaire) |

### Navigation portail citoyen

| UC | Relation | Description |
|----|----------|-------------|
| UC24 | Navigation | Lien vers "Mes signalements" |
| UC25 | Navigation | Lien vers "Statistiques communautaires" |

---

## 11. Maquette de l'Interface

### Page principale du portail citoyen

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 🌱 ECOWASTE - PORTAIL CITOYEN                          [Mes Signalements] │
├────────────────────────────────────────────────────────────────────────────┤
│ ┌────────────────────────────────────────────────────────────────────────┐ │
│ │ Rechercher une adresse...                                     🔍      │ │
│ └────────────────────────────────────────────────────────────────────────┘ │
│                                                                            │
│ ┌───────────────────────────────────────┐  ┌──────────────────────────────┐│
│ │                                       │  │ FILTRES                      ││
│ │                                       │  │                              ││
│ │         CARTE INTERACTIVE             │  │ Type de déchet :             ││
│ │         (OpenStreetMap)               │  │ [x] Tous                     ││
│ │                                       │  │ [ ] 🔵 Plastique             ││
│ │    🟢          🔴                     │  │ [ ] 🟢 Verre                 ││
│ │         🟡                            │  │ [ ] 🟤 Organique             ││
│ │                   🟢                  │  │ [ ] 📄 Papier                ││
│ │       🔴                  🟡          │  │ [ ] ⬛ Général               ││
│ │              📍                       │  │                              ││
│ │           (vous êtes ici)             │  │ ─────────────────────────    ││
│ │                                       │  │ LÉGENDE                      ││
│ │   [+]                                 │  │ 🟢 < 50% (disponible)        ││
│ │   [-]                                 │  │ 🟡 50-80% (moyen)            ││
│ │   [📍]                                │  │ 🔴 > 80% (bientôt plein)     ││
│ │                                       │  │                              ││
│ └───────────────────────────────────────┘  └──────────────────────────────┘│
│                                                                            │
│ ┌────────────────────────────────────────────────────────────────────────┐ │
│ │ 📊 42 conteneurs affichés  |  8 bientôt pleins  |  Dernière MAJ: 14:35│ │
│ └────────────────────────────────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────────────────────────────┘
```

### Popup détail conteneur

```
┌──────────────────────────────────────┐
│ 🔵 CONTENEUR PLASTIQUE               │
│──────────────────────────────────────│
│                                      │
│ 📍 Rue de la Liberté (approx.)       │
│                                      │
│ Remplissage : ████████░░ 78% 🟡      │
│                                      │
│ Statut : Bientôt plein               │
│ Dernière collecte : Il y a 2 jours   │
│                                      │
│ ─────────────────────────────────    │
│                                      │
│ [🚨 Signaler un problème]            │
│                                      │
└──────────────────────────────────────┘
```

### Version mobile

```
┌─────────────────────────────────┐
│ 🌱 ECOWASTE CITOYEN     [≡]    │
├─────────────────────────────────┤
│ [🔍 Rechercher...]              │
├─────────────────────────────────┤
│                                 │
│   ┌─────────────────────────┐   │
│   │                         │   │
│   │   CARTE PLEIN ÉCRAN    │   │
│   │                         │   │
│   │   🟢  🔴  🟡           │   │
│   │        📍               │   │
│   │                         │   │
│   │                         │   │
│   │              [+][-][📍] │   │
│   │                         │   │
│   └─────────────────────────┘   │
│                                 │
│ [Plastique][Verre][Bio][+]      │
│                                 │
│ 42 conteneurs • 8 pleins        │
│                                 │
└─────────────────────────────────┘
```

---

## 12. Diagramme de Séquence

Le diagramme de séquence correspondant à ce cas d'utilisation sera créé dans le fichier `chapitre2_diag08_seq_uc20_carte_citoyen.puml`.

---

## 13. Traçabilité

### Vers les besoins fonctionnels

| Besoin | Description | Couverture |
|--------|-------------|:----------:|
| BF-C01 | Citoyen visualise les conteneurs | ✓ |
| BF-C02 | Accès public sans authentification | ✓ |

### Vers l'architecture

| Composant | Rôle |
|-----------|------|
| `CitizenPortal.tsx` | Page principale portail citoyen |
| `CitizenMap.tsx` | Composant carte Leaflet |
| `ContainerController.java` | API GET /api/containers (données publiques) |
| `WasteContainerRepository.java` | Lecture containers.xml |

### Vers les entités

| Entité | Données exposées au citoyen |
|--------|------------------------------|
| `WasteContainer` | id, type, fillLevel, latitude, longitude |

> **Note** : Les informations sensibles (routes, employés, véhicules) ne sont **pas** exposées au portail citoyen.

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Spécification Use Case*
