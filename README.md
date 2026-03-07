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

- **Java 21** - [Download JDK 21](https://www.oracle.com/java/technologies/downloads/#java21)
- **Maven** - Included (mvnw/mvnw.cmd)
- **PostgreSQL** - [Download](https://www.postgresql.org/download/)
- **Node.js/npm** (optional, for frontend serving)
- **Docker & Docker Compose** (for containerized deployment)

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

## 🐳 Docker Deployment (Easiest Way)

### What is Docker?
Docker packages your entire application (Java, database, frontend) into containers that run identically on any computer.

### Files Included
- **`TodoBackend/DockerFile`** ✅ Ready to use (Java 21, multi-stage build)
- **`docker-compose.yml`** ✅ Ready to use (database + backend + frontend)

### 🚀 Run on Any Computer (Mac, Linux, Windows)

#### Prerequisites for Docker Setup:
1. Install **Docker Desktop** - [Download here](https://www.docker.com/products/docker-desktop)
2. That's it! No Java, PostgreSQL, or Node.js needed!

#### Complete Docker Setup (All-in-One)

**Step 1: Clone/Copy the entire project to the other computer**
```bash
# Copy the TodoProj folder to another computer
# Or clone from Git
git clone <your-repo-url>
cd TodoProj
```

**Step 2: Start everything with one command**
```bash
# Run from project root directory
docker-compose up --build
```

That's it! Wait for the output to show:
```
backend  ✓ Running on http://localhost:8080
frontend ✓ Running on http://localhost
postgres ✓ Database ready
```

**Step 3: Access the application**
- **Frontend**: Open browser → `http://localhost`
- **Backend API**: `http://localhost:8080`
- **API Docs**: `http://localhost:8080/swagger-ui.html`

**Step 4: Stop everything**
```bash
# Press Ctrl+C in terminal, or run:
docker-compose down
```

---

### What Docker Compose Does
The `docker-compose.yml` file automatically:
- ✅ Downloads PostgreSQL database (runs in container)
- ✅ Builds your Spring Boot backend (from DockerFile)
- ✅ Starts Nginx web server for frontend
- ✅ Connects all 3 services together
- ✅ Creates persistent database storage

**No manual setup needed!**

---

### Troubleshooting Docker

**"Cannot connect to Docker daemon"**
- Ensure Docker Desktop is running

**"Port 8080 already in use"**
```bash
# Change ports in docker-compose.yml
# Backend port: change 8080:8080 to 9000:8080
```

**"Database not connecting"**
- Wait 10 seconds for PostgreSQL to start
- Check logs: `docker-compose logs postgres`

**View logs of running containers**
```bash
docker-compose logs -f backend  # Backend logs
docker-compose logs -f postgres # Database logs
```

---

### Alternative: Manual Docker Build (If You Prefer)

```bash
# 1. Build Docker image
cd TodoBackend
docker build -t todo-app:latest -f DockerFile .

# 2. Run PostgreSQL container
docker run -d --name todo-db \
  -e POSTGRES_DB=todo_db \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres_password \
  -p 5432:5432 \
  postgres:15-alpine

# 3. Run application
docker run -d --name todo-app \
  -p 8080:8080 \
  -e SPRING_DATASOURCE_URL=jdbc:postgresql://todo-db:5432/todo_db \
  -e SPRING_DATASOURCE_USERNAME=postgres \
  -e SPRING_DATASOURCE_PASSWORD=postgres_password \
  --link todo-db:postgres \
  todo-app:latest
```

---

## 🐳 Current Dockerfile Details

### Location & Status
- **Path**: `TodoBackend/DockerFile` ✅ Correct
- **Java Version**: 21 ✅ Updated
- **Type**: Multi-stage build (efficient)

### Dockerfile Explanation
```dockerfile
# Stage 1: Build stage (Maven compiles the code)
FROM maven:3.9-eclipse-temurin-21 AS builder
WORKDIR /build
COPY pom.xml .          # Copy project config
COPY src ./src          # Copy source code
RUN mvn clean package   # Build JAR file

# Stage 2: Runtime stage (Only Java runtime needed)
FROM eclipse-temurin:21-jre-alpine  # Lightweight Java 21
WORKDIR /app
COPY --from=builder /build/target/*.jar app.jar
EXPOSE 8080             # Port the app uses
ENTRYPOINT ["java", "-jar", "app.jar"]  # Start the app
```

**Benefits:**
- ✅ Automatic build (no pre-compiling needed)
- ✅ Final image is small (only Java runtime)
- ✅ Works everywhere (Windows, Mac, Linux)

### Old vs New Dockerfile

| Feature | Old | New |
|---------|-----|-----|
| Java Version | 17 | 21 |
| Requires pre-build | Yes | No |
| Build stage | Single | Multi-stage |
| Image size | Large | Smaller |
| Portable | Limited | Full |

---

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
- Java: 21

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
