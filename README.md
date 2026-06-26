# 📝 Todo API — Backend

A RESTful API for a full-stack to-do application, built with Node.js, Express, and MongoDB. Provides complete CRUD operations for managing todos, with data persisted in a cloud database.

🔗 **Live API:** https://todo-backend-4bxt.onrender.com (try `/todos`)
🔗 **Frontend repo:** [todo-frontend](https://github.com/dinesh-kumar-coding/todo-frontend)

---

## Features

- Full **CRUD** REST API for todos (Create, Read, Update, Delete)
- Data persisted in **MongoDB** (cloud database via Atlas)
- Proper HTTP status codes and error handling on every route
- JSON request/response throughout
- CORS enabled for frontend communication
- Environment-based configuration (secrets kept out of the codebase)

## API Endpoints

| Method | Route | Description |
|--------|-------|-------------|
| GET | `/todos` | Get all todos |
| GET | `/todos/:id` | Get a single todo by ID |
| POST | `/todos` | Create a new todo |
| PUT | `/todos/:id` | Update a todo by ID |
| DELETE | `/todos/:id` | Delete a todo by ID |

**Example — create a todo:**
```http
POST /todos
Content-Type: application/json

{ "text": "Learn full-stack development" }
```

## Built with

- **Node.js** — JavaScript runtime
- **Express** — web framework / routing
- **MongoDB** + **Mongoose** — database and object modeling
- **dotenv** — environment variable management
- **cors** — cross-origin resource sharing
- Deployed on **Render**; database hosted on **MongoDB Atlas**

## What I learned / concepts used

- Building a RESTful API with Express routing and HTTP methods (GET/POST/PUT/DELETE → CRUD)
- **Middleware** — `express.json()` for parsing request bodies, `cors()` for cross-origin requests
- Reading request data three ways: route params (`req.params`), and request bodies (`req.body`)
- **Mongoose schemas and models** — defining data structure and validation
- Async database operations with `async/await` and `try/catch` error handling
- Proper HTTP status codes (200, 201, 404, 500) and not-found guards
- **Securing secrets** with environment variables (connection string kept in `.env`, set separately on the deploy platform)
- **Deploying a backend** — running on a cloud host, connecting to a cloud database, configuring network access

## Running locally

```bash
npm install
```

Create a `.env` file in the project root:
```
MONGODB_URI=your_mongodb_connection_string
```

Then:
```bash
npm run dev      # if you have a dev script (nodemon)
# or
node server.js
```

The server runs on `http://localhost:3000`.

> **Note:** the `.env` file is gitignored and never committed. You'll need your own MongoDB connection string (free via [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)) to run this locally.

## Architecture

```
Frontend (React)  →  This API (Express)  →  MongoDB (Atlas)
```

This backend is the API + database layer of a full-stack app. The [React frontend](https://github.com/dinesh-kumar-coding/todo-frontend) consumes these endpoints.
