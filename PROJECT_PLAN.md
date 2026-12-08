# FreshCart – Project Plan

Status legend used in all documents: **Planned** (designed, not built) · **In progress** · **Done** (exists in the project and was verified).
As of Session 1 every feature below is **Planned**.

---

## 1. Project overview

FreshCart is an Android grocery shopping app. Customers browse grocery products, add them to a cart and place
**Cash on Delivery** orders. Admins manage the catalogue, stock and orders from inside the same app.

| Part | Technology | Responsibility |
|---|---|---|
| `freshcart_app` | Flutter + Dart (Android) | User interface for customers and admins |
| `freshcart_backend` | Node.js + Express + Mongoose | REST API, business rules, role checks |
| Database | MongoDB Atlas | **All** application data |
| Authentication | Supabase Auth | Register, login, email verification, password reset – **nothing else** |

Target: a clean, readable, university-level project with no payment gateway and no unnecessary features.

### Scope

**In scope:** everything listed in section 2.
**Out of scope (deliberately):** online payments, push notifications, reviews/ratings, coupons/discounts, delivery-driver
app, multi-vendor, multi-language, iOS/web builds, real-time (WebSocket) order tracking.

### Assumptions (please confirm or correct)
1. One shop, one flat delivery fee (configurable in backend `.env`).
2. Currency symbol is a single constant in the Flutter app (default `Rs.`).
3. Product images are uploaded to the backend and stored on its disk (`uploads/`). This is fine for a demo; it is not
   durable on hosts with temporary disks (see Risks).
4. Admin accounts are very few and are created by a script run by the developer.

---

## 2. Main application features

### Customer
| # | Feature | Notes | Status |
|---|---|---|---|
| C1 | Register and login | Supabase Auth, email + password | Planned |
| C2 | Gmail email verification | Supabase sends a confirmation email; unverified users cannot use the API | Planned |
| C3 | Forgot password | Supabase reset email → deep link → new-password screen | Planned |
| C4 | Browse products | Paginated list | Planned |
| C5 | Browse categories | Category list, products filtered by category | Planned |
| C6 | Search products | Text search on name/description | Planned |
| C7 | Product details | Image, price, unit, stock, description | Planned |
| C8 | Cart | Add, change quantity, remove, clear | Planned |
| C9 | Wishlist | Add / remove / list | Planned |
| C10 | Delivery addresses | Add, edit, delete, set default | Planned |
| C11 | Checkout (Cash on Delivery) | Choose address → place order | Planned |
| C12 | Order history | List and view past orders | Planned |
| C13 | Track order status | Status timeline (pending → delivered), no live GPS | Planned |
| C14 | Manage profile | Edit name and phone, logout | Planned |

### Admin
| # | Feature | Notes | Status |
|---|---|---|---|
| A1 | Admin login | Same login screen; role is read from the backend | Planned |
| A2 | Dashboard | Entry screen with quick numbers and shortcuts | Planned |
| A3 | Add / edit / delete products | Delete = archive (see DATABASE_DESIGN.md) | Planned |
| A4 | Upload product images | Gallery → backend upload | Planned |
| A5 | Manage categories | Add / edit / delete (blocked if it still has products) | Planned |
| A6 | Manage inventory | Edit stock, list low-stock products | Planned |
| A7 | View customer orders | Filter by status | Planned |
| A8 | Update order status | Only valid transitions allowed | Planned |
| A9 | Basic sales statistics | Orders, revenue, orders by status, top products | Planned |

---

## 3. Technology decisions and package list

Fewer packages = fewer things to learn and break.

**Backend (npm)**
| Package | Why | Installed in Session 1? |
|---|---|---|
| express | Web framework | Yes |
| mongoose | MongoDB models | Yes |
| cors | Allow the app to call the API | Yes |
| dotenv | Read `.env` | Yes |
| nodemon (dev) | Auto-restart while developing | Yes |
| @supabase/supabase-js | Verify access tokens with `auth.getUser()` | No – added in Session 2 when used |
| multer | Receive image uploads | No – added when the upload endpoint is built |
| jest + supertest (dev) | API tests | No – added when the first tests are written |

**Flutter (pub)**
| Package | Why |
|---|---|
| supabase_flutter | Auth only |
| provider | Simple state management (`ChangeNotifier`) |
| http | Calls to Express |
| image_picker | Admin picks a product photo |

Not used on purpose: Firebase, Dio, GetX/Bloc/Riverpod, freezed/json_serializable (models are hand-written), payment SDKs.

---

## 4. Development phases

Each phase ends with something that can be run and checked. Session numbers are suggestions; a phase may take
more than one session.

| Phase | Session | Goal | Done when |
|---|---|---|---|
| 0 – Planning & setup | 1 | Docs, folders, minimal backend skeleton, Flutter setup files | Docs exist; `/api/health` responds |
| 1 – Backend foundation & auth | 2 | Mongo connection, Supabase token middleware, role middleware, `users/me`, admin script | A valid Supabase token returns the user's profile; invalid/unverified tokens are rejected; non-admin gets 403 on an admin route |
| 2 – Catalogue API | 3 | Categories + products (public read, admin write), image upload, search, pagination | Verified with Postman/curl |
| 3 – Flutter foundation & auth screens | 4 | Android platform, Supabase init, API service, register/login/verify/forgot password, role-based home | A real user can register, verify by email, log in, reset password |
| 4 – Customer browsing | 5 | Home, categories, search, product details | Products from the API appear in the app |
| 5 – Cart, wishlist, addresses | 6 | Backend + app for all three | Data persists in MongoDB across logins |
| 6 – Checkout & orders | 7 | COD order creation with stock deduction, history, tracking, cancel | An order reduces stock; status timeline visible |
| 7 – Admin features | 8–9 | Admin backend endpoints + admin screens (products, categories, inventory, orders, stats) | Admin can run the whole shop from the app |
| 8 – Testing, polish, docs | 10 | Test pass, bug fixes, error/empty/loading states, final documentation | Test checklist in section 5 completed |

---

## 5. Testing strategy

Keep it proportionate to a university project: automated tests where they are cheap, manual checklists elsewhere.

1. **Backend automated tests (Jest + Supertest)** – written alongside each backend phase.
   * Run against a separate test database (or `mongodb-memory-server`), never the real data.
   * Supabase token verification is replaced by a small test stub so tests need no internet.
   * Priority tests: auth middleware (missing / invalid / unverified token), admin-only routes (403 for customers),
     cart totals, checkout (stock deduction, insufficient stock, empty cart), valid/invalid order status transitions,
     cancel restores stock.
2. **Manual API checks** – a Postman (or curl) collection kept in `freshcart_backend/tests/` for each endpoint group.
3. **Flutter tests** – a few `flutter_test` widget/unit tests for pure logic (model parsing `fromJson`, cart total
   formatting, form validators). No heavy UI test suites.
4. **Manual end-to-end checklist on an emulator and one real phone** – register → verify email → login → browse →
   cart → checkout → track → admin updates status → customer sees new status. Includes error cases: wrong password,
   unverified email, offline/backend down, out-of-stock item.
5. **Security checks** – customer token calling admin routes; user A reading user B's order/address/cart; role field
   sent in a request body is ignored; no secrets committed (`.env` is git-ignored).

A feature is marked **Done** only after its tests/checks pass.

---

## 6. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Supabase's default email sender has a very low hourly limit, which can block verification emails during testing | Configure custom SMTP in Supabase (a Gmail account with an app password works); until then use few test accounts |
| Email confirmation links must open the app on Android | Use an Android deep link (`freshcart://auth-callback`) and add it to Supabase redirect URLs; tested in Phase 3 |
| Uploaded images are stored on the backend disk and would be lost on hosts with temporary storage | Acceptable for the demo; documented. Upgrade path: external image storage later |
| Over-selling stock when two orders arrive together | Stock is reduced with one atomic MongoDB update that requires enough stock |
| Learning curve of Flutter + Express + Supabase together | Small steps, one phase at a time, beginner-friendly code |

---

## 7. Where the other required plan sections live

| Required item | Document |
|---|---|
| 1 Project overview, 2 Features, 11 Phases, 12 Testing | this file |
| 3 System architecture, 4 Frontend architecture, 5 Backend architecture, 7 Supabase auth flow, 9 Flutter folders, 10 Backend folders | `ARCHITECTURE.md` |
| 6 MongoDB database structure | `DATABASE_DESIGN.md` |
| 8 API endpoint list | `API_DOCUMENTATION.md` |
| Progress and next steps | `HANDOFF.md` |
