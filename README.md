# Secure Banking API

A secure banking API built with Spring Boot, secured with Keycloak OAuth2/JWT authentication, and backed by MariaDB database.

## 🚀 Features

- **OAuth2/JWT Authentication** via Keycloak
- **Role-based Access Control** with Spring Security
- **RESTful API** for banking operations
- **Customer Management** with self-service and admin endpoints
- **MariaDB Database** integration with JPA/Hibernate
- **Comprehensive Security** with method-level authorization

## 🛠️ Tech Stack

- **Build Tool**: Gradle
- **Framework**: Spring Boot
- **Security**: Spring Security + Keycloak OAuth2
- **Database**: MariaDB
- **ORM**: JPA/Hibernate
- **Authentication**: JWT tokens
- **Architecture**: Clean Architecture with Hexagonal pattern

## 📋 Prerequisites

Before running this application, ensure you have:

- Java 17 or higher
- MariaDB 10.x
- Keycloak 20.x or higher
- Gradle 7.x+ (or use included wrapper)

## 🔧 Configuration

### Environment Setup

1. **MariaDB Database**
   ```sql
   CREATE DATABASE secure_banking_db;
   ```

2. **Keycloak Realm**
    - Create a realm named `securebank`
    - Create a client named `secure-banking-api`
    - Configure appropriate roles and users

### Application Configuration

The application runs on port **9091** with context path `/secure-banking-api`.

**Key Configuration Properties:**
- **Server Port**: 9091
- **Context Path**: `/secure-banking-api`
- **Database**: MariaDB on localhost:3307
- **Keycloak**: localhost:8080/realms/securebank

## 🚀 Quick Start Guide

### 1. Clone and Setup
```bash
git clone <your-repository-url>
cd secure-banking-api
```

### 2. Start Dependencies
```bash
# Start MariaDB
docker run -d --name mariadb \
  -e MYSQL_ROOT_PASSWORD=mariadb \
  -e MYSQL_DATABASE=secure_banking_db \
  -p 3307:3306 \
  mariadb:latest

# Start Keycloak
docker run -d --name keycloak \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  -p 8080:8080 \
  quay.io/keycloak/keycloak:latest start-dev
```

### 3. Configure Services
```bash
# Initialize database
mysql -h localhost -P 3307 -u root -p < src/main/resources/db/create_sql_server_db.sql

# Import Keycloak realm (after Keycloak starts)
# Use the realm export file: src/main/resources/keycloak/secure-realm-export.json
```

### 4. Run Application
```bash
./gradlew bootRun
```

### 5. Test API
Import the Postman collection and start testing:
```
src/main/resources/postman/Security with Keycloak.postman_collection.json
```

## 🚀 Running the Application

### 1. Start Dependencies

```bash
# Start MariaDB (port 3307)
docker run -d --name mariadb \
  -e MYSQL_ROOT_PASSWORD=mariadb \
  -e MYSQL_DATABASE=secure_banking_db \
  -p 3307:3306 \
  mariadb:latest

# Start Keycloak (port 8080)
docker run -d --name keycloak \
  -e KEYCLOAK_ADMIN=admin \
  -e KEYCLOAK_ADMIN_PASSWORD=admin \
  -p 8080:8080 \
  quay.io/keycloak/keycloak:latest start-dev
```

### 2. Initialize Database

Run the SQL script to create the database schema:

```bash
# Connect to MariaDB and run the schema creation script
mysql -h localhost -P 3307 -u root -p < src/main/resources/db/create_sql_server_db.sql
```

Or execute the SQL file `src/main/resources/db/create_sql_server_db.sql` using your preferred database client.

### 2. Configure Keycloak

#### Option A: Manual Configuration
1. Access Keycloak Admin Console: http://localhost:8080
2. Create realm: `securebank`
3. Create client: `secure-banking-api`
4. Create roles:
    - `CUSTOMER_VIEWER`
    - `CUSTOMER_ADMIN`
    - `PROFILE_UPDATER`
5. Create users and assign roles

#### Option B: Import Realm Configuration
Use the provided realm export file for quick setup:
```bash
# Import the realm configuration
# Located at: src/main/resources/keycloak/secure-realm-export.json
```

**💡 Tip**: You can import the provided Postman collection (`src/main/resources/postman/Security with keycloak.postman_collection.json`) to test the API endpoints with pre-configured requests.

### 3. Start the Application

Using Gradle:
```bash
./gradlew bootRun
```

Or using Gradle wrapper on Windows:
```bash
gradlew.bat bootRun
```

The API will be available at: `http://localhost:9091/secure-banking-api`

## 📚 API Endpoints

### Base URL
```
http://localhost:9091/secure-banking-api/api/v1
```

### Customer Endpoints

| Method | Endpoint | Description | Required Role |
|--------|----------|-------------|---------------|
| GET | `/customers` | Get all customers | `CUSTOMER_VIEWER` |
| GET | `/customers/me` | Get current user's data | `CUSTOMER_VIEWER` |
| GET | `/customers/{email}/email` | Get customer by email | `CUSTOMER_VIEWER` |
| GET | `/customers/{customerId}` | Get customer by ID | `CUSTOMER_VIEWER` |
| PUT | `/customers/{customerId}/profile` | Update customer profile | `PROFILE_UPDATER` |

### Authentication

All endpoints require a valid JWT token from Keycloak. Include the token in the Authorization header:

```
Authorization: Bearer <your-jwt-token>
```

## 🔐 Security Features



### Self-Service Security

Users can only access their own data through:
- `/customers/me` endpoint (automatic self-access)
- Security service validates user identity from JWT token

## 🏗️ Project Structure

```
secure-banking-api/
├── .gradle/                    # Gradle wrapper and cache
├── gradle/                     # Gradle wrapper files
├── src/
│   ├── main/
│   │   ├── java/              # Java source code
│   │   └── resources/
│   │       ├── db/
│   │       │   └── create_sql_server_db.sql  # Database schema
│   │       ├── graphql/       # GraphQL schema files
│   │       ├── keycloak/
│   │       │   └── secure-realm-export.json # Keycloak realm configuration
│   │       ├── postman/
│   │       │   └── Security with Keycloak.postman_collection.json
│   │       └── application.yml # Application configuration
│   └── test/                  # Test source code
├── build.gradle              # Gradle build configuration
├── gradlew                   # Gradle wrapper script (Unix)
├── gradlew.bat              # Gradle wrapper script (Windows)
├── settings.gradle          # Gradle settings
├── .gitattributes           # Git attributes
├── .gitignore              # Git ignore rules
└── HELP.md                 # Additional help documentation
```

### Java Package Structure
```
src/main/java/com/iogui/securebank/secure_banking_api/
├── application/
│   ├── dto/                    # Data Transfer Objects
│   ├── ports/                  # Use Case Interfaces
│   └── usecases/              # Business Logic Implementation
├── domain/                     # Domain Entities
├── infrastructure/
│   ├── adapters/
│   │   ├── input/             # REST Controllers
│   │   └── output/            # Database Repositories
│   └── configuration/         # Spring Configuration
└── SecureBankingApiApplication.java
```

## 🧪 Testing

### Using Postman Collection

The project includes a pre-configured Postman collection at:
```
src/main/resources/postman/Security with keycloak.postman_collection.json
```

**To use the collection:**
1. Import the collection into Postman
2. Configure environment variables for your Keycloak setup
3. Get authentication tokens and test all endpoints

### Manual Testing

#### Get JWT Token from Keycloak

```bash
curl -X POST http://localhost:8080/realms/securebank/protocol/openid-connect/token \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "client_id=secure-banking-api" \
  -d "username=your-username" \
  -d "password=your-password" \
  -d "grant_type=password"
```

### Test API Endpoints

```bash
# Get your own customer data
curl -H "Authorization: Bearer <token>" \
  http://localhost:9091/secure-banking-api/api/v1/customers/me

# Get all customers (admin only)
curl -H "Authorization: Bearer <token>" \
  http://localhost:9091/secure-banking-api/api/v1/customers
```

## 📁 Important Files

| File | Purpose |
|------|---------|
| `src/main/resources/application.yml` | Main application configuration |
| `src/main/resources/db/create_sql_server_db.sql` | Database schema creation script |
| `src/main/resources/keycloak/secure-realm-export.json` | Keycloak realm configuration export |
| `src/main/resources/postman/Security with Keycloak.postman_collection.json` | Postman collection for API testing |
| `build.gradle` | Gradle build configuration and dependencies |
| `gradlew` / `gradlew.bat` | Gradle wrapper scripts for cross-platform builds |

## 🔧 Build Commands

```bash
# Build the project
./gradlew build

# Run tests
./gradlew test

# Clean build
./gradlew clean build

# Generate JAR file
./gradlew bootJar

# Run the application
./gradlew bootRun
```

The application includes debug logging for Spring Security. Check logs for:
- Authentication attempts
- Authorization decisions
- JWT token validation
- Access control violations

## 🔍 Debugging

You can override configuration using environment variables:

```bash
export SERVER_PORT=9091
export SPRING_DATASOURCE_URL=jdbc:mariadb://localhost:3307/secure_banking_db
export SPRING_DATASOURCE_USERNAME=root
export SPRING_DATASOURCE_PASSWORD=mariadb
export KEYCLOAK_JWK_SET_URI=http://localhost:8080/realms/securebank/protocol/openid-connect/certs
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support and questions:
- Check the logs for detailed error messages
- Verify Keycloak realm and client configuration
- Ensure database connectivity
- Validate JWT token format and claims

## 🔄 Development Workflow

1. **Database Changes**: Update entity classes and let Hibernate handle schema
2. **New Endpoints**: Add controller methods with appropriate security annotations
3. **Role Changes**: Update Keycloak realm configuration
4. **Testing**: Use Postman or curl with valid JWT tokens