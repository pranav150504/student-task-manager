*Student Task Manager

A simple full-stack web app to help students organize and track their tasks efficiently.

*Features

Add, update, and delete tasks with title, description, due date, and status.

Filter tasks by status and search by title.

Responsive React frontend with a clean UI.

Express.js backend with RESTful API.

MongoDB database for persistent storage.

*Getting Started
**Prerequisites

Node.js & npm installed

MongoDB (local or Atlas)

*Installation

Clone the repo:

git clone https://github.com/<your-username>/student-task-manager.git
cd student-task-manager


**Setup backend:

cd backend
npm install
# create .env with MONGO_URI
npm run dev


**Setup frontend:

cd ../frontend
npm install
npm start


Open in browser:
http://localhost:3000

*API Endpoints

GET /api/tasks — Get all tasks

POST /api/tasks — Add a new task

PUT /api/tasks/:id — Update task status

DELETE /api/tasks/:id — Delete a task

*Notes

Store your MongoDB connection string in backend/.env as MONGO_URI.

Backend should run on port 5000.

Frontend proxy forwards API requests to backend automatically.
