<div align="center">

# 🩸 Blood Bank Management System

**A full-stack web platform that connects blood donors, hospitals and blood bank administrators, from donor registration to emergency alerts.**

![Java](https://img.shields.io/badge/Java-17-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-4.0-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

</div>

---

## 📌 Overview

Blood banks often track donors, stock and hospital requests on paper or in disconnected spreadsheets, which slows things down when blood is needed urgently. This system brings all three groups onto one platform:

- **Donors** register, check their eligibility, book donation appointments and blood camps, and receive emergency alerts.
- **Hospitals** request blood by group, quantity and urgency, and follow each request to delivery.
- **Admins** manage inventory, approve requests, verify hospitals and send targeted emergency alerts to eligible donors.

## ✨ Key Features

| Area | What it does |
|---|---|
| 👤 Donor portal | Registration, profile, donation history, automatic 56-day eligibility check |
| 📅 Appointments & camps | Book donation appointments and blood-camp slots; admins approve or reject |
| 🏥 Hospital requests | Requests with urgency levels (Low → Critical) and status tracking (Pending → Approved → Delivered) |
| 🧪 Blood inventory | Blood units with collection and expiry dates, stock by blood group, low-stock alerts |
| 🚨 Emergency alerts | Notify eligible donors by blood group and location through in-app notifications, email and SMS (Twilio) |
| 🤖 Chatbot | Built-in assistant for common donor questions, with saved chat history |
| 🛡️ Admin dashboard | Statistics, hospital verification, donor records, admin management, PDF report export |

## 🛠️ Tech Stack

- **Backend:** Java 17, Spring Boot 4 (Web MVC, Data JPA, Mail), Maven
- **Frontend:** React 19, React Router 7, Axios, jsPDF
- **Database:** MySQL 8
- **Integrations:** Gmail SMTP (email), Twilio (SMS)

## 🏗️ Architecture

```
React frontend (:3000)  ──REST/JSON──▶  Spring Boot API (:8080)  ──JPA──▶  MySQL (:3306)
                                               │
                                               ├── Email (SMTP)
                                               └── SMS (Twilio)
```

The backend follows a layered structure: `Controller → Service → Repository → Model`.

## 🚀 Getting Started

### Prerequisites
- JDK 17+
- Node.js 18+ and npm
- MySQL 8+

### 1. Backend

```bash
cd backend

# Database settings (defaults: localhost, user "root", database "blood_bank")
export DB_USERNAME=root
export DB_PASSWORD=your_mysql_password

./mvnw spring-boot:run        # Windows: mvnw.cmd spring-boot:run
```

The API starts on **http://localhost:8080**. The `blood_bank` database is created on first run.
To create the first admin accounts, run `backend/setup-admins.sql` (see [docs/ADMIN_LOGIN_SETUP.md](docs/ADMIN_LOGIN_SETUP.md)).

### 2. Frontend

```bash
cd frontend
npm install
npm start
```

The app opens on **http://localhost:3000**.

### Optional: email and SMS
Email and SMS alerts are optional. See [docs/EMAIL_SETUP_GUIDE.md](docs/EMAIL_SETUP_GUIDE.md) and set `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` and `TWILIO_PHONE_NUMBER` for SMS.

## 📁 Project Structure

```
blood-bank-management-system/
├── backend/                     # Spring Boot REST API
│   └── src/main/java/backend/
│       ├── Config/              # CORS / web config
│       ├── Controller/          # REST endpoints
│       ├── Service/             # Business logic (eligibility, alerts, email, SMS, chatbot)
│       ├── Repository/          # Spring Data JPA repositories
│       └── Model/               # Entities and enums
├── frontend/                    # React app
│   └── src/
│       ├── components/          # Header, Sidebar, Footer, Chatbot
│       ├── componet/            # Dashboards, login, registration, profile
│       ├── pages/               # Public pages and admin pages
│       ├── services/            # API clients
│       └── utils/               # Validators, helpers, export
└── docs/                        # API reference and feature guides
```

## 📚 Documentation

- [API reference](docs/API_DOCUMENTATION.md)
- [System workflows](docs/SYSTEM_WORKFLOW.md)
- [Emergency notification system](docs/EMERGENCY_NOTIFICATION_SYSTEM.md)
- [Chatbot API](docs/CHATBOT_API.md)
- [Quick start guide](docs/QUICK_START_GUIDE.md)

## 👨‍💻 Author

**Saveen Thathsara**
[GitHub](https://github.com/SThathsara-u) · [LinkedIn](https://www.linkedin.com/in/saveen-thathsara-715a5b21a)

## 📄 License

Released under the [MIT License](LICENSE).
