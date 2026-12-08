# FreshCart – API Documentation

> **Planned API.** In Session 1 only `GET /api/health` exists in code. Every other endpoint is a design target and is
> marked **Planned**; update the Status column as endpoints are built and verified.

Base URL (development, Android emulator): `http://10.0.2.2:5000/api`  ·  (computer/Postman): `http://localhost:5000/api`

## 1. Conventions

**Authentication:** protected endpoints need `Authorization: Bearer <Supabase access token>`.
Access levels: **Public** · **User** (verified, logged in) · **Admin** (verified + `role = admin` in MongoDB).

**Success:** `{ "success": true, "data": ... }`  ·  **Error:** `{ "success": false, "message": "Readable reason" }`

| Code | Meaning |
|---|---|
| 200 / 201 | OK / created |
| 400 | Invalid or missing input |
| 401 | Missing, invalid or expired token |
| 403 | Email not verified, or not allowed (not admin / not your resource) |
| 404 | Not found |
| 409 | Conflict (not enough stock, category still has products, invalid status change) |
| 500 | Server error |

**Ids** are MongoDB ObjectId strings. **Bodies** are JSON unless stated (image upload is `multipart/form-data`).
**Pagination** (lists that support it): `?page=1&limit=20` → response includes `{ items, page, limit, total, totalPages }`.
User identity is never sent in the body; the backend reads it from the token. Fields like `role` or `user` in a body are ignored.

---

## 2. Endpoints

### Health
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/health` | Public | Server status | **Done** (Session 1, verified locally) |

### Authentication
There are **no** register/login endpoints in Express: the app uses Supabase Auth directly.
The profile is created on the first authenticated call (see ARCHITECTURE.md §4).

### Profile
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/users/me` | User | Return my profile (`id, email, fullName, phone, role`); creates it if missing | Planned |
| PUT | `/users/me` | User | Update `fullName`, `phone` only | Planned |

### Categories
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/categories` | Public | List all categories | Planned |
| POST | `/categories` | Admin | Create `{ name, description? }` | Planned |
| PUT | `/categories/:id` | Admin | Update name/description | Planned |
| POST | `/categories/:id/image` | Admin | Upload category image (`image` file field) | Planned |
| DELETE | `/categories/:id` | Admin | Delete; 409 if it still has products | Planned |

### Products (customer-facing)
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/products` | Public | List active products. Query: `category`, `search`, `sort` (`price_asc`, `price_desc`, `newest`), `page`, `limit` | Planned |
| GET | `/products/:id` | Public | Product details (category populated) | Planned |

### Products and inventory (admin)
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/admin/products` | Admin | List all products incl. archived. Query: `search`, `category`, `lowStock=true`, `page`, `limit` | Planned |
| POST | `/admin/products` | Admin | Create `{ name, description?, price, unit, category, stock }` | Planned |
| PUT | `/admin/products/:id` | Admin | Update product fields (not stock) | Planned |
| PATCH | `/admin/products/:id/stock` | Admin | Set stock `{ stock }` (integer ≥ 0) | Planned |
| POST | `/admin/products/:id/image` | Admin | Upload image (`multipart/form-data`, field `image`, JPEG/PNG/WebP ≤ 2 MB) | Planned |
| DELETE | `/admin/products/:id` | Admin | Archive product (`isActive = false`) | Planned |

### Cart
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/cart` | User | My cart with product details, line totals, `subtotal` | Planned |
| POST | `/cart/items` | User | Add `{ productId, quantity }` (adds to existing quantity) | Planned |
| PUT | `/cart/items/:productId` | User | Set `{ quantity }` | Planned |
| DELETE | `/cart/items/:productId` | User | Remove one product | Planned |
| DELETE | `/cart` | User | Clear cart | Planned |

### Wishlist
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/wishlist` | User | My wishlist (products populated) | Planned |
| POST | `/wishlist/:productId` | User | Add product | Planned |
| DELETE | `/wishlist/:productId` | User | Remove product | Planned |

### Addresses
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/addresses` | User | My addresses | Planned |
| POST | `/addresses` | User | Create `{ label?, recipientName, phone, addressLine, city, postalCode?, isDefault? }` | Planned |
| PUT | `/addresses/:id` | User | Update my address | Planned |
| PATCH | `/addresses/:id/default` | User | Make this my default address | Planned |
| DELETE | `/addresses/:id` | User | Delete my address | Planned |

### Orders (customer)
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| POST | `/orders` | User | **Checkout (COD).** Body `{ addressId, notes? }`. Uses my cart; checks stock, deducts stock, snapshots items/address, clears cart. 400 if cart empty, 409 if stock is insufficient | Planned |
| GET | `/orders` | User | My orders, newest first (`page`, `limit`) | Planned |
| GET | `/orders/:id` | User | One of my orders incl. `statusHistory` (tracking) | Planned |
| PATCH | `/orders/:id/cancel` | User | Cancel my order while `pending`; restores stock | Planned |

### Orders and statistics (admin)
| Method | Path | Access | Description | Status |
|---|---|---|---|---|
| GET | `/admin/orders` | Admin | All orders. Query: `status`, `page`, `limit` | Planned |
| GET | `/admin/orders/:id` | Admin | Order details incl. customer name/phone | Planned |
| PATCH | `/admin/orders/:id/status` | Admin | Body `{ status }`; only valid transitions (DATABASE_DESIGN.md §3); cancelling restores stock; `delivered` sets `paymentStatus = paid` | Planned |
| GET | `/admin/stats` | Admin | `{ totalOrders, ordersToday, totalRevenue, ordersByStatus, topProducts, lowStockCount }` | Planned |

**Total planned endpoints:** 1 health + 2 profile + 5 categories + 2 products + 6 admin products + 5 cart + 3 wishlist + 5 addresses + 4 orders + 4 admin orders/stats = **37**.

---

## 3. Example (planned) responses

`GET /products?category=665e9a...&page=1&limit=2`
```json
{
  "success": true,
  "data": {
    "items": [
      { "_id": "665f0c...", "name": "Fresh Bananas", "price": 220, "unit": "1 dozen",
        "imageUrl": "/uploads/1733480000000-bananas.jpg", "stock": 40,
        "category": { "_id": "665e9a...", "name": "Fruits" } }
    ],
    "page": 1, "limit": 2, "total": 7, "totalPages": 4
  }
}
```

`POST /orders` with insufficient stock
```json
{ "success": false, "message": "Not enough stock for Fresh Bananas" }
```

`GET /admin/stats` as a customer
```json
{ "success": false, "message": "Admin access required" }
```
