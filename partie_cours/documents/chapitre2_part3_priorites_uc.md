# Chapitre 2 - Partie 3 : Priorités des Cas d'Utilisation

---

## Introduction

Ce document établit l'ordre de priorité pour la réalisation des cas d'utilisation du système EcoWaste Manager, selon les critères définis par le **Processus Unifié** (UP). Cette priorisation guide le développement itératif et incrémental du projet.

---

## 1. Critères de Priorité

La priorisation des cas d'utilisation repose sur quatre critères fondamentaux :

### 1.1 Risque Technique

| Niveau | Description |
|--------|-------------|
| **Élevé** | Complexité importante, technologies non maîtrisées, incertitudes techniques |
| **Moyen** | Complexité modérée, technologies connues avec adaptations |
| **Faible** | Implémentation standard, peu d'incertitudes |

### 1.2 Importance Architecturale

| Niveau | Description |
|--------|-------------|
| **Élevé** | Impact direct sur l'architecture globale, choix structurants |
| **Moyen** | Utilise l'architecture existante, quelques extensions |
| **Faible** | Aucun impact sur l'architecture, fonctionnalité isolée |

### 1.3 Dépendances

| Niveau | Description |
|--------|-------------|
| **Élevé** | Prérequis pour de nombreux autres UC |
| **Moyen** | Prérequis pour quelques UC |
| **Faible** | Aucune dépendance, UC indépendant |

### 1.4 Valeur Métier

| Niveau | Description |
|--------|-------------|
| **Élevé** | Fonctionnalité essentielle, cœur du métier |
| **Moyen** | Fonctionnalité importante pour l'utilisateur |
| **Faible** | Fonctionnalité de confort ou secondaire |

---

## 2. Classification des Use-Cases

### 2.1 Priorité HAUTE (Itération 1 - Inception/Élaboration)

Ces cas d'utilisation sont **critiques** et doivent être réalisés en premier car ils définissent l'architecture de base et permettent de valider les choix techniques.

| ID | Nom | Risque | Archi | Dépendances | Valeur |
|----|-----|:------:|:-----:|:-----------:|:------:|
| **UC01** | S'authentifier | Moyen | **Élevé** | **Élevé** | **Élevé** |
| **UC03** | Gérer les conteneurs (CRUD) | Moyen | **Élevé** | **Élevé** | **Élevé** |
| **UC06** | Créer une tournée manuelle | **Élevé** | **Élevé** | Moyen | **Élevé** |
| **UC08** | Gérer les tournées | Moyen | **Élevé** | Moyen | **Élevé** |
| **UC13** | Importer données XML | **Élevé** | **Élevé** | Moyen | Moyen |
| **UC14** | Exporter données XML | Moyen | **Élevé** | Moyen | Moyen |
| **UC15** | Contrôler la simulation | **Élevé** | **Élevé** | Moyen | **Élevé** |
| **UC16** | S'authentifier (Employé) | Faible | Moyen | **Élevé** | Moyen |

**Justification détaillée** :

- **UC01 - S'authentifier** : Prérequis pour tous les UC du Gestionnaire. Définit le mécanisme de sécurité et de session.

- **UC03 - Gérer les conteneurs** : Entité centrale du système. Valide l'architecture CRUD avec JAXB/XML et l'intégration Leaflet pour la carte.

- **UC06 - Créer une tournée** : Fonctionnalité principale du système. Implique la sélection de véhicules, employés et conteneurs.

- **UC08 - Gérer les tournées** : Complète UC06 avec consultation et modification des routes existantes.

- **UC13/UC14 - Import/Export XML** : Valident la persistance JAXB et permettent les tests avec données réelles.

- **UC15 - Contrôler la simulation** : Essentiel pour la démonstration. Architecture temps virtuel complexe.

- **UC16 - S'authentifier (Employé)** : Active le portail Driver dès l'itération 1.

---

### 2.2 Priorité MOYENNE (Itération 2 - Construction)

Ces cas d'utilisation **enrichissent** les fonctionnalités sans bloquer le système de base.

| ID | Nom | Risque | Archi | Dépendances | Valeur |
|----|-----|:------:|:-----:|:-----------:|:------:|
| **UC02** | Consulter tableau de bord | Faible | Moyen | Faible | **Élevé** |
| **UC04** | Gérer les véhicules (CRUD) | Faible | Faible | Moyen | **Élevé** |
| **UC05** | Gérer les employés (CRUD) | Faible | Faible | Moyen | **Élevé** |
| **UC07** | Consulter recommandations | **Élevé** | Moyen | Moyen | **Élevé** |
| **UC17** | Consulter tournées (Driver) | Faible | Faible | Moyen | Moyen |
| **UC18** | Suivre progression | Moyen | Moyen | Moyen | Moyen |
| **UC20** | Consulter carte (Citizen) | Faible | Faible | Faible | Moyen |
| **UC21** | Signaler débordement | Faible | Moyen | Faible | Moyen |
| **UC23** | Demander nouveau conteneur | Faible | Moyen | Faible | Moyen |

**Justification détaillée** :

- **UC02 - Tableau de bord** : Vue synthétique importante mais non bloquante. Réutilise les données des autres UC.

- **UC04/UC05 - Gérer véhicules/employés** : CRUD similaires à UC03, réutilisent l'architecture existante.

- **UC07 - Recommandations** : Algorithme d'optimisation complexe (risque élevé) mais valeur métier forte.

- **UC17/UC18 - Portail Driver** : Fonctionnalités opérationnelles importantes, dépendent de UC16.

- **UC20/UC21/UC23 - Portail Citizen** : Interface publique, fonctionnalités participatives.

---

### 2.3 Priorité BASSE (Itération 3 - Transition)

Ces cas d'utilisation sont des **améliorations** et fonctionnalités de confort pour la version finale.

| ID | Nom | Risque | Archi | Dépendances | Valeur |
|----|-----|:------:|:-----:|:-----------:|:------:|
| **UC09** | Consulter historique | Faible | Faible | Faible | Moyen |
| **UC10** | Consulter statistiques | Moyen | Faible | Faible | Moyen |
| **UC11** | Gérer signalements | Faible | Faible | Faible | Moyen |
| **UC12** | Configurer paramètres | Faible | Faible | Faible | Faible |
| **UC19** | Historique chauffeur | Faible | Faible | Faible | Faible |
| **UC22** | Signaler dysfonctionnement | Faible | Faible | Faible | Faible |
| **UC24** | Consulter ses signalements | Faible | Faible | Faible | Faible |
| **UC25** | Stats communautaires | Faible | Faible | Faible | Faible |

**Justification détaillée** :

- **UC09/UC10 - Historique et Statistiques** : Fonctionnalités d'analyse, utiles mais non critiques.

- **UC11 - Gérer signalements** : Traitement des rapports citoyens, workflow administratif.

- **UC12 - Configurer paramètres** : Personnalisation avancée (centre municipal, rayon).

- **UC19/UC22/UC24/UC25 - Fonctionnalités secondaires** : Améliorations de confort pour les portails Driver et Citizen.

---

## 3. Tableau Récapitulatif Global

| ID | Nom du Cas d'Utilisation | Priorité | Risque | Archi | Dépend. | Valeur | Itération |
|----|--------------------------|:--------:|:------:|:-----:|:-------:|:------:|:---------:|
| UC01 | S'authentifier (Manager) | **HAUTE** | Moyen | Élevé | Élevé | Élevé | 1 |
| UC02 | Consulter tableau de bord | MOYENNE | Faible | Moyen | Faible | Élevé | 2 |
| UC03 | Gérer les conteneurs | **HAUTE** | Moyen | Élevé | Élevé | Élevé | 1 |
| UC04 | Gérer les véhicules | MOYENNE | Faible | Faible | Moyen | Élevé | 2 |
| UC05 | Gérer les employés | MOYENNE | Faible | Faible | Moyen | Élevé | 2 |
| UC06 | Créer tournée manuelle | **HAUTE** | Élevé | Élevé | Moyen | Élevé | 1 |
| UC07 | Consulter recommandations | MOYENNE | Élevé | Moyen | Moyen | Élevé | 2 |
| UC08 | Gérer les tournées | **HAUTE** | Moyen | Élevé | Moyen | Élevé | 1 |
| UC09 | Consulter historique | BASSE | Faible | Faible | Faible | Moyen | 3 |
| UC10 | Consulter statistiques | BASSE | Moyen | Faible | Faible | Moyen | 3 |
| UC11 | Gérer signalements | BASSE | Faible | Faible | Faible | Moyen | 3 |
| UC12 | Configurer paramètres | BASSE | Faible | Faible | Faible | Faible | 3 |
| UC13 | Importer données XML | **HAUTE** | Élevé | Élevé | Moyen | Moyen | 1 |
| UC14 | Exporter données XML | **HAUTE** | Moyen | Élevé | Moyen | Moyen | 1 |
| UC15 | Contrôler simulation | **HAUTE** | Élevé | Élevé | Moyen | Élevé | 1 |
| UC16 | S'authentifier (Employé) | **HAUTE** | Faible | Moyen | Élevé | Moyen | 1 |
| UC17 | Consulter tournées assignées | MOYENNE | Faible | Faible | Moyen | Moyen | 2 |
| UC18 | Suivre progression | MOYENNE | Moyen | Moyen | Moyen | Moyen | 2 |
| UC19 | Historique chauffeur | BASSE | Faible | Faible | Faible | Faible | 3 |
| UC20 | Consulter carte conteneurs | MOYENNE | Faible | Faible | Faible | Moyen | 2 |
| UC21 | Signaler débordement | MOYENNE | Faible | Moyen | Faible | Moyen | 2 |
| UC22 | Signaler dysfonctionnement | BASSE | Faible | Faible | Faible | Faible | 3 |
| UC23 | Demander nouveau conteneur | MOYENNE | Faible | Moyen | Faible | Moyen | 2 |
| UC24 | Consulter ses signalements | BASSE | Faible | Faible | Faible | Faible | 3 |
| UC25 | Stats communautaires | BASSE | Faible | Faible | Faible | Faible | 3 |

---

## 4. Synthèse par Itération

### Itération 1 - Inception/Élaboration
- **8 UC** priorité haute
- **Objectif** : Valider l'architecture technique (JAXB, Spring Boot, REST, React)
- **Livrables** : Authentification, CRUD conteneurs, routes, simulation, import/export

### Itération 2 - Construction
- **9 UC** priorité moyenne
- **Objectif** : Compléter les fonctionnalités principales
- **Livrables** : Dashboard, CRUD véhicules/employés, portails Driver et Citizen

### Itération 3 - Transition
- **8 UC** priorité basse
- **Objectif** : Finaliser et polir l'application
- **Livrables** : Historique, statistiques, fonctionnalités secondaires

---

## 5. Diagramme de Dépendances

```
                    ┌─────────────────────┐
                    │ UC01: Authentifier  │
                    │ (Gestionnaire)      │
                    └──────────┬──────────┘
                               │
         ┌─────────────────────┼─────────────────────┐
         │                     │                     │
         ▼                     ▼                     ▼
┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐
│ UC03: Conteneurs│  │ UC04: Véhicules │  │ UC05: Employés  │
└────────┬────────┘  └────────┬────────┘  └────────┬────────┘
         │                    │                    │
         └────────────────────┼────────────────────┘
                              │
                              ▼
                    ┌─────────────────────┐
                    │ UC06: Créer Tournée │
                    └──────────┬──────────┘
                               │
                    ┌──────────┼──────────┐
                    │          │          │
                    ▼          ▼          ▼
           ┌───────────┐ ┌──────────┐ ┌──────────┐
           │UC08:Gérer │ │UC07:Reco │ │UC15:Simu │
           │ Tournées  │ │mmandation│ │lation    │
           └───────────┘ └──────────┘ └──────────┘
```

---

## Conclusion

Cette priorisation permet de :

1. **Réduire les risques** en traitant les UC complexes dès l'itération 1
2. **Valider l'architecture** avec les UC structurants
3. **Livrer de la valeur** progressivement à chaque itération
4. **Faciliter les tests** avec des incréments fonctionnels complets

L'ordre proposé suit les principes du Processus Unifié : itératif, incrémental, centré sur l'architecture et piloté par les risques.

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Phase Inception*
