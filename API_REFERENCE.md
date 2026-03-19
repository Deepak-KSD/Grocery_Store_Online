# Sri Alagunatchiyaman Stores - Complete API Reference

## Base URL
```
http://localhost:5000/api
```

## Authentication
All protected endpoints require JWT token in Authorization header:
```
Authorization: Bearer {token}
```

---

# 🔐 AUTHENTICATION ENDPOINTS

## 1. Register New User
**Endpoint:** `POST /auth/register`  
**Access:** Public  
**Description:** Register a new customer account

**Request Body:**
```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "Password123!",
  "confirmPassword": "Password123!"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "customer"
  },
  "message": "User registered successfully"
}
```

---

## 2. Login User
**Endpoint:** `POST /auth/login`  
**Access:** Public  
**Description:** Login and get JWT token

**Request Body:**
```json
{
  "email": "john@example.com",
  "password": "Password123!"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "role": "customer"
  }
}
```

---

## 3. Get Current User
**Endpoint:** `GET /auth/me`  
**Access:** Protected  
**Description:** Get current logged-in user details

**Success Response (200):**
```json
{
  "success": true,
  "user": {
    "id": "507f1f77bcf86cd799439011",
    "name": "John Doe",
    "email": "john@example.com",
    "phone": "+919876543210",
    "address": "123 Main St",
    "city": "Chennai",
    "postalCode": "600001",
    "role": "customer"
  }
}
```

---

## 4. Update Profile
**Endpoint:** `PUT /auth/update-profile`  
**Access:** Protected  
**Description:** Update user profile information

**Request Body:**
```json
{
  "name": "John Updated",
  "phone": "+919876543210",
  "address": "456 Oak Ave",
  "city": "Bangalore",
  "postalCode": "560001"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Profile updated successfully",
  "user": { ... }
}
```

---

## 5. Logout
**Endpoint:** `POST /auth/logout`  
**Access:** Protected  
**Description:** Logout user (client-side: remove token)

**Success Response (200):**
```json
{
  "success": true,
  "message": "Logged out successfully"
}
```

---

# 📦 PRODUCT ENDPOINTS

## 6. Get All Products (Public)
**Endpoint:** `GET /products`  
**Access:** Public  
**Description:** Get all available products (non-expired)

**Query Parameters:**
```
?category=Vegetables
?search=tomato
?sortBy=price-low-high (price-low-high, price-high-low, newest)
?limit=20
?page=1
```

**Success Response (200):**
```json
{
  "success": true,
  "count": 25,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439012",
      "name": "Fresh Tomatoes",
      "description": "Organic, farm-fresh tomatoes",
      "price": 45.50,
      "category": "Vegetables",
      "image": "https://cloudinary.com/...",
      "stock": 150,
      "expiryDate": "2026-04-18T00:00:00.000Z",
      "unit": "kg",
      "rating": 4.5,
      "createdAt": "2026-03-18T10:30:00.000Z"
    }
  ]
}
```

---

## 7. Get Product by ID
**Endpoint:** `GET /products/:id`  
**Access:** Public  
**Description:** Get detailed product information

**URL Params:**
```
/products/507f1f77bcf86cd799439012
```

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Fresh Tomatoes",
    "description": "Organic, farm-fresh tomatoes",
    "price": 45.50,
    "category": "Vegetables",
    "image": "https://cloudinary.com/...",
    "stock": 150,
    "expiryDate": "2026-04-18T00:00:00.000Z",
    "unit": "kg",
    "rating": 4.5,
    "reviews": [],
    "createdAt": "2026-03-18T10:30:00.000Z"
  }
}
```

---

## 8. Get Products by Category
**Endpoint:** `GET /products/category/:category`  
**Access:** Public  
**Description:** Get products of specific category

**Valid Categories:**
```
Vegetables, Fruits, Dairy, Grains, Oils, Spices, Beverages, Snacks, Frozen, Other
```

**Success Response (200):**
```json
{
  "success": true,
  "count": 12,
  "data": [...]
}
```

---

# 🛒 ORDER ENDPOINTS

## 9. Create Order (Customer)
**Endpoint:** `POST /orders`  
**Access:** Protected (Customer)  
**Description:** Place new order + triggers notifications

**Request Body:**
```json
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
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Order created successfully. Notifications sent to admin and customer.",
  "data": {
    "_id": "607f1f77bcf86cd799439020",
    "userId": "507f1f77bcf86cd799439011",
    "items": [
      {
        "_id": "607f1f77bcf86cd799439021",
        "productId": "507f1f77bcf86cd799439012",
        "productName": "Fresh Tomatoes",
        "quantity": 2,
        "price": 45.50,
        "subtotal": 91.00
      }
    ],
    "totalAmount": 140.50,
    "customerDetails": {
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+919876543210",
      "address": "123 Main St",
      "city": "Chennai",
      "postalCode": "600001"
    },
    "orderStatus": "Pending",
    "paymentStatus": "Pending",
    "paymentMethod": "COD",
    "createdAt": "2026-03-18T12:00:00.000Z"
  }
}
```

---

## 10. Get My Orders
**Endpoint:** `GET /orders`  
**Access:** Protected (Customer)  
**Description:** Get all orders of current customer

**Success Response (200):**
```json
{
  "success": true,
  "count": 5,
  "data": [
    {
      "_id": "607f1f77bcf86cd799439020",
      "items": [...],
      "totalAmount": 140.50,
      "orderStatus": "Delivered",
      "createdAt": "2026-03-18T12:00:00.000Z"
    }
  ]
}
```

---

## 11. Get Order by ID
**Endpoint:** `GET /orders/:id`  
**Access:** Protected (Customer or Admin)  
**Description:** Get order details by ID

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "_id": "607f1f77bcf86cd799439020",
    "userId": {...},
    "items": [...],
    "totalAmount": 140.50,
    "customerDetails": {...},
    "orderStatus": "Pending",
    "paymentStatus": "Pending",
    "paymentMethod": "COD",
    "deliveryDate": null,
    "notes": "",
    "createdAt": "2026-03-18T12:00:00.000Z"
  }
}
```

---

# 👨‍💼 ADMIN ENDPOINTS

### All Admin endpoints require:
- **Authentication:** JWT token in Authorization header
- **Authorization:** User role must be 'admin'

---

## 12. Get Admin Dashboard
**Endpoint:** `GET /admin/dashboard`  
**Access:** Protected (Admin)  
**Description:** Get dashboard statistics and insights

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "totalProducts": 150,
    "totalOrders": 250,
    "totalRevenue": 125000.75,
    "pendingOrders": 15,
    "totalCustomers": 500,
    "recentOrders": [
      {
        "_id": "607f1f77bcf86cd799439020",
        "userId": {
          "_id": "507f1f77bcf86cd799439011",
          "name": "John Doe",
          "email": "john@example.com"
        },
        "totalAmount": 140.50,
        "orderStatus": "Pending",
        "createdAt": "2026-03-18T12:00:00.000Z"
      }
    ]
  }
}
```

---

## 13. Create Product (Admin)
**Endpoint:** `POST /admin/products`  
**Access:** Protected (Admin)  
**Description:** Add new product to inventory

**Request Body:**
```json
{
  "name": "Fresh Tomatoes",
  "description": "Organic, farm-fresh red tomatoes",
  "price": 45.50,
  "category": "Vegetables",
  "image": "https://cloudinary-url.jpg",
  "stock": 100,
  "expiryDate": "2026-04-18",
  "unit": "kg"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Product created successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Fresh Tomatoes",
    "price": 45.50,
    "category": "Vegetables",
    "stock": 100,
    "expiryDate": "2026-04-18T00:00:00.000Z",
    "createdBy": "507f1f77bcf86cd799439011",
    "createdAt": "2026-03-18T10:30:00.000Z"
  }
}
```

---

## 14. Get All Products (Admin View)
**Endpoint:** `GET /admin/products`  
**Access:** Protected (Admin)  
**Description:** Get all products with advanced filtering (incl. expired)

**Query Parameters:**
```
?category=Vegetables
?search=tomato
?sortBy=newest (newest, price-low-high, price-high-low, expiring-soon)
?limit=20
?page=1
```

**Success Response (200):**
```json
{
  "success": true,
  "count": 20,
  "total": 150,
  "pages": 8,
  "currentPage": 1,
  "data": [...]
}
```

---

## 15. Update Product (Admin)
**Endpoint:** `PUT /admin/products/:id`  
**Access:** Protected (Admin)  
**Description:** Edit product details

**Request Body:** (All fields optional)
```json
{
  "name": "Fresh Tomatoes - Updated",
  "price": 50.00,
  "stock": 150,
  "expiryDate": "2026-05-18"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Product updated successfully",
  "data": {
    "_id": "507f1f77bcf86cd799439012",
    "name": "Fresh Tomatoes - Updated",
    "price": 50.00,
    "stock": 150,
    ...
  }
}
```

---

## 16. Delete Product (Admin)
**Endpoint:** `DELETE /admin/products/:id`  
**Access:** Protected (Admin)  
**Description:** Remove product from inventory

**Success Response (200):**
```json
{
  "success": true,
  "message": "Product deleted successfully"
}
```

---

## 17. Get All Orders (Admin)
**Endpoint:** `GET /admin/orders`  
**Access:** Protected (Admin)  
**Description:** View all orders with filtering and pagination

**Query Parameters:**
```
?status=Pending (Pending, Packed, Shipped, Delivered, Cancelled)
?sortBy=newest (newest, oldest, highest-amount)
?limit=20
?page=1
```

**Success Response (200):**
```json
{
  "success": true,
  "count": 20,
  "total": 250,
  "pages": 13,
  "currentPage": 1,
  "data": [
    {
      "_id": "607f1f77bcf86cd799439020",
      "userId": {
        "_id": "507f1f77bcf86cd799439011",
        "name": "John Doe",
        "email": "john@example.com",
        "phone": "+919876543210"
      },
      "items": [...],
      "totalAmount": 140.50,
      "orderStatus": "Pending",
      "createdAt": "2026-03-18T12:00:00.000Z"
    }
  ]
}
```

---

## 18. Get Order Details (Admin)
**Endpoint:** `GET /admin/orders/:id`  
**Access:** Protected (Admin)  
**Description:** Get detailed order information

**Success Response (200):**
```json
{
  "success": true,
  "data": {
    "_id": "607f1f77bcf86cd799439020",
    "userId": {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+919876543210",
      "address": "123 Main St"
    },
    "items": [
      {
        "productId": {
          "_id": "507f1f77bcf86cd799439012",
          "name": "Fresh Tomatoes",
          "price": 45.50
        },
        "quantity": 2,
        "subtotal": 91.00
      }
    ],
    "totalAmount": 140.50,
    "customerDetails": {...},
    "orderStatus": "Pending",
    "paymentStatus": "Pending",
    "createdAt": "2026-03-18T12:00:00.000Z"
  }
}
```

---

## 19. Update Order Status (Admin)
**Endpoint:** `PUT /admin/orders/:id/status`  
**Access:** Protected (Admin)  
**Description:** Update order status + send notification

**Request Body:**
```json
{
  "newStatus": "Packed",
  "notes": "Order packed and ready to ship. Tracking: ABC123"
}
```

**Success Response (200):**
```json
{
  "success": true,
  "message": "Order status updated to Packed and customer notified",
  "data": {
    "_id": "607f1f77bcf86cd799439020",
    "orderStatus": "Packed",
    "notes": "Order packed and ready to ship. Tracking: ABC123",
    "deliveryDate": null,
    ...
  }
}
```

**Triggered Notifications:**
- ✉️ Email to customer with status update
- 💬 WhatsApp to customer (if enabled)

---

## 20. Get All Customers (Admin)
**Endpoint:** `GET /admin/customers`  
**Access:** Protected (Admin)  
**Description:** View all registered customers

**Query Parameters:**
```
?search=john (search by name, email, or phone)
?sortBy=newest
?limit=20
?page=1
```

**Success Response (200):**
```json
{
  "success": true,
  "count": 20,
  "total": 500,
  "pages": 25,
  "currentPage": 1,
  "data": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+919876543210",
      "address": "123 Main St",
      "city": "Chennai",
      "role": "customer",
      "createdAt": "2026-03-18T10:30:00.000Z"
    }
  ]
}
```

---

## 21. Create Admin User (Super Admin)
**Endpoint:** `POST /admin/users/create-admin`  
**Access:** Protected (Super Admin only)  
**Description:** Create new admin account

**Request Body:**
```json
{
  "name": "New Admin",
  "email": "newadmin@alagunatchiyaman.com",
  "password": "SecureAdminPassword123!",
  "phone": "+919876543210"
}
```

**Success Response (201):**
```json
{
  "success": true,
  "message": "Admin user created successfully",
  "data": {
    "id": "507f1f77bcf86cd799439015",
    "name": "New Admin",
    "email": "newadmin@alagunatchiyaman.com",
    "role": "admin"
  }
}
```

---

## 22. Get Revenue Statistics (Admin)
**Endpoint:** `GET /admin/stats/revenue`  
**Access:** Protected (Admin)  
**Description:** Get revenue statistics by time period

**Query Parameters:**
```
?period=monthly (daily, monthly, yearly)
```

**Success Response (200):**
```json
{
  "success": true,
  "period": "monthly",
  "data": [
    {
      "_id": "2026-01",
      "total": 50000,
      "count": 100,
      "averageOrderValue": 500
    },
    {
      "_id": "2026-02",
      "total": 75000,
      "count": 150,
      "averageOrderValue": 500
    },
    {
      "_id": "2026-03",
      "total": 60000,
      "count": 120,
      "averageOrderValue": 500
    }
  ]
}
```

---

## 23. Get Category Sales Statistics (Admin)
**Endpoint:** `GET /admin/stats/categories`  
**Access:** Protected (Admin)  
**Description:** Get sales data by product category

**Success Response (200):**
```json
{
  "success": true,
  "data": [
    {
      "_id": "Vegetables",
      "totalSales": 25000,
      "quantitySold": 500,
      "orderCount": 150
    },
    {
      "_id": "Fruits",
      "totalSales": 20000,
      "quantitySold": 350,
      "orderCount": 120
    },
    {
      "_id": "Dairy",
      "totalSales": 18000,
      "quantitySold": 200,
      "orderCount": 80
    }
  ]
}
```

---

# ❌ Error Responses

All errors follow this format:

```json
{
  "success": false,
  "message": "Descriptive error message"
}
```

### HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200 | OK |
| 201 | Created |
| 400 | Bad Request (validation error) |
| 401 | Unauthorized (invalid/missing token) |
| 403 | Forbidden (insufficient permissions) |
| 404 | Not Found |
| 500 | Server Error |

### Common Errors

**Invalid Token:**
```json
{
  "success": false,
  "message": "Not authorized to access this route"
}
```

**Insufficient Permissions:**
```json
{
  "success": false,
  "message": "User role 'customer' is not authorized to access this route"
}
```

**Invalid Input:**
```json
{
  "success": false,
  "message": "Please provide all required fields"
}
```

**Product Not Found:**
```json
{
  "success": false,
  "message": "Product not found"
}
```

**Insufficient Stock:**
```json
{
  "success": false,
  "message": "Insufficient stock for Fresh Tomatoes"
}
```

---

# 📄 Status Codes Reference

**Product Status:** Available / Expired

**Order Status Flow:**
- `Pending` → New order, awaiting packing
- `Packed` → Order packed, ready to ship
- `Shipped` → Order in transit
- `Delivered` → Order delivered
- `Cancelled` → Order cancelled

**Payment Status:**
- `Pending` → Awaiting payment
- `Completed` → Payment received
- `Failed` → Payment failed

---

# 🔄 Complete Request/Response Example

### Creating an Order:

**Request:**
```bash
POST /api/orders HTTP/1.1
Host: localhost:5000
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
Content-Type: application/json

{
  "items": [
    {
      "productId": "507f1f77bcf86cd799439012",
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
}
```

**Response:**
```json
HTTP/1.1 201 Created
Content-Type: application/json

{
  "success": true,
  "message": "Order created successfully. Notifications sent to admin and customer.",
  "data": {
    "_id": "607f1f77bcf86cd799439020",
    "userId": "507f1f77bcf86cd799439011",
    "items": [
      {
        "_id": "607f1f77bcf86cd799439021",
        "productId": "507f1f77bcf86cd799439012",
        "productName": "Fresh Tomatoes",
        "quantity": 2,
        "price": 45.50,
        "subtotal": 91.00
      }
    ],
    "totalAmount": 91.00,
    "customerDetails": {
      "name": "John Doe",
      "email": "john@example.com",
      "phone": "+919876543210",
      "address": "123 Main St",
      "city": "Chennai",
      "postalCode": "600001"
    },
    "orderStatus": "Pending",
    "paymentStatus": "Pending",
    "paymentMethod": "COD",
    "createdAt": "2026-03-18T12:00:00.000Z",
    "updatedAt": "2026-03-18T12:00:00.000Z"
  }
}
```

---

**Version:** 1.0.0  
**Last Updated:** March 2026  
**Maintained by:** Sri Alagunatchiyaman Stores Dev Team
