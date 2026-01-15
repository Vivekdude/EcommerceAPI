# E-commerce Platform API

A full-featured e-commerce backend built with **FastAPI** and **SQLAlchemy**. Includes user authentication, product catalog, shopping cart, and order management.

## Features

- 🔐 **JWT Authentication** - Secure user registration and login
- 📦 **Product Management** - CRUD operations with categories
- 🛒 **Shopping Cart** - Add, update, remove items
- 📋 **Order System** - Place orders, track status
- 👨‍💼 **Admin Panel** - Manage products, categories, orders
- 🔍 **Search & Filter** - By category, price, keyword

## Tech Stack

- **FastAPI** - Modern Python web framework
- **SQLAlchemy** - Async ORM
- **SQLite** - Database (easily switchable to PostgreSQL)
- **JWT** - Authentication tokens
- **Pydantic** - Data validation

## API Endpoints

### Auth
- `POST /api/auth/register` - Register user
- `POST /api/auth/login` - Login
- `GET /api/auth/me` - Get current user

### Products
- `GET /api/products/` - List products (with filters)
- `GET /api/products/{slug}` - Get product details
- `POST /api/products/` - Create product (admin)
- `PUT /api/products/{id}` - Update product (admin)
- `DELETE /api/products/{id}` - Delete product (admin)

### Cart
- `GET /api/cart/` - Get cart items
- `POST /api/cart/` - Add to cart
- `PUT /api/cart/{id}` - Update quantity
- `DELETE /api/cart/{id}` - Remove item

### Orders
- `GET /api/orders/` - Get user orders
- `POST /api/orders/` - Create order
- `GET /api/orders/{id}` - Get order details
- `PATCH /api/orders/{id}/status` - Update status (admin)

## Getting Started

```bash
cd backend
python -m venv venv && venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload --port 8000
```

## Author

**Vivek Shukla** - Full Stack Developer
