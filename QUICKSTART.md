# Quick Start Guide

Get the Sri Alagunatchiyaman Stores application running in 5 minutes!

## 🚀 Quick Start (Local Development)

### 1. Clone or Extract the Project
```bash
cd store N
```

### 2. Backend Setup (Terminal 1)
```bash
cd backend
npm install
cp .env.example .env

# Make sure mongod is running in background
# Then start the server:
npm run dev
```

Expected output:
```
✓ MongoDB connected successfully
🚀 Server started successfully
📍 Server is running on http://localhost:5000
```

### 3. Frontend Setup (Terminal 2)
```bash
cd frontend
npm install
cp .env.example .env
npm start
```

App automatically opens at `http://localhost:3000`

## 📝 First Time Setup

### Create Test Data

1. **Register an Admin User:**
   - Go to http://localhost:3000/register
   - Create account with email: `admin@store.com`
   - Password: `admin123`

2. **Make User Admin (Backend):**
   - Open MongoDB compass or use terminal
   - Connect to `mongodb://localhost:27017/grocery-store`
   - Go to `users` collection
   - Find the admin@store.com user
   - Change `role` from `"customer"` to `"admin"`

3. **Add Products (Admin Panel):**
   - Go to http://localhost:3000/admin
   - Click "Products" tab
   - Click "Add New Product"
   - Fill in details:
     ```
     Name: Tomato
     Price: 45
     Category: Vegetables
     Stock: 50
     Expiry Date: 2025-12-31
     Description: Fresh red tomatoes
     Image URL: https://via.placeholder.com/300x200?text=Tomato
     ```
   - Click "Add Product"

4. **Test Shopping:**
   - Register a customer: `customer@test.com`
   - Browse products
   - Add items to cart
   - Click "Proceed to Checkout"
   - Place order

## 🧪 Test Credentials

**Admin Account:**
- Email: `admin@store.com`
- Password: `admin123`
- Role: Admin (set manually)

**Customer Account:**
- Email: `customer@test.com`
- Password: `test123`
- Role: Customer (automatic)

## 📱 Main URLs

| Page | URL |
|------|-----|
| Home | http://localhost:3000 |
| Products | http://localhost:3000 |
| Login | http://localhost:3000/login |
| Register | http://localhost:3000/register |
| Cart | http://localhost:3000/cart |
| Checkout | http://localhost:3000/checkout |
| Orders | http://localhost:3000/orders |
| Admin Dashboard | http://localhost:3000/admin |

## 🔧 API Endpoints (Backend)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/health` | GET | Health check |
| `/api/auth/register` | POST | Register user |
| `/api/auth/login` | POST | Login user |
| `/api/auth/me` | GET | Get current user |
| `/api/products` | GET | Get all products |
| `/api/products/:id` | GET | Get product by ID |
| `/api/products` | POST | Add product (Admin) |
| `/api/products/:id` | PUT | Update product (Admin) |
| `/api/products/:id` | DELETE | Delete product (Admin) |
| `/api/orders` | POST | Create order |
| `/api/orders` | GET | Get user orders |
| `/api/orders/:id` | GET | Get order details |
| `/api/orders/admin/all` | GET | Get all orders (Admin) |
| `/api/orders/admin/:id/status` | PUT | Update order status (Admin) |

## 📊 Database Collections

### Users
```javascript
{
  name: "John Doe",
  email: "john@example.com",
  password: "hashed", // bcrypt
  role: "customer", // or "admin"
  phone: "9876543210",
  address: "123 Main St",
  city: "Chennai",
  postalCode: "600001"
}
```

### Products
```javascript
{
  name: "Tomato",
  description: "Fresh red tomatoes",
  price: 45,
  category: "Vegetables",
  image: "url",
  stock: 50,
  expiryDate: "2025-12-31T00:00:00Z",
  unit: "kg",
  rating: 0,
  reviews: []
}
```

### Orders
```javascript
{
  userId: ObjectId,
  items: [{
    productId: ObjectId,
    productName: "Tomato",
    quantity: 2,
    price: 45,
    subtotal: 90
  }],
  totalAmount: 90,
  customerDetails: {
    name: "John Doe",
    email: "john@example.com",
    phone: "9876543210",
    address: "123 Main St",
    city: "Chennai",
    postalCode: "600001"
  },
  orderStatus: "Pending", // Packed, Shipped, Delivered
  paymentMethod: "COD",
  paymentStatus: "Pending"
}
```

## 🐛 Common Issues & Solutions

### Issue: MongoDB connection failed
```
Problem: "Error connecting to MongoDB"
Solution:
1. Make sure mongod is running: mongod
2. Check MONGODB_URI in .env
3. Try: mongodb://localhost:27017/grocery-store
```

### Issue: Port 3000 already in use
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# macOS/Linux
lsof -i :3000
kill -9 <PID>
```

### Issue: Port 5000 already in use
```bash
# Change PORT in backend .env to 5001 or 5002
PORT=5001

# Then update frontend .env
REACT_APP_API_URL=http://localhost:5001/api
```

### Issue: npm install failing
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules
rm -rf node_modules package-lock.json

# Reinstall
npm install
```

### Issue: "Cannot find module"
```bash
# In the folder where it's failing
npm install

# Or globally
npm install -g webpack webpack-cli
```

## 📋 Features Checklist

- [ ] Register/Login working
- [ ] Products displaying from database
- [ ] Search and filter working
- [ ] Add to cart working
- [ ] Cart calculations correct
- [ ] Checkout form accepts input
- [ ] Orders saved to database
- [ ] Admin can add products
- [ ] Admin can edit products
- [ ] Admin can delete products
- [ ] Admin can see all orders
- [ ] Admin can update order status
- [ ] Dashboard stats showing

## 🚀 Next Steps

1. **Customize Store:**
   - Update store name in Navbar.js
   - Add your logo
   - Customize colors in tailwind.config.js

2. **Add More Products:**
   - Use admin panel to add products
   - Add product images
   - Set realistic prices and expiry dates

3. **Configure Email:**
   - Set up Gmail for order notifications
   - Add .env variables for EMAIL_SERVICE, EMAIL_USER, EMAIL_PASSWORD

4. **Deploy:**
   - See DEPLOYMENT.md for production deployment
   - Set up MongoDB Atlas
   - Deploy backend to Render/Railway
   - Deploy frontend to Vercel

## 💡 Tips

- Use MongoDB Compass (GUI) to view database
- Test APIs with Postman or Thunder Client
- Use browser DevTools for frontend debugging
- Check console.log statements in browser console
- Use Nodemon (already installed) for auto-reload on backend changes

## 📞 Need Help?

1. Check README.md for detailed documentation
2. Check DEPLOYMENT.md for deployment help
3. Review console output for error messages
4. Check browser DevTools Network tab for API issues
5. Review code comments in the files

---

**Ready to build something great? Let's go! 🎉**
