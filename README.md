# 🌾 AgriGovernment – Agriculture Management Platform

AgriGovernment is a full-stack web platform for agriculture ministries, rural development boards and government agencies to manage agricultural policies, rural development programs and compliance.

Farmers can register, apply for government schemes and track their benefits. Administrators and officers can review applications, monitor compliance and manage rural projects.

---

## ✨ Features

### 👨‍🌾 Farmer
- Register and log in securely
- Browse and apply for agricultural schemes
- Track application status and benefits received

### 🛡️ Admin / Officer
- Create and manage schemes and policies
- Review, approve or reject farmer applications
- Monitor compliance and manage rural development projects
- Dashboard with an overview of applications and schemes

---

## 🛠️ Tech Stack

| Layer      | Technologies |
|------------|--------------|
| Frontend   | React.js, JavaScript, HTML5, CSS3 <!-- edit: add Tailwind/MUI/Redux if used --> |
| Backend    | Java, Spring Boot, Spring Data JPA <!-- edit: add Spring Security if used --> |
| Database   | MySQL <!-- edit: change if you used PostgreSQL etc. --> |
| API        | RESTful APIs |
| Tools      | Git, GitHub, Postman, Maven |

---

## 📁 Project Structure

```
AgriGovernment/
├── Backend/     # Spring Boot REST API
└── Frontend/    # React application
```

---

## 🚀 Getting Started

### Prerequisites
- Java 17+
- Node.js 18+ and npm
- MySQL
- Maven

### Backend Setup
```bash
cd AgriGovernment/Backend
# Update database credentials in src/main/resources/application.properties
mvn spring-boot:run
```
Backend runs on `http://localhost:8080`

### Frontend Setup
```bash
cd AgriGovernment/Frontend
npm install
npm start
```
Frontend runs on `http://localhost:3000`

---

## 📬 Contact

**Ayush Dev Gupta**
GitHub: [@Ayushdevgupta](https://github.com/Ayushdevgupta)
<!-- LinkedIn: add your profile link -->
