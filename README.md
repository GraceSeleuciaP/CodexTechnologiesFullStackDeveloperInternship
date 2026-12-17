# Gather & Garnish — Recipe Sharing Platform

A search-focused recipe sharing application built with React, Node.js, Express and MongoDB. Users can discover recipes using query-parameter filters and submit their own recipes, with optional image upload.

## Features
- React responsive interface designed mobile-first.
- Search by text across recipe title, description, cuisine and ingredients.
- Filter by category, cuisine and maximum total preparation/cooking time.
- Sort by newest, oldest, title or quickest preparation.
- RESTful API with pagination and query-parameter filtering.
- Mongoose schema validation for user-generated recipe data.
- Optional image upload (JPG, PNG, WEBP, GIF; max 3 MB).
- Modular backend with routes, controllers, models and middleware.
- Helmet, CORS, JSON body limits and API rate limiting.

## Requirements
- Node.js 18+ and npm
- MongoDB Community Server or MongoDB Atlas

## Setup
### 1. Backend
From the project root:
```bash
npm install
```
Copy `.env.example` to `.env`, set `MONGODB_URI`, then run:
```bash
npm run seed
npm run dev
```
The API runs at `http://localhost:5001`.

### 2. Frontend
Open a second terminal:
```bash
cd client
npm install
npm run dev
```
Open `http://localhost:5173`. Vite proxies `/api` and `/uploads` to the backend.

## REST API
| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/recipes` | Search, filter, sort and paginate recipes |
| GET | `/api/recipes/:id` | Get one recipe |
| POST | `/api/recipes` | Create a recipe (JSON or multipart form data) |
| GET | `/api/health` | API health check |

### Query parameters
- `q`: text search
- `category`: exact category match (case-insensitive)
- `cuisine`: cuisine substring match
- `maxMinutes`: maximum combined prep and cook time
- `sort`: `newest`, `oldest`, `title`, `quickest`
- `page`: page number
- `limit`: results per page (maximum 30)

Example:
```text
GET /api/recipes?q=pasta&category=Main%20Course&maxMinutes=45&sort=quickest&page=1&limit=9
```

### Create recipe
Send multipart form data to include an image. `ingredients` and `instructions` are JSON arrays when using multipart:
```json
{
  "title":"Simple Salad",
  "author":"Grace",
  "category":"Lunch",
  "ingredients":[{"name":"Tomato","quantity":"2"}],
  "instructions":["Chop the tomato.","Serve fresh."]
}
```
For the UI, enter one ingredient per line (`ingredient | quantity`) and one instruction per line.

## Important production note
This training project demonstrates user-generated content and image upload, but it intentionally does not implement user accounts. Anyone who can reach the API can submit a recipe. Before public production deployment, add authentication, authorization/ownership checks, moderation/reporting, stronger upload scanning, cloud object storage (instead of local disk), backups and monitoring. Local uploads are not automatically persistent on ephemeral hosting platforms.

## Customize
Replace the sample records in `scripts/seed.js`, then run `npm run seed`. Update the title, branding and sample content to match your preferred product identity.

## Author
Grace Seleucia P.
