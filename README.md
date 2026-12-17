# Smart Library Management System — v2.0 (PostgreSQL Edition)

Full changelog of everything implemented in this update. See
**SETUP_GUIDE.md** for installation instructions.

## What's new

1. **Login page animation** — switching between User Login / Admin Login now
   has a sliding tab indicator and a smooth fade/slide transition instead of
   an instant swap.
2. **Automatic book covers** — adding a book (title + optional ISBN) now
   auto-fetches a real cover from Open Library / Google Books. A **Refresh
   Covers** button backfills any existing books that don't have one.
3. **Delete User — fully fixed** — permanently removes the account and all
   related data from PostgreSQL; the user can never log in again.
4. **Payment confirmation** — after a successful payment, the User ID and a
   login link are emailed automatically. Copying the ID on the confirmation
   screen auto-redirects to the login page.
5. **Plans simplified** — the admin "Add Slot" feature and the Late Night
   slot have been permanently removed. Exactly four shifts and four plan
   durations remain.
6. **Forgot ID (email-based)** — enter your registered email and your User
   ID is sent to it securely.
7. **Smarter notifications** — unread notices pop up automatically the first
   time you log in each session, and are auto-deleted 24 hours after being
   read.
8. **Automatic membership expiry** — a background job checks every hour;
   expired memberships release their seat and are blocked from logging in.
9. **Upgrade Plan** — clicking Upgrade jumps straight to seat selection for
   the new plan, then to a payment that charges only the new plan (same
   User ID, same account).
10. **Full PostgreSQL integration** — every piece of data (users, plans,
    seats, payments, transaction history, notifications, logs, etc.) now
    lives in a proper relational database with constraints and
    relationships, managed via pgAdmin. See `sql/schema.sql`.

## What was removed / cleaned up

- The old `backend/` folder was an incomplete, disconnected scaffold that
  was never wired into `package.json`'s start script — it has been removed
  in favor of one clean, working structure at the project root.
- The old JSON-file database (`db.js` + `database.json`) has been replaced
  by PostgreSQL. Your original data is preserved at
  `legacy-data-backup/database.json` and can be imported with
  `npm run migrate-data`.

## Tech stack

- **Backend:** Node.js, Express, PostgreSQL (`pg`), Nodemailer, node-cron, Axios
- **Frontend:** unchanged plain HTML/CSS/JS (animations & new flows added in place)
- **Database:** PostgreSQL, managed via pgAdmin
