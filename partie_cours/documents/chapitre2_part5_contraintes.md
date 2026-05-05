# Chapitre 2 - Partie 5 : Contraintes du Système

---

## Introduction

Ce document recense l'ensemble des **contraintes** qui encadrent le développement et le fonctionnement du système EcoWaste Manager. Ces contraintes sont classées en trois catégories : fonctionnelles (CF), non fonctionnelles (CNF) et techniques (CT). Chaque contrainte possède un identifiant unique pour faciliter la traçabilité.

---

## 1. Contraintes Fonctionnelles (CF)

Les contraintes fonctionnelles définissent les règles et limitations liées au comportement métier du système.

### 1.1 Gestion des Données

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CF01** | Persistance XML (JAXB) | Toutes les entités (conteneurs, véhicules, employés, routes, signalements) doivent être persistées en format XML via la bibliothèque JAXB 4.0 |
| **CF02** | Import/Export XML | Le système doit permettre l'import et l'export de données au format XML pour migration et sauvegarde |
| **CF03** | Génération UUID | Chaque entité créée reçoit automatiquement un identifiant unique au format UUID v4 |
| **CF04** | Validation avant sauvegarde | Toutes les données sont validées côté serveur avant persistance (contraintes de nullité, format, cohérence) |

### 1.2 Authentification et Autorisations

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CF05** | Authentification par rôle | Le système distingue trois rôles : MANAGER (accès complet), DRIVER (accès limité), CITIZEN (accès public) |
| **CF06** | Restriction chauffeur | Un employé avec le rôle DRIVER ne peut visualiser que les tournées qui lui sont assignées |
| **CF07** | Portail citoyen public | Le portail citoyen est accessible sans authentification pour la consultation des conteneurs |

### 1.3 Gestion des Conteneurs

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CF08** | Capacité standard | La capacité par défaut d'un conteneur est de 300 kg (modifiable à la création) |
| **CF09** | Plage fillLevel | Le taux de remplissage (fillLevel) est contraint entre 0% et 100% inclus |
| **CF10** | Validation géographique | La localisation d'un conteneur doit être dans le rayon défini pour la municipalité (calcul Haversine) |
| **CF11** | Types autorisés | Les types de conteneurs valides sont : PLASTIC, GLASS, ORGANIC, PAPER, GENERAL |

### 1.4 Optimisation des Tournées

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CF12** | Calcul de distance | La distance entre deux points est calculée selon la formule de Haversine (distance géodésique) |
| **CF13** | Estimation durée | Formule : Durée = (distance_km × 2 min) + (nb_conteneurs × 5 min) |
| **CF14** | Vérification capacité | Une tournée ne peut être créée que si le poids total estimé ≤ capacité du véhicule |
| **CF15** | Unicité véhicule | Un véhicule ne peut être assigné qu'à une seule tournée ACTIVE ou PLANNED à la fois |
| **CF16** | Chauffeur obligatoire | Toute tournée doit avoir au moins un employé de type DRIVER assigné |

### 1.5 Multi-Municipalité

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CF17** | Support multi-municipalité | Le système supporte plusieurs municipalités (Tunis, Sfax, Gabès, Sousse, Kairouan, Bizerte) |
| **CF18** | Filtrage par municipalité | Les données affichées sont filtrées selon la municipalité sélectionnée |
| **CF19** | Centre et rayon | Chaque municipalité a un centre géographique (lat/lng) et un rayon de couverture (km) |

### 1.6 Simulation

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CF20** | Vitesses de simulation | Les multiplicateurs de vitesse disponibles sont : 1x, 2x, 5x, 60x |
| **CF21** | Évolution fillLevel | Le taux de remplissage évolue selon : fillLevel += fillRate × deltaTime |
| **CF22** | Collecte = reset | Lorsqu'un conteneur est collecté, son fillLevel repasse à 0% |
| **CF23** | Fin automatique route | Une route passe en COMPLETED quand tous ses stops sont collectés |

---

## 2. Contraintes Non Fonctionnelles (CNF)

Les contraintes non fonctionnelles définissent les exigences de qualité du système.

### 2.1 Performance

| ID | Contrainte | Valeur cible | Contexte |
|----|------------|--------------|----------|
| **CNF01** | Temps réponse API simple | < 500 ms | GET /api/containers, GET /api/vehicles |
| **CNF02** | Temps réponse API complexe | < 2 secondes | Calcul d'optimisation, recommandations |
| **CNF03** | Chargement interface | < 3 secondes | First Contentful Paint |
| **CNF04** | Capacité conteneurs | 100+ conteneurs | Affichage carte sans dégradation |
| **CNF05** | Taille fichiers XML | < 10 MB par fichier | Pour parsing performant |

### 2.2 Disponibilité

| ID | Contrainte | Valeur cible | Description |
|----|------------|--------------|-------------|
| **CNF06** | Disponibilité service | 95% | Hors maintenance planifiée |
| **CNF07** | Temps de récupération | < 1 minute | Après erreur non critique |
| **CNF08** | Notification maintenance | 24h avant | Pour maintenance planifiée |

### 2.3 Sécurité

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CNF09** | Authentification obligatoire | Accès aux fonctionnalités gestionnaire/chauffeur uniquement après authentification |
| **CNF10** | Expiration session | Session invalidée après 2 heures d'inactivité |
| **CNF11** | Validation serveur | Toutes les entrées utilisateur sont validées côté serveur (jamais côté client uniquement) |
| **CNF12** | Protection XSS | Échappement des données affichées pour prévenir les injections XSS |
| **CNF13** | CORS configuré | Politique CORS permettant uniquement les origines autorisées |

### 2.4 Utilisabilité

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CNF14** | Design responsive | Interface adaptée aux écrans desktop (>1024px), tablette (768-1024px) et mobile (<768px) |
| **CNF15** | Mode sombre/clair | Support du thème sombre et du thème clair avec bascule utilisateur |
| **CNF16** | Multilingue | Interface disponible en Français et Anglais (i18n) |
| **CNF17** | Feedback visuel | Indicateurs de chargement, messages de succès/erreur visibles |
| **CNF18** | Navigation claire | Barre latérale avec menu visible et breadcrumb |

### 2.5 Maintenabilité

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CNF19** | Architecture en couches | Séparation stricte Controller → Service → Repository |
| **CNF20** | Documentation code | Javadoc pour classes et méthodes Java publiques |
| **CNF21** | Séparation concerns | Frontend (React) et Backend (Spring Boot) indépendants, communiquant via API REST |
| **CNF22** | Nommage cohérent | Conventions de nommage Java (camelCase) et fichiers (kebab-case) |

### 2.6 Compatibilité

| ID | Contrainte | Valeur/Version |
|----|------------|----------------|
| **CNF23** | Java | JDK 21 (LTS) |
| **CNF24** | Spring Boot | Version 3.2.3 |
| **CNF25** | JAXB | Version 4.0.5 |
| **CNF26** | Node.js | Version 18+ |
| **CNF27** | React | Version 18.2+ |
| **CNF28** | Navigateurs | Chrome 90+, Firefox 90+, Safari 14+, Edge 90+ |

### 2.7 Scalabilité

| ID | Contrainte | Description détaillée |
|----|------------|------------------------|
| **CNF29** | Architecture modulaire | Composants découplés pour faciliter l'extension |
| **CNF30** | API RESTful | Endpoints standardisés pour intégration avec systèmes externes |
| **CNF31** | Stateless backend | Pas d'état serveur entre requêtes (facilite le scaling horizontal) |

---

## 3. Contraintes Techniques (CT)

Les contraintes techniques sont imposées par le contexte académique et les choix d'architecture.

### 3.1 Technologies Imposées

| ID | Contrainte | Justification |
|----|------------|---------------|
| **CT01** | Sérialisation XML (JAXB) | Exigence du cours XML - démonstration des compétences JAXB |
| **CT02** | Spring Boot 3.x | Framework moderne, robuste, bien documenté |
| **CT03** | React 18.x | Framework frontend réactif, écosystème riche |
| **CT04** | Leaflet.js | Bibliothèque cartographique légère et open source |
| **CT05** | Processus Unifié (UP) | Méthodologie imposée pour le projet académique |

### 3.2 Environnement de Développement

| ID | Contrainte | Valeur |
|----|------------|--------|
| **CT06** | JDK | Java Development Kit 21 |
| **CT07** | Build backend | Maven 3.9+ |
| **CT08** | Package manager frontend | npm 9+ |
| **CT09** | IDE recommandé | IntelliJ IDEA / VS Code |
| **CT10** | OS supportés | Windows 10+, macOS 11+, Linux (Ubuntu 20.04+) |

### 3.3 Structure des Fichiers XML

| ID | Contrainte | Description |
|----|------------|-------------|
| **CT11** | Emplacement XML | Dossier `backend/data/` |
| **CT12** | Fichiers de données | `containers.xml`, `vehicles.xml`, `employees.xml`, `routes.xml`, `reports.xml`, `municipalities.xml` |
| **CT13** | Fichier simulation | `simulation_state.xml` |
| **CT14** | Encoding | UTF-8 obligatoire |
| **CT15** | Validation XSD | Schémas XSD pour validation structure (optionnel) |

---

## 4. Matrice de Traçabilité

### Contraintes ↔ Cas d'Utilisation

| UC | Contraintes applicables |
|----|-------------------------|
| UC01 | CF05, CF06, CF07, CNF09, CNF10 |
| UC03 | CF08, CF09, CF10, CF11, CNF01 |
| UC06 | CF12, CF13, CF14, CF15, CF16, CNF02 |
| UC07 | CF12, CF14, CNF02 |
| UC13/14 | CF01, CF02, CT01 |
| UC15 | CF20, CF21, CF22, CF23 |
| UC20 | CF07, CNF03, CNF14 |

---

## 5. Tableau Récapitulatif

| Catégorie | Nombre | Plage IDs |
|-----------|:------:|-----------|
| Contraintes Fonctionnelles (CF) | 23 | CF01 - CF23 |
| Contraintes Non Fonctionnelles (CNF) | 31 | CNF01 - CNF31 |
| Contraintes Techniques (CT) | 15 | CT01 - CT15 |
| **Total** | **69** | |

---

## Conclusion

Ces 69 contraintes constituent le cadre dans lequel le système EcoWaste Manager doit être développé et opérer. Elles garantissent :

1. **Cohérence fonctionnelle** via les règles métier (CF)
2. **Qualité de service** via les exigences non fonctionnelles (CNF)
3. **Interopérabilité** via les contraintes techniques (CT)

Le respect de ces contraintes sera vérifié lors des phases de validation et de vérification du Processus Unifié.

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Spécification des Contraintes*
