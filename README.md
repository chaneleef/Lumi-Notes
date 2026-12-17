# Lumi Notes
 
A full-stack notes app with user accounts, secure authentication, and private per-user data, built with the MERN stack.
 
## Features
 
- **Full CRUD** notes through a REST API
- **Authentication** with bcrypt-hashed passwords and JWTs stored in httpOnly cookies
- **Private data:** owner-scoped queries, so users only see their own notes
- **Rate limiting** with Upstash Redis
- **Guest mode** that stores notes in localStorage, no account needed
- **Responsive UI** built with Tailwind CSS
 
## Tech Stack
 
**Frontend:** React, Vite, React Router, Tailwind CSS
**Backend:** Node.js, Express, MongoDB (Mongoose), JWT, bcrypt, Upstash Redis
 
## API
 
| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register` | Create an account |
| POST | `/api/auth/login` | Log in |
| POST | `/api/auth/logout` | Log out |
| GET | `/api/auth/me` | Get the current user |
| GET | `/api/notes` | List your notes |
| GET | `/api/notes/:id` | Get a note |
| POST | `/api/notes` | Create a note |
| PUT | `/api/notes/:id` | Update a note |
| DELETE | `/api/notes/:id` | Delete a note |
 
All `/api/notes` routes require authentication.
 
## Run Locally
 
```bash
git clone https://github.com/chaneleef/Lumi-Notes.git
 
# Backend: add MONGO_URI and JWT_SECRET to .env (see .env.example)
cd Lumi-Notes/backend && npm install && npm run dev
 
# Frontend (new terminal)
cd Lumi-Notes/frontend && npm install && npm run dev
```
 
## Next Steps
 
- Deploy a public demo
- Reminders that detect dates in notes and send notifications
 
AI-assisted development: used Claude for frontend styling and parts of the authentication layer.
 
