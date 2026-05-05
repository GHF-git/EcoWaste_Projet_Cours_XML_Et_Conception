# Chapitre 2 : Spécification Textuelle - UC01 : S'authentifier

## Informations Générales

| Élément | Description |
|---------|-------------|
| **Identifiant** | UC01 |
| **Nom** | S'authentifier |
| **Acteurs** | Administrateur, Chauffeur |
| **Priorité** | Haute |
| **Pré-conditions** | L'utilisateur dispose d'un compte valide |
| **Post-conditions** | L'utilisateur est connecté et accède à son espace |

---

## Description

Ce cas d'utilisation permet à un utilisateur (Administrateur ou Chauffeur) de s'authentifier auprès du système EcoWaste Manager afin d'accéder aux fonctionnalités correspondant à son rôle.

---

## Scénario Principal (Nominal)

| Étape | Acteur | Système |
|-------|--------|---------|
| 1 | L'utilisateur accède à la page de connexion | Le système affiche le formulaire d'authentification |
| 2 | L'utilisateur saisit son identifiant (username pour Admin, email pour Chauffeur) | - |
| 3 | L'utilisateur saisit son mot de passe | - |
| 4 | L'utilisateur clique sur "Se connecter" | Le système vérifie les identifiants |
| 5 | - | Le système authentifie l'utilisateur |
| 6 | - | Le système redirige vers le tableau de bord approprié |

---

## Scénarios Alternatifs

### Alternative 3a : Champs incomplets
| Étape | Description |
|-------|-------------|
| 3a.1 | L'utilisateur n'a pas rempli tous les champs obligatoires |
| 3a.2 | Le système affiche un message d'erreur indiquant les champs manquants |
| 3a.3 | Retour à l'étape 2 |

### Alternative 5a : Identifiants incorrects
| Étape | Description |
|-------|-------------|
| 5a.1 | Les identifiants ne correspondent à aucun compte |
| 5a.2 | Le système affiche "Identifiants invalides" |
| 5a.3 | Retour à l'étape 2 |

### Alternative 5b : Compte administrateur
| Étape | Description |
|-------|-------------|
| 5b.1 | L'utilisateur est identifié comme Administrateur |
| 5b.2 | Le système stocke la municipalité associée |
| 5b.3 | Redirection vers le Dashboard Administrateur |

### Alternative 5c : Compte chauffeur
| Étape | Description |
|-------|-------------|
| 5c.1 | L'utilisateur est identifié comme Chauffeur (Employee) |
| 5c.2 | Le système vérifie le rôle (DRIVER ou COLLECTOR) |
| 5c.3 | Redirection vers le Dashboard Chauffeur |

---

## Règles de Gestion

| ID | Règle |
|----|-------|
| RG01 | Le mot de passe doit contenir au minimum 4 caractères |
| RG02 | Après 3 tentatives échouées, un délai de 30 secondes est imposé |
| RG03 | La session expire après 24 heures d'inactivité |
| RG04 | L'administrateur accède uniquement aux données de sa municipalité |

---

## Maquette IHM

```
┌─────────────────────────────────────────────────────┐
│                   EcoWaste Manager                   │
│                                                      │
│  ┌───────────────────────────────────────────────┐  │
│  │                  CONNEXION                     │  │
│  │                                                │  │
│  │  Identifiant :                                │  │
│  │  ┌──────────────────────────────────────────┐ │  │
│  │  │                                          │ │  │
│  │  └──────────────────────────────────────────┘ │  │
│  │                                                │  │
│  │  Mot de passe :                               │  │
│  │  ┌──────────────────────────────────────────┐ │  │
│  │  │ ********                                 │ │  │
│  │  └──────────────────────────────────────────┘ │  │
│  │                                                │  │
│  │  ┌────────────────────────────────────────┐   │  │
│  │  │           SE CONNECTER                 │   │  │
│  │  └────────────────────────────────────────┘   │  │
│  │                                                │  │
│  └───────────────────────────────────────────────┘  │
│                                                      │
│  Portail Citoyen | À propos                         │
└─────────────────────────────────────────────────────┘
```

---

*Fin de la spécification UC01*
