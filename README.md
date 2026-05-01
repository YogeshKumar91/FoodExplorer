# Food Explorer

Food Explorer is a food discovery and ordering project built with a static frontend and a Node.js/Express backend. It showcases regional Indian food pages, tiffin-related flows, user login/signup, provider onboarding, and order placement backed by MySQL.

## Features

- Landing page for the Food Explorer platform
- Separate food and recipe pages for multiple Indian states
- User signup and login flow
- Tiffin provider signup and login flow
- Order placement and admin order listing
- MySQL-backed backend APIs

## Project Structure

```text
Food Explorer/
├── index.html
├── index.css
├── main.js
├── apis.js
├── Images/
├── Server/
│   ├── Server.js
│   ├── package.json
│   └── package-lock.json
└── fooddelivery.sql
```

## Tech Stack

- HTML
- CSS
- JavaScript
- Node.js
- Express
- MySQL

## Backend Configuration

The backend is defined in `Server/Server.js` and currently uses:

- Port: `6001`
- MySQL host: `localhost`
- MySQL port: `3308`
- MySQL user: `root`
- MySQL password: empty string
- MySQL database: `hello`

Update these values in `Server/Server.js` if your local database setup is different.

## API Endpoints

- `POST /v2/api/signup`
- `POST /v2/api/login`
- `POST /v2/api/order`
- `GET /v2/api/getorder`
- `POST /v2/api/onboarding/provider`
- `POST /api/providers/login`

## Local Setup

1. Clone the repository.
2. Import `fooddelivery.sql` into MySQL.
3. Make sure MySQL is running with a database named `hello`.
4. Install backend dependencies:

```bash
cd Server
npm install
```

5. Start the backend server:

```bash
node Server.js
```

6. Open `index.html` in a browser, or serve the frontend with any static file server.

## Notes

- Frontend API requests currently point to `http://localhost:6001`.
- The repository contains static pages and assets for multiple state-specific food views.
- `Server/node_modules` is excluded from git and should be installed locally with `npm install`.
