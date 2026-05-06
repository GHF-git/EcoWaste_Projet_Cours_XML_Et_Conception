# 🌱 EcoWaste Manager

> **A Smart Urban Waste Management System**

![Java](https://img.shields.io/badge/Backend-Java_21%20%26%20Spring_Boot-green?style=flat-square)
![React](https://img.shields.io/badge/Frontend-React_19%20%26%20TypeScript-blue?style=flat-square)
![XML](https://img.shields.io/badge/Data-XML%20%26%20JAXB-orange?style=flat-square)
![License](https://img.shields.io/badge/License-Educational%20Project-brightgreen?style=flat-square)

---

## 📋 Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Technology Stack](#technology-stack)
- [Installation & Setup](#installation--setup)
  - [Backend Setup](#backend-setup)
  - [Frontend Setup](#frontend-setup)
- [Running the Application](#running-the-application)
- [User Roles & Login Credentials](#user-roles--login-credentials)
- [Core Functionalities](#core-functionalities)
- [API Endpoints](#api-endpoints)
- [Data Models](#data-models)
- [Course Documentation](#course-documentation)
- [UML Diagrams](#uml-diagrams)
- [Features Roadmap](#features-roadmap)

---

## 🎯 Overview

**EcoWaste Manager** is an intelligent waste collection management platform designed to optimize urban waste collection operations. It addresses the challenges of city waste management through:

- **Real-time Container Monitoring**: Visualize waste container fill levels across the city
- **Smart Route Optimization**: Automatically generate optimal collection routes
- **Multi-Role Architecture**: Separate portals for managers, drivers, and citizens
- **Citizen Participation**: Enable citizens to report issues and request new containers
- **CO₂ Impact Tracking**: Calculate and display environmental savings from optimized routes
- **Temporal Simulation**: Accelerate time for system demonstration and testing

### Problem Statement
Traditional waste collection systems are inefficient:
- Routes are fixed without considering actual fill levels
- Unnecessary pickups of half-empty containers
- Overflow containers not collected promptly
- High operational costs and excessive CO₂ emissions

**EcoWaste Manager** solves this through intelligent, data-driven waste collection management.

---

## ✨ Key Features

### 🏢 Manager Portal
| Feature | Description |
|---------|-------------|
| **Dashboard** | Real-time system overview with KPIs, alerts, and interactive maps |
| **Container Management** | Full CRUD operations with map visualization and fill-level monitoring |
| **Fleet Management** | Manage vehicles, track availability, and plan maintenance |
| **Employee Management** | CRUD operations for drivers and collectors with role assignment |
| **Route Automation** | Create manual routes or use AI-powered recommendations based on container fill levels |
| **Citizen Reports** | Track and manage citizen complaints and service requests |
| **Analytics** | Comprehensive statistics: collections count, CO₂ savings, resource utilization trends |
| **Data Import/Export** | Bulk import/export data via XML files |
| **System Configuration** | Customize municipality parameters and system settings |
| **Time Simulation** | Control simulation speed (1x, 2x, 5x, 60x) for demonstrations |

### 🚛 Driver Portal
| Feature | Description |
|---------|-------------|
| **Personal Dashboard** | Daily assigned routes with vehicle and team information |
| **Route Tracking** | Real-time map visualization of current route and progress |
| **Stop Management** | Sequential stops with container location and priority info |
| **Issue Reporting** | Report vehicle problems or obstacles encountered |
| **History Access** | Review past missions and personal performance statistics |

### 👥 Citizen Portal
| Feature | Description |
|---------|-------------|
| **Container Map** | Public interactive map showing all containers and fill levels |
| **Overflow Reporting** | Report full or overflowing containers |
| **Issue Reporting** | Report damaged or inaccessible containers |
| **Container Requests** | Request installation of new containers with justification |
| **Request Tracking** | View status of submitted reports and requests |
| **Community Stats** | Access public collection statistics and recycling guidelines |

---

## 🏗️ Architecture

### Multi-Layered Architecture

```
┌─────────────────────────────────────────────────────────┐
│                  Frontend (React + TypeScript)           │
│  ┌──────────────┬──────────────┬──────────────────────┐ │
│  │   Manager    │    Driver    │      Citizen         │ │
│  │    Portal    │    Portal    │      Portal          │ │
│  └──────────────┴──────────────┴──────────────────────┘ │
│                   (Vite + Tailwind CSS)                 │
└─────────────────────────────────────────────────────────┘
                          ↕ HTTP/REST API
┌─────────────────────────────────────────────────────────┐
│          Backend (Spring Boot 3.2 + Java 21)            │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Controllers (REST API Endpoints)                 │  │
│  └───────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Services (Business Logic Layer)                  │  │
│  └───────────────────────────────────────────────────┘  │
│  ┌───────────────────────────────────────────────────┐  │
│  │  Models & Data Access Layer                       │  │
│  └───────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
                          ↕ Marshalling/Unmarshalling
┌─────────────────────────────────────────────────────────┐
│         Data Layer (XML Files - JAXB)                   │
│  ├─ employees.xml                                       │
│  ├─ vehicles.xml                                        │
│  ├─ containers.xml                                      │
│  ├─ routes.xml                                          │
│  ├─ admins.xml                                          │
│  ├─ reports.xml                                         │
│  └─ municipality_settings.xml                           │
└─────────────────────────────────────────────────────────┘
```

### Key Architectural Patterns
- **REST API**: Stateless communication between frontend and backend
- **XML Persistence**: Using JAXB for data serialization and deserialization
- **Separation of Concerns**: Distinct packages for models, services, controllers
- **Multi-Portal Design**: Three independent, role-based interface views

---

## 📁 Project Structure

```
EcoWaste_Projet_Cours_XML_Et_Conception/
│
├── README.md (this file)
├── LOGIN_CREDENTIALS.md
├── ecowaste_class_diagram_complet.puml
│
├── backend/                          # Spring Boot Backend
│   ├── src/main/
│   │   ├── java/com/ecowaste/       # Java source code
│   │   └── resources/                # Configuration files
│   ├── data/                         # XML data files
│   │   ├── admins.xml
│   │   ├── employees.xml
│   │   ├── vehicles.xml
│   │   ├── containers.xml
│   │   ├── routes.xml
│   │   ├── reports.xml
│   │   └── municipality_settings.xml
│   ├── pom.xml                       # Maven configuration
│   └── target/                       # Compiled output
│
├── frontend/                         # React + Vite Frontend
│   ├── src/
│   │   ├── pages/                    # Page components
│   │   │   ├── Dashboard.tsx         # Manager dashboard
│   │   │   ├── Containers.tsx        # Container management
│   │   │   ├── Fleet.tsx             # Vehicle management
│   │   │   ├── Employees.tsx         # Employee management
│   │   │   ├── RouteOptimization.tsx # Route planning
│   │   │   ├── DriverDashboard.tsx   # Driver portal
│   │   │   ├── CitizenPortal.tsx     # Citizen portal
│   │   │   ├── LiveMap.tsx           # Map visualization
│   │   │   ├── Reports.tsx           # Report management
│   │   │   ├── MyReports.tsx         # Personal reports (citizen)
│   │   │   ├── Community.tsx         # Community stats
│   │   │   └── ...
│   │   ├── components/               # Reusable components
│   │   │   ├── Dashboard.tsx
│   │   │   ├── Sidebar.tsx
│   │   │   ├── LeafletMap.tsx
│   │   │   ├── SimulationControlPanel.tsx
│   │   │   ├── TimeSimulator.tsx
│   │   │   ├── MapComponent.tsx
│   │   │   └── ...
│   │   ├── services/                 # API calling services
│   │   ├── contexts/                 # React Context (state management)
│   │   ├── utils/                    # Utility functions
│   │   ├── i18n/                     # Internationalization
│   │   ├── assets/                   # Images, icons, etc.
│   │   ├── App.tsx                   # Main routing component
│   │   └── main.tsx                  # Entry point
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── eslint.config.js
│
└── partie_cours/                     # Educational Course Materials
    ├── documents/                    # UML Phase documentation
    │   ├── chapitre1_introduction.md
    │   ├── chapitre2_part1_acteurs.md
    │   ├── chapitre2_part2_liste_uc.md
    │   ├── chapitre2_part3_priorites_uc.md
    │   ├── chapitre2_part4_spec_uc*.md (detailed use cases)
    │   ├── chapitre2_part5_contraintes.md
    │   ├── chapitre2_part6_prototype_interface_*.md
    │   ├── chapitre3_part1_analyse_architecturale.md
    │   └── ...
    └── diagrammes/                   # UML Diagrams (PlantUML)
        ├── chapitre2_diag*.puml      # Use case diagrams
        ├── chapitre3_diag*.puml      # Class & sequence diagrams
        └── *.png                     # Diagram exports
```

---

## 🛠️ Technology Stack

### Backend
| Technology | Version | Purpose |
|-----------|---------|---------|
| **Java** | 21 | Core language |
| **Spring Boot** | 3.2.3 | Web framework, REST APIs |
| **Maven** | 3.x+ | Build tool |
| **JAXB** | 4.0.0 | XML serialization/deserialization |
| **Jakarta XML** | 4.0.0 | Java XML binding standards |

### Frontend
| Technology | Version | Purpose |
|-----------|---------|---------|
| **React** | 19.2.0 | UI framework |
| **TypeScript** | ~5.9.3 | Static typing |
| **Vite** | 7.2.2 | Build tool & dev server |
| **Tailwind CSS** | 4.1.17 | Styling & UI design |
| **React Router** | 7.9.6 | Client-side routing |
| **Leaflet** | 1.9.4 | Interactive maps |
| **React Leaflet** | 5.0.0 | React wrapper for Leaflet |
| **Recharts** | 3.4.1 | Data visualization charts |
| **Axios** | 1.13.2 | HTTP client |
| **React Hot Toast** | 2.6.0 | Notifications |
| **Framer Motion** | 12.23.24 | Animations |
| **Lucide React** | 0.554.0 | Icon library |

### Development Tools
| Tool | Purpose |
|------|---------|
| **ESLint** | Code linting & quality |
| **TypeScript Compiler** | Type checking |
| **Vitest** | Unit testing |
| **PostCSS** | CSS processing |

---

## 📦 Installation & Setup

### Prerequisites
- **Node.js**: 16+ (for frontend)
- **npm** or **yarn**: Package manager for frontend
- **Java**: JDK 21+ (for backend)
- **Maven**: 3.6+ (for backend)
- **Git**: For cloning the repository

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd backend
   ```

2. **Install Maven dependencies**
   ```bash
   mvn clean install
   ```

3. **Verify Java version**
   ```bash
   java -version  # Should be Java 21 or higher
   ```

4. **Check the data files** (already included in `backend/data/`)
   - `employees.xml` - Pre-loaded employees
   - `containers.xml` - Container locations and types
   - `vehicles.xml` - Fleet information
   - `routes.xml` - Planned collection routes
   - `admins.xml` - Manager credentials
   - `reports.xml` - Citizen reports
   - `municipality_settings.xml` - System configuration

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Verify installation**
   ```bash
   npm run lint
   ```

---

## 🚀 Running the Application

### Starting the Backend

1. **From the backend directory, run:**
   ```bash
   mvn spring-boot:run
   ```

2. **Expected output:**
   ```
   Started EcoWasteManagerApplication in X seconds
   ```

3. **Backend will be available at:**
   ```
   http://localhost:8080
   ```

### Starting the Frontend

1. **From the frontend directory (in a new terminal), run:**
   ```bash
   npm run dev
   ```

2. **Expected output:**
   ```
   VITE v7.2.2  ready in XXX ms
   ➜  Local:   http://localhost:5173/
   ```

3. **Open your browser and navigate to:**
   ```
   http://localhost:5173/
   ```

### Complete Startup Sequence

```bash
# Terminal 1: Backend
cd backend
mvn spring-boot:run

# Terminal 2: Frontend
cd frontend
npm run dev

# Then open browser to http://localhost:5173/
```

---

## 🔐 User Roles & Login Credentials

The system supports three distinct user roles, each with specific access levels and functionalities.

### 1. **Manager Portal** 🏢
**Access Path**: `/manager/dashboard`

```
👤 Username: manager
🔑 Password: admin
```

**Permissions:**
- ✅ Full system control
- ✅ Manage employees, vehicles, containers
- ✅ Create and optimize routes
- ✅ View analytics and reports
- ✅ Configure system settings
- ✅ Control time simulation

### 2. **Driver Portal** 🚛
**Access Path**: `/driver`

```
👤 Username: [Employee Full Name from database]
🔑 Password: driver
```

**How to get employee names:**
1. Log in as Manager (manager/admin)
2. Navigate to **Employees** page
3. Copy any employee's full name
4. Use as username with password "driver"

**Example:**
```
Username: Ahmed Ben Ali
Password: driver
```

**Permissions:**
- ✅ View assigned routes
- ✅ Track route progress on map
- ✅ Report vehicle issues
- ✅ View performance history

### 3. **Citizen Portal** 👥
**Access Path**: `/citizen`

```
👤 Username: citizen
🔑 Password: citizen
```

**Permissions:**
- ✅ View container map
- ✅ Report overflowing containers
- ✅ Request new containers
- ✅ Track submitted reports
- ✅ View community statistics
- ✅ No authentication required (public access)

### Authentication Flow

```
┌─────────────────────────────────┐
│    EcoWaste Manager Login       │
└─────────────────────────────────┘
         ↓
   ┌─ Manager/Admin? ──────→ Manager Portal
   │                        (Full System Access)
   │
   ├─ Employee? ───────────→ Driver Portal
   │                        (Route Operations)
   │
   └─ Citizen? ────────────→ Citizen Portal
                           (Public Services)
```

---

## 🎯 Core Functionalities

### 📊 Real-time Dashboard
- **Live Metrics**: Container count, vehicle status, active routes
- **Alert System**: Containers >80% full highlighted in red
- **Map Integration**: Leaflet-based interactive map with custom markers
- **Performance Indicators**: KPIs for CO₂ savings, collection efficiency

### 🗺️ Container Management
- **Map Visualization**: See all containers with color-coded fill levels
- **Filter Options**: By type, fill level, zone
- **CRUD Operations**: Create, read, update, delete containers
- **Real-time Updates**: Container fill levels update during simulation

### 🚗 Route Optimization
**Automated Algorithm Features:**
- Calculates shortest path visiting all containers
- Prioritizes high-fill containers (>80%)
- Estimates CO₂ savings per route
- Assigns vehicles and teams automatically
- Shows detailed route preview before execution

### 🏭 Resource Management
- **Employee Management**: CRUD for drivers/collectors with role assignment
- **Vehicle Fleet**: Manage vehicle availability, capacity, maintenance
- **Assignment**: Link vehicles and teams to routes

### 📞 Citizen Engagement
- **Report System**: Citizens can report issues without login
- **Request Tracking**: Track status of submitted reports
- **Community Map**: Public view of all containers
- **Statistics**: Share collection frequency and recycling info

### ⏰ Time Simulation
**For Demonstration & Testing:**
- Acceleration speeds: 1x, 2x, 5x, 60x
- Simulates container fill rate over time
- Shows route progression in accelerated time
- Allows testing scenario planning

---

## 🔌 API Endpoints

### Authentication
- `POST /api/auth/login` - Manager/Employee login
- `POST /api/auth/citizen-login` - Public citizen access

### Containers
- `GET /api/containers` - List all containers
- `POST /api/containers` - Create container
- `GET /api/containers/{id}` - Get container details
- `PUT /api/containers/{id}` - Update container
- `DELETE /api/containers/{id}` - Delete container

### Vehicles
- `GET /api/vehicles` - List all vehicles
- `POST /api/vehicles` - Create vehicle
- `PUT /api/vehicles/{id}` - Update vehicle
- `DELETE /api/vehicles/{id}` - Delete vehicle

### Employees
- `GET /api/employees` - List employees
- `POST /api/employees` - Create employee
- `PUT /api/employees/{id}` - Update employee
- `DELETE /api/employees/{id}` - Delete employee

### Routes
- `GET /api/routes` - List routes
- `POST /api/routes` - Create route
- `GET /api/routes/{id}` - Get route details
- `PUT /api/routes/{id}` - Update route
- `DELETE /api/routes/{id}` - Delete route
- `POST /api/routes/optimize` - Generate optimized route

### Reports
- `GET /api/reports` - List reports
- `POST /api/reports` - Submit new report
- `GET /api/reports/{id}` - Get report details
- `PUT /api/reports/{id}` - Update report status

### Analytics
- `GET /api/analytics/dashboard` - Dashboard KPIs
- `GET /api/analytics/statistics` - System statistics
- `GET /api/analytics/co2-saved` - CO₂ savings calculations
- `GET /api/analytics/route-history` - Historical route data

*Note: Actual endpoints may vary based on backend implementation. Refer to backend source code for complete API documentation.*

---

## 📦 Data Models

### Core Entities

#### Container
```json
{
  "id": "string",
  "type": "ORGANIC|PLASTIC|PAPER|GLASS|GENERIC",
  "latitude": "number",
  "longitude": "number",
  "fillLevel": "number (0-100)",
  "capacity": "number",
  "location": "string",
  "lastCollectionDate": "date",
  "status": "ACTIVE|MAINTENANCE|FULL"
}
```

#### Vehicle
```json
{
  "id": "string",
  "licensePlate": "string",
  "capacity": "number",
  "type": "TRUCK|COMPACTOR|STANDARD",
  "maintenanceDate": "date",
  "status": "AVAILABLE|IN_USE|MAINTENANCE",
  "fuelConsumption": "number"
}
```

#### Employee
```json
{
  "id": "string",
  "name": "string",
  "role": "DRIVER|COLLECTOR|SUPERVISOR",
  "email": "string",
  "phone": "string",
  "availability": "AVAILABLE|ON_ROUTE|OFF_DUTY"
}
```

#### Route
```json
{
  "id": "string",
  "vehicle": "Vehicle object",
  "team": "Employee[]",
  "containers": "Container[]",
  "distance": "number (km)",
  "estimatedDuration": "number (minutes)",
  "co2Saved": "number (kg)",
  "status": "PLANNED|IN_PROGRESS|COMPLETED",
  "schedule": "datetime"
}
```

#### Report
```json
{
  "id": "string",
  "type": "OVERFLOW|DAMAGE|REQUEST_NEW_CONTAINER|OTHER",
  "containerOrLocation": "string",
  "description": "string",
  "submittedDate": "date",
  "status": "PENDING|IN_PROGRESS|RESOLVED|REJECTED",
  "priority": "LOW|MEDIUM|HIGH"
}
```

---

## 📚 Course Documentation

This project includes comprehensive educational materials structured according to the **Unified Process (UP)** methodology:

### Phase 1: Inception
- **Chapter 1**: Introduction & problem analysis
  - Problem statement: inefficient traditional waste collection
  - Objectives: optimization, cost reduction, citizen satisfaction
  - Justification for UP methodology
  - `partie_cours/documents/chapitre1_introduction.md`

### Phase 2: Requirements Analysis
- **Chapter 2 - Part 1**: Actor Identification
  - Manager (Gestionnaire)
  - Driver/Collector (Chauffeur)
  - Citizen (Citoyen)
  - `partie_cours/documents/chapitre2_part1_acteurs.md`

- **Chapter 2 - Part 2**: Use Case List
  - 25 total use cases (15 Manager, 4 Driver, 6 Citizen)
  - `partie_cours/documents/chapitre2_part2_liste_uc.md`

- **Chapter 2 - Part 3**: Use Case Prioritization
  - `partie_cours/documents/chapitre2_part3_priorites_uc.md`

- **Chapter 2 - Part 4**: Detailed Use Case Specifications
  - UC01: Authentication
  - UC03: Container Management
  - UC06: Create Routes
  - UC07: Route Recommendations
  - UC15: Time Simulation
  - UC20: Citizen Map
  - Multiple files: `chapitre2_part4_spec_uc*.md`

- **Chapter 2 - Part 5**: System Constraints
  - `partie_cours/documents/chapitre2_part5_contraintes.md`

- **Chapter 2 - Part 6**: Prototype Interfaces
  - Manager interface mockups
  - Driver interface mockups
  - Citizen interface mockups

### Phase 3: Analysis & Modeling
- **Chapter 3**: Architectural Analysis
  - Package diagram (analysis packages)
  - Class diagrams
  - Sequence diagrams
  - Activity diagrams
  - `chapitre3_diag*.puml` and `.md` files

---

## 📊 UML Diagrams

The project includes comprehensive UML diagrams illustrating system design:

### Available Diagrams
Located in `partie_cours/diagrammes/`:

1. **Use Case Diagrams**
   - `chapitre2_diag01_uc_global_simple.puml` - Simplified overview
   - `chapitre2_diag02_uc_global_packages.puml` - Organized by actor packages

2. **Class Diagrams**
   - `chapitre3_diag02_classes_analyse_manifestes.puml` - Report entities
   - `chapitre3_diag04_classes_analyse_uc01.puml` - Authentication classes
   - `chapitre3_diag06_classes_analyse_uc06.puml` - Route creation classes
   - `ecowaste_class_diagram_complet.puml` - Complete system class diagram

3. **Sequence Diagrams**
   - `chapitre3_diag03_sequence_uc01_authentifier.puml` - Authentication flow

4. **Activity Diagrams**
   - `chapitre3_diag07_activites_creer_tournee.puml` - Route creation workflow

5. **Package Diagrams**
   - `chapitre3_diag01_paquetages_analyse.puml` - Architectural packages

### Viewing Diagrams
- **PNG Files**: View directly in any image viewer
- **PlantUML Files**: Edit using PlantUML editor at https://www.plantuml.com/plantuml/uml/

---

## 🎨 Frontend Features Showcase

### Components & Pages

#### Pages
- **LandingPage**: Marketing homepage
- **LoginPage**: Authentication entry point
- **Dashboard**: Manager overview dashboard
- **Containers**: List, map, and management of waste containers
- **Fleet**: Vehicle management and tracking
- **Employees**: Staff management
- **RouteOptimization**: Automatic and manual route creation
- **DriverDashboard**: Driver-specific route tracking
- **CitizenPortal**: Public citizen interface
- **Reports**: Report management and tracking
- **Settings**: System configuration

#### Reusable Components
- **LeafletMap**: Interactive map with custom markers
- **SimulationControlPanel**: Time simulation controls
- **Dashboard**: Statistics and KPI cards
- **Sidebar**: Navigation menu
- **MapPickerModal**: Location selection dialog
- **Notifications**: Toast notifications
- **TimeSimulator**: Date/time simulation display

#### Styling
- **Tailwind CSS**: Utility-first CSS framework
- **Dark Mode Support**: Theme toggle in settings
- **Responsive Design**: Mobile, tablet, desktop views
- **Animations**: Framer Motion for smooth transitions

---

## 🗂️ Data Files

The system uses XML files for persistence:

### Data Directory: `backend/data/`

1. **employees.xml**
   - Sample employees: Ahmed Ben Ali, Fatima Al-Rashid, etc.
   - Roles: DRIVER, COLLECTOR, SUPERVISOR

2. **vehicles.xml**
   - Fleet vehicles with license plates
   - Capacity and fuel consumption details

3. **containers.xml**
   - Waste container locations and statuses
   - Types: ORGANIC, PLASTIC, PAPER, GLASS, GENERIC
   - GPS coordinates across the city

4. **routes.xml**
   - Pre-planned collection routes
   - Vehicle and team assignments
   - Estimated distance and duration

5. **reports.xml**
   - Citizen submissions and complaints
   - Report status tracking

6. **admins.xml**
   - Manager/admin user credentials

7. **municipality_settings.xml**
   - System configuration and parameters

---

## 📋 Features Roadmap

### Current Implementation ✅
- [x] Multi-user authentication (Manager, Driver, Citizen)
- [x] Container CRUD with map visualization
- [x] Vehicle fleet management
- [x] Employee management
- [x] Manual route creation
- [x] Route optimization algorithm
- [x] Real-time dashboard
- [x] Citizen reporting system
- [x] Route history and analytics
- [x] Time simulation for testing
- [x] XML import/export
- [x] Responsive UI for all roles

### Enhanced Features 🔄
- [ ] SMS/Email notifications for route updates
- [ ] Mobile app (React Native)
- [ ] Advanced ML-based optimization algorithms
- [ ] GPS integration with real-time vehicle tracking
- [ ] IoT container sensor integration
- [ ] Carbon offset marketplace
- [ ] Gamification for citizen engagement
- [ ] Multi-language support (beyond current i18n framework)
- [ ] API rate limiting and advanced security

### Infrastructure 🚀
- [ ] Docker containerization
- [ ] CI/CD pipeline (GitHub Actions)
- [ ] PostgreSQL/MongoDB database (replacing XML)
- [ ] Redis caching layer
- [ ] Load balancing
- [ ] Cloud deployment (AWS, Azure)

---

## 📄 License & Attribution

**Academic Project**: Educational materials and coursework demonstrating:
- Object-oriented design (OOP)
- Unified Process (UP) methodology
- UML modeling and diagramming
- Full-stack web development
- XML data persistence
- REST API design

### Course Context
This project serves as a comprehensive case study for software engineering courses, demonstrating:
- Requirements analysis and use case modeling
- System architecture and design patterns
- Frontend-backend integration
- Database modeling (XML-based)
- Responsive UI/UX design

---

## 🤝 Contributing

Since this is an educational project, contributions are welcome for:
- Bug fixes and improvements
- Additional use cases or features
- Documentation enhancements
- Performance optimizations
- Accessibility improvements

Please note that this maintains its educational nature and aims to demonstrate best practices in software engineering.

---

## ❓ FAQ

### Q: What if I don't have Java 21?
**A:** Download Java 21 from OpenJDK or Oracle. The project requires Java 21 or higher due to Spring Boot 3.2.3 requirements.

### Q: Can I use a database instead of XML files?
**A:** The current implementation uses JAXB for XML. To use a database, you would need to:
1. Add Spring Data JPA dependency
2. Create JPA entities
3. Replace XML file operations with repository methods

### Q: How does the route optimization work?
**A:** The system uses an algorithm that:
1. Identifies containers with fill level >80%
2. Calculates shortest path between them
3. Estimates time and CO₂ savings
4. Assigns available vehicles and teams

### Q: Can multiple managers/drivers use the system simultaneously?
**A:** Yes! The backend is stateless and can handle concurrent requests. However, data is shared across users (XML-based persistence).

### Q: How do I reset all data?
**A:** Delete or reset the XML files in `backend/data/`. Sample data will be regenerated on next startup.

### Q: What's included in the "Time Simulation" feature?
**A:** It allows accelerating virtual time at speeds (1x, 2x, 5x, 60x) to:
- Compress hours of operation into minutes
- Test system behavior over extended periods
- Demonstrate container fill rate changes
- Preview route execution in accelerated time

---

## 📞 Support & Contact

For questions or issues regarding this project:

1. Check the `partie_cours/documents/` for detailed specifications
2. Review the UML diagrams in `partie_cours/diagrammes/`
3. Check the `LOGIN_CREDENTIALS.md` for quick reference
4. Review source code comments and documentation

---

## 🎓 Educational Value

This project demonstrates professional software engineering practices:

✅ **Methodology**: Unified Process with iterative development  
✅ **Modeling**: Comprehensive UML documentation  
✅ **Architecture**: Multi-layered, role-based design  
✅ **Frontend**: React with TypeScript and modern tooling  
✅ **Backend**: Spring Boot microservices patterns  
✅ **Data**: XML persistence with JAXB marshalling  
✅ **Testing**: Full CRUD operations demonstrable  
✅ **Documentation**: Complete specifications and diagrams  

---

**Version**: 0.0.1-SNAPSHOT  
**Last Updated**: May 2026  
**Project Status**: Active Development  

🌱 **EcoWaste Manager** - Building a sustainable future, one collection at a time. 🌍


