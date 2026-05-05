# Chapitre 2 - Partie 4 : Spécification du Cas d'Utilisation UC03

---

# UC03 : Gérer les Conteneurs

---

## 1. Résumé

Le cas d'utilisation **Gérer les conteneurs** permet au gestionnaire d'administrer l'ensemble du parc de conteneurs de déchets de la municipalité. Ce cas d'utilisation englobe les opérations CRUD (Create, Read, Update, Delete) ainsi que la visualisation cartographique des conteneurs avec leur niveau de remplissage. C'est un cas d'utilisation central du système, car les conteneurs constituent l'entité métier principale autour de laquelle s'articulent les tournées de collecte.

---

## 2. Acteurs

| Type | Acteur | Description |
|------|--------|-------------|
| **Principal** | Gestionnaire (Manager) | Responsable municipal administrant le parc de conteneurs |
| **Secondaire** | Système cartographique | Composant Leaflet affichant les conteneurs sur la carte |
| **Secondaire** | Service de validation | Composant vérifiant la localisation dans les limites municipales |

---

## 3. Pré-conditions

| ID | Pré-condition | Description |
|----|---------------|-------------|
| PRE-01 | Gestionnaire authentifié | L'utilisateur est connecté avec un rôle MANAGER (UC01 réalisé) |
| PRE-02 | Système opérationnel | Le service backend et la base XML sont accessibles |
| PRE-03 | Carte chargée | Le composant cartographique Leaflet est initialisé |
| PRE-04 | Paramètres municipaux définis | Le centre et le rayon de la municipalité sont configurés |

---

## 4. Post-conditions

### 4.1 En cas de succès (Création)

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-C01 | Conteneur créé | Un nouveau conteneur est enregistré dans containers.xml |
| POST-C02 | ID généré | Un identifiant unique UUID est attribué au conteneur |
| POST-C03 | Marqueur ajouté | Le conteneur apparaît sur la carte |
| POST-C04 | Liste mise à jour | Le tableau des conteneurs affiche le nouvel élément |

### 4.2 En cas de succès (Modification)

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-M01 | Données mises à jour | Les modifications sont persistées dans containers.xml |
| POST-M02 | Carte actualisée | La position/couleur du marqueur est mise à jour |

### 4.3 En cas de succès (Suppression)

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-D01 | Conteneur supprimé | Le conteneur est retiré de containers.xml |
| POST-D02 | Marqueur retiré | Le conteneur disparaît de la carte |

### 4.4 En cas d'échec

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-E01 | Données inchangées | Aucune modification n'est persistée |
| POST-E02 | Message d'erreur | Un message explicatif est affiché |

---

## 5. Scénario Nominal (Flot Principal)

### 5.1 Consulter la liste des conteneurs

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Gestionnaire | Accède au menu "Conteneurs" depuis la barre latérale |
| 2 | Système | Charge la liste des conteneurs depuis containers.xml |
| 3 | Système | Affiche la page avec : <br/>- Carte interactive avec tous les marqueurs <br/>- Tableau listant les conteneurs |
| 4 | Gestionnaire | Visualise l'état du parc de conteneurs |
| 5 | Gestionnaire | Peut filtrer par type (PLASTIC, GLASS, ORGANIC, PAPER, GENERAL) |
| 6 | Gestionnaire | Peut cliquer sur un marqueur pour voir les détails |

### 5.2 Ajouter un nouveau conteneur

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Gestionnaire | Clique sur le bouton "Ajouter un conteneur" |
| 2 | Système | Affiche le formulaire de création avec les champs : <br/>- Type de déchet (liste déroulante) <br/>- Capacité (kg) <br/>- Taux de remplissage initial (%) <br/>- Position (latitude, longitude) |
| 3 | Gestionnaire | Sélectionne le type de conteneur |
| 4 | Gestionnaire | Saisit la capacité (défaut : 300 kg) |
| 5 | Gestionnaire | Clique sur la carte pour positionner le conteneur |
| 6 | Système | Capture les coordonnées du clic (lat, lng) |
| 7 | Système | Affiche un aperçu du marqueur à la position choisie |
| 8 | Gestionnaire | Clique sur "Enregistrer" |
| 9 | Système | Valide que la position est dans le rayon municipal (Haversine) |
| 10 | Système | Génère un ID unique (UUID) |
| 11 | Système | Enregistre le conteneur dans containers.xml |
| 12 | Système | Affiche un message de succès "Conteneur créé avec succès" |
| 13 | Système | Met à jour la liste et la carte |

### 5.3 Modifier un conteneur existant

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Gestionnaire | Clique sur l'icône "Modifier" d'un conteneur dans le tableau |
| 2 | Système | Affiche le formulaire de modification pré-rempli |
| 3 | Gestionnaire | Modifie les champs souhaités (type, capacité, position) |
| 4 | Gestionnaire | Clique sur "Enregistrer les modifications" |
| 5 | Système | Valide les nouvelles données |
| 6 | Système | Met à jour le conteneur dans containers.xml |
| 7 | Système | Affiche un message de succès "Conteneur modifié" |
| 8 | Système | Actualise la liste et la carte |

### 5.4 Supprimer un conteneur

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Gestionnaire | Clique sur l'icône "Supprimer" d'un conteneur |
| 2 | Système | Affiche une demande de confirmation |
| 3 | Gestionnaire | Confirme la suppression |
| 4 | Système | Vérifie que le conteneur n'est pas dans une tournée active |
| 5 | Système | Supprime le conteneur de containers.xml |
| 6 | Système | Affiche un message de succès "Conteneur supprimé" |
| 7 | Système | Met à jour la liste et retire le marqueur de la carte |

---

## 6. Scénarios Alternatifs

### A1 : Conteneur déjà existant à cette localisation (Création - étape 9)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 9a | Système | Détecte un conteneur existant dans un rayon de 10 mètres |
| 9b | Système | Affiche un avertissement : "Un conteneur existe déjà à proximité" |
| 9c | Gestionnaire | Peut confirmer pour créer quand même ou annuler |
| 9d | - | Si confirmation, retour à l'étape 10 ; sinon, retour à l'étape 5 |

### A2 : Données de localisation invalides (Création - étape 9)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 9a | Système | Calcule la distance Haversine depuis le centre municipal |
| 9b | Système | Détecte que la position est hors du rayon autorisé |
| 9c | Système | Affiche l'erreur : "Cette position est en dehors des limites de la municipalité" |
| 9d | - | Retour à l'étape 5 pour repositionner |

### A3 : Conteneur utilisé dans une tournée active (Suppression - étape 4)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 4a | Système | Détecte que le conteneur fait partie d'une route ACTIVE ou PLANNED |
| 4b | Système | Affiche l'erreur : "Impossible de supprimer : conteneur assigné à une tournée" |
| 4c | Système | Indique les routes concernées |
| 4d | - | Fin du sous-scénario (suppression annulée) |

### A4 : Capacité invalide (Création/Modification - étape 8/4)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 8a | Système | Détecte une capacité <= 0 ou non numérique |
| 8b | Système | Affiche l'erreur : "La capacité doit être un nombre positif" |
| 8c | - | Retour à l'étape 4 |

### A5 : Taux de remplissage invalide (Création/Modification)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 8a | Système | Détecte un taux < 0% ou > 100% |
| 8b | Système | Affiche l'erreur : "Le taux doit être entre 0 et 100%" |
| 8c | - | Retour au formulaire |

### A6 : Consultation avec filtre par type (Consultation - étape 5)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 5a | Gestionnaire | Sélectionne un filtre (ex: PLASTIC) |
| 5b | Système | Filtre la liste et les marqueurs affichés |
| 5c | Système | N'affiche que les conteneurs du type sélectionné |

---

## 7. Scénarios d'Exception

### E1 : Fichier containers.xml inaccessible (étape 2 Consultation)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 2a | Système | Impossible de lire le fichier XML |
| 2b | Système | Affiche : "Erreur lors du chargement des conteneurs" |
| 2c | Système | Journalise l'erreur technique |
| 2d | - | Page affichée avec liste et carte vides |

### E2 : Erreur de persistance (étape 11 Création)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 11a | Système | Échec de l'écriture dans containers.xml |
| 11b | Système | Affiche : "Erreur lors de l'enregistrement" |
| 11c | Système | Les données saisies restent dans le formulaire |
| 11d | - | Gestionnaire peut réessayer |

### E3 : Service cartographique indisponible (étape 3 Consultation)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 3a | Système | Les tuiles OpenStreetMap ne chargent pas |
| 3b | Système | Affiche la carte avec fond gris et message d'erreur |
| 3c | Système | Le tableau des conteneurs reste fonctionnel |

### E4 : Parsing XML corrompu (étape 2)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 2a | Système | Erreur JAXB lors du unmarshalling |
| 2b | Système | Affiche : "Fichier de données corrompu" |
| 2c | Système | Propose de restaurer une sauvegarde ou contacter l'admin |

---

## 8. Exigences Non Fonctionnelles

### 8.1 Performance

| ID | Exigence | Valeur cible |
|----|----------|--------------|
| ENF-P01 | Temps de chargement liste | < 2 secondes pour 500 conteneurs |
| ENF-P02 | Temps de création conteneur | < 1 seconde |
| ENF-P03 | Rafraîchissement carte | < 500 ms après modification |

### 8.2 Utilisabilité

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-U01 | Sélection carte | Positionnement par clic intuitif sur la carte |
| ENF-U02 | Feedback visuel | Marqueur d'aperçu avant validation |
| ENF-U03 | Codage couleur | Vert (<50%), Orange (50-80%), Rouge (>80%) |
| ENF-U04 | Icônes par type | Icônes distinctes pour chaque type de déchet |

### 8.3 Intégrité des données

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-I01 | Validation Haversine | Vérification position dans zone municipale |
| ENF-I02 | Unicité ID | Génération UUID pour éviter les doublons |
| ENF-I03 | Cohérence | Pas de suppression si conteneur en route active |

### 8.4 Cartographie

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-C01 | Librairie | Leaflet.js avec tuiles OpenStreetMap |
| ENF-C02 | Zoom | Zoom adaptatif selon les marqueurs visibles |
| ENF-C03 | Clustering | Regroupement des marqueurs si zoom éloigné (optionnel) |

---

## 9. Règles Métier

| ID | Règle | Description |
|----|-------|-------------|
| RG04 | Capacité par défaut | Un conteneur a une capacité par défaut de 300 kg |
| RG05 | Plage remplissage | Le taux de remplissage est compris entre 0% et 100% inclus |
| RG06 | Validation géographique | La localisation doit être dans le rayon défini pour la municipalité (calcul Haversine) |
| RG07 | Types autorisés | Les types valides sont : PLASTIC, GLASS, ORGANIC, PAPER, GENERAL |
| RG08 | Seuil critique | Un conteneur avec fillLevel ≥ 80% est considéré comme critique |
| RG09 | Collecte prioritaire | Les conteneurs critiques sont prioritaires pour les recommandations de tournées |
| RG10 | Protection suppression | Un conteneur assigné à une route ACTIVE ne peut pas être supprimé |

---

## 10. Points d'Extension

Le cas d'utilisation UC03 est un **prérequis** pour les cas d'utilisation suivants :

| UC | Extension | Description |
|----|-----------|-------------|
| UC06 | Créer une tournée manuelle | Les conteneurs sont sélectionnables pour composer une route |
| UC07 | Consulter recommandations | L'algorithme utilise les conteneurs critiques (>80%) |
| UC14 | Exporter données XML | Les conteneurs peuvent être exportés |
| UC13 | Importer données XML | De nouveaux conteneurs peuvent être importés |
| UC15 | Contrôler simulation | La simulation fait évoluer le fillLevel des conteneurs |

### Relation avec UC20-23 (Portail Citoyen)

| UC | Relation | Description |
|----|----------|-------------|
| UC20 | Consultation | Les citoyens voient les conteneurs sur la carte publique |
| UC21 | Signalement | Les citoyens signalent des conteneurs débordants |
| UC23 | Demande | Les citoyens demandent de nouveaux conteneurs |
| UC11 | Traitement | Le gestionnaire traite les demandes et peut créer des conteneurs |

---

## 11. Maquette de l'Interface

```
┌────────────────────────────────────────────────────────────────────────────┐
│ ECOWASTE MANAGER                                              [Déconnexion]│
├─────────┬──────────────────────────────────────────────────────────────────┤
│ MENU    │  GESTION DES CONTENEURS                                          │
│─────────│──────────────────────────────────────────────────────────────────│
│         │  [+ Ajouter]  [Export XML]  Filtre: [Tous les types ▼]           │
│ Tableau │──────────────────────────────────────────────────────────────────│
│ de bord │                                                                   │
│─────────│  ┌──────────────────────────────────────────────────────────────┐│
│ Employés│  │                                                              ││
│─────────│  │                    CARTE LEAFLET                             ││
│ Flotte  │  │                                                              ││
│─────────│  │      🟢 Conteneur OK       🔴 Conteneur plein                ││
│►Conten. │  │      🟡 Conteneur moyen    📍 Position cliquée               ││
│─────────│  │                                                              ││
│ Routes  │  │                                                              ││
│─────────│  └──────────────────────────────────────────────────────────────┘│
│ Rapports│                                                                   │
│─────────│  ┌──────────────────────────────────────────────────────────────┐│
│ Calendr.│  │ ID        │ Type    │ Capacité │ Remplissage │ Actions      ││
│─────────│  │───────────│─────────│──────────│─────────────│──────────────││
│ Config. │  │ cont-001  │ PLASTIC │ 300 kg   │ 45% 🟢      │ [✏️] [🗑️]    ││
│         │  │ cont-002  │ GLASS   │ 300 kg   │ 82% 🔴      │ [✏️] [🗑️]    ││
│         │  │ cont-003  │ ORGANIC │ 300 kg   │ 67% 🟡      │ [✏️] [🗑️]    ││
│         │  │ cont-004  │ PAPER   │ 300 kg   │ 23% 🟢      │ [✏️] [🗑️]    ││
│         │  │ ...                                                          ││
│         │  └──────────────────────────────────────────────────────────────┘│
└─────────┴──────────────────────────────────────────────────────────────────┘
```

### Formulaire de création (Modal)

```
┌────────────────────────────────────────────┐
│        AJOUTER UN CONTENEUR                │
│────────────────────────────────────────────│
│                                            │
│ Type de déchet                             │
│ ┌────────────────────────────────────────┐ │
│ │ PLASTIC                              ▼ │ │
│ └────────────────────────────────────────┘ │
│                                            │
│ Capacité (kg)                              │
│ ┌────────────────────────────────────────┐ │
│ │ 300                                    │ │
│ └────────────────────────────────────────┘ │
│                                            │
│ Taux de remplissage initial (%)            │
│ ┌────────────────────────────────────────┐ │
│ │ 0                                      │ │
│ └────────────────────────────────────────┘ │
│                                            │
│ Position : Cliquez sur la carte            │
│ ┌────────────────────────────────────────┐ │
│ │        [Mini carte cliquable]          │ │
│ │                                        │ │
│ │            📍 (48.8566, 2.3522)        │ │
│ └────────────────────────────────────────┘ │
│ Lat: 48.8566    Lng: 2.3522                │
│                                            │
│            [Annuler]    [Enregistrer]      │
│                                            │
└────────────────────────────────────────────┘
```

---

## 12. Diagramme de Séquence

Le diagramme de séquence correspondant à ce cas d'utilisation sera créé dans le fichier `chapitre2_diag04_seq_uc03_gerer_conteneurs.puml`.

---

## 13. Traçabilité

### Vers les besoins fonctionnels

| Besoin | Description | Couverture |
|--------|-------------|:----------:|
| BF-M04 | Gérer les conteneurs avec carte | ✓ |
| BF-M01 | Visualiser état global | ✓ (vue carte) |

### Vers l'architecture

| Composant | Rôle |
|-----------|------|
| `Containers.tsx` | Page de gestion des conteneurs (Frontend) |
| `ContainerController.java` | API REST `/api/containers` (Backend) |
| `WasteContainerRepository.java` | Persistance containers.xml |
| `MunicipalityService.java` | Validation Haversine de la position |
| `MapComponent.tsx` | Composant carte Leaflet |

### Vers les entités

| Entité | Attributs clés |
|--------|----------------|
| `WasteContainer` | id, type, capacity, fillLevel, latitude, longitude |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Spécification Use Case*
