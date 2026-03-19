# Sri Alagunatchiyaman Stores - Admin Panel & Order Notification System

## 📋 Project Overview

A production-ready **Secure Admin Panel** and **Order Notification System** for a grocery e-commerce website built with Node.js, Express, MongoDB, and JWT authentication.

**Key Features:**
- 🔐 Secure Admin Authentication with JWT & bcrypt
- 📦 Complete Product Management (CRUD operations)
- 📋 Advanced Order Management System
- 🔔 Real-time Order Notifications (Email & WhatsApp)
- 📊 Admin Dashboard with Statistics
- 🛡️ Role-based Access Control
- 📈 Revenue & Category Analytics

---

## 🏗️ Architecture & Database Schema

### 1. **User Schema** (User.js)
```javascript
{
  name: String (required),
  email: String (required, unique),
  password: String (hashed with bcrypt),
  phone: String,
  address: String,
  city: String,
  postalCode: String,
  role: String (enum: ['customer', 'admin']),
  profileImage: String,
  timestamps: true
}
```

### 2. **Product Schema** (Product.js)
```javascript
{
  name: String (required),
  description: String (required),
  price: Number (required, non-negative),
  category: String (required, enum: categories),
  image: String (Cloudinary URL),
  stock: Number (default: 0),
  expiryDate: Date (required, future date),
  unit: String (enum: ['kg', 'liter', 'piece', 'dozen', 'grams', 'ml']),
  rating: Number (0-5),
  reviews: Array,
  createdBy: ObjectId (ref: 'User'),
  timestamps: true
}
```

### 3. **Order Schema** (Order.js)
```javascript
{
  userId: ObjectId (ref: 'User', required),
  items: [{
    productId: ObjectId,
    productName: String,
    quantity: Number,
    price: Number,
    subtotal: Number
  }],
  totalAmount: Number (required),
  customerDetails: {
    name: String,
    email: String,
    phone: String,
    address: String,
    city: String,
    postalCode: String
  },
  orderStatus: String (enum: ['Pending', 'Packed', 'Shipped', 'Delivered', 'Cancelled']),
  paymentStatus: String (enum: ['Pending', 'Completed', 'Failed']),
  paymentMethod: String (enum: ['COD', 'Online']),
  deliveryDate: Date,
  notes: String,
  timestamps: true
}
```

---

## 🔐 Security Implementation

### 1. **Password Security**
```javascript
// Bcrypt hashing (User.js)
userSchema.pre('save', async function (next) {
  if (!this.isModified('password')) next();
  const salt = await bcrypt.genSalt(10);
  this.password = await bcrypt.hash(this.password, salt);
});

userSchema.methods.matchPassword = async function (enteredPassword) {
  return await bcrypt.compare(enteredPassword, this.password);
};
```

### 2. **JWT Authentication** (middleware/auth.js)
```javascript
const protect = async (req, res, next) => {
  // Extract JWT from Authorization header
  let token = req.headers.authorization?.split(' ')[1];
  
  if (!token) {
    return res.status(401).json({ success: false, message: 'Not authorized' });
  }
  
  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    next();
  } catch (error) {
    return res.status(401).json({ success: false, message: 'Invalid token' });
  }
};

// Role-based authorization
const authorize = (...roles) => {
  return (req, res, next) => {
    if (!roles.includes(req.user.role)) {
      return res.status(403).json({ 
        success: false, 
        message: `User role '${req.user.role}' is not authorized` 
      });
    }
    next();
  };
};
```

### 3. **Environment Variables**
- All secrets stored in `.env` file (never committed to version control)
- Use strong, unique JWT_SECRET
- Separate credentials for different environments

---

## 📡 API Endpoints

### Authentication Endpoints
```
POST   /api/auth/register          - Register new user
POST   /api/auth/login              - Login user
POST   /api/auth/logout             - Logout user
GET    /api/auth/me                 - Get current user
PUT    /api/auth/update-profile     - Update user profile
```

### Product Endpoints (Public)
```
GET    /api/products                - Get all products
GET    /api/products/:id            - Get product by ID
GET    /api/products/category/:cat  - Get products by category
```

### Product Endpoints (Admin Only)
```
POST   /api/admin/products          - Create product (admin)
GET    /api/admin/products          - Get all products with admin filter
PUT    /api/admin/products/:id      - Edit product (admin)
DELETE /api/admin/products/:id      - Delete product (admin)
```

### Order Endpoints (Customer)
```
POST   /api/orders                  - Create new order + trigger notifications
GET    /api/orders                  - Get customer's orders
GET    /api/orders/:id              - Get order by ID
```

### Order Endpoints (Admin)
```
GET    /api/admin/orders            - Get all orders
GET    /api/admin/orders/:id        - Get order details
PUT    /api/admin/orders/:id/status - Update order status + send notifications
```

### Admin Dashboard Endpoints
```
GET    /api/admin/dashboard         - Dashboard statistics
GET    /api/admin/customers         - Get all customers
GET    /api/admin/stats/revenue     - Revenue statistics
GET    /api/admin/stats/categories  - Category sales statistics
POST   /api/admin/users/create-admin - Create new admin user
```

---

## 🔔 Notification System

### Email Notifications (Nodemailer)

**Order Confirmation Email to Customer:**
- Order details, items, and total
- Delivery address
- Expected delivery timeline

**Admin Order Notification Email:**
- Customer information
- Order details and items
- Link to admin panel

**Order Status Update Email:**
- New status with emoji indicator
- Previous status comparison
- Status-specific messages

### WhatsApp Notifications (Twilio)

**Admin Order Alert (WhatsApp):**
- Order ID
- Customer name and phone
- Order items summary
- Total amount and address

**Customer Order Status Update (WhatsApp):**
- Status with emoji
- Order ID
- Total amount
- Delivery information

### Notification Service Functions
```javascript
// Email
sendEmailNotification(toEmail, subject, htmlContent)
sendOrderConfirmationEmail(orderData, customerEmail, customerName)
sendOrderStatusUpdateEmail(customerEmail, customerName, orderId, newStatus, orderData)
sendAdminOrderNotificationEmail(adminEmail, orderData)

// WhatsApp
sendWhatsAppNotification(toPhoneNumber, message)
sendAdminOrderNotificationWhatsApp(adminPhone, orderData)
sendOrderStatusUpdateWhatsApp(customerPhone, orderId, newStatus, orderData)
```

---

## 🚀 Installation & Setup

### 1. **Clone Repository**
```bash
cd backend
npm install
```

### 2. **Configure Environment Variables**
```bash
cp .env.example .env
# Edit .env and fill in your credentials
```

### 3. **Database Setup**

**Local MongoDB:**
```bash
# Make sure MongoDB is running
mongod
```

**MongoDB Atlas Cloud:**
```
1. Create account at https://www.mongodb.com/cloud/atlas
2. Create cluster and database
3. Get connection string
4. Add to MONGODB_URI in .env
```

### 4. **Email Setup (Nodemailer)**

**Option A: Gmail**
```
1. Go to https://myaccount.google.com/apppasswords
2. Generate App Password for Gmail
3. Add to EMAIL_USER and EMAIL_PASSWORD
```

**Option B: Custom SMTP**
```
Add your SMTP server details:
EMAIL_HOST=smtp.example.com
EMAIL_PORT=587
EMAIL_SECURE=false
```

### 5. **WhatsApp Setup (Twilio)**
```
1. Create account at https://www.twilio.com
2. Get Account SID and Auth Token
3. Set up WhatsApp sandbox or number
4. Add credentials to .env
```

### 6. **Start Server**
```bash
# Development mode with auto-reload
npm run dev

# Production mode
npm start
```

---

## 📝 Example API Calls

### 1. **Admin Login**
```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "admin@alagunatchiyaman.com",
  "password": "SecureAdminPassword123!"
}

Response:
{
  "success": true,
  "token": "eyJhbGc...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Admin",
    "email": "admin@alagunatchiyaman.com",
    "role": "admin"
  }
}
```

### 2. **Create Product (Admin)**
```bash
POST /api/admin/products
Authorization: Bearer {token}
Content-Type: application/json

{
  "name": "Fresh Tomatoes",
  "description": "Organic, farm-fresh tomatoes",
  "price": 45.50,
  "category": "Vegetables",
  "image": "https://cloudinary.com/...",
  "stock": 100,
  "expiryDate": "2026-04-18",
  "unit": "kg"
}

Response:
{
  "success": true,
  "message": "Product created successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Fresh Tomatoes",
    ...
  }
}
```

### 3. **Customer Places Order**
```bash
POST /api/orders
Authorization: Bearer {token}
Content-Type: application/json

{
  "items": [
    {
      "productId": "507f1f77bcf86cd799439012",
      "quantity": 2
    },
    {
      "productId": "507f1f77bcf86cd799439013",
      "quantity": 1
    }
  ],
  "customerDetails": {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+919876543210",
    "address": "123 Main St",
    "city": "Chennai",
    "postalCode": "600001"
  },
  "paymentMethod": "COD"
}

Response:
{
  "success": true,
  "message": "Order created successfully. Notifications sent...",
  "data": {
    "_id": "507f1f77bcf86cd799439014",
    "userId": "...",
    "items": [...],
    "totalAmount": 145.50,
    "orderStatus": "Pending",
    ...
  }
}
```

### 4. **Update Order Status (Admin)**
```bash
PUT /api/admin/orders/:id/status
Authorization: Bearer {token}
Content-Type: application/json

{
  "newStatus": "Packed",
  "notes": "Order packed and ready to ship"
}

Response:
{
  "success": true,
  "message": "Order status updated to Packed and customer notified",
  "data": {
    "_id": "507f1f77bcf86cd799439014",
    "orderStatus": "Packed",
    ...
  }
}
```

### 5. **Get Admin Dashboard**
```bash
GET /api/admin/dashboard
Authorization: Bearer {token}

Response:
{
  "success": true,
  "data": {
    "totalProducts": 150,
    "totalOrders": 250,
    "totalRevenue": 125000,
    "pendingOrders": 15,
    "totalCustomers": 500,
    "recentOrders": [...]
  }
}
```

---

## 🧪 Testing the Notifications

### Test Email Notification
```python
# Python script to test
import smtplib
from email.mime.text import MIMEText

def test_email():
    sender_email = "your-email@gmail.com"
    sender_password = "app-password"
    receiver_email = "test@example.com"
    
    message = MIMEText("Test email from Sri Alagunatchiyaman Stores")
    message["Subject"] = "Test Notification"
    message["From"] = sender_email
    message["To"] = receiver_email
    
    with smtplib.SMTP_SSL("smtp.gmail.com", 465) as server:
        server.login(sender_email, sender_password)
        server.sendmail(sender_email, receiver_email, message.as_string())
        print("Email sent successfully!")

test_email()
```

### Test WhatsApp Notification
```javascript
// Node.js - Test Twilio WhatsApp
const twilio = require('twilio');

const client = twilio(process.env.TWILIO_ACCOUNT_SID, process.env.TWILIO_AUTH_TOKEN);

client.messages
  .create({
    from: `whatsapp:${process.env.TWILIO_WHATSAPP_FROM}`,
    to: `whatsapp:+919876543210`,
    body: 'Test message from Sri Alagunatchiyaman Stores!'
  })
  .then(message => console.log('Message sent:', message.sid))
  .catch(error => console.error('Error:', error));
```

---

## 🔄 Notification Flow Diagram

```
Customer Places Order
       ↓
Create Order in DB & Reduce Stock
       ↓
┌──────────────────────────────────────┐
├─→ Send Order Confirmation Email      │
├─→ Send Admin Notification Email      │
└──────────────────────────────────────┘
       ↓
Admin Updates Order Status (e.g., Packed)
       ↓
┌──────────────────────────────────────┐
├─→ Update Status in DB                │
├─→ Send Status Update Email to Customer│
├─→ Send Status Update WhatsApp to Customer│
└──────────────────────────────────────┘
```

---

## 🛡️ Security Best Practices

1. ✅ **Password Hashing** - bcryptjs with salt rounds
2. ✅ **JWT Tokens** - Secure token-based authentication
3. ✅ **Role-Based Access** - Admin vs Customer
4. ✅ **Input Validation** - Validate all requests
5. ✅ **Environment Variables** - Secrets not in code
6. ✅ **HTTPS/Helmet** - Security headers
7. ✅ **CORS** - Restricted origins
8. ✅ **Error Handling** - No sensitive info in errors

---

## 📊 Database Optimization Tips

1. **Index Important Fields:**
```javascript
userSchema.index({ email: 1 });
productSchema.index({ category: 1 });
orderSchema.index({ userId: 1, createdAt: -1 });
```

2. **Use Pagination:**
```javascript
// Always limit results
const limit = parseInt(query.limit) || 20;
const page = parseInt(query.page) || 1;
const skip = (page - 1) * limit;
```

3. **Aggregate Orders for Analytics:**
```javascript
// Efficient revenue calculation
const revenue = await Order.aggregate([
  { $match: { orderStatus: { $ne: 'Cancelled' } } },
  { $group: { _id: null, total: { $sum: '$totalAmount' } } }
]);
```

---

## 🚨 Error Handling Examples

All endpoints follow consistent error response format:

```javascript
// Success Response
{
  "success": true,
  "message": "Operation successful",
  "data": { ... }
}

// Error Response
{
  "success": false,
  "message": "Descriptive error message"
}

// Common HTTP Status Codes
200 - OK
201 - Created
400 - Bad Request
401 - Unauthorized
403 - Forbidden
404 - Not Found
500 - Server Error
```

---

## 📦 Dependencies

### Core
- **express** - Web framework
- **mongoose** - MongoDB ODM
- **dotenv** - Environment variables

### Authentication & Security
- **jsonwebtoken** - JWT tokens
- **bcryptjs** - Password hashing
- **helmet** - Security headers

### Notifications
- **nodemailer** - Email service
- **twilio** - WhatsApp service

### File Upload
- **multer** - File upload middleware
- **cloudinary** - Cloud image storage

### Utilities
- **axios** - HTTP client
- **joi** - Input validation (optional)

---

## 🎯 Future Enhancements

- [ ] Payment gateway integration (Razorpay/Stripe)
- [ ] SMS notifications (additional to WhatsApp)
- [ ] Push notifications for mobile app
- [ ] Advanced analytics dashboard
- [ ] Inventory management system
- [ ] Return & Refund management
- [ ] Customer reviews & ratings
- [ ] Wishlist functionality
- [ ] Coupon & discount codes
- [ ] Two-factor authentication
- [ ] API rate limiting
- [ ] Caching with Redis

---

## 🤝 Support & Maintenance

For issues or questions:
1. Check logs: `npm run dev` (development)
2. Verify .env configuration
3. Check MongoDB connection
4. Test email/WhatsApp credentials
5. Check API endpoint documentation

---

## 📄 License

MIT License - Feel free to use this in your projects!

---

**Version:** 1.0.0  
**Last Updated:** March 2026  
**Built with ❤️ for Sri Alagunatchiyaman Stores**
