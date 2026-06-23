# Food Recipe Application

A full-stack recipe sharing app built with React, Vite, Node.js, Express, MongoDB Atlas, JWT, bcrypt, and Multer.

## What this project does

- Users can sign up and log in.
- Users can add new recipes with images.
- Users can edit and delete their own recipes.
- Users can view all recipes and open recipe details.
- Users can save favorite recipes locally in the browser.

## Project Structure

```text
foodRecipeApp/
└── foodRecipe/
    ├── backend/
    │   ├── server.js
    │   ├── controller/
    │   ├── config/
    │   ├── models/
    │   ├── middleware/
    │   ├── routes/
    │   └── public/images/
    └── frontend/
        └── food-blog-app/
            ├── src/
            ├── public/
            ├── vite.config.js
            └── package.json
```

## Requirements

Before running the project, install these:

- Node.js 18 or later
- npm
- MongoDB Atlas account or a local MongoDB server
- Git

## Environment Setup

The backend needs a `.env` file inside `foodRecipe/backend`.

Create this file:

`foodRecipe/backend/.env`

```env
PORT=5000
CONNECTION_STRING=your_mongodb_connection_string
SECRET_KEY=your_secret_key
```

### Example for MongoDB Atlas

```env
PORT=5000
CONNECTION_STRING=mongodb+srv://<username>:<password>@<cluster-url>/<db-name>?retryWrites=true&w=majority
SECRET_KEY=some_secret_key_here
```

## Setup on Linux

Open a terminal in the repo root and run:

```bash
cd foodRecipeApp
```

### 1. Install backend dependencies

```bash
cd foodRecipe/backend
npm install
```

### 2. Install frontend dependencies

Open a second terminal and run:

```bash
cd foodRecipe/frontend/food-blog-app
npm install
```

### 3. Start the backend

```bash
cd foodRecipe/backend
npm run dev
```

The backend runs on port `5000`.

### 4. Start the frontend

```bash
cd foodRecipe/frontend/food-blog-app
npm run dev
```

The frontend usually runs on port `5173`. If that port is busy, Vite may choose another port like `5174`.

### 5. Open the app

Open the URL shown by Vite in your browser.

## Setup on Windows

Open **PowerShell** or **Command Prompt** in the repo root and run:

```powershell
cd C:\path\to\foodRecipeApp
```

### 1. Install backend dependencies

```powershell
cd foodRecipe\backend
npm install
```

### 2. Install frontend dependencies

Open a second terminal and run:

```powershell
cd foodRecipe\frontend\food-blog-app
npm install
```

### 3. Start the backend

```powershell
cd foodRecipe\backend
npm run dev
```

The backend runs on port `5000`.

### 4. Start the frontend

```powershell
cd foodRecipe\frontend\food-blog-app
npm run dev
```

The frontend usually runs on port `5173`. If that port is already in use, Vite will pick another free port automatically.

### 5. Open the app

Open the local URL shown in the terminal.

## How the app works

- The frontend sends requests to the backend using Axios.
- The backend reads and writes data in MongoDB Atlas.
- User login is protected with JWT tokens.
- Passwords are hashed with bcrypt before saving.
- Recipe images are uploaded through Multer.

## Main URLs

### Frontend

- Home: `/`
- My Recipes: `/myRecipe`
- Favorites: `/favRecipe`
- Add Recipe: `/addRecipe`
- Edit Recipe: `/editRecipe/:id`
- Recipe Details: `/recipe/:id`

### Backend APIs

- `POST /signUp` - create a new user
- `POST /login` - log in a user
- `GET /user/:id` - get user email by ID
- `GET /recipe` - get all recipes
- `GET /recipe/:id` - get one recipe
- `POST /recipe` - add a recipe
- `PUT /recipe/:id` - update a recipe
- `DELETE /recipe/:id` - delete a recipe

## Common Issues

### 1. `EADDRINUSE`
The port is already in use.

Fix:
- Stop the old backend or frontend process.
- Or let Vite choose another port.

### 2. MongoDB connection error
If the backend shows `ECONNREFUSED` or `ServerSelectionError`, check your `CONNECTION_STRING` and make sure MongoDB Atlas is reachable.

### 3. `bcrypt` or native module errors on Linux
If the backend installed dependencies on another OS, run this inside `foodRecipe/backend`:

```bash
npm rebuild bcrypt --build-from-source
```

### 4. Frontend says `vite: not found`
Run `npm install` inside `foodRecipe/frontend/food-blog-app`.

## Notes for GitHub

- Do not commit `foodRecipe/backend/.env`.
- Do not commit `node_modules`.
- Keep your MongoDB connection string private.

## Run Summary

In short:

1. Set up `foodRecipe/backend/.env`
2. Run `npm install` in `foodRecipe/backend`
3. Run `npm install` in `foodRecipe/frontend/food-blog-app`
4. Start backend with `npm run dev`
5. Start frontend with `npm run dev`
6. Open the browser URL from Vite