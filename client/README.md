# FarmStar - Farmers' Helpdesk

A community Q&A platform where farmers can post questions, comment on them and follow other users.

**Live demo:** https://farmstar.onrender.com/

## Features
- User registration and login with JWT authentication and hashed passwords (bcrypt)
- Post questions and add comments
- Follow other users
- Email sending support with Nodemailer and SendGrid
- Responsive React frontend

## Tech Stack
React.js (client), React Router, Materialize CSS, Node.js, Express.js, MongoDB (Mongoose), JWT, bcrypt, Nodemailer, SendGrid

## Project Structure
- `client/` - React frontend
- `routes/`, `models/`, `middleware/`, `config/` - Express backend
- `app.js` - server entry point

## Run locally
1. git clone https://github.com/anandswati2004/Farm-star
2. cd Farm-star
3. npm install
4. Add your MongoDB URI, JWT secret and SendGrid API key in a `.env` file or the `config` folder
5. npm start (backend runs on http://localhost:5000)
6. In a new terminal: cd client, npm install, npm start (frontend runs on http://localhost:3000)

## What I learned
- Building token-based authentication with JWT and bcrypt
- Structuring an Express backend with routes, models, middleware and config
- Connecting a React frontend to REST APIs and debugging data flow between them
