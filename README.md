# Matty - Fullstack Project

Matty is an online graphic editor that gives users a simple yet powerful way to personalize their photos right in the browser. The platform allows anyone to upload an image, choose from a wide variety of frames and design templates, and apply them instantly to transform an ordinary photo into a polished, ready-to-use graphic. Once edited, users can export their creation and use it however they like — including setting it as their desktop wallpaper — making Matty not just an editing tool but a complete personalization experience.

The project is built as a full-stack web application, split into a dedicated frontend and backend to ensure a smooth, responsive, and scalable experience. The frontend is built using React, a component-based JavaScript library that enables a fast, interactive, and dynamic user interface, and is powered by Vite as the build tool, which provides lightning-fast development server startup and hot module reloading for a smoother development workflow. This combination ensures that the photo editing experience — including live previews, frame selection, and canvas manipulation — feels seamless and responsive to the user.

On the backend, Matty is powered by Node.js along with the Express framework, which together handle server-side logic, routing, and API requests efficiently. This backend architecture manages everything from processing user requests to handling business logic for editing operations. For cloud infrastructure and file storage, the project integrates AWS, which is used to store and serve user-uploaded images and edited outputs reliably and at scale. Additionally, Firebase is used to handle authentication and real-time data management, allowing users to securely sign in, save their projects, and access their edited photos across sessions.

Together, this tech stack — React and Vite on the frontend, and Node.js, Express, AWS, and Firebase on the backend — allows Matty to deliver a fast, secure, and user-friendly platform for creative photo editing.

---

## 📂 Project Structure

```
.
├── frontend   # React + Vite + Tailwind + shadcn-ui
├── server     # Express.js + AWS S3 + Firebase Admin
└── README.md  # You are here
```

---

## 🚀 Frontend Setup

The frontend is built with **React (Vite, TypeScript, Tailwind, shadcn-ui)**.  

### Steps to Run Frontend:

```sh
# Step 1: Navigate to frontend directory
cd frontend

# Step 2: Install dependencies
npm install
npm install firebase

# Step 3: Start development server
npm run dev
```

Frontend runs by default at:  
👉 http://localhost:5173  

---

## ⚙️ Backend (Server) Setup

The backend is built with **Node.js, Express, Firebase Admin, AWS S3**.

### Steps to Run Backend:

```sh
# Step 1: Navigate to server directory
cd backend

# Step 2: Copy environment variables
cp .env.example .env

# Step 3: Install dependencies
npm install
npm install firebase-admin
npm install @aws-sdk/client-s3 multer multer-s3

# Step 4: Run server
npm run dev   # (requires nodemon)
```

Server runs by default at:  
👉 http://localhost:5000  

---

## 🛠️ Technologies Used

### Frontend
- React (Vite + TypeScript)
- Tailwind CSS
- shadcn-ui
- Lucide Icons

### Backend
- Node.js + Express
- Firebase Admin
- AWS S3
- Multer / Multer-S3

---

## 🤝 Contribution

1. Clone the repo  
   ```sh
   git clone <YOUR_GIT_URL>
   cd <YOUR_PROJECT_NAME>
   ```
2. Work inside `frontend/` or `server/` as needed.  
3. Push changes
