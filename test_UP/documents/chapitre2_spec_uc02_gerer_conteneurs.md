# Chapitre 2 : Spécification Textuelle - UC02 : Gérer les Conteneurs

## Informations Générales

| Élément | Description |
|---------|-------------|
| **Identifiant** | UC02 |
| **Nom** | Gérer les conteneurs |
| **Acteur Principal** | Administrateur |
| **Priorité** | Haute |
| **Pré-conditions** | L'administrateur est authentifié |
| **Post-conditions** | Les modifications sont persistées dans le fichier XML |

---

## Description

Ce cas d'utilisation permet à l'administrateur de gérer le parc de conteneurs à déchets de sa municipalité. Il inclut les opérations de création, consultation, modification et suppression (CRUD).

---

## Scénario Principal : Consulter la liste des conteneurs

| Étape | Acteur | Système |
|-------|--------|---------|
| 1 | L'administrateur accède à la page "Conteneurs" | Le système récupère les conteneurs de la municipalité |
| 2 | - | Le système affiche la liste avec : ID, Type, Localisation, Capacité, Niveau de remplissage |
| 3 | L'administrateur peut filtrer/trier la liste | Le système actualise l'affichage |

---

## Scénario Alternatif A : Créer un nouveau conteneur

| Étape | Acteur | Système |
|-------|--------|---------|
| A1 | L'administrateur clique sur "Ajouter" | Le système affiche le formulaire de création |
| A2 | L'administrateur sélectionne le type (ORGANIC, PLASTIC, GLASS, GENERAL) | - |
| A3 | L'administrateur sélectionne l'emplacement sur la carte | Le système enregistre latitude/longitude |
| A4 | L'administrateur définit le taux de remplissage (L/heure) | - |
| A5 | L'administrateur clique sur "Créer" | Le système valide les données |
| A6 | - | Le système génère un ID unique et sauvegarde |
| A7 | - | Le système affiche le conteneur dans la liste |

---

## Scénario Alternatif B : Modifier un conteneur

| Étape | Acteur | Système |
|-------|--------|---------|
| B1 | L'administrateur clique sur l'icône "Modifier" d'un conteneur | Le système affiche le formulaire pré-rempli |
| B2 | L'administrateur modifie les champs souhaités | - |
| B3 | L'administrateur clique sur "Mettre à jour" | Le système valide et sauvegarde |
| B4 | - | Le système actualise l'affichage |

---

## Scénario Alternatif C : Supprimer un conteneur

| Étape | Acteur | Système |
|-------|--------|---------|
| C1 | L'administrateur clique sur l'icône "Supprimer" | Le système affiche une modale de confirmation |
| C2 | L'administrateur confirme la suppression | Le système vérifie les dépendances |
| C3 | - | Le système supprime le conteneur du fichier XML |
| C4 | - | Le système actualise la liste |

### Exception C2a : Conteneur utilisé dans une tournée active
| Étape | Description |
|-------|-------------|
| C2a.1 | Le conteneur est assigné à une tournée ACTIVE ou SCHEDULED |
| C2a.2 | Le système affiche un message d'erreur |
| C2a.3 | La suppression est annulée |

---

## Attributs du Conteneur (WasteContainer)

| Attribut | Type | Description |
|----------|------|-------------|
| id | String | Identifiant unique (UUID) |
| latitude | double | Coordonnée GPS |
| longitude | double | Coordonnée GPS |
| type | WasteType | ORGANIC, PLASTIC, GLASS, GENERAL |
| fillLevel | double | Niveau de remplissage (0-100%) |
| fillRate | double | Taux de remplissage (L/heure) |
| capacity | double | Capacité totale (Litres) |
| lastCollection | String | Date/heure dernière collecte |
| municipality | String | Municipalité d'appartenance |

---

## Règles de Gestion

| ID | Règle |
|----|-------|
| RG01 | La capacité standard d'un conteneur est de 300 litres |
| RG02 | Un conteneur ne peut être supprimé s'il est dans une tournée active |
| RG03 | Le niveau de remplissage ne peut pas dépasser 100% |
| RG04 | Les coordonnées doivent être dans le rayon de la municipalité |

---

## Maquette IHM

```
┌─────────────────────────────────────────────────────────────────────┐
│  GESTION DES CONTENEURS                    [+ Ajouter] [Exporter]  │
├─────────────────────────────────────────────────────────────────────┤
│  ☑ Tout sélectionner                                                │
├──────┬──────────┬─────────────────┬──────────┬───────────┬─────────┤
│  ☐   │   ID     │   Type          │ Capacité │ Niveau    │ Actions │
├──────┼──────────┼─────────────────┼──────────┼───────────┼─────────┤
│  ☐   │ C-415f   │ 🟢 GLASS       │  300 L   │ ████░ 85% │ ✏️ 🗑️   │
│  ☐   │ C-8a2b   │ 🟡 PLASTIC     │  300 L   │ ██░░░ 42% │ ✏️ 🗑️   │
│  ☐   │ C-1c3d   │ 🟤 ORGANIC     │  300 L   │ █░░░░ 23% │ ✏️ 🗑️   │
└──────┴──────────┴─────────────────┴──────────┴───────────┴─────────┘
```

---

*Fin de la spécification UC02*
