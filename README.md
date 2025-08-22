LMS - Learning Management System

A lightweight and modern LMS that helps students and instructors connect, manage courses, and improve learning.

🚀 Key Features

🔑 Role-based login (Student / Instructor / Admin)

📘 Create, edit, and delete courses

🎓 Student dashboard with progress tracking

👩‍🏫 Instructor dashboard for managing courses & students

💬 Assignments, materials, and communication tools

⚡ Clean, responsive UI

🛠️ Tech Stack

Frontend: React + Tailwind CSS

Backend: Node.js + Express

Database: MongoDB

Auth: JWT

⚙️ Setup
# Clone repo
git clone https://github.com/anjali-rayy/LMS-LEARN.git
cd LMS-LEARN

# Install client & server deps
cd client && npm install
cd ../server && npm install


Create a .env in server/

PORT=5000
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_secret_key


Run servers:

cd server && npm start   # backend
cd client && npm run dev # frontend
