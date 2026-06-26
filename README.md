# Vidyalaya University Portal

A full-stack college/university ERP-style portal with a login page, dashboard, and exam result viewer.

## Folder structure

```
college-portal/
├── package.json
├── server/
│   └── server.js        # Express server: login + exam result APIs
└── public/
    ├── index.html        # Login, Home/Dashboard, Exam Score views (single page app)
    ├── styles.css
    └── app.js             # Frontend logic (fetch calls, navigation)
```

## How to run locally

1. Make sure Node.js (v16+) is installed.
2. Open a terminal in the `college-portal` folder.
3. Install dependencies:
   ```
   npm install
   ```
4. Start the server:
   ```
   npm start
   ```
5. Open your browser at:
   ```
   http://localhost:3000
   ```

## Login credentials

| Username           | Password     |
|---------------------|--------------|
| CB.EN.U4MEE23047    | Hanuj*2609   |

Any other combination shows an "Invalid Credentials" message.

## How it works

- **Login Page** — posts credentials to `POST /api/login`. The server checks them against a hardcoded record and returns student info on success, or a 401 with an error message on failure.
- **Home Page** — shows a welcome banner, student summary cards, a message of the day, and quick links. The sidebar has Home, Course Registration, Attendance, and Exam Score; these switch tabs client-side without a page reload.
- **Exam Score Page** — enter a semester number (1–8) and submit. The frontend calls `GET /api/results/:semester`, and the server returns SGPA, CGPA, and a subject/grade table, which is rendered into the results table.

## Notes for hosting online

- The app serves the `public/` folder as static files and exposes two JSON APIs (`/api/login`, `/api/results/:semester`).
- To deploy (e.g. Render, Railway, Replit, Heroku-style hosts): push this folder, set the start command to `npm start`, and the platform's assigned `PORT` env variable will be picked up automatically.
- For a real production system, replace the hardcoded credential and in-memory result data with a database (e.g. MongoDB/PostgreSQL) and hash passwords (e.g. bcrypt).
