# 🧩 Realtime Collaborative Editor

The **Realtime Collaborative Editor** is a web-based application that allows multiple users to create, edit, and share text simultaneously in real-time.  
It provides secure room-based collaboration using **WebSockets**, enabling low-latency synchronization between clients.  
Built using **React.js** for the frontend and **Node.js + Express + WebSocket** for the backend, this project demonstrates modern web engineering and cloud deployment practices.

## 🚀 Features

✅ Real-time text synchronization between multiple users  
✅ Secure, password-protected rooms  
✅ Create or join rooms with custom IDs  
✅ Live user presence tracking  
✅ Exit and reconnect functionality  
✅ Automatic cleanup of inactive rooms  
✅ Fully deployed on **Render** (backend) and **Vercel** (frontend)

## 🏗️ Tech Stack

| Layer | Technology |
|-------|-------------|
| **Frontend** | React.js, Vite, CSS3 |
| **Backend** | Node.js, Express.js, WebSocket (WS) |
| **Hosting** | Vercel (Frontend), Render (Backend) |
| **Version Control** | Git + GitHub |
| **Design Tools** | Figma, Mermaid.js, FigJam |

## ⚙️ Installation & Setup

### 1️⃣ Clone the repository
```bash
git clone https://github.com/dheeraj7saini/realtime-collab-editor.git
cd realtime-collab-editor
```

### 2️⃣ Backend Setup
```bash
cd backend
npm install
npm run dev
```

Backend will start on **http://localhost:3000**

### 3️⃣ Frontend Setup
```bash
cd ../frontend
npm install
```
Create a `.env` file inside the `frontend/` folder and add:
```
VITE_SOCKET_URL=ws://localhost:3000
```
Run the frontend:
```bash
npm run dev
```
Frontend will start on **http://localhost:5173**

## 🧠 How It Works

- Each user connects to the backend via **WebSocket**.  
- Users can **create** or **join** rooms using a unique Room ID and password.  
- All edits are broadcast in real-time to all users in the same room.  
- Room data is stored temporarily in memory and cleared when inactive.

## 👨‍💻 Author

**Dheeraj Saini**  
💼 [GitHub](https://github.com/dheeraj7saini)  
📧 dheeraj7saini@gmail.com
