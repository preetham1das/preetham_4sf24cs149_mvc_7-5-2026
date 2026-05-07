# HealthTech Prescription System

A simple Node.js MVC prescription system for health care providers.

## Project structure

- `controllers/` - request handling and business logic
- `models/` - database query abstractions
- `routes/` - Express route definitions
- `middleware/` - authentication and authorization middleware
- `database/` - database connection and schema

## Setup

1. Copy `.env` and update values if needed.
2. Install dependencies:
   ```bash
   npm install
   ```
3. The local SQLite database file is stored at `database/healthtech.db`.
   The app creates the file and tables automatically on first run.
4. Start the app:
   ```bash
   npm run dev
   ```

## API Endpoints

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/prescriptions`
- `POST /api/prescriptions`
- `GET /api/prescriptions/:id`
- `PUT /api/prescriptions/:id`
- `DELETE /api/prescriptions/:id`

> Note: Protect routes with authentication and role authorization as needed.
