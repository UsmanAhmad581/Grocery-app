# FreshCart – Database Design (MongoDB Atlas + Mongoose)

> Design only. No Mongoose model files exist yet (they are created in Sessions 2–3 and later).
> Database name: `freshcart`. All collections use Mongoose `timestamps: true` (`createdAt`, `updatedAt`).

## 1. Overview

```
users ─┬─< addresses
       ├── carts      (1 per user, items embedded)
       ├── wishlists  (1 per user, product ids)
       └─< orders     (items + address snapshot embedded)

categories ─< products
products   ─< cart items / wishlist entries (by reference)
orders     ── copy product name/price at purchase time (snapshot)
```

Design choices (kept simple on purpose):
* **Reference** (`ObjectId`) where data is shared and changes (user → orders, category → products).
* **Embed** where data is always read together and has no life of its own (cart items, order items, status history).
* **Snapshot** product name/price/address into the order so old orders never change when the catalogue changes.
* Nothing in the database stores a password or token.

---

## 2. Collections

### 2.1 `users`
Application profile. Created automatically by the backend the first time a verified Supabase user calls the API.

| Field | Type | Rules |
|---|---|---|
| `supabaseUserId` | String | **required, unique**; the Supabase user's UUID (`user.id`) |
| `email` | String | required, lowercase; copied from the verified Supabase user |
| `fullName` | String | required, 2–60 chars (from sign-up metadata, editable) |
| `phone` | String | optional, 7–15 digits |
| `role` | String | enum `customer` \| `admin`, **default `customer`**; never set from request bodies |

Indexes: unique `supabaseUserId`; unique `email`.

### 2.2 `categories`
| Field | Type | Rules |
|---|---|---|
| `name` | String | required, unique, 2–40 chars (e.g. "Fruits", "Dairy") |
| `description` | String | optional, max 200 |
| `imageUrl` | String | optional (`/uploads/...`) |

Delete rule: a category that still has products cannot be deleted (409).

### 2.3 `products`
| Field | Type | Rules |
|---|---|---|
| `name` | String | required, 2–80 chars |
| `description` | String | optional, max 1000 |
| `price` | Number | required, ≥ 0 |
| `unit` | String | required, e.g. `"1 kg"`, `"1 dozen"`, `"500 ml"` |
| `category` | ObjectId → `categories` | required |
| `imageUrl` | String | optional (`/uploads/...`) |
| `stock` | Number | required integer, ≥ 0, default 0 |
| `isActive` | Boolean | default `true`; `false` = archived (hidden from customers) |

Indexes: text index on `name` + `description` (search); index on `category`; index on `isActive`.

Delete rule: the admin "delete product" action sets `isActive = false` (**soft delete**). This keeps cart, wishlist and
order references valid. Archived products disappear from customer lists and cannot be ordered.

### 2.3.1 Search
`GET /api/products?search=milk` uses the text index first. If the beginner-friendly case-insensitive `$regex` on `name`
turns out to work better for partial words ("app" → "apple"), the plan is to use `$regex` instead. Decision is made when
Phase 2 is tested; the API contract does not change.

### 2.4 `carts`
One document per user.

| Field | Type | Rules |
|---|---|---|
| `user` | ObjectId → `users` | required, **unique** |
| `items` | Array of `{ product, quantity }` | `product`: ObjectId → `products`; `quantity`: integer 1–99; one entry per product |

Prices are **not** stored in the cart. They are read from `products` whenever the cart is returned, so the cart always shows
current prices. `quantity` may not exceed `stock` when adding/updating.

### 2.5 `wishlists`
| Field | Type | Rules |
|---|---|---|
| `user` | ObjectId → `users` | required, **unique** |
| `products` | Array of ObjectId → `products` | no duplicates |

### 2.6 `addresses`
| Field | Type | Rules |
|---|---|---|
| `user` | ObjectId → `users` | required, indexed |
| `label` | String | enum `Home` \| `Work` \| `Other`, default `Home` |
| `recipientName` | String | required |
| `phone` | String | required |
| `addressLine` | String | required, street/house/building |
| `city` | String | required |
| `postalCode` | String | optional |
| `isDefault` | Boolean | default `false`; at most one `true` per user (backend enforces) |

### 2.7 `orders` (order items are embedded)
| Field | Type | Rules |
|---|---|---|
| `orderNumber` | String | unique, human-readable, e.g. `FC-20261206-4821` |
| `user` | ObjectId → `users` | required, indexed |
| `items` | Array (≥ 1) | each item is the **order item** below |
| `deliveryAddress` | Object | snapshot copy of `recipientName, phone, addressLine, city, postalCode` |
| `subtotal` | Number | sum of item `lineTotal` |
| `deliveryFee` | Number | from `DELIVERY_FEE` at order time |
| `totalAmount` | Number | `subtotal + deliveryFee` |
| `paymentMethod` | String | always `cod` (Cash on Delivery) |
| `paymentStatus` | String | `unpaid` \| `paid`; becomes `paid` when status becomes `delivered` |
| `status` | String | see 3. Order status flow; default `pending` |
| `statusHistory` | Array `{ status, changedAt }` | appended on every change; drives the tracking timeline |
| `notes` | String | optional customer note, max 200 |

**Order item (embedded):** `product` (ObjectId, reference kept for statistics), `name`, `unit`, `imageUrl`, `price`
(price at purchase), `quantity`, `lineTotal` (= `price × quantity`).

Indexes: unique `orderNumber`; `{ user: 1, createdAt: -1 }` (history); `{ status: 1, createdAt: -1 }` (admin filter).

Order items are embedded rather than a separate collection because an order and its items are always read and written
together and must never change independently; this also makes checkout a single insert.

---

## 3. Order status flow

```
pending ──> confirmed ──> out_for_delivery ──> delivered
   │            │
   └────────────┴──────────> cancelled
```

| From | Allowed next | Who |
|---|---|---|
| `pending` | `confirmed`, `cancelled` | admin (both); customer (`cancelled` only) |
| `confirmed` | `out_for_delivery`, `cancelled` | admin |
| `out_for_delivery` | `delivered` | admin |
| `delivered`, `cancelled` | none (final) | – |

The rules live in one small helper (`utils/orderStatus.js`) so controller and tests share them.

## 4. Inventory (stock) rules

* **Checkout:** for every cart item run one atomic update:
  `Product.findOneAndUpdate({ _id, isActive: true, stock: { $gte: quantity } }, { $inc: { stock: -quantity } })`.
  If any item fails (returns `null`), stock already taken for earlier items is added back and the API answers 409
  "Not enough stock for <product>". This avoids selling the same last item twice without needing database transactions.
* **Cancel** (customer or admin): stock of every order item is added back with `$inc`.
* **Admin** can set stock directly (`PATCH /api/admin/products/:id/stock`).
* **Low stock** = `stock <= LOW_STOCK_THRESHOLD` (env value, default 5).

## 5. Sales statistics (computed, not stored)

Calculated on request with simple aggregations on `orders` and `products`:
* total orders, orders today, orders by status
* total revenue = sum of `totalAmount` of `delivered` orders
* top 5 products by quantity sold (from delivered order items)
* number of low-stock products

## 6. Example documents

```json
// products
{
  "_id": "665f0c...",
  "name": "Fresh Bananas",
  "description": "Sweet, ripe bananas.",
  "price": 220,
  "unit": "1 dozen",
  "category": "665e9a...",
  "imageUrl": "/uploads/1733480000000-bananas.jpg",
  "stock": 40,
  "isActive": true
}

// orders
{
  "orderNumber": "FC-20261206-4821",
  "user": "665d11...",
  "items": [
    { "product": "665f0c...", "name": "Fresh Bananas", "unit": "1 dozen",
      "price": 220, "quantity": 2, "lineTotal": 440 }
  ],
  "deliveryAddress": { "recipientName": "Ali Khan", "phone": "03001234567",
                       "addressLine": "House 12, Street 4", "city": "Lahore" },
  "subtotal": 440, "deliveryFee": 150, "totalAmount": 590,
  "paymentMethod": "cod", "paymentStatus": "unpaid",
  "status": "pending",
  "statusHistory": [ { "status": "pending", "changedAt": "2026-12-06T10:15:00Z" } ]
}
```

## 7. Not included on purpose
Payments/transactions, reviews, coupons, product variants, multiple warehouses, stock history log, notifications.
