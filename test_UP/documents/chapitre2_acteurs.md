# Chapitre 2 : Analyse des Besoins - Identification des Acteurs

## 2.1 Définition des Acteurs

Un **acteur** représente un rôle joué par une entité externe (personne, système) qui interagit avec le système EcoWaste Manager.

> **Rappel important** : Le simulateur n'est pas un acteur. C'est un outil interne de démonstration qui accélère le temps pour visualiser le fonctionnement du système.

## 2.2 Acteurs Principaux

### Acteur 1 : Administrateur

| Attribut | Description |
|----------|-------------|
| **Nom** | Administrateur |
| **Type** | Acteur principal (humain) |
| **Description** | Gestionnaire municipal responsable de la supervision du système de collecte des déchets |
| **Objectifs** | Optimiser les opérations de collecte, gérer les ressources, réduire les coûts et l'impact environnemental |

**Caractéristiques techniques :**
- Authentification par nom d'utilisateur et mot de passe
- Accès complet au tableau de bord
- Droits de création, modification et suppression sur toutes les entités

**Interactions principales :**
- Gérer les conteneurs (CRUD)
- Gérer les véhicules (CRUD)
- Gérer les employés (CRUD)
- Créer des tournées (manuelles ou optimisées)
- Consulter les statistiques et rapports
- Traiter les signalements des citoyens

---

### Acteur 2 : Chauffeur (Employé)

| Attribut | Description |
|----------|-------------|
| **Nom** | Chauffeur / Employé |
| **Type** | Acteur principal (humain) |
| **Description** | Conducteur de camion-benne chargé d'exécuter les tournées de collecte |
| **Objectifs** | Effectuer les collectes assignées efficacement, signaler les anomalies |

**Caractéristiques techniques :**
- Authentification par email et mot de passe
- Rôles possibles : DRIVER (chauffeur) ou COLLECTOR (collecteur)
- Statuts : AVAILABLE (disponible), BUSY (occupé), OFF_DUTY (hors service)

**Interactions principales :**
- S'authentifier au système
- Consulter les tournées assignées
- Visualiser l'itinéraire sur carte
- Signaler des problèmes (véhicule, conteneur)
- Consulter son historique de tournées

---

### Acteur 3 : Citoyen

| Attribut | Description |
|----------|-------------|
| **Nom** | Citoyen |
| **Type** | Acteur secondaire (humain) |
| **Description** | Habitant de la municipalité utilisant les services de collecte |
| **Objectifs** | Disposer d'un service de collecte efficace, pouvoir signaler les problèmes |

**Caractéristiques techniques :**
- Accès sans authentification au portail citoyen
- Géolocalisation pour identifier les conteneurs proches

**Interactions principales :**
- Signaler un problème sur un conteneur
- Demander l'installation d'un nouveau conteneur
- Consulter l'état des conteneurs à proximité
- Accéder à la communauté (informations générales)

---

## 2.3 Hiérarchie des Acteurs

```
                    ┌─────────────────┐
                    │   Utilisateur   │
                    │   (abstrait)    │
                    └────────┬────────┘
                             │
            ┌────────────────┼────────────────┐
            │                │                │
            ▼                ▼                ▼
    ┌───────────────┐ ┌───────────────┐ ┌───────────────┐
    │ Administrateur│ │   Chauffeur   │ │    Citoyen    │
    └───────────────┘ └───────────────┘ └───────────────┘
```

## 2.4 Tableau Récapitulatif

| Acteur | Type | Authentification | Niveau d'accès |
|--------|------|------------------|----------------|
| Administrateur | Principal | Obligatoire (username/password) | Complet |
| Chauffeur | Principal | Obligatoire (email/password) | Limité aux tournées |
| Citoyen | Secondaire | Non requise | Public (signalements) |

---

*Fin de la section Identification des Acteurs*
