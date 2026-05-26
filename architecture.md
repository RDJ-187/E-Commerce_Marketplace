# Cosmic Commerce Architecture 🏗️

This document outlines the architectural design and data flow of the Cosmic Commerce Multi-Vendor Marketplace.

## 1. High-Level Overview

Cosmic Commerce follows a decoupled Client-Server architecture:
- **Client**: A single-page application (SPA) built with AngularJS, served as static assets via Nginx.
- **Server**: A RESTful API built with Ruby on Rails 8, handling business logic, data persistence, and external integrations.

## 2. Frontend Architecture (marketplace_frontend)

The frontend is built with **AngularJS 1.8.2**, following a modular structure:

### Key Components:
- **App Module (`js/app.js`)**: Configures routing (`ngRoute`) and global HTTP interceptors for JWT authentication.
- **Services (`js/services/`)**:
    - `AuthService`: Manages user sessions, JWT storage in `localStorage`, and login/logout logic.
    - `CartService`: Handles client-side cart operations and synchronization with the backend.
    - `AuthInterceptor`: Automatically attaches JWT tokens to outgoing `$http` requests.
- **Controllers (`js/controllers/`)**: Logic for views including `ProductControllers`, `CartController`, `SellerController`, and `AdminController`.
- **Directives (`js/directives/`)**: Reusable UI components like `cart-sidebar` and `file-model` for uploads.
- **Styles (`css/`)**: Modularized CSS files (layout, components, animations) for maintainability.

## 3. Backend Architecture (marketplace_api)

The backend is a **Rails 8 API**, optimized for performance and scalability.

### Core Modules:
- **Authentication**: Uses `Devise` with `devise-jwt`. Tokens are issued upon login and validated on every request. A `JWTDenylist` model handles token revocation during logout.
- **Authorization**: `CanCanCan` defines granular permissions for three roles: `User` (Customer), `Seller`, and `Admin`.
- **Database Design**:
    - **Product/Category**: Hierarchical product management.
    - **User/Seller**: Extended user profiles for vendor functionality.
    - **Cart/Order**: Multi-step checkout process with state management via `AASM`.
- **Background Processing**: `Solid Queue` manages asynchronous tasks like sending emails or processing payment webhooks.
- **Payments**: Integration with `Razorpay` for secure transaction processing.

## 4. Data Flow

### Authentication Flow:
1. User submits credentials via the Frontend.
2. Backend validates via Devise and returns a JWT in the `Authorization` header.
3. Frontend stores the JWT and includes it in subsequent requests via the `AuthInterceptor`.

### Order/Checkout Flow:
1. Customer adds products to the Cart (stored in DB and synced with Frontend).
2. Customer initiates checkout; Rails calculates totals and creates a `Razorpay` order.
3. Frontend triggers the Razorpay Checkout Modal.
4. Upon success, Razorpay notifies the Frontend and sends a Webhook to the Backend.
5. Backend verifies the payment signature and transitions the Order status from `pending` to `paid`.

## 5. Infrastructure & Deployment

### Containerization:
The entire stack is containerized using **Docker**:
- `db`: PostgreSQL 15.
- `backend`: Rails 8 running on Puma with `Thruster` for HTTP caching and compression.
- `frontend`: Nginx serving static files.

### Deployment (Kamal):
The project is configured for deployment using **Kamal**, which facilitates:
- Zero-downtime deployments.
- Automatic SSL termination.
- Rolling updates across Docker hosts.

## 6. Security Considerations
- **JWT Protection**: Tokens are stateless but revocable via a denylist.
- **CORS Configuration**: `rack-cors` limits API access to trusted domains.
- **Environment Safety**: Sensitive keys (Razorpay secrets, Database passwords) are managed via encrypted credentials and environment variables.
- **Role-Based Access Control (RBAC)**: Strict separation of concerns between regular users, sellers, and administrators.
