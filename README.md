# Grace Seleucia — Personal Portfolio Website

A responsive, mobile-first portfolio built with HTML, CSS and vanilla JavaScript, backed by Node.js, Express and MongoDB. Portfolio content is fetched dynamically through REST APIs. The contact form is validated on the server, stored in MongoDB and can send an email notification through SMTP.

## Features
- Responsive mobile-first interface with About, Skills, Projects and Contact sections.
- Database-driven profile, skills and project content.
- REST endpoints: `GET /api/portfolio`, `GET /api/portfolio/items?type=skill`, `POST /api/contact`.
- Server-side contact validation and MongoDB persistence.
- Optional Nodemailer SMTP notification; app still stores messages when SMTP is not configured.
- Helmet security headers, CORS configuration, request-size limit and contact rate limiting.
- MVC-style separation across models, controllers, routes and services.

## Requirements
- Node.js 18+ and npm
- MongoDB Community Server or MongoDB Atlas

## Setup
1. Extract the ZIP and open this folder in a terminal.
2. Install dependencies: `npm install`
3. Copy `.env.example` to `.env` and set `MONGODB_URI`.
4. Start MongoDB locally or use an Atlas connection string.
5. Insert sample profile data: `npm run seed`
6. Start development server: `npm run dev`
7. Open `http://localhost:5000`.

For a normal start use `npm start`.

## Email setup
Set `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE`, `SMTP_USER`, `SMTP_PASS`, `CONTACT_TO_EMAIL` and optionally `CONTACT_FROM_EMAIL` in `.env`. Use an app password or provider-issued SMTP credential. Never commit `.env`. Without SMTP settings, contact messages are still stored and the API reports that email notification was not sent.

## API
| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/health` | Health check |
| GET | `/api/portfolio` | Profile, skills and projects |
| GET | `/api/portfolio/items?type=project` | Filter portfolio items |
| POST | `/api/contact` | Validate and save a contact message |

Example contact body:
```json
{"name":"Alex","email":"alex@example.com","subject":"Hello","message":"I would like to discuss a project."}
```

## Customize
Edit the sample records in `scripts/seed.js`, then run `npm run seed`. Update the page title and footer in `public/index.html` if desired. Add your real project links to the seed data.

## Production checklist
- Set strong, unique production environment variables and use managed MongoDB with restricted credentials.
- Set `CLIENT_ORIGIN` to the deployed origin and configure HTTPS.
- Configure a production SMTP provider and verify sender/domain.
- Add authentication/authorization before exposing portfolio content-management endpoints.
- Add monitoring, backups, logging and deployment health checks.
- Review rate limits and security headers for your hosting platform.

## Author
Grace Seleucia P.
