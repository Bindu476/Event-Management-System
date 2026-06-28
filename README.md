# Event Management System

Production-style MERN event management project with JWT authentication, admin/user roles, event CRUD, ticket booking, Razorpay-ready payment flow, QR check-in, analytics dashboards, sample data, and responsive React UI.

## Demo Accounts

- Admin: `admin@ems.com` / `Admin@123`
- User: `aarav@example.com` / `User@123`

## Features

- Public home, events, login, register, profile, and booking screens
- Admin dashboard with revenue cards, recent users, recent bookings, and charts
- Event creation, update, delete, search, filter, sort, status, organizer, registration deadline, and seat availability
- Any registered user can create events; admins can manage all events
- Ticket booking with seat validation, overbooking prevention, mock Razorpay order, payment verification, QR ticket generation, and downloadable ticket
- QR check-in with valid, invalid, cancelled, unpaid, and already-used ticket handling
- Booking history and cancellation
- JWT authentication with role authorization
- MongoDB/Mongoose support with in-memory fallback for instant demo runs
- Seed data: 10 users, 10 events, and 20 bookings

## Run Commands

Install all dependencies:

```bash
npm run install:all
```

Start backend and frontend together:

```bash
npm run dev
```

Frontend: `http://127.0.0.1:5173`  
Backend: `http://127.0.0.1:8000`

## Separate Terminal Commands

Backend:

```bash
cd backend
npm install
npm run dev
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

## Environment Variables

Backend: copy `backend/.env.example` to `backend/.env`.

```bash
MONGO_URI=mongodb://127.0.0.1:27017/event_management_system
CLIENT_URL=http://127.0.0.1:5173
PORT=8000
JWT_SECRET=change-this-secret
JWT_EXPIRES_IN=7d
RAZORPAY_KEY_ID=
RAZORPAY_KEY_SECRET=
SMTP_HOST=
SMTP_PORT=587
SMTP_USER=
SMTP_PASS=
MAIL_FROM=Event Management System <no-reply@ems.local>
```

Frontend: copy `frontend/.env.example` to `frontend/.env`.

```bash
VITE_API_URL=http://127.0.0.1:8000/api
VITE_UPI_ID=your-upi-id@bank
```

Use your real PhonePe/UPI ID for `VITE_UPI_ID` if you want the payment QR to open a real UPI payment flow.

## API Summary

- `POST /api/auth/register`
- `POST /api/auth/login`
- `GET /api/auth/profile`
- `PUT /api/auth/profile`
- `POST /api/auth/logout`
- `GET /api/events`
- `GET /api/events/:id`
- `POST /api/events`
- `PUT /api/events/:id`
- `DELETE /api/events/:id`
- `POST /api/bookings`
- `GET /api/bookings`
- `GET /api/bookings/:id`
- `DELETE /api/bookings/:id`
- `POST /api/payment/create-order`
- `POST /api/payment/verify`
- `POST /api/checkin`
- `GET /api/ticket/:bookingId`
- `GET /api/analytics/dashboard`
- `GET /api/analytics/revenue`
- `GET /api/analytics/bookings`

## Seed Data

```bash
cd backend
npm run seed
```

If `MONGO_URI` is empty, the app runs in memory mode and seeds itself on every backend start.

## Postman

Import `postman_collection.json`, login as admin, copy the returned token into the `token` collection variable, then call protected routes.

## Folder Structure

```text
backend/
  src/
    middleware/
    models/
    routes/
    services/
    stores/
    seed.js
    server.js
frontend/
  src/
    main.jsx
    styles.css
postman_collection.json
```

## Future Improvements

- Replace mock Razorpay verification with live webhook signature verification
- Persist uploaded banners to cloud storage
- Add email template rendering and SMTP delivery in production
- Split the frontend into route/component folders as the UI grows
