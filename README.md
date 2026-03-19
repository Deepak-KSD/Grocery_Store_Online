# Sri Alagunatchiyaman Stores - E-Commerce Platform

A complete full-stack grocery e-commerce application built with React, Node.js/Express, MongoDB, and modern web technologies.

## 🏪 Features

### User Features
- ✅ User registration and login with JWT authentication
- ✅ Browse products with search and filtering
- ✅ Add/remove items from shopping cart
- ✅ Place orders with delivery details
- ✅ Order tracking and history
- ✅ Product reviews and ratings

### Admin Features
- ✅ Secure admin dashboard
- ✅ Add, edit, and delete products
- ✅ Manage product inventory and expiry dates
- ✅ View and manage customer orders
- ✅ Update order status
- ✅ Dashboard analytics

### Security
- ✅ Password encryption with bcrypt
- ✅ JWT-based authentication
- ✅ Role-based access control
- ✅ Input validation and sanitization
- ✅ Secure API endpoints

## 📱 Tech Stack

### Frontend
- **React.js** - UI framework
- **Tailwind CSS** - Styling
- **React Router** - Navigation
- **Axios** - HTTP client
- **Lucide React** - Icons

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **bcryptjs** - Password hashing

### Deployment
- **Vercel** - Frontend hosting
- **Render/Railway** - Backend hosting
- **MongoDB Atlas** - Cloud database

## 📁 Project Structure

```
store N/
├── backend/
│   ├── models/
│   │   ├── User.js
│   │   ├── Product.js
│   │   └── Order.js
│   ├── routes/
│   │   ├── authRoutes.js
│   │   ├── productRoutes.js
│   │   └── orderRoutes.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── productController.js
│   │   └── orderController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   └── errorHandler.js
│   ├── config/
│   │   └── database.js
│   ├── server.js
│   ├── package.json
│   └── .env.example
│
├── frontend/
│   ├── src/
│   │   ├── pages/
│   │   │   ├── Home.js
│   │   │   ├── Login.js
│   │   │   ├── Register.js
│   │   │   ├── Cart.js
│   │   │   ├── Checkout.js
│   │   │   ├── Orders.js
│   │   │   └── Admin.js
│   │   ├── components/
│   │   │   ├── Navbar.js
│   │   │   ├── Footer.js
│   │   │   └── ProductCard.js
│   │   ├── context/
│   │   │   ├── AuthContext.js
│   │   │   └── CartContext.js
│   │   ├── utils/
│   │   │   └── api.js
│   │   ├── App.js
│   │   ├── index.js
│   │   └── index.css
│   ├── public/
│   │   └── index.html
│   ├── package.json
│   ├── tailwind.config.js
│   └── .env.example
│
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v14+)
- MongoDB (local or Atlas)
- Git

### Backend Setup

1. **Navigate to backend folder:**
   ```bash
   cd backend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file:**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables:**
   Edit `.env` and add:
   ```
   MONGODB_URI=mongodb://localhost:27017/grocery-store
   JWT_SECRET=your_super_secret_jwt_key
   PORT=5000
   NODE_ENV=development
   FRONTEND_URL=http://localhost:3000
   ```

5. **Start the backend server:**
   ```bash
   npm run dev      # Development mode (with nodemon)
   npm start        # Production mode
   ```

   ✅ Server will run on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend folder:**
   ```bash
   cd frontend
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

3. **Create `.env` file:**
   ```bash
   cp .env.example .env
   ```

4. **Configure environment variables:**
   Edit `.env` and add:
   ```
   REACT_APP_API_URL=http://localhost:5000/api
   ```

5. **Start the React app:**
   ```bash
   npm start
   ```

   ✅ App will open on `http://localhost:3000`

## 📚 API Documentation

### Authentication APIs

#### Register
```
POST /api/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

#### Login
```
POST /api/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

#### Get Current User
```
GET /api/auth/me
Authorization: Bearer {token}
```

### Product APIs

#### Get All Products
```
GET /api/products
Query params: ?search=tomato&category=Vegetables&sortBy=newest
```

#### Get Product by ID
```
GET /api/products/{id}
```

#### Add Product (Admin Only)
```
POST /api/products
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Tomato",
  "description": "Fresh red tomatoes",
  "price": 45,
  "category": "Vegetables",
  "image": "image_url",
  "stock": 100,
  "expiryDate": "2025-06-30",
  "unit": "kg"
}
```

#### Update Product (Admin Only)
```
PUT /api/products/{id}
Authorization: Bearer {token}
```

#### Delete Product (Admin Only)
```
DELETE /api/products/{id}
Authorization: Bearer {token}
```

### Order APIs

#### Create Order
```
POST /api/orders
Authorization: Bearer {token}
Content-Type: application/json

{
  "items": [
    {
      "productId": "product_id",
      "quantity": 2
    }
  ],
  "customerDetails": {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "9876543210",
    "address": "123 Main St",
    "city": "Chennai",
    "postalCode": "600001"
  },
  "paymentMethod": "COD"
}
```

#### Get My Orders
```
GET /api/orders
Authorization: Bearer {token}
```

#### Get Order Details
```
GET /api/orders/{id}
Authorization: Bearer {token}
```

#### Get All Orders (Admin)
```
GET /api/orders/admin/all
Authorization: Bearer {token}
```

#### Update Order Status (Admin)
```
PUT /api/orders/admin/{id}/status
Authorization: Bearer {token}
Content-Type: application/json

{
  "orderStatus": "Delivered"
}
```

#### Dashboard Stats (Admin)
```
GET /api/orders/admin/dashboard/stats
Authorization: Bearer {token}
```

## 🗄️ MongoDB Schema

### User Collection
```javascript
{
  _id: ObjectId,
  name: String,
  email: String,
  password: String (hashed),
  phone: String,
  address: String,
  city: String,
  postalCode: String,
  role: String, // 'customer' or 'admin'
  profileImage: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Product Collection
```javascript
{
  _id: ObjectId,
  name: String,
  description: String,
  price: Number,
  category: String,
  image: String,
  stock: Number,
  expiryDate: Date,
  unit: String, // 'kg', 'liter', 'piece', etc.
  rating: Number,
  reviews: [{
    userId: ObjectId,
    userName: String,
    rating: Number,
    comment: String,
    createdAt: Date
  }],
  createdBy: ObjectId (User),
  createdAt: Date,
  updatedAt: Date
}
```

### Order Collection
```javascript
{
  _id: ObjectId,
  userId: ObjectId (User),
  items: [{
    productId: ObjectId,
    productName: String,
    quantity: Number,
    price: Number,
    subtotal: Number
  }],
  totalAmount: Number,
  customerDetails: {
    name: String,
    email: String,
    phone: String,
    address: String,
    city: String,
    postalCode: String
  },
  orderStatus: String, // 'Pending', 'Packed', 'Shipped', 'Delivered'
  paymentStatus: String, // 'Pending', 'Completed', 'Failed'
  paymentMethod: String, // 'COD' or 'Online'
  deliveryDate: Date,
  notes: String,
  createdAt: Date,
  updatedAt: Date
}
```

## 🔐 Test Credentials

For testing admin features, you can register with an admin account by modifying the User creation in the backend, or contact the administrator.

Default admin role assignment (manual):
```bash
# In MongoDB directly or through admin panel
db.users.updateOne(
  { email: "admin@example.com" },
  { $set: { role: "admin" } }
)
```

## 📧 Environment Variables

### Backend (.env)
```
MONGODB_URI=mongodb://localhost:27017/grocery-store
JWT_SECRET=your_secure_jwt_secret_key
PORT=5000
NODE_ENV=development
FRONTEND_URL=http://localhost:3000
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:5000/api
```

## 🚢 Deployment Guide

See [DEPLOYMENT.md](./DEPLOYMENT.md) for detailed deployment instructions.

## 🐛 Troubleshooting

### MongoDB Connection Error
- Ensure MongoDB is running: `mongod`
- Check connection string in `.env`
- Verify MongoDB Atlas connection (if using cloud)

### Port Already in Use
```bash
# Backend (Windows)
netstat -ano | findstr :5000

# Kill process using port 5000
taskkill /PID <PID> /F
```

### CORS Error
- Check `FRONTEND_URL` in backend `.env`
- Verify frontend and backend URLs match in API calls
- Check browser console for detailed error

### Cart/Auth Data Lost
- Check if localStorage is enabled in browser
- Clear browser cache and try again
- Check browser DevTools → Application → Storage

## 📞 Support

For issues or questions:
1. Check the troubleshooting section above
2. Review API documentation
3. Check console for error messages
4. Contact development team

## 📄 License

MIT License - feel free to use this project for your needs.

## 🙏 Acknowledgments

- Built with ❤️ for Sri Alagunatchiyaman Stores
- Thanks to the open-source community

---

**Happy Shopping! 🛒**
