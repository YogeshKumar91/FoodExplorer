# Food Explorer

Food Explorer is a web-based food discovery and ordering platform. It helps users explore food from Indian states, browse tiffin services, view quick-meal options, place orders, and access customer and provider account flows.

The project contains a static HTML, CSS, and JavaScript frontend with a Node.js and Express backend. MySQL is used to store users, orders, and tiffin provider information.

## About the Project

Food Explorer is designed to make homemade and regional food easier to find. Visitors can browse food information, explore menus and services, sign up or log in, and submit food orders through a connected API.

## Features

- Responsive homepage and mobile navigation
- Regional food pages for multiple Indian states
- State-wise food varieties and 10-minute meal ideas
- Tiffin service listings
- Customer signup and login
- Tiffin provider signup and login
- Order placement form
- Admin order display
- MySQL database integration
- Express REST API for authentication, providers, and orders
- Contact and service information pages

## Pages

| Page | Purpose |
|---|---|
| `index.html` | Main homepage |
| `services.html` | Service overview |
| `Tiffin.html` | Tiffin services |
| `varieties.html` | Regional food varieties |
| `10min.html` | Quick meal ideas |
| `contact.html` | Contact information |
| `Signup.html` | Customer registration |
| `login.html` / `response.html` | Customer login |
| `Tiffin_provider's_signup.html` | Tiffin provider registration |
| `Tiffin_provider's_login.html` | Tiffin provider login |
| `Order.html` | Place a food order |
| `admin.html` | View submitted orders |
| `providerdash.html` | Provider dashboard |

## Technologies Used

- HTML5
- CSS3
- JavaScript
- Node.js
- Express.js
- MySQL
- MySQL npm package
- CORS
- Body Parser
- ScrollReveal
- Remix Icons
- Swiper

## Project Structure

```text
Food Explorer/
|-- *.html                 Main pages and state-specific pages
|-- index.css              Main styles
|-- main.js                Homepage navigation and animations
|-- custom.js              Additional frontend behavior
|-- apis.js                Order form API integration
|-- cust.js                Customer scripts
|-- Images/                Frontend images and page assets
|-- fooddelivery.sql       MySQL database export
|-- Server/
|   |-- Server.js          Express API server
|   |-- package.json       Backend dependencies
|   |-- package-lock.json  Locked backend dependencies
|   `-- node_modules/       Installed backend packages
`-- README.md
```

## Prerequisites

Before running the project, install:

- A modern web browser
- Node.js and npm
- MySQL or MariaDB

## Frontend Setup

The frontend can be opened directly from `index.html`. For more reliable browser behavior, serve the project with a local static server:

```bash
cd "/path/to/Food Explorer"
python3 -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Backend Setup

The API server is located in `Server/Server.js`.

### 1. Configure MySQL

The server currently expects the following MySQL configuration:

- Host: `localhost`
- Port: `3308`
- User: `root`
- Password: empty
- Database: `hello`

Create the `hello` database, then import the available SQL export:

```sql
CREATE DATABASE hello;
USE hello;
SOURCE /path/to/fooddelivery.sql;
```

You can also import `fooddelivery.sql` through phpMyAdmin or MySQL Workbench. Change the database values in `Server/Server.js` if your local MySQL setup uses different credentials.

The SQL export contains `users` and `order_by_user` tables. Make sure a `provider` table exists before using tiffin provider signup and login features. It should support the fields expected by `Server/Server.js`: `provider_name`, `email`, `password`, `owner_name`, `tiffin_service_name`, and `service_address`.

### 2. Install Backend Dependencies

```bash
cd "/path/to/Food Explorer/Server"
npm install
```

### 3. Start the API Server

```bash
node Server.js
```

The API runs at:

```text
http://localhost:6001
```

## API Endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/v2/api/signup` | Register a customer |
| `POST` | `/v2/api/login` | Log in a customer |
| `POST` | `/v2/api/order` | Place an order |
| `GET` | `/v2/api/getorder` | Retrieve all orders |
| `POST` | `/v2/api/onboarding/provider` | Register a tiffin provider |
| `POST` | `/api/providers/login` | Log in a tiffin provider |
| `GET` | `/helloindia?pass=1234` | Test API access |

## Running the Complete Application

1. Start MySQL and configure the `hello` database.
2. Import the SQL tables and verify that required tables exist.
3. Start the backend with `node Server.js`.
4. Start a frontend server or open `index.html`.
5. Use the signup, login, tiffin, and order pages to test the application.

## Configuration Notes

- Frontend API calls use `http://localhost:6001`.
- The backend enables CORS and accepts JSON request bodies.
- The current authentication implementation reads passwords directly from the database and does not use password hashing or sessions.
- Passwords and database credentials should be secured before deploying the project publicly.
- Environment variables are recommended for production database credentials.

## GitHub Pages

The HTML and CSS frontend can be hosted with GitHub Pages. In the repository settings, open **Pages**, select the main branch as the source, and choose the repository root as the publishing folder.

GitHub Pages hosts static frontend files but does not run `Server/Server.js` or MySQL. Full signup, login, provider, and order features require the Express server and database to be running separately.

## Contributing

1. Fork the repository.
2. Create a new branch for your change.
3. Make and test the changes.
4. Submit a pull request with a clear description.

## Author

Developed by Yash Gupta.

## License

No license has currently been specified for this project.
