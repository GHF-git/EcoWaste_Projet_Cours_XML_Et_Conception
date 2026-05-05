# Chapitre 1 : Introduction

---

## 1.1 Contexte Général du Mini-Projet

### 1.1.1 Présentation du Problème de Gestion des Déchets Urbains

La gestion des déchets urbains constitue l'un des défis majeurs auxquels font face les collectivités territoriales au XXIe siècle. Avec l'urbanisation croissante et l'augmentation constante de la population dans les zones métropolitaines, le volume de déchets produits ne cesse d'augmenter, mettant à rude épreuve les systèmes de collecte traditionnels.

Les municipalités doivent gérer quotidiennement :
- Des milliers de conteneurs répartis sur leur territoire
- Une flotte de véhicules de collecte à coordonner
- Des équipes d'employés à affecter efficacement
- Des citoyens aux attentes croissantes en matière de propreté urbaine

### 1.1.2 Enjeux Environnementaux et Économiques

**Enjeux environnementaux** :
- Réduction des émissions de CO2 liées aux tournées de collecte
- Prévention des débordements de conteneurs (pollution visuelle et sanitaire)
- Promotion du tri sélectif et du recyclage
- Contribution aux objectifs de développement durable (ODD)

**Enjeux économiques** :
- Optimisation des coûts opérationnels (carburant, maintenance véhicules)
- Réduction du temps de travail non productif
- Amélioration de la productivité des équipes de collecte
- Rationalisation des investissements en équipements

### 1.1.3 Besoin d'Optimisation des Tournées de Collecte

Les tournées de collecte traditionnelles souffrent de plusieurs inefficacités :
- **Routes fixes** : Les itinéraires sont définis à l'avance sans tenir compte du niveau réel de remplissage des conteneurs
- **Passages inutiles** : Collecte de conteneurs à moitié vides
- **Débordements non anticipés** : Conteneurs pleins non collectés à temps
- **Distances parcourues excessives** : Manque d'optimisation des trajets

L'optimisation des tournées permettrait de collecter uniquement les conteneurs qui en ont besoin, au moment optimal, avec l'itinéraire le plus court possible.

### 1.1.4 Rôle de la Digitalisation dans la Gestion Urbaine

La transformation numérique des villes (concept de *Smart City*) offre de nouvelles opportunités :
- **Capteurs IoT** : Mesure en temps réel du niveau de remplissage des conteneurs
- **Algorithmes d'optimisation** : Calcul automatique des itinéraires optimaux
- **Plateformes web/mobile** : Interfaces accessibles pour tous les acteurs
- **Analyse de données** : Prévision des besoins et amélioration continue

---

## 1.2 Problématique et Objectifs

### 1.2.1 Problématique

**Comment améliorer l'efficacité de la gestion des déchets urbains en intégrant des outils numériques permettant d'optimiser les tournées de collecte, de prévenir les débordements de conteneurs et de faciliter la communication entre les différents acteurs impliqués ?**

Les principaux problèmes identifiés sont :
- Gestion inefficace des ressources (véhicules, employés)
- Débordements fréquents de conteneurs dans certaines zones
- Routes de collecte non optimisées entraînant des coûts excessifs
- Absence de vision en temps réel de l'état du parc de conteneurs
- Communication difficile entre les services municipaux et les citoyens

### 1.2.2 Objectifs du Projet

**Objectif principal** : Développer une plateforme de gestion intelligente des déchets urbains nommée **EcoWaste Manager**.

**Objectifs spécifiques** :

1. **Optimiser les tournées de collecte**
   - Calculer automatiquement les itinéraires les plus courts
   - Prioriser les conteneurs selon leur niveau de remplissage
   - Réduire le nombre de kilomètres parcourus

2. **Réduire les coûts et l'empreinte carbone**
   - Diminuer la consommation de carburant
   - Calculer et afficher les économies de CO2 réalisées
   - Rationaliser l'utilisation de la flotte de véhicules

3. **Améliorer la satisfaction citoyenne**
   - Permettre aux citoyens de signaler les problèmes
   - Offrir une visibilité sur l'état des conteneurs de leur quartier
   - Répondre plus rapidement aux situations d'urgence

4. **Fournir des outils de pilotage pour les gestionnaires**
   - Tableau de bord avec indicateurs clés (KPI)
   - Historique des collectes et statistiques
   - Gestion centralisée des ressources (employés, véhicules, conteneurs)

---

## 1.3 Présentation du Domaine et des Acteurs Principaux

### 1.3.1 Domaine d'Application

Le système s'inscrit dans le domaine de la **gestion intelligente des déchets urbains** (*Smart Waste Management*), composante essentielle des villes intelligentes (*Smart City*).

Ce domaine couvre :
- La supervision des infrastructures de collecte (conteneurs)
- La planification et l'optimisation des tournées
- La gestion des ressources humaines et matérielles
- L'interaction avec les citoyens

### 1.3.2 Acteurs Principaux du Système

Le système EcoWaste Manager identifie trois acteurs principaux :

#### 1. Gestionnaire (Manager)

**Rôle** : Responsable municipal en charge de la planification et du pilotage de la collecte des déchets.

**Responsabilités** :
- Gérer les employés (création, modification, suppression)
- Gérer la flotte de véhicules
- Superviser le parc de conteneurs
- Créer et optimiser les routes de collecte
- Traiter les signalements citoyens
- Consulter les statistiques et l'historique
- Configurer les paramètres du système

**Interactions** : Accède à toutes les fonctionnalités du système via le portail Manager.

#### 2. Chauffeur/Employé (Driver/Collector)

**Rôle** : Membre de l'équipe opérationnelle chargé de l'exécution des tournées de collecte.

**Responsabilités** :
- Consulter la route qui lui est assignée
- Visualiser l'itinéraire sur une carte
- Signaler les problèmes rencontrés (panne véhicule, etc.)
- Consulter son historique personnel de missions

**Interactions** : Accède à un portail simplifié adapté à l'usage terrain (mobile-friendly).

#### 3. Citoyen (Citizen)

**Rôle** : Habitant de la municipalité, utilisateur des services de collecte.

**Responsabilités** :
- Consulter la carte des conteneurs de son quartier
- Signaler un conteneur débordant
- Demander l'installation d'un nouveau conteneur
- Suivre l'état de ses signalements

**Interactions** : Accède à un portail public sans authentification obligatoire.

---

## 1.4 Analyse de l'Existant

### 1.4.1 Gestion Actuelle des Déchets

La plupart des municipalités utilisent encore des méthodes traditionnelles :

**Gestion manuelle ou semi-automatisée** :
- Planification des tournées sur papier ou tableur
- Affectation des équipes basée sur l'expérience
- Peu d'outils informatiques intégrés

**Absence de prévision des débordements** :
- Collectes programmées à dates fixes
- Pas de mesure du niveau de remplissage
- Réaction uniquement aux plaintes citoyennes

**Routes fixes peu adaptatives** :
- Itinéraires identiques chaque jour/semaine
- Pas d'adaptation aux variations saisonnières
- Passages inutiles ou insuffisants selon les zones

**Communication difficile** :
- Signalements citoyens par téléphone ou courrier
- Délais de traitement longs
- Pas de suivi transparent pour le citoyen

### 1.4.2 Limites de l'Existant

| Aspect | Limitation | Impact |
|--------|------------|--------|
| Planification | Statique et manuelle | Inefficacité opérationnelle |
| Visibilité | Aucun temps réel | Réactivité faible |
| Communication | Canaux traditionnels | Insatisfaction citoyenne |
| Optimisation | Absente | Coûts élevés, pollution |

---

## 1.5 Solution Proposée : EcoWaste Manager

### 1.5.1 Présentation Générale

**EcoWaste Manager** est une plateforme web de gestion intelligente des déchets urbains conçue pour répondre aux problématiques identifiées.

**Caractéristiques principales** :
- Architecture multi-portails (Manager, Driver, Citizen)
- Interface web responsive (desktop et mobile)
- Backend robuste avec persistance XML
- Simulation temporelle intégrée pour démonstration

### 1.5.2 Fonctionnalités Clés

**Surveillance en temps réel des conteneurs** :
- Visualisation sur carte interactive (Leaflet)
- Indicateurs de niveau de remplissage
- Alertes pour les conteneurs critiques (>80%)

**Optimisation automatique des tournées** :
- Algorithme de calcul d'itinéraire optimal
- Prise en compte des priorités (conteneurs pleins)
- Estimation des économies de CO2

**Gestion centralisée des ressources** :
- CRUD complet pour employés, véhicules, conteneurs
- Affectation dynamique aux routes
- Import/Export XML des données

**Portail citoyen participatif** :
- Carte publique des conteneurs
- Formulaires de signalement intuitifs
- Suivi des demandes

### 1.5.3 Simulation Temporelle

Pour les besoins de démonstration et de test, le système intègre un **module de simulation** permettant :
- D'accélérer le temps virtuel (1x, 2x, 5x, 60x)
- De simuler le remplissage progressif des conteneurs
- De visualiser la progression des routes en temps accéléré

---

## 1.6 Justification du Choix du Processus Unifié (UP)

### 1.6.1 Présentation du Processus Unifié

Le **Processus Unifié** (UP - Unified Process) est une méthodologie de développement logiciel itérative et incrémentale, centrée sur l'architecture et pilotée par les cas d'utilisation.

### 1.6.2 Caractéristiques Adaptées au Projet

**Approche itérative et incrémentale** :
- Le projet est découpé en itérations successives
- Chaque itération produit un incrément fonctionnel
- Les risques sont identifiés et traités tôt
- Adaptation possible aux changements de besoins

**Phases claires et structurées** :

| Phase | Objectif | Application au projet |
|-------|----------|----------------------|
| **Inception** | Définir la vision et la portée | Analyse des besoins, acteurs, UC principaux |
| **Élaboration** | Établir l'architecture | Conception des packages, classes, diagrammes |
| **Construction** | Développer le système | Implémentation des fonctionnalités |
| **Transition** | Déployer le système | Tests, documentation, mise en production |

**Centré sur l'architecture** :
- Définition précoce de l'architecture logicielle
- Packages d'analyse clairement identifiés
- Séparation des responsabilités (présentation, métier, persistance)

**Piloté par les cas d'utilisation** :
- Les besoins sont exprimés via les Use Cases
- Les UC guident le développement et les tests
- Traçabilité des exigences aux composants

### 1.6.3 Support UML pour la Modélisation

Le Processus Unifié s'appuie sur **UML** (Unified Modeling Language) pour la modélisation, ce qui permet de produire :

- **Diagrammes de cas d'utilisation** : Vision fonctionnelle du système
- **Diagrammes de classes** : Structure statique des entités
- **Diagrammes de séquence** : Interactions dynamiques
- **Diagrammes de packages** : Architecture logicielle
- **Diagrammes d'activité** : Flux de processus métier

### 1.6.4 Avantages pour EcoWaste Manager

L'adoption du Processus Unifié pour ce mini-projet offre plusieurs avantages :

1. **Documentation structurée** : Production de livrables clairs à chaque phase
2. **Qualité architecturale** : Architecture pensée dès le début
3. **Gestion des risques** : Identification précoce des points critiques
4. **Évolutivité** : Base solide pour des extensions futures
5. **Pédagogie** : Apprentissage des bonnes pratiques de génie logiciel

---

## Conclusion du Chapitre

Ce chapitre introductif a permis de poser les bases du mini-projet EcoWaste Manager :

- Le **contexte** de la gestion des déchets urbains et ses enjeux
- La **problématique** d'inefficacité des systèmes actuels
- Les **objectifs** d'optimisation, de réduction des coûts et d'amélioration du service
- Les **acteurs** impliqués (Gestionnaire, Chauffeur, Citoyen)
- La **solution** proposée : une plateforme web intelligente multi-portails
- La **méthodologie** adoptée : le Processus Unifié avec modélisation UML

Les chapitres suivants détailleront les différentes phases du Processus Unifié appliquées au développement d'EcoWaste Manager.

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) avec modélisation UML*
