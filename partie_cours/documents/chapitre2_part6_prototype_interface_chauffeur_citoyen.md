# Chapitre 2 - Partie 6 : Prototypes d'Interface Chauffeur et Citoyen

---

## Introduction

Ce document décrit les **prototypes d'interface utilisateur** pour les Portails Chauffeur et Citoyen du système EcoWaste Manager. Ces portails offrent des fonctionnalités ciblées et simplifiées par rapport au Portail Gestionnaire.

---

# PORTAIL CHAUFFEUR

Le Portail Chauffeur est une interface épurée, optimisée pour une utilisation sur tablette ou smartphone pendant les tournées de collecte.

---

## 1. Page de Connexion (Chauffeur)

### Objectif
Permettre à l'employé de s'authentifier pour accéder à son portail dédié.

### Éléments Visuels

| Zone | Contenu |
|------|---------|
| **Header** | Logo EcoWaste Manager, mention "Portail Chauffeur" |
| **Corps** | Formulaire de connexion centré |
| **Footer** | Lien vers support technique |

### Composants UI

| Composant | Description |
|-----------|-------------|
| **Champ Identifiant** | Input texte, label "Email employé" |
| **Champ Mot de passe** | Input password avec toggle visibilité |
| **Bouton connexion** | "Se connecter", couleur primaire |
| **Zone erreur** | Message en rouge si échec |

### Particularités

- Même formulaire que le gestionnaire
- Redirection automatique vers le portail chauffeur si rôle DRIVER
- Interface optimisée mobile-first

### Navigation

| Action | Destination |
|--------|-------------|
| Connexion réussie | Tableau de bord chauffeur |
| Échec | Reste sur la page avec message d'erreur |

---

## 2. Tableau de Bord Chauffeur

### Objectif
Afficher la tournée active et les informations essentielles pour le chauffeur.

### Éléments Visuels

| Zone | Contenu |
|------|---------|
| **Header** | Nom chauffeur, icône notification, bouton déconnexion |
| **Navigation** | Onglets : Mes Tournées, Historique, Profil |
| **Zone principale** | Tournée active OU message "Aucune tournée" |
| **Zone statistiques** | Cartes de statistiques personnelles |

### Structure Header

| Position | Éléments |
|----------|----------|
| **Gauche** | Logo EcoWaste (version réduite) |
| **Centre** | "Bonjour, [Prénom]" |
| **Droite** | Icône profil, Bouton déconnexion |

### Navigation Simplifiée

```
[🗺️ Mes Tournées] [📊 Historique] [👤 Profil]
```

### Zone Principale - Si Tournée Active

#### Carte Itinéraire

| Élément | Description |
|---------|-------------|
| **Carte Leaflet** | Vue centrée sur la zone de tournée |
| **Polyline** | Trajet à suivre (couleur primaire) |
| **Marqueur position** | Position actuelle du véhicule |
| **Marqueurs stops** | Conteneurs avec numérotation |
| **Marqueur actif** | Stop en cours surligné |

#### Liste des Arrêts

| Colonne | Description |
|---------|-------------|
| **Numéro** | Ordre dans l'itinéraire (1, 2, 3...) |
| **Type** | Icône type de déchet |
| **Adresse** | Localisation approximative |
| **Statut** | ✅ Collecté, 🔵 En cours, ⬜ À faire |
| **Action** | Bouton "Marquer collecté" |

#### Barre de Progression

| Élément | Description |
|---------|-------------|
| **Barre** | Progress bar (ex: 40% = 2/5 conteneurs) |
| **Texte** | "3/7 conteneurs collectés" |
| **Temps** | "Temps restant estimé : ~25 min" |

#### Actions Disponibles

| Bouton | Description |
|--------|-------------|
| **Marquer collecté** | Pour chaque stop, marque comme terminé |
| **Signaler problème** | Signale un problème sur un conteneur |
| **Pause tournée** | Met la tournée en pause (urgence) |

### Zone Principale - Si Aucune Tournée

```
┌────────────────────────────────────────┐
│                                        │
│      📭 Aucune tournée assignée        │
│                                        │
│   Vous n'avez pas de tournée           │
│   planifiée pour le moment.            │
│                                        │
│   Consultez votre responsable          │
│   ou attendez une nouvelle             │
│   assignation.                         │
│                                        │
│      [🔄 Rafraîchir]                   │
│                                        │
└────────────────────────────────────────┘
```

### Zone Statistiques Personnelles

| Carte | Contenu |
|-------|---------|
| **Tournées ce mois** | Nombre de tournées complétées |
| **Distance parcourue** | Total en km ce mois |
| **CO2 économisé** | Contribution personnelle en kg |
| **Conteneurs collectés** | Total ce mois |

### Interactions Utilisateur

1. **Marquer collecté** : Clic sur bouton → Confirmation → Stop mis à jour
2. **Signaler problème** : Ouvre modal avec formulaire simplifié
3. **Rafraîchir** : Recharge les données de tournée
4. **Navigation carte** : Zoom/pan sur la carte

---

## 3. Historique Chauffeur

### Objectif
Consulter les tournées passées et les statistiques associées.

### Composants UI

#### Filtres

| Filtre | Type |
|--------|------|
| **Période** | Select : Cette semaine, Ce mois, 3 derniers mois |
| **Statut** | Select : Toutes, Complétées, Annulées |

#### Liste des Tournées

| Colonne | Description |
|---------|-------------|
| **Date** | Date de la tournée (format DD/MM/YYYY) |
| **Heure** | Heure de début |
| **Conteneurs** | Nombre collecté / Total prévu |
| **Distance** | Distance parcourue en km |
| **Durée** | Temps total (HH:MM) |
| **Statut** | Badge (COMPLETED=vert, CANCELLED=rouge) |
| **Action** | "Voir détails" → Ouvre modal |

#### Modal Détails Tournée

| Élément | Description |
|---------|-------------|
| **En-tête** | Date et statut |
| **Carte** | Itinéraire avec tous les stops |
| **Liste stops** | Détail de chaque conteneur collecté |
| **Métriques** | Distance, durée, CO2 |
| **Équipe** | Autres membres si applicable |

### Interactions Utilisateur

- Sélection filtre → Liste mise à jour
- Clic "Voir détails" → Modal s'affiche
- Scroll infini ou pagination

---

## 4. Profil Chauffeur

### Objectif
Afficher les informations personnelles et statistiques globales.

### Composants UI

#### Informations Personnelles (Lecture seule)

| Champ | Valeur |
|-------|--------|
| **Nom complet** | Prénom NOM |
| **Email** | email@example.com |
| **Téléphone** | +216 XX XXX XXX |
| **Rôle** | DRIVER |
| **Municipalité** | Tunis |
| **Statut** | AVAILABLE / BUSY |

#### Statistiques Globales

| Statistique | Description |
|-------------|-------------|
| **Total tournées** | Depuis le début |
| **Tournées ce mois** | Ce mois en cours |
| **Distance totale** | Total parcouru (km) |
| **Conteneurs collectés** | Total carrière |
| **CO2 économisé** | Contribution totale |
| **Taux de complétion** | % de tournées terminées |

#### Actions

| Action | Description |
|--------|-------------|
| **Déconnexion** | Bouton en bas de page |

---

# PORTAIL CITOYEN

Le Portail Citoyen est une interface publique, accessible sans authentification pour la consultation. L'authentification est optionnelle pour le suivi des signalements.

---

## 1. Page d'Accueil Citoyen

### Objectif
Point d'entrée du portail citoyen avec navigation claire vers les fonctionnalités.

### Éléments Visuels

| Zone | Contenu |
|------|---------|
| **Header** | Logo, Navigation principale, Bouton connexion (optionnel) |
| **Hero** | Message de bienvenue, call-to-action |
| **Corps** | Accès rapide aux fonctionnalités |
| **Footer** | Liens utiles, mentions légales |

### Navigation Principale

```
[🏠 Accueil] [🗺️ Carte] [📝 Signaler] [📊 Communauté] [Connexion]
```

### Hero Section

```
┌────────────────────────────────────────────────────────────┐
│                                                            │
│  🌱 ECOWASTE - PORTAIL CITOYEN                            │
│                                                            │
│  Participez à une ville plus propre !                      │
│                                                            │
│  Consultez l'état des conteneurs et signalez              │
│  les problèmes dans votre quartier.                        │
│                                                            │
│       [Voir la carte]    [Faire un signalement]            │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

### Accès Rapide (Cards)

| Card | Description |
|------|-------------|
| **Carte des conteneurs** | "Trouvez les conteneurs près de chez vous" |
| **Signaler un problème** | "Débordement, dysfonctionnement, demande" |
| **Mes signalements** | "Suivez l'état de vos signalements" |
| **Statistiques** | "Impact collectif de notre communauté" |

### Particularités

- Pas d'authentification requise pour accéder à la carte
- Connexion optionnelle pour le suivi des signalements
- Design accueillant et informatif

---

## 2. Carte Interactive (Citoyen)

### Objectif
Visualiser tous les conteneurs sur une carte avec leur état en temps réel.

### Éléments Visuels

| Zone | Contenu |
|------|---------|
| **Header** | Navigation + Recherche d'adresse |
| **Carte** | Plein écran avec contrôles |
| **Panel latéral** | Filtres et légende (collapsible sur mobile) |
| **Footer** | Dernière mise à jour, compteurs |

### Composants Carte

#### Carte Leaflet

| Élément | Description |
|---------|-------------|
| **Tuiles** | OpenStreetMap |
| **Contrôles** | Zoom (+/-), Géolocalisation, Layers |
| **Marqueurs** | Conteneurs colorés selon remplissage |
| **Clustering** | Regroupement si zoom éloigné |

#### Code Couleur Marqueurs

| Couleur | Condition | Signification |
|---------|-----------|---------------|
| 🟢 Vert | fillLevel < 50% | Disponible |
| 🟡 Orange | 50% ≤ fillLevel < 80% | Remplissage moyen |
| 🔴 Rouge | fillLevel ≥ 80% | Bientôt plein |

#### Popup Conteneur (au clic)

```
┌──────────────────────────────────┐
│ 🔵 PLASTIQUE                     │
│──────────────────────────────────│
│ 📍 Rue de la République          │
│                                  │
│ Remplissage : ██████░░░ 65% 🟡   │
│                                  │
│ Dernière collecte : Il y a 1 jour│
│                                  │
│ [🚨 Signaler un problème]        │
│                                  │
└──────────────────────────────────┘
```

#### Panel Filtres

| Filtre | Type | Options |
|--------|------|---------|
| **Type de déchet** | Checkboxes | Plastique, Verre, Organique, Papier, Général |
| **État** | Checkboxes | Disponible, Moyen, Plein |

#### Barre de Recherche

| Composant | Description |
|-----------|-------------|
| **Input** | "Rechercher une adresse..." |
| **Bouton** | Icône loupe |
| **Résultats** | Dropdown avec suggestions |

### Footer Informatif

```
📦 42 conteneurs affichés | 🔴 5 pleins | 🕐 Dernière MAJ : 14:35
```

### Interactions Utilisateur

1. **Zoom/Pan** : Navigation standard carte
2. **Clic marqueur** : Affiche popup détails
3. **Filtrer** : Masque/affiche les marqueurs correspondants
4. **Rechercher** : Centre la carte sur l'adresse
5. **Géolocalisation** : Centre sur la position du citoyen
6. **Signaler** : Bouton dans popup → Ouvre formulaire

---

## 3. Formulaire de Signalement

### Objectif
Permettre aux citoyens de signaler des problèmes ou demandes concernant les conteneurs.

### Modalité
Modal par-dessus la carte OU page dédiée selon le contexte.

### Composants UI

#### Champs du Formulaire

| Champ | Type | Description |
|-------|------|-------------|
| **Type de signalement** | Select | Débordement, Dysfonctionnement, Demande nouveau conteneur |
| **Conteneur concerné** | Auto/Select | Pré-rempli si venu depuis popup, sinon sélection sur mini-carte |
| **Localisation** | Carte + coordonnées | Clic sur carte ou coordonnées automatiques |
| **Type de déchet** | Select | PLASTIC, GLASS, ORGANIC, PAPER, GENERAL |
| **Description** | Textarea | Description du problème (max 500 caractères) |
| **Photo** | Upload | Image optionnelle (max 5 MB) |
| **Email** | Input email | Pour le suivi (pré-rempli si connecté) |

#### Boutons

| Bouton | Description |
|--------|-------------|
| **Annuler** | Ferme le formulaire sans envoyer |
| **Envoyer** | Valide et soumet le signalement |

### Types de Signalement

| Type | Icône | Description |
|------|-------|-------------|
| **Débordement** | 🗑️⬆️ | Conteneur plein qui déborde |
| **Dysfonctionnement** | ⚠️ | Conteneur endommagé, inaccessible |
| **Demande nouveau** | ➕ | Demande d'installation d'un nouveau conteneur |

### Confirmation Après Envoi

```
┌────────────────────────────────────────┐
│                                        │
│    ✅ Signalement envoyé !             │
│                                        │
│    Votre signalement a été enregistré  │
│    sous la référence #SIG-2024-1234    │
│                                        │
│    Vous recevrez un email de suivi     │
│    à : citoyen@example.com             │
│                                        │
│    [Voir mes signalements]  [Fermer]   │
│                                        │
└────────────────────────────────────────┘
```

### Interactions Utilisateur

1. Sélection type → Affiche champs adaptés
2. Clic sur mini-carte → Définit localisation
3. Upload photo → Prévisualisation
4. Clic Envoyer → Validation → Confirmation

---

## 4. Mes Signalements

### Objectif
Permettre aux citoyens de suivre l'état de leurs signalements.

### Pré-requis
Connexion ou identification par email.

### Composants UI

#### Identification (si non connecté)

| Composant | Description |
|-----------|-------------|
| **Input email** | "Entrez l'email utilisé pour vos signalements" |
| **Bouton** | "Voir mes signalements" |

#### Liste des Signalements

| Colonne | Description |
|---------|-------------|
| **Référence** | #SIG-2024-XXXX |
| **Date** | Date de création |
| **Type** | Icône + texte (Débordement, etc.) |
| **Localisation** | Adresse approximative |
| **Statut** | Badge coloré |
| **Action** | "Voir détails" |

#### Statuts Possibles

| Statut | Couleur | Signification |
|--------|---------|---------------|
| **En attente** | 🟡 Jaune | En cours de traitement |
| **Approuvé** | 🟢 Vert | Demande acceptée |
| **Rejeté** | 🔴 Rouge | Demande refusée (motif fourni) |
| **Traité** | 🔵 Bleu | Problème résolu |

#### Filtres

| Filtre | Options |
|--------|---------|
| **Statut** | Tous, En attente, Approuvé, Rejeté, Traité |
| **Période** | Ce mois, 3 derniers mois, Cette année |

#### Modal Détails

| Élément | Description |
|---------|-------------|
| **En-tête** | Référence, Date, Statut |
| **Localisation** | Mini-carte avec marqueur |
| **Description** | Texte du signalement |
| **Photo** | Image si fournie |
| **Historique** | Timeline des changements de statut |
| **Réponse** | Message du gestionnaire si applicable |

### Interactions Utilisateur

- Saisie email → Affiche signalements associés
- Filtre → Met à jour la liste
- Clic détails → Ouvre modal

---

## 5. Communauté (Statistiques Publiques)

### Objectif
Afficher l'impact collectif et les statistiques de la communauté.

### Composants UI

#### Statistiques Globales (Cards)

| Card | Contenu |
|------|---------|
| **Signalements** | Total signalements traités |
| **Temps de résolution** | Temps moyen de traitement |
| **Nouveaux conteneurs** | Installés suite aux demandes |
| **CO2 économisé** | Impact environnemental collectif |

#### Graphique Évolution

| Type | Description |
|------|-------------|
| **Graphique linéaire** | Évolution mensuelle des signalements |
| **Barres** | Répartition par type de signalement |
| **Pie chart** | Répartition par statut |

#### Section "Impact"

```
┌────────────────────────────────────────────────────────────┐
│                                                            │
│  🌍 NOTRE IMPACT COLLECTIF                                │
│                                                            │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   1,234     │  │    4.5h     │  │     89      │        │
│  │ Signalements│  │ Temps moyen │  │ Conteneurs  │        │
│  │   traités   │  │  résolution │  │   ajoutés   │        │
│  └─────────────┘  └─────────────┘  └─────────────┘        │
│                                                            │
│  ┌─────────────────────────────────────────────────────┐  │
│  │                                                     │  │
│  │         [Graphique évolution mensuelle]             │  │
│  │                                                     │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                            │
│  💡 Saviez-vous ?                                         │
│  Grâce à vos signalements, 156 tonnes de déchets         │
│  supplémentaires ont été collectées ce mois-ci !          │
│                                                            │
└────────────────────────────────────────────────────────────┘
```

#### Conseils de Tri (Section bonus)

| Type | Conseil |
|------|---------|
| **Plastique** | "Bouteilles, flacons, emballages propres" |
| **Verre** | "Bocaux, bouteilles, sans bouchons" |
| **Organique** | "Restes alimentaires, épluchures" |
| **Papier** | "Journaux, cartons propres et secs" |

### Interactions Utilisateur

- Consultation passive (pas d'actions)
- Hover sur graphiques → Détails
- Scroll pour voir tout le contenu

---

## Récapitulatif des Écrans

### Portail Chauffeur

| # | Écran | UC associés | Accès |
|---|-------|-------------|-------|
| 1 | Connexion | UC16 | Public |
| 2 | Tableau de bord | UC17, UC18 | Authentifié |
| 3 | Historique | UC19 | Authentifié |
| 4 | Profil | - | Authentifié |

### Portail Citoyen

| # | Écran | UC associés | Accès |
|---|-------|-------------|-------|
| 1 | Accueil | - | Public |
| 2 | Carte | UC20 | Public |
| 3 | Signalement | UC21, UC22, UC23 | Public (email requis) |
| 4 | Mes signalements | UC24 | Par email |
| 5 | Communauté | UC25 | Public |

---

## Différences Clés entre Portails

| Aspect | Gestionnaire | Chauffeur | Citoyen |
|--------|--------------|-----------|---------|
| **Authentification** | Obligatoire | Obligatoire | Optionnelle |
| **Complexité** | Élevée | Moyenne | Faible |
| **Données accessibles** | Toutes | Ses tournées | Conteneurs publics |
| **Actions** | CRUD complet | Marquer collecté | Signaler |
| **Device cible** | Desktop | Mobile/Tablette | Tous |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Prototypage Interface*
