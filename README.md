# Server E-commerce

A learning project for an Express-based online shopping API, separated into user, product, and cart route modules.

## Stack
- Node.js
- Express 5
- Nodemon

## Application structure
The entry point is `app.js`. It enables JSON request parsing, mounts the three route modules, serves a welcome response at the root path, and returns a not-found response for unmatched routes.

## Run locally
```bash
npm install
npm start
```

The server is configured to listen on port `3001`.

## Route groups
- `/users` — user-related operations
- `/products` — product-related operations
- `/cart` — cart-related operations

## Project note
The entry point imports router files from `./routes/`. Verify that the route files are located at those paths in your local checkout before starting the server. This is a practice project, not a claim of production deployment.
