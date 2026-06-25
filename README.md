# MultiMart – Multi-Vendor E-Commerce Marketplace

MultiMart is a robust, production-ready, full-stack multi-vendor e-commerce platform designed for modern marketplaces. It supports a three-tier persona ecosystem: **Customers (Buyers)**, **Vendors (Sellers)**, and **Administrators (Superusers)**. The application features a real-time WebSocket notification engine, transactional email notifications (simulated or SMTP dispatch), persistent client-side state, search queries logging, and a rich dynamic product listing.

---

## 📂 Project Directory Structure

Below is the standard distribution structure of the MultiMart project, designed for clear separation of concerns, scalability, and ease of deployment.

```text
multimart/
├── frontend/                     # React + Vite client application codebase
│   ├── src/                      # Component views, types, and logic hooks
│   ├── index.html                # Client main entrance
│   └── package.json              # Frontend library specifications
│
├── backend/                      # Java + Spring Boot server application
│   ├── src/main/java/com/mart/   # Java source codes (Controllers, Services, Entities, Configs)
│   ├── src/main/resources/       # application.properties & Thymeleaf templates
│   └── pom.xml                   # Maven dependencies & build configuration
│
├── database/                     # MySQL Relational Database Layer
│   ├── schema.sql                # DDL Database Schema & Constraints
│   └── seeds.sql                 # Initial database seeding scripts
│
├── docs/                         # Submission documentation and presentation materials
│   ├── Mini_Project_Report.pdf   # Academic/technical evaluation report
│   ├── PPT.pdf                   # Slide deck for project defense
│   └── Screenshots/              # Visual interface capture portfolio
│
├── README.md                     # Central project roadmap and manual (this file)
└── .gitignore                    # Environment filter declarations
```

---

## 🛡️ Core Features by Persona

### 👨‍💼 1. Customer (Buyer) Portal
- **Instant Search Engine**: Intelligent keyword indexing with persistent "Recent Searches" history using browser memory storage.
- **Advanced Filtering**: Live product filtering by Category, Price Range, and Seller Outlets.
- **Flexible Cart**: Custom variant selection (Size & Color), real-time price totals calculation, and seamless checkout flow.
- **Product Reviews**: Submit star ratings (1-5) and written feedback for completed orders.
- **Real-Time Order Tracking**: Order history tracker showing progress statuses (Placed, Confirmed, Shipped, Delivered).

### 🏪 2. Vendor (Seller) Dashboard
- **Self-Onboarding Form**: Request store approval directly from administrators.
- **Product Inventory Management**: Add, update, or remove product cards with description, inventory count, and pricing.
- **Real-Time Order Processing**: Instant notifications when customers buy products, and custom status controls (Confirm, Ship, Deliver).
- **Vendor Analytics Panel**: Track aggregate revenue, total product counts, and recent store activity charts.

### 🛡️ 3. Administrator Console
- **System Metrics Overview**: Live visual counters of total registered users, approved stores, combined marketplace GMV, and total item inventory.
- **Merchant Approval Pipeline**: Review pending vendor requests and change merchant status ("Approved" or "Rejected") with instant real-time WebSocket alerts.
- **Marketplace Supervision**: Absolute control over platform safety and store activations.

---

## ⚡ Tech Stack

- **Frontend Client**: React 18, TypeScript, Tailwind CSS, Lucide Icons, Framer Motion (via `motion/react`) / HTML5, CSS3, JavaScript, Bootstrap
- **Backend Framework**: Java 17, Spring Boot 3.x, Spring Web MVC
- **Security & Authorization**: Spring Security, JWT (JSON Web Tokens)
- **Persistence Layer**: MySQL 8.0, Spring Data JPA, Hibernate ORM
- **E-mail Dispatch**: Java Mail Sender (SMTP) with Thymeleaf templates
- **Build & DevOps**: Maven, Git & GitHub
- **Dev Tooling**: IntelliJ IDEA / VS Code, npm, Vite

---

## 🚀 Installation & Launch Manual

### Prerequisites
- **Java JDK 17** or higher
- **Node.js** (v18 or higher) & npm (v9 or higher)
- **MySQL Server 8.0**
- **Maven** (integrated or standalone)

### Step 1: Clone and Version Control (Git & GitHub)
```bash
git clone https://github.com/yourusername/multimart.5.git
cd multimart.5
```

### Step 2: Database Configuration (MySQL)
1. Log in to your MySQL terminal or workbench:
   ```sql
   CREATE DATABASE multimart_db;
   ```
2. Import schema and seed files found in `/database/schema.sql` and `/database/seeds.sql`.

### Step 3: Configure Spring Boot Backend (`backend/src/main/resources/application.properties`)
```properties
# MySQL Connection
spring.datasource.url=jdbc:mysql://localhost:3306/multimart_db?useSSL=false&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=your_mysql_password
spring.jpa.hibernate.ddl-auto=update

# JWT Secret Key
jwt.secret=9a4f2c8d3b7a5e1f6c8d9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0d

# Java SMTP Mail Configuration
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email@gmail.com
spring.mail.password=your_app_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

### Step 4: Run Spring Boot Backend
```bash
cd backend
./mvnw spring-boot:run
```
The server will boot on `http://localhost:8080`.

### Step 5: Run React Frontend Client
```bash
cd ../frontend
npm install
npm run dev
```
The client will start on `http://localhost:3000` (proxying API requests to `:8080`).

---

## 📜 Authors & Acknowledgments
Created as a robust full-stack software engineering project showcasing Java Spring Boot enterprise design patterns, secure JWT authorization, Spring Security filters, relational MySQL schemas, and SMTP notification streams.
