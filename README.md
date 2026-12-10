# ReFind – Smart Community Lost and Found Platform

A text-only community lost and found website. Users report lost or found items, get match suggestions, send private claims, and an admin verifies ownership before any contact details are shared. **There is no photo or image upload anywhere.**

Stack: HTML, CSS, JavaScript (frontend) · Node.js + Express (backend) · MongoDB with Mongoose.

## 1. Install

Requirements: Node.js 18 or newer, and MongoDB (local or Atlas).

```bash
cd refind
npm install
cp .env.example .env        # Windows: copy .env.example .env
```

## 2. Connect MongoDB

Open `.env` and set:

- `JWT_SECRET` to any long random text.
- `MONGODB_URI`:
  - **Local MongoDB:** keep `mongodb://127.0.0.1:27017/refind` (MongoDB must be running).
  - **MongoDB Atlas:** create a free cluster, add a database user, allow your IP under *Network Access*, click *Connect → Drivers*, copy the connection string, and paste it with your password and `/refind` as the database name.
- `ADMIN_EMAIL` and `ADMIN_PASSWORD`: the admin account is created automatically on first start. Change the default password.

## 3. Load demo data (optional)

```bash
npm run seed
```
This **deletes all existing ReFind data** and adds demo users, items, a possible match, and one pending claim.

| Role | Email | Password |
|---|---|---|
| Admin | admin@refind.com | Admin@123 (or your `.env` value) |
| User | asha@example.com | Password123 |
| User | ravi@example.com | Password123 |
| User | meera@example.com | Password123 |

## 4. Run

```bash
npm start
```
Open http://localhost:3000

## Try the full flow
1. Log in as `asha@example.com`. Open **My Dashboard → My Reports → View matches** on "Black Wallet". It matches Ravi's "Black Leather Wallet".
2. Log in as `ravi@example.com`, open **Browse Items**, and claim Meera's or Asha's items, or log in as Asha and claim the wallet (a pending claim already exists from the seed).
3. Log in as admin, open **Admin → Claims**, compare both private detail columns, and approve or reject.
4. After approval, both users see handover contact details under **My Claims**. Admin can then **Mark returned**.

## Features and where they live
| Feature | Where |
|---|---|
| Register, login, logout (bcrypt + JWT in httpOnly cookie) | `backend/routes/auth.js` |
| Lost / found reports (text only) | `backend/routes/items.js`, `report-*.html` |
| Search, filters, sort | `GET /api/items`, `browse.html` |
| Matching (category, name, location, date, keywords) | `backend/utils/match.js` |
| Claims and verification | `backend/routes/claims.js`, `backend/routes/admin.js` |
| Admin dashboard | `admin.html` |
| Notifications (stored in MongoDB, refreshed every 30s) | `backend/routes/notifications.js` |
| User dashboard and history | `dashboard.html` |

Collections: `users`, `lostitems`, `founditems`, `claims`, `notifications`.

## Matching rules
Only items in the **same category** are compared. Score (0–100) = category 25 + name similarity 30 + location similarity 20 + date closeness 10 + description keywords 15. Scores of 50 or more are shown as *possible matches*. A match never confirms ownership; only admin approval does.

## Privacy and security
- Passwords are hashed with bcrypt. Sessions use a signed JWT in an httpOnly cookie.
- Public APIs never return identifying details, claim details, emails or phone numbers.
- Contact details are revealed only to the two parties after an admin approves a claim.
- Admin routes require an admin role. Users can only view or delete their own reports.
- Input is validated in the browser and again on the server; output is HTML-escaped.
- Secrets live in `.env` (never commit it).

## Things you must know
- **Forgot password:** this project does not send email. The reset link is printed in the **server terminal**. To send real emails you would add an email service (for example Nodemailer with SMTP) in `routes/auth.js`.
- For deployment over HTTPS set `NODE_ENV=production` so cookies are marked secure.

## Folder structure
```
refind/
├── frontend/   (HTML pages, css/style.css, js/)
├── backend/    (server.js, seed.js, config/, models/, routes/, middleware/, utils/)
├── .env.example
├── package.json
└── README.md
```
