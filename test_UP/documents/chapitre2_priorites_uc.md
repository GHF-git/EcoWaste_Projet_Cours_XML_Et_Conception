# Chapitre 2 : Analyse des Besoins - Ordre de Priorités des Cas d'Utilisation

## 2.1 Critères de Priorisation

Les cas d'utilisation sont classés selon les critères suivants :
- **Impact métier** : Importance pour les opérations quotidiennes
- **Risque technique** : Complexité de réalisation
- **Dépendances** : Prérequis pour d'autres fonctionnalités
- **Valeur utilisateur** : Bénéfice direct pour les acteurs

## 2.2 Classification par Priorité

### Priorité HAUTE (Critique - Phase 1)

| Rang | UC | Nom | Justification |
|------|-----|-----|---------------|
| 1 | UC01 | S'authentifier | Prérequis pour toutes les fonctionnalités sécurisées |
| 2 | UC02 | Gérer les conteneurs | Données de base essentielles au fonctionnement |
| 3 | UC03 | Créer une tournée manuelle | Fonctionnalité cœur du système |
| 4 | UC04 | Créer une tournée optimisée | Valeur ajoutée principale du système |
| 5 | UC11 | Consulter les tournées assignées | Essentiel pour l'exécution des collectes |
| 6 | UC12 | Visualiser l'itinéraire | Navigation nécessaire pour les chauffeurs |
| 7 | UC15 | Signaler un problème conteneur | Point d'entrée citoyen principal |

### Priorité MOYENNE (Important - Phase 2)

| Rang | UC | Nom | Justification |
|------|-----|-----|---------------|
| 8 | UC05 | Gérer les véhicules | Gestion de la flotte |
| 9 | UC06 | Gérer les employés | Gestion du personnel |
| 10 | UC07 | Consulter le tableau de bord | Supervision des opérations |
| 11 | UC08 | Traiter les signalements | Réactivité aux demandes |
| 12 | UC13 | Signaler un problème (employé) | Retour terrain important |
| 13 | UC16 | Demander un nouveau conteneur | Service citoyen complet |

### Priorité BASSE (Optionnel - Phase 3)

| Rang | UC | Nom | Justification |
|------|-----|-----|---------------|
| 14 | UC09 | Gérer les paramètres | Configuration avancée |
| 15 | UC10 | Exporter/Importer des données | Fonctionnalité administrative |
| 16 | UC14 | Consulter l'historique | Analyse après coup |
| 17 | UC17 | Consulter les conteneurs proches | Information complémentaire |
| 18 | UC18 | Accéder à la communauté | Contenu informatif |

---

## 2.3 Matrice de Priorisation

```
              Impact Métier
              Faible    Moyen    Élevé
            ┌─────────┬─────────┬─────────┐
    Faible  │ UC17,18 │ UC14    │ UC09,10 │
Risque      ├─────────┼─────────┼─────────┤
Technique   │ UC13,16 │ UC05,06 │ UC07,08 │
    Moyen   ├─────────┼─────────┼─────────┤
            │         │ UC15    │ UC11,12 │
    Élevé   ├─────────┼─────────┼─────────┤
            │         │         │UC01-04  │
            └─────────┴─────────┴─────────┘
```

## 2.4 Cas d'Utilisation Sélectionnés pour Spécification Détaillée

Selon les recommandations UP, les cas d'utilisation suivants seront détaillés textuellement :

1. **UC01 : S'authentifier** - Prérequis fondamental
2. **UC02 : Gérer les conteneurs** - Représentatif des opérations CRUD
3. **UC03 : Créer une tournée manuelle** - Processus métier central

---

*Fin de la section Ordre de Priorités*
