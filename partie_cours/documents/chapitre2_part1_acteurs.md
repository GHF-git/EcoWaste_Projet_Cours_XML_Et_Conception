# Chapitre 2 - Partie 1 : Identification des Acteurs

---

## Introduction

Ce document présente l'identification et la description détaillée de tous les acteurs du système EcoWaste Manager. Un **acteur** représente une entité externe (personne, système) qui interagit avec le système pour atteindre un objectif.

> **Note importante** : Le simulateur de temps n'est pas un acteur du système. Il s'agit d'une fonctionnalité interne destinée à la démonstration et aux tests du système.

---

## Tableau Récapitulatif des Acteurs

| Acteur | Type | Portail | Authentification | Rôle Principal |
|--------|------|---------|------------------|----------------|
| **Gestionnaire (Manager)** | Primaire | Manager Portal | Obligatoire | Pilotage et planification |
| **Chauffeur/Collecteur (Driver)** | Primaire | Driver Portal | Obligatoire | Exécution des tournées |
| **Citoyen (Citizen)** | Primaire | Citizen Portal | Non requise | Signalement et consultation |

---

## 1. Acteur : Gestionnaire (Manager)

### 1.1 Informations Générales

| Propriété | Valeur |
|-----------|--------|
| **Nom** | Gestionnaire / Manager |
| **Type** | Acteur primaire |
| **Portail d'accès** | Manager Portal (`/dashboard`) |
| **Authentification** | Obligatoire (identifiant + mot de passe) |
| **Fréquence d'utilisation** | Quotidienne |

### 1.2 Description

Le **Gestionnaire** est le responsable municipal en charge de la planification, du pilotage et de la supervision de l'ensemble des opérations de collecte des déchets. Il dispose d'un accès complet à toutes les fonctionnalités du système EcoWaste Manager.

C'est l'acteur central du système, celui qui prend les décisions stratégiques et opérationnelles concernant :
- L'organisation des ressources humaines et matérielles
- La planification des tournées de collecte
- Le traitement des demandes citoyennes
- Le suivi des performances et l'analyse des données

### 1.3 Responsabilités

**Gestion des ressources humaines** :
- Créer, modifier et supprimer des employés (chauffeurs, collecteurs)
- Consulter les employés disponibles pour les affectations
- Suivre le statut des employés (disponible, en mission, hors service)

**Gestion de la flotte de véhicules** :
- Administrer le parc de véhicules de collecte
- Suivre la disponibilité et l'état des véhicules
- Planifier les maintenances

**Gestion des conteneurs** :
- Superviser le parc de conteneurs sur le territoire
- Ajouter de nouveaux conteneurs suite aux demandes citoyennes
- Visualiser les niveaux de remplissage sur carte

**Planification des tournées** :
- Créer des routes de collecte manuellement
- Utiliser l'optimisation automatique des itinéraires
- Affecter les ressources (véhicules, équipes) aux routes

**Traitement des signalements** :
- Consulter les rapports soumis par les citoyens et chauffeurs
- Approuver ou rejeter les demandes de nouveaux conteneurs
- Marquer les signalements comme résolus

**Pilotage et analyse** :
- Consulter le tableau de bord avec les indicateurs clés
- Analyser l'historique des collectes via le calendrier
- Exporter les données au format XML

### 1.4 Compétences et Caractéristiques

- Connaissance du territoire municipal et de ses spécificités
- Compétences en planification et organisation
- Capacité d'analyse des données et indicateurs
- Maîtrise des outils informatiques web
- Sens des responsabilités et de la prise de décision

### 1.5 Besoins Fonctionnels Principaux

| ID | Besoin | Priorité |
|----|--------|----------|
| BF-M01 | Visualiser l'état global du système en temps réel | Haute |
| BF-M02 | Gérer les employés (CRUD complet) | Haute |
| BF-M03 | Gérer les véhicules (CRUD complet) | Haute |
| BF-M04 | Gérer les conteneurs avec visualisation carte | Haute |
| BF-M05 | Créer et optimiser les routes de collecte | Haute |
| BF-M06 | Traiter les signalements citoyens | Moyenne |
| BF-M07 | Consulter l'historique des collectes | Moyenne |
| BF-M08 | Exporter/Importer les données XML | Moyenne |
| BF-M09 | Configurer les paramètres du système | Basse |

---

## 2. Acteur : Chauffeur/Collecteur (Driver)

### 2.1 Informations Générales

| Propriété | Valeur |
|-----------|--------|
| **Nom** | Chauffeur / Collecteur / Driver |
| **Type** | Acteur primaire |
| **Portail d'accès** | Driver Portal (`/driver-dashboard`) |
| **Authentification** | Obligatoire (identifiant + mot de passe) |
| **Fréquence d'utilisation** | Quotidienne (durant les tournées) |

### 2.2 Description

Le **Chauffeur/Collecteur** est un membre de l'équipe opérationnelle de terrain chargé de l'exécution des tournées de collecte. Il peut occuper le rôle de conducteur du véhicule (DRIVER) ou de collecteur accompagnant (COLLECTOR).

Cet acteur utilise le système principalement sur le terrain, via une interface simplifiée et adaptée à l'usage mobile. Il a besoin d'accéder rapidement aux informations essentielles de sa mission.

### 2.3 Responsabilités

**Consultation de la mission** :
- Visualiser la route qui lui est assignée pour la journée
- Consulter le véhicule affecté et les membres de l'équipe
- Voir la liste ordonnée des conteneurs à collecter

**Navigation et exécution** :
- Suivre l'itinéraire sur la carte interactive
- Visualiser le prochain stop et les stops restants
- Marquer les conteneurs comme collectés

**Signalement des problèmes** :
- Reporter les problèmes de véhicule (panne, incident)
- Signaler les obstacles sur le terrain

**Consultation de l'historique** :
- Accéder à son historique personnel de missions
- Consulter ses statistiques de performance

### 2.4 Compétences et Caractéristiques

- Permis de conduire approprié (pour les chauffeurs)
- Connaissance pratique du terrain urbain
- Capacité à utiliser un smartphone/tablette
- Sens de l'organisation et rigueur
- Aptitude au travail en équipe

### 2.5 Besoins Fonctionnels Principaux

| ID | Besoin | Priorité |
|----|--------|----------|
| BF-D01 | Consulter la route assignée du jour | Haute |
| BF-D02 | Visualiser l'itinéraire sur une carte | Haute |
| BF-D03 | Voir le prochain stop à desservir | Haute |
| BF-D04 | Signaler un problème de véhicule | Moyenne |
| BF-D05 | Consulter les informations de l'équipe | Basse |
| BF-D06 | Accéder à l'historique personnel | Basse |

---

## 3. Acteur : Citoyen (Citizen)

### 3.1 Informations Générales

| Propriété | Valeur |
|-----------|--------|
| **Nom** | Citoyen / Citizen |
| **Type** | Acteur primaire |
| **Portail d'accès** | Citizen Portal (`/citizen-portal`) |
| **Authentification** | Non requise (accès public) |
| **Fréquence d'utilisation** | Occasionnelle |

### 3.2 Description

Le **Citoyen** est un habitant de la municipalité qui utilise les services de collecte des déchets. Il accède au système via un portail public qui ne nécessite pas d'authentification, garantissant ainsi une accessibilité maximale.

Cet acteur joue un rôle participatif dans la gestion des déchets en signalant les problèmes observés et en formulant des demandes. Il peut également consulter l'état des conteneurs de son quartier.

### 3.3 Responsabilités

**Consultation des informations** :
- Visualiser la carte des conteneurs du quartier
- Consulter l'état de remplissage des conteneurs
- Identifier les différents types de conteneurs (tri sélectif)

**Signalement des problèmes** :
- Signaler un conteneur débordant
- Reporter des problèmes (conteneur endommagé, accessibilité)

**Demandes** :
- Demander l'installation d'un nouveau conteneur
- Justifier le besoin (zone mal desservie, nouvelle construction)

**Suivi** :
- Consulter l'historique de ses signalements
- Suivre l'état de traitement de ses demandes

### 3.4 Compétences et Caractéristiques

- Aucune compétence technique particulière requise
- Accès à internet (smartphone, ordinateur, tablette)
- Sens civique et volonté de contribution
- Connaissance de son quartier

### 3.5 Besoins Fonctionnels Principaux

| ID | Besoin | Priorité |
|----|--------|----------|
| BF-C01 | Consulter la carte des conteneurs du quartier | Haute |
| BF-C02 | Signaler un conteneur débordant | Haute |
| BF-C03 | Demander un nouveau conteneur | Moyenne |
| BF-C04 | Suivre l'état de ses signalements | Moyenne |
| BF-C05 | Consulter l'état d'un conteneur spécifique | Basse |

---

## Synthèse des Interactions Acteur-Système

```
                    ┌─────────────────────────────────────┐
                    │        ECOWASTE MANAGER             │
                    │                                     │
                    │  ┌─────────────────────────────┐   │
    ┌───────────┐   │  │     Manager Portal          │   │
    │           │   │  │  - Dashboard                │   │
    │ Gestionnaire├──>│  - Gestion Ressources        │   │
    │ (Manager) │   │  │  - Optimisation Routes     │   │
    │           │   │  │  - Traitement Rapports     │   │
    └───────────┘   │  └─────────────────────────────┘   │
                    │                                     │
                    │  ┌─────────────────────────────┐   │
    ┌───────────┐   │  │     Driver Portal           │   │
    │           │   │  │  - Consultation Route       │   │
    │ Chauffeur ├──>│  │  - Carte Itinéraire        │   │
    │ (Driver)  │   │  │  - Signalement Problèmes   │   │
    │           │   │  │  - Historique Personnel    │   │
    └───────────┘   │  └─────────────────────────────┘   │
                    │                                     │
                    │  ┌─────────────────────────────┐   │
    ┌───────────┐   │  │     Citizen Portal          │   │
    │           │   │  │  - Carte Conteneurs         │   │
    │  Citoyen  ├──>│  │  - Signalement Problèmes   │   │
    │ (Citizen) │   │  │  - Demande Conteneur       │   │
    │           │   │  │  - Suivi Signalements      │   │
    └───────────┘   │  └─────────────────────────────┘   │
                    │                                     │
                    └─────────────────────────────────────┘
```

---

## Matrice RACI des Acteurs

| Fonction | Manager | Driver | Citizen |
|----------|:-------:|:------:|:-------:|
| Gérer les employés | **R/A** | I | - |
| Gérer les véhicules | **R/A** | I | - |
| Gérer les conteneurs | **R/A** | - | I |
| Créer les routes | **R/A** | I | - |
| Exécuter les collectes | A | **R** | - |
| Signaler problème véhicule | I | **R** | - |
| Signaler conteneur plein | A | - | **R** |
| Demander nouveau conteneur | **A** | - | R |
| Approuver demandes | **R/A** | - | I |
| Consulter historique | R | R | - |
| Consulter carte conteneurs | R | R | **R** |

**Légende** : R = Responsable, A = Approbateur, C = Consulté, I = Informé

---

## Conclusion

Le système EcoWaste Manager identifie **trois acteurs principaux** :

1. **Gestionnaire (Manager)** : Acteur central avec accès complet au système, responsable de la planification et du pilotage global.

2. **Chauffeur/Collecteur (Driver)** : Acteur opérationnel de terrain, focalisé sur l'exécution des tournées avec une interface simplifiée.

3. **Citoyen (Citizen)** : Acteur participatif avec accès public, permettant signalements et demandes.

Ces trois acteurs couvrent l'ensemble des parties prenantes de la gestion des déchets urbains, depuis la planification stratégique jusqu'à la participation citoyenne, en passant par l'exécution opérationnelle.

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Phase Inception*
