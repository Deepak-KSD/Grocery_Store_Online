# Admin Panel Quick Start Guide

## 🎯 Getting Started in 5 Minutes

### Prerequisites
- Node.js installed
- MongoDB running locally or MongoDB Atlas account
- Gmail account (for email notifications)
- (Optional) Twilio account (for WhatsApp notifications)

---

## ⚡ Quick Setup

### 1. **Install Dependencies**
```bash
cd backend
npm install
```

### 2. **Create .env File**
```bash
cp .env.example .env

# Edit .env and add:
MONGODB_URI=mongodb://localhost:27017/grocery-store
JWT_SECRET=your-super-secret-key-minimum-32-characters
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-specific-password
```

### 3. **Create Initial Admin User**

Option A: Direct API Call
```bash
# First, register a customer
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Admin",
    "email": "admin@alagunatchiyaman.com",
    "password": "AdminPassword123!",
    "confirmPassword": "AdminPassword123!"
  }'

# Then manually update the role in MongoDB
# Connect to MongoDB and update:
# db.users.updateOne(
#   { email: "admin@alagunatchiyaman.com" },
#   { $set: { role: "admin" } }
# )
```

### 4. **Start Server**
```bash
npm run dev
```

You should see:
```
✓ MongoDB connected successfully
[timestamp] Server running on http://localhost:5000
```

---

## 🔐 Admin Login

### Step 1: Get JWT Token
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@alagunatchiyaman.com",
    "password": "AdminPassword123!"
  }'
```

**Response:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "Admin",
    "email": "admin@alagunatchiyaman.com",
    "role": "admin"
  }
}
```

### Step 2: Use Token for Subsequent Requests
Add token to `Authorization` header:
```
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## 📦 Product Management

### Add New Product
```bash
curl -X POST http://localhost:5000/api/admin/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "name": "Fresh Tomatoes",
    "description": "Organic, farm-fresh red tomatoes",
    "price": 45.50,
    "category": "Vegetables",
    "image": "https://cloudinary-url.jpg",
    "stock": 100,
    "expiryDate": "2026-04-18",
    "unit": "kg"
  }'
```

### Edit Product
```bash
curl -X PUT http://localhost:5000/api/admin/products/PRODUCT_ID \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "price": 50,
    "stock": 150
  }'
```

### Delete Product
```bash
curl -X DELETE http://localhost:5000/api/admin/products/PRODUCT_ID \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### View All Products (Admin View)
```bash
curl -X GET "http://localhost:5000/api/admin/products?sortBy=newest&limit=10&page=1" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 📋 Order Management

### View All Orders
```bash
curl -X GET "http://localhost:5000/api/admin/orders?status=Pending&sortBy=newest" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Query Parameters:**
- `status`: Filter by status (Pending, Packed, Shipped, Delivered, Cancelled)
- `sortBy`: Sort option (newest, oldest, highest-amount)
- `limit`: Results per page (default: 20)
- `page`: Page number (default: 1)

### Get Order Details
```bash
curl -X GET http://localhost:5000/api/admin/orders/ORDER_ID \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Update Order Status
```bash
curl -X PUT http://localhost:5000/api/admin/orders/ORDER_ID/status \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -d '{
    "newStatus": "Packed",
    "notes": "Order packed and ready to ship. Track: ABC123"
  }'
```

**Status Flow:**
```
Pending → Packed → Shipped → Delivered
           ↘           ↘
            → Cancelled
```

---

## 📊 Dashboard & Analytics

### Get Dashboard Stats
```bash
curl -X GET http://localhost:5000/api/admin/dashboard \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Returns:**
- Total products
- Total orders
- Total revenue
- Pending orders count
- Total customers
- Recent orders (last 10)

### Get Revenue Statistics
```bash
curl -X GET "http://localhost:5000/api/admin/stats/revenue?period=monthly" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Period Options:** daily, monthly, yearly

### Get Category Sales Stats
```bash
curl -X GET http://localhost:5000/api/admin/stats/categories \
  -H "Authorization: Bearer YOUR_TOKEN"
```

**Returns:**
- Category name
- Total sales
- Quantity sold
- Order count

---

## 👥 Customer Management

### List All Customers
```bash
curl -X GET "http://localhost:5000/api/admin/customers?limit=20&page=1" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

### Search Customers
```bash
curl -X GET "http://localhost:5000/api/admin/customers?search=john" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 🔔 Notifications Testing

### Test Email Notification

Create test order to trigger notifications:
```bash
# 1. First create customer account
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "email": "john@example.com",
    "password": "Test123!",
    "confirmPassword": "Test123!"
  }'

# 2. Get customer token (login)

# 3. Create order
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer CUSTOMER_TOKEN" \
  -d '{
    "items": [
      {
        "productId": "PRODUCT_ID",
        "quantity": 2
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
  }'
```

### Check Email Inbox
- Check recipient inbox for order confirmation
- Check admin email for order notification

---

## 🛠️ Common Commands

### Check if Server is Running
```bash
curl http://localhost:5000/api/health
```

### View Server Logs
```bash
# Terminal where `npm run dev` is running
# Look for [timestamp] messages
```

### Kill Server Process
```bash
# Press Ctrl+C in terminal
# Or find and kill Node process:
# On Windows: taskkill /F /IM node.exe
# On Mac/Linux: kill -9 $(lsof -t -i :5000)
```

---

## 🐛 Troubleshooting

### **Error: "Not authorized to access this route"**
- Missing or invalid JWT token
- **Solution:** Include valid token in Authorization header

### **Error: "User role 'customer' is not authorized"**
- User doesn't have admin role
- **Solution:** Manually update user role in MongoDB to 'admin'

### **Error: "MongoDB connection failed"**
- MongoDB not running or wrong URI
- **Solution:** 
  - Local: Start MongoDB with `mongod`
  - Atlas: Check connection string in .env

### **Error: "Email sending failed"**
- Wrong Gmail credentials or App Password not generated
- **Solution:**
  - Generate Gmail App Password from security settings
  - Use App Password, not regular password

### **Error: "Insufficient stock"**
- Product doesn't have enough inventory
- **Solution:** Update product stock via PUT /api/admin/products/:id

### **Error: "Product not found"**
- Invalid product ID or product deleted
- **Solution:** Get correct product ID from GET /api/admin/products

---

## 📱 Using Postman

1. **Import Collection:**
   - Open Postman
   - Click "Import" → "Raw JSON" → Paste below

2. **Sample Collection JSON:**
```json
{
  "info": {
    "name": "Admin Panel API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Admin Login",
      "request": {
        "method": "POST",
        "url": "http://localhost:5000/api/auth/login",
        "body": {
          "raw": "{\"email\":\"admin@alagunatchiyaman.com\",\"password\":\"AdminPassword123!\"}"
        }
      }
    },
    {
      "name": "Get Dashboard",
      "request": {
        "method": "GET",
        "header": [{"key":"Authorization","value":"Bearer {{token}}"}],
        "url": "http://localhost:5000/api/admin/dashboard"
      }
    }
  ]
}
```

---

## 💡 Pro Tips

1. **Save Token Variable:**
   - Store JWT token in Postman environment variable
   - Use `{{token}}` in requests

2. **Test Different Scenarios:**
   - Create multiple products before testing orders
   - Test with different customer data

3. **Monitor Database:**
   - Use MongoDB Compass to view data
   - Verify orders and product updates in real-time

4. **Use Descriptive Seed Data:**
   - Add realistic products for testing
   - Use real categories for filtering tests

5. **Notification Logs:**
   - Check server console for notification logs
   - Look for "✓ Email sent" or "✗ Email sending failed"

---

## 📞 Support Checklist

Before reporting issues:
- [ ] Verify MongoDB is running
- [ ] Check .env file has all required variables
- [ ] Verify email credentials (Gmail App Password)
- [ ] Ensure JWT token is valid and not expired
- [ ] Check user has correct role (admin)
- [ ] Verify product/order IDs are correct
- [ ] Check server console for error messages

---

## 🎓 Learning Path

**Day 1:**
- Set up database and .env
- Test user registration and login
- Get JWT token

**Day 2:**
- Create products
- Edit and delete products
- View product list

**Day 3:**
- Create test orders
- View orders
- Update order status
- Check notifications

**Day 4:**
- Explore dashboard stats
- Generate reports
- Test filtering and search

**Day 5:**
- Performance testing
- Stress testing
- Deploy to production environment

---

**Happy Admin Management! 🎉**

For detailed documentation, see `ADMIN_PANEL_GUIDE.md`
