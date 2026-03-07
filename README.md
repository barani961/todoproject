# TodoProj - Full Stack Todo Application

A modern full-stack Todo application built with Spring Boot backend and vanilla JavaScript frontend. Manage your tasks efficiently with secure JWT-based authentication.

## 📋 Features

- **User Authentication**: Secure registration and login with JWT tokens
- **Todo Management**: Create, read, update, and delete todos
- **User-Specific Tasks**: Each user sees only their own todos
- **REST API**: Well-documented endpoints with Spring Security
- **Database**: PostgreSQL for reliable data persistence
- **API Documentation**: Swagger UI for easy API exploration

## 🏗️ Project Structure

```
TodoProj/
├── TodoBackend/          # Spring Boot REST API backend
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/TodoProj/TodoProj/
│   │   │   │   ├── controller/         # REST endpoints
│   │   │   │   ├── service/           # Business logic
│   │   │   │   ├── models/            # Entity classes
│   │   │   │   ├── Repository/        # Data access
│   │   │   │   ├── utils/             # JWT utilities
│   │   │   │   ├── JwtFilter.java     # JWT authentication filter
│   │   │   │   ├── SecurityConfig.java # Spring Security config
│   │   │   │   └── TodoProjApplication.java  # Main app
│   │   │   └── resources/
│   │   │       └── application.properties    # Configuration
│   │   └── test/
│   ├── pom.xml                    # Maven dependencies
│   ├── DockerFile                 # Docker configuration
│   ├── mvnw & mvnw.cmd           # Maven Wrapper
│   └── HELP.md                    # Spring Boot references
│
├── TodoFrontend/        # Vanilla JavaScript frontend
│   ├── login.html       # Login page
│   ├── register.html    # Registration page
│   ├── todos.html       # Todo management page
│   ├── style.css        # Styling
│   └── script.js        # JavaScript logic
│
└── LICENSE              # MIT License
```

## 🚀 Quick Start

### Prerequisites

- **Java 17+** - [Download JDK](https://www.oracle.com/java/technologies/downloads/)
- **Maven** - Included (mvnw/mvnw.cmd)
- **PostgreSQL** - [Download](https://www.postgresql.org/download/)
- **Node.js/npm** (optional, for frontend serving)

### 1. Database Setup

```bash
# Create PostgreSQL database
createdb todo_db

# Or using psql
psql -U postgres
CREATE DATABASE todo_db;
```

### 2. Backend Setup & Run

```bash
cd TodoBackend

# Run with Maven Wrapper (Windows)
mvnw spring-boot:run

# Or using Maven (if installed globally)
mvn spring-boot:run

# Backend runs on http://localhost:8080
```

### 3. Frontend Setup & Run

```bash
cd TodoFrontend

# Option 1: Use Python's built-in server
python -m http.server 8000

# Option 2: Use Node.js http-server
npx http-server -p 8000

# Option 3: Use VS Code Live Server extension
# Right-click on login.html → Open with Live Server

# Frontend on http://localhost:8000 (or specified port)
```

## 🔐 Authentication

### Register
```bash
POST /auth/register
{
  "email": "user@example.com",
  "password": "your_password"
}
```

### Login
```bash
POST /auth/login
{
  "email": "user@example.com",
  "password": "your_password"
}
# Response contains JWT token
```

All authenticated requests require:
```
Authorization: Bearer <token>
```

## 📝 API Endpoints

### Todo Endpoints

**Get all todos**
```
GET /todo/v1/get
Headers: Authorization: Bearer <token>
```

**Create todo**
```
POST /todo/v1
Headers: Authorization: Bearer <token>
Body: {"title": "Task name", "isCompleted": false}
```

**Update todo**
```
PUT /todo/v1/{id}
Headers: Authorization: Bearer <token>
Body: {"isCompleted": true}
```

**Delete todo**
```
DELETE /todo/v1/{id}
Headers: Authorization: Bearer <token>
```

## 🐳 Docker Deployment

### Current Dockerfile Location
- **Path**: `TodoBackend/DockerFile`
- **Status**: ✅ Correctly placed
- **Note**: Pre-built JAR approach (requires `mvn clean package` first)

### Build Docker Image

```bash
# 1. Build the JAR file first
cd TodoBackend
mvn clean package

# 2. Build Docker image
docker build -t todo-app:latest -f DockerFile .

# 3. Run the container
docker run -d \
  --name todo-app \
  -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://host.docker.internal:5432/todo_db \
  -e SPRING_DATASOURCE_USERNAME=postgres \
  -e SPRING_DATASOURCE_PASSWORD=your_password \
  todo-app:latest
```

### Docker Compose (Recommended)

Create `docker-compose.yml` at project root:

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15-alpine
    container_name: todo-postgres
    environment:
      POSTGRES_DB: todo_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  backend:
    build:
      context: ./TodoBackend
      dockerfile: DockerFile
    container_name: todo-backend
    ports:
      - "8080:8080"
    environment:
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/todo_db
      SPRING_DATASOURCE_USERNAME: postgres
      SPRING_DATASOURCE_PASSWORD: postgres_password
    depends_on:
      - postgres
    restart: unless-stopped

  frontend:
    image: nginx:alpine
    container_name: todo-frontend
    ports:
      - "80:80"
    volumes:
      - ./TodoFrontend:/usr/share/nginx/html:ro
    depends_on:
      - backend

volumes:
  postgres_data:
```

**Run with Docker Compose:**
```bash
docker-compose up --build
```

## 🔧 Configuration

### Backend Properties
Edit `TodoBackend/src/main/resources/application.properties`:

```properties
# Server
server.port=8080

# Database
spring.datasource.url=jdbc:postgresql://localhost:5432/todo_db
spring.datasource.username=postgres
spring.datasource.password=your_password

# Hibernate
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

### Environment Variables (Docker)
- `SPRING_DATASOURCE_URL`
- `SPRING_DATASOURCE_USERNAME`
- `SPRING_DATASOURCE_PASSWORD`

## 📖 API Documentation

Once the backend is running, visit:
```
http://localhost:8080/swagger-ui.html
```

## 🧪 Testing

```bash
cd TodoBackend
mvn test
```

## 🛠️ Development

### Backend Development
- IDE: VS Code with Extension Pack for Java
- Build Tool: Maven
- Framework: Spring Boot 3.2.5
- Java: 17

### Frontend Development
- No build tools required
- Pure HTML/CSS/JavaScript
- REST API client library: Fetch API

## 📦 Dependencies

### Backend
- Spring Boot 3.2.5
- Spring Security with JWT
- Spring Data JPA
- PostgreSQL Driver
- Lombok
- Swagger/OpenAPI
- JUnit & Mockito (Testing)

### Frontend
- Vanilla JavaScript (ES6+)
- No frameworks or libraries required
- Browser's Fetch API for HTTP requests

## 🔐 Security Considerations

⚠️ **Before Production:**
1. Move database credentials to environment variables
2. Store JWT secret in secure configuration
3. Enable CORS only for trusted origins
4. Use HTTPS/TLS
5. Implement rate limiting
6. Add input validation on backend
7. Use strong password hashing (BCrypt already implemented)

## 🐛 Troubleshooting

### Backend won't start
```
Error: Could not connect to PostgreSQL
Solution: Ensure PostgreSQL is running and credentials are correct in application.properties
```

### Frontend can't reach API
```
Error: CORS error or connection refused
Solution: Check if backend is running on http://localhost:8080
```

### Docker container errors
```
Solution 1: Check logs with: docker logs container_name
Solution 2: Ensure all environment variables are set correctly
Solution 3: Verify network connectivity between containers
```

## 📄 License

MIT License - See [LICENSE](LICENSE) file for details

## 👤 Author

**barani**

## 🤝 Contributing

Feel free to fork and submit pull requests for any improvements.

---

**Last Updated**: March 2026
