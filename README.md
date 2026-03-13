Dockerized Todo Application

A full-stack Todo Management Application built using Spring Boot, PostgreSQL, and a static HTML/CSS/JavaScript frontend.
The entire system is containerized using Docker and Docker Compose, allowing the application to run with a single command.

This project demonstrates how to deploy a multi-service application using containers while keeping the services isolated and easily reproducible.

Project Architecture

The application consists of three main services:

The application runs as three independent containers connected through Docker Compose. The browser communicates with the frontend container, which then interacts with the backend API. The backend stores data in PostgreSQL.

                +---------------------+
                |      Browser        |
                |  http://localhost   |
                +----------+----------+
                           |
                           v
                +---------------------+
                |   Frontend (Nginx)  |
                |   Container         |
                |   Port 3000         |
                +----------+----------+
                           |
                           v
                +---------------------+
                |  Spring Boot API    |
                |  Backend Container  |
                |  Port 8080          |
                +----------+----------+
                           |
                           v
                +---------------------+
                |   PostgreSQL DB     |
                |   Container         |
                |   Port 5432         |
                +---------------------+

Each component runs in its own container and communicates through the Docker network.

Technologies Used

Backend:

Java 17
Spring Boot
Spring Data JPA
PostgreSQL
Maven

Frontend:

HTML
CSS
JavaScript

DevOps / Infrastructure
Docker
Docker Compose
Nginx

Project Structure
TODO
│
├── docker-compose.yml
├── LICENSE
│
├── TodoBackend
│ ├── Dockerfile
│ ├── pom.xml
│ ├── mvnw
│ ├── mvnw.cmd
│ │
│ ├── src
│ │ ├── main
│ │ └── test
│ │
│ ├── target
│ │
│ └── .mvn
│
└── TodoFrontend
├── Dockerfile
├── index.html
├── register.html
├── todos.html
├── script.js
└── style.css

Prerequisites

Make sure the following are installed on your system:

Docker
Docker Compose
Java 17+

Maven (optional if using Maven Wrapper)

How to Run the Application
1 Clone the repository
git clone https://github.com/barani961/todoproject.git
cd todoproject
2 Build the Spring Boot application

Navigate to the backend folder and create the JAR file.

Windows:

cd TodoBackend
mvnw.cmd clean package -DskipTests
cd ..

Linux / Mac:

cd TodoBackend
./mvnw clean package -DskipTests
cd ..

This will generate the compiled JAR file inside:

TodoBackend/target/
3 Start the containers

Run Docker Compose from the project root:

docker compose up --build

Docker will start three containers:

PostgreSQL database

Spring Boot backend

Frontend served via Nginx

4 Access the application

Open your browser and visit:

Frontend:

http://localhost:3000

Backend API:

http://localhost:8080
Authentication Flow

User registers using register.html

User logs in using login.html

Backend returns a JWT token

Token is stored in localStorage

Authenticated requests include the token for accessing protected endpoints

API Endpoints

Authentication

POST /auth/register
POST /auth/login

Todos

GET /todos
POST /todos
PUT /todos/{id}
DELETE /todos/{id}
Stopping the Application

To stop running containers:

docker compose down

To remove containers and volumes:

docker compose down -v
