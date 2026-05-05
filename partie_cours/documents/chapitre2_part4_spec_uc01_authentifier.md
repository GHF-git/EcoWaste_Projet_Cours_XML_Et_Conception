# Chapitre 2 - Partie 4 : Spécification du Cas d'Utilisation UC01

---

# UC01 : S'authentifier

---

## 1. Résumé

Le cas d'utilisation **S'authentifier** permet aux utilisateurs du système EcoWaste Manager de s'identifier afin d'accéder à leur portail dédié. Selon le rôle de l'utilisateur (Gestionnaire, Chauffeur ou Citoyen), le système redirige automatiquement vers l'interface appropriée. Ce cas d'utilisation est un prérequis pour toutes les fonctionnalités nécessitant une authentification.

---

## 2. Acteurs

| Type | Acteur | Description |
|------|--------|-------------|
| **Principal** | Gestionnaire (Manager) | Responsable municipal accédant à l'interface d'administration |
| **Principal** | Chauffeur (Driver) | Employé accédant à l'interface opérationnelle |
| **Principal** | Citoyen (Citizen) | Habitant accédant au portail public (optionnel) |
| **Secondaire** | Système d'authentification | Composant interne vérifiant les credentials |

---

## 3. Pré-conditions

| ID | Pré-condition | Description |
|----|---------------|-------------|
| PRE-01 | Système accessible | L'application web EcoWaste Manager est opérationnelle et accessible via navigateur |
| PRE-02 | Identifiants existants | L'utilisateur possède un compte avec identifiant et mot de passe valides |
| PRE-03 | Connexion réseau | L'utilisateur dispose d'une connexion internet active |

---

## 4. Post-conditions

### 4.1 En cas de succès

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-S01 | Session créée | Une session utilisateur est créée et maintenue |
| POST-S02 | Rôle identifié | Le système a déterminé le rôle de l'utilisateur |
| POST-S03 | Redirection effectuée | L'utilisateur est redirigé vers son portail dédié |
| POST-S04 | Accès autorisé | L'utilisateur peut accéder aux fonctionnalités selon son rôle |

### 4.2 En cas d'échec

| ID | Post-condition | Description |
|----|----------------|-------------|
| POST-E01 | Pas de session | Aucune session n'est créée |
| POST-E02 | Message affiché | Un message d'erreur explicite est présenté |
| POST-E03 | Formulaire accessible | Le formulaire reste accessible pour nouvelle tentative |

---

## 5. Scénario Nominal (Flot Principal)

Le scénario nominal décrit le déroulement classique d'une authentification réussie.

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 1 | Utilisateur | Accède à l'URL de l'application EcoWaste Manager |
| 2 | Système | Affiche la page d'accueil (Landing Page) |
| 3 | Utilisateur | Clique sur le bouton "Se connecter" |
| 4 | Système | Affiche le formulaire de connexion avec les champs : <br/>- Identifiant (email ou username) <br/>- Mot de passe |
| 5 | Utilisateur | Saisit son identifiant |
| 6 | Utilisateur | Saisit son mot de passe |
| 7 | Utilisateur | Clique sur le bouton "Se connecter" |
| 8 | Système | Valide le format des champs (non vide) |
| 9 | Système | Envoie une requête d'authentification au backend |
| 10 | Système | Vérifie les identifiants dans la base de données (XML) |
| 11 | Système | Identifie le rôle de l'utilisateur (MANAGER, DRIVER, CITIZEN) |
| 12 | Système | Crée une session utilisateur |
| 13 | Système | Redirige vers le portail correspondant : <br/>- MANAGER → `/dashboard` <br/>- DRIVER → `/driver-dashboard` <br/>- CITIZEN → `/citizen-portal` |
| 14 | Système | Affiche le portail avec les fonctionnalités disponibles |

---

## 6. Scénarios Alternatifs

### A1 : Identifiants incorrects (à l'étape 10)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 10a | Système | Détecte que les identifiants ne correspondent à aucun utilisateur |
| 10b | Système | Affiche le message d'erreur : "Identifiants incorrects" |
| 10c | Système | Efface le champ mot de passe |
| 10d | - | Retour à l'étape 5 du scénario nominal |

### A2 : Compte désactivé (à l'étape 10)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 10a | Système | Détecte que le compte existe mais est en statut OFF_DUTY |
| 10b | Système | Affiche le message : "Votre compte est actuellement désactivé" |
| 10c | - | Fin du cas d'utilisation |

### A3 : Champs vides (à l'étape 8)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 8a | Système | Détecte qu'un ou plusieurs champs obligatoires sont vides |
| 8b | Système | Affiche un message d'erreur sous les champs concernés |
| 8c | - | Retour à l'étape 5 du scénario nominal |

### A4 : Accès citoyen sans authentification (à l'étape 3)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 3a | Utilisateur | Clique sur "Portail Citoyen" au lieu de "Se connecter" |
| 3b | Système | Redirige directement vers `/citizen-portal` sans authentification |
| 3c | - | Fin du cas d'utilisation (accès public) |

---

## 7. Scénarios d'Exception

### E1 : Serveur backend inaccessible (à l'étape 9)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 9a | Système | Impossible d'établir la connexion avec le serveur backend |
| 9b | Système | Affiche le message : "Service temporairement indisponible. Veuillez réessayer." |
| 9c | Système | Journalise l'erreur technique |
| 9d | - | Fin du cas d'utilisation |

### E2 : Base de données XML corrompue (à l'étape 10)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 10a | Système | Erreur lors du parsing du fichier employees.xml |
| 10b | Système | Affiche le message : "Erreur technique. Contactez l'administrateur." |
| 10c | Système | Journalise l'erreur avec stacktrace |
| 10d | - | Fin du cas d'utilisation |

### E3 : Timeout réseau (à l'étape 9)

| Étape | Acteur | Action |
|:-----:|--------|--------|
| 9a | Système | Délai d'attente dépassé (> 10 secondes) |
| 9b | Système | Affiche le message : "Le serveur met trop de temps à répondre." |
| 9c | - | Retour à l'étape 4 du scénario nominal |

---

## 8. Exigences Non Fonctionnelles

### 8.1 Performance

| ID | Exigence | Valeur cible |
|----|----------|--------------|
| ENF-P01 | Temps de réponse authentification | < 2 secondes |
| ENF-P02 | Temps de chargement page login | < 1 seconde |
| ENF-P03 | Capacité simultanée | 50 utilisateurs minimum |

### 8.2 Sécurité

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-S01 | Hashage mots de passe | BCrypt recommandé (production) |
| ENF-S02 | Protection HTTPS | Chiffrement des communications (production) |
| ENF-S03 | Protection CSRF | Token anti-CSRF sur le formulaire |
| ENF-S04 | Limite de tentatives | Blocage après 5 échecs consécutifs (recommandé) |

### 8.3 Disponibilité

| ID | Exigence | Valeur cible |
|----|----------|--------------|
| ENF-D01 | Disponibilité du service | 99% (hors maintenance planifiée) |
| ENF-D02 | Délai de maintenance | Notification 24h avant |

### 8.4 Ergonomie

| ID | Exigence | Description |
|----|----------|-------------|
| ENF-E01 | Responsive design | Formulaire adapté mobile/tablette/desktop |
| ENF-E02 | Accessibilité | Labels associés aux champs de formulaire |
| ENF-E03 | Feedback visuel | Indicateur de chargement pendant authentification |

---

## 9. Règles Métier

| ID | Règle | Description |
|----|-------|-------------|
| RG01 | Droits Gestionnaire | Un gestionnaire authentifié a accès à toutes les fonctionnalités du système (dashboard, CRUD, routes, simulation) |
| RG02 | Droits Chauffeur | Un chauffeur authentifié ne voit que ses tournées assignées et son historique personnel |
| RG03 | Droits Citoyen | Un citoyen accède uniquement au portail public (carte, signalements) |
| RG04 | Session unique | Un utilisateur ne peut avoir qu'une session active à la fois (recommandé) |
| RG05 | Expiration session | La session expire après 30 minutes d'inactivité (configurable) |

---

## 10. Points d'Extension

Le cas d'utilisation UC01 est un **prérequis** pour les cas d'utilisation suivants :

### Pour le Gestionnaire (MANAGER)

| UC | Extension | Description |
|----|-----------|-------------|
| UC02 | Consulter tableau de bord | Redirection automatique après authentification |
| UC03-05 | Gestion ressources | Accès aux CRUD conteneurs, véhicules, employés |
| UC06-08 | Gestion routes | Accès aux fonctionnalités de tournées |
| UC15 | Simulation | Accès aux contrôles de simulation temporelle |

### Pour le Chauffeur (DRIVER)

| UC | Extension | Description |
|----|-----------|-------------|
| UC17 | Consulter tournées assignées | Redirection automatique après authentification |
| UC18 | Suivre progression | Accès à la vue temps réel de la route |
| UC19 | Consulter historique | Accès à l'historique personnel |

### Pour le Citoyen (CITIZEN)

| UC | Extension | Description |
|----|-----------|-------------|
| UC20 | Consulter carte | Accessible sans authentification (portail public) |
| UC21-24 | Signalements | Accessible sans authentification obligatoire |

---

## 11. Maquette de l'Interface

```
┌────────────────────────────────────────────────────────────────┐
│                         ECOWASTE MANAGER                        │
│                                                                 │
│   ┌──────────────────────────────────────────────────────────┐ │
│   │                                                          │ │
│   │                      🔐 CONNEXION                        │ │
│   │                                                          │ │
│   │   ┌──────────────────────────────────────────────────┐  │ │
│   │   │ Identifiant                                       │  │ │
│   │   │ ┌──────────────────────────────────────────────┐ │  │ │
│   │   │ │ admin@ecowaste.fr                            │ │  │ │
│   │   │ └──────────────────────────────────────────────┘ │  │ │
│   │   └──────────────────────────────────────────────────┘  │ │
│   │                                                          │ │
│   │   ┌──────────────────────────────────────────────────┐  │ │
│   │   │ Mot de passe                                      │  │ │
│   │   │ ┌──────────────────────────────────────────────┐ │  │ │
│   │   │ │ ••••••••                                     │ │  │ │
│   │   │ └──────────────────────────────────────────────┘ │  │ │
│   │   └──────────────────────────────────────────────────┘  │ │
│   │                                                          │ │
│   │   ┌──────────────────────────────────────────────────┐  │ │
│   │   │              SE CONNECTER                         │  │ │
│   │   └──────────────────────────────────────────────────┘  │ │
│   │                                                          │ │
│   │   ─────────────── OU ───────────────                    │ │
│   │                                                          │ │
│   │   ┌──────────────────────────────────────────────────┐  │ │
│   │   │         ACCÉDER AU PORTAIL CITOYEN               │  │ │
│   │   └──────────────────────────────────────────────────┘  │ │
│   │                                                          │ │
│   └──────────────────────────────────────────────────────────┘ │
│                                                                 │
└────────────────────────────────────────────────────────────────┘
```

---

## 12. Diagramme de Séquence

Le diagramme de séquence correspondant à ce cas d'utilisation sera créé dans le fichier `chapitre2_diag03_seq_uc01_authentifier.puml`.

---

## 13. Traçabilité

### Vers les besoins fonctionnels

| Besoin | Description | Couverture |
|--------|-------------|:----------:|
| BF-M01 | Authentification gestionnaire | ✓ |
| BF-D01 | Authentification chauffeur | ✓ |

### Vers l'architecture

| Composant | Rôle |
|-----------|------|
| `LoginPage.tsx` | Formulaire de connexion (Frontend) |
| `AuthController.java` | Endpoint `/api/auth/login` (Backend) - si implémenté |
| `EmployeeRepository.java` | Vérification credentials dans employees.xml |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Spécification Use Case*
