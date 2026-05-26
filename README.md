# Cosmic Commerce 🚀

Cosmic Commerce is a premium, high-performance Multi-Vendor Marketplace platform. Built with a robust **Ruby on Rails 8** API and a dynamic **AngularJS** frontend, it offers a seamless shopping experience for customers and a powerful management suite for sellers and administrators.

## 🌟 Key Features

- **Multi-Vendor Ecosystem**: Separate dashboards for Sellers to manage products and orders.
- **Dynamic Storefront**: Responsive product browsing, advanced filtering, and real-time cart management.
- **Secure Authentication**: JWT-based authentication using Devise for secure cross-origin communication.
- **Payment Integration**: Seamless checkout experience with Razorpay integration.
- **Administrative Control**: Comprehensive admin panel for managing sellers, categories, and system-wide reviews.
- **Modern Infrastructure**: Fully containerized with Docker and ready for deployment using Kamal.

## 🛠 Tech Stack

### Backend (marketplace_api)
- **Framework**: Ruby on Rails 8.1.2 (API mode)
- **Database**: PostgreSQL 15
- **Authentication**: Devise + JWT
- **Authorization**: CanCanCan
- **Background Jobs**: Solid Queue
- **Caching**: Solid Cache
- **Payments**: Razorpay API
- **State Machine**: AASM (for Order status)

### Frontend (marketplace_frontend)
- **Framework**: AngularJS 1.8.2
- **Styling**: Bootstrap 5, Custom Vanilla CSS
- **Interactions**: Vanilla Tilt.js (for 3D effects), CSS Animations
- **Communication**: RESTful API integration with JWT Interceptor

### Infrastructure
- **Containerization**: Docker & Docker Compose
- **Deployment**: Kamal
- **Proxy/Cache**: Thruster

## 🚀 Getting Started

### Prerequisites
- Docker and Docker Compose installed on your machine.

### Local Development Setup

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd main-angular-rails-project
    ```

2.  **Environment Configuration**:
    Create a `.env` file in the root directory. You can use `.env.example` as a template or use the following:
    ```env
    POSTGRES_USER=your_db_user
    POSTGRES_PASSWORD=your_db_password
    POSTGRES_DB=marketplace_development
    DATABASE_HOST=db
    DATABASE_USERNAME=your_db_user
    DATABASE_PASSWORD=your_db_password
    RAILS_ENV=development
    ```

3.  **Build and Start the containers**:
    ```bash
    docker-compose up --build
    ```

4.  **Initialize the Database**:
    In a new terminal window, run:
    ```bash
    docker-compose exec backend rails db:prepare
    ```

5.  **Access the Application**:
    - **Frontend**: [http://localhost:4200](http://localhost:4200)
    - **Backend API**: [http://localhost:3000](http://localhost:3000)

## 📁 Project Structure

```text
.
├── marketplace_api/        # Rails 8 API backend
│   ├── app/                # Models, Controllers, Services
│   ├── config/             # Routes, Initializers, Database config
│   └── Dockerfile.dev      # Development Docker configuration
├── marketplace_frontend/   # AngularJS frontend
│   ├── js/                 # Controllers, Services, Directives
│   ├── views/              # HTML Templates
│   ├── css/                # Modular Stylesheets
│   └── Dockerfile          # Frontend Nginx configuration
├── docker-compose.yml      # Orchestration for DB, API, and Frontend
└── architecture.md         # Detailed system design documentation
```

## 📜 License
This project is licensed under the MIT License - see the LICENSE file for details (or replace with your preferred license).
