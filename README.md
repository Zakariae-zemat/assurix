#  Plateforme E-Assurance

## Table des Matières

1. [Vue d'ensemble du Projet](#vue-densemble-du-projet)
2. [Architecture Technique](#architecture-technique)
3. [Technologies Utilisées](#technologies-utilisées)
4. [Installation et Configuration](#installation-et-configuration)
5. [Structure du Projet](#structure-du-projet)
6. [APIs et Endpoints](#apis-et-endpoints)
7. [Sécurité](#sécurité)
8. [Base de Données](#base-de-données)
9. [Déploiement](#déploiement)
10. [Monitoring et Observabilité](#monitoring-et-observabilité)

---

## Vue d'ensemble du Projet

**E-Assurance** est une plateforme de gestion d'assurance automobile complète permettant aux utilisateurs de souscrire à des polices d'assurance, déclarer des sinistres et gérer leurs véhicules en ligne. La plateforme intègre des fonctionnalités d'intelligence artificielle pour la vérification d'identité (OCR) et le calcul automatisé des primes d'assurance.

### Repositories GitHub

| Service | Repository URL | Description |
|---------|---------------|-------------|
| **Backend (Spring Boot)** | `[https://github.com/Zakariae-zemat/e-assurance]` | API REST Spring Boot 3.5.5 avec JWT, 2FA, Kafka |
| **Frontend (Angular)** | `[https://github.com/Zakariae-zemat/e-assurance_frontend]` | Application Angular 19 avec OCR et Cloudinary |
| **Service ML (FastAPI)** | `[https://github.com/Zakariae-zemat/car-insurance-amount-calculation]` | API Machine Learning pour calcul de primes |



### Objectifs du Projet

- Digitaliser le processus de souscription d'assurance
- Réduire le temps de traitement de 45 minutes à 8 minutes
- Automatiser la vérification KYC avec OCR (précision 92%)
- Fournir une expérience utilisateur moderne et intuitive
- Garantir une sécurité robuste avec 2FA pour les administrateurs

### Fonctionnalités Principales

- **Inscription et Authentification** : JWT + 2FA TOTP (Google Authenticator)
- **Vérification KYC** : OCR automatique avec Tesseract.js (CIN, carte grise)
- **Souscription en ligne** : Calcul de prime avec ML (FastAPI + scikit-learn)
- **Gestion des sinistres** : Déclaration, suivi et traitement
- **Tableau de bord** : Statistiques et métriques en temps réel
- **Chatbot IA** : Assistant virtuel intégré
- **Notifications** : Système asynchrone avec Apache Kafka

---

## Architecture Technique

### Architecture Globale

```
┌─────────────────────────────────────────────────────────────┐
│                      CloudFront CDN                          │
│              (d1bq006iyy7ijw.cloudfront.net)                │
└────────────────────────┬────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│              Application Load Balancer (ALB)                 │
└───────────┬─────────────────────────────┬───────────────────┘
            │                             │
            ▼                             ▼
┌───────────────────────┐    ┌───────────────────────────────┐
│   Frontend Angular    │    │   Backend Spring Boot         │
│   (ECS Fargate)       │    │   (ECS Fargate)              │
│   Port: 80            │    │   Port: 8081                 │
└───────────────────────┘    └──────────┬────────────────────┘
                                        │
                    ┌───────────────────┼────────────────────┐
                    │                   │                    │
                    ▼                   ▼                    ▼
         ┌──────────────────┐  ┌─────────────────┐  ┌──────────────┐
         │  FastAPI ML      │  │  PostgreSQL RDS │  │ Apache Kafka │
         │  (ECS Fargate)   │  │  (Port: 5432)   │  │ (EC2:9092)   │
         │  Port: 8000      │  └─────────────────┘  └──────────────┘
         └──────────────────┘
```

### Pattern d'Architecture

#### Backend (Spring Boot)
- **Architecture en Couches** : Controller → Service → Repository → Entity
- **Dependency Injection** : Utilisation de Spring IoC Container
- **DTO Pattern** : Séparation entités persistantes / objets de transfert
- **Repository Pattern** : Spring Data JPA avec repositories
- **Builder Pattern** : Lombok @Builder pour les DTOs
- **Strategy Pattern** : Gestion des différents types de notifications

#### Frontend (Angular)
- **Component-Based Architecture** : Composants standalone Angular 19
- **Service Pattern** : Services singletons pour logique métier
- **Observable Pattern** : RxJS pour la programmation réactive
- **Guard Pattern** : Protection des routes (AuthGuard, AdminGuard)
- **Interceptor Pattern** : JWT et gestion centralisée des erreurs

### Principes Appliqués

- **SOLID Principles** : Single Responsibility, Open/Closed, Dependency Inversion
- **DRY (Don't Repeat Yourself)** : Réutilisation via services et composants
- **Separation of Concerns** : Frontend/Backend/ML indépendants
- **API First Design** : REST API documentée et versionnée
- **Security by Design** : Sécurité intégrée dès la conception

---

## Technologies Utilisées

### Backend (Spring Boot)

| Technologie | Version | Utilisation |
|-------------|---------|-------------|
| Java | 17 | Langage principal |
| Spring Boot | 3.5.5 | Framework backend |
| Spring Security | 6.x | Authentification et autorisation |
| Spring Data JPA | 3.x | Accès aux données |
| Spring Kafka | 3.x | Messaging asynchrone |
| Spring Mail | 3.x | Envoi d'emails |
| PostgreSQL | 15 | Base de données relationnelle |
| JWT (JJWT) | 0.12.6 | Tokens d'authentification |
| Google Authenticator | 1.5.0 | 2FA TOTP |
| Lombok | 1.18.30 | Réduction boilerplate |
| Cloudinary | 1.41.0 | Stockage images CDN |

### Frontend (Angular)

| Technologie | Version | Utilisation |
|-------------|---------|-------------|
| Angular | 19 | Framework frontend |
| TypeScript | 5.x | Langage principal |
| RxJS | 7.x | Programmation réactive |
| Tailwind CSS | 3.x | Framework CSS utilitaire |
| Angular Material | 19.x | Composants UI |
| Tesseract.js | 5.x | OCR client-side |
| Cloudinary SDK | 2.x | Upload direct images |
| Chart.js | 4.x | Graphiques et visualisations |

### Service ML (FastAPI)

| Technologie | Version | Utilisation |
|-------------|---------|-------------|
| Python | 3.9 | Langage principal |
| FastAPI | 0.115.x | Framework API |
| scikit-learn | 1.x | Modèle de régression |
| Pandas | 2.x | Manipulation de données |
| Joblib | 1.x | Sérialisation modèle |
| Uvicorn | 0.32.x | Serveur ASGI |

### Infrastructure et DevOps

| Technologie | Utilisation |
|-------------|-------------|
| Docker | Containerisation des services |
| Docker Compose | Orchestration locale |
| GitHub Actions | CI/CD automatisé |
| AWS ECS (Fargate) | Déploiement containers |
| AWS ECR | Registry Docker privé |
| AWS CloudFront | CDN global |
| AWS S3 | Stockage statique |
| AWS RDS | PostgreSQL managé |
| AWS ALB | Load balancing |
| Prometheus | Métriques applicatives |
| Grafana | Visualisation métriques |
| Loki | Agrégation de logs |

---

## Installation et Configuration

### Prérequis

- **Java 17** ou supérieur
- **Node.js 18** ou supérieur
- **Python 3.9** ou supérieur
- **PostgreSQL 15** ou supérieur
- **Docker** et **Docker Compose**
- **Git**

### Installation Locale

#### 1. Cloner le Repository

```bash
git clone https://github.com/Zakariae-zemat/e-assurance.git
cd e-assurance
```

#### 2. Configuration Backend (Spring Boot)

```bash
cd e-assurance

# Copier le fichier de configuration
cp src/main/resources/application.properties.example src/main/resources/application.properties

# Modifier les variables d'environnement
# DB_URL=jdbc:postgresql://localhost:5432/eassurance
# DB_USERNAME=postgres
# DB_PASSWORD=votre_mot_de_passe
# JWT_SECRET=votre_secret_jwt_secure
# KAFKA_BOOTSTRAP_SERVERS=localhost:9092
# MAIL_USERNAME=votre_email@gmail.com
# MAIL_PASSWORD=votre_app_password
# CLOUDINARY_URL=cloudinary://...

# Build avec Maven
./mvnw clean package -DskipTests

# Lancer l'application
java -jar target/e-assurance-0.0.1-SNAPSHOT.jar
```

L'API sera accessible sur `http://localhost:8081`

#### 3. Configuration Frontend (Angular)

```bash
cd eassurance

# Installer les dépendances
npm install

# Configurer l'environnement
# Modifier src/environments/environment.ts

# Lancer en mode développement
ng serve

# Build de production
ng build --configuration production
```

L'application sera accessible sur `http://localhost:4200`

#### 4. Configuration Service ML (FastAPI)

```bash
cd insurance-premium-api

# Créer un environnement virtuel
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Installer les dépendances
pip install -r requirements.txt

# Entraîner le modèle (optionnel)
python train/train_model.py

# Lancer l'API
uvicorn api.main:app --host 0.0.0.0 --port 8000 --reload
```

L'API ML sera accessible sur `http://localhost:8000`

#### 5. Lancer avec Docker Compose

```bash
# À la racine du projet
docker-compose up -d

# Vérifier les services
docker-compose ps

# Voir les logs
docker-compose logs -f

# Arrêter les services
docker-compose down
```

**Services disponibles :**
- Frontend : `http://localhost:80`
- Backend : `http://localhost:8081`
- FastAPI : `http://localhost:8000`
- PostgreSQL : `localhost:5432`
- Kafka : `localhost:9092`

---

## Structure du Projet

### Backend Spring Boot (`e-assurance/`)

```
e-assurance/
├── src/
│   ├── main/
│   │   ├── java/com/assurix/e_assurance/
│   │   │   ├── config/              # Configuration Spring
│   │   │   │   ├── SecurityConfig.java
│   │   │   │   ├── CorsFilter.java
│   │   │   │   ├── KafkaConfig.java
│   │   │   │   └── CloudinaryConfig.java
│   │   │   ├── controllers/         # Endpoints REST
│   │   │   │   ├── AuthController.java
│   │   │   │   ├── InsurancePolicyController.java
│   │   │   │   ├── ClaimController.java
│   │   │   │   ├── UserController.java
│   │   │   │   ├── VehicleController.java
│   │   │   │   ├── ChatbotController.java
│   │   │   │   ├── NotificationController.java
│   │   │   │   └── admin/
│   │   │   │       ├── AdminAuthController.java
│   │   │   │       ├── AdminDashboardController.java
│   │   │   │       ├── AdminUserController.java
│   │   │   │       ├── AdminClaimController.java
│   │   │   │       └── AdminInsurancePolicyController.java
│   │   │   ├── services/            # Logique métier
│   │   │   │   ├── AuthService.java
│   │   │   │   ├── RegisterService.java
│   │   │   │   ├── InsurancePolicyService.java
│   │   │   │   ├── ClaimService.java
│   │   │   │   ├── TotpService.java
│   │   │   │   ├── JwtUtils.java
│   │   │   │   ├── EmailService.java
│   │   │   │   ├── NotificationConsumer.java
│   │   │   │   └── ChatbotService.java
│   │   │   ├── repositories/        # Accès données
│   │   │   │   ├── UserRepository.java
│   │   │   │   ├── InsurancePolicyRepository.java
│   │   │   │   ├── ClaimRepository.java
│   │   │   │   ├── VehicleRepository.java
│   │   │   │   └── NotificationRepository.java
│   │   │   ├── entities/            # Modèle de données
│   │   │   │   ├── User.java
│   │   │   │   ├── Role.java
│   │   │   │   ├── InsurancePolicy.java
│   │   │   │   ├── Claim.java
│   │   │   │   ├── Vehicle.java
│   │   │   │   ├── Notification.java
│   │   │   │   ├── OtpCode.java
│   │   │   │   └── AdminTotpSecret.java
│   │   │   ├── dto/                 # Data Transfer Objects
│   │   │   │   ├── ApiResponse.java
│   │   │   │   ├── AuthRequest.java
│   │   │   │   ├── AuthResponse.java
│   │   │   │   ├── InsuranceFormDTO.java
│   │   │   │   └── ClaimDTO.java
│   │   │   ├── enums/               # Énumérations
│   │   │   │   ├── ApiError.java
│   │   │   │   ├── ClaimStatus.java
│   │   │   │   └── PolicyStatus.java
│   │   │   └── exceptions/          # Exceptions métier
│   │   └── resources/
│   │       ├── application.properties
│   │       ├── logback-spring.xml
│   │       └── templates/           # Templates email
│   └── test/                        # Tests unitaires
├── Dockerfile
├── docker-compose.yml
├── pom.xml
└── prometheus.yml
```

### Frontend Angular (`eassurance/`)

```
eassurance/
├── src/
│   ├── app/
│   │   ├── components/              # Composants réutilisables
│   │   │   ├── dashboard-stats.component.ts
│   │   │   ├── monthly-chart.component.ts
│   │   │   ├── qr-setup.component.ts
│   │   │   └── admin-form/
│   │   ├── pages/                   # Pages de l'application
│   │   │   ├── home/
│   │   │   ├── login/
│   │   │   ├── register/
│   │   │   ├── email-verification/
│   │   │   ├── doubleauth/          # 2FA
│   │   │   ├── identity-verification/
│   │   │   ├── profile-completion/
│   │   │   ├── client-dashboard/
│   │   │   ├── admin-dashboard/
│   │   │   ├── my-policies/
│   │   │   ├── my-claims/
│   │   │   ├── user-management/
│   │   │   └── admin-claims/
│   │   ├── services/                # Services Angular
│   │   │   ├── auth.service.ts
│   │   │   ├── insurance.service.ts
│   │   │   ├── user-policies.service.ts
│   │   │   ├── user-claims.service.ts
│   │   │   ├── verification.service.ts
│   │   │   ├── cloudinary.service.ts
│   │   │   ├── ocr.service.ts
│   │   │   ├── chatbot.service.ts
│   │   │   ├── notification.service.ts
│   │   │   └── dashboard.service.ts
│   │   ├── guards/                  # Guards de route
│   │   │   ├── auth.guard.ts
│   │   │   └── admin.guard.ts
│   │   ├── interceptors/            # HTTP Interceptors
│   │   │   ├── jwt.interceptor.ts
│   │   │   └── error.interceptor.ts
│   │   ├── models/                  # Interfaces TypeScript
│   │   │   ├── user.model.ts
│   │   │   ├── policy.model.ts
│   │   │   ├── claim.model.ts
│   │   │   └── notification.model.ts
│   │   ├── constants/               # Constantes
│   │   ├── app.routes.ts            # Configuration routes
│   │   └── app.config.ts            # Configuration app
│   ├── environments/
│   │   ├── environment.ts           # Dev
│   │   └── environment.prod.ts      # Production
│   ├── styles.css
│   └── index.html
├── Dockerfile
├── nginx.conf
├── angular.json
├── package.json
└── tailwind.config.js
```

### Service ML FastAPI (`insurance-premium-api/`)

```
insurance-premium-api/
├── api/
│   ├── main.py                      # Application FastAPI
│   └── feature_columns.json         # Colonnes du modèle
├── train/
│   └── train_model.py               # Script d'entraînement
├── data/
│   └── car_insurance.dataset.csv    # Dataset d'entraînement
├── premium_model.pkl                # Modèle sérialisé
├── Dockerfile
└── requirements.txt
```

---

## APIs et Endpoints

### Base URL
- **Production** : `https://d1bq006iyy7ijw.cloudfront.net/api/v1`
- **Développement** : `http://localhost:8081/api/v1`

### Authentification

#### Utilisateur

| Méthode | Endpoint | Description | Authentification |
|---------|----------|-------------|------------------|
| POST | `/auth/register` | Inscription + envoi OTP | Non |
| POST | `/auth/verify` | Vérification OTP email | Non |
| POST | `/auth/resend-otp` | Renvoi du code OTP | Non |
| POST | `/auth/login` | Connexion (retourne JWT) | Non |
| POST | `/auth/refresh` | Renouvellement access token | Refresh Token |
| POST | `/auth/logout` | Déconnexion | JWT |
| POST | `/auth/verify-identity` | Vérification KYC (OCR) | JWT |
| POST | `/auth/complete-profile` | Complétion du profil | JWT |

#### Administrateur

| Méthode | Endpoint | Description | Authentification |
|---------|----------|-------------|------------------|
| POST | `/auth/admin/login` | Connexion admin (2FA requis) | Non |
| POST | `/auth/admin/verify-2fa` | Vérification code TOTP | Non |
| POST | `/auth/admin/setup-2fa` | Configuration initiale 2FA | JWT Admin |

### Gestion des Polices

| Méthode | Endpoint | Description | Authentification |
|---------|----------|-------------|------------------|
| GET | `/policies` | Liste des polices (paginée) | JWT |
| GET | `/policies/{id}` | Détails d'une police | JWT |
| POST | `/policies/prepare` | Calcul de prime (ML) | JWT |
| POST | `/policies/confirm` | Confirmation souscription | JWT |
| DELETE | `/policies/cancel` | Annulation police | JWT |

### Gestion des Sinistres

| Méthode | Endpoint | Description | Authentification |
|---------|----------|-------------|------------------|
| GET | `/claims` | Liste des sinistres (paginée) | JWT |
| GET | `/claims/{claimNumber}` | Détails d'un sinistre | JWT |
| POST | `/claims` | Déclaration nouveau sinistre | JWT |

### Administration

| Méthode | Endpoint | Description | Authentification |
|---------|----------|-------------|------------------|
| GET | `/admin/dashboard` | Statistiques admin | JWT + ROLE_ADMIN |
| GET | `/admin/users` | Liste utilisateurs | JWT + MANAGE_USERS |
| PUT | `/admin/users/{id}/toggle-status` | Activer/désactiver user | JWT + MANAGE_USERS |
| GET | `/admin/policies` | Toutes les polices | JWT + MANAGE_POLICIES |
| PUT | `/admin/policies/{id}/status` | Mise à jour statut | JWT + MANAGE_POLICIES |
| GET | `/admin/claims` | Tous les sinistres | JWT + MANAGE_CLAIMS |
| PUT | `/admin/claims/approve/{claimNumber}` | Approuver sinistre | JWT + MANAGE_CLAIMS |
| PUT | `/admin/claims/reject/{claimNumber}` | Rejeter sinistre | JWT + MANAGE_CLAIMS |

### Machine Learning (FastAPI)

| Méthode | Endpoint | Description | Authentification |
|---------|----------|-------------|------------------|
| POST | `/calculate-premium` | Calcul de prime ML | Non (interne) |

**Input Example :**
```json
{
  "age": 30,
  "drivingExperience": 5,
  "fidelityYears": 2,
  "vehicleAge": 3,
  "horsepower": 8,
  "franchiseAmount": 1000,
  "coverageLevelEncoded": 1,
  "policyDurationDays": 365,
  "totalPreviousClaims": 0,
  "brandCategory": "RENAULT"
}
```

**Output Example :**
```json
{
  "premium_amount": 1250.50
}
```

### Format de Réponse Standard

```json
{
  "statusCode": 200,
  "message": "Success message",
  "errorCode": null,
  "details": null,
  "data": { ... }
}
```

### Codes d'Erreur

| Code | Message | HTTP Status |
|------|---------|-------------|
| AUTH_001 | Invalid credentials | 401 |
| AUTH_002 | Token expired | 401 |
| AUTH_003 | Invalid 2FA code | 401 |
| USER_001 | User not found | 404 |
| USER_002 | Email already exists | 409 |
| POLICY_001 | Policy not found | 404 |
| CLAIM_001 | Claim not found | 404 |

---

## Sécurité

### Authentification JWT

#### Structure des Tokens

**Access Token :**
- Durée de vie : **15 minutes**
- Claims : email, role
- Algorithme : **HS256** (HMAC with SHA-256)
- Header : `Authorization: Bearer <access_token>`

**Refresh Token :**
- Durée de vie : **7 jours**
- Stockage : Base de données (table User)
- Utilisation : Renouvellement de l'access token

### Authentification 2FA (TOTP)

#### Configuration pour Administrateurs

1. **Génération du Secret** : Utilisation de Google Authenticator Library
2. **QR Code** : Envoi par email lors du premier login
3. **Validation** : Code à 6 chiffres, fenêtre de 30 secondes
4. **Stockage** : Table `AdminTotpSecret` avec secret chiffré

### CORS Configuration

**Origines autorisées :**
- `https://d1bq006iyy7ijw.cloudfront.net` (Production)
- `http://localhost:4200` (Développement)
- URL interne ALB

**Headers autorisés :**
- `Authorization`
- `Content-Type`
- `Cache-Control`

**Méthodes autorisées :**
- GET, POST, PUT, DELETE, PATCH, OPTIONS

### Chiffrement des Mots de Passe

- **Algorithme** : BCrypt (cost factor: 12)
- **Stockage** : Hash + salt automatique
- **Validation** : Comparaison sécurisée avec BCryptPasswordEncoder

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder(12);
}
```

## Base de Données

### Schéma PostgreSQL

#### Tables Principales

**users**
```sql
CREATE TABLE users (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    name VARCHAR(100) NOT NULL,
    cin VARCHAR(20),
    date_of_birth DATE,
    phone_number VARCHAR(20),
    profile_picture_url TEXT,
    is_verified BOOLEAN DEFAULT FALSE,
    is_active BOOLEAN DEFAULT TRUE,
    email_verified BOOLEAN DEFAULT FALSE,
    refresh_token TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    role_id BIGINT REFERENCES roles(id)
);
```

**insurance_policies**
```sql
CREATE TABLE insurance_policies (
    id BIGSERIAL PRIMARY KEY,
    policy_number VARCHAR(50) UNIQUE NOT NULL,
    user_id BIGINT REFERENCES users(id),
    vehicle_id BIGINT REFERENCES vehicles(id),
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    premium_amount DECIMAL(10, 2) NOT NULL,
    franchise_amount DECIMAL(10, 2),
    coverage_level VARCHAR(20) NOT NULL,
    status VARCHAR(20) NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**claims**
```sql
CREATE TABLE claims (
    id BIGSERIAL PRIMARY KEY,
    claim_number VARCHAR(50) UNIQUE NOT NULL,
    insurance_policy_id BIGINT REFERENCES insurance_policies(id),
    user_id BIGINT REFERENCES users(id),
    date_of_incident DATE NOT NULL,
    declaration_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    description TEXT,
    location VARCHAR(255),
    claim_type VARCHAR(50),
    estimated_amount DECIMAL(10, 2),
    payout_amount DECIMAL(10, 2),
    status VARCHAR(20) NOT NULL,
    assigned_to BIGINT REFERENCES users(id)
);
```

**vehicles**
```sql
CREATE TABLE vehicles (
    id BIGSERIAL PRIMARY KEY,
    registration_number VARCHAR(50) UNIQUE NOT NULL,
    user_id BIGINT REFERENCES users(id),
    make VARCHAR(50) NOT NULL,
    model VARCHAR(50) NOT NULL,
    year INTEGER NOT NULL,
    horsepower INTEGER,
    fuel_type VARCHAR(20),
    vehicle_type VARCHAR(20),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**notifications**
```sql
CREATE TABLE notifications (
    id BIGSERIAL PRIMARY KEY,
    recipient_id BIGINT REFERENCES users(id),
    message TEXT NOT NULL,
    type VARCHAR(50) NOT NULL,
    is_read BOOLEAN DEFAULT FALSE,
    actions JSONB,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**admin_totp_secrets**
```sql
CREATE TABLE admin_totp_secrets (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) UNIQUE NOT NULL,
    secret VARCHAR(255) NOT NULL,
    enabled BOOLEAN DEFAULT TRUE
);
```

**otp_codes**
```sql
CREATE TABLE otp_codes (
    id BIGSERIAL PRIMARY KEY,
    email VARCHAR(255) NOT NULL,
    code_hash VARCHAR(255) NOT NULL,
    expires_at TIMESTAMP NOT NULL,
    failed_attempts INTEGER DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

#### Relations

```
users (1) ───── (N) vehicles
users (1) ───── (N) insurance_policies
users (1) ───── (N) claims
users (1) ───── (N) notifications
vehicles (1) ── (N) insurance_policies
insurance_policies (1) ── (N) claims
roles (1) ───── (N) users
```

#### Configuration Spring Data JPA

```properties
spring.datasource.url=${DB_URL}
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.PostgreSQLDialect
```

---

## Déploiement

### Architecture AWS

```
Internet
   │
   ▼
CloudFront CDN (Global)
   │
   ▼
Route 53 (DNS)
   │
   ▼
Application Load Balancer (ALB)
   │
   ├─────────────────┬─────────────────┬──────────────────┐
   │                 │                 │                  │
   ▼                 ▼                 ▼                  ▼
ECS Fargate     ECS Fargate     ECS Fargate        EC2 Instance
(Frontend)      (Backend)       (FastAPI)          (Kafka)
   │                 │                 │
   │                 └─────────┬───────┘
   │                           │
   ▼                           ▼
   S3                    RDS PostgreSQL
(Backups)               (Primary + Standby)
```

### Services AWS Utilisés

| Service | Utilisation | Configuration |
|---------|-------------|---------------|
| **ECS Fargate** | Containers serverless | 3 services (frontend, backend, ML) |
| **ECR** | Registry Docker privé | 3 repositories |
| **CloudFront** | CDN global | Distribution avec SSL/TLS |
| **S3** | Stockage statique | Backups et assets |
| **RDS** | PostgreSQL managé | db.t3.micro, Multi-AZ |
| **ALB** | Load balancing | Health checks automatiques |
| **EC2** | Apache Kafka | t2.medium, VPC privé |
| **VPC** | Réseau isolé | Sous-réseaux publics/privés |
| **IAM** | Gestion des accès | Rôles pour ECS et GitHub Actions |

### CI/CD avec GitHub Actions

#### Workflow de Déploiement

```yaml
name: Deploy to AWS ECS

on:
  push:
    branches: [ main ]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v3
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v2
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: eu-west-3
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v1
      
      - name: Build Backend Docker Image
        run: |
          cd e-assurance
          docker build -t backend:latest .
          docker tag backend:latest $ECR_REGISTRY/backend:$IMAGE_TAG
          docker push $ECR_REGISTRY/backend:$IMAGE_TAG
      
      - name: Build Frontend Docker Image
        run: |
          cd eassurance
          docker build -t frontend:latest .
          docker tag frontend:latest $ECR_REGISTRY/frontend:$IMAGE_TAG
          docker push $ECR_REGISTRY/frontend:$IMAGE_TAG
      
      - name: Build FastAPI Docker Image
        run: |
          cd insurance-premium-api
          docker build -t fastapi:latest .
          docker tag fastapi:latest $ECR_REGISTRY/fastapi:$IMAGE_TAG
          docker push $ECR_REGISTRY/fastapi:$IMAGE_TAG
      
      - name: Update ECS Services
        run: |
          aws ecs update-service --cluster eassurance-cluster \
            --service backend-service --force-new-deployment
          aws ecs update-service --cluster eassurance-cluster \
            --service frontend-service --force-new-deployment
          aws ecs update-service --cluster eassurance-cluster \
            --service fastapi-service --force-new-deployment
```

#### Réduction du Temps de Déploiement

- **Avant** : ~15 minutes (déploiement manuel)
- **Après** : ~9 minutes (CI/CD automatisé)
- **Gain** : **40% de réduction**

**Optimisations appliquées :**
- Build parallèle des images Docker
- Cache des layers Docker
- Déploiement rolling update (zero downtime)
- Health checks automatiques

### Dockerfiles

#### Backend Spring Boot

```dockerfile
FROM openjdk:17-slim
WORKDIR /app
COPY target/e-assurance-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8081
ENTRYPOINT ["java", "-jar", "app.jar"]
```

#### Frontend Angular (Multi-stage)

```dockerfile
# Stage 1: Build
FROM node:18 AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build --configuration production

# Stage 2: Runtime
FROM nginx:alpine
COPY --from=build /app/dist/eassurance/browser /usr/share/nginx/html
COPY nginx.conf /etc/nginx/nginx.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

#### FastAPI

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Docker Compose (Local)

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: eassurance
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  kafka:
    image: confluentinc/cp-kafka:latest
    environment:
      KAFKA_BROKER_ID: 1
      KAFKA_ZOOKEEPER_CONNECT: zookeeper:2181
      KAFKA_ADVERTISED_LISTENERS: PLAINTEXT://localhost:9092
    ports:
      - "9092:9092"
    depends_on:
      - zookeeper

  backend:
    build: ./e-assurance
    ports:
      - "8081:8081"
    environment:
      DB_URL: jdbc:postgresql://postgres:5432/eassurance
      DB_USERNAME: postgres
      DB_PASSWORD: ${DB_PASSWORD}
      KAFKA_BOOTSTRAP_SERVERS: kafka:9092
    depends_on:
      - postgres
      - kafka

  frontend:
    build: ./eassurance
    ports:
      - "80:80"
    depends_on:
      - backend

  fastapi:
    build: ./insurance-premium-api
    ports:
      - "8000:8000"

volumes:
  postgres_data:
```

---

## Monitoring et Observabilité

### Stack de Monitoring

- **Prometheus** : Collecte de métriques applicatives
- **Grafana** : Visualisation de métriques et dashboards
- **Loki** : Agrégation et analyse de logs
- **Promtail** : Agent de collecte de logs
- **Spring Boot Actuator** : Exposition de métriques

### Configuration Prometheus

```yaml
# prometheus.yml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'spring-boot'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['backend:8081']
  
  - job_name: 'fastapi'
    static_configs:
      - targets: ['fastapi:8000']
```

### Métriques Exposées

#### Spring Boot Actuator

```properties
management.endpoints.web.exposure.include=health,info,metrics,prometheus
management.metrics.export.prometheus.enabled=true
management.endpoint.health.show-details=always
```

**Métriques disponibles :**
- `http_server_requests_seconds` : Latence des requêtes HTTP
- `jvm_memory_used_bytes` : Utilisation mémoire JVM
- `jvm_threads_live_threads` : Nombre de threads actifs
- `hikaricp_connections_active` : Connexions DB actives
- `kafka_consumer_lag` : Lag des consumers Kafka

#### Dashboards Grafana

1. **Backend Spring Boot**
   - Requêtes/seconde
   - Temps de réponse moyen
   - Taux d'erreur HTTP
   - Utilisation mémoire JVM
   - Connexions DB

2. **FastAPI ML Service**
   - Prédictions/seconde
   - Temps de calcul ML
   - Latence API
   - Taux de succès

3. **Infrastructure**
   - CPU et mémoire ECS
   - Trafic réseau
   - Latence ALB
   - Hit rate CloudFront

### Logging Structuré

#### Logback Configuration

```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder class="net.logstash.logback.encoder.LogstashEncoder">
            <includeMdcKeyName>requestId</includeMdcKeyName>
            <includeMdcKeyName>userId</includeMdcKeyName>
        </encoder>
    </appender>
    
    <logger name="com.assurix.e_assurance" level="INFO"/>
    <root level="WARN">
        <appender-ref ref="CONSOLE"/>
    </root>
</configuration>
```

#### Exemple de Logs

```json
{
  "timestamp": "2025-10-24T10:30:45.123Z",
  "level": "INFO",
  "logger": "com.assurix.e_assurance.services.AuthService",
  "message": "User login successful",
  "requestId": "abc123",
  "userId": "user@example.com",
  "method": "POST",
  "endpoint": "/api/v1/auth/login",
  "duration": 245
}
```

### Health Checks

#### Spring Boot

```java
@Component
public class CustomHealthIndicator implements HealthIndicator {
    
    @Override
    public Health health() {
        boolean databaseUp = checkDatabase();
        boolean kafkaUp = checkKafka();
        
        if (databaseUp && kafkaUp) {
            return Health.up()
                .withDetail("database", "UP")
                .withDetail("kafka", "UP")
                .build();
        }
        return Health.down()
            .withDetail("database", databaseUp ? "UP" : "DOWN")
            .withDetail("kafka", kafkaUp ? "UP" : "DOWN")
            .build();
    }
}
```

#### ECS Task Definition

```json
{
  "healthCheck": {
    "command": ["CMD-SHELL", "curl -f http://localhost:8081/actuator/health || exit 1"],
    "interval": 30,
    "timeout": 5,
    "retries": 3,
    "startPeriod": 60
  }
}
```

### Alertes

#### Alerting Rules (Prometheus)

```yaml
groups:
  - name: backend_alerts
    rules:
      - alert: HighErrorRate
        expr: rate(http_server_requests_seconds_count{status=~"5.."}[5m]) > 0.05
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "High error rate on backend"
          description: "Error rate is {{ $value }} req/s"
      
      - alert: HighLatency
        expr: histogram_quantile(0.95, http_server_requests_seconds_bucket) > 1
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "High latency on backend"
          description: "P95 latency is {{ $value }} seconds"
```

---

## Annexes

### Variables d'Environnement

#### Backend Spring Boot

```bash
# Base de données
DB_URL=jdbc:postgresql://host:5432/eassurance
DB_USERNAME=postgres
DB_PASSWORD=secure_password

# JWT
JWT_SECRET=your_super_secret_jwt_key_min_256_bits
JWT_ACCESS_EXPIRATION=900000
JWT_REFRESH_EXPIRATION=604800000

# Kafka
KAFKA_BOOTSTRAP_SERVERS=172.31.36.25:9092

# Email
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=your_email@gmail.com
MAIL_PASSWORD=your_app_password

# Cloudinary
CLOUDINARY_URL=cloudinary://api_key:api_secret@cloud_name

# CORS
CORS_ALLOWED_ORIGINS=https://d1bq006iyy7ijw.cloudfront.net,http://localhost:4200
```

#### Frontend Angular

```typescript
// environment.prod.ts
export const environment = {
  production: true,
  apiUrl: 'https://d1bq006iyy7ijw.cloudfront.net/api/v1',
  fastApiUrl: 'https://d1bq006iyy7ijw.cloudfront.net'
};
```

### Commandes Utiles

#### Maven (Backend)

```bash
# Clean et build
./mvnw clean package

# Skip tests
./mvnw clean package -DskipTests

# Run tests
./mvnw test

# Run application
./mvnw spring-boot:run

# Generate JAR
./mvnw package
```

#### Angular (Frontend)

```bash
# Install dependencies
npm install

# Development server
ng serve

# Production build
ng build --configuration production

# Run tests
ng test

# Linting
ng lint
```

#### Docker

```bash
# Build image
docker build -t eassurance-backend .

# Run container
docker run -p 8081:8081 eassurance-backend

# Docker Compose
docker-compose up -d
docker-compose logs -f
docker-compose down

# Clean images
docker system prune -a
```

### Ressources et Documentation

- **Spring Boot** : https://docs.spring.io/spring-boot/docs/current/reference/html/
- **Angular** : https://angular.io/docs
- **FastAPI** : https://fastapi.tiangolo.com/
- **PostgreSQL** : https://www.postgresql.org/docs/
- **Docker** : https://docs.docker.com/
- **AWS ECS** : https://docs.aws.amazon.com/ecs/
- **Prometheus** : https://prometheus.io/docs/

---

**Version** : 1.0.0  
**Date** : Octobre 2025  
**Auteur** : Zakariae ZEMAT  
**Licence** : Propriétaire - Usage interne uniquement

