# 🛒 BUY-BEE — Full-Stack E-Commerce Platform

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-API-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-v4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
  <img src="https://img.shields.io/badge/Vite-Build-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
</p>

<p align="center">
  A modern, full-stack e-commerce platform designed to deliver a seamless online shopping experience for technology products.
</p>

<p align="center">
  <a href="https://buy-bee-bice.vercel.app">
    <img src="https://img.shields.io/badge/🚀_LIVE_DEMO-Visit_BUY--BEE-16A34A?style=for-the-badge" />
  </a>
  <a href="https://buy-bee-1.onrender.com/api/health">
    <img src="https://img.shields.io/badge/API-Health_Check-2563EB?style=for-the-badge" />
  </a>
  <a href="https://github.com/Naveen25-As/BUY-BEE">
    <img src="https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github" />
  </a>
</p>

---

## 🌐 Live Application

**Experience BUY-BEE:** [https://buy-bee-bice.vercel.app](https://buy-bee-bice.vercel.app)

| Component | Deployment URL | Platform |
|---|---|---|
| Frontend | [BUY-BEE Live](https://buy-bee-bice.vercel.app) | Vercel |
| Backend API | [REST API](https://buy-bee-1.onrender.com) | Render |
| API Health | [Health Check](https://buy-bee-1.onrender.com/api/health) | Render |
| Database | [Supabase](https://supabase.com/) | Supabase PostgreSQL |

> **Note:** The backend is hosted on Render and may take a short time to respond after periods of inactivity.

---

## 📌 Overview

**BUY-BEE** is a full-stack e-commerce web application built to provide a modern, responsive, and user-friendly online shopping experience focused on technology products.

The platform provides separate experiences for customers and administrators, combining product discovery, shopping functionality, order management, and administrative operations in one application.

### User Roles

**👤 Customer**
- Browse and discover technology products.
- Search, filter, and sort products.
- Manage shopping carts and wishlists.
- Place and track orders.
- Apply discount coupons.
- Submit product reviews.
- Manage profiles and delivery addresses.

**🛠️ Administrator**
- Manage products and categories.
- Monitor orders and inventory.
- Manage customers and user roles.
- Create and manage discount coupons.
- Moderate customer reviews.
- Monitor business analytics through an admin dashboard.

---

## ✨ Key Features

### 👤 Customer Features

| Feature | Description |
|---|---|
| Authentication | Registration, login, logout, and JWT authentication |
| Password Management | Forgot, reset, and change password |
| Product Discovery | Search, filtering, sorting, and pagination |
| Product Details | Product images, specifications, and related products |
| Shopping Cart | Add, remove, and update product quantities |
| Wishlist | Save favorite products and move them to the cart |
| Checkout | Multi-step checkout with address and order summary |
| Coupons | Apply and validate discount coupons |
| Order Management | Order history, details, and tracking timeline |
| Order Cancellation | Cancel eligible orders |
| Product Reviews | Ratings and reviews for verified purchases |
| User Profile | Manage personal information and delivery addresses |

### 🛠️ Admin Dashboard

| Feature | Description |
|---|---|
| Dashboard Analytics | Overview of revenue, orders, customers, and products |
| Product Management | Create, update, view, and deactivate products |
| Category Management | Organize products into categories |
| Order Management | View and update order statuses |
| User Management | Manage customers, account status, and roles |
| Inventory Management | Monitor stock and low-stock products |
| Coupon Management | Create and manage discount coupons |
| Review Moderation | Manage customer reviews |
| Role-Based Access | Secure administrative functionality |

---

## 🧰 Technology Stack

### Frontend
- React 19
- Vite
- React Router
- Tailwind CSS v4
- Axios
- Recharts
- React Hot Toast

### Backend
- Node.js
- Express.js
- RESTful API Architecture

### Database
- Supabase
- PostgreSQL
- SQL Migrations

### Authentication & Security
- JSON Web Tokens (JWT)
- bcrypt
- Helmet
- CORS
- Rate Limiting
- express-validator

### Development Tools
- Git & GitHub
- npm
- Visual Studio Code

---

## 🏗️ System Architecture

BUY-BEE follows a client-server architecture where the React frontend communicates with the Express backend through REST APIs.

```mermaid
flowchart TD
    A[Customer / Administrator] --> B[React Frontend]
    B --> C[Axios HTTP Client]
    C --> D[Express REST API]

    D --> E[Routes]
    E --> F[Middleware]
    F --> G[Controllers]
    G --> H[Business Logic]

    H --> I[Supabase Client]
    I --> J[(Supabase PostgreSQL)]

    style A fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    style B fill:#d1fae5,stroke:#059669,color:#065f46
    style D fill:#fef3c7,stroke:#d97706,color:#92400e
    style J fill:#ede9fe,stroke:#7c3aed,color:#5b21b6
```

### Architecture Responsibilities

**Frontend**
- User interface and navigation.
- Product browsing and shopping experience.
- API communication.
- Customer and admin interfaces.

**Backend**
- Authentication and authorization.
- Request validation.
- Business logic.
- Database operations.
- Security middleware.
- Centralized error handling.

**Database**
- Persistent application data.
- User and product records.
- Orders and related information.
- Database constraints and security policies.

Sensitive database credentials and the Supabase service role key are maintained exclusively on the server side.

---

## 📁 Project Structure

```text
BUY-BEE/
│
├── client/                         # React frontend
│   ├── public/
│   ├── src/
│   │   ├── api/
│   │   ├── assets/
│   │   ├── components/
│   │   ├── context/
│   │   ├── layouts/
│   │   ├── pages/
│   │   │   └── admin/
│   │   └── utils/
│   ├── .env.example
│   └── package.json
│
├── server/                         # Express backend
│   ├── scripts/
│   ├── src/
│   │   ├── config/
│   │   ├── db/
│   │   ├── middleware/
│   │   ├── routes/
│   │   ├── seed/
│   │   └── utils/
│   ├── supabase/
│   │   ├── local/
│   │   └── migrations/
│   ├── tests/
│   ├── .env.example
│   └── package.json
│
├── DEPLOYMENT.md
├── SUPABASE_SETUP.md
├── package.json
├── package-lock.json
└── README.md
```

---

## ⚙️ Getting Started

Follow these instructions to run BUY-BEE locally.

### Prerequisites

Make sure you have installed:

- [Node.js 20+](https://nodejs.org/)
- npm
- [Git](https://git-scm.com/)
- [Supabase Account](https://supabase.com/)
- Visual Studio Code or another code editor.

### 1. Clone the Repository

```bash
git clone https://github.com/Naveen25-As/BUY-BEE.git

cd BUY-BEE
```

### 2. Install Dependencies

Install the root, frontend, and backend dependencies.

```bash
npm install

npm install --prefix server

npm install --prefix client
```

### 3. Configure Supabase

1. Create a new project in Supabase.
2. Open the Supabase SQL Editor.
3. Execute the migration files in the correct order.

```text
server/supabase/migrations/
│
├── 0001_initial_schema.sql
├── 0002_functions.sql
└── 0003_security.sql
```

Refer to [SUPABASE_SETUP.md](SUPABASE_SETUP.md) for additional database configuration instructions.

### 4. Configure Environment Variables

Create the backend environment file:

```powershell
copy server\.env.example server\.env
```

Create the frontend environment file:

```powershell
copy client\.env.example client\.env
```

**Backend — `server/.env`**

```env
PORT=5000
NODE_ENV=development

SUPABASE_URL=https://YOUR_PROJECT_REF.supabase.co
SUPABASE_SERVICE_ROLE_KEY=YOUR_SUPABASE_SERVICE_ROLE_KEY

JWT_SECRET=YOUR_STRONG_RANDOM_SECRET
JWT_EXPIRES_IN=7d

CLIENT_URL=http://localhost:5173

SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=YOUR_EMAIL
SMTP_PASS=YOUR_EMAIL_APP_PASSWORD
EMAIL_FROM=noreply@buybee.com
```

**Frontend — `client/.env`**

```env
VITE_API_URL=http://localhost:5000/api
```

> ⚠️ **Security Warning:** Never commit actual `.env` files, Supabase service role keys, JWT secrets, SMTP passwords, or other sensitive credentials to GitHub.

### 5. Seed the Database

Run the database seed command from the project root:

```bash
npm run seed
```

This initializes the application with the required seed data.

Use development accounts only for local testing.

### 6. Start the Application

Run both frontend and backend:

```bash
npm run dev
```

Alternatively, run them separately.

**Backend**

```bash
npm run dev:server
```

**Frontend**

```bash
npm run dev:client
```

---

## 🌐 Local Development URLs

| Service | URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:5000 |
| API Base URL | http://localhost:5000/api |

---

## 🔌 API Documentation

The backend provides RESTful API endpoints for different application modules.

| Module | API Endpoint | Functionality |
|---|---|---|
| Authentication | `/api/auth` | Registration, login, and password management |
| Products | `/api/products` | Product browsing and management |
| Categories | `/api/categories` | Category operations |
| Cart | `/api/cart` | Shopping cart operations |
| Wishlist | `/api/wishlist` | Wishlist management |
| Orders | `/api/orders` | Order creation and tracking |
| Users | `/api/users` | Profiles and addresses |
| Reviews | `/api/reviews` | Product reviews and moderation |
| Coupons | `/api/coupons` | Discount coupon operations |
| Admin | `/api/admin` | Dashboard and administration |

**Authorization:** Protected endpoints require authentication. Administrative endpoints require appropriate authorization.

---

## 🔐 Security Implementation

Security is an important part of BUY-BEE.

The application implements:

- Password hashing using bcrypt.
- JWT-based authentication.
- Role-based authorization.
- Protected administrative routes.
- Helmet security headers.
- CORS configuration.
- API rate limiting.
- Request validation using express-validator.
- Centralized error handling.
- Server-side Supabase credentials.
- PostgreSQL constraints and security policies.
- Separate frontend and backend environment configurations.

---

## 🚀 Deployment

BUY-BEE is deployed using the following hosting platforms:

| Layer | Platform | Purpose |
|---|---|---|
| Frontend | [Vercel](https://vercel.com/) | React application hosting |
| Backend | [Render](https://render.com/) | Express API hosting |
| Database | [Supabase](https://supabase.com/) | PostgreSQL database |

### Frontend Deployment — Vercel

```text
Root Directory: client
Build Command: npm run build
```

Environment variable:

```env
VITE_API_URL=https://buy-bee-1.onrender.com/api
```

### Backend Deployment — Render

```text
Root Directory: server
Start Command: npm start
Production URL: https://buy-bee-1.onrender.com
```

Configure all required backend environment variables in the Render dashboard.

### Database Deployment — Supabase

1. Create a Supabase project.
2. Execute the SQL migration files.
3. Configure backend environment variables.
4. Verify database connectivity.
5. Test authentication and database operations.

For detailed instructions, refer to [DEPLOYMENT.md](DEPLOYMENT.md).

---

## 🧪 Testing

The project includes an API test suite:

```text
server/tests/api.test.js
```

Run tests using the scripts configured in the backend package.

### Customer Testing Checklist

- [ ] User registration and login.
- [ ] Product browsing and searching.
- [ ] Product filtering and sorting.
- [ ] Shopping cart operations.
- [ ] Wishlist operations.
- [ ] Coupon validation.
- [ ] Checkout and order creation.
- [ ] Order history and tracking.
- [ ] Order cancellation.
- [ ] Product reviews.
- [ ] Profile and address management.

### Admin Testing Checklist

- [ ] Admin authentication.
- [ ] Dashboard analytics.
- [ ] Product management.
- [ ] Category management.
- [ ] Order management.
- [ ] User management.
- [ ] Inventory management.
- [ ] Coupon management.
- [ ] Review moderation.

---

## 🔮 Future Enhancements

The following features are planned for future development:

- [ ] Razorpay / Stripe payment gateway integration.
- [ ] Automated order confirmation emails.
- [ ] Cloudinary or AWS S3 image uploads.
- [ ] Advanced product recommendation system.
- [ ] Real-time order tracking.
- [ ] Google and social authentication.
- [ ] Multi-language support.
- [ ] React Native mobile application.
- [ ] Advanced business analytics.

---

## 🎯 Project Highlights

BUY-BEE demonstrates practical implementation of:

- Full-stack web application development.
- React-based frontend architecture.
- RESTful API development using Express.js.
- PostgreSQL database integration.
- JWT authentication and authorization.
- E-commerce workflows and business logic.
- CRUD operations.
- Admin dashboard development.
- Backend security implementation.
- Environment-based configuration.
- Cloud deployment and application hosting.

---

## 👨‍💻 Developer

<p align="center">
  <img src="https://img.shields.io/badge/Developed_by-Naveen_Asundi-2563EB?style=for-the-badge" />
</p>

### Naveen Asundi

**BCA — Artificial Intelligence**

Software Development | Full-Stack Development

- GitHub: [@Naveen25-As](https://github.com/Naveen25-As)
- Project: [BUY-BEE Repository](https://github.com/Naveen25-As/BUY-BEE)

---

<p align="center">
  <h3 align="center">🛒 BUY-BEE</h3>
  <p align="center">
    Your Smart Shopping Destination.
    <br />
    Built with React, Node.js, Express.js & Supabase PostgreSQL.
  </p>
  <p align="center">
    <a href="https://buy-bee-bice.vercel.app">Explore BUY-BEE</a>
    ·
    <a href="https://github.com/Naveen25-As/BUY-BEE">View Source Code</a>
  </p>
</p>

<p align="center">
  ⭐ If you find this project interesting, consider giving it a star!
</p>
