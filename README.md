# AutoSphere — Premium Car Showroom

A full-stack web application for browsing luxury automobiles, comparing models side by side, calculating loan EMIs, and booking test drives—backed by a Node.js, Express, and MongoDB authentication API.

## Features

- **Brand Showrooms:** Dedicated pages for BMW, Lexus, Maserati, Mercedes-Benz, Skoda, and Volkswagen.
- **Car Comparison (`compare.html`):** Compare specifications across selected models.
- **EMI Calculator (`emical.html`):** Estimate monthly installments based on price, down payment, interest rate, and tenure.
- **Test-Drive Booking (`testdrive.html`):** Authenticated booking flow persisted via the backend API.
- **User Accounts (`signup.html`, `login.html`):** Registration, login, profile lookup (`/me`), and account deletion using `bcryptjs` password hashing and `jsonwebtoken` (JWT) auth.

## Tech Stack

- **Frontend:** HTML5, CSS3, JavaScript
- **Backend:** Node.js, Express 4, MongoDB (Mongoose), JWT, bcryptjs, CORS

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/signup` | Register a new user |
| `POST` | `/login` | Authenticate user and issue JWT |
| `POST` | `/testdrive` | Create a test-drive booking |
| `GET` | `/me` | Fetch the authenticated user's details |
| `DELETE` | `/delete-account` | Delete the authenticated user's account |

## Running Locally

```bash
cd backend
npm install
# Configure your MongoDB URI and JWT secret via environment variables
npm run dev
```

Open `homepage.html` in your browser (or serve the root folder with a static server such as VS Code Live Server).

## Notes

- Remember to keep `node_modules/` and `.env` files out of version control.
- Do not commit database connection strings or JWT secrets to the repository.
