# FreshCart – Architecture

> Everything here is a **design**. At the end of Session 1 only the backend skeleton (health route, DB connection helper)
> exists in code.

---

## 1. System architecture

```
+----------------------+          +-----------------------------+
|  Flutter app         |  (1)     |  Supabase Auth              |
|  (Android)           |<-------->|  register / login / verify  |
|                      |  tokens  |  email / reset password     |
+----------+-----------+          +--------------+--------------+
           |                                     ^
           | (2) REST + JSON                     | (3) auth.getUser(token)
           |     Authorization: Bearer <token>   |
           v                                     |
+----------------------+                         |
|  Express API         |-------------------------+
|  (Node.js)           |
|  verify token, check |  (4) Mongoose
|  role, business rules|-------------------->  +----------------------+
+----------------------+                       |  MongoDB Atlas       |
                                               |  all app data        |
                                               +----------------------+
```

1. The app talks **directly to Supabase only for authentication** and receives a session (access token + refresh token).
2. For everything else the app calls the Express REST API and sends the access token in the `Authorization` header.
3. Express asks Supabase whether the token is valid and who the user is.
4. Express reads/writes MongoDB. The app never talks to MongoDB.

### Core rules
* Supabase = authentication only. MongoDB = all data. No passwords in MongoDB, ever.
* The user's identity always comes from the **verified token**, never from the request body.
  (Example: `POST /api/orders` does not accept a `userId`; the backend uses the token's user.)
* The `role` field is never accepted from any request body (see section 5).
* The backend re-checks the role on every admin route; hiding admin screens in the app is only a convenience.

---

## 2. Frontend architecture (Flutter)

A simple layered structure that a beginner can follow:

```
Screen (UI)  →  Provider (state)  →  Service (API calls)  →  Express API
                      ↑
                   Model (data classes)
```

| Layer | Responsibility | Rule |
|---|---|---|
| `models/` | Plain Dart classes with `fromJson` (and `toJson` where needed) | No UI, no networking |
| `services/` | One class per API area; builds the request, attaches the token, parses the response | The only layer that uses `http` or `supabase_flutter` |
| `providers/` | `ChangeNotifier` classes holding screen state (loading, error, data) | Call services, call `notifyListeners()` |
| `screens/` | Full pages, grouped by feature | Read providers with `context.watch/read`; no direct API calls |
| `widgets/` | Small reusable pieces (product card, quantity selector, loading/empty/error views) | Stateless where possible |
| `config/` | `app_config.dart`, theme, route names | No logic |
| `utils/` | Validators and formatters (e.g. price formatting) | Pure functions |

**Navigation:** Flutter's built-in `Navigator` with named routes. No routing package.

**Auth gate:** On startup `main.dart` initialises Supabase. An `AuthGate` widget listens to Supabase's auth state:
* no session → Login screen
* session but email not confirmed → "Verify your email" screen
* session confirmed → call `GET /api/users/me` → role `admin` → Admin home, otherwise Customer home.

**API service:** a single `ApiService` wraps `http`, adds `Authorization: Bearer <current Supabase access token>`,
decodes the `{ success, data | message }` envelope and throws a readable `ApiException` on failure. If the backend returns 401 the app signs the user out.

**Customer navigation:** bottom navigation – Home · Categories · Cart · Wishlist · Profile (orders and addresses open from Profile).
**Admin navigation:** Dashboard with shortcuts – Products · Categories · Inventory · Orders · Statistics.

**Every list screen handles three states:** loading, error with retry, empty.

**Configuration:** `API_BASE_URL`, `SUPABASE_URL`, `SUPABASE_ANON_KEY` come from `--dart-define` (see `app_config.dart`).
The Supabase **anon** key is designed to be public; the service-role key is never used in the app or backend.

---

## 3. Backend architecture (Express)

```
Request → route → middleware (auth, role, upload) → controller → model (Mongoose) → MongoDB
                                                         ↓
                                                  JSON response
```

| Folder | Responsibility |
|---|---|
| `config/` | DB connection, Supabase client |
| `models/` | Mongoose schemas (one file per collection) |
| `routes/` | URL + HTTP method → middleware → controller function |
| `controllers/` | The logic of each endpoint: validate input, talk to models, send response |
| `middleware/` | `authenticate` (verify token, load user), `requireAdmin`, image upload, input validation helpers |
| `utils/` | Small helpers (e.g. order-number generator, order status rules) |
| `scripts/` | One-off commands run by the developer, e.g. `makeAdmin.js` |

No separate "service" layer: controllers are enough at this size. If a controller grows too large, extract a helper into `utils/`.

**Conventions**
* Success: `{ "success": true, "data": ... }` · Error: `{ "success": false, "message": "..." }`.
* HTTP codes: 200 OK, 201 created, 400 bad input, 401 not logged in / bad token, 403 not allowed,
  404 not found, 409 conflict (e.g. insufficient stock, category not empty), 500 server error.
* Express 5 forwards errors thrown inside `async` handlers to the central error handler, so controllers can use plain
  `async/await` without wrapping every handler in `try/catch`.
* Input is validated by hand in controllers (type, range, required) – no validation library.
* Ownership: every query on cart / wishlist / addresses / orders filters by the authenticated user's id.
* Configuration only through environment variables (`.env.example` lists them).
* Images: uploaded with `multer` to `uploads/`, only JPEG/PNG/WebP, maximum 2 MB, served from `/uploads/...`.

---

## 4. Token verification (Express)

The `authenticate` middleware, for every protected route:

1. Read `Authorization: Bearer <token>`. Missing → **401**.
2. Call `supabase.auth.getUser(token)` (Supabase JS client created with `SUPABASE_URL` + `SUPABASE_ANON_KEY`).
   Error or no user → **401**.
   *Why this method:* one simple call that Supabase itself validates (signature, expiry); no JWT library or secret handling.
   Cost: one extra network call per request – acceptable here. Alternative (local JWKS verification) is possible later.
3. If the user's email is not confirmed (`email_confirmed_at` is empty) → **403** "Please verify your email".
4. Find the MongoDB user with `supabaseUserId = user.id`. If none exists, **create the profile now** using
   `email` and `full_name` from the *verified Supabase user*, with `role: "customer"`.
5. Attach the MongoDB user to `req.user` and continue.

`requireAdmin` runs after `authenticate` and returns **403** unless `req.user.role === "admin"`.
The role is read from **MongoDB**, never from the token or the request.

---

## 5. Supabase authentication flow

**One-time Supabase dashboard configuration (done by the developer in Session 2/3):**
* Authentication → Providers → Email enabled, **"Confirm email" ON**.
* Authentication → URL Configuration → add redirect URL `freshcart://auth-callback`.
* Authentication → SMTP → configure custom SMTP (Gmail) to avoid the default sender's strict rate limit.
* Self-sign-up stays enabled for customers. Admin accounts get no special sign-up path.

**Register + Gmail verification**
1. App: `supabase.auth.signUp(email, password, data: {full_name}, emailRedirectTo: 'freshcart://auth-callback')`.
2. Supabase emails a confirmation link to the user's (Gmail) address. The app shows "Check your inbox".
3. User taps the link on the phone → Android opens the app through the deep link → Supabase session is created and the
   email is marked confirmed. (If the link opens in a browser instead, the user can simply return and log in.)
4. First authenticated API call → backend creates the MongoDB profile (section 4, step 4).

**Login**
1. App: `signInWithPassword(email, password)`.
2. Unconfirmed email → Supabase refuses to sign in (with "Confirm email" ON); the app offers "Resend verification email".
3. Success → `supabase_flutter` stores and refreshes the session automatically → `AuthGate` loads `/users/me` and routes by role.

**Calling the API**
`ApiService` reads `supabase.auth.currentSession.accessToken` for each request, so token refresh is handled by the SDK.

**Forgot password**
1. App: `resetPasswordForEmail(email, redirectTo: 'freshcart://auth-callback')`.
2. User taps the emailed link → app opens → Supabase emits a `passwordRecovery` auth event → app shows the
   "Set new password" screen → `updateUser(password: newPassword)`.

**Logout**
`supabase.auth.signOut()`; app clears provider state and returns to Login.

**Admin role (secure assignment)**
* New profiles are always created with `role: "customer"`; no endpoint or request field can change a role.
* To make someone an admin: they register normally, then the developer runs
  `node scripts/makeAdmin.js user@gmail.com` (updates that user's `role` directly in MongoDB), or edits the document in Atlas.
* The user must have called the API at least once (so the profile exists) before the script can find them.
* Because the role lives in MongoDB and is checked on the server for each request, a customer cannot become an admin by editing the app.

**Never stored in MongoDB:** passwords, refresh tokens, access tokens.

---

## 6. Flutter folder structure

```
freshcart_app/
├── pubspec.yaml
├── analysis_options.yaml
├── assets/images/
├── test/
│   └── widget_test.dart
└── lib/
    ├── main.dart                  # init Supabase, providers, MaterialApp
    ├── config/
    │   ├── app_config.dart        # API/Supabase settings, currency symbol
    │   ├── app_theme.dart         # colours and text styles        (planned)
    │   └── app_routes.dart        # route names                    (planned)
    ├── models/                    # user, category, product, cart_item, address, order, order_item, sales_stats
    ├── services/                  # api_service, auth_service, product_service, cart_service,
    │                              # wishlist_service, address_service, order_service, admin_service
    ├── providers/                 # auth_provider, product_provider, cart_provider,
    │                              # wishlist_provider, address_provider, order_provider, admin_provider
    ├── screens/
    │   ├── auth/                  # login, register, verify_email, forgot_password, reset_password
    │   ├── home/                  # customer_home (bottom nav), home_tab, categories_tab
    │   ├── products/              # product_list, product_details, search
    │   ├── cart/                  # cart_screen
    │   ├── wishlist/              # wishlist_screen
    │   ├── checkout/              # checkout_screen, order_success
    │   ├── orders/                # order_history, order_details (status timeline)
    │   ├── profile/               # profile_screen, edit_profile, address_list, address_form
    │   └── admin/                 # admin_dashboard, admin_products, product_form, admin_categories,
    │                              # admin_inventory, admin_orders, admin_order_details, admin_stats
    ├── widgets/                   # product_card, quantity_selector, loading_view, error_view, empty_view
    └── utils/                     # validators.dart, formatters.dart
```
The files named above are the intended end state; in Session 1 only `main.dart` and `config/app_config.dart` exist.

---

## 7. Backend folder structure

```
freshcart_backend/
├── package.json
├── .env.example               # .env is git-ignored
├── .gitignore
├── uploads/                   # uploaded product images (git-ignored)
├── scripts/
│   └── makeAdmin.js           # promote a user to admin        (planned)
├── tests/                     # API tests                      (planned)
└── src/
    ├── server.js              # load env, connect DB, start server
    ├── app.js                 # Express setup, routes, error handler
    ├── config/
    │   ├── db.js              # Mongoose connection
    │   └── supabase.js        # Supabase client                (planned)
    ├── models/                # User, Category, Product, Cart, Wishlist, Address, Order   (planned)
    ├── routes/                # user, category, product, cart, wishlist, address, order, admin  (planned)
    ├── controllers/           # one per route file                                   (planned)
    ├── middleware/            # authenticate, requireAdmin, uploadImage              (planned)
    └── utils/                 # generateOrderNumber, orderStatus rules               (planned)
```
In Session 1 only `server.js`, `app.js` and `config/db.js` contain code.

---

## 8. Naming and style rules

* Dart: `snake_case.dart` files, `PascalCase` classes, `camelCase` variables; one main class per file.
* JavaScript: `camelCase` files (`productController.js`), `PascalCase` models, `async/await`, `const` by default.
* JSON field names are `camelCase` on both sides.
* Comments explain *why*, not *what*. Keep functions short and single-purpose.
