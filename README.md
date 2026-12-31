<div align="center">

![banner](https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=AI%20Marketplace&fontSize=60&fontAlignY=35)

### 🛍️ Many sellers. One cart. An assistant that understands you.

![Next.js](https://img.shields.io/badge/Next%2Ejs-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=for-the-badge&logo=razorpay&logoColor=white)

![Status](https://img.shields.io/badge/status-in_development-orange?style=flat-square)
![PRs](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)

[Features](#-features) • [Architecture](#-architecture) • [Quick start](#-getting-started) • [GitHub Flow](#-github-flow) • [Roadmap](#-roadmap)

</div>

---

A multi-vendor e-commerce platform where independent sellers list products, buyers order from several shops in one checkout, and an AI assistant helps them find what they need in plain language.

> [!NOTE]
> Planning and early development. Everything below describes the intended design.

## ✨ Features

### Buyers
- Sign up and log in
- Browse, search and filter products
- Cart that can hold items from several sellers
- Checkout with Razorpay (test mode)
- Order history and status

### Sellers
- Apply for a seller account
- Add, edit and remove products
- Manage stock
- View and update the items ordered from their shop

### Admin
- Approve or suspend sellers
- Remove listings
- View all orders

### AI shopping assistant
- Understands requests such as “running shoes under ₹3,000 for flat feet”
- Retrieves matching products using semantic search and price or stock filters
- Explains its suggestions using only information in the catalogue

## 🧰 Tech stack

| Layer | Choice |
|---|---|
| Frontend | Next.js |
| Backend | FastAPI (Python) |
| Database | PostgreSQL with pgvector |
| ORM and migrations | SQLAlchemy, Alembic |
| Authentication | JWT, Argon2 password hashing |
| Payments | Razorpay |
| AI | Embedding model and LLM (to be chosen) |

## 🧱 Architecture

```mermaid
flowchart LR
    U[Browser] --> F[Next.js frontend]
    F --> B[FastAPI backend]
    B --> D[(PostgreSQL + pgvector)]
    B --> P[Razorpay]
    B --> L[Embedding and LLM APIs]
    P -- webhook --> B
```

## 🔄 Order journey

```mermaid
sequenceDiagram
    actor B as Buyer
    participant A as API
    participant D as Database
    participant R as Razorpay
    B->>A: Checkout
    A->>D: Reserve stock
    A->>R: Create payment order
    A-->>B: Payment details
    B->>R: Pay
    R-->>A: Signed webhook
    A->>D: Mark order paid
```

## 🌿 GitHub Flow

`main` stays deployable. All work happens on short-lived branches and merges through pull requests.

```mermaid
gitGraph
    commit id: "init"
    branch feature/auth
    commit id: "add models"
    commit id: "add login"
    checkout main
    merge feature/auth
    branch feature/catalogue
    commit id: "add products"
    checkout main
    merge feature/catalogue
    branch fix/stock-check
    commit id: "block oversell"
    checkout main
    merge fix/stock-check
```

1. Branch from `main`: `git switch -c feature/cart`
2. Commit small changes: `git commit -m "feat: add cart endpoint"`
3. Push and open a pull request
4. Pass tests and review
5. Merge into `main`, then deploy and delete the branch

| Prefix | Use for |
|---|---|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `docs:` | Documentation |
| `test:` | Tests |
| `chore:` | Setup and maintenance |

## 🗄️ Database design

| Table | Key fields |
|---|---|
| `users` | id, email, password_hash, role |
| `sellers` | id, user_id, shop_name, approved |
| `products` | id, seller_id, name, description, price, stock, embedding |
| `cart_items` | user_id, product_id, quantity |
| `orders` | id, buyer_id, total, status, payment_id |
| `order_items` | id, order_id, product_id, seller_id, quantity, price, status |

Prices are stored as integers in paise to avoid rounding errors.

## 🔌 API overview

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/auth/register` | Create an account | Public |
| POST | `/auth/login` | Get a token | Public |
| GET | `/products` | List and search | Public |
| GET | `/products/{id}` | Product details | Public |
| POST | `/seller/apply` | Request a seller account | Buyer |
| POST | `/seller/products` | Add a product | Seller |
| PATCH | `/seller/products/{id}` | Update a product | Owning seller |
| GET, PUT | `/cart` | View or update cart | Buyer |
| POST | `/checkout` | Create order and payment | Buyer |
| GET | `/orders` | Order history | Buyer |
| POST | `/webhooks/razorpay` | Payment events | Signature verified |
| PATCH | `/admin/sellers/{id}` | Approve or suspend | Admin |
| POST | `/assistant/chat` | Ask the assistant | Buyer |

## 🧠 Key engineering decisions

**No overselling.** Stock is reserved with a single conditional update inside the order transaction:

```sql
UPDATE products SET stock = stock - :qty
WHERE id = :id AND stock >= :qty;
```

If no row is updated, checkout fails for that item. Reservations for unpaid orders expire and return to stock. A payment that arrives after expiry must reserve stock again or be refunded.

**Safe payment handling.** The backend verifies each webhook signature, records processed event IDs and ignores duplicates. An order is marked paid only after server-side verification.

**Price history.** `order_items` keeps the price at the time of purchase.

**Authorisation.** Every seller request checks that the product or order item belongs to that seller.

**Grounded assistant.** The model receives retrieved products as context. Prices and stock shown to buyers come from the database, not from model text.

## 🚀 Getting started

These steps will work once the initial code is in place.

### Prerequisites
- Node.js (current LTS)
- Python 3.11 or newer
- PostgreSQL with the pgvector extension
- Razorpay test keys

### Backend
```bash
cd backend
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
alembic upgrade head
fastapi dev app/main.py
```

### Frontend
```bash
cd frontend
npm install
cp .env.example .env.local
npm run dev
```

### Environment variables

| Variable | Used by | Description |
|---|---|---|
| `DATABASE_URL` | Backend | PostgreSQL connection string |
| `JWT_SECRET` | Backend | Token signing key |
| `RAZORPAY_KEY_ID` | Backend | Razorpay key |
| `RAZORPAY_KEY_SECRET` | Backend | Razorpay secret |
| `RAZORPAY_WEBHOOK_SECRET` | Backend | Webhook verification |
| `LLM_API_KEY` | Backend | Assistant provider key |
| `NEXT_PUBLIC_API_URL` | Frontend | Backend URL |

Never commit `.env` files.

## 📁 Project structure

```
marketplace/
├── frontend/
│   ├── app/
│   ├── components/
│   └── lib/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── routers/
│   │   └── services/
│   ├── alembic/
│   └── tests/
└── README.md
```

## 🧪 Testing

```bash
cd backend
pytest
```

Priority tests: two buyers purchasing the last item, duplicate webhooks, late payments, and a seller trying to edit another seller's product.

## 🎯 Roadmap
- [ ] Setup, database and authentication
- [ ] Product catalogue and seller dashboard
- [ ] Cart and checkout
- [ ] Payments and webhooks
- [ ] AI shopping assistant
- [ ] Deployment
- [ ] Later: reviews, seller payouts, refunds, visual search

---

<div align="center">

⭐ **Star this repo if you find it useful**

</div>
