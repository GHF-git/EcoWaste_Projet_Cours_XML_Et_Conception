# Chapitre 2 - Partie 6 : Prototypes d'Interface Gestionnaire

---

## Introduction

Ce document décrit les **prototypes d'interface utilisateur** pour le Portail Gestionnaire du système EcoWaste Manager. Chaque écran est documenté avec ses objectifs, composants visuels, interactions possibles et navigation vers d'autres écrans.

---

## 1. Page de Connexion

### Objectif
Permettre aux utilisateurs de s'authentifier et d'accéder à leur portail selon leur rôle.

### Éléments Visuels

| Zone | Contenu |
|------|---------|
| **Header** | Logo EcoWaste Manager centré |
| **Corps** | Formulaire de connexion centré verticalement |
| **Footer** | Lien vers le portail citoyen (accès public) |

### Composants UI

| Composant | Description |
|-----------|-------------|
| **Champ Identifiant** | Input texte, label "Email ou identifiant", icône utilisateur |
| **Champ Mot de passe** | Input password, label "Mot de passe", icône cadenas, toggle afficher/masquer |
| **Bouton principal** | "Se connecter", couleur primaire, pleine largeur |
| **Zone message** | Espace pour afficher les erreurs en rouge |
| **Lien secondaire** | "Accéder au portail citoyen" en bas du formulaire |

### Interactions Utilisateur

1. Saisie de l'identifiant
2. Saisie du mot de passe
3. Clic sur "Se connecter"
4. **Succès** : Redirection selon rôle
   - MANAGER → Tableau de bord
   - DRIVER → Portail chauffeur
5. **Échec** : Message d'erreur affiché ("Identifiants incorrects")

### Navigation

| Action | Destination |
|--------|-------------|
| Connexion réussie (MANAGER) | Tableau de bord |
| Connexion réussie (DRIVER) | Portail chauffeur |
| Clic "Portail citoyen" | Portail citoyen public |

---

## 2. Tableau de Bord (Dashboard)

### Objectif
Fournir une vue synthétique de l'état du système et un accès rapide aux principales fonctionnalités.

### Éléments Visuels

| Zone | Contenu |
|------|---------|
| **Sidebar gauche** | Menu de navigation principal (fixe) |
| **Header** | Barre supérieure avec contrôles utilisateur et simulation |
| **Zone principale** | Contenu dynamique du tableau de bord |

### Structure Sidebar

```
🏠 Tableau de bord
👥 Employés
🚛 Flotte
📦 Conteneurs
🗺️ Routes & Optimisation
📊 Rapports
📅 Historique
⚙️ Paramètres
```

### Structure Header

| Position | Éléments |
|----------|----------|
| **Gauche** | Toggle sidebar (hamburger), Fil d'Ariane |
| **Centre** | Contrôles simulation (temps, vitesse, play/pause) |
| **Droite** | Notifications (cloche), Nom utilisateur, Avatar, Bouton déconnexion |

### Composants Zone Principale

#### Statistiques Clés (4 cartes en ligne)

| Carte | Contenu |
|-------|---------|
| **Total conteneurs** | Nombre total, icône conteneur, couleur bleue |
| **Tournées actives** | Nombre en cours, icône route, couleur verte |
| **Conteneurs critiques** | Nombre >80%, icône alerte, couleur rouge |
| **CO2 économisé** | Total kg, icône feuille, couleur verte |

#### Graphique

| Type | Description |
|------|-------------|
| **Graphique linéaire** | Évolution du taux de remplissage moyen sur 7 jours |
| **Axes** | X = jours, Y = pourcentage moyen |
| **Interaction** | Hover pour voir valeurs précises |

#### Alertes Récentes (liste)

| Colonne | Description |
|---------|-------------|
| **Icône** | Type d'alerte (warning, info, success) |
| **Message** | Description de l'alerte |
| **Heure** | Timestamp relatif ("il y a 5 min") |
| **Action** | Lien vers l'élément concerné |

#### Carte Interactive

| Élément | Description |
|---------|-------------|
| **Carte Leaflet** | Vue d'ensemble de la zone |
| **Marqueurs** | Conteneurs colorés selon fillLevel |
| **Routes** | Polylines des tournées actives |
| **Contrôles** | Zoom, centrage, layers |

### Interactions Utilisateur

- Clic sur une carte statistique → Navigation vers la section correspondante
- Clic sur une alerte → Navigation vers l'élément concerné
- Clic sur un marqueur carte → Popup avec détails
- Clic menu sidebar → Navigation vers la section

### Navigation

| Élément cliqué | Destination |
|----------------|-------------|
| Carte "Conteneurs" | Page Gestion des Conteneurs |
| Carte "Tournées" | Page Routes & Optimisation |
| Carte "Critiques" | Conteneurs filtrés >80% |
| Lien alerte | Page de l'élément concerné |

---

## 3. Gestion des Conteneurs

### Objectif
Administrer le parc de conteneurs : visualiser, créer, modifier et supprimer des conteneurs.

### Éléments Visuels

| Zone | Contenu |
|------|---------|
| **Header page** | Titre "Gestion des Conteneurs", bouton "Ajouter" |
| **Zone filtres** | Barre de filtres et recherche |
| **Zone tableau** | Tableau principal des conteneurs |
| **Zone carte** | Carte en split view (optionnel) |

### Composants UI

#### Barre d'actions

| Composant | Description |
|-----------|-------------|
| **Bouton Ajouter** | Icône +, couleur primaire, ouvre modal |
| **Bouton Import** | Icône upload, import XML |
| **Bouton Export** | Icône download, export XML |

#### Filtres

| Filtre | Type | Options |
|--------|------|---------|
| **Type de déchet** | Select multiple | PLASTIC, GLASS, ORGANIC, PAPER, GENERAL |
| **Municipalité** | Select | Liste des municipalités |
| **État** | Select | Tous, Disponible (<50%), Moyen (50-80%), Critique (>80%) |
| **Recherche** | Input texte | Recherche par ID ou adresse |

#### Tableau

| Colonne | Description |
|---------|-------------|
| **ID** | Identifiant court (8 premiers caractères UUID) |
| **Type** | Badge coloré (PLASTIC=bleu, GLASS=vert, etc.) |
| **Localisation** | Latitude, Longitude (format court) |
| **Remplissage** | Barre de progression colorée + pourcentage |
| **Dernière collecte** | Date relative ("il y a 2 jours") |
| **Municipalité** | Nom de la municipalité |
| **Actions** | Icônes : Modifier (crayon), Supprimer (corbeille), Voir sur carte (pin) |

#### Modal Formulaire (Ajout/Modification)

| Champ | Type | Validation |
|-------|------|------------|
| **Type de déchet** | Select | Obligatoire |
| **Capacité** | Number input | Min: 100, Max: 1000, Défaut: 300 |
| **Latitude** | Number input | Décimaux, dans plage municipalité |
| **Longitude** | Number input | Décimaux, dans plage municipalité |
| **Municipalité** | Select | Obligatoire |
| **Remplissage initial** | Slider | 0-100%, Défaut: 0 |
| **Boutons** | Annuler (secondaire), Enregistrer (primaire) |

### Interactions Utilisateur

1. **Filtrer** : Sélectionner critères → Tableau mis à jour instantanément
2. **Rechercher** : Saisir texte → Résultats filtrés
3. **Ajouter** : Clic bouton → Modal s'ouvre → Remplir → Enregistrer
4. **Modifier** : Clic icône crayon → Modal pré-remplie → Modifier → Enregistrer
5. **Supprimer** : Clic icône corbeille → Confirmation → Suppression
6. **Voir sur carte** : Clic pin → Carte zoome et centre sur le conteneur

### Navigation

| Action | Destination |
|--------|-------------|
| Clic "Voir sur carte" | Zoom carte sur conteneur |
| Retour | Tableau de bord ou page précédente |

---

## 4. Optimisation des Tournées

### Objectif
Créer, consulter et optimiser les tournées de collecte.

### Structure en Onglets

```
[Créer Tournée] [Recommandations] [Tournées Actives]
```

### Onglet 1 : Créer Tournée Manuelle

#### Composants

| Zone | Contenu |
|------|---------|
| **Carte interactive** | Sélection des conteneurs par clic |
| **Liste sélection** | Conteneurs choisis avec ordre |
| **Sélection ressources** | Véhicule et employés |
| **Récapitulatif** | Métriques calculées |
| **Actions** | Boutons de validation |

#### Détail Composants

| Composant | Description |
|-----------|-------------|
| **Carte** | Clic sur marqueur = ajout à la sélection, double-clic = retrait |
| **Liste conteneurs** | Drag & drop pour réordonner, bouton X pour retirer |
| **Select véhicule** | Dropdown avec capacité affichée, indicateur de disponibilité |
| **Multi-select employés** | Tags pour chauffeur (obligatoire) et collecteurs (optionnels) |
| **Indicateur capacité** | Barre de progression poids total vs capacité véhicule |
| **Métriques** | Distance estimée, Durée estimée, CO2 économisé |
| **Bouton valider** | Désactivé si capacité dépassée ou sans véhicule/chauffeur |

### Onglet 2 : Recommandations

#### Composants

| Composant | Description |
|-----------|-------------|
| **Bouton générer** | "Générer des recommandations", couleur primaire |
| **Indicateur** | Nombre de conteneurs urgents détectés |
| **Liste recommandations** | Cards avec détails de chaque route suggérée |

#### Card Recommandation

| Élément | Description |
|---------|-------------|
| **Header** | "Recommandation 1", véhicule suggéré |
| **Métriques** | Conteneurs (nombre), Distance (km), Durée (min), CO2 (kg) |
| **Actions** | Voir détails, Modifier, Accepter |

### Onglet 3 : Tournées Actives

#### Tableau

| Colonne | Description |
|---------|-------------|
| **ID Route** | Identifiant court |
| **Véhicule** | Immatriculation |
| **Équipe** | Noms des employés |
| **Progression** | Barre de progression + "Stop 3/7" |
| **Temps restant** | Estimation ("~15 min") |
| **Statut** | Badge (ACTIVE, PLANNED, PAUSED) |
| **Actions** | Voir détails, Pause, Terminer |

### Interactions Utilisateur

- Clic sur carte (onglet 1) → Ajoute/retire conteneur
- Drag & drop liste → Réordonne itinéraire
- Clic "Générer" (onglet 2) → Lance calcul recommandations
- Clic "Accepter" → Bascule vers onglet 1 avec données pré-remplies
- Clic "Voir détails" (onglet 3) → Modal avec carte et progression

### Navigation

| Action | Destination |
|--------|-------------|
| Tournée créée | Retour liste tournées actives |
| Recommandation acceptée | Onglet création pré-rempli |

---

## 5. Gestion de la Flotte

### Objectif
Administrer les véhicules de collecte.

### Composants UI

#### Barre d'actions

| Composant | Description |
|-----------|-------------|
| **Bouton Ajouter** | Nouveau véhicule |
| **Filtre statut** | Tous, Disponible, En tournée, Maintenance |
| **Recherche** | Par immatriculation |

#### Tableau

| Colonne | Description |
|---------|-------------|
| **Immatriculation** | Numéro de plaque |
| **Type** | Type de véhicule (camion, camionnette) |
| **Capacité** | Capacité en kg |
| **Statut** | Badge coloré (AVAILABLE=vert, ON_ROUTE=orange, MAINTENANCE=gris) |
| **Municipalité** | Municipalité d'attache |
| **Tournée actuelle** | Lien vers la route si ON_ROUTE |
| **Actions** | Modifier, Supprimer, Changer statut |

#### Modal Formulaire

| Champ | Type |
|-------|------|
| **Immatriculation** | Input texte (format validé) |
| **Type** | Select (TRUCK, VAN, PICKUP) |
| **Capacité** | Number (kg) |
| **Municipalité** | Select |
| **Statut initial** | Select |

### Interactions Utilisateur

- CRUD standard (Créer, Lire, Modifier, Supprimer)
- Changement rapide de statut via dropdown dans le tableau
- Lien vers tournée si véhicule actif

---

## 6. Gestion des Employés

### Objectif
Administrer le personnel (chauffeurs et collecteurs).

### Composants UI

#### Tableau

| Colonne | Description |
|---------|-------------|
| **Nom** | Prénom Nom |
| **Rôle** | Badge (DRIVER=bleu, COLLECTOR=vert, MANAGER=violet) |
| **Email** | Adresse email |
| **Téléphone** | Numéro formaté |
| **Statut** | Badge (AVAILABLE, BUSY, OFF_DUTY) |
| **Municipalité** | Municipalité d'attache |
| **Actions** | Modifier, Supprimer, Voir historique |

#### Modal Formulaire

| Champ | Type |
|-------|------|
| **Prénom** | Input texte |
| **Nom** | Input texte |
| **Email** | Input email |
| **Téléphone** | Input tel |
| **Rôle** | Select (DRIVER, COLLECTOR, MANAGER) |
| **Municipalité** | Select |
| **Statut** | Select |

### Interactions Utilisateur

- CRUD standard
- Filtrage par rôle et statut
- Lien vers historique des tournées de l'employé

---

## 7. Historique et Calendrier

### Objectif
Consulter l'historique des collectes et événements passés.

### Composants UI

#### Calendrier Mensuel

| Élément | Description |
|---------|-------------|
| **Navigation** | Mois précédent/suivant, sélecteur mois/année |
| **Grille** | Calendrier mensuel standard |
| **Marqueurs** | Points de couleur sur les jours avec événements |
| **Légende** | Types d'événements (collecte, maintenance, signalement) |

#### Filtres

| Filtre | Options |
|--------|---------|
| **Type d'événement** | Collectes, Maintenances, Signalements |
| **Période** | Ce mois, 3 derniers mois, Cette année |

#### Détail Jour (au clic)

| Élément | Description |
|---------|-------------|
| **Liste événements** | Tous les événements du jour sélectionné |
| **Détail événement** | Heure, type, participants, résumé |
| **Lien** | Vers l'entité concernée (route, véhicule, etc.) |

### Interactions Utilisateur

- Clic sur un jour → Affiche les événements du jour
- Clic sur un événement → Détail complet
- Navigation mois → Met à jour le calendrier

---

## 8. Paramètres

### Objectif
Configurer le système, la simulation et les préférences utilisateur.

### Structure en Sections

```
[Configuration Municipalité] [Simulation] [Import/Export] [Préférences]
```

### Section 1 : Configuration Municipalité

| Champ | Type | Description |
|-------|------|-------------|
| **Municipalité active** | Select | Liste des municipalités |
| **Centre (Latitude)** | Number (lecture seule) | Coordonnée du centre |
| **Centre (Longitude)** | Number (lecture seule) | Coordonnée du centre |
| **Rayon d'action** | Number + slider | Rayon en km |
| **Bouton** | "Appliquer les changements" |

### Section 2 : Simulation

| Composant | Description |
|-----------|-------------|
| **Temps simulé actuel** | Affichage HH:MM |
| **Sélecteur vitesse** | Boutons radio : 1x, 2x, 5x, 60x |
| **Bouton Démarrer** | Lance la simulation |
| **Bouton Pause** | Met en pause |
| **Bouton Réinitialiser** | Remet à 00:00 |
| **Indicateur statut** | "En cours" (vert) ou "En pause" (orange) |

### Section 3 : Import/Export

| Composant | Description |
|-----------|-------------|
| **Sélection type** | Checkboxes : Conteneurs, Véhicules, Employés, Routes |
| **Bouton Importer** | Ouvre sélecteur de fichier XML |
| **Bouton Exporter** | Télécharge le fichier XML |
| **Journal** | Historique des dernières opérations |

### Section 4 : Préférences

| Préférence | Type | Options |
|------------|------|---------|
| **Thème** | Toggle | Clair / Sombre |
| **Langue** | Select | Français, English |
| **Notifications** | Toggle | Activer/Désactiver |
| **Rafraîchissement auto** | Select | 5s, 10s, 30s, Manuel |

### Interactions Utilisateur

- Changement municipalité → Recharge les données filtrées
- Contrôles simulation → Effet immédiat sur le système
- Import → Sélection fichier → Validation → Feedback (X ajoutés, Y mis à jour)
- Export → Génération fichier → Téléchargement automatique
- Changement thème → Application immédiate

---

## Récapitulatif des Écrans

| # | Écran | UC associés | Complexité |
|---|-------|-------------|:----------:|
| 1 | Page de Connexion | UC01 | Faible |
| 2 | Tableau de Bord | UC02, UC10 | Élevée |
| 3 | Gestion des Conteneurs | UC03 | Moyenne |
| 4 | Optimisation des Tournées | UC06, UC07, UC08 | Élevée |
| 5 | Gestion de la Flotte | UC04 | Moyenne |
| 6 | Gestion des Employés | UC05 | Moyenne |
| 7 | Historique et Calendrier | UC09 | Moyenne |
| 8 | Paramètres | UC12, UC13, UC14, UC15 | Moyenne |

---

## Charte Graphique Recommandée

### Couleurs

| Usage | Couleur |
|-------|---------|
| Primaire | Bleu #3B82F6 |
| Succès | Vert #22C55E |
| Avertissement | Orange #F97316 |
| Erreur | Rouge #EF4444 |
| Fond clair | Blanc #FFFFFF |
| Fond sombre | Gris #18181B |

### Typographie

| Élément | Police |
|---------|--------|
| Titres | Inter Bold |
| Corps | Inter Regular |
| Monospace | JetBrains Mono |

### Iconographie

| Source | Usage |
|--------|-------|
| Lucide Icons | Icônes d'interface |
| Custom SVG | Icônes métier (conteneur, véhicule) |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Prototypage Interface*
