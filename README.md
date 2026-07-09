# Vehicle Insurance Management System

A full-stack vehicle insurance management application built using a **microservices architecture** with Spring Boot backend services and a React frontend.

## 🔗 Live Demo

Frontend: [https://vehicle-insurance-app.onrender.com](https://vehicle-insurance-app-vpcb.onrender.com/)

## 🏗️ Architecture

This project follows a microservices architecture with independent, loosely-coupled services communicating through a service registry and API gateway.

## 🛠️ Tech Stack

**Backend:**
- Java, Spring Boot
- Spring Cloud Netflix Eureka (Service Discovery)
- Spring Cloud Gateway (API Gateway)
- Maven

**Frontend:**
- React.js
- JavaScript (ES6+)
- CSS

## ✨ Features

- User registration and authentication
- Policy creation and management
- Claim submission and tracking
- Centralized routing through API Gateway
- Dynamic service discovery via Eureka

## 🚀 Getting Started (Run Locally)

### Prerequisites
- Java 17+ and Maven installed
- Node.js and npm installed

### Backend Setup
Run each service in the following order:

```bash
cd backend/cms-service-registry
mvn spring-boot:run
```

Then start the remaining services (in separate terminals):
```bash
cd backend/cms-api-gateway
mvn spring-boot:run

cd backend/cms-user-service
mvn spring-boot:run

cd backend/cms-policy-service
mvn spring-boot:run

cd backend/cms-claim-service
mvn spring-boot:run
```

### Frontend Setup
```bash
cd frontend/cms-frontend
npm install
npm start
```

The app will run at `http://localhost:3000`

## 📌 Ports

| Service | Port |
|---|---|
| Service Registry | 8711 |
| API Gateway | *(add port)* |
| User Service | *(add port)* |
| Policy Service | *(add port)* |
| Claim Service | *(add port)* |
| Frontend | 3000 |

## 👩‍💻 Author

**Priya Yadav**  
GitHub: [@priyayadav1717](https://github.com/priyayadav1717)
