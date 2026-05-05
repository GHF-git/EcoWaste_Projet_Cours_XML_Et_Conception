# Chapitre 2 : Analyse des Besoins - Liste des Cas d'Utilisation

## 2.1 Cas d'Utilisation par Acteur

### Administrateur

| ID | Cas d'Utilisation | Priorité | Description |
|----|-------------------|----------|-------------|
| UC01 | S'authentifier | Haute | Connexion sécurisée au système |
| UC02 | Gérer les conteneurs | Haute | CRUD sur les conteneurs à déchets |
| UC03 | Créer une tournée manuelle | Haute | Planification manuelle d'itinéraire |
| UC04 | Créer une tournée optimisée | Haute | Génération automatique d'itinéraire optimal |
| UC05 | Gérer les véhicules | Moyenne | CRUD sur la flotte de véhicules |
| UC06 | Gérer les employés | Moyenne | CRUD sur le personnel |
| UC07 | Consulter le tableau de bord | Moyenne | Visualiser les statistiques |
| UC08 | Traiter les signalements | Moyenne | Approuver/Rejeter les demandes citoyens |
| UC09 | Gérer les paramètres | Basse | Configuration de la municipalité |
| UC10 | Exporter/Importer des données | Basse | Export/Import XML |

### Chauffeur (Employé)

| ID | Cas d'Utilisation | Priorité | Description |
|----|-------------------|----------|-------------|
| UC01 | S'authentifier | Haute | Connexion au système |
| UC11 | Consulter les tournées assignées | Haute | Voir les missions du jour |
| UC12 | Visualiser l'itinéraire | Haute | Affichage carte avec navigation |
| UC13 | Signaler un problème | Moyenne | Remonter une anomalie |
| UC14 | Consulter l'historique | Basse | Voir les tournées passées |

### Citoyen

| ID | Cas d'Utilisation | Priorité | Description |
|----|-------------------|----------|-------------|
| UC15 | Signaler un problème conteneur | Haute | Déclarer un conteneur défectueux |
| UC16 | Demander un nouveau conteneur | Moyenne | Soumettre une demande d'installation |
| UC17 | Consulter les conteneurs proches | Basse | Voir l'état des conteneurs à proximité |
| UC18 | Accéder à la communauté | Basse | Informations et conseils |

---

## 2.2 Liste Complète des Cas d'Utilisation

| ID | Nom | Acteur Principal | Package |
|----|-----|------------------|---------|
| UC01 | S'authentifier | Admin, Chauffeur | Authentification |
| UC02 | Gérer les conteneurs | Admin | Gestion Ressources |
| UC03 | Créer une tournée manuelle | Admin | Gestion Tournées |
| UC04 | Créer une tournée optimisée | Admin | Gestion Tournées |
| UC05 | Gérer les véhicules | Admin | Gestion Ressources |
| UC06 | Gérer les employés | Admin | Gestion Ressources |
| UC07 | Consulter le tableau de bord | Admin | Supervision |
| UC08 | Traiter les signalements | Admin | Gestion Signalements |
| UC09 | Gérer les paramètres | Admin | Configuration |
| UC10 | Exporter/Importer des données | Admin | Configuration |
| UC11 | Consulter les tournées assignées | Chauffeur | Exécution Tournées |
| UC12 | Visualiser l'itinéraire | Chauffeur | Exécution Tournées |
| UC13 | Signaler un problème (employé) | Chauffeur | Gestion Signalements |
| UC14 | Consulter l'historique | Chauffeur | Exécution Tournées |
| UC15 | Signaler un problème conteneur | Citoyen | Gestion Signalements |
| UC16 | Demander un nouveau conteneur | Citoyen | Gestion Signalements |
| UC17 | Consulter les conteneurs proches | Citoyen | Portail Citoyen |
| UC18 | Accéder à la communauté | Citoyen | Portail Citoyen |

---

## 2.3 Regroupement par Package

### Package : Authentification
- UC01 : S'authentifier

### Package : Gestion des Ressources
- UC02 : Gérer les conteneurs
- UC05 : Gérer les véhicules
- UC06 : Gérer les employés

### Package : Gestion des Tournées
- UC03 : Créer une tournée manuelle
- UC04 : Créer une tournée optimisée

### Package : Exécution des Tournées
- UC11 : Consulter les tournées assignées
- UC12 : Visualiser l'itinéraire
- UC14 : Consulter l'historique

### Package : Gestion des Signalements
- UC08 : Traiter les signalements
- UC13 : Signaler un problème (employé)
- UC15 : Signaler un problème conteneur
- UC16 : Demander un nouveau conteneur

### Package : Supervision
- UC07 : Consulter le tableau de bord

### Package : Configuration
- UC09 : Gérer les paramètres
- UC10 : Exporter/Importer des données

### Package : Portail Citoyen
- UC17 : Consulter les conteneurs proches
- UC18 : Accéder à la communauté

---

*Fin de la section Liste des Cas d'Utilisation*
