# Cafe Kaizen - Complete Restaurant Management System

A modern, full-stack restaurant management system with a beautiful frontend and robust backend API.

## 🍽️ Features

### Frontend (Next.js + TypeScript)
- **Modern UI/UX** with Tailwind CSS and Framer Motion
- **Responsive Design** for all devices
- **Real-time Menu** with category filtering
- **Shopping Cart** with quantity management
- **Order Checkout** with customer information
- **Beautiful Animations** and transitions
- **TypeScript** for type safety

### Backend (Node.js + Express + MongoDB)
- **RESTful API** with comprehensive endpoints
- **JWT Authentication** for secure access
- **Role-based Access Control** (Admin, Manager, Staff)
- **MongoDB Database** with Mongoose ODM
- **Input Validation** and error handling
- **Rate Limiting** and security middleware
- **File Upload** support
- **Real-time Statistics** and reporting

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (v4.4 or higher)
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd cafe
   ```

2. **Install frontend dependencies**
   ```bash
   npm install
   ```

3. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   cd ..
   ```

4. **Set up environment variables**
   ```bash
   # Copy backend environment file
   cp backend/config.env.example backend/config.env
   # Edit backend/config.env with your settings
   ```

5. **Start MongoDB**
   ```bash
   # Make sure MongoDB is running on your system
   mongod
   ```

6. **Seed the database (optional)**
   ```bash
   cd backend
   node utils/seeder.js
   cd ..
   ```

7. **Start both servers**
   ```bash
   # Option 1: Use the batch script (Windows)
   start-servers.bat
   
   # Option 2: Start manually
   # Terminal 1 - Backend
   cd backend
   npm run dev
   
   # Terminal 2 - Frontend
   npm run dev
   ```

## 📁 Project Structure

```
cafe/
├── app/                          # Frontend (Next.js)
│   ├── admin/                    # Admin dashboard
│   ├── customer/                 # Customer ordering page
│   ├── data/                     # Static data files
│   ├── services/                 # API service layer
│   ├── types/                    # TypeScript type definitions
│   ├── globals.css               # Global styles
│   ├── layout.tsx                # Root layout
│   └── page.tsx                  # Home page
├── backend/                      # Backend API (Node.js)
│   ├── config/                   # Database configuration
│   ├── middleware/               # Express middleware
│   ├── models/                   # MongoDB models
│   ├── routes/                   # API routes
│   ├── utils/                    # Utility functions
│   ├── config.env                # Environment variables
│   ├── package.json              # Backend dependencies
│   ├── server.js                 # Main server file
│   └── README.md                 # Backend documentation
├── public/                       # Static assets
├── package.json                  # Frontend dependencies
├── tailwind.config.js            # Tailwind configuration
├── tsconfig.json                 # TypeScript configuration
└── README.md                     # This file
```

## 🔧 Configuration

### Backend Environment Variables

Create `backend/config.env`:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database Configuration
MONGODB_URI=mongodb://localhost:27017/cafe_kaizen

# JWT Configuration
JWT_SECRET=your_jwt_secret_key
JWT_EXPIRE=24h

# Email Configuration (optional)
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your-email@gmail.com
EMAIL_PASS=your-app-password

# File Upload
MAX_FILE_SIZE=5242880
UPLOAD_PATH=./uploads

# Rate Limiting
RATE_LIMIT_WINDOW_MS=900000
RATE_LIMIT_MAX_REQUESTS=100
```

## 📚 API Documentation

### Authentication
- `POST /api/auth/admin/login` - Admin login
- `POST /api/auth/customer/login` - Customer login
- `POST /api/auth/customer/register` - Customer registration
- `GET /api/auth/me` - Get current user

### Menu Items
- `GET /api/menu` - Get all menu items
- `GET /api/menu/:id` - Get single menu item
- `POST /api/menu` - Create menu item (Admin/Manager)
- `PUT /api/menu/:id` - Update menu item (Admin/Manager)
- `DELETE /api/menu/:id` - Delete menu item (Admin)
- `GET /api/menu/categories` - Get menu categories

### Orders
- `GET /api/orders` - Get all orders (Admin/Staff)
- `GET /api/orders/:id` - Get single order
- `POST /api/orders` - Create new order
- `PUT /api/orders/:id/status` - Update order status (Admin/Staff)
- `GET /api/orders/stats` - Get order statistics (Admin)

### Customers
- `GET /api/customers` - Get all customers (Admin/Staff)
- `GET /api/customers/:id` - Get single customer
- `POST /api/customers` - Create customer
- `PUT /api/customers/:id` - Update customer
- `DELETE /api/customers/:id` - Delete customer (Admin)

### Admin Management
- `GET /api/admin` - Get all admins (Admin)
- `GET /api/admin/:id` - Get single admin (Admin)
- `POST /api/admin` - Create admin (Admin)
- `PUT /api/admin/:id` - Update admin (Admin)
- `DELETE /api/admin/:id` - Delete admin (Admin)
- `GET /api/admin/dashboard` - Get dashboard stats (Admin/Manager)

## 🍽️ Menu Categories

The system includes a comprehensive menu with the following categories:

- **Kimbap/Sushi (Veg & Non-Veg)** - Korean rice rolls
- **Onigiri (Veg & Non-Veg)** - Japanese rice balls
- **Wontons** - Chinese dumplings
- **Ramyun (Veg & Non-Veg)** - Korean instant noodles
- **Ramyun Toppings** - Additional toppings
- **Burgers (Veg & Non-Veg)** - Various burger options
- **Sandwiches (Veg & Non-Veg)** - Club sandwiches and more
- **Wraps** - Tortilla wraps
- **French Fries** - Different fry varieties
- **Chicken Nuggets** - Crispy nuggets
- **Mocktails** - Non-alcoholic beverages
- **Milkshakes** - Creamy shakes
- **Ice Tea** - Refreshing iced teas
- **Beverages** - Hot and cold drinks

## 👥 User Roles

### Admin
- Full access to all features
- Can manage other admins
- Can view all reports and statistics
- Can manage menu items

### Manager
- Can manage menu items
- Can manage orders
- Can view reports
- Cannot manage other admins

### Staff
- Can view and update orders
- Limited access to customer data
- Cannot manage menu or admins

### Customer
- Can browse menu
- Can place orders
- Can view order history
- Can manage profile

## 🚀 Deployment

### Frontend Deployment (Vercel)

1. **Connect to Vercel**
   ```bash
   npm install -g vercel
   vercel login
   ```

2. **Deploy**
   ```bash
   vercel --prod
   ```

### Backend Deployment (Heroku)

1. **Create Heroku app**
   ```bash
   heroku create cafe-kaizen-backend
   ```

2. **Set environment variables**
   ```bash
   heroku config:set NODE_ENV=production
   heroku config:set MONGODB_URI=your_mongodb_uri
   heroku config:set JWT_SECRET=your_jwt_secret
   ```

3. **Deploy**
   ```bash
   git subtree push --prefix backend heroku main
   ```

### Docker Deployment

```dockerfile
# Frontend Dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

```dockerfile
# Backend Dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

## 🧪 Testing

### Frontend Testing
```bash
npm test
```

### Backend Testing
```bash
cd backend
npm test
```

## 📊 Database Schema

### MenuItem
- Menu item details with categories
- Pricing and availability
- Dietary information (vegetarian, spicy)
- Preparation time and images

### Customer
- Customer information and preferences
- Loyalty points and order history
- Delivery addresses and instructions

### Order
- Order details with items and quantities
- Status tracking and history
- Payment information
- Delivery details

### Admin
- Admin user accounts
- Role-based permissions
- Authentication and authorization

## 🔒 Security Features

- **Helmet.js** for security headers
- **Rate limiting** to prevent abuse
- **Input validation** with express-validator
- **CORS** configuration
- **Password hashing** with bcrypt
- **JWT token** authentication
- **Role-based access control**

## 📈 Performance

- **Database indexing** for faster queries
- **Compression** middleware
- **Pagination** for large datasets
- **Aggregation** for statistics
- **Image optimization** for menu items
- **Lazy loading** for better UX

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🆘 Support

For support, email support@cafekaizen.com or create an issue in the repository.

## 🙏 Acknowledgments

- **Next.js** for the amazing React framework
- **Tailwind CSS** for the utility-first CSS framework
- **Framer Motion** for smooth animations
- **Express.js** for the robust backend framework
- **MongoDB** for the flexible database
- **Mongoose** for elegant MongoDB object modeling

---

**Cafe Kaizen** - Powering the future of restaurant management! 🍽️✨ 