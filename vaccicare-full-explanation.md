# VacciCare — Full Project Explanation (Interview Prep)

## 1. The Problem & Concept

Parents need to track vaccination schedules for their kids, but doses are spread across years with strict timing windows — miss one, health risks go up. VacciCare digitizes that: it tracks each child's schedule, tells parents what's due, and lets them book it.

**How to say it:** "It's a digital immunization tracker + booking system for parents, built to solve the real problem of missed/delayed childhood vaccinations in India."

---

## 2. Frontend (React, deployed on Vercel)

**What it does:**
- Landing page — the public-facing entry point, explains the app before login
- Auth screens — signup/login forms
- Child profile management — add/edit children under a parent account
- Due-date calculator UI — shows upcoming/overdue vaccines per child
- Booking flow — pick a slot, confirm, view booking history, cancel a booking
- PDF certificate download button
- Dark mode toggle
- Responsive layout (mobile + desktop)
- Toast notifications (success/error feedback instead of browser alerts)
- Loading spinners (so the UI doesn't look frozen during API calls)

**How to explain the architecture choice:** React was picked for component reusability — child profile cards, booking cards, and toast components all get reused across pages instead of rewriting HTML each time. It's a single-page app (SPA), meaning navigation happens client-side without full page reloads, and it talks to the backend purely through REST API calls.

**Deployment detail worth mentioning:** Originally hosted on Netlify, migrated to Vercel after hitting Netlify's bandwidth limits — a real constraint you hit and solved, not just a tutorial deploy.

---

## 3. Backend (Node.js + Express, deployed on Render)

**What it does:**
- Exposes REST API endpoints (e.g., `/api/auth`, `/api/children`, `/api/bookings`)
- Handles business logic: due-date calculations, booking validation, role checks
- Talks to MongoDB Atlas for persistence
- Talks to Resend (email) and Fast2SMS (SMS) for reminders
- Issues and verifies JWTs for auth

**How to explain it:** Express gives you routing + middleware in a lightweight way — middleware is the key concept to be fluent in, since that's how auth checks, error handling, and logging typically get layered onto routes without duplicating code in every handler.

**Deployment detail worth mentioning:** Originally on Railway, migrated to Render after Railway credits were exhausted. Good interview line: "I had to think about hosting costs and free-tier limits like a real deployment, not just a class project."

---

## 4. Database (MongoDB Atlas)

**Why NoSQL here:** Each child can have a variable number of vaccine records, and the shape of that data isn't uniform enough to force into rigid SQL tables cleanly for a fast-moving solo project. MongoDB's document model lets you nest a child's vaccine history directly in their record.

**Likely collections to describe (be ready to sketch this if asked):**
- `Users` (parent accounts + admin accounts, with role field)
- `Children` (linked to a parent, DOB, vaccine records)
- `Bookings` (linked to child + slot + status)

**A real bug you fixed here:** MongoDB Atlas connection was failing due to a DNS/SRV resolution issue — fixed by hardcoding Google DNS (8.8.8.8) in `server.js`. This is a strong answer to "tell me about a hard bug" because it's below the application layer — most junior devs never touch DNS resolution.

---

## 5. Authentication (JWT)

**Flow to explain clearly (interviewers test this a lot):**
1. User logs in with email/password
2. Backend verifies credentials, signs a JWT containing user ID + role
3. Frontend stores that token and attaches it as an `Authorization: Bearer <token>` header on every protected request
4. Backend middleware verifies the token on each request before letting it reach the route handler

**Be ready for the follow-up:** "Where do you store the token, and what's the risk?" If it's in `localStorage`, be upfront that it's vulnerable to XSS — a more production-grade setup would use an httpOnly cookie. Naming this tradeoff yourself makes you look more senior, not less.

**The recurring bug here:** Admin role detection had issues across multiple sessions — the JWT/role check for "is this user an admin" kept breaking. If asked what finally fixed it, be ready to explain the actual root cause (worth re-checking your code so you're not guessing in the room).

---

## 6. Core Feature Logic: Due-Date Calculator

This is your most "unique" feature — not just CRUD, so lead with it.

**How to explain it:** Given a child's date of birth, the calculator compares it against a standard immunization schedule (like India's Universal Immunization Programme schedule) to compute which vaccines are due now, upcoming, or overdue. This is date-math + a static reference schedule, not fetched from an external API — worth confirming that's actually how you built it before the interview.

---

## 7. Booking System

**What it does:** Lets a parent pick a vaccine + slot, creates a booking record tied to the child, and supports viewing/cancelling.

**Good interview questions to expect:** "How do you prevent double-booking the same slot?" and "What happens on cancellation — is the slot freed up?" — make sure you actually know the answer for your implementation, since this is the most natural follow-up.

---

## 8. Notifications (Resend + Fast2SMS)

**Email:** Originally used Gmail SMTP, switched to the Resend API.
**Why that switch matters as a talking point:** Gmail SMTP has sending limits and isn't designed for transactional app email — it's fine for a toy project but breaks down in practice (rate limits, spam flags). Resend is a dedicated transactional email API, which is the "correct" tool for this job. This shows you didn't just get it working, you upgraded to the right approach.

**SMS:** Fast2SMS handles the SMS reminder side — relevant in the Indian market where SMS still reaches users more reliably than push notifications for many demographics.

---

## 9. PDF Certificate Export

Generates a downloadable vaccination certificate for a child. Be ready to name the library you used (e.g., `pdfkit`, `jsPDF`, `puppeteer` — whichever it actually was) since "how did you generate the PDF" is a natural follow-up.

---

## 10. Admin Panel

A separate role (`admin`) with elevated permissions — likely to view all bookings/users rather than just their own. This is where the recurring role-detection bug lived, so it's worth having the actual fix fresh in memory.

---

## 11. UX Polish (small but interview-relevant)

- **Dark mode** — shows you think about accessibility/user preference, not just core function
- **Toast notifications** — shows attention to UX feedback loops instead of jarring `alert()` calls
- **Loading spinners** — shows you handle async states properly instead of a frozen-looking UI
- **Mobile responsiveness** — shows you tested beyond desktop-only

These are small, but interviewers often ask "what did you focus on beyond just making it work?" — this is your answer.

---

## 12. Deployment & DevOps Story

This is genuinely a strong section — most student projects never touch this.

- Frontend: Netlify → Vercel (bandwidth limits)
- Backend: Railway → Render (credits exhausted)
- Fixed a `dotenvx` vs `dotenv` dependency mixup that broke the Railway deploy
- Fixed Windows PowerShell execution policy blocking `npm` locally (switched to Command Prompt)
- Fixed Linux case-sensitivity bugs with Git — file paths that worked on Windows broke on the Linux-based deploy server

**Why this section matters:** these are the bugs that make you sound like you've actually shipped something, not just followed a tutorial. Interviewers often care more about *how you debugged* than what the final feature does.

---

## 13. What's Missing (own it, don't hide it)

- No automated test suite yet (`npm test` is still a placeholder) — say you'd add Jest/RTL next
- No CI/CD pipeline — deploys are manual pushes to Vercel/Render
- JWTs are likely long-lived with no refresh token flow — a production hardening step you'd add

Naming these unprompted, before they ask "what would you improve?" is one of the strongest interview moves you can make — it signals self-awareness over defensiveness.

---

## Quick Reference Card

- **Stack**: React / Node+Express / MongoDB Atlas / JWT
- **Hosting**: Vercel (frontend) + Render (backend)
- **Integrations**: Resend (email), Fast2SMS (SMS)
- **Key feature to demo first**: due-date calculator (most unique, shows domain logic, not just CRUD)
- **Best debugging story**: DNS/MongoDB Atlas SRV fix
- **Known gap to own**: no test suite yet
