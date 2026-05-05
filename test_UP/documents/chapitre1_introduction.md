# Chapitre 1 : Introduction et Présentation de l'Étude de Cas

## 1.1 Contexte Général du Mini-Projet

Le présent mini-projet s'inscrit dans le cadre du module « Méthodologies de conception des systèmes d'information avancées » (Auditoire D-IINFO, A-U 2025-2026). Il vise à développer un système de gestion intelligente des déchets urbains nommé **EcoWaste Manager**.

Face aux défis environnementaux actuels et à la croissance urbaine, la gestion efficace des déchets constitue un enjeu majeur pour les municipalités. Ce projet propose une solution moderne utilisant les technologies Java (Spring Boot) et React pour optimiser la collecte des déchets.

## 1.2 Problématique et Objectifs

### Problématique
Les municipalités font face à plusieurs défis dans la gestion des déchets :
- **Inefficacité des tournées** : Collecte à horaires fixes sans considération du niveau de remplissage
- **Gaspillage de ressources** : Déplacements inutiles vers des conteneurs vides
- **Impact environnemental** : Émissions CO2 excessives dues aux trajets non optimisés
- **Manque de visibilité** : Absence de suivi en temps réel des opérations

### Objectifs
1. **Optimiser les tournées de collecte** en fonction du niveau de remplissage des conteneurs
2. **Réduire l'empreinte carbone** grâce à des itinéraires intelligents
3. **Améliorer la traçabilité** avec un suivi en temps réel
4. **Faciliter la communication** entre citoyens, chauffeurs et administrateurs

## 1.3 Présentation du Domaine et des Acteurs Principaux

### Domaine
Le système EcoWaste Manager couvre la **gestion municipale des déchets**, incluant :
- Surveillance des conteneurs à déchets (niveau de remplissage, type de déchets)
- Planification et exécution des tournées de collecte
- Gestion de la flotte de véhicules et du personnel
- Communication avec les citoyens (signalements, demandes)

### Acteurs Principaux

| Acteur | Description | Responsabilités |
|--------|-------------|-----------------|
| **Administrateur** | Gestionnaire municipal | Gérer les conteneurs, véhicules, employés ; Créer et planifier les tournées ; Superviser les opérations |
| **Chauffeur (Employé)** | Conducteur de camion-benne | Exécuter les tournées assignées ; Signaler les problèmes ; Consulter l'historique |
| **Citoyen** | Habitant de la municipalité | Signaler des problèmes de conteneurs ; Demander de nouveaux conteneurs ; Consulter les informations |

> **Note importante** : Le simulateur présent dans l'application n'est pas un acteur du système. Il sert uniquement à démontrer le fonctionnement du système en accélérant le temps pour le professeur.

## 1.4 Analyse de l'Existant

### Situation Actuelle
Les systèmes traditionnels de gestion des déchets présentent les caractéristiques suivantes :
- Collecte basée sur des calendriers fixes (ex: lundi, mercredi, vendredi)
- Aucune information sur le niveau de remplissage des conteneurs
- Planification manuelle des tournées sur papier
- Communication limitée avec les citoyens

### Limites Identifiées
- **Rigidité** : Impossibilité d'adapter les tournées aux besoins réels
- **Coûts élevés** : Trajets inutiles et consommation excessive de carburant
- **Réactivité faible** : Délais importants pour traiter les signalements

## 1.5 Solution Proposée

### Architecture Technique
EcoWaste Manager propose une architecture moderne en deux couches :

| Couche | Technologie | Rôle |
|--------|-------------|------|
| **Backend** | Spring Boot + JAXB | API REST, persistance XML, logique métier |
| **Frontend** | React + TypeScript | Interface utilisateur moderne et réactive |

### Fonctionnalités Clés
1. **Surveillance intelligente** : Suivi du niveau de remplissage des conteneurs
2. **Création de tournées** :
   - *Manuelle* : L'administrateur sélectionne les conteneurs, véhicule et employés
   - *Optimisée* : Le système recommande automatiquement les meilleures tournées
3. **Suivi en temps réel** : Visualisation des tournées en cours sur carte
4. **Gestion des signalements** : Interface citoyen pour remonter les problèmes
5. **Tableaux de bord** : Statistiques et indicateurs de performance

### Persistance des Données
Le système utilise **JAXB (Java Architecture for XML Binding)** pour la sérialisation des données en XML, permettant :
- Stockage lisible et portable
- Validation par schéma XSD
- Import/Export facilité

## 1.6 Justification du Choix du Processus Unifié (UP)

### Pourquoi UP ?
Le **Processus Unifié (UP)** a été choisi pour ce projet pour les raisons suivantes :

| Caractéristique UP | Avantage pour EcoWaste |
|--------------------|------------------------|
| **Itératif et incrémental** | Permet de livrer des fonctionnalités progressivement |
| **Piloté par les cas d'utilisation** | Garantit que le système répond aux besoins réels des acteurs |
| **Centré sur l'architecture** | Assure une base technique solide dès le début |
| **Géré par les risques** | Identifie et traite les problèmes potentiels tôt |

### Phases UP Appliquées

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  INCEPTION  │───▶│ ÉLABORATION │───▶│CONSTRUCTION │───▶│ TRANSITION  │
│  Chapitre 2 │    │  Chapitre 3 │    │  Chapitre 4 │    │  (Futur)    │
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
     │                   │                   │
     ▼                   ▼                   ▼
 • Acteurs           • Analyse           • Conception
 • Cas d'utilisation • Diagrammes        • Déploiement
 • Spécifications    • Architecture      • Composants
```

### Adéquation avec le Projet
- **Complexité moyenne** : UP permet de structurer sans alourdir
- **Équipe réduite** : Adaptation des livrables au contexte académique
- **Documentation formelle** : Répond aux exigences du cours de méthodologies avancées

---

*Fin du Chapitre 1*
