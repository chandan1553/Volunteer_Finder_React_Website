# Volunteer Finder — React Website

A responsive frontend prototype based on the uploaded Volunteer Finder SRS.

## Run locally
1. Install Node.js (LTS).
2. Extract this ZIP and open the folder in VS Code.
3. Open the terminal in this folder and run:

```bash
npm install
npm run dev
```

4. Open the local URL shown by Vite (usually http://localhost:5173).

## Demo login accounts
All demo accounts use password `123456`.

| Role | Email |
|---|---|
| Volunteer | volunteer@demo.com |
| Organization | org@demo.com |
| Admin | admin@demo.com |

You can also register a new Volunteer or Organization account.

## Included frontend features
- Responsive landing page, About page and opportunity directory
- Search by keyword and filter by cause
- Role-based demo login and registration
- Volunteer dashboard, application submission and status tracking
- Organization opportunity posting and application decisions
- Attendance/hour recording interface
- Admin organization verification and overview dashboard
- Browser localStorage persistence for demo data

## Important: prototype limitations
This is a frontend college-project prototype. Data is stored in the current browser using localStorage. Authentication is demo-only and is not secure. It does not yet have a real backend, database, email/SMS notifications, file upload, live messaging, OTP, HTTPS deployment, audit logs or production-grade authorization.

For a real deployment, connect a backend (for example Node.js/Express), a database (MongoDB or PostgreSQL), secure password hashing and session/JWT authentication, server-side role checks, and notification services. Never use the demo passwords or localStorage authentication for a real public service.

## SRS mapping
The screens and interactions cover the main flows described in the SRS: volunteer/organization/admin roles, profile/dashboard, organization verification, opportunity publishing, search/filter, applications, decisions, capacity checks, status tracking, hours, and admin overview. Some requirements are represented as UI placeholders and need backend implementation.
