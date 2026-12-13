# Online Shop (Django)

A server-rendered **e-commerce web application** built with **Django**. Users register with their phone number, browse products by category, add items to a cart with stock control, and check out. Every purchase is saved to the user's transaction history.

> Containerized with Docker Compose (Django + Gunicorn, PostgreSQL). Static files are served with WhiteNoise.

---

## Features

- **Custom user model**: login with **phone number** + password (`django-phonenumber-field`)
- **Registration** with first name, last name, phone, optional email, address and profile photo
- **Product catalog** with categories, product images, descriptions and stock quantity
- **Shopping cart**
  - add products with a chosen quantity
  - stock is checked and reserved when an item is added
  - stock is returned when an item is removed from the cart
  - total price is calculated automatically
- **Checkout**: the cart is converted into purchase records (product, price, quantity, amount)
- **Transaction history** page, with an option to clear it
- **User profile** page
- **Django Admin** for managing users, categories, products, carts and transactions

---

## Tech Stack

| Layer | Technology |
|---|---|
| Language | Python |
| Framework | Django (templates, sessions, auth) |
| Database | PostgreSQL 15 (production), SQLite (when `DEBUG=True`) |
| Media | Pillow (product and profile images) |
| Static files | WhiteNoise |
| Server | Gunicorn |
| DevOps | Docker, Docker Compose |

---

## Pages

| URL | Description | Login required |
|---|---|---|
| `/` | Home page | No |
| `/registration/` | Sign up | No |
| `/login/` | Log in with phone number | No |
| `/logout/` | Log out | Yes |
| `/products/` | Product list | Yes |
| `/prod_detail/<uuid>/` | Product detail, add to cart | To add to cart |
| `/Cart-Products/` | Cart with total price | Yes |
| `/delete_product/<id>/` | Remove item from cart | Yes |
| `/buy/` | Checkout | Yes |
| `/Transactions/` | Purchase history | Yes |
| `/delete_transactions/` | Clear purchase history | Yes |
| `/profile_page/` | User profile | Yes |
| `/admin/` | Admin panel | Staff |

---

## Data Model

    User ──< Cart >── Product >── Category
      │
      └──< Transaction

- **Product**: UUID primary key, name, price, image, `in_stock`, category, description
- **Cart**: user, product, count, created time, `total_price` property
- **Transaction**: user, product summary, amount, created time (newest first)

---

## Quick Start (Docker)

    git clone https://github.com/Ahmadjon1999/shopping_loyixa.git
    cd shopping_loyixa
    # create a .env file (see below), then:
    docker compose up --build

Open http://127.0.0.1:8000/

Create an admin user:

    docker compose exec web python manage.py createsuperuser

### Environment variables (`.env`)

    SECRET_KEY=your-secret-key
    DEBUG=False
    ALLOWED_HOSTS=127.0.0.1,localhost
    CSRF_TRUSTED_ORIGINS=http://127.0.0.1:8000

    DB_NAME=shop_db
    DB_USER=postgres
    DB_PASSWORD=strong-password
    PASSWORD=strong-password

`DB_PASSWORD` is used by Django, `PASSWORD` by the PostgreSQL container. Set both to the same value.

---

## Run locally (without Docker)

    python -m venv .venv
    .venv\Scripts\activate          # Windows
    pip install -r requirements.txt
    # .env with DEBUG=True → SQLite is used
    python manage.py migrate
    python manage.py createsuperuser
    python manage.py runserver

---

## Author

**Ahmadjon Ibrohimov**, Backend Developer (Python, Django, DRF, Docker)
