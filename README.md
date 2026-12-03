# LaunchITJEE — Complete Project Guideline

Prepared 31 October 2026 from the files shared so far (45+ files: backend, frontend JS, all HTML pages, all CSS, config, one chapter page, and the database column listing).

**How to read this document**
- Sections 1–7 explain what the portal is and what every file does.
- Section 8 lists every problem found, ordered by how urgent it is, with the file, the cause and the fix.
- Section 9 is a pre-launch checklist. Section 10 lists what I could not verify.
- Nothing here has been changed in your code. Where a fix is described, it is a recommendation for you to decide on.

---

## 1. What the portal is

**LaunchITJEE** is a JEE preparation website under the parent domain `notry.in` (live at `launchitjee.notry.in`, per the sitemap). It is a separate portal from Launchit (Class 8–10), sharing only the parent company, the Instagram ID (@noexcusejusttry) and the owner. Tagline: **"No excuse. Just try."**

It offers three things:

| Offer | What the student gets | Status in the code |
|---|---|---|
| **PYQ / mock tests** | JEE Main previous-year papers in a replica of the real NTA exam screen (timer, question palette, MCQ + numerical keypad, marking scheme), followed by a detailed analysis (subject, chapter, time per question) | Engine works; question bank is almost empty (2 sample questions) |
| **Chapter-wise notes** | Class 11 and 12 notes by subject and chapter; chapter 1 free, other chapters paid | One real chapter exists (Electrostatics); the listing page shows 57 chapter slots |
| **Subscription** | Test-series pass (30 days or 365 days) and per-chapter notes purchase with a multi-buy discount, paid through Razorpay | Working checkout; see Section 8 for serious payment-security problems |

**Free trial:** every new account gets a 3-day trial that unlocks all papers (`users.trial_ends_at`, set by a column default).

### Technology

| Layer | Technology |
|---|---|
| Frontend | Plain HTML, CSS and JavaScript (no framework, no build step). MathJax for maths. Tailwind via CDN on the 404 and error pages only |
| Backend | Node.js + Express 4 (`server/server.js`), deployed as a Vercel serverless function |
| Database | PostgreSQL on Supabase (connected through the pooler, `pg` library) |
| Passwords | argon2id |
| Sessions | JWT in an httpOnly cookie, 12-hour expiry |
| Payments | Razorpay (Orders API + checkout.js) |
| Email | Nodemailer over Gmail SMTP (password-reset and security OTPs) |
| Hosting | Vercel (static files + one serverless function), Vercel Speed Insights |

---

## 2. How the pieces fit together

```
Browser
  │
  ├── static pages (public/*.html, css/, js/, notes/…)  ──►  Vercel CDN (no login check, no security headers from Express)
  │
  └── /api/*  ──►  Vercel serverless function (server/server.js, Express)
                      ├── /api/auth/*      server/routes/auth.js      register, login, logout, me, OTP flows
                      ├── /api/payment/*   server/routes/payment.js   create-order, verify-payment, status
                      ├── /api/notes/*     server/routes/notes.js     my-access, access/:chapterKey
                      └── /api/*           server/routes/tests.js     questions, attempts, analysis
                                              │
                                              └── server/db.js  ──►  Supabase PostgreSQL
```

Key point: **static pages are served directly by Vercel and never pass through Express.** Express features such as `helmet` security headers, the 404 handler and the page-serving error handler only apply to `/api/*` requests in production (and to everything when you run locally). This matters for several findings below.

### Routing (`vercel.json`)
Order of rules: `/api/*` → Express; `/` → `public/index.html`; any other path → `public/<path>` only if that file exists (`check: true`); everything else → `public/404.html` with status 404.

### Typical student journey
1. Home (`index.html`) → intro animation → hero and feature cards.
2. Register or log in (`login.html`) → cookie set, tab flag `jee_session_active` stored in `sessionStorage`.
3. Browse tests (`tests.html`) or notes (`notes.html`); locked items are greyed out unless the trial or a subscription is active.
4. Start a paper → `attempt-test.html?paper=jm-2026-04-02-morning` → `test-engine.js` loads questions from `/api/questions/<key>`, runs the exam, scores it in the browser and saves the attempt to `/api/attempts`.
5. Profile (`profile.html`) shows history and a detailed analysis modal per attempt.
6. Subscription (`subscription.html`) → Razorpay checkout → `/api/payment/verify-payment` grants access.

---

## 3. Folder structure

```
Launchitjee/
├── package.json, package-lock.json, vercel.json, README.md (empty), .gitignore
├── server/
│   ├── server.js            Express app: security headers, CORS, rate limit, routes, 404/error handlers
│   ├── db.js                PostgreSQL pool
│   ├── middleware.js        requireAuth, requireAdmin
│   └── routes/              auth.js, payment.js, notes.js, tests.js
└── public/
    ├── *.html               index, login, notes, tests, attempt-test, subscription, profile, privacy, terms, refund, 404, error
    ├── error-reporter.js    global error catcher (overlay)
    ├── sitemap.xml
    ├── css/                 page stylesheets + heroimage.png
    ├── js/                  navbar, intro, profile, test-engine, test-key, questions-data, notes-* helpers
    ├── icon/                favicons, manifest
    └── notes/class12/physics/electrostatics/   the only chapter page so far
```

---

## 4. File-by-file reference

### 4.1 Backend (`server/`)

| File | What it does | Notes |
|---|---|---|
| `server.js` | Starts Express. Applies `helmet` (CSP etc.), CORS (origins from `ALLOWED_ORIGINS`), JSON/cookie parsing, an auth rate limiter (5 requests / 5 min on login and register), mounts routes, then the 404 handler and the central error handler. Exits at startup if `JWT_SECRET` is missing. Listens locally only when `NODE_ENV !== 'production'`; exports `app` for Vercel | Contains a temporary `/api/error-test` route (active only if `ENABLE_ERROR_TEST=1`); remove after testing |
| `db.js` | `pg` Pool using `DATABASE_URL`; SSL on in production or for Supabase pooler; pool size 1 (suits serverless) | SSL is set with `rejectUnauthorized:false` (see Section 8). A commented-out block shows how the OTP tables were created |
| `middleware.js` | `requireAuth` (any valid token) and `requireAdmin` (token with `role: 'admin'`). Token read from the `token` cookie or an `Authorization: Bearer` header | Role comes from the token, so it is only as fresh as the 12-hour token |
| `routes/auth.js` | Register (name, email, 10-digit mobile, strong password), login, logout, `/me`, update name/mobile, forgot-password by email OTP (10 min), security OTPs for changing email or password (14-day cooldown each) | OTPs are stored as SHA-256 hashes. Emails sent through Gmail SMTP |
| `routes/payment.js` | `create-order` (computes price, creates Razorpay order), `verify-payment` (checks signature, grants test pass and chapters), `status` (subscription + trial state) | Serious flaws, see 8.1 |
| `routes/notes.js` | `my-access` (which chapters the user owns) and `access/:chapterKey` | Missing two routes the frontend calls, see 8.3 |
| `routes/tests.js` | Fetch questions by test key (with subscription/trial gate), admin add/delete question, save attempt + per-question telemetry, list attempts, attempt analysis | Still shaped for the older Launchit data model, see 8.2 |

### 4.2 Frontend JavaScript (`public/js/` and root)

| File | Purpose |
|---|---|
| `navbar.js` | On every page: shows Login or Account button, wires Sign Out, provides `mailLink()` (Gmail compose on desktop, `mailto:` on phones) and converts `a[data-mail-to]` links. **Logs the user out whenever a page is opened in a tab that has no `jee_session_active` flag** |
| `intro.js` | The "NO EXCUSES JUST TRY" opening animation on the home page (about 2.4 s, tap to skip, respects reduced-motion) |
| `test-key.js` | Single source of truth for test keys. Parses `jm-2026-04-02-morning` or `c11-phy-03` into title, duration (JEE Main 180 min, chapter test 60 min) and marking (MCQ +4/−1, numerical +4/0) |
| `test-engine.js` | The whole exam: loads questions, builds the NTA-style screen, subject tabs, palette states, numerical keypad, timer based on a fixed end time, auto-save to `localStorage` (resume after refresh), submit summary, scoring in the browser, then POSTs the attempt |
| `questions-data.js` | Offline/static question bank and the written specification for the question format and keys. Currently holds 2 sample questions |
| `profile.js` | Profile page logic: attempt titles, the analysis modal (subject table, chapter strong/weak labels, per-question review), profile edit and the OTP flows for email/password change |
| `notes-timer.js` | Counts active reading seconds per chapter and sends them to `/api/notes/track-time` every 20 s |
| `notes-topic-links.js` | Guards cross-chapter links: checks `/api/notes/access/:key` before opening another chapter |
| `notes-watermark.js` | Tiles the student's name, email and phone faintly over the notes (deterrent against screenshot sharing) |
| `error-reporter.js` | Catches JavaScript errors, unhandled promise rejections and 5xx responses from `/api/*`, then shows `/error.html` as a full-screen overlay with a Reference ID and ready-made report links (Instagram, WhatsApp, Gmail). Nothing is sent to your server |

### 4.3 HTML pages

| Page | Purpose | Loads |
|---|---|---|
| `index.html` | Home: intro, hero, offer cards, key features, how it works, footer | index.css, intro.css, error-reporter, navbar, intro |
| `login.html` | Sliding login/register panels, forgot-password OTP flow | login.css, navbar |
| `notes.html` | Chapter library by class and subject; locks chapters the user has not bought | notes.css, navbar |
| `tests.html` | PYQ library (about 214 hard-coded paper cards, year filter) and practice-mode cards; locks papers unless trial/subscription is active | test.css, navbar |
| `attempt-test.html` | The exam screen shell (all CSS is inline) | error-reporter, MathJax, test-key, questions-data, test-engine |
| `subscription.html` | Plan builder: test pass option, class tabs, chapter checkboxes, live total, Razorpay checkout | subscription.css, Razorpay checkout.js, navbar |
| `profile.html` | Dashboard: details, plan, attempt history, analysis modal, security settings | index.css, profile.css, MathJax, navbar, profile.js |
| `privacy.html`, `terms.html`, `refund.html` | Legal pages (DPDP Act wording, 2-day refund window) | terms.css, navbar |
| `404.html` | Custom lamp-animation 404 page | Tailwind CDN |
| `error.html` | Custom error page and reporting options; also used as the overlay | Tailwind CDN |
| `notes/class12/physics/electrostatics/electrostatics.html` | The sample chapter page: sticky table of contents, formula/definition/proof/result boxes, solved examples, SVG figures, MathJax | notes-content.css, electrostatics.css |

### 4.4 Stylesheets (`public/css/`)

| File | Used by | Notes |
|---|---|---|
| `index.css` | index.html, profile.html | Main design tokens (dark slate `#0F172A`, gold `#F59E0B`, teal, coral), nav, hero, cards, footer. Contains a duplicated "Key Features" block and legacy exam/notes-reader rules |
| `intro.css` | index.html | Intro animation |
| `login.css`, `subscription.css`, `terms.css` | their pages | Each repeats the same tokens, nav and footer rules (copy-paste, see 8.8) |
| `notes.css`, `test.css`, `profile.css` | notes, tests, profile | Page-specific |
| `notes-content.css` | chapter pages | Shared notes components (TOC, formula box, sticky notes), JEE palette |
| `attempt-test.css` | **nothing** | Not linked by attempt-test.html (it has inline CSS). Safe to delete after confirming |
| `contact.css` | **nothing** | No contact page exists; it refers to a `css/style.css` that does not exist |
| `heroimage.png` | index.html | 1.6 MB, see 8.8 |

### 4.5 Config and assets

| File | Purpose |
|---|---|
| `package.json` | Dependencies: argon2, cookie-parser, cors, dotenv, express, express-rate-limit, helmet, jsonwebtoken, nodemailer, pg, razorpay. Only script: `start` |
| `vercel.json` | Build and routing config (Section 2) |
| `.gitignore` | `node_modules/`, `.env`, `.env.*`, `.vercel`, logs, OS files |
| `sitemap.xml` | 7 URLs (home, tests, notes, subscription, terms, refund, privacy) |
| `icon/` | Favicons, app icons, web manifest |
| `README.md` | Empty. This guideline can serve as the starting point |

---

## 5. Database

Tables seen in your Supabase listing and how the code uses them:

| Table | Purpose | Used by code you shared? |
|---|---|---|
| `users` | Accounts (`full_name`, email, phone, `password_hash`, `role`, `trial_ends_at`, `email_updated_at`, `password_updated_at`) | Yes. **Only `id` and `full_name` appeared in the listing (output was cut off), so the other columns are unverified** |
| `subscriptions` | Test-series passes: `plan`, `status`, `started_at`, `expires_at` | Yes |
| `user_notes_access` | Purchased chapters, 1-year expiry | Yes (the `ON CONFLICT (user_id, chapter_key)` in payment.js needs a unique index; not verifiable from the listing) |
| `questions` | Question bank rows (`test_key`, `subject`, `question_text`, `option_a..d`, `correct_index`, `image_path`, `explanation`) | Yes, but no columns for chapter, topic, class, numerical type or answer range |
| `attempts` | One row per test attempt (score, counts) | Yes |
| `test_responses` | Per-question telemetry (selected/correct option, time, review flag, `chapter`) | Yes, but no columns for numerical answers |
| `password_resets`, `profile_verifications` | Hashed OTPs with expiry | Yes |
| `notes_reading_time` | Reading seconds per user and chapter | **No.** The routes that would write it are not in notes.js |
| `payment_orders`, `promo_codes`, `promo_redemptions` | Order records and promo codes | **No.** payment.js does not use them |

---

## 6. Key flows in detail

### 6.1 Login and sessions
- Register/login set a `token` cookie: httpOnly, `sameSite=lax`, `secure` in production, no `maxAge` (so it ends when the browser closes); the JWT itself lasts 12 hours.
- The browser also keeps `sessionStorage.jee_session_active`. Pages use this flag to decide whether to show Login or Account, and `profile.html` redirects to login without it.
- `navbar.js` treats a tab without the flag as logged out **and calls `/api/auth/logout`, which clears the cookie for every tab**. See 8.4.
- Pages send `?redirect=` to the login page, but `login.html` never reads it; after login you always land on the home page.

### 6.2 Who can see what

| Resource | Rule actually enforced | Where |
|---|---|---|
| Questions of a paper | Logged in + active subscription or trial (server side). No free papers: `FREE_TEST_KEYS` is empty | tests.js |
| Paper cards on tests.html | Greyed out in the browser only; the server rule above is the real gate | tests.html |
| Chapter notes pages | **Nothing on the server.** The lock on notes.html is an alert in the browser; the HTML files are public | notes.html |
| Notes API (`/access/:key`) | Only informs the cross-chapter link helper | notes.js |

### 6.3 Payment (as written)
1. `subscription.html` sends `includeTest`, `testDays`, `counts` and `chapters` to `/create-order`.
2. Server prices test pass (30 days ₹20, 365 days ₹100) plus notes (₹20 per chapter, minus ₹0.20 per extra chapter within each subject) from **`counts`**, creates a Razorpay order.
3. After payment, the browser sends the signature plus the same options to `/verify-payment`; the server verifies the HMAC and grants a subscription row and `user_notes_access` rows (365 days) from the **request body**.

### 6.4 Taking a test
Key → `parseTestKey` → `/api/questions/<key>` (falls back to `questions-data.js` if the server is unreachable or returns no rows; if neither has questions, a clearly labelled 75-question **sample paper** is generated and never saved). Progress is auto-saved in `localStorage`; the timer uses a fixed end time. Scoring happens in the browser, then the attempt and all responses are POSTed.

### 6.5 Errors
`error-reporter.js` shows `/error.html` as an overlay for JavaScript errors and 5xx API responses. The student can send the details through Instagram (details are copied first), WhatsApp or Gmail. `404.html` handles unknown URLs. Nothing is sent to your server automatically.

### 6.6 Formats you maintain
- **Paper key:** `jm-<YYYY>-<MM>-<DD>-<morning|evening>` (JEE Main), `ja-<YYYY>-<p1|p2>` (Advanced, parsed by profile.js but **not yet by test-key.js**).
- **Chapter test key:** `c11-phy-03`, `c12-chem-07`, `c11-math-02`.
- **Question fields:** `subject, class, chapter, topic, type ("numerical" only), text, image, options, correctIndex, correctValue / correctRange, explanation`. Full specification is at the top of `questions-data.js`.
- **Environment variables (names only):** `PORT`, `DATABASE_URL`, `JWT_SECRET`, `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`, `ALLOWED_ORIGINS`, optional `ENABLE_ERROR_TEST`. Use `KEY=value` format only (a colon format is silently ignored by dotenv).

---

## 7. What works well (keep it)
- argon2id password hashing with a strong password rule; generic "Invalid email or password" on login.
- httpOnly session cookie; startup refuses to run without `JWT_SECRET`.
- OTPs hashed before storage, expire in 10 minutes; 14-day cooldown on email/password changes.
- Parameterised SQL everywhere (no string-built queries seen).
- HMAC signature check on Razorpay callbacks, and no card data touches your server.
- Escaping helper in `profile.js` for user-supplied values; ownership check on the attempt-analysis route.
- Test engine saves progress, uses a fixed end time and respects reduced-motion.
- Central error handler hides stack traces.

---

## 8. Problems found and what to change

Priority key: **CRITICAL** fix before accepting real money · **HIGH** fix before launch · **MEDIUM** fix soon · **LOW** tidy-up.

### 8.1 Payment (CRITICAL)

**P1. Payment grants whatever the browser asks for** — `routes/payment.js`, `/verify-payment`
The server checks that the Razorpay signature is valid, but then grants `includeTest`, `testDays` and `chapters` taken from the request body. It never looks up what the order was actually for. A student can pay ₹20 for one chapter, then send the genuine signature with `testDays: 36500` and every chapter key, and receive everything. `testDays` is not limited to 30 or 365 at this step either.

**P2. A payment can be replayed** — same route
Nothing records that an order was already used, so the same valid signature can be submitted again and again, each time extending or re-granting access.

**P3. Price comes from `counts`, grants come from `chapters`** — `/create-order` vs `/verify-payment`
`create-order` ignores the `chapters` array and prices from `counts`, so the amount charged and the items granted can differ.

**Recommended fix (one design fixes all three).** You already created the right tables (`payment_orders`, `promo_codes`, `promo_redemptions`) but the code does not use them.
1. In `create-order`: validate each chapter key against a server-side list of real chapters (and their subjects), price from that list, validate `testDays` is exactly 30 or 365, then **insert a `payment_orders` row** (`status='created'`, items stored in `chapters`, `include_test`, `test_days`, amounts).
2. In `verify-payment`: load the order by `razorpay_order_id` **and** `user_id`, require `status='created'`, verify the signature, then grant **only what is stored on the order**, and set `status='paid'`, `paid_at`, `razorpay_payment_id` in one database transaction. A second call must be rejected.
3. Add a Razorpay **webhook** (`payment.captured`, verified with the webhook secret) so access is still granted if the customer closes the browser after paying.
4. Make `user_notes_access (user_id, chapter_key)` and `payment_orders.razorpay_order_id` unique at the database level.
5. If you want the promo code (Launchit used `LAUNCH10000`), apply it inside `create-order` using the `promo_codes` and `promo_redemptions` tables.

**P4. Paid plans are not distinguished** — `routes/tests.js`, `routes/notes.js`
Any row in `subscriptions` with a future expiry unlocks every paper. `notes.js` looks for a plan named `all_access_notes` that the payment code never creates. Decide what each plan includes and check `plan` accordingly.

### 8.2 Backend does not match the new JEE question format (HIGH)

The frontend (`test-engine.js`, `profile.js`, `questions-data.js`) was rebuilt for JEE papers (numerical questions, chapter and topic, answer ranges). The backend and database still follow the older Launchit shape.

| Frontend expects | Backend/database has |
|---|---|
| Question JSON: `text`, `options[]`, `correctIndex`, `min`/`max` | Raw rows: `question_text`, `option_a..d`, `correct_index`; the engine would show blank text if the API returned rows today |
| Questions with `class`, `chapter`, `topic`, `type`, answer range | `questions` has none of these columns |
| Saved answers for numerical questions (`answerGiven`, `correctRange`) | `test_responses` has no columns for them, and `POST /attempts` does not store them |
| Analysis fields `question_type`, `selected_value`, `correct_min`, `correct_max`, `correct_value` | Not returned by `/attempts/:id/analysis` |
| `GET /api/attempts` returning `chapters` | Not returned |
| `ja-` (JEE Advanced) keys | Not recognised by `test-key.js` |
| Chapter, subject and mock practice modes (`attempt-test.html?type=subject/chapter/mock`) | `test-engine.js` only reads `?test=` or `?paper=`, so these three buttons end on "Invalid test link" |

**Fix:** extend `questions` and `test_responses` with the missing columns; make `/questions/:key` return the engine's JSON shape; store and return numerical answers; implement the three practice modes (or hide them until ready).

Also in `tests.js`:
- `POST /attempts` stores up to 75+ rows with one query each, outside a transaction. With a pool size of 1 this is slow and can leave half-saved attempts. Use one multi-row insert inside `BEGIN … COMMIT`.
- `GET /attempts/:id/analysis` pairs responses with questions by array position. Pair them by question id or number instead.
- `POST /attempts` accepts any `testKey` and any score from the client; there is no check that the key is real or that the score matches the answers. At minimum validate the key with the same rules as `test-key.js`; ideally recompute the score on the server.

### 8.3 Notes protection and missing routes (HIGH)

**N1. Chapter pages are not protected.** The padlock on `notes.html` is only a browser alert. The chapter HTML files are static and public, so anyone who knows (or guesses) a URL can read paid notes without logging in. `electrostatics.html` makes no access check at all. Options: serve chapter files only through an authenticated route (`/api/notes/content/:chapterKey` reading from a non-public folder, after checking `user_notes_access`), or at least have each chapter page call `/api/notes/access/:key` and hide its content (a deterrent only, because the file is still downloadable).

**N2. Two routes the frontend calls do not exist in `notes.js`:** `POST /api/notes/track-time` (used by `notes-timer.js`) and `GET /api/notes/watermark-info` (used by `notes-watermark.js`). The table `notes_reading_time` is ready. Either add the routes or stop loading those scripts. (If you already have a newer `notes.js`, share it.)

**N3. The chapter page does not include its helper scripts.** `electrostatics.html` has no `navbar.js`, `notes-timer.js` (with `data-chapter`), `notes-watermark.js`, `notes-topic-links.js` or `error-reporter.js`, so none of those features work on it. A standard chapter template should include all of them.

**N4. Free-chapter check is bypassable and loose** — `notes.js` `/access/:chapterKey`
`?chapter=1` in the query makes **any** key free, and any key that ends with `-1` or starts with `1` is treated as free. Decide the rule from a server-side chapter list instead.

**N5. Broken chapter link.** `notes.html` links Electrostatics to `notes/class12/physics/notes-electrostatics/notes-electrostatics.html`, but the real file is `notes/class12/physics/electrostatics/electrostatics.html`. Settle one naming pattern for all 57 chapters now (folder name = file name = chapter key) and use it in `notes.html`, the database keys and `notes-timer`'s `data-chapter`.

**N6. Hard-coded special cases in `notes.html`** (Physics vs Chemistry thermodynamics) show that chapter keys are ambiguous. Use unique keys such as `c11-phy-07` / `c11-chem-06` everywhere.

**N7. Palette mismatch.** `electrostatics.css` has its own blue palette and says "the palette will be set later". `notes-content.css` and the rest of the site use gold/slate. Both files define `:root` variables and `.notes-layout`; the later file wins and they can conflict. Pick one system.

**N8. `notes.js` falls back to a hard-coded secret** (`'super_secret_jee_key_2026'`) if `JWT_SECRET` is missing. `server.js` exits first so it is not reachable today, but anyone who has seen the code knows that string. Remove the fallback.

### 8.4 Login, sessions and OTP security (HIGH)

**A1. Rate limiting does not work on Vercel.** `express-rate-limit` keeps counts in memory, and every serverless instance has its own memory (and is recycled often), so the 5-per-5-minutes limit is easy to get around. Use a shared store (a small database table or Redis) or Vercel's firewall rate-limit rules.

**A2. OTP guessing is not limited.** `/forgot-password/verify-and-reset`, `/security/change-email` and `/security/change-password` accept unlimited attempts on a 6-digit code valid for 10 minutes. Add an attempts counter per OTP row (for example 5 tries, then delete the OTP). Also rate-limit `/forgot-password/send-otp` and `/security/send-otp` to stop email flooding of a victim and to protect your Gmail sending quota.

**A3. Account enumeration.** Register says "Email already registered" and forgot-password says "No account found". Return the same neutral message ("If this email exists, we have sent a code").

**A4. Password reset does not end other sessions.** Add a `token_version` (or `password_updated_at` check) to the JWT so old tokens stop working after a password change or reset.

**A5. Logout is not a revocation.** A copied cookie stays valid for 12 hours. Acceptable for now, but the `token_version` idea above also covers it.

**A6. The "new tab = logged out" rule.** `navbar.js` clears the server cookie whenever a page opens without the tab flag. Consequences: opening the site in a second tab logs out the first; a student mid-exam who opens another tab loses the session; and the exam's final save fails with 401. Also, `submitTest()` in `test-engine.js` shows "Your attempt has been saved" **before** the save and ignores failures. At minimum: show the true save result, keep the attempt in `localStorage` until saved, and offer a retry. Consider relying on the cookie plus a `/api/auth/me` check instead of the tab flag.

**A7. Redirect after login is ignored.** `login.html` should read `?redirect=`, accept only same-site relative paths (to avoid an open redirect), and go there.

**A8. Page guards are cosmetic.** `profile.html` checks only the browser flag; real protection is on the API (which is fine). Make sure no secret data is placed in the HTML itself.

**A9. Admin role has no front end.** `requireAdmin` exists and `test-key.js` mentions `admin.html`, but that page does not exist. Admins are created by editing the `role` column by hand. Keep it that way until there is an admin tool, and never expose admin routes without it.

**A10. Minor:** OTP comparison is not constant-time (use `crypto.timingSafeEqual`); `crypto.randomInt(100000, 999999)` never produces 999999 (use 1000000); the unused `db` import in `server.js`.

### 8.5 Security headers and transport (HIGH)

**H1. Security headers are not applied to your pages.** `helmet` runs only inside Express, but in production Vercel serves HTML, CSS and JS directly. Visitors get no CSP, no `X-Content-Type-Options`, no frame protection on the real pages. Move the headers into `vercel.json` (`"headers"` section). When you do:
- Include every host you use: `cdn.jsdelivr.net` (MathJax), `checkout.razorpay.com` and `api.razorpay.com`, `fonts.googleapis.com` / `fonts.gstatic.com`, `cdn.tailwindcss.com` (404/error pages), and your own `/_vercel/speed-insights`.
- Use `frame-ancestors 'self'` (not `'none'`) at least for `/error.html`, because `error-reporter.js` loads it in a same-site iframe. A blanket `'none'` will break the error overlay.
- Your pages use inline scripts and inline `onclick` handlers, so the policy needs `'unsafe-inline'` until those are moved out; that weakens the CSP but is still better than none.
- Replace the Tailwind CDN on 404/error with a compiled stylesheet (the CDN script is meant for development).

**H2. Database SSL verification is off** (`rejectUnauthorized:false` in `db.js`). Supabase provides a CA certificate; use it so the connection cannot be intercepted.

**H3. Supabase row-level security.** I could not see the result of the RLS query. If RLS is **off** on a table and the Supabase Data API is enabled, anyone holding your project's public `anon` key can read it, including `users.password_hash`. Turn on RLS for every table (your server connects as the database owner and is not affected), or disable the Data API. Please run `select tablename, rowsecurity from pg_tables where schemaname='public';` and check.

**H4. CORS** defaults to localhost. In Vercel set `ALLOWED_ORIGINS` to your real domain(s). Same-origin calls work regardless, so nothing breaks, but keep it correct.

**H5. Gmail SMTP.** It works for a start, but Gmail limits daily sending and can block automated sign-ins. Plan to move OTP email to a transactional service (for example Resend, Brevo or Amazon SES) with your own domain address, and use an app password only until then.

**H6. Questions and answers are visible in the browser.** `/api/questions/:key` sends `correct_index` and the explanation to the browser (needed because scoring is client-side), and `questions-data.js` is a public file that the exam page loads. With only 2 sample questions this is harmless; once real papers are added, **a student can read all answers from the public file without paying**. Remove `questions-data.js` from `attempt-test.html` before real content goes in; keep it as an authoring file outside `public/`. For stronger protection, grade on the server.

### 8.6 Mobile and layout (HIGH)

**M1. Most pages have no working viewport tag.** `login.html`, `subscription.html`, `tests.html`, `privacy.html`, `terms.html` and `refund.html` have the `<meta name="viewport">` commented out; `index.html`, `notes.html` and `profile.html` have none at all. Your CSS contains mobile rules, but on phones the browser shows these pages zoomed out as desktop, so those rules never apply. Add `<meta name="viewport" content="width=device-width, initial-scale=1">` to every page.

**M2. Relative asset paths.** Pages use `css/...` and `js/...` (no leading slash). They work only for pages in the root folder. Use `/css/...` and `/js/...` everywhere; the chapter template should too.

### 8.7 Content, legal and trust (HIGH)

**C1. Contact emails are inconsistent and some are wrong.**
- Footer buttons use `lunchitjee.notry@gmail.com` (typo: "lunch").
- `error.html` was corrected to `launchitjee.notry@gmail.com`.
- `privacy.html` and `refund.html` use `data-mail-to="your@email.com"` (a placeholder) with visible text `launchitjee.notry.@gmail.com` (a dot before the @, which is invalid).
Pick one address and use it everywhere. The privacy page names this address as the grievance contact under the DPDP Act, so it must be correct.

**C2. Claims that the product does not yet back up.**
- Home page: "Years 2013–2026", "287 year-wise papers / 207 subject-wise / 31 topic-wise / 17 random mixed" and "Attempt actual JEE Main papers", while the question bank contains 2 sample questions. A student opening one of the 214 paper cards today gets a generated sample paper.
- "Notes of IITians", "Formula Sheets", "Solution explanation with video": no video or formula-sheet feature exists in the code.
- The PYQ card is tagged **Free**, but no paper is free (`FREE_TEST_KEYS` is empty and no tests.html card carries `data-free`); only the 3-day trial gives access.
- "Try it free for a day first" on the home page, while the code grants **3 days** (tests.html says 3-day).
Change the wording or the numbers before launch; inaccurate claims about a paid product are a refund and complaint risk.

**C3. Terms and privacy describe things the code does not do.** Both mention blocking concurrent multi-device logins; nothing enforces it. Either implement it (one active session per user) or soften the text. `terms.html` also states a "99.9% uptime" aim; consider removing a number you cannot guarantee.

**C4. Privacy page accuracy.** It lists the data you really collect (name, email, mobile, attempts, telemetry, IP via Vercel). Add: the **mobile number is used in the notes watermark** (once enabled), reading time is tracked, and Gmail/SMTP processes the OTP emails. Because many users are under 18, keep the guardian wording and think about how you will obtain verifiable parental consent under the DPDP Act (consult a lawyer; I am not one).

**C5. Error and report buttons.** In `error.html`, the Instagram and WhatsApp contact details are exposed to every visitor by design. Check that the WhatsApp number is one you are willing to publish (`919122024003` in the latest file).

### 8.8 Code quality and performance (MEDIUM / LOW)

- **`error-reporter.js` is on only 2 pages** (home and exam). Add it to every page, as its own header comment says. Until then, errors elsewhere show nothing.
- **Copy-pasted CSS:** `login.css`, `subscription.css`, `terms.css` and `index.css` each repeat the tokens, nav and footer rules. Move the common part into one `base.css` and link it everywhere.
- **Dead CSS:** `attempt-test.css` and `contact.css` are unused; `index.css` has duplicated "Key Features" rules and legacy exam rules.
- **`heroimage.png` is 1.6 MB.** Convert to WebP/AVIF at about 1200 px wide (target under 200 KB) and add `width`/`height` attributes.
- **`tests.html` is 112 KB** because of 214 hard-coded paper cards. Generate the cards from a list in JavaScript (or from the database) so a new paper is one line, not a block of HTML.
- **Question HTML is injected without escaping** (`innerHTML` for `text`, options and explanation in `test-engine.js` and `profile.js`). This is needed for maths and fine while only you write questions; never allow student-written content into these fields.
- **`profile.html` shows `/ 300`** as the maximum score on every attempt card, which is wrong for chapter tests and numerical rows.
- **Intro animation** delays the home page by about 2.4 s for every visit; consider showing it once per session.
- **`sitemap.xml`** has no `robots.txt` pointing to it. Add `public/robots.txt` (with the Sitemap line, and `Disallow` for `/api/`). Refresh `lastmod` when pages change.
- **`package.json`:** add an `"engines"` field (Node version), and `npm audit` periodically.
- **`.gitignore` excludes `.env.*`**, so a `.env.example` would also be ignored. Add a line `!.env.example` and commit an example file with placeholder values.
- **Local development:** `server.js` only listens outside production; run with `NODE_ENV` unset. Remove the temporary `/api/error-test` route when testing is finished.
- **`README.md` is empty.** Put the short version of this document there (setup, env variables, deploy steps).

---

## 9. Pre-launch checklist

**Must do before real payments**
- [ ] Rebuild `create-order` / `verify-payment` around `payment_orders` (8.1) and add the Razorpay webhook.
- [ ] Turn on RLS for all Supabase tables (8.5 H3).
- [ ] Set `JWT_SECRET` (long and random), Razorpay **live** keys and `ALLOWED_ORIGINS` in Vercel; confirm `.env` uses `KEY=value` lines.
- [ ] Protect paid notes on the server (8.3 N1) or accept that they are public.
- [ ] Add OTP attempt limits and persistent rate limiting (8.4 A1–A2).

**Must do before showing it to students**
- [ ] Viewport tag on every page (8.6 M1) and test on a real phone.
- [ ] Fix the contact emails (8.7 C1) and the marketing claims (8.7 C2).
- [ ] Add real questions; remove `questions-data.js` from the exam page (8.5 H6).
- [ ] Align the database and API with the question format (8.2); test one full paper with MCQ and numerical questions, submit, and open the analysis.
- [ ] Fix the "new tab logs me out" behaviour and the false "saved" message (8.4 A6).
- [ ] Add `error-reporter.js` to all pages; test with `JeePortalError.report(new Error('test'))` in the console.
- [ ] Fix the Electrostatics link and agree one naming pattern for the 57 chapters (8.3 N5).
- [ ] `robots.txt`, compress the hero image, add security headers in `vercel.json`.

**Soon after launch**
- [ ] Move OTP email to a transactional email service.
- [ ] Add an admin tool for questions and users.
- [ ] Merge the duplicated CSS; generate tests.html from data.
- [ ] Write the README and a `.env.example`.

---

## 10. Things I could not verify

| Item | Why | What to share |
|---|---|---|
| Columns of `users` | The listing stopped after `users.full_name` | Re-run the column query for `users` only |
| RLS status | The `pg_tables` result was not included | Result of the `rowsecurity` query |
| Unique indexes (e.g. `user_notes_access`) | Not part of the column listing | `select * from pg_indexes where schemaname='public';` |
| Whether `payment.js` and `notes.js` are the latest versions | They ignore tables and routes that exist elsewhere | Newer versions, if any |
| Other 56 chapter pages | Only Electrostatics was shared | One more chapter if it differs |
| Vercel environment variables and domain settings | Not visible from files | Names only, or confirm they are all set |
| Deployment method (GitHub auto-deploy or CLI) | Not visible | A one-line answer |
| Contents of `public/notes/**` other than Electrostatics, `chapters.js`, `admin.html` | Do not exist yet (per you) | — |

---

## 11. Suggested order of work

1. **Payment rebuild and RLS** (money and data first).
2. **Question pipeline:** database columns, API shape, one real paper end to end.
3. **Notes:** naming pattern, template (with all helper scripts), missing routes, server-side protection.
4. **Session and OTP hardening;** fix the new-tab logout and the save-failure message.
5. **Mobile viewport, contact emails, honest marketing text, robots.txt, hero image.**
6. **Security headers in `vercel.json`, DB SSL, email service.**
7. **Clean-up:** shared CSS, dead files, README, `.env.example`.