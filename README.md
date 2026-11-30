# USIU-Africa Health Centre Queue Desk

A web-based queue management system for the USIU-Africa Health Centre. It replaces the physical, in-person queue with digital tickets, live position tracking for students and a single dashboard for clinic staff.

`React` `Vite` `Node.js` `Express` `JavaScript`

**Live frontend:** https://usiu-africa-health-care-queue-manag.vercel.app

Built by Shyaka Leonce and Emmanuel Rukundo as a mid-term project for APT 3065-UA (Summer 2026, USIU-Africa), under Lecturer Patrick Wamuyu.

---

## Problem

Students visiting the Health Centre wait in a physical line with no visibility of their position or expected wait. This causes crowding at peak times and leaves staff tracking and calling patients by hand. The project lets students join a queue remotely and follow their position, while staff manage every department's flow from one screen.

## Main features

- **Digital tickets**: a student signs in with a university email, sees how many people are waiting in each department, joins a queue and receives a ticket showing their position. A ticket can be cancelled.
- **Live updates**: student and staff views poll the API every four seconds, so nobody needs to reload the page.
- **Staff workflow**: call the next student, assign them to a consultation room, and mark the visit complete.
- **Room allocation**: each department has a fixed set of rooms, and the server prevents two students from being assigned to the same room at once.
- **Five departments**: General Medicine (four rooms), Dental, Pharmacy, Laboratory and Physiotherapy (one room each). Departments and rooms are configured in `backend/src/db.js`.

## Technology stack

| Layer | Technology |
|:--|:--|
| Frontend | React, Vite, handwritten CSS with shared design tokens |
| Backend | Node.js, Express |
| Storage | JSON file on disk (`backend/data/db.json`) |
| Deployment | Vercel (frontend); GitHub Actions workflow for a GitHub Pages build |

A JSON file was chosen deliberately over a database: for a two-person team on a fixed semester timeline, it means anyone can clone the project and run it with nothing extra to install.

## Architecture

```
backend/
  server.js            Express app, CORS configuration, route mounting
  src/db.js            Departments, rooms, seed data, JSON persistence
  src/security.js      University email check, scrypt password hashing
  src/routes/auth.js   Student registration and sign-in, staff sign-in
  src/routes/queue.js  Student actions: join, view ticket, cancel
  src/routes/staff.js  Staff actions: view queues and rooms, call, assign room, complete
frontend/
  src/api.js           One wrapper for every backend call
  src/pages/           Login, StudentDashboard, StaffDashboard
  src/components/      TicketStub, DepartmentGrid, QueueTable
```

```mermaid
flowchart LR
    S[Student browser] -- poll every 4 s --> API
    T[Staff browser] -- poll every 4 s --> API
    API[Express API<br/>auth / queue / staff routes] --> DB[(db.json)]
```

## Installation and setup

Requirements: Node.js 18 or later.

```bash
git clone https://github.com/leonce12/USIU-Africa-HealthCare-Queue-Management-System.git
cd USIU-Africa-HealthCare-Queue-Management-System

# API on http://localhost:4000
cd backend
npm install
npm start

# In a second terminal: frontend on http://localhost:5173
cd frontend
npm install
npm run dev
```

The Vite dev server proxies `/api` to the backend. To point a deployed frontend at a hosted API, set `VITE_API_URL` at build time.

On first start, the backend creates `backend/data/db.json` with seed data. Seed accounts are defined in `backend/src/db.js`; change their passwords before using the system anywhere other than your own machine.

## Usage

1. Open the frontend and choose **Student** or **Clinic staff**.
2. Students register or sign in with an `@usiu.ac.ke` address, choose a department and track their ticket.
3. Staff sign in with a staff ID, call the next student in a department, assign a room and complete the visit.

## Screenshots

![Sign-in screen with emergency contacts](docs/screenshots/login.jpg)

## Security considerations

What the prototype does:

- Restricts student registration and sign-in to `@usiu.ac.ke` addresses, enforced on the server.
- Stores passwords as salted scrypt hashes and compares them in constant time.
- Limits CORS to the deployed frontend and the local development origin.

What it does not yet do, and would need before real use:

- **No sessions or tokens.** Sign-in returns the user's details, but later API calls are not authenticated, so the staff and queue endpoints can be called directly by anyone who can reach the API.
- **Seed credentials in source.** Demo accounts and their passwords are defined in `db.js`.
- **No rate limiting** on sign-in attempts.
- **Email ownership is not verified.** Any address ending in `@usiu.ac.ke` can register.

## Limitations and future improvements

- Authentication is simulated through the email domain rather than university single sign-on.
- JSON file storage does not support several API instances or concurrent writers; a database would be the next step.
- Tickets show queue position but not an estimated wait time; average service times per department would make an estimate possible.
- Polling every four seconds is simple and reliable but wasteful at scale; server-sent events or WebSockets would reduce load.
- There is no integration with medical records, billing or insurance, and no mobile app. Emergency cases continue to be handled directly by clinic staff, outside the system.
