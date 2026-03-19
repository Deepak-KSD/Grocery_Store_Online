# API Testing Guide - Curl Commands

Complete collection of curl commands to test every API endpoint without Postman.

---

## 🚀 Setup

### 1. Start Server
```bash
cd backend
npm run seed    # Initialize database
npm run dev     # Start server
```

Server runs on: `http://localhost:5000`

### 2. Save Base URL
```bash
# On Windows (PowerShell)
$baseURL = "http://localhost:5000/api"

# On Mac/Linux (Bash)
baseURL="http://localhost:5000/api"
```

---

## 🔐 AUTHENTICATION TESTS

### 1. Register New User
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Customer",
    "email": "customer@test.com",
    "password": "TestPassword123!",
    "confirmPassword": "TestPassword123!"
  }'
```

**Expected Response:** 201 Created with JWT token

---

### 2. Admin Login (Get JWT Token)
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@alagunatchiyaman.com",
    "password": "AdminPassword123!"
  }'
```

**Response includes:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Save this token for subsequent requests:**
```bash
# Windows PowerShell
$token = "your_token_here"

# Mac/Linux Bash
token="your_token_here"
```

---

### 3. Get Current User Info
```bash
curl -X GET http://localhost:5000/api/auth/me \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

### 4. Customer Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "customer@test.com",
    "password": "TestPassword123!"
  }'
```

---

## 📦 PRODUCT TESTS (Public)

### 1. Get All Products
```bash
curl -X GET "http://localhost:5000/api/products"
```

### 2. Get Products with Filtering
```bash
# Filter by category
curl -X GET "http://localhost:5000/api/products?category=Vegetables"

# Filter by search
curl -X GET "http://localhost:5000/api/products?search=tomato"

# Sort by price
curl -X GET "http://localhost:5000/api/products?sortBy=price-low-high"

# Pagination
curl -X GET "http://localhost:5000/api/products?limit=10&page=1"
```

### 3. Get Single Product
```bash
# Replace PRODUCT_ID with actual ID
curl -X GET "http://localhost:5000/api/products/PRODUCT_ID"
```

### 4. Get Products by Category
```bash
curl -X GET "http://localhost:5000/api/products/category/Vegetables"
```

---

## 👨‍💼 ADMIN PRODUCT MANAGEMENT

### 1. Create New Product (Admin)
```bash
curl -X POST http://localhost:5000/api/admin/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN" \
  -d '{
    "name": "Organic Carrots",
    "description": "Fresh orange carrots from local farm",
    "price": 35.00,
    "category": "Vegetables",
    "image": "https://via.placeholder.com/400x400?text=Carrots",
    "stock": 200,
    "expiryDate": "2026-04-18",
    "unit": "kg"
  }'
```

---

### 2. Get All Products (Admin View)
```bash
curl -X GET "http://localhost:5000/api/admin/products?limit=10&page=1" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"

# With filtering
curl -X GET "http://localhost:5000/api/admin/products?sortBy=expiring-soon" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

---

### 3. Update Product (Admin)
```bash
curl -X PUT "http://localhost:5000/api/admin/products/PRODUCT_ID" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN" \
  -d '{
    "price": 40.00,
    "stock": 250
  }'
```

---

### 4. Delete Product (Admin)
```bash
curl -X DELETE "http://localhost:5000/api/admin/products/PRODUCT_ID" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

---

## 🛒 ORDER MANAGEMENT

### 1. Create Order (Customer)
```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_CUSTOMER_TOKEN" \
  -d '{
    "items": [
      {
        "productId": "PRODUCT_ID_1",
        "quantity": 2
      },
      {
        "productId": "PRODUCT_ID_2",
        "quantity": 1
      }
    ],
    "customerDetails": {
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+919876543210",
      "address": "123 Main Street",
      "city": "Chennai",
      "postalCode": "600001"
    },
    "paymentMethod": "COD"
  }'
```

**After running this:**
- ✉️ Check email for order confirmation
- 🔔 Check admin email for order alert
- 📱 Check WhatsApp (if enabled)

---

### 2. Get My Orders (Customer)
```bash
curl -X GET http://localhost:5000/api/orders \
  -H "Authorization: Bearer YOUR_CUSTOMER_TOKEN"
```

---

### 3. Get Order Details
```bash
curl -X GET "http://localhost:5000/api/orders/ORDER_ID" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

---

## 👨‍💻 ADMIN ORDER MANAGEMENT

### 1. View All Orders (Admin)
```bash
curl -X GET "http://localhost:5000/api/admin/orders" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"

# With filters
curl -X GET "http://localhost:5000/api/admin/orders?status=Pending&sortBy=newest" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

---

### 2. Get Order Details (Admin)
```bash
curl -X GET "http://localhost:5000/api/admin/orders/ORDER_ID" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

---

### 3. Update Order Status & Send Notification (Admin)
```bash
curl -X PUT "http://localhost:5000/api/admin/orders/ORDER_ID/status" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN" \
  -d '{
    "newStatus": "Packed",
    "notes": "Order packed and ready to ship"
  }'
```

**Status options:** Pending, Packed, Shipped, Delivered, Cancelled

**This triggers:**
- ✉️ Email notification to customer
- 📱 WhatsApp notification (if enabled)

---

## 📊 ADMIN DASHBOARD & ANALYTICS

### 1. Get Dashboard Statistics
```bash
curl -X GET http://localhost:5000/api/admin/dashboard \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

**Returns:**
- Total products
- Total orders
- Total revenue
- Pending orders
- Total customers
- Recent orders

---

### 2. Get Revenue Statistics
```bash
# Monthly revenue
curl -X GET "http://localhost:5000/api/admin/stats/revenue?period=monthly" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"

# Daily revenue
curl -X GET "http://localhost:5000/api/admin/stats/revenue?period=daily" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"

# Yearly revenue
curl -X GET "http://localhost:5000/api/admin/stats/revenue?period=yearly" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

---

### 3. Get Category Statistics
```bash
curl -X GET http://localhost:5000/api/admin/stats/categories \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

**Returns:**
- Sales by category
- Quantity sold per category
- Average order count

---

### 4. Get All Customers
```bash
curl -X GET "http://localhost:5000/api/admin/customers" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"

# With search
curl -X GET "http://localhost:5000/api/admin/customers?search=john" \
  -H "Authorization: Bearer YOUR_ADMIN_TOKEN"
```

---

## 🔑 ADMIN USER MANAGEMENT

### Create New Admin User (Super Admin Only)
```bash
curl -X POST http://localhost:5000/api/admin/users/create-admin \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_SUPER_ADMIN_TOKEN" \
  -d '{
    "name": "New Admin",
    "email": "newadmin@alagunatchiyaman.com",
    "password": "SecurePassword123!",
    "phone": "+919876543210"
  }'
```

---

## 🧪 COMPLETE WORKFLOW TEST

### Full End-to-End Test Sequence

#### Step 1: Register Customer
```bash
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Customer",
    "email": "testcustomer@example.com",
    "password": "TestPass123!",
    "confirmPassword": "TestPass123!"
  }'
```

#### Step 2: Login as Customer
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "testcustomer@example.com",
    "password": "TestPass123!"
  }'
# Save the token as CUSTOMER_TOKEN
```

#### Step 3: Get Products to Order
```bash
curl -X GET "http://localhost:5000/api/products?category=Vegetables" \
  -H "Authorization: Bearer CUSTOMER_TOKEN"
# Note down PRODUCT_ID from response
```

#### Step 4: Place Order
```bash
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
      "name": "Test Customer",
      "email": "testcustomer@example.com",
      "phone": "+919876543210",
      "address": "123 Test Street",
      "city": "Chennai",
      "postalCode": "600001"
    },
    "paymentMethod": "COD"
  }'
# Save ORDER_ID from response
# ✅ Check email/WhatsApp for notifications
```

#### Step 5: Admin Login
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "admin@alagunatchiyaman.com",
    "password": "AdminPassword123!"
  }'
# Save the token as ADMIN_TOKEN
```

#### Step 6: Admin Views Orders
```bash
curl -X GET "http://localhost:5000/api/admin/orders?status=Pending" \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

#### Step 7: Update Order Status
```bash
curl -X PUT "http://localhost:5000/api/admin/orders/ORDER_ID/status" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{
    "newStatus": "Packed",
    "notes": "Ready to pack"
  }'
# ✅ Check email/WhatsApp for customer notification
```

#### Step 8: Update to Shipped
```bash
curl -X PUT "http://localhost:5000/api/admin/orders/ORDER_ID/status" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{
    "newStatus": "Shipped",
    "notes": "Shipped with ABC tracking"
  }'
# ✅ Another notification sent
```

#### Step 9: Mark as Delivered
```bash
curl -X PUT "http://localhost:5000/api/admin/orders/ORDER_ID/status" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer ADMIN_TOKEN" \
  -d '{
    "newStatus": "Delivered",
    "notes": "Successfully delivered"
  }'
# ✅ Final notification sent
```

#### Step 10: View Statistics
```bash
curl -X GET "http://localhost:5000/api/admin/dashboard" \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

---

## 🔄 Common Testing Scenarios

### Test 1: Multiple Orders from Same Customer
```bash
# Customer places 3 orders
curl -X POST http://localhost:5000/api/orders \
  -H "Authorization: Bearer CUSTOMER_TOKEN" \
  # (change productId each time)
```

### Test 2: Out of Stock Scenario
```bash
# Get product with low stock
# Try to order quantity higher than stock
# Should get error: "Insufficient stock"
```

### Test 3: Filter Orders by Status
```bash
curl -X GET "http://localhost:5000/api/admin/orders?status=Delivered" \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

### Test 4: Search Customers
```bash
curl -X GET "http://localhost:5000/api/admin/customers?search=john" \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

### Test 5: Get Revenue Report
```bash
curl -X GET "http://localhost:5000/api/admin/stats/revenue?period=daily" \
  -H "Authorization: Bearer ADMIN_TOKEN"
```

---

## ❌ Error Cases to Test

### 1. Invalid JWT Token
```bash
curl -X GET http://localhost:5000/api/admin/dashboard \
  -H "Authorization: Bearer invalid_token"
# Expected: 401 Unauthorized
```

### 2. Customer Trying to Access Admin Route
```bash
curl -X POST http://localhost:5000/api/admin/products \
  -H "Authorization: Bearer CUSTOMER_TOKEN" \
  # (with product data)
# Expected: 403 Forbidden
```

### 3. Missing Required Fields
```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Authorization: Bearer CUSTOMER_TOKEN" \
  -d '{
    "items": []
  }'
# Expected: 400 Bad Request
```

### 4. Invalid Product ID
```bash
curl -X GET "http://localhost:5000/api/products/invalid_id" 
# Expected: 404 Not Found
```

---

## 📋 Verification Checklist

After running tests, verify:

- [ ] Registration creates user with hashed password
- [ ] Login generates valid JWT token
- [ ] Products display correctly
- [ ] Admin can create/edit/delete products
- [ ] Orders reduce stock correctly
- [ ] Notifications sent to email
- [ ] Notifications sent to WhatsApp (if enabled)
- [ ] Orders appear in admin dashboard
- [ ] Status updates are reflected
- [ ] Customer sees only their orders
- [ ] Revenue statistics are calculated
- [ ] Category statistics are accurate

---

## 📊 Performance Testing

### Load Test - Create 10 Orders
```bash
for i in {1..10}; do
  curl -X POST http://localhost:5000/api/orders \
    -H "Content-Type: application/json" \
    -H "Authorization: Bearer CUSTOMER_TOKEN" \
    -d '{
      "items": [{"productId": "PRODUCT_ID", "quantity": 1}],
      "customerDetails": {
        "name": "Test '$i'",
        "email": "test'$i'@example.com",
        "phone": "+9198765432'$i'0",
        "address": "Street '$i'",
        "city": "Chennai",
        "postalCode": "60000'$i'"
      }
    }'
done
```

---

## 🛠️ Debugging Tips

### Check Server Logs
```
Watch console output while running curl commands
Look for:
- ✓ Email sent to...
- ✗ Email sending failed
- [timestamp] Order created
```

### View Database
```bash
# Using MongoDB Compass
1. Connect to mongodb://localhost:27017
2. View database: grocery-store
3. Check collections: users, products, orders
```

### Test Email Delivery
```
Check inbox for:
- Order Confirmation emails
- Status Update emails
- Admin Alert emails
```

---

## 💾 Save Useful Commands

### Create a batch file (Windows)
```bat
@echo off
setlocal enabledelayedexpansion

set baseURL=http://localhost:5000/api
set token=YOUR_TOKEN_HERE

curl -X GET !baseURL!/admin/dashboard ^
  -H "Authorization: Bearer !token!"
```

### Create a shell script (Mac/Linux)
```bash
#!/bin/bash

baseURL="http://localhost:5000/api"
token="YOUR_TOKEN_HERE"

curl -X GET "$baseURL/admin/dashboard" \
  -H "Authorization: Bearer $token"
```

---

**Testing Complete! ✅**

All endpoints should now be working correctly with proper:
- Authentication
- Authorization
- Data validation
- Notifications
- Error handling

---

**Version:** 1.0.0  
**Last Updated:** March 2026
