# Architecture

## Folder structure

```text
Shop-App-Laravel-Vue/
├── backend/                       # Laravel API
│   ├── app/Actions/               # PlaceOrder: the basket becomes an order
│   ├── app/Http/Controllers/      # Product, Cart, Checkout, Order, Purchase, Auth, Demo, Subscribe, Contact
│   ├── app/Models/                # Product, UserProduct, Order, Purchase, ShippingDetail,
│   │                              # InvoiceDetail, PaymentDetail, Subscribe, Contact, User
│   ├── app/Support/               # Catalogue (filters, sorting, pages), Delivery (ways and costs)
│   ├── config/shop.php            # delivery rules
│   ├── database/migrations/
│   ├── database/seeders/          # products and users
│   ├── tests/Feature/             # catalogue, cart, orders, accounts, demo
│   └── routes/api.php
├── frontend/                      # Vue 3 + Vite
│   ├── tests/                     # rules of the filters, labels and delivery
│   └── src/
│       ├── api.js                 # the one way to the API
│       ├── shelf.js               # rules of the filters, the labels and the delivery
│       ├── views/                 # one file per page, Auth/ with the account pages
│       ├── components/            # shelf, price label, filters, cart drawer, forms
│       ├── layouts/               # Navbar, Footer
│       ├── stores/                # Pinia: session, cart, messages
│       └── router/index.js        # routes and the guard of signed-in pages
├── database/                      # ERD and an SQL dump
├── deploy/                        # the public demo in one container
├── docs/                          # documentation
└── .tools/docker/                 # compose, Dockerfiles, Makefile, scripts
```

## API

| Method | Path | Guard |
| --- | --- | --- |
| POST | `/api/register`, `/api/login` | none |
| POST | `/api/demo/login` | none, only in the demo |
| GET | `/api/catalogue` | none; filters, search, sorting and pages |
| GET | `/api/delivery` | none; ways of delivery and their cost |
| GET | `/api/products`, `/api/products/search`, `/api/products/categories`, `/api/products/brands/{category}`, `/api/products/category/{category}`, `/api/products/brand/{brand}` | none, at most 60 products |
| GET | `/api/products/{id}`, `/api/products/{id}/related` | none |
| GET / POST | `/api/user`, `/api/logout`, `/api/user/update` | sanctum |
| GET / POST / DELETE | `/api/cart`, `/api/cart/add`, `/api/cart/update-quantity`, `/api/cart/{id}`, `/api/cart/buy` | sanctum |
| POST | `/api/checkout` | sanctum |
| GET | `/api/orders`, `/api/orders/{id}`, `/api/purchases` | sanctum |
| POST | `/api/subscribe`, `/api/contact` | sanctum |

## Data model

```mermaid
erDiagram
    USERS ||--o{ USER_PRODUCT : "basket lines"
    PRODUCTS ||--o{ USER_PRODUCT : "in baskets"
    USERS ||--o{ ORDERS : places
    ORDERS ||--o{ PURCHASES : "lines"
    PRODUCTS ||--o{ PURCHASES : "bought as"
    USERS ||--o{ SHIPPING_DETAILS : has
    USERS ||--o{ INVOICE_DETAILS : has
    USERS ||--o{ PAYMENT_DETAILS : has
    USERS ||--o{ SUBSCRIBES : subscribes
    USERS ||--o{ CONTACTS : sends
```

The diagram in [`database/ERD.png`](https://github.com/dawidolko/Shop-App-Laravel-Vue/blob/main/database/ERD.png) shows version 1, before the `orders` table.

## Data flow

```mermaid
flowchart LR
    V[Vue app :5173] -->|/api/* and /storage/*| P[Vite dev proxy]
    P --> L[Laravel API]
    L --> DB[(MySQL shop_app)]
```

The Pinia store keeps the token in `localStorage` and sends it as `Authorization: Bearer`. The router sends signed-out visitors away from the pages of an account. `PlaceOrder` checks the stock of every line, takes the price with the discount and writes the order and its lines in one transaction.
