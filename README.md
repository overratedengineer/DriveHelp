# DriveHelp 🎓💼

DriveHelp is a real-time, interactive discussion and preparation board for college campus recruitment drives. It helps students share screening details, online assessment tips, mock questions, and stay updated with active company placement drives.

## Features

1. **Dashboard & Drive Grids**: Explore active placement drives styled in a high-fidelity dark-mode layout.
2. **Real-time Search**: Instant filtering of companies as you type.
3. **Modal Scheduler**: Simple floating interface to schedule new recruitment drives.
4. **Live Chatrooms**: Direct real-time discussion rooms for each company drive.
5. **Unified Single-Port WebSockets**: Both HTTP endpoints and WebSockets run on a single unified port (perfect for cloud deploys like Render & Railway).
6. **Initials Avatars**: Deterministic gradient color avatars automatically generated for participants.
7. **Automated Deletion Cascade**: Once a drive date passes, the company listing, chat room, and all messages are cleaned up automatically from the database.

---

## Tech Stack

*   **Backend**: Node.js, Express, WebSocket (`ws`), Mongoose, TypeScript.
*   **Frontend**: React, React Router, Vite, Axios, TypeScript, Premium Vanilla CSS.
*   **Database**: MongoDB (Mongoose).

---

## Getting Started

### 1. Clone & Configure

1. Clone the repository to your local system.
2. Configure environment variables by copying `.env.example` files:
   
   **Backend Configuration (`backend/.env`)**:
   ```env
   PORT=5000
   MONGO_URI=your_mongodb_connection_string
   JWT_SECRET=your_jwt_signing_secret
   ```
   
   **Frontend Configuration (`frontend/.env`)**:
   ```env
   VITE_API_URL=http://localhost:5000/api
   VITE_WS_URL=ws://localhost:5000
   ```

### 2. Local Development Startup

Open two terminal windows:

*   **Terminal 1 (Backend)**:
    ```bash
    cd backend
    npm install
    npm run dev
    ```
    *Express server will listen on port `5000`, database will connect, and WebSockets will attach.*

*   **Terminal 2 (Frontend)**:
    ```bash
    cd frontend
    npm install
    npm run dev
    ```
    *Open [http://localhost:5173](http://localhost:5173) in your browser.*

---

## Production Builds

### Backend
Compile TypeScript and start the JavaScript bundle:
```bash
cd backend
npm run build
node dist/server.js
```

### Frontend
Build static assets:
```bash
cd frontend
npm run build
```
Upload the generated `dist/` directory to Vercel, Netlify, or Render Static Sites.
