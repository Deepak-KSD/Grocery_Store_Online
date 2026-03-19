# API Testing Guide

Complete guide for testing all API endpoints using Postman or any REST client.

## 🚀 Quick Setup

### 1. Install Postman
Download from https://www.postman.com/downloads/

### 2. Set Base URL Variable
1. Click "Environments" (top right)
2. Create new environment "Development"
3. Add variable:
   - Name: `base_url`
   - Initial value: `http://localhost:5000/api`
   - Current value: `http://localhost:5000/api`

### 3. Add Token Variable
Will be automatically populated after login:
   - Name: `token`
   - Initial value: (leave empty)
   - Current value: (will be filled after login)

---

## 🔐 Authentication Endpoints

### 1. Register User
```
POST {{base_url}}/auth/register
Content-Type: application/json

{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123",
  "confirmPassword": "password123"
}
```

**Expected Response:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "customer"
  },
  "message": "User registered successfully"
}
```

**Save Token:**
In Postman, go to Tests tab, add:
```javascript
if (pm.response.code === 201) {
  var jsonData = pm.response.json();
  pm.environment.set("token", jsonData.token);
}
```

### 2. Login User
```
POST {{base_url}}/auth/login
Content-Type: application/json

{
  "email": "john@example.com",
  "password": "password123"
}
```

**Expected Response:**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "customer"
  },
  "message": "User logged in successfully"
}
```

**Tests - Save Token:**
```javascript
if (pm.response.code === 200) {
  var jsonData = pm.response.json();
  pm.environment.set("token", jsonData.token);
}
```

### 3. Get Current User
```
GET {{base_url}}/auth/me
Authorization: Bearer {{token}}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "customer",
    "phone": "",
    "address": "",
    "city": "",
    "postalCode": ""
  }
}
```

### 4. Update Profile
```
PUT {{base_url}}/auth/update-profile
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "name": "John Doe",
  "phone": "9876543210",
  "address": "123 Main Street",
  "city": "Chennai",
  "postalCode": "600001"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "9876543210",
    "address": "123 Main Street",
    "city": "Chennai",
    "postalCode": "600001"
  },
  "message": "Profile updated successfully"
}
```

### 5. Logout
```
POST {{base_url}}/auth/logout
Authorization: Bearer {{token}}
```

**Expected Response:**
```json
{
  "success": true,
  "message": "User logged out successfully"
}
```

---

## 📦 Product Endpoints

### 1. Get All Products
```
GET {{base_url}}/products
```

**Query Parameters (Optional):**
```
?search=tomato&category=Vegetables&sortBy=newest
```

**Expected Response:**
```json
{
  "success": true,
  "count": 10,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "Tomato",
      "description": "Fresh red tomatoes",
      "price": 45,
      "category": "Vegetables",
      "image": "https://example.com/image.jpg",
      "stock": 50,
      "expiryDate": "2025-12-31T00:00:00.000Z",
      "unit": "kg",
      "rating": 0,
      "reviews": []
    }
  ]
}
```

### 2. Get Product by ID
```
GET {{base_url}}/products/507f1f77bcf86cd799439011
```

**Expected Response:** Single product object

### 3. Get Products by Category
```
GET {{base_url}}/products/category/Vegetables
```

### 4. Add Product (Admin Only)
```
POST {{base_url}}/products
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "name": "Carrot",
  "description": "Fresh organic carrots",
  "price": 35,
  "category": "Vegetables",
  "image": "https://via.placeholder.com/300x200?text=Carrot",
  "stock": 75,
  "expiryDate": "2025-12-31",
  "unit": "kg"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Carrot",
    "description": "Fresh organic carrots",
    "price": 35,
    "category": "Vegetables",
    "image": "https://via.placeholder.com/300x200?text=Carrot",
    "stock": 75,
    "expiryDate": "2025-12-31T00:00:00.000Z",
    "unit": "kg",
    "createdBy": "507f1f77bcf86cd799439011"
  },
  "message": "Product created successfully"
}
```

### 5. Update Product (Admin Only)
```
PUT {{base_url}}/products/507f1f77bcf86cd799439011
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "price": 40,
  "stock": 100
}
```

### 6. Delete Product (Admin Only)
```
DELETE {{base_url}}/products/507f1f77bcf86cd799439011
Authorization: Bearer {{token}}
```

---

## 🛒 Order Endpoints

### 1. Create Order
```
POST {{base_url}}/orders
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "items": [
    {
      "productId": "507f1f77bcf86cd799439011",
      "quantity": 2
    },
    {
      "productId": "507f1f77bcf86cd799439012",
      "quantity": 3
    }
  ],
  "customerDetails": {
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "9876543210",
    "address": "123 Main Street",
    "city": "Chennai",
    "postalCode": "600001"
  },
  "paymentMethod": "COD"
}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "_id": "607f1f77bcf86cd799439013",
    "userId": "507f1f77bcf86cd799439011",
    "items": [
      {
        "productId": "507f1f77bcf86cd799439011",
        "productName": "Tomato",
        "quantity": 2,
        "price": 45,
        "subtotal": 90
      }
    ],
    "totalAmount": 90,
    "customerDetails": {...},
    "orderStatus": "Pending",
    "paymentStatus": "Pending",
    "paymentMethod": "COD"
  },
  "message": "Order created successfully"
}
```

### 2. Get My Orders
```
GET {{base_url}}/orders
Authorization: Bearer {{token}}
```

### 3. Get Order Details
```
GET {{base_url}}/orders/607f1f77bcf86cd799439013
Authorization: Bearer {{token}}
```

### 4. Get All Orders (Admin Only)
```
GET {{base_url}}/orders/admin/all
Authorization: Bearer {{token}}
```

### 5. Update Order Status (Admin Only)
```
PUT {{base_url}}/orders/admin/607f1f77bcf86cd799439013/status
Authorization: Bearer {{token}}
Content-Type: application/json

{
  "orderStatus": "Shipped"
}
```

**Valid Status Values:**
- Pending
- Packed
- Shipped
- Delivered
- Cancelled

### 6. Delete Order (Admin Only)
```
DELETE {{base_url}}/orders/admin/607f1f77bcf86cd799439013
Authorization: Bearer {{token}}
```

### 7. Dashboard Stats (Admin Only)
```
GET {{base_url}}/orders/admin/dashboard/stats
Authorization: Bearer {{token}}
```

**Expected Response:**
```json
{
  "success": true,
  "data": {
    "totalOrders": 10,
    "totalRevenue": 5000,
    "totalProducts": 25,
    "totalCustomers": 15,
    "recentOrders": [...]
  }
}
```

---

## 🧪 Testing Workflow

### Complete Test Flow

#### Step 1: Register Customer
1. POST to `/auth/register`
2. Save returned token
3. Take note of user ID

#### Step 2: Browse Products (No Auth)
1. GET `/products`
2. GET `/products?category=Vegetables`
3. GET `/products?search=tomato`

#### Step 3: Create Order
1. GET `/products` (to get product IDs)
2. POST `/orders` with product IDs
3. Verify order in response

#### Step 4: View Orders
1. GET `/orders` (your orders)
2. GET `/orders/{id}` (single order)

#### Step 5: Admin Login
1. Register admin account or modify role in MongoDB
2. Login with admin account
3. Save admin token

#### Step 6: Admin Operations
1. POST `/products` (add new product)
2. GET `/orders/admin/all` (view all orders)
3. PUT `/orders/admin/{id}/status` (update status)
4. GET `/orders/admin/dashboard/stats` (view stats)

---

## 📊 Common Test Cases

### Test Case 1: User Registration & Login
```
1. POST /auth/register - Success
2. POST /auth/login - Success
3. GET /auth/me - Success (with token)
```

### Test Case 2: Product Browsing
```
1. GET /products - Success
2. GET /products?category=Vegetables - Filter works
3. GET /products?search=tomato - Search works
4. GET /products?sortBy=price-low-high - Sort works
```

### Test Case 3: Shopping Flow
```
1. GET /products - Get product ID
2. POST /orders - Create order
3. GET /orders - Verify order created
4. GET /orders/{id} - Verify order details
```

### Test Case 4: Admin Management
```
1. POST /products - Add product (Admin)
2. PUT /products/{id} - Update product (Admin)
3. DELETE /products/{id} - Delete product (Admin)
4. GET /orders/admin/all - View all orders (Admin)
5. PUT /orders/admin/{id}/status - Update status (Admin)
```

---

## ❌ Error Testing

### Test Auth Errors
```
# No token
GET /api/auth/me
# Expected: 401 Unauthorized

# Invalid token
GET /api/auth/me
Authorization: Bearer invalid_token
# Expected: 401 Unauthorized

# Expired token
GET /api/auth/me
Authorization: Bearer expired_token
# Expected: 401 Unauthorized
```

### Test Permission Errors
```
# Customer trying to add product
POST /api/products
Authorization: Bearer customer_token
# Expected: 403 Forbidden

# Customer trying to delete product
DELETE /api/products/{id}
Authorization: Bearer customer_token
# Expected: 403 Forbidden
```

### Test Validation Errors
```
# Missing required field
POST /api/auth/register
{ "name": "John" }
# Expected: 400 Bad Request

# Invalid email
POST /api/auth/register
{
  "name": "John",
  "email": "invalid-email",
  "password": "pass123",
  "confirmPassword": "pass123"
}
# Expected: 400 Bad Request

# Duplicate email
POST /api/auth/register
{ "email": "existing@email.com", ... }
# Expected: 400 Bad Request (duplicate)
```

---

## 📝 Postman Collection Template

Create a new Postman Collection with these requests:

```json
{
  "info": {
    "name": "Grocery Store API",
    "schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
  },
  "item": [
    {
      "name": "Auth",
      "item": [
        { "name": "Register", "request": { "method": "POST", "url": "{{base_url}}/auth/register" } },
        { "name": "Login", "request": { "method": "POST", "url": "{{base_url}}/auth/login" } },
        { "name": "Get Me", "request": { "method": "GET", "url": "{{base_url}}/auth/me" } }
      ]
    },
    {
      "name": "Products",
      "item": [
        { "name": "Get All", "request": { "method": "GET", "url": "{{base_url}}/products" } },
        { "name": "Get By ID", "request": { "method": "GET", "url": "{{base_url}}/products/PRODUCT_ID" } },
        { "name": "Create", "request": { "method": "POST", "url": "{{base_url}}/products" } }
      ]
    },
    {
      "name": "Orders",
      "item": [
        { "name": "Create Order", "request": { "method": "POST", "url": "{{base_url}}/orders" } },
        { "name": "Get My Orders", "request": { "method": "GET", "url": "{{base_url}}/orders" } }
      ]
    }
  ]
}
```

---

## 🎯 Expected Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success (GET, PUT) |
| 201 | Created (POST) |
| 400 | Bad Request (validation) |
| 401 | Unauthorized (no/invalid token) |
| 403 | Forbidden (insufficient permissions) |
| 404 | Not Found |
| 500 | Server Error |

---

## 🔍 Debugging Tips

1. **Check Headers:** Ensure `Authorization: Bearer {token}` is present
2. **Check Body:** Ensure JSON is valid (use formatter)
3. **Check Params:** Verify query parameters are correct
4. **Check Response:** Read error messages carefully
5. **Check Console:** Backend console shows detailed errors
6. **Check Network:** Use browser DevTools Network tab

---

## 📞 Common Issues

### "Cannot connect to server"
- Ensure backend is running: `npm run dev` in backend folder
- Check PORT is 5000
- Check base_url in Postman environment

### "Invalid token"
- Re-login to get new token
- Check token is copied completely
- Ensure token in Authorization header

### "Product not found"
- Verify product ID from GET /products response
- Check ID is not shortened
- Ensure product exists before testing

### "Order failed - insufficient stock"
- Check product stock with GET /products
- Reduce quantity in order request
- Add more stock to product first

---

**Happy Testing! 🧪**
