# Chapitre 3 - Partie 6 : Analyse UC01 - Collaboration des Objets

---

# UC01 : S'authentifier - Analyse Détaillée

---

## 1. Objectif de l'Analyse

L'objectif de cette analyse est d'**identifier les objets** (classes d'analyse) participant à la réalisation du cas d'utilisation UC01 "S'authentifier" et de **décrire leurs interactions** selon le modèle BCE (Boundary-Control-Entity).

### Contexte

| Aspect | Description |
|--------|-------------|
| **Cas d'utilisation** | UC01 - S'authentifier |
| **Acteurs** | Gestionnaire, Employé (Chauffeur), Citoyen |
| **Priorité** | HAUTE (Critique - Pré-condition de tous les autres UC) |
| **Complexité** | Moyenne |

---

## 2. Classes Participantes

### 2.1 Classes Frontière (Boundary)

#### InterfaceConnexion

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<boundary>>` |
| **Rôle** | Afficher le formulaire de connexion, capturer les saisies utilisateur |
| **Implémentation** | `LoginPage.tsx` (React) |

**Responsabilités** :

| Responsabilité | Description |
|----------------|-------------|
| Afficher formulaire | Présenter les champs username et password |
| Valider format | Vérifier que les champs ne sont pas vides |
| Transmettre credentials | Envoyer les données au contrôleur |
| Afficher erreurs | Afficher les messages d'échec d'authentification |
| Rediriger | Naviguer vers le portail approprié selon le rôle |

**Attributs UI** :

| Attribut | Type | Description |
|----------|------|-------------|
| `username` | String | Valeur saisie dans le champ identifiant |
| `password` | String | Valeur saisie dans le champ mot de passe |
| `errorMessage` | String | Message d'erreur à afficher |
| `isLoading` | boolean | Indicateur de traitement en cours |

---

### 2.2 Classes Contrôle (Control)

#### GestionnaireAuthentification

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<control>>` |
| **Rôle** | Orchestrer le processus complet d'authentification |
| **Implémentation** | Logique dans `LoginPage.tsx` (simplifiée pour démo) |

**Responsabilités** :

| Responsabilité | Description |
|----------------|-------------|
| Recevoir credentials | Obtenir username/password depuis l'interface |
| Valider credentials | Déléguer la validation au ValidateurCredentials |
| Identifier rôle | Déterminer le rôle de l'utilisateur authentifié |
| Créer session | Stocker les informations de session |
| Notifier résultat | Informer l'interface du succès ou de l'échec |

**Opérations** :

| Opération | Signature | Description |
|-----------|-----------|-------------|
| `authentifier` | `(username: String, password: String) → AuthResult` | Point d'entrée principal |
| `identifierRole` | `(username: String) → String` | Déterminer le rôle |
| `creerSession` | `(userId: String, role: String) → Session` | Créer une session |

---

#### ValidateurCredentials

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<control>>` |
| **Rôle** | Vérifier la correspondance username/password |
| **Implémentation** | Logique simplifiée avec credentials hardcodés |

**Responsabilités** :

| Responsabilité | Description |
|----------------|-------------|
| Charger utilisateurs | Accéder aux données des employés |
| Comparer credentials | Vérifier correspondance username/password |
| Retourner validation | Retourner succès ou échec avec raison |

**Opérations** :

| Opération | Signature | Description |
|-----------|-----------|-------------|
| `valider` | `(username: String, password: String) → boolean` | Vérifier credentials |
| `getEmployee` | `(username: String) → Employee` | Récupérer les données utilisateur |

---

### 2.3 Classes Entité (Entity)

#### Employee

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<entity>>` |
| **Rôle** | Représenter un employé/chauffeur dans le système |
| **Persistance** | `employees.xml` via JAXB |

**Attributs utilisés pour l'authentification** :

| Attribut | Type | Utilisation |
|----------|------|-------------|
| `id` | String | Identifiant unique |
| `name` | String | Sert de username |
| `password` | String | Mot de passe (en clair pour démo) |
| `role` | EmployeeRole | Rôle (MANAGER, DRIVER, COLLECTOR) |
| `status` | EmployeeStatus | Statut (AVAILABLE, BUSY, OFF_DUTY) |
| `municipality` | String | Municipalité d'attache |

---

#### Session

| Aspect | Description |
|--------|-------------|
| **Stéréotype** | `<<entity>>` (conceptuel) |
| **Rôle** | Représenter une session utilisateur active |
| **Persistance** | localStorage (navigateur) |

**Attributs** :

| Attribut | Type | Description |
|----------|------|-------------|
| `userId` | String | Identifiant de l'utilisateur |
| `role` | String | Rôle (manager, driver, citizen) |
| `timestamp` | DateTime | Heure de création de la session |
| `municipality` | String | Municipalité sélectionnée (si applicable) |
| `driverId` | String | ID employé si rôle = driver |

---

## 3. Scénario Nominal - Séquence d'Interactions

### Diagramme de Flux

```
┌─────────────┐     ┌───────────────────┐     ┌─────────────────────────┐     ┌────────────────────┐     ┌──────────┐
│   Acteur    │     │ InterfaceConnexion│     │GestionnaireAuthentif.   │     │ValidateurCredentials│     │ Employee │
│(Gestionnaire)│    │   <<boundary>>    │     │     <<control>>         │     │    <<control>>      │     │<<entity>>│
└──────┬──────┘     └─────────┬─────────┘     └───────────┬─────────────┘     └──────────┬─────────┘     └────┬─────┘
       │                      │                           │                              │                     │
       │  1: accède /login    │                           │                              │                     │
       │─────────────────────►│                           │                              │                     │
       │                      │                           │                              │                     │
       │  2: afficherFormulaire()                         │                              │                     │
       │◄─────────────────────│                           │                              │                     │
       │                      │                           │                              │                     │
       │  3: saisit credentials                           │                              │                     │
       │─────────────────────►│                           │                              │                     │
       │     (manager/admin)  │                           │                              │                     │
       │                      │                           │                              │                     │
       │  4: clique "Se connecter"                        │                              │                     │
       │─────────────────────►│                           │                              │                     │
       │                      │                           │                              │                     │
       │                      │ 5: validerFormat()        │                              │                     │
       │                      │──────────┐                │                              │                     │
       │                      │◄─────────┘                │                              │                     │
       │                      │                           │                              │                     │
       │                      │ 6: authentifier(username, password)                      │                     │
       │                      │──────────────────────────►│                              │                     │
       │                      │                           │                              │                     │
       │                      │                           │ 7: valider(username, password)                     │
       │                      │                           │─────────────────────────────►│                     │
       │                      │                           │                              │                     │
       │                      │                           │                              │ 8: getByName()      │
       │                      │                           │                              │────────────────────►│
       │                      │                           │                              │                     │
       │                      │                           │                              │ 9: employee         │
       │                      │                           │                              │◄────────────────────│
       │                      │                           │                              │                     │
       │                      │                           │                              │ 10: comparePassword()
       │                      │                           │                              │───────┐             │
       │                      │                           │                              │◄──────┘             │
       │                      │                           │                              │                     │
       │                      │                           │ 11: true                     │                     │
       │                      │                           │◄─────────────────────────────│                     │
       │                      │                           │                              │                     │
       │                      │                           │ 12: identifierRole("manager")│                     │
       │                      │                           │───────┐                      │                     │
       │                      │                           │◄──────┘                      │                     │
       │                      │                           │ → "manager"                  │                     │
       │                      │                           │                              │                     │
       │                      │                           │ 13: creerSession("manager", "manager")             │
       │                      │                           │───────┐                      │                     │
       │                      │                           │◄──────┘                      │                     │
       │                      │                           │                              │                     │
       │                      │                           │ 14: localStorage.setItem()   │                     │
       │                      │                           │───────┐                      │                     │
       │                      │                           │◄──────┘                      │                     │
       │                      │                           │                              │                     │
       │                      │ 15: AuthResult(success, role="manager")                  │                     │
       │                      │◄──────────────────────────│                              │                     │
       │                      │                           │                              │                     │
       │                      │ 16: navigate("/manager/dashboard")                       │                     │
       │                      │───────┐                   │                              │                     │
       │                      │◄──────┘                   │                              │                     │
       │                      │                           │                              │                     │
       │  17: Dashboard affiché                           │                              │                     │
       │◄─────────────────────│                           │                              │                     │
       │                      │                           │                              │                     │
```

### Description Détaillée des Étapes

#### Phase 1 : Affichage du Formulaire

| Étape | Acteur | Action | Résultat |
|:-----:|--------|--------|----------|
| 1 | Utilisateur | Accède à l'URL `/login` | Requête HTTP |
| 2 | Système | Crée instance de InterfaceConnexion | Formulaire affiché |
| 3 | Système | Affiche formulaire (username, password, bouton) | UI prête |

#### Phase 2 : Saisie des Credentials

| Étape | Acteur | Action | Données |
|:-----:|--------|--------|---------|
| 4 | Utilisateur | Saisit username | `"manager"` |
| 5 | Utilisateur | Saisit password | `"admin"` |
| 6 | Utilisateur | Clique "Se connecter" | Événement submit |
| 7 | InterfaceConnexion | Valide format entrées | Champs non vides ✓ |

#### Phase 3 : Transmission au Contrôleur

| Étape | Émetteur | Message | Récepteur |
|:-----:|----------|---------|-----------|
| 8 | InterfaceConnexion | `authentifier("manager", "admin")` | GestionnaireAuthentification |

#### Phase 4 : Validation des Credentials

| Étape | Émetteur | Message | Récepteur | Résultat |
|:-----:|----------|---------|-----------|----------|
| 9 | GestionnaireAuthentification | `valider("manager", "admin")` | ValidateurCredentials | Délégation |
| 10 | ValidateurCredentials | Charge liste Employee | EmployeeRepository | Liste employés |
| 11 | ValidateurCredentials | Recherche `name = "manager"` | Mémoire | Employee trouvé |
| 12 | ValidateurCredentials | Vérifie `password = "admin"` | Comparaison | Match ✓ |
| 13 | ValidateurCredentials | Retourne `true` | GestionnaireAuthentification | Validation OK |

#### Phase 5 : Identification du Rôle

| Étape | Acteur | Action | Résultat |
|:-----:|--------|--------|----------|
| 14 | GestionnaireAuthentification | Identifie rôle de "manager" | `role = "manager"` |

> **Note** : Mapping des rôles :
> - `"manager"` → rôle `"manager"` (MANAGER)
> - Employés avec role=DRIVER → rôle `"driver"`
> - `"citizen"` → rôle `"citizen"` (CITIZEN)

#### Phase 6 : Création de Session

| Étape | Acteur | Action | Données stockées |
|:-----:|--------|--------|------------------|
| 15 | GestionnaireAuthentification | Crée Session | `{userId: "manager", role: "manager", timestamp: now()}` |
| 16 | GestionnaireAuthentification | Stocke en localStorage | `role`, `driverId` (si applicable) |

#### Phase 7 : Notification et Redirection

| Étape | Émetteur | Message | Récepteur | Résultat |
|:-----:|----------|---------|-----------|----------|
| 17 | GestionnaireAuthentification | `AuthResult(success, role="manager")` | InterfaceConnexion | Succès notifié |
| 18 | InterfaceConnexion | `navigate("/manager/dashboard")` | React Router | Redirection |
| 19 | Système | Affiche Dashboard | Utilisateur | UC01 terminé |

---

## 4. Scénarios Alternatifs

### A1 : Credentials Invalides

```
Précondition : Étape 11 - ValidateurCredentials ne trouve pas de correspondance

Étapes alternatives :
11a. ValidateurCredentials : Aucun Employee avec name="invalid" 
     OU password ne correspond pas
11b. ValidateurCredentials : Retourne false
15a. GestionnaireAuthentification : Crée AuthResult(failure, "Identifiants incorrects")
16a. InterfaceConnexion : Affiche errorMessage
17a. InterfaceConnexion : Reste sur /login (pas de redirection)
→ Retour à étape 3 (utilisateur peut ressaisir)
```

| Étape Alt | Action | Résultat |
|-----------|--------|----------|
| 11a | Vérification échoue | Employee non trouvé ou password incorrect |
| 11b | Retourne `false` | Échec validation |
| 15a | AuthResult(failure) | Message d'erreur |
| 16a | Affiche erreur | "Identifiants incorrects" |
| 17a | Pas de redirection | Formulaire réaffiché |

---

### A2 : Compte Désactivé

```
Précondition : Étape 11 - Employee trouvé mais status = "OFF_DUTY" ou "BLOCKED"

Étapes alternatives :
11a. ValidateurCredentials : Trouve Employee avec name="driver1"
11b. ValidateurCredentials : Vérifie status = "OFF_DUTY"
11c. ValidateurCredentials : Retourne false avec raison "Compte désactivé"
15a. GestionnaireAuthentification : AuthResult(failure, "Compte désactivé")
16a. InterfaceConnexion : Affiche "Votre compte est désactivé"
→ Retour à étape 3
```

---

### A3 : Connexion Chauffeur

```
Précondition : Étape 4 - username = "driver1", password = "driver"

Étapes spécifiques :
...
14a. GestionnaireAuthentification : Identifie role = "DRIVER" depuis Employee.role
14b. GestionnaireAuthentification : Récupère driverId = Employee.id
15a. Session avec : role="driver", driverId="emp-uuid-123"
18a. InterfaceConnexion : navigate("/driver") au lieu de /manager/dashboard
```

---

### A4 : Connexion Citoyen

```
Précondition : Étape 4 - username = "citizen", password = "citizen"

Étapes spécifiques :
...
14a. GestionnaireAuthentification : Identifie role = "citizen" (hardcodé)
15a. Session avec : role="citizen" (pas de driverId)
18a. InterfaceConnexion : navigate("/citizen")
```

---

## 5. Responsabilités par Classe

### Tableau Récapitulatif

| Classe | Responsabilités |
|--------|-----------------|
| **InterfaceConnexion** | • Afficher formulaire de connexion<br>• Capturer saisies utilisateur<br>• Valider format entrées (non vide)<br>• Transmettre credentials au contrôleur<br>• Afficher messages d'erreur<br>• Rediriger selon le rôle |
| **GestionnaireAuthentification** | • Orchestrer le processus d'authentification<br>• Déléguer validation au ValidateurCredentials<br>• Identifier le rôle utilisateur<br>• Créer et stocker la session<br>• Retourner le résultat à l'interface |
| **ValidateurCredentials** | • Charger les utilisateurs depuis le repository<br>• Comparer les credentials fournis<br>• Vérifier le statut du compte<br>• Retourner validation (succès/échec) |
| **Employee** | • Stocker les credentials (name, password)<br>• Fournir le rôle utilisateur<br>• Fournir le statut du compte |
| **Session** | • Représenter la session active<br>• Stocker l'identité et le rôle<br>• Persister dans localStorage |

---

## 6. Notes d'Implémentation

### 6.1 Frontend (React)

**Fichier** : `LoginPage.tsx`

```typescript
// Simplifié pour démonstration
const handleLogin = () => {
  // Credentials hardcodés pour démo
  if (username === 'manager' && password === 'admin') {
    localStorage.setItem('role', 'manager');
    navigate('/manager/dashboard');
  } else if (username === 'citizen' && password === 'citizen') {
    localStorage.setItem('role', 'citizen');
    navigate('/citizen');
  } else {
    // Vérifier si c'est un employé
    checkEmployeeCredentials(username, password);
  }
};
```

### 6.2 Backend (Spring Boot)

> **Note** : Dans cette version de démonstration académique, il n'y a pas de véritable endpoint d'authentification. La validation se fait côté frontend.

**En production, on aurait** :

```java
@RestController
@RequestMapping("/api/auth")
public class AuthController {
    
    @Autowired
    private EmployeeService employeeService;
    
    @PostMapping("/login")
    public ResponseEntity<AuthResponse> login(@RequestBody LoginRequest request) {
        Employee employee = employeeService.findByNameAndPassword(
            request.getUsername(), 
            request.getPassword()
        );
        
        if (employee != null && employee.getStatus() != EmployeeStatus.OFF_DUTY) {
            String token = jwtService.generateToken(employee);
            return ResponseEntity.ok(new AuthResponse(token, employee.getRole()));
        }
        
        return ResponseEntity.status(401).body(new AuthResponse("Invalid credentials"));
    }
}
```

### 6.3 Simplifications pour Démonstration

| Aspect | Démo | Production |
|--------|------|------------|
| **Credentials** | Hardcodés | Base de données |
| **Mots de passe** | En clair | BCrypt hashés |
| **Session** | localStorage | JWT + HTTP-only cookies |
| **Validation** | Frontend uniquement | Backend + Frontend |
| **Sécurité** | Minimale | Spring Security |

---

## 7. Diagrammes Associés

| Diagramme | Fichier | Description |
|-----------|---------|-------------|
| **Séquence UC01** | `chapitre3_diag03_seq_uc01_authentifier.puml` | Diagramme de séquence système |
| **Communication** | (optionnel) | Diagramme de collaboration |
| **Classes Analyse** | `chapitre3_diag02_classes_analyse_manifestes.puml` | Inclut InterfaceConnexion, GestionnaireAuthentification |

---

## 8. Traçabilité

### Vers les Exigences

| Classe | Exigences couvertes |
|--------|---------------------|
| InterfaceConnexion | EX-REACT-01, CF05 |
| GestionnaireAuthentification | CF05, CF06, CF07 |
| ValidateurCredentials | CI-SEC-01 |
| Employee | EX-JAXB-01, CF05 |

### Vers l'Architecture

| Classe Analyse | Implémentation |
|----------------|----------------|
| InterfaceConnexion | `frontend/src/pages/LoginPage.tsx` |
| GestionnaireAuthentification | Logique dans LoginPage.tsx |
| ValidateurCredentials | Logique dans LoginPage.tsx + API |
| Employee | `backend/.../model/Employee.java` |

---

*Document rédigé dans le cadre du mini-projet EcoWaste Manager*  
*Approche Processus Unifié (UP) - Analyse UC01*
