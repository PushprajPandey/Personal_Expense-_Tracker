# 📊 PennyPilot — Scalable Web App with Authentication & Dashboard

A modern, secure, and scalable full-stack web application built as part of a Frontend Developer Intern assignment. PennyPilot demonstrates authentication, protected dashboards, CRUD operations, frontend–backend integration, and production-ready project structure.

---

## 📝 Assignment Alignment

This project satisfies all the assignment requirements:

| Requirement                  | Implemented                |
| ---------------------------- | -------------------------- |
| React-based frontend         | ✅ React.js                |
| Responsive UI                | ✅ Material UI + Bootstrap |
| Auth (JWT)                   | ✅ Register/Login/Logout   |
| Protected routes             | ✅ Dashboard protected     |
| Backend APIs                 | ✅ Node.js + Express       |
| Database                     | ✅ MongoDB                 |
| CRUD operations              | ✅ Transactions            |
| Password hashing             | ✅ bcrypt                  |
| JWT middleware               | ✅ Implemented             |
| Error handling & validation  | ✅ Yes                     |
| Modular & scalable structure | ✅ Yes                     |

---

## ✨ Core Features

### 👤 Authentication

- User registration and login with JWT
- Secure password hashing using bcrypt
- Protected dashboard routes
- Logout flow

### 📊 Dashboard

- Displays logged-in user profile
- CRUD operations on Transactions (sample entity)
- Search & filter transactions
- Responsive and clean UI

### 🔐 Security

- Password hashing (bcrypt)
- JWT token authentication middleware
- Protected API routes
- Input validation on client and server

### ⚙️ Scalability-Oriented Architecture

- Layered backend (routes, controllers, models)
- Centralized API handling
- Modular React components
- Easily extendable

---

## 🛠️ Tech Stack

**Frontend**

- React.js
- Material UI
- Bootstrap
- Axios

**Backend**

- Node.js
- Express.js
- MongoDB
- Mongoose

**Auth & Security**

- JWT
- bcrypt

---

## 🚀 Getting Started

### Prerequisites

- Node.js
- MongoDB (local or Atlas)

### Installation

#### 1. Clone repository

````bash
git clone https://github.com/yourusername/pennypilot.git
cd pennypilot
2. Setup Backend
bash
Copy code
cd backend
npm install
Create .env file:

env
Copy code
MONGO_URL=your_mongodb_connection_string
JWT_SECRET=your_secret
PORT=5000
Start backend:

#### 3. Setup Frontend
```bash
cd frontend
npm install
npm start
````

App runs at: `http://localhost:3000`

## 📁 Project Structure

```
pennypilot/
├── backend/
│   ├── controllers/
│   ├── models/
│   ├── middleware/
│   ├── routes/
│   └── app.js
│
└── frontend/
    ├── src/
    │   ├── components/
    │   ├── pages/
    │   ├── services/
    │   └── utils/
    └── public/
```

---

## 🔌 API Endpoints

### Authentication

- `POST /api/auth/register`
- `POST /api/auth/login`
- `POST /api/auth/logout`

### Profile

- `GET /api/user/profile`
- `PUT /api/user/profile`

### Transactions

- `GET /api/transactions`
- `POST /api/transactions`
- `PUT /api/transactions/:id`
- `DELETE /api/transactions/:id`

## 📈 Scalability Notes

- Frontend deployable on Vercel / Netlify with CDN
- Backend can be containerized with Docker
- Can be deployed on AWS/GCP
- Redis can be added for caching
- Microservices possible later

## 📬 Deliverables Checklist

- ✅ Frontend + Backend
- ✅ JWT authentication
- ✅ Dashboard with CRUD
- ✅ API documentation
- ✅ Scalable structure
- ✅ Security best practices

## 👨‍💻 Author

**Pushpraj Pandey**
