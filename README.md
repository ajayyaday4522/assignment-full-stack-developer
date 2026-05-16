# assignment-full-stack-developer# Assignment - Full Stack Developer
### Orufy Technologies Pvt. Ltd.

A fully functional full-stack web application built with React.js, Node.js, Express.js, and MongoDB.

## 🔗 Live Demo

- **Frontend:** [your-app.vercel.app](https://your-app.vercel.app) *(update this)*
- **Backend API:** [your-api.render.com](https://your-api.render.com) *(update this)*

---

## 🗂️ Project Structure

```
assignment-full-stack-developer/
├── client/          # React.js Frontend
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/    # API calls (Axios)
│   │   └── App.tsx
│   └── package.json
│
└── server/          # Node.js + Express Backend
    ├── models/      # Mongoose schemas
    ├── routes/      # REST API routes
    ├── controllers/
    ├── middleware/
    ├── .env.example
    └── package.json
```

---

## 🚀 Getting Started

### Prerequisites

- Node.js v18+
- MongoDB Atlas account (or local MongoDB)
- npm or yarn

---

### ▶️ Run the Frontend

```bash
cd client
npm install
npm run dev
```

Frontend runs at: `http://localhost:5173`

---

### ▶️ Run the Backend

```bash
cd server
npm install
npm run dev
```

Backend runs at: `http://localhost:5000`

---

## 🔐 Environment Variables

### Backend — create `server/.env`

```env
PORT=5000
MONGODB_URI=mongodb+srv://<username>:<password>@cluster.mongodb.net/dbname
JWT_SECRET=your_jwt_secret_here
NODE_ENV=development
```

### Frontend — create `client/.env`

```env
VITE_API_URL=http://localhost:5000/api
```

---

## 📡 API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/products` | Get all products |
| POST | `/api/products` | Create a product |
| PUT | `/api/products/:id` | Update a product |
| DELETE | `/api/products/:id` | Delete a product |
| POST | `/api/auth/register` | Register user |
| POST | `/api/auth/login` | Login user |

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | React.js, TypeScript, CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| API Client | Axios |
| Hosting (FE) | Vercel |
| Hosting (BE) | Render |

---

## ✨ Features

- Pixel-perfect UI matching Figma design
- Fully responsive (mobile + desktop)
- REST API with CRUD operations
- MongoDB data persistence
- Loading states and error handling
- Form validation on frontend and backend

---

## 👨‍💻 Author

**Ajay Yadav**  
[GitHub](https://github.com/ajayyaday4522)
