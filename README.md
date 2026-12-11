# 🌿 HerbVerse — Virtual Herbal Garden

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=22C55E&center=true&vCenter=true&width=700&lines=Explore+the+World+of+Medicinal+Plants;Discover+Interactive+3D+Plant+Models;Experience+Immersive+Virtual+Herbal+Tours" alt="HerbVerse animated tagline" />
</p>

<p align="center">
  <a href="https://herbverse.onrender.com/">
    <img src="https://img.shields.io/badge/Live%20Demo-HerbVerse-22C55E?style=for-the-badge&logo=render&logoColor=white" alt="Live Demo" />
  </a>
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?style=for-the-badge&logo=react&logoColor=black" alt="React" />
  <img src="https://img.shields.io/badge/Three.js-3D%20Graphics-black?style=for-the-badge&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/MongoDB-Database-47A248?style=for-the-badge&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Tailwind%20CSS-Styling-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
</p>

<p align="center">
  **Explore medicinal plants through interactive 3D experiences and virtual garden tours.**
</p>

---

## 🌱 Overview

**HerbVerse** is a Virtual Herbal Garden web application that provides an immersive way to discover and explore medicinal plants through interactive 3D models, detailed botanical information, and curated virtual tours.

Built using the **MERN stack** and **Three.js (React Three Fiber)**, the platform combines web development and 3D visualization to support herbal education, awareness, and digital preservation of plant knowledge with an AYUSH-focused approach.

## ✨ Key Features

### 🌿 Plant Exploration
- Detailed plant profiles with botanical names, common names, habitat, medicinal uses, and cultivation information.
- High-quality plant images.
- Interactive 3D plant models using GLB assets.
- Immersive plant visualization.

### 🧭 Virtual Tours
- Auto-rotating 3D plant models.
- Timed transitions between plants.
- Themed virtual tours.
- Tour duration controls.

### 👤 Role-Based Access Control
- **Guest:** Browse plants and virtual tours.
- **User:** Explore available plant content.
- **Admin:** Add, edit, and delete plants; manage users; create and manage virtual tours.

### 🎨 User Experience
- Nature-inspired green interface.
- Responsive layouts for mobile, tablet, and desktop.
- Smooth hover effects, shadows, and animations.
- Dedicated admin dashboards.

## 🛠️ Tech Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| 3D Visualization | Three.js, React Three Fiber, Drei |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT |
| File Uploads | Multer |
| API & Routing | Axios, React Router DOM |
| Deployment | Render |
| Version Control | Git, GitHub |

## 📁 Project Structure

```text
HerbVerse/
│
├── frontend/                    # React + Vite frontend
│   ├── src/
│   │   ├── components/          # Reusable UI and 3D components
│   │   ├── pages/               # Application pages
│   │   ├── services/            # API service functions
│   │   └── App.jsx              # Main application component
│   │
│   ├── public/                  # Static assets
│   ├── dist/                    # Production build output
│   └── package.json
│
├── backend/                     # Node.js + Express backend
│   ├── models/                  # MongoDB/Mongoose models
│   ├── routes/                  # API routes
│   ├── controllers/             # Request handling logic
│   ├── middleware/              # Authentication and other middleware
│   ├── uploads/                 # Uploaded media (if configured)
│   ├── server.js                # Backend entry point
│   └── package.json
│
├── .gitattributes
├── .gitignore
└── README.md
```

## 🖼️ Application Preview

<p align="center">
  <b>HerbVerse — Home Page</b>
</p>

<p align="center">
<img width="1880" height="986" alt="image" src="https://github.com/user-attachments/assets/4858c402-8793-4153-a9f9-ede95a694985" />

</p>

<p align="center">
  <b>Interactive 3D Plant Visualization</b>
</p>

<p align="center">
  <img width="1902" height="991" alt="image" src="https://github.com/user-attachments/assets/95439172-b6eb-415c-b0a1-bd4d18e04719" />

</p>

<p align="center">
  <b>Virtual Garden Tour</b>
</p>

<p align="center">
  <img width="1891" height="985" alt="image" src="https://github.com/user-attachments/assets/73c02380-b03a-4ec4-82d8-3c9607318a63" />
  <img width="1885" height="905" alt="image" src="https://github.com/user-attachments/assets/68fb6388-9bd5-4bb8-b224-c95b329d937b" />


</p>

<p align="center">
  <b>Admin Dashboard</b>
</p>

<p align="center">
  <img width="1887" height="967" alt="image" src="https://github.com/user-attachments/assets/7ae32522-4431-41b0-8f4b-ad8cf3bea22d" />
  <img width="1896" height="985" alt="image" src="https://github.com/user-attachments/assets/77cc7ffd-2c41-4a82-bd3f-7365094ac778" />

</p>

## 🚀 Live Demo

Explore the deployed application:

<p align="center">
  <a href="https://herbverse.onrender.com/">
    <img src="https://img.shields.io/badge/🌿%20Explore%20HerbVerse-Live%20Application-22C55E?style=for-the-badge" alt="Explore HerbVerse" />
  </a>
</p>

## ⚙️ Installation & Setup

Follow these steps to run HerbVerse locally.

### 1. Clone the Repository

```bash
git clone https://github.com/Sangeeta-20-stack/HerbVerse.git
cd HerbVerse
```

### 2. Backend Setup

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
```

Start the backend:

```bash
nodemon server.js
```

### 3. Frontend Setup

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL displayed in your frontend terminal.

## 🔐 Authentication & Security

- JWT-based authentication.
- Protected admin routes.
- Role-based access control.
- Secure CRUD operations for managing plant data and virtual tours.

## 🔮 Future Enhancements

- Search and filter medicinal plants.
- AR/VR-based virtual garden experiences.
- Multilingual botanical descriptions.
- User bookmarks and favorite plants.

## 👩‍💻 Developer

**Sangeeta Kundu**

B.Tech Information Technology | MERN Stack Developer

- GitHub: [@Sangeeta-20-stack](https://github.com/Sangeeta-20-stack)

---

<p align="center">
  🌿 <b>Bringing herbal knowledge and interactive technology together.</b>
</p>

<p align="center">
  ⭐ If you find HerbVerse interesting, consider giving the repository a star!
</p>
