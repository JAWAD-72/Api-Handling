# Api-Handling

A simple full-stack application with:

Backend → Node.js + Express (REST API)

Frontend → React + Vite + Axios (UI with search, loading, error handling)

📂 Project Structure
API/
 ├── backend/    # Express server
 └── frontend/   # React app (Vite + Axios)

⚙️ Backend Setup (Express API)

Navigate to backend folder:

cd backend


Install dependencies:

npm install


Start the server:

node index.js
# or
npx nodemon index.js


API runs at http://localhost:3000

Example Endpoints

GET /api/products → returns all products

GET /api/products?search=glass → returns filtered products

💻 Frontend Setup (React + Vite)

Navigate to frontend folder:

cd frontend


Install dependencies:

npm install


Start the dev server:

npm run dev


Frontend runs at http://localhost:5173

🔗 Connecting Frontend & Backend

Axios fetches data from /api/products.

In development, set up a proxy in vite.config.js:

export default defineConfig({
  server: {
    proxy: {
      '/api': 'http://localhost:3000'
    }
  }
})

🛠️ Tech Stack

Backend: Node.js, Express

Frontend: React, Vite, Axios

Tools: Git, VS Code

🚀 How to Run Full Project

Start backend → cd backend && node index.js

Start frontend → cd frontend && npm run dev

Open frontend URL → it will fetch data from backend API
