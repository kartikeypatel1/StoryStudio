# 📖 StoryStudio — *From idea to story in seconds*

[![Live Demo](https://img.shields.io/badge/Live_Demo-Visit_App-6366f1?style=for-the-badge)](https://text-to-story-generator-sepia.vercel.app/)
[![React](https://img.shields.io/badge/React-Vite-61DAFB?style=for-the-badge&logo=react)](https://vitejs.dev/)
[![Node.js](https://img.shields.io/badge/Backend-Node.js_+_Express-339933?style=for-the-badge&logo=node.js)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB_Atlas-47A248?style=for-the-badge&logo=mongodb)](https://www.mongodb.com/atlas)

**StoryStudio** is a full-stack Gen AI app that transforms simple vibe keywords into immersive, illustrated stories — complete with AI-generated visuals, shareable story cards, and PDF export.

---

## ✨ What It Does

Enter a few keywords like *"cyberpunk mystery"* or *"cozy fantasy adventure"* and StoryStudio chains multiple AI APIs to generate a vivid, second-person narrative with matching scene illustrations — all rendered beautifully in your browser.

| Feature | Details |
|---|---|
| 🧠 AI Text Generation | Cohere API with chained prompt engineering |
| 🎨 Image Synthesis | Leonardo AI for scene-specific visuals |
| 📄 PDF Export | Story cards with titles, genres, chapters & images |
| 🔐 Auth | JWT + bcrypt secure login/signup |
| 💾 Persistence | MongoDB Atlas for user accounts & story history |
| ✨ Animations | Framer Motion parallax & smooth transitions |

---

## 🏗️ Project Structure

```
StoryStudio/
├── frontend/                  # React + Vite
│   └── src/
│       ├── api/               # API configurations
│       ├── components/        # Reusable UI components
│       ├── hooks/             # Custom React hooks
│       ├── store/             # Redux Toolkit slices
│       ├── App.jsx
│       └── main.jsx
│
├── backend/                   # Node.js + Express
│   ├── controllers/           # Route logic (auth, story)
│   ├── models/                # MongoDB schemas
│   ├── routes/                # API routes
│   ├── services/              # AI integrations (text, image)
│   └── index.js
│
├── Dockerfile
├── railway.toml
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js v18+
- A MongoDB Atlas cluster
- API keys for Cohere and Leonardo AI

### 1. Configure Environment Variables

Create a `.env` file inside the `backend/` directory:

```env
PORT=5001
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
COHERE_API_KEY=your_cohere_api_key
LEONARDO_API_KEY=your_leonardo_api_key
```

### 2. Start the Backend

```bash
cd backend
npm install
npm run dev
# Runs on http://localhost:5001
```

### 3. Start the Frontend

```bash
cd frontend
npm install
npm run dev
# Runs on http://localhost:5173
```

---

## 🤖 Tech Stack

**Frontend**
- ⚛️ React + Vite
- 🎨 Tailwind CSS (glassmorphism + pastel theme)
- 🗂️ Redux Toolkit
- 🎞️ Framer Motion
- 🔀 React Router DOM

**Backend**
- 🟢 Node.js + Express
- 🍃 MongoDB + Mongoose
- 🔑 JWT + bcryptjs
- 🧠 Cohere API (text)
- 🖼️ Leonardo AI (images)

---

## 🔐 Authentication Flow

1. User signs up → password hashed with `bcryptjs` → stored in MongoDB Atlas
2. User logs in → backend verifies hash → returns a signed JWT
3. JWT authenticates protected routes and scopes story history per user

---

## 📦 Deployment

| Layer | Platform |
|---|---|
| Frontend | [Vercel](https://text-to-story-generator-sepia.vercel.app/) |
| Backend | Railway (`railway.toml` + `nixpacks.toml`) |
| Database | MongoDB Atlas |

See [`DEPLOY.md`](./DEPLOY.md) for detailed instructions.

---

## 🛠️ Core Workflow

```
User Input (vibe keywords + genre + tone)
        ↓
  Cohere API → 200–300 word story segment
  (second-person, vivid, cliffhanger ending)
        ↓
  Leonardo AI → scene illustration
  ("Illustrate {last_paragraph} in {vibe} aesthetic, cinematic lighting")
        ↓
  Frontend → animated story cards + PDF export
```

---

*Made with coffee and a lot of AI.*
