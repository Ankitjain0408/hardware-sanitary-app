# SHRI KRISHNA Hardware & Sanitary

### Full-Stack E-commerce & Inventory Management Platform

A full-stack MERN application designed to digitize hardware and sanitary product management, streamline inventory operations, and provide customers with an organized product browsing experience.

**Live Demo:** https://hardware-sanitary-app.vercel.app/

**GitHub Repository:** https://github.com/Ankitjain0408/hardware-sanitary-app

---

## 1. Project Overview

SHRI KRISHNA Hardware & Sanitary is a full-stack e-commerce platform developed to simplify product discovery, catalog management, and inventory operations for a hardware and sanitary business.

The application provides a centralized administrative dashboard for managing products, brands, categories, pricing, and stock while allowing customers to explore products through an organized interface.

The platform manages **100+ products** and integrates frontend, backend, database, authentication, image storage, and email notification services.

## 2. Key Features

### User Authentication
- User registration with email OTP verification.
- Secure login and logout functionality.
- Guest login functionality.
- Forgot password and password recovery.
- Session-based authentication using Express Session and cookies.

### Admin Dashboard
- Centralized administrative dashboard.
- Create, update, and delete brands.
- Manage main categories and subcategories.
- Add, edit, and delete products.
- Manage product pricing and stock availability.
- Role-based access to administrative functionalities.

### Product Management
- Dynamic product listing and categorization.
- Product image uploads using Cloudinary.
- Product filtering by brand and category.
- Inventory and pricing management.

### Wishlist Management
- Session-based wishlist functionality.
- Add and remove products from the wishlist.
- Manage selected products during browsing.

### Brand Catalog Management
- Upload PDF catalogs for different brands.
- Store catalog documents.
- Allow users to access and download available catalogs.

### Email Notifications
- OTP-based email verification.
- Password recovery emails.
- Automated order-related and administrative email notifications.

---

## 3. Technology Stack

### Frontend
- React.js 19.2.0
- Vite 7.2.4
- JavaScript
- Tailwind CSS 4.1.17
- React Router DOM
- Axios

### Backend
- Node.js
- Express.js 5.2.1
- JavaScript
- Mongoose
- Express Session
- Nodemailer

### Database & Storage
- MongoDB Atlas
- Cloudinary

### Deployment & Development Tools
- Git and GitHub
- Visual Studio Code
- Postman
- Vercel (Frontend)
- Render (Backend)

---

## 4. Application Architecture

The application follows a modular client-server architecture.

```text
                 CLIENT
                   |
                   |
             React Frontend
                   |
             Axios / HTTP
                   |
                   |
             Express Server
                   |
          ---------------------
          |         |         |
      Routes    Middleware  Controllers
          |         |         |
          ---------------------
                   |
                Models
                   |
                Mongoose
                   |
              MongoDB Atlas

External Integrations:
    |             |
 Cloudinary    Email Service
```

### Backend Structure

The backend follows a modular architecture to separate responsibilities and improve maintainability.

```text
backend/
│
├── server.js
│
├── config/
│
├── controllers/
│
├── models/
│
├── routes/
│
├── middlewares/
│
└── utils/
```

**Responsibilities:**

- **Routes:** Define API endpoints and map incoming requests.
- **Controllers:** Handle application logic and process requests.
- **Models:** Define MongoDB schemas using Mongoose.
- **Middlewares:** Handle authentication, authorization, and request processing.
- **Config:** Manage database connections and external service configurations.
- **Utils:** Maintain reusable helper functions.

### Frontend Structure

```text
frontend/
│
├── public/
│
└── src/
    ├── components/
    └── pages/
```

The React frontend uses reusable components, page-based organization, React Router DOM for navigation, and Axios for backend communication.

---

## 5. Project Structure

```text
hardware-sanitary-app/
│
├── backend/
│   ├── server.js
│   ├── config/
│   ├── controllers/
│   ├── models/
│   ├── routes/
│   ├── middlewares/
│   └── utils/
│
├── frontend/
│   ├── public/
│   └── src/
│       ├── components/
│       └── pages/
│
├── docs/
│   ├── DATABASE_STRUCTURE.md
│   ├── BACKEND_SETUP.md
│   ├── CLOUDINARY_SETUP.md
│   └── EMAIL_SETUP.md
│
└── README.md
```

---

## 6. Installation and Setup

### Prerequisites

- Node.js v18 or higher.
- npm.
- MongoDB Atlas account or local MongoDB installation.
- Cloudinary account.
- Email service credentials.

### Step 1: Clone the Repository

```bash
git clone https://github.com/Ankitjain0408/hardware-sanitary-app.git

cd hardware-sanitary-app
```

### Step 2: Install Dependencies

```bash
npm run install:all
```

### Step 3: Configure Environment Variables

Create a `.env` file inside the backend directory.

```env
MONGODB_URI=your_mongodb_connection_string

SESSION_SECRET=your_session_secret

CLOUDINARY_CLOUD_NAME=your_cloudinary_cloud_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret

EMAIL_USER=your_email@gmail.com
EMAIL_PASS=your_email_app_password

ADMIN_EMAIL=your_admin_email@gmail.com
ADMIN_PASSWORD=your_admin_password
```

**Important:** Never commit `.env` files, passwords, API keys, or other sensitive credentials to GitHub.

### Step 4: Start the Application

```bash
npm run dev
```

The application will run at:

| Component | Local URL |
|---|---|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:5000 |

---

## 7. Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start frontend and backend |
| `npm run dev:frontend` | Start frontend only |
| `npm run dev:backend` | Start backend only |
| `npm run build:frontend` | Build frontend for production |
| `npm run start:backend` | Start backend in production mode |
| `npm run install:all` | Install project dependencies |

---

## 8. Testing and Validation

The following application workflows should be tested before release:

| Test Area | Test Scenarios |
|---|---|
| Authentication | Registration, OTP verification, login, logout, password recovery |
| Authorization | Verify admin-only access to administrative operations |
| Product Management | Create, update, delete, and retrieve products |
| Categories | Create and manage brands and categories |
| Inventory | Verify stock and pricing updates |
| Wishlist | Add and remove products |
| File Management | Upload product images and PDF catalogs |
| API Validation | Test missing fields, invalid inputs, and unexpected requests |
| Error Handling | Verify appropriate responses for failed operations |

Testing should cover successful operations, invalid inputs, and failure scenarios.

---

## 9. Code0 AI Development Tool Usage

The Code0 VS Code extension was used as part of the assessment development and improvement process.

The following activities document the intended areas of AI-assisted development:

| Activity | Development Task | Independent Verification |
|---|---|---|
| 1 | Backend code analysis and understanding of API structure | Reviewed controller logic, routes, and API responses |
| 2 | Identifying potential validation and error-handling improvements | Tested valid and invalid requests using Postman |
| 3 | Reviewing React component structure and frontend integration | Verified component behaviour and API integration |
| 4 | Reviewing MongoDB models and database operations | Checked schema definitions and database records |
| 5 | README and documentation improvements | Verified installation instructions and project structure |

**Note:** Retain only activities actually performed using Code0. Update this section with the specific prompts, suggestions, and improvements you genuinely used and independently verified.

---

## 10. Challenges and Learning Outcomes

During development, several practical engineering challenges were addressed:

- Designing MongoDB schemas for products, brands, and category relationships.
- Implementing session-based authentication and role-based access control.
- Integrating third-party services such as Cloudinary and email services.
- Managing product images and PDF catalog uploads.
- Connecting React components with backend REST APIs.
- Organizing frontend and backend code into maintainable modules.
- Managing application deployment across separate frontend and backend environments.

**Key Learning Outcomes:**

- Practical understanding of the MERN stack.
- REST API development and integration.
- MongoDB database design and Mongoose.
- Authentication and authorization.
- Third-party API integration.
- Debugging, validation, and error handling.
- Full-stack application deployment.

---

## 11. Deployment

The application uses separate frontend and backend deployments.

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** MongoDB Atlas
- **Image Storage:** Cloudinary

**Live Application:** https://hardware-sanitary-app.vercel.app/

---

## 12. Known Limitations

- Application functionality depends on the availability of external services such as MongoDB Atlas, Cloudinary, and the email provider.
- Local development requires valid environment variables and service credentials.
- The application is designed around its current business requirements and may require additional features for large-scale commercial deployment.

---

## 13. License

This project is licensed under the ISC License.

---

### Developed By

**Ankit Jain**

B.Tech Computer Science and Engineering

GitHub: https://github.com/Ankitjain0408

Project: SHRI KRISHNA Hardware & Sanitary
