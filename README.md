# Backend Development — Node.js and Express

A backend application built with Node.js, Express, and MongoDB.

## Overview
This repository contains a modular Express backend with separate route, controller, model, middleware, configuration, and utility folders. It includes session handling and Passport-based authentication setup.

## Tech Stack
- Node.js
- Express 5
- MongoDB with Mongoose
- Passport and Google OAuth strategy
- JWT and bcrypt
- express-session and cookie-parser
- Multer
- CORS and dotenv

## Project Structure
- `Controller/` — request/controller logic.
- `Model/` — database models.
- `Routes/` — API routes.
- `config/` — application and authentication configuration.
- `middleware/` — middleware functions.
- `utils/` — helper utilities.
- `uploads/` — uploaded files.
- `index.js` — application entry point.

## Run Locally

```bash
git clone https://github.com/yasmin632/Backend.git
cd Backend
npm install
```

Create a local `.env` file with the environment variables required by the application, including your MongoDB connection string and any OAuth configuration. Never commit real credentials.

Start the server:

```bash
npm start
```

The default port in the current source is `8000`.

## Security Note
Use a strong session secret from an environment variable before deploying. Restrict CORS to trusted origins and keep credentials out of source control.

## Author
[Yasmin Sanadi](https://github.com/yasmin632)
