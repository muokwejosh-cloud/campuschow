# CampusChow 🍔

### Good Food. Less Queue.

CampusChow is a multi-vendor campus food ordering and queue management system designed to make food ordering easier for students and improve order management for campus food vendors.

The platform allows students to explore available food vendors, browse menus, place orders, and monitor their order status. It also provides vendors with an interface for managing incoming orders and updating their preparation status.

**Project Status:** In Development  
**Project Type:** Academic / Portfolio Project

---

## 📌 Project Overview

Students on university campuses often experience long queues when purchasing food. CampusChow aims to reduce this problem by providing a digital platform where students can order food before arriving at a vendor's location.

The system connects students and food vendors through a central ordering platform, helping improve convenience, communication, and order management.

## ✨ Features

### Student Features
- Browse available food vendors.
- View available food items and prices.
- Add food items to a shopping cart.
- Review orders before checkout.
- Place food orders.
- Track order status.
- View order information.

### Vendor Features
- Access a vendor dashboard prototype.
- View incoming orders.
- Update order preparation status.

### System Features
- REST API integration.
- MongoDB database persistence.
- Real-time communication using Socket.IO.
- Order status management.
- Nigerian Naira (₦) currency formatting.

*Note: Features are being expanded. Authentication, production-ready vendor access control, and additional functionality are planned improvements.*

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| React.js | Frontend development |
| Tailwind CSS | User interface styling |
| Node.js | Backend runtime |
| Express.js | Backend API |
| MongoDB | Database |
| Mongoose | MongoDB object modelling |
| Socket.IO | Real-time communication |
| Git & GitHub | Version control |

## 🏗️ System Architecture

CampusChow uses a three-tier client-server architecture.

1. **Presentation Tier:** React.js and Tailwind CSS.
2. **Application Tier:** Node.js, Express.js and Socket.IO.
3. **Data Tier:** MongoDB with Mongoose ODM.

The frontend communicates with the backend through HTTP REST APIs and WebSockets, while the backend interacts with MongoDB through Mongoose.

## 📂 Project Structure

```text
CampusChow/
│
├── .github/
│
├── backend/
│
├── frontend/
│
├── .gitignore
│
└── README.md
```

*The structure above highlights the main project files; additional folders and files may exist.*

## ⚙️ Installation and Setup

### Prerequisites

Before running CampusChow, ensure you have:

- Node.js installed.
- npm installed.
- A MongoDB database (MongoDB Atlas or local MongoDB).
- Git installed.

### 1. Clone the repository

```bash
git clone (https://github.com/muokwejosh-cloud)
```

### 2. Enter the project directory

```bash
cd CampusChow
```

### 3. Install dependencies

```bash
npm install
npm run install:all
```

### 4. Configure environment variables

Create a `.env` file inside the `server` directory.

Use the following configuration as a guide:

```env
PORT=5000
CLIENT_ORIGIN=http://localhost:5173
MONGODB_URI=your_mongodb_connection_string
```

Replace the MongoDB connection string with your own database connection string.

**Important:** Never upload your actual `.env` file, database credentials, or secret keys to GitHub.

### 5. Seed the database

If the project database needs demo data, run the seed script using the command configured in the server's `package.json`.

### 6. Start the application

Start the backend and frontend using the development scripts configured in their respective `package.json` files.

The development addresses are:

- Frontend: `http://localhost:5173`
- Backend: `http://localhost:5000`

## 🧪 Testing

The project has undergone local functional testing, including:

- Backend health-check verification.
- Vendor and menu retrieval.
- Order placement.
- MongoDB order persistence.
- Order information and total-price verification.
- Order status tracking.

Further testing and improvements are ongoing.

## 🚀 Future Improvements

Planned improvements include:

- Student registration and login.
- Secure vendor authentication and role-based access control.
- Improved vendor dashboard.
- Online payment gateway integration.
- Order notifications.
- Improved order queue management.
- Responsive design improvements.
- Deployment and production configuration.

Suggested screenshots:
- Homepage / Vendor Discovery
- Food Menu
- Shopping Cart
- Checkout
- Order Tracking
- Vendor Dashboard

## Developer

**Muokwe-Kenneth Joshua**
