# Chapitre 2 : Contraintes Fonctionnelles et Non Fonctionnelles

## 2.1 Contraintes Fonctionnelles

### CF01 : Gestion Multi-Municipalités
| Élément | Description |
|---------|-------------|
| **Description** | Le système doit permettre la gestion de plusieurs municipalités de manière isolée |
| **Justification** | Chaque administrateur ne doit voir que les données de sa municipalité |
| **Impact** | Filtrage automatique sur toutes les requêtes API |

### CF02 : Règle des 2 Employés
| Élément | Description |
|---------|-------------|
| **Description** | Chaque tournée doit obligatoirement avoir exactement 2 employés assignés |
| **Justification** | Réglementation sécurité (chauffeur + collecteur) |
| **Impact** | Validation côté frontend et backend |

### CF03 : Contrainte de Capacité
| Élément | Description |
|---------|-------------|
| **Description** | Le volume total des conteneurs ne peut pas dépasser la capacité du véhicule |
| **Justification** | Contrainte physique du véhicule |
| **Impact** | Calcul dynamique lors de la sélection des conteneurs |

### CF04 : Annulation Limitée
| Élément | Description |
|---------|-------------|
| **Description** | Une tournée planifiée ne peut être annulée que si le départ est dans plus de 5 minutes |
| **Justification** | Éviter les annulations de dernière minute perturbant les opérations |
| **Impact** | Bouton "Annuler" désactivé dynamiquement |

### CF05 : Statuts de Tournée
| Élément | Description |
|---------|-------------|
| **Description** | Les tournées suivent un cycle de vie défini : PLANNED → SCHEDULED → ACTIVE → COMPLETED |
| **Justification** | Traçabilité et cohérence des opérations |
| **Transitions** | Voir diagramme d'états |

### CF06 : Persistance XML
| Élément | Description |
|---------|-------------|
| **Description** | Toutes les données doivent être persistées en format XML via JAXB |
| **Justification** | Exigence du cours (pas de base de données relationnelle) |
| **Impact** | Utilisation de JAXBRepositoryImpl |

---

## 2.2 Contraintes Non Fonctionnelles

### Performance

| ID | Contrainte | Métrique |
|----|------------|----------|
| CNF01 | Temps de réponse API | < 500ms pour les opérations CRUD |
| CNF02 | Temps de génération d'itinéraire | < 2 secondes pour 20 conteneurs |
| CNF03 | Rafraîchissement de l'interface | Toutes les 5 secondes (polling) |

### Utilisabilité

| ID | Contrainte | Description |
|----|------------|-------------|
| CNF04 | Interface responsive | Compatible desktop et tablette |
| CNF05 | Mode sombre | Support du thème clair/sombre |
| CNF06 | Internationalisation | Interface en français par défaut |

### Fiabilité

| ID | Contrainte | Description |
|----|------------|-------------|
| CNF07 | Sauvegarde des données | Persistance immédiate après chaque modification |
| CNF08 | Gestion des erreurs | Messages explicites en cas d'échec |
| CNF09 | Récupération | Rechargement des données en cas d'erreur réseau |

### Sécurité

| ID | Contrainte | Description |
|----|------------|-------------|
| CNF10 | Authentification | Obligatoire pour Admin et Chauffeur |
| CNF11 | Autorisation | Accès basé sur le rôle |
| CNF12 | Isolation des données | Séparation par municipalité |

### Portabilité

| ID | Contrainte | Description |
|----|------------|-------------|
| CNF13 | Navigateurs supportés | Chrome, Firefox, Safari (dernières versions) |
| CNF14 | Serveur | JDK 17+, Node.js 18+ |
| CNF15 | Format de données | Export/Import XML standard |

### Maintenabilité

| ID | Contrainte | Description |
|----|------------|-------------|
| CNF16 | Architecture | Séparation claire Backend/Frontend |
| CNF17 | Code source | TypeScript pour le typage statique |
| CNF18 | Documentation | Code commenté et documenté |

---

## 2.3 Tableau de Traçabilité

| Contrainte | Cas d'Utilisation Impactés |
|------------|----------------------------|
| CF01 | UC01, UC02, UC03, UC04, UC05, UC06, UC07 |
| CF02 | UC03, UC04 |
| CF03 | UC03, UC04 |
| CF04 | UC03, UC04 |
| CF05 | UC03, UC04, UC11, UC12 |
| CF06 | Tous |
| CNF01-03 | Tous |
| CNF10-12 | UC01 |

---

*Fin de la section Contraintes*
