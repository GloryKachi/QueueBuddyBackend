# QueueBuddy

**A digital waiting line for small clinics.**
Patients join the queue from their phone, see exactly where they are, and get a WhatsApp message when they should get ready and when it's their turn. Clinic staff run the whole line from one simple web page.

---

## Table of contents

1. [The problem](#1-the-problem)
2. [The idea in one minute](#2-the-idea-in-one-minute)
3. [Who uses it](#3-who-uses-it)
4. [A day with QueueBuddy (walkthrough)](#4-a-day-with-queuebuddy-walkthrough)
5. [Features](#5-features)
6. [How the queue works](#6-how-the-queue-works)
7. [WhatsApp notifications](#7-whatsapp-notifications)
8. [Screens and pages](#8-screens-and-pages)
9. [How it is built (for developers)](#9-how-it-is-built-for-developers)
10. [Run it on your own computer](#10-run-it-on-your-own-computer)
11. [Configuration reference](#11-configuration-reference)
12. [Deploying it online](#12-deploying-it-online)
13. [API overview](#13-api-overview)
14. [Security and privacy](#14-security-and-privacy)
15. [Known limitations](#15-known-limitations)
16. [Roadmap](#16-roadmap)
17. [Troubleshooting](#17-troubleshooting)
18. [Glossary](#18-glossary)

---

## 1. The problem

In many small clinics, patients arrive early, sit in a crowded waiting room, and have no idea how long they will wait. They cannot leave to buy food, run an errand or rest at home, because they might miss their turn. Receptionists spend their day answering "How many people are before me?" and calling names across the room.

## 2. The idea in one minute

QueueBuddy replaces the paper list and the shouting with a live digital queue:

- A patient asks to join the clinic's queue from their phone.
- The clinic confirms the request and assigns the patient to a doctor.
- The patient sees their **position**, the **ticket now being served**, and an **estimated wait**, updating every few seconds.
- QueueBuddy sends a **WhatsApp message** when the patient is **next** ("please be ready") and when **it is their turn** ("please go to the doctor").

No app to download. Patients only need a phone with a browser and WhatsApp.

## 3. Who uses it

| Person | What they do in QueueBuddy |
|---|---|
| **Clinic admin / front desk** | Creates the clinic, approves doctors, accepts or declines patient requests, assigns patients to doctors, and watches the whole queue. |
| **Doctor** | Switches **On duty / Off duty**, sees only their own patients, and presses **Call next patient** when ready. |
| **Patient** | Signs up with the clinic's code, picks a doctor (optional), requests a place, and follows their progress. |

## 4. A day with QueueBuddy (walkthrough)

1. **Set-up (once).** The clinic admin signs up and gets a **6-character clinic code**, for example `K7P2QX`. Doctors register using that code, and the admin approves each one.
2. **Morning.** Dr. Ngozi opens QueueBuddy and flips **On duty**. Patients can now see her in the list of available doctors.
3. **Patient arrives (or stays home).** Amaka signs up with the clinic code, chooses Dr. Ngozi, and taps **Request to join the queue**.
4. **Front desk reacts.** The admin sees a notification, "New join request: Amaka", and presses **Accept**. Amaka receives ticket **#6** and sees "2 people ahead of you, about 20 minutes".
5. **If the clinic cannot take her**, the admin presses **Decline** and types a short reason ("Clinic closes early today"). Amaka sees that reason on her screen.
6. **The line moves.** Dr. Ngozi finishes a consultation and presses **Call next patient**. Amaka is now the first in line, so she gets a WhatsApp message: *"You're next. Please be ready."*
7. **Her turn.** Dr. Ngozi presses **Call next patient** again. Amaka's screen turns green and WhatsApp says: *"It's your turn! Please go to Dr. Ngozi now."*
8. **Done.** The visit is marked complete, and the time it took is used to improve the wait estimates for everyone after her.

## 5. Features

**For the clinic**
- Clinic sign-up with email verification and a shareable clinic code
- Doctor registration with licence number, plus admin approval (and suspension)
- Join requests that the admin accepts or declines, with a short reason shown to the patient
- Admin assigns each patient to a doctor, and can move a waiting patient to another doctor
- One queue per clinic per day, with a filter tab per doctor
- "Call next patient" for each doctor, plus a keyboard shortcut (press **N**)
- Front-desk "Notify" button to ask a waiting patient to come to the desk (turns **Late** after 10 minutes)
- No-show and remove actions, with confirmation
- Live statistics: patients waiting, average consultation time, longest wait, patients served today
- Browser tab title shows the number of pending requests, and a pop-up appears for each new one
- Offline banner when the connection drops

**For doctors**
- On duty / Off duty switch
- A private view showing only their own patients and the requests meant for them

**For patients**
- Sign up with the clinic code
- See which doctors are on duty and how many people are waiting for each
- Live position, "now serving" ticket and estimated wait
- A feed of updates (accepted, declined with reason, you're next, it's your turn)
- WhatsApp alerts

## 6. How the queue works

- **One queue per clinic per day.** Ticket numbers restart each day.
- **A patient gets a ticket only when accepted.** Before that, the request is *pending* and has no number. This keeps numbers fair and stops fake requests from taking places.
- **Each patient belongs to one doctor.** A patient is in one line at a time and can only have one active request per day.
- **Statuses of a queue entry**

| Status | Meaning |
|---|---|
| `PENDING` | Requested, waiting for the clinic's decision |
| `WAITING` | Accepted, has a ticket, waiting for the doctor |
| `SERVING` | Called, currently with the doctor |
| `DONE` | Visit finished |
| `SKIPPED` | Marked as a no-show |
| `CANCELLED` | Patient left, or staff removed them |
| `REJECTED` | Request declined (with a reason) |

- **What staff see for waiting patients:** `NEXT` (first in that doctor's line), `WAITING`, `NOTIFIED` (desk asked them to come), `LATE` (notified more than 10 minutes ago).
- **Estimated wait** = (people ahead of the patient in the same doctor's line, plus one if the doctor is currently with someone) × the clinic's **average consultation time**.
- **Average consultation time** is worked out each day from finished visits. Until there is data, the system assumes **10 minutes**.
- **"Call next"** finishes the doctor's current patient automatically, moves the next patient to *serving*, and notifies the person after them.

## 7. WhatsApp notifications

Every important event creates a message that is saved in the patient's **Updates** feed and also sent to their WhatsApp number:

| Event | Message idea |
|---|---|
| Request accepted | Your number is #6, you'll see Dr. Ngozi, 2 people ahead |
| Request declined | Not accepted, with the reason |
| Moved to another doctor | You've been moved to Dr. X, ticket unchanged |
| **You're next** | Please be ready, the doctor will call you shortly |
| **Your turn** | Please go to the doctor now |
| Front desk call | The desk is asking for you |

Messages are sent through **Twilio's WhatsApp API**. They are sent only after the change has been safely saved, and sending never slows down or breaks the queue.

> **Sandbox note.** The project currently uses Twilio's free **sandbox**. In the sandbox the sender appears as "Twilio Sandbox", and each patient must send a one-time `join <your-phrase>` message to the sandbox number before they can receive messages (the patient screen has a button for that). A branded sender such as "Grace Family Clinic" needs an approved WhatsApp Business sender, which is a production step.

## 8. Screens and pages

| Page | Who | Purpose |
|---|---|---|
| `/register/clinic` | New clinic | Two-step sign-up; shows the clinic code at the end |
| `/register/doctor` | Doctor | Register with the clinic code, licence and phone |
| `/register/patient` | Patient | Register with the clinic code |
| `/check-email`, `/verify-email` | Everyone | Confirm the email address using the emailed link |
| `/login` | Everyone | Sign in; sends people to the right home page |
| `/queue` | Admin, doctor | Live queue, requests, call next, stats |
| `/admin/doctors` | Admin | Approve or suspend doctors, copy the clinic code |
| `/my-queue` | Patient | Join the queue, track position, see doctors and updates |

## 9. How it is built (for developers)

```
 Patient / Admin / Doctor (browser)
              │
              ▼
   ┌────────────────────────┐        ┌──────────────────────┐
   │ Frontend (Next.js)     │  HTTPS │ Backend (Spring Boot)│
   │ Vercel                 │ ─────► │ Render               │
   └────────────────────────┘  JSON  └──────────┬───────────┘
                                                │
                     ┌──────────────────────────┼─────────────────────────┐
                     ▼                          ▼                         ▼
             PostgreSQL (Neon)        Twilio WhatsApp API      Gmail relay (Google
             all clinic data          queue messages           Apps Script) – emails
```

**Backend** (`QueueBuddyBackend`, package `com.queuebuddy.queuebuddy`)
- Java 21, Spring Boot 4.1, Maven, Spring Data JPA (Hibernate), Lombok
- PostgreSQL. Tables are created and updated automatically (`ddl-auto=update`)
- Spring Security with **JWT** (HS256). The token carries the user's role and clinic
- Consistent error format: `{ "code": "...", "message": "...", "fieldErrors": {...} }`
- Multi-tenant: every record belongs to a clinic, and every query is scoped to the caller's clinic
- Ticket numbering is protected by a database lock on the clinic row, so two people can never get the same number
- WhatsApp sending is event-driven and asynchronous (it runs only after the database transaction commits)

Main folders: `controller/` (HTTP endpoints), `service/` (business rules such as `QueueService`), `repository/` (database access), `entity/` (tables), `dto/` (request and response shapes), `config/` (security, clock, async).

**Frontend** (`queue_buddy_frontend_main`)
- Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4, shadcn/ui, react-hook-form + zod, lucide-react, sonner (toasts)
- Route groups `(auth)` and `(dashboard)`; feature-based folders `features/auth`, `features/admin`, `features/queue`
- Pages refresh themselves every 5 seconds by polling the API
- The login token is kept in the browser's local storage

**Brand:** blue and white (primary `#1565C0`), Plus Jakarta Sans font.

## 10. Run it on your own computer

### What you need
- Java 21 and Git
- Node.js 20 or newer
- PostgreSQL 14 or newer

### 1. Get the code
```bash
git clone https://github.com/GloryKachi/QueueBuddyBackend.git
git clone <frontend-repository-url>
```

### 2. Create the database
```sql
CREATE USER queuebuddy_app WITH PASSWORD 'choose-a-password';
CREATE DATABASE queuebuddy OWNER queuebuddy_app;
```

### 3. Start the backend
In the backend folder, create a file named `.env` (it is git-ignored, never commit it):
```
DB_PASSWORD=choose-a-password
JWT_SECRET=any-long-random-string-of-32-or-more-characters
```
Then run:
```bash
./mvnw spring-boot:run
```
The API starts on `http://localhost:8080`. The tables are created on the first start. Check `http://localhost:8080/actuator/health` shows `{"status":"UP"}`.

### 4. Start the frontend
In the frontend folder, create `.env.local`:
```
NEXT_PUBLIC_API_URL=http://localhost:8080
```
Then:
```bash
npm install
npm run dev
```
Open **http://localhost:3000** (use `localhost`, not your network IP address).

### 5. Try it end to end
Open three browser windows (one normal, one private, one in a different browser):

1. **Admin:** register a clinic and verify the email. Copy the clinic code.
2. **Doctor:** register with the clinic code, verify the email, and have the admin approve the doctor under **Doctors**. Then log in and switch **On duty**.
3. **Patient:** register with the clinic code, verify, log in, pick the doctor and request to join.
4. **Admin:** accept the request. **Doctor:** press **Call next patient**. Watch the patient's screen update.

> Without email or WhatsApp keys set, nothing is sent. Instead, each verification email and WhatsApp message is **printed in the backend console**. Copy the verification link from there.

## 11. Configuration reference

All secrets live in environment variables, never in the code.

**Backend**

| Variable | Required | What it is |
|---|---|---|
| `DB_URL` | online only | JDBC address, e.g. `jdbc:postgresql://host/dbname?sslmode=require`. Defaults to local Postgres |
| `DB_USERNAME` | no | Database user (default `queuebuddy_app`) |
| `DB_PASSWORD` | yes | Database password |
| `JWT_SECRET` | yes | Long random string used to sign login tokens |
| `FRONTEND_URL` | online only | Address of the website, used inside email links. One URL only |
| `CORS_ORIGINS` | online only | Websites allowed to call the API, comma-separated |
| `MAIL_SCRIPT_URL`, `MAIL_SECRET` | for real emails | Gmail relay (Google Apps Script web app) address and its shared secret |
| `MAIL_FROM_NAME` | no | Display name on emails (default `QueueBuddy`) |
| `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN` | for WhatsApp | Twilio credentials |
| `TWILIO_WHATSAPP_FROM` | no | Sender, default `whatsapp:+14155238886` (Twilio sandbox) |
| `SHOW_SQL` | no | `true` prints database queries |
| `PORT` | set by host | Port to listen on (default 8080) |

**Frontend**

| Variable | What it is |
|---|---|
| `NEXT_PUBLIC_API_URL` | Address of the backend |
| `NEXT_PUBLIC_WHATSAPP_NUMBER` | Twilio sandbox number, digits only (shows the "Turn on WhatsApp updates" button) |
| `NEXT_PUBLIC_WHATSAPP_JOIN_CODE` | The sandbox phrase that follows `join` |

`NEXT_PUBLIC_` values are fixed when the site is built, so redeploy after changing them.

## 12. Deploying it online

| Part | Service | Notes |
|---|---|---|
| Database | **Neon** (free PostgreSQL) | Turn *connection pooling* off and use the direct host |
| Backend | **Render** (Docker web service) | Free tier sleeps after about 15 minutes without traffic, so the first request can take up to a minute. Set the health check path to `/actuator/health` |
| Frontend | **Vercel** | Set the root directory if the project is in a subfolder |

Order: **database → backend → frontend → update the backend's `FRONTEND_URL` and `CORS_ORIGINS`** with the frontend's address.

Render free services block outgoing SMTP, which is why emails go through an HTTPS-based Gmail relay instead of a normal mail server.

## 13. API overview

All paths start with `/api`. Everything except `/api/auth/**` needs `Authorization: Bearer <token>`.

| Method and path | Who | What it does |
|---|---|---|
| `/auth/**` | Anyone | Registration (clinic, doctor, patient), email verification, resend link, `POST /auth/login` |
| `GET /me` | Signed in | Current user and clinic |
| `GET /admin/doctors` | Admin | List the clinic's doctors |
| `POST /admin/doctors/{id}/approve` · `/suspend` | Admin | Approve or suspend a doctor |
| `GET /queue` | Admin, doctor | Live snapshot: requests, waiting, serving, stats, doctors |
| `POST /queue/entries/{id}/accept` | Admin, doctor | Accept a request (admin chooses the doctor) |
| `POST /queue/entries/{id}/reject` | Admin, doctor | Decline with a reason |
| `POST /queue/entries/{id}/assign` | Admin | Move a waiting patient to another doctor |
| `POST /queue/entries/{id}/complete` · `/skip` · `/cancel` · `/notify` | Admin, doctor | Finish, mark no-show, remove, call to desk |
| `POST /queue/call-next` | Admin (with `?doctorId=`), doctor | Serve the next patient |
| `GET`/`PUT /doctor/duty` | Doctor | Read or set On duty / Off duty |
| `GET /me/queue` | Patient | My status, doctors list, updates |
| `POST /me/queue/request` | Patient | Ask to join (optional `doctorId`) |
| `POST /me/queue/cancel` | Patient | Leave the queue |

## 14. Security and privacy

- Passwords are stored hashed, never in plain text.
- Verification links use random single-use tokens that expire after 15 minutes. Only a hash of the token is stored.
- Login tokens are signed (JWT) and expire after 8 hours.
- Each role can only reach its own endpoints, and every request is limited to the caller's own clinic. A doctor cannot act on another doctor's patients.
- Staff screens show patient phone numbers **partly masked**.
- Phone numbers are normalised to the Nigerian `+234` format.
- Secrets live in environment variables and a git-ignored `.env` file.
- QueueBuddy collects **no health information**. Patients are not asked why they are visiting.

## 15. Known limitations

- **WhatsApp runs on Twilio's sandbox.** The sender is "Twilio Sandbox", each patient must join the sandbox once, and free-form messages only reach patients whose WhatsApp session is open (they messaged the sandbox in the last 24 hours).
- **Notifications are one-way.** Patients cannot reply with commands like `STATUS` or `CANCEL` on WhatsApp yet. Joining and leaving the queue happen on the website.
- **"Forgot password" is not built yet.**
- **No public waiting-room board, QR poster, daily summary or settings page yet.**
- **Free hosting tiers.** The backend can be slow on the first request after a quiet period.
- The code file `ResendEmailService` keeps an old name from an earlier email provider, but it now sends through the Gmail relay.
- Updates use polling every 5 seconds, not instant push connections.

## 16. Roadmap

1. Forgot-password and reset flow
2. Two-way WhatsApp bot (`JOIN`, `STATUS`, `CANCEL`, `HELP`) and a QR code that opens WhatsApp with `JOIN` filled in
3. Branded WhatsApp Business sender and approved message templates
4. Public waiting-room board (full-screen TV page)
5. Daily summary (patients served, average wait, busiest hour, no-shows) and clinic settings
6. Configurable "you're next" alert (for example, when 2 places away)
7. Automated tests and a CI pipeline

## 17. Troubleshooting

| Problem | Likely cause and fix |
|---|---|
| Backend will not start: `Could not resolve placeholder 'JWT_SECRET'` | `.env` is missing or not in the backend root folder |
| `password authentication failed` | Wrong `DB_PASSWORD` or `DB_USERNAME`. Re-copy them without spaces or quotes |
| Backend starts but connects to `localhost` online | `DB_URL` is not set on the host |
| Website shows a network or CORS error | `NEXT_PUBLIC_API_URL` is wrong, or the site's address is missing from `CORS_ORIGINS` |
| Site works on `localhost` but not on a network IP | Open it using `localhost`, or add the IP to the allowed origins |
| Verification email does not arrive | Mail relay is not configured. Copy the link from the backend log. Check spam |
| No WhatsApp message arrives | Twilio keys missing, the patient has not joined the sandbox, or the number saved on the account is not their WhatsApp number. Check the backend log for `WhatsApp sent` or `failed` |
| A doctor cannot be chosen by patients | The doctor is not approved, or is **Off duty** |
| `Peer authentication failed` in psql on Ubuntu | Use `sudo -u postgres psql` |
| Build error mentioning `visitType` | Leftover code from an older version. Delete that reference |
| Database changes do not apply | Hibernate only adds new columns. Drop the old table (development data only) and restart |

## 18. Glossary

- **Clinic code:** 6-character code that links patients and doctors to their clinic.
- **Queue entry / ticket:** one patient's place in the line for one day.
- **On duty:** a doctor is available and visible to patients.
- **Snapshot:** the full current state of the queue, fetched by the page every few seconds.
- **JWT:** a signed token the browser sends with each request to prove who the user is.
- **Sandbox:** Twilio's free testing area for WhatsApp messages.
- **API:** the set of web addresses the frontend uses to talk to the backend.
- **CORS:** the browser rule that decides which websites may call the backend.
- **Environment variable:** a setting (often a secret) supplied outside the code.
