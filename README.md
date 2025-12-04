# UCC Bus Station App

A full mobile application designed for the University of Cape Coast shuttle system.  
This app provides real-time bus tracking, ticket management, routes, live seat availability, and digital verification.

---

## 🚀 Features

### User Features
- Real-time bus tracking
- Live seat availability
- Ticket purchasing (Momo/Card)
- Route schedules & countdown timers
- In-app notifications (delays, cancellations)
- Lost & Found support
- Report issues to management
- Student verification via QR Code

---

## 🧩 Project Structure

UCC-Bus-Station-App/
├── backend/
│ ├── src/
│ │ ├── controllers/
│ │ ├── models/
│ │ ├── routes/
│ │ ├── middleware/
│ │ ├── utils/
│ │ └── config/
│ ├── tests/
│ ├── .env.example
│ ├── package.json
│ └── README.md
├── frontend/
│ ├── src/
│ │ ├── screens/
│ │ ├── components/
│ │ ├── hooks/
│ │ ├── navigation/
│ │ ├── assets/
│ │ │ ├── icons/
│ │ │ └── images/
│ ├── app.json
│ ├── package.json
│ └── README.md
├── designs/
│ ├── wireframes/
│ ├── ui-screens/
│ ├── typography/
│ ├── icons/
│ └── colors/
├── docs/
│ ├── architecture.md
│ ├── api-documentation.md
│ ├── database-schema.md
│ ├── project-rules.md
│ └── requirements.md
├── .gitignore
├── README.md
└── LICENSE


---

## 👥 Team Roles

### **Team Leader / Backend Lead** – *Eshan*  
### **Full-Stack Developer** – *Joel*  
### **Frontend Developer** – *Khaleel*  
### **Designers** – *Lubna & Baria*

---

## 🛠️ Tech Stack

### Frontend:
- React Native / Expo  
- Tailwind (NativeWind)  
- Axios

### Backend:
- Node.js  
- Express.js  
- MongoDB / Firebase  
- JWT Authentication  

---

## 🔀 Branching Strategy

We use **Feature Branch Workflow**.

### Branch naming:

feature/backend-auth-api
feature/frontend-login-screen
feature/design-dashboard-ui


---

## 🔥 Commit Message Format


Examples:

Backend: created tracking endpoint
Frontend: updated login UI
Design: added route map wireframes


---

## 🧪 Running Locally

### Backend:

```bash
cd backend
npm install
npm start

cd frontend
npm install
npx expo start
