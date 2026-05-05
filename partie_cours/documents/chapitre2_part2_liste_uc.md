# Chapitre 2 - Partie 2 : Liste des Cas d'Utilisation

---

## Introduction

Ce document présente la liste exhaustive des **cas d'utilisation** (Use Cases) du système EcoWaste Manager, organisés par acteur principal. Chaque cas d'utilisation décrit une interaction significative entre un acteur et le système.

---

## 1. Cas d'Utilisation - Gestionnaire (Manager)

Le Gestionnaire dispose de 15 cas d'utilisation couvrant l'ensemble des fonctionnalités d'administration et de pilotage du système.

### UC01 : S'authentifier

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC01 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet au gestionnaire de s'identifier avec ses credentials (identifiant et mot de passe) pour accéder au portail Manager et à l'ensemble des fonctionnalités du système. |

---

### UC02 : Consulter le tableau de bord

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC02 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Affiche une vue synthétique de l'état du système : nombre d'employés, véhicules, conteneurs, routes actives, alertes sur les conteneurs critiques, et carte interactive en temps réel. |

---

### UC03 : Gérer les conteneurs (CRUD)

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC03 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet de créer, consulter, modifier et supprimer les conteneurs de déchets. Inclut la visualisation sur carte, le filtrage par type et niveau de remplissage. |

---

### UC04 : Gérer les véhicules (CRUD)

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC04 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet d'administrer la flotte de véhicules de collecte : ajout, modification, suppression, et suivi des statuts (disponible, en mission, en maintenance). |

---

### UC05 : Gérer les employés (CRUD)

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC05 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet de gérer le personnel : création des comptes employés (chauffeurs, collecteurs), modification des informations, consultation des disponibilités, suppression. |

---

### UC06 : Créer une tournée manuelle

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC06 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet de créer manuellement une route de collecte en sélectionnant un véhicule, une équipe d'employés, et les conteneurs à collecter dans l'ordre souhaité. |

---

### UC07 : Consulter les recommandations de tournées

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC07 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Affiche les suggestions de tournées générées automatiquement par le système en fonction des conteneurs critiques (>80%), avec estimation du CO2 économisé. |

---

### UC08 : Gérer les tournées

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC08 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet de consulter, modifier et supprimer les tournées existantes. Inclut le suivi de l'état des routes (planifiée, en cours, terminée). |

---

### UC09 : Consulter l'historique des collectes

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC09 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Affiche un calendrier des collectes passées avec la possibilité de consulter les détails de chaque tournée : équipe, véhicule, conteneurs collectés, durée. |

---

### UC10 : Consulter les statistiques

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC10 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Présente les indicateurs de performance : nombre de collectes, CO2 économisé, taux d'utilisation des ressources, évolution temporelle. |

---

### UC11 : Gérer les signalements citoyens

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC11 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet de consulter et traiter les signalements soumis par les citoyens : approuver/rejeter les demandes de nouveaux conteneurs, marquer les problèmes comme résolus. |

---

### UC12 : Configurer les paramètres

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC12 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet de définir les paramètres de la municipalité : centre géographique, rayon de couverture, et autres configurations système. |

---

### UC13 : Importer des données XML

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC13 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet d'importer des données (employés, véhicules, conteneurs) depuis des fichiers XML pour mise à jour en masse du système. |

---

### UC14 : Exporter des données XML

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC14 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet d'exporter les données du système (employés, véhicules, conteneurs) au format XML pour sauvegarde ou intégration externe. |

---

### UC15 : Contrôler la simulation temporelle

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC15 |
| **Acteur(s)** | Gestionnaire |
| **Description** | Permet de démarrer, mettre en pause et régler la vitesse de la simulation du temps (1x, 2x, 5x, 60x) pour démontrer le remplissage des conteneurs et la progression des tournées. |

---

## 2. Cas d'Utilisation - Chauffeur/Employé (Driver)

Le Chauffeur dispose de 4 cas d'utilisation focalisés sur l'exécution opérationnelle des tournées.

### UC16 : S'authentifier (employé)

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC16 |
| **Acteur(s)** | Chauffeur |
| **Description** | Permet à l'employé de s'identifier avec ses credentials pour accéder au portail Driver et consulter ses missions du jour. |

---

### UC17 : Consulter ses tournées assignées

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC17 |
| **Acteur(s)** | Chauffeur |
| **Description** | Affiche la route assignée à l'employé : véhicule affecté, équipe, liste ordonnée des conteneurs à collecter, heure de départ prévue. |

---

### UC18 : Suivre la progression d'une tournée

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC18 |
| **Acteur(s)** | Chauffeur |
| **Description** | Permet de visualiser sur carte l'itinéraire, le prochain stop, les stops restants, et la progression globale de la collecte en temps réel. |

---

### UC19 : Consulter son historique de collectes

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC19 |
| **Acteur(s)** | Chauffeur |
| **Description** | Affiche l'historique personnel des tournées effectuées par l'employé avec les statistiques associées (nombre de conteneurs, distances parcourues). |

---

## 3. Cas d'Utilisation - Citoyen (Citizen)

Le Citoyen dispose de 6 cas d'utilisation axés sur la consultation et la participation citoyenne.

### UC20 : Consulter la carte des conteneurs

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC20 |
| **Acteur(s)** | Citoyen |
| **Description** | Affiche une carte interactive publique montrant tous les conteneurs de la zone avec leur type, niveau de remplissage et localisation. |

---

### UC21 : Signaler un débordement de conteneur

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC21 |
| **Acteur(s)** | Citoyen |
| **Description** | Permet au citoyen de signaler qu'un conteneur est plein ou déborde, avec la possibilité d'ajouter une description du problème. |

---

### UC22 : Signaler un dysfonctionnement

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC22 |
| **Acteur(s)** | Citoyen |
| **Description** | Permet de reporter un problème technique sur un conteneur (endommagé, inaccessible, vandalisme) pour intervention des services. |

---

### UC23 : Demander l'installation d'un nouveau conteneur

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC23 |
| **Acteur(s)** | Citoyen |
| **Description** | Permet de soumettre une demande d'installation d'un nouveau conteneur en spécifiant la localisation souhaitée, le type et la justification. |

---

### UC24 : Consulter ses signalements

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC24 |
| **Acteur(s)** | Citoyen |
| **Description** | Affiche la liste des signalements et demandes soumis par le citoyen avec leur statut actuel (en attente, approuvé, rejeté, résolu). |

---

### UC25 : Consulter les statistiques communautaires

| Propriété | Valeur |
|-----------|--------|
| **Identifiant** | UC25 |
| **Acteur(s)** | Citoyen |
| **Description** | Présente des informations publiques sur la collecte dans la zone : fréquence des collectes, types de déchets acceptés, conseils de tri. |

---

## Tableau Récapitulatif Global

| ID | Nom du Cas d'Utilisation | Acteur(s) | Catégorie |
|----|--------------------------|-----------|-----------|
| **UC01** | S'authentifier | Gestionnaire | Sécurité |
| **UC02** | Consulter le tableau de bord | Gestionnaire | Pilotage |
| **UC03** | Gérer les conteneurs (CRUD) | Gestionnaire | Gestion |
| **UC04** | Gérer les véhicules (CRUD) | Gestionnaire | Gestion |
| **UC05** | Gérer les employés (CRUD) | Gestionnaire | Gestion |
| **UC06** | Créer une tournée manuelle | Gestionnaire | Routes |
| **UC07** | Consulter les recommandations de tournées | Gestionnaire | Routes |
| **UC08** | Gérer les tournées | Gestionnaire | Routes |
| **UC09** | Consulter l'historique des collectes | Gestionnaire | Historique |
| **UC10** | Consulter les statistiques | Gestionnaire | Statistiques |
| **UC11** | Gérer les signalements citoyens | Gestionnaire | Signalements |
| **UC12** | Configurer les paramètres | Gestionnaire | Configuration |
| **UC13** | Importer des données XML | Gestionnaire | Import/Export |
| **UC14** | Exporter des données XML | Gestionnaire | Import/Export |
| **UC15** | Contrôler la simulation temporelle | Gestionnaire | Simulation |
| **UC16** | S'authentifier (employé) | Chauffeur | Sécurité |
| **UC17** | Consulter ses tournées assignées | Chauffeur | Opérationnel |
| **UC18** | Suivre la progression d'une tournée | Chauffeur | Opérationnel |
| **UC19** | Consulter son historique de collectes | Chauffeur | Historique |
| **UC20** | Consulter la carte des conteneurs | Citoyen | Consultation |
| **UC21** | Signaler un débordement de conteneur | Citoyen | Signalements |
| **UC22** | Signaler un dysfonctionnement | Citoyen | Signalements |
| **UC23** | Demander l'installation d'un nouveau conteneur | Citoyen | Demandes |
| **UC24** | Consulter ses signalements | Citoyen | Suivi |
| **UC25** | Consulter les statistiques communautaires | Citoyen | Consultation |

---

## Statistiques des Cas d'Utilisation

| Acteur | Nombre de UC | Pourcentage |
|--------|:------------:|:-----------:|
| Gestionnaire (Manager) | 15 | 60% |
| Chauffeur (Driver) | 4 | 16% |
| Citoyen (Citizen) | 6 | 24% |
| **Total** | **25** | 100% |

---

## Répartition par Catégorie

| Catégorie | UC Concernés | Nombre |
|-----------|--------------|:------:|
| **Gestion (CRUD)** | UC03, UC04, UC05 | 3 |
| **Routes** | UC06, UC07, UC08 | 3 |
| **Signalements** | UC11, UC21, UC22 | 3 |
| **Sécurité** | UC01, UC16 | 2 |
| **Historique** | UC09, UC19 | 2 |
| **Consultation** | UC20, UC25 | 2 |
| **Import/Export** | UC13, UC14 | 2 |
| **Opérationnel** | UC17, UC18 | 2 |
| **Pilotage** | UC02 | 1 |
| **Statistiques** | UC10 | 1 |
| **Configuration** | UC12 | 1 |
| **Simulation** | UC15 | 1 |
| **Demandes** | UC23 | 1 |
| **Suivi** | UC24 | 1 |

---

## Conclusion

Le système EcoWaste Manager comprend **25 cas d'utilisation** répartis entre les trois acteurs principaux :

- **Gestionnaire** : 15 UC couvrant l'administration complète du système
- **Chauffeur** : 4 UC focalisés sur l'aspect opérationnel
- **Citoyen** : 6 UC pour la participation citoyenne

Cette liste servira de base pour la spécification détaillée de chaque cas d'utilisation et la création des diagrammes UML associés.

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Phase Inception*
