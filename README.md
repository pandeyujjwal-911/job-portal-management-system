# Job Portal Management System

A backend for a Job Portal where users can register/login, browse and search jobs, apply for jobs, view their applications, and withdraw applications. Built with **Node.js** and **Express**, using **JWT authentication**. Built for the QSkill Internship (Backend Development — Slab 2).

## Features

- User registration & login (JWT-based auth)
- List all available jobs
- Search jobs by title, company, or location
- Apply for a job (prevents duplicate applications)
- View your own applications
- Withdraw (delete) a previously submitted application

## Tech Stack

- Node.js, Express
- jsonwebtoken (JWT), bcryptjs
- uuid (in-memory data store — swap for MongoDB/PostgreSQL in production)

## Project Structure

```
job-portal-management-system/
├── controllers/
│   ├── authController.js
│   ├── jobController.js
│   └── applicationController.js
├── middleware/
│   └── authMiddleware.js
├── models/
│   ├── userModel.js
│   ├── jobModel.js
│   └── applicationModel.js
├── routes/
│   ├── authRoutes.js
│   ├── jobRoutes.js
│   └── applicationRoutes.js
├── server.js
├── package.json
└── .env.example
```

## Setup

```bash
git clone <your-repo-url>
cd job-portal-management-system
npm install
cp .env.example .env
npm run dev
```

Server runs at `http://localhost:5002`.

## API Endpoints

### Auth

| Method | Endpoint           | Description       |
|--------|---------------------|--------------------|
| POST   | /api/auth/register  | Register a new user |
| POST   | /api/auth/login      | Login & get JWT     |

### Jobs (public)

| Method | Endpoint             | Description                       |
|--------|------------------------|-------------------------------------|
| GET    | /api/jobs               | List all jobs                       |
| GET    | /api/jobs/search?q=     | Search jobs by title/company/location |
| GET    | /api/jobs/:id           | Get a single job                    |

### Applications (require `Authorization: Bearer <token>` header)

| Method | Endpoint                  | Description                  |
|--------|-----------------------------|--------------------------------|
| POST   | /api/applications            | Apply for a job (`{ "jobId": "...", "coverLetter": "..." }`) |
| GET    | /api/applications            | List your applications         |
| DELETE | /api/applications/:id        | Withdraw an application        |

## License

MIT
