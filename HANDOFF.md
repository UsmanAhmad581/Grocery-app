# FreshCart – Handoff

Last updated: end of **Session 1** (Sunday, 6 December 2026).

## 1. Current state in one paragraph
Planning is complete and the project folders exist. The backend is a **runnable skeleton** (health route, 404 handler,
error handler, MongoDB connection helper). The Flutter app contains **setup files only** – it has not been generated
with `flutter create` and has **not been compiled or run**. **No product feature is implemented** (no auth, products,
cart, orders, admin, etc.).

## 2. Completed in Session 1

| # | Task | Evidence / how it was checked |
|---|---|---|
| 1 | Inspected the workspace | It was empty (no files); Node 22 and git present; Flutter/Dart **not** installed in this environment |
| 2 | Wrote `docs/PROJECT_PLAN.md` | Overview, features, packages, phases, testing strategy, risks |
| 3 | Wrote `docs/ARCHITECTURE.md` | System, frontend, backend, token verification, Supabase flow, both folder structures |
| 4 | Wrote `docs/DATABASE_DESIGN.md` | 7 collections, rules, order status flow, stock rules |
| 5 | Wrote `docs/API_DOCUMENTATION.md` | 37 endpoints (36 planned + health) |
| 6 | Created `freshcart_backend/` structure | Folders: `src/{config,models,routes,controllers,middleware,utils}`, `scripts`, `tests`, `uploads` |
| 7 | Backend skeleton code: `src/server.js`, `src/app.js`, `src/config/db.js` | `node --check` passed; `GET /api/health` returned `{success:true,...}`; unknown route returned 404 JSON; starting without `MONGODB_URI` exits with a clear message |
| 8 | Backend setup files: `package.json`, `.env.example`, `.gitignore`, `README.md`; installed `express`, `mongoose`, `cors`, `dotenv`, `nodemon` | `npm install` succeeded; `package-lock.json` created |
| 9 | Created `freshcart_app/` structure | Folders under `lib/` matching ARCHITECTURE.md §6 (empty folders hold `.gitkeep`) |
| 10 | Flutter setup files: `pubspec.yaml`, `analysis_options.yaml`, `.gitignore`, `README.md`, `lib/main.dart` (placeholder screen), `lib/config/app_config.dart`, `test/widget_test.dart` | **Written but NOT compiled or tested** (no Flutter SDK available) |

## 3. NOT done (do not assume these exist)
* Connection to a real MongoDB Atlas cluster has **not** been tested (no credentials; only the missing-URI failure path was run).
* No Supabase project is connected; `@supabase/supabase-js` and `multer` are not installed yet.
* Flutter `android/` folder does not exist; `flutter pub get`, `flutter test`, `flutter run` have never been run.
* No Mongoose models, middleware, routes (except health), controllers, scripts or tests.
* No Flutter screens, services, providers or models.
* No git repository has been initialised.

## 4. Decisions made (change them now if you disagree)
1. **Token verification:** `supabase.auth.getUser(token)` (simple, validated by Supabase) rather than local JWT verification.
2. **Roles** live only in MongoDB `users.role`; promoted with `scripts/makeAdmin.js`; never accepted from request bodies.
3. **Profile creation:** automatic on first authenticated API call, using email/name from the verified Supabase user.
4. **Unverified emails** are rejected by the API with 403 (in addition to Supabase refusing the login).
5. **Product delete = archive** (`isActive:false`) to keep order/cart references valid.
6. **Cart/order items embedded** in their parent documents; order stores price/address snapshots.
7. **Product images** stored on backend disk via multer (demo-grade; not durable on hosts with temporary disks).
8. **State management:** `provider`. **Networking:** `http`. **Navigation:** built-in `Navigator`.
9. **Express 5** is installed (npm's current default). Async errors reach the error handler automatically.
10. **Currency** symbol `Rs.` and **delivery fee** `150` are assumptions – please confirm.

## 5. Known issues / notes
* `npm audit` reports 2 moderate advisories in `minimatch`, pulled in only by the dev tool `nodemon`. They do not affect the
  production runtime. `npm audit fix --force` would downgrade nodemon, so it was **not** applied.
* The Flutter dependency versions in `pubspec.yaml` are reasonable ranges from memory and have not been resolved by
  `flutter pub get`; if resolution fails, run `flutter pub add <package>` to pick compatible versions.
* `flutter create .` inside a folder that already has files should keep them, but verify with `git diff`
  (especially `pubspec.yaml`, `lib/main.dart`, `test/widget_test.dart`).
* Supabase's default email sender is heavily rate limited; plan to add custom SMTP before heavy testing.

## 6. Exact next steps – SESSION 2: Backend foundation and authentication

### A. Things you must do yourself first (accounts/credentials – I cannot do these)
1. **MongoDB Atlas:** create a free cluster → Database Access: create a database user → Network Access: allow your IP
   (use `0.0.0.0/0` only for development) → Connect → Drivers → copy the connection string.
2. **Supabase:** create a project → Project Settings → API: copy the **Project URL** and **anon public** key.
   Authentication → Providers → Email: keep **Confirm email ON**. (Redirect URL and SMTP can wait until Session 4.)
3. In `freshcart_backend/`: `cp .env.example .env` and fill `MONGODB_URI`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`.
   **Never paste these secrets into the chat or commit `.env`.**
4. Install Flutter + Android Studio and run `flutter doctor` (needed from Session 4; can be done any time before).
5. Run `git init` in the `freshcart` folder and make a first commit (the `.gitignore` files are already prepared).

### B. Work to do in Session 2 (backend only)
1. Confirm `npm run dev` connects to Atlas ("MongoDB connected") and `/api/health` works.
2. `npm install @supabase/supabase-js`; create `src/config/supabase.js`.
3. Create `src/models/User.js` exactly as in DATABASE_DESIGN.md §2.1.
4. Create `src/middleware/authenticate.js` (ARCHITECTURE.md §4: bearer token → `getUser` → email confirmed check → find/create profile → `req.user`).
5. Create `src/middleware/requireAdmin.js`.
6. Create `src/controllers/userController.js` + `src/routes/userRoutes.js`: `GET /api/users/me`, `PUT /api/users/me` (only `fullName`, `phone`); register the route in `app.js`.
7. Create `scripts/makeAdmin.js <email>` (updates `role` to `admin`, prints the result, fails clearly if the user is not found).
8. Do **not** add a fake admin route just to test roles. Cover `requireAdmin` with unit tests now; its first real use is the admin category/product routes in Session 3.
9. Add `jest` + `supertest` (dev) and write tests for: no token → 401, bad token → 401, unverified email → 403, new user profile gets `role: customer`, `PUT /users/me` ignores a `role` field, `requireAdmin` blocks a customer (403) and allows an admin. Use a stub instead of the real Supabase call.
10. Manual end-to-end check with a real Supabase token (get one by signing a test user in through Supabase, e.g. with a short curl to Supabase's token endpoint or the Supabase dashboard) → `GET /api/users/me` returns the profile.
11. Update `API_DOCUMENTATION.md` statuses (only for endpoints that actually pass) and rewrite this HANDOFF.md.

### C. Definition of done for Session 2
* Valid verified token → profile returned; invalid/missing → 401; unverified → 403.
* Role can be changed only by `makeAdmin.js` / Atlas, and a request body cannot change it.
* Tests pass with `npm test`.
* HANDOFF.md lists exactly what was verified.

## 7. Later sessions (summary – details in PROJECT_PLAN.md §4)
S3 catalogue API + image upload · S4 Flutter foundation + auth screens · S5 browsing · S6 cart/wishlist/addresses ·
S7 checkout/orders · S8–9 admin · S10 testing and polish.
