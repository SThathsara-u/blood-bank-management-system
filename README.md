# Blood Bank Management System

A full-stack web application for managing blood donation and distribution. It connects three groups on one platform: blood donors, hospitals and blood bank administrators.

## Overview

Many blood banks still track donors, stock and hospital requests manually or across separate spreadsheets, which slows down the response when blood is urgently needed. This system centralises that work:

- **Donors** register, check their donation eligibility, book appointments and blood camps, and receive emergency requests.
- **Hospitals** submit blood requests by blood group, quantity and urgency, and track each request until delivery.
- **Administrators** manage blood inventory, approve requests, verify hospitals and notify eligible donors during emergencies.

## Features

- Donor registration, profiles and donation history
- Automatic eligibility check based on a 56-day interval between donations
- Appointment and blood camp booking with admin approval
- Blood unit inventory with collection and expiry dates, stock levels by blood group and low-stock alerts
- Hospital blood requests with urgency levels (Low, Medium, High, Critical) and status tracking
- Emergency notifications to eligible donors by blood group and location, through in-app notifications, email and SMS (Twilio)
- Donor help chatbot with saved conversation history
- Admin dashboard with statistics, hospital verification, donor records and PDF report export

## Technologies

| Layer | Technologies |
|---|---|
| Backend | Java 17, Spring Boot 4 (Web MVC, Data JPA, Mail), Maven |
| Frontend | React 19, React Router, Axios, jsPDF |
| Database | MySQL 8 |
| Integrations | SMTP email, Twilio SMS |

The backend follows a layered architecture (Controller, Service, Repository, Model) and exposes a REST API consumed by the React frontend.

## Getting started

### Requirements

- JDK 17 or later
- Node.js 18 or later
- MySQL 8

### Backend

~~~bash
cd backend
export DB_USERNAME=root
export DB_PASSWORD=your_mysql_password
./mvnw spring-boot:run
~~~

On Windows, use `mvnw.cmd spring-boot:run`. The API starts at `http://localhost:8080` and creates the `blood_bank` database on first run. To create the initial administrator accounts, run `backend/setup-admins.sql` (see [docs/ADMIN_LOGIN_SETUP.md](docs/ADMIN_LOGIN_SETUP.md)).

### Frontend

~~~bash
cd frontend
npm install
npm start
~~~

The application opens at `http://localhost:3000`.

### Optional configuration

Email and SMS notifications are optional. See [docs/EMAIL_SETUP_GUIDE.md](docs/EMAIL_SETUP_GUIDE.md) for email, and set `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` and `TWILIO_PHONE_NUMBER` to enable SMS.

## Project structure

~~~
backend/    Spring Boot REST API (controllers, services, repositories, models)
frontend/   React application (pages, components, API services, utilities)
docs/       API reference and feature documentation
~~~

## Documentation

- [API reference](docs/API_DOCUMENTATION.md)
- [System workflows](docs/SYSTEM_WORKFLOW.md)
- [Emergency notification system](docs/EMERGENCY_NOTIFICATION_SYSTEM.md)
- [Chatbot API](docs/CHATBOT_API.md)

## Author

Saveen Thathsara · [GitHub](https://github.com/SThathsara-u) · [LinkedIn](https://www.linkedin.com/in/saveen-thathsara-715a5b21a)

## License

This project is licensed under the [MIT License](LICENSE).
