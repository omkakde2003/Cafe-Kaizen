# Cafe Kaizen - Modern Restaurant Management System

[![Next.js](https://img.shields.io/badge/Next.js-14.0.0-black?logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.2.0-blue?logo=react)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.2.0-blue?logo=typescript)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-Express-green?logo=node.js)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/MongoDB-8.0.3-green?logo=mongodb)](https://www.mongodb.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.3.0-38B2AC?logo=tailwind-css)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## 🍽️ Overview

Cafe Kaizen is a comprehensive, full-stack restaurant management system designed to streamline operations for modern cafes and restaurants. The platform features a beautiful, responsive frontend built with Next.js and TypeScript, paired with a robust Node.js/Express backend API connected to MongoDB.

![Cafe Kaizen Screenshot](Screenshot%202025-07-31%20014139.png)

## ✨ Key Features

### Customer Experience
- **Intuitive Menu Browsing** with category filtering and search
- **Seamless Ordering System** with real-time cart management
- **Customer Accounts** with order history and saved preferences
- **Responsive Design** that works beautifully on all devices

### Admin Dashboard
- **Comprehensive Analytics** for sales, popular items, and peak hours
- **Order Management** with status tracking and history
- **Menu Management** for easy updates to items and categories
- **User Management** with role-based access control

### Technical Features
- **JWT Authentication** for secure access control
- **Role-Based Permissions** (Admin, Manager, Staff)
- **RESTful API** with comprehensive endpoints
- **Real-Time Updates** for orders and inventory
- **Optimized Performance** with database indexing and caching
- **Responsive UI** built with Tailwind CSS and Framer Motion

## 🛠️ Technology Stack

### Frontend
- **Next.js 14** - React framework with server-side rendering
- **TypeScript** - For type safety and better developer experience
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - For smooth animations and transitions
- **React Hot Toast** - For elegant notifications

### Backend
- **Node.js** - JavaScript runtime
- **Express** - Web framework for Node.js
- **MongoDB** - NoSQL database
- **Mongoose** - MongoDB object modeling
- **JWT** - For secure authentication
- **bcryptjs** - For password hashing
- **Express Validator** - For input validation

### DevOps & Tools
- **Jest** - For testing
- **MongoDB Memory Server** - For database testing
- **Nodemon** - For development auto-reload
- **ESLint** - For code quality

## 📋 Project Structure

```
cafe/
├── app/                          # Frontend (Next.js)
│   ├── admin/                    # Admin dashboard
│   ├── customer/                 # Customer ordering page
│   ├── components/               # Reusable UI components
│   ├── services/                 # API service layer
│   └── types/                    # TypeScript definitions
├── backend/                      # Backend API (Node.js)
│   ├── config/                   # Database configuration
│   ├── middleware/               # Express middleware
│   ├── models/                   # MongoDB models
│   ├── routes/                   # API routes
│   └── utils/                    # Utility functions
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/cafe-kaizen.git
   cd cafe-kaizen
   ```

2. **Install dependencies**
   ```bash
   # Install frontend dependencies
   npm install
   
   # Install backend dependencies
   cd backend
   npm install
   cd ..
   ```

3. **Set up environment variables**
   ```bash
   # Copy backend environment file
   cp backend/config.env.example backend/config.env
   # Edit backend/config.env with your settings
   ```

4. **Start the development servers**
   ```bash
   # Start backend server
   cd backend
   npm run dev
   
   # In a new terminal, start frontend server
   npm run dev
   ```

5. **Access the application**
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## 🔐 User Roles

- **Admin**: Full access to all features and management capabilities
- **Manager**: Can manage menu, orders, and view reports
- **Staff**: Can handle orders and limited customer data
- **Customer**: Can browse menu, place orders, and manage profile

## 📊 API Endpoints

Detailed API documentation is available in the [backend README](backend/README.md).

Key endpoints include:
- Authentication: `/api/auth/*`
- Menu Management: `/api/menu/*`
- Order Processing: `/api/orders/*`
- Customer Management: `/api/customers/*`
- Admin Dashboard: `/api/admin/*`

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **Next.js** for the amazing React framework
- **Tailwind CSS** for the utility-first CSS framework
- **Framer Motion** for smooth animations
- **Express.js** for the robust backend framework
- **MongoDB** for the flexible database
- **Mongoose** for elegant MongoDB object modeling

---

**Cafe Kaizen** - Elevating the restaurant experience through modern technology! 🍽️✨