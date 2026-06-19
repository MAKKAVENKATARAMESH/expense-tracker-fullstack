# 💰 Expense Tracker — Full Stack Application

A full stack web application to track daily expenses, built with **Java Spring Boot**, **PostgreSQL**, and **React**. Users can add, view, and delete expenses with real-time total calculation and category-based organization.

---

## 🚀 Live Demo

> Run locally — see [Setup Instructions](#-setup-instructions) below.

---

## 🛠️ Tech Stack

**Backend**
- Java 21
- Spring Boot 3.5
- Spring Data JPA (Hibernate)
- PostgreSQL 16
- Maven

**Frontend**
- React 18
- Vite
- CSS3 (custom responsive design)

**Tools**
- IntelliJ IDEA
- VS Code
- Postman
- Git & GitHub

---

## ✨ Features

- ➕ Add new expenses with title, amount, category, date, and description
- 📋 View all expenses in a clean, organized table
- 🗑️ Delete expenses instantly
- 💵 Real-time total expense calculation
- 🏷️ Color-coded category badges (Food, Travel, Bills, Shopping, Other)
- 📱 Responsive UI with smooth animations
- 🔌 RESTful API architecture with proper layered design (Controller → Service → Repository)

---

## 📂 Project Structure

```
expense-tracker-fullstack/
│
├── backend/                          # Spring Boot REST API
│   └── src/main/java/com/ramesh/expense_tracker/
│       ├── Expense.java              # Entity / Model
│       ├── ExpenseRepository.java    # Data Access Layer (JPA)
│       ├── ExpenseService.java       # Business Logic Layer
│       ├── ExpenseController.java    # REST API Endpoints
│       └── ExpenseTrackerApplication.java
│
└── frontend/                         # React Application
    └── src/
        ├── App.jsx                   # Main component
        ├── App.css                   # Styling
        └── main.jsx
```

---

## 🔌 API Endpoints

| Method | Endpoint              | Description           |
|--------|------------------------|------------------------|
| GET    | `/api/expenses`        | Get all expenses      |
| GET    | `/api/expenses/{id}`   | Get expense by ID     |
| POST   | `/api/expenses`        | Add a new expense     |
| PUT    | `/api/expenses/{id}`   | Update an expense     |
| DELETE | `/api/expenses/{id}`   | Delete an expense     |

**Sample Request Body (POST):**
```json
{
  "title": "Lunch",
  "amount": 150.00,
  "category": "Food",
  "date": "2026-06-19",
  "description": "Team lunch"
}
```

---

## ⚙️ Setup Instructions

### Prerequisites
- Java JDK 21
- Node.js 20+
- PostgreSQL 16
- Maven (included via wrapper)

### Backend Setup

1. Navigate to the backend folder:
   ```bash
   cd backend
   ```
2. Create a PostgreSQL database named `expense_tracker`
3. Update `src/main/resources/application.properties` with your PostgreSQL username and password:
   ```properties
   spring.datasource.url=jdbc:postgresql://localhost:5432/expense_tracker
   spring.datasource.username=postgres
   spring.datasource.password=YOUR_PASSWORD
   ```
4. Run the application:
   ```bash
   ./mvnw spring-boot:run
   ```
5. Backend will start on `http://localhost:8080`

### Frontend Setup

1. Navigate to the frontend folder:
   ```bash
   cd frontend
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Frontend will start on `http://localhost:5173`

---

## 🧠 What I Learned

- Building a layered Spring Boot architecture (Controller → Service → Repository)
- Connecting Java applications to PostgreSQL using Spring Data JPA
- Designing and consuming REST APIs
- State management and side effects in React using `useState` and `useEffect`
- Connecting a React frontend to a Java backend using the Fetch API
- Using Git and GitHub for version control

---

## 📌 Future Improvements

- [ ] Add Update/Edit expense functionality in the UI
- [ ] Add user authentication (Login/Signup)
- [ ] Add monthly/category-wise expense charts
- [ ] Deploy backend and frontend to the cloud

---

## 👤 Author

**Venkata Ramesh Makka**
- 📧 rameshrammy392@gmail.com
- 💼 [LinkedIn](https://linkedin.com)

---

⭐ If you found this project useful, consider giving it a star!
