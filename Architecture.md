# Architecture

## Folder structure

```text
Shop-App-Laravel-Vue/
├── backend/                       # Laravel API
│   ├── app/Http/Controllers/      # Product, Cart, Checkout, Purchase, Auth, Subscribe, Contact
│   ├── app/Models/                # Product, UserProduct, Purchase, ShippingDetail, InvoiceDetail,
│   │                              # PaymentDetail, Subscribe, Contact, User
│   ├── database/migrations/
│   ├── database/seeders/          # ProductsTableSeeder (30 products), UsersTableSeeder
│   ├── storage/app/public/        # product images
│   └── routes/api.php
├── frontend/                      # Vue 3 + Vite
│   ├── index.html                 # loads w3.css
│   └── src/
│       ├── views/                 # Home, Category, Brand, ProductDetail, Cart, Contact, Help,
│       │                          # Support, About, Error, Auth (login, register, panel, settings, checkout)
│       ├── layouts/               # Navbar, Sidebar, MainSection, Footer
│       ├── stores/auth.js         # Pinia: user, token, API helpers
│       └── router/index.js        # routes and the requiresAuth guard
├── database/                      # ERD and an SQL dump
├── docs/                          # documentation
└── .tools/docker/                 # compose, Dockerfiles, Makefile, scripts
```

## API

| Method | Path | Guard |
| --- | --- | --- |
| GET | `/api/user` | sanctum |
| POST | `/api/register`, `/api/login` | none |
| POST | `/api/logout`, `/api/user/update` | sanctum |
| GET | `/api/products`, `/api/products/categories`, `/api/products/brands/{category}`, `/api/products/category/{category}`, `/api/products/brand/{brand}`, `/api/products/{id}`, `/api/products/search` | none |
| GET / POST / DELETE | `/api/cart`, `/api/cart/add`, `/api/cart/update-quantity`, `/api/cart/{id}`, `/api/cart/buy` | sanctum |
| POST | `/api/checkout` | sanctum |
| GET | `/api/purchases` | sanctum |
| POST | `/api/subscribe`, `/api/contact` | sanctum |

## Data model

```mermaid
erDiagram
    USERS ||--o{ USER_PRODUCT : "basket lines"
    PRODUCTS ||--o{ USER_PRODUCT : "in baskets"
    USERS ||--o{ PURCHASES : buys
    PRODUCTS ||--o{ PURCHASES : "bought as"
    USERS ||--o{ SHIPPING_DETAILS : has
    USERS ||--o{ INVOICE_DETAILS : has
    USERS ||--o{ PAYMENT_DETAILS : has
    USERS ||--o{ SUBSCRIBES : subscribes
    USERS ||--o{ CONTACTS : sends
```

![Entity relationship diagram of the shop_app database](https://raw.githubusercontent.com/dawidolko/Shop-App-Laravel-Vue/main/database/ERD.png)

## Data flow

```mermaid
flowchart LR
    V[Vue app :5173] -->|fetch /api/*| P[Vite dev proxy]
    P --> L[Laravel API]
    L --> DB[(MySQL shop_app)]
    V -->|images http://localhost:8000/storage| L
```

The Pinia store keeps the token in `localStorage` and sends it as `Authorization: Bearer`. The router's `beforeEach` guard sends signed-out users away from routes marked `requiresAuth` (settings, panel, checkout). `POST /api/cart/buy` checks stock for every basket line and creates one `Purchase` per line.
