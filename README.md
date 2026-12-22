🛒 BUY-BEE
Full-Stack E-Commerce Platform
A modern e-commerce platform for technology products featuring product discovery, secure authentication, shopping cart, wishlist, order management, and a comprehensive administrative dashboard.

Built with React, Node.js, Express.js, and Supabase PostgreSQL.
<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Node.js-Backend-339933?style=for-the-badge&logo=node.js&logoColor=white" />
  <img src="https://img.shields.io/badge/Express.js-API-000000?style=for-the-badge&logo=express&logoColor=white" />
  <img src="https://img.shields.io/badge/Supabase-PostgreSQL-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white" />
</p>🌐 Live Deployment
<p align="center">
  <a href="https://buy-bee-bice.vercel.app">
    <img src="https://img.shields.io/badge/LIVE_DEMO-Visit_BUY--BEE-00C853?style=for-the-badge&logo=vercel&logoColor=white" alt="Visit BUY-BEE live application" />
  </a>
  <a href="https://buy-bee-1.onrender.com/api/health">
    <img src="https://img.shields.io/badge/API-Health_Check-2563EB?style=for-the-badge&logo=postman&logoColor=white" alt="Check backend API health" />
  </a>
  <a href="https://github.com/Naveen25-As/BUY-BEE">
    <img src="https://img.shields.io/badge/GitHub-Source_Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="View source code on GitHub" />
  </a>
</p>Component	Link	Hosting
Frontend Application	Visit BUY-BEE	Vercel
Backend REST API	Open API	Render
API Health Check	Check API Status	Render
Database	Supabase	Supabase PostgreSQL
Deployment Architecture
        BUY-BEE
           |
    React Frontend
           |
         Vercel
           |
    Express REST API
           |
         Render
           |
  Supabase PostgreSQL
Deployment Stack: Vercel · Render · Supabase
Note: The backend may take a short time to respond after periods of inactivity, depending on the hosting plan.

📌 Overview
BUY-BEE is a full-stack e-commerce application designed to provide a seamless online shopping experience for technology products.

The platform supports two primary user roles:
- Customers – Browse products, manage carts and wishlists, place orders, track purchases, and manage their profiles.
- Administrators – Manage products, categories, inventory, orders, users, coupons, and customer reviews through an admin dashboard.
The application follows a client-server architecture with a React frontend, Express REST API, and Supabase PostgreSQL database.
✨ Features
👤 Customer Experience
Feature	Description
Authentication	User registration, login, logout, and JWT authentication
Password Management	Forgot password, reset password, and change password
Product Discovery	Search, filter, sort, and paginate products
Product Details	Images, specifications, related products, and reviews
Shopping Cart	Add products, update quantities, and manage cart items
Wishlist	Save favorite products and move items to the cart
Checkout	Multi-step checkout with address and order summary
Coupons	Validate and apply discount coupons
Orders	View order history, details, and tracking timeline
Order Cancellation	Cancel eligible orders
Product Reviews	Ratings and reviews for verified purchases
User Profile	Update personal details and manage delivery addresses
🛠️ Admin Dashboard
Feature	Description
Dashboard Analytics	Overview of revenue, orders, customers, and products
Product Management	Create, update, view, and deactivate products
Category Management	Organize products into categories
Order Management	View and update order statuses
User Management	Manage customers, account status, and roles
Inventory Management	Monitor stock and low-stock products
Coupon Management	Create and manage discount coupons
Review Moderation	Manage and moderate customer reviews
Role-Based Access	Protected administrative functionality
🧰 Tech Stack
Frontend
- React 19
- Vite
- React Router
- Tailwind CSS v4
- Axios
- Recharts
- React Hot Toast
Backend
- Node.js
- Express.js
- REST API Architecture
Database
- Supabase
- PostgreSQL
- SQL Migrations
Authentication & Security
- JSON Web Tokens (JWT)
- bcrypt
- Helmet
- CORS
- Rate Limiting
- express-validator
Development Tools
- Git
- GitHub
- npm
- VS Code
🏗️ Architecture
```mermaid
flowchart TD
    A[Customer / Admin] --> B[React Frontend]
    B --> C[Axios]
    C --> D[Express REST API]

    D --> E[Routes]
    E --> F[Middleware]
    F --> G[Controllers]
    G --> H[Business Logic]

    H --> I[Supabase Client]
    I --> J[(Supabase PostgreSQL)]
```
The frontend communicates with the backend through REST APIs.

The backend handles:
- Authentication and authorization
- Request validation
- Business logic
- Database operations
- Security middleware
- Error handling
Sensitive database credentials and the Supabase service role key are handled exclusively on the server side.
📸 Screenshots
Add actual screenshots of your application here to showcase the user interface and functionality.

Home Page	Product Listing
	
Product Details	Shopping Cart
	
Checkout	Admin Dashboard
	
📁 Project Structure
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
├── server/                          # Express backend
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
⚙️ Getting Started
Prerequisites
Make sure you have installed:
- Node.js 20+
- npm
- Git
- A Supabase account
- VS Code or another code editor
1. Clone the Repository
git clone https://github.com/Naveen25-As/BUY-BEE.git
cd BUY-BEE
2. Install Dependencies
npm install
npm install --prefix server
npm install --prefix client
3. Configure Supabase
1. Create a new Supabase project.
2. Open the Supabase SQL Editor.
3. Execute the migration files in the correct order.
server/supabase/migrations/
├── 0001_initial_schema.sql
├── 0002_functions.sql
└── 0003_security.sql
Refer to SUPABASE_SETUP.md for additional database configuration instructions.
4. Configure Environment Variables
Create the backend environment file:
copy server\.env.example server\.env
Create the frontend environment file:
copy client\.env.example client\.env
Backend – server/.env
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
Frontend – client/.env
VITE_API_URL=http://localhost:5000/api
⚠️ Never commit actual environment files, database credentials, service role keys, SMTP passwords, or JWT secrets to GitHub.

5. Seed the Database
Run the database seed command:
npm run seed
This script initializes the application with the required seed data.

Use development accounts only for local testing.
6. Run the Application
Start both frontend and backend:
npm run dev
Alternatively, start them separately.

Backend
npm run dev:server
Frontend
npm run dev:client
🌐 Local Development URLs
Service	URL
Frontend	http://localhost:5173
Backend	http://localhost:5000
API Base URL	http://localhost:5000/api
🔌 API Modules
The backend exposes RESTful API endpoints.
Module	Endpoint	Description
Authentication	/api/auth	Registration, login, and password management
Products	/api/products	Product browsing and management
Categories	/api/categories	Category operations
Cart	/api/cart	Shopping cart functionality
Wishlist	/api/wishlist	Wishlist operations
Orders	/api/orders	Order creation and tracking
Users	/api/users	Profiles and addresses
Reviews	/api/reviews	Product reviews and moderation
Coupons	/api/coupons	Discount coupon operations
Admin	/api/admin	Dashboard and administration
Protected endpoints require authentication. Administrative endpoints require appropriate authorization.
🔐 Security
The application implements several backend security mechanisms:
- Password hashing with bcrypt
- JWT-based authentication
- Role-based authorization
- Protected administrative routes
- Helmet security headers
- CORS configuration
- API rate limiting
- Request validation with express-validator
- Centralized error handling
- Server-side Supabase credentials
- PostgreSQL constraints and security policies
- Separation of frontend and backend environment variables
🚀 Deployment
BUY-BEE is currently deployed using Vercel, Render, and Supabase. The production links are listed in the Live Deployment section above.
Frontend – Vercel
Root Directory: client
Build Command: npm run build
Environment variable:
VITE_API_URL=https://buy-bee-1.onrender.com/api
Backend – Render
Root Directory: server
Start Command: npm start
Production URL: https://buy-bee-1.onrender.com
Configure the required backend environment variables in your hosting platform.
Database – Supabase
1. Create a Supabase project.
2. Execute the SQL migrations.
3. Configure the backend environment variables.
4. Verify database connectivity.
5. Test authentication and database operations.
For detailed deployment instructions, refer to DEPLOYMENT.md.
🧪 Testing
The project includes an API test suite located at:
server/tests/api.test.js
Run tests using the scripts configured in the backend package.
Customer Testing Checklist
- [ ] Registration and login
- [ ] Product browsing and searching
- [ ] Product filtering and sorting
- [ ] Shopping cart operations
- [ ] Wishlist operations
- [ ] Coupon validation
- [ ] Checkout and order creation
- [ ] Order history and tracking
- [ ] Order cancellation
- [ ] Product reviews
- [ ] Profile and address management
Admin Testing Checklist
- [ ] Admin authentication
- [ ] Dashboard analytics
- [ ] Product management
- [ ] Category management
- [ ] Order management
- [ ] User management
- [ ] Inventory management
- [ ] Coupon management
- [ ] Review moderation
🔮 Future Enhancements
- [ ] Razorpay / Stripe payment gateway integration
- [ ] Automated order confirmation emails
- [ ] Cloudinary or AWS S3 image uploads
- [ ] Advanced product recommendations
- [ ] Real-time order tracking
- [ ] Google and social authentication
- [ ] Multi-language support
- [ ] React Native mobile application
- [ ] Advanced business analytics
🎯 Project Highlights
Through BUY-BEE, the project demonstrates implementation and integration of:
- Full-stack web application architecture
- React frontend development
- REST API development with Express
- Database integration using PostgreSQL
- JWT authentication and authorization
- E-commerce workflows
- CRUD operations
- Admin dashboard development
- Backend security practices
- Environment-based configuration
- Application deployment workflows
👨‍💻 Developer
Naveen Asundi
BCA – Artificial Intelligence
Software Development | Full-Stack Development
- GitHub: Naveen25-As
- Project Repository: BUY-BEE
<p align="center">
  <strong>BUY-BEE — Your Smart Shopping Destination 🛒</strong>
  <br/>
  Built with React, Node.js, Express.js & Supabase PostgreSQL
</p>
