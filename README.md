# AllowGenerationSite
ecommerce clothing-store nodejs express mysql payfast south-africa html-css-javascript netlify
# Allow Generation

Allow Generation is a clothing e-commerce website. Customers browse the catalog, choose a size and colour, and check out online. The site has a light and dark mode.

## Features
- Product catalog with size and colour selection
- User accounts (sign up, log in) with JWT authentication
- Checkout with **Payfast**, charged in South African Rand (ZAR)
- Optional Payfast popup checkout, or redirect to Payfast's hosted page
- **Remitly** as a manual payment option for international customers
- Orders stored in MySQL; an order is marked paid only after Payfast's server confirms the payment (ITN notification)
- Contact form that saves messages to the database

## Tech stack
- **Frontend:** HTML, CSS and JavaScript (single page), hosted on Netlify at allowgeneration.com
- **Backend:** Node.js, Express, mysql2, bcryptjs, JSON Web Tokens
- **Database:** MySQL (users, orders, contact messages)
- **Payments:** Payfast (signature check, amount check, server confirmation)

## Project structure
- `index.html` – the website
- `allow-backend/` – the API (`server.js`, `routes/`, `schema.sql`, `.env.example`)

## Running the backend
1. Install Node.js 18+ and MySQL.
2. In `allow-backend/`, run `npm install`.
3. Run `schema.sql` to create the database.
4. Copy `.env.example` to `.env` and fill in your own values.
5. Run `npm start` (the API listens on port 3001).

## Security
Never commit your `.env` file. It holds your database password, JWT secret and Payfast merchant key. This repository includes only `.env.example`.
## Live Demo
Check out the live site here: [visit website](https://allowgeneration.com/) 

