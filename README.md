# EventFlow

EventFlow handles event registration from the first ticket reservation to check-in at the door. Attendees can browse events, book tickets and download a PDF with a QR code. Organizers use the admin dashboard to publish events, manage inventory and scan tickets.

**Payments run in Razorpay Test Mode.** Free tickets work without Razorpay credentials. The server rejects live keys.

[API reference](docs/API_SPEC.md) · [Database schema](server/prisma/schema.prisma) · [Page routes](client/src/routes/AppRoutes.jsx)

## Run locally

Use Node.js 22.12 or later in the 22.x line, or Node.js 24, with npm and PostgreSQL 16. The Docker Compose file provides a local PostgreSQL instance.

From the repository root, install both workspaces and create the server configuration if you need it.

```sh
npm ci
cp -n server/.env.example server/.env
```

In `server/.env`, check that `DATABASE_URL` points to your **local development database**. Set different random values for `JWT_ACCESS_SECRET` and `JWT_REFRESH_SECRET`. Choose an `ADMIN_EMAIL` and `ADMIN_PASSWORD` for the initial admin account.

For an empty local database, run the following commands. Skip the Docker command if PostgreSQL is already running.

```sh
docker compose up -d --wait postgres
npm run prisma:generate
npm run prisma:deploy
npm run prisma:seed
npm run dev
```

Open [the app](http://localhost:5173) and check [API readiness](http://localhost:5000/api/health). The health endpoint checks the database connection. The seed adds sample events, including a free online session, and creates the admin account if it doesn't exist.

## Try a booking

1. Sign in as the admin. Create a draft event, add an active ticket type and publish the event.
2. In a separate browser session, register an attendee and select a ticket. The server calculates the total and reserves inventory for ten minutes.
3. Confirm a free booking or complete a Razorpay test checkout. Open **My Tickets** and download the PDF.
4. In the admin session, open **Check-in**. Scan the QR code or enter the ticket code. After you mark it used, a second check-in should be rejected.

To try a paid ticket, set `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET` and `RAZORPAY_WEBHOOK_SECRET` on the server. Use an `rzp_test_` key. The API verifies payment and webhook signatures before it accepts payment updates.

## Configuration

The [server template](server/.env.example) lists the environment variables. Set `CLIENT_ORIGIN` if the browser runs on a different origin. Set `PUBLIC_APP_URL` to the public frontend origin for links in tickets. Leave `COOKIE_DOMAIN` empty for host-only cookies.

The client needs no environment file for normal use. It calls `http://localhost:5000/api` during development and `/api` in production. The order response supplies the public checkout key. For a custom setup, `client/.env` can override `VITE_API_URL` or supply a fallback `VITE_RAZORPAY_KEY_ID`. Keep secrets on the server.

## Development

Use JavaScript ES modules, `.jsx` for React components and `.js` for utilities and server code. Keep the workspaces free of TypeScript tooling.

- [React client](client/src) uses Vite, React Router and Tailwind CSS. Pages share components, hooks and the API client.
- [Express API](server/src) uses routes, middleware, Zod validators, controllers and services. Check access and admin roles on the server. Passwords use bcrypt and JWTs travel in HTTP-only cookies.
- [Prisma services](server/src/services) use PostgreSQL transactions to reserve inventory, confirm bookings and prevent duplicate check-ins. Prices and payment status come from the server.

Run `npm run lint` and `npm run build` from the root. The build generates Prisma Client and bundles the frontend into `client/dist`.

## Deployment

[Vercel](vercel.json) serves the frontend and forwards `/api/*` to the Render web service. Express can also serve the built frontend in production. Keep the rewrite destination and `PUBLIC_APP_URL` aligned with the deployed services.

For the existing Neon setup, keep the PostgreSQL connection in the backend's `DATABASE_URL`. The [Render blueprint](render.yaml) describes a separate setup that provisions Render Postgres and seeds on startup. Applying that blueprint unchanged would select a different database.

Use `npm run prisma:deploy` for pending migrations and `npm start` to serve a production build. Only run the seed when you want the sample catalog.
