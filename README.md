
# 🏥 Sentinel Health – Smarter Queues, Faster Care

Sentinel Health is a full-stack healthcare web application designed to reduce hospital waiting times using smart appointment booking and real-time queue tracking.

Patients can book doctor appointments, receive digital token numbers, track live queues, and arrive at the hospital only when their turn is near.

Built as a hackathon-ready prototype to demonstrate how technology can improve hospital efficiency and patient experience.

---

## 🚀 Features

### 📅 Smart Appointment Booking
- Search hospitals and doctors
- Choose consultation slots
- Generate digital token numbers
- View estimated waiting time

### 🎫 Real-Time Queue Tracking
- Current token being served
- Upcoming tokens
- Patients ahead
- Estimated waiting time

### 🗺️ Hospital Search with Map
- Find nearby hospitals
- Filter by specialization
- Interactive hospital map (Leaflet.js)

### 👤 Patient Dashboard
- View appointments
- Track active tokens
- Store medical records
- Manage prescriptions

### 🩺 Doctor Dashboard
- View patient queue
- Call next token
- Write prescriptions
- Track consultation progress

### 🏥 Admin Panel
- Manage doctors
- Manage hospitals
- Control schedules
- Monitor queues

### 💊 Pharmacy Module
- Prescription sent after consultation
- Medicines prepared before arrival

### 💳 Fake Payment Gateway
Demo payment support for:
- Card
- UPI
- Net Banking

---

## 🛠 Tech Stack

Frontend
- HTML
- CSS
- JavaScript
- Leaflet.js

Backend
- Node.js
- Express.js

Database
- MongoDB

Real-time communication
- Socket.io

---

## 📂 Project Structure

sentinel-health
│
├── frontend.html
├── backend/
│   ├── server.js
│   ├── routes/
│   ├── controllers/
│   ├── models/
│   └── package.json
└── README.md

---

## ⚙️ Running the Project

1. Start MongoDB

mongodb://127.0.0.1:27017/sentinel_health

2. Start backend

cd backend
npm install
npm start

Server runs on:
http://localhost:5000

3. Open frontend

Open frontend.html in your browser

or run

npx serve .

---

## 🧪 Demo Users

Patient: Rahul Verma  
Doctor: Dr. Arjun Mehta  
Admin: Hospital Administrator

---

## 📊 Problem

Patients often spend 1–3 hours waiting in hospital queues.  
Sentinel Health reduces waiting time using digital tokens and live queue tracking.

---

## 🌍 Future Improvements

- AI wait time prediction
- SMS / WhatsApp alerts
- Mobile application
- Hospital analytics dashboard
- Electronic health record integration

---

## 📜 License

MIT License
