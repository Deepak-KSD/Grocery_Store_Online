# Configuration Guide

Complete guide for configuring the Sri Alagunatchiyaman Stores application.

## 🔧 Environment Variables Configuration

### Backend Configuration (.env)

Create a `.env` file in the `backend` folder:

```bash
# MongoDB Configuration
MONGODB_URI=mongodb://localhost:27017/grocery-store

# For MongoDB Atlas (Cloud):
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/grocery-store?retryWrites=true&w=majority

# JWT Configuration
JWT_SECRET=your_super_secret_jwt_key_min_32_characters

# Server Configuration
PORT=5000
NODE_ENV=development

# Frontend URL (for CORS)
FRONTEND_URL=http://localhost:3000

# Cloudinary Configuration (Optional - for image uploads)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email Configuration (Optional - for notifications)
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_password

# WhatsApp Configuration (Optional - for order notifications)
WHATSAPP_BUSINESS_PHONE_NUMBER_ID=your_phone_number_id
WHATSAPP_BUSINESS_ACCOUNT_ID=your_account_id
WHATSAPP_BUSINESS_ACCESS_TOKEN=your_access_token
```

### Frontend Configuration (.env)

Create a `.env` file in the `frontend` folder:

```bash
# API URL
REACT_APP_API_URL=http://localhost:5000/api

# For production:
# REACT_APP_API_URL=https://your-backend-domain.com/api

# Optional: Google Analytics ID
# REACT_APP_GOOGLE_ANALYTICS_ID=G-XXXXXX

# Optional: Environment
# REACT_APP_ENV=development
```

## 📦 Optional Features Configuration

### 1. Cloudinary Image Upload

#### Setup Steps:
1. Go to https://cloudinary.com
2. Sign up for free account
3. Get your credentials from Dashboard
4. Add to backend `.env`:
   ```
   CLOUDINARY_CLOUD_NAME=xxxxx
   CLOUDINARY_API_KEY=xxxxx
   CLOUDINARY_API_SECRET=xxxxx
   ```

#### Usage in Backend:
```javascript
const cloudinary = require('cloudinary').v2;
const upload = require('multer');

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});
```

### 2. Email Notifications

#### Gmail Setup:
1. Go to myaccount.google.com
2. Security → 2-Step Verification (enable)
3. App passwords → Create app password
4. Add to backend `.env`:
   ```
   EMAIL_SERVICE=gmail
   EMAIL_USER=your_email@gmail.com
   EMAIL_PASSWORD=app_password_from_gmail
   ```

#### Usage:
```javascript
const nodemailer = require('nodemailer');

const transporter = nodemailer.createTransport({
  service: process.env.EMAIL_SERVICE,
  auth: {
    user: process.env.EMAIL_USER,
    pass: process.env.EMAIL_PASSWORD,
  },
});

// Send email on order
await transporter.sendMail({
  from: process.env.EMAIL_USER,
  to: order.customerDetails.email,
  subject: 'Order Confirmation',
  html: '<h1>Thank you for your order!</h1>',
});
```

### 3. WhatsApp Notifications (Business API)

#### Setup Steps:
1. Get Business Account: https://developers.facebook.com/
2. Create WhatsApp Business App
3. Get Phone Number ID and Access Token
4. Add to backend `.env`:
   ```
   WHATSAPP_BUSINESS_PHONE_NUMBER_ID=xxxxx
   WHATSAPP_BUSINESS_ACCESS_TOKEN=xxxxx
   ```

#### Usage Example:
```javascript
const axios = require('axios');

const sendWhatsAppNotification = async (phoneNumber, message) => {
  try {
    await axios.post(
      `https://graph.instagram.com/v12.0/${process.env.WHATSAPP_BUSINESS_PHONE_NUMBER_ID}/messages`,
      {
        messaging_product: 'whatsapp',
        recipient_type: 'individual',
        to: phoneNumber,
        type: 'text',
        text: { body: message },
      },
      {
        headers: {
          Authorization: `Bearer ${process.env.WHATSAPP_BUSINESS_ACCESS_TOKEN}`,
        },
      }
    );
  } catch (error) {
    console.error('WhatsApp error:', error);
  }
};
```

## 🗄️ MongoDB Atlas Cloud Setup

### Step 1: Create Account
1. Go to https://www.mongodb.com/cloud/atlas
2. Create account and verify email
3. Create organization (optional)

### Step 2: Create Project
1. Click "New Project"
2. Name it "grocery-store"
3. Create project

### Step 3: Build a Cluster
1. Click "Build a Database"
2. Choose free tier (M0)
3. Select cloud provider and region
4. Click "Create Cluster"

### Step 4: Create Database User
1. Go to "Database Access"
2. Click "Add New Database User"
3. Set:
   - Username: `grocery_admin`
   - Password: Generate strong password
4. Click "Add User"

### Step 5: Setup Network Access
1. Go to "Network Access"
2. Click "Add IP Address"
3. For development: Add your IP
4. For production: Add server IP or use 0.0.0.0/0 with caution
5. Click "Confirm"

### Step 6: Get Connection String
1. Click "Databases" in top menu
2. Click "Connect" on your cluster
3. Select "Connect Your Application"
4. Choose Node.js driver
5. Copy connection string
6. Update in backend `.env`:
   ```
   MONGODB_URI=mongodb+srv://grocery_admin:password@cluster.mongodb.net/grocery-store?retryWrites=true&w=majority
   ```

## 🎨 Tailwind CSS Configuration

### Customization (frontend/tailwind.config.js)

```javascript
module.exports = {
  content: [
    "./src/**/*.{js,jsx,ts,tsx}",
  ],
  theme: {
    extend: {
      colors: {
        // Customize colors
        primary: '#10b981', // Green
        secondary: '#f59e0b', // Amber
        accent: '#ef4444', // Red
        // Add more colors
        custom: '#your-color',
      },
      fontFamily: {
        // Add custom fonts
        sans: ['Poppins', 'sans-serif'],
      },
      spacing: {
        // Add custom spacing
      },
    },
  },
  plugins: [],
}
```

### Update CSS Variables
In `frontend/src/index.css`:

```css
:root {
  --primary-color: #10b981;
  --secondary-color: #f59e0b;
  --accent-color: #ef4444;
}

body {
  font-family: 'Your Font', sans-serif;
}
```

## 🔐 Security Configuration

### JWT Secret Generation
```bash
# Generate secure random string
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Copy output to JWT_SECRET in .env
JWT_SECRET=generated_random_string_here
```

### CORS Configuration
In `backend/server.js`:

```javascript
app.use(cors({
  origin: process.env.FRONTEND_URL,
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  allowedHeaders: ['Content-Type', 'Authorization'],
}));
```

### Helmet for Security Headers
```bash
npm install helmet
```

```javascript
const helmet = require('helmet');
app.use(helmet());
```

### Rate Limiting
```bash
npm install express-rate-limit
```

```javascript
const rateLimit = require('express-rate-limit');

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100 // limit each IP to 100 requests per windowMs
});

app.use(limiter);
```

## 📊 Database Indexing (Performance)

Add to `backend/models/Product.js`:

```javascript
productSchema.index({ name: 'text', description: 'text' });
productSchema.index({ category: 1 });
productSchema.index({ expiryDate: 1 });
productSchema.index({ price: 1 });
```

Add to `backend/models/User.js`:

```javascript
userSchema.index({ email: 1 });
userSchema.index({ role: 1 });
```

Add to `backend/models/Order.js`:

```javascript
orderSchema.index({ userId: 1 });
orderSchema.index({ orderStatus: 1 });
orderSchema.index({ createdAt: -1 });
```

## 🚀 Production Configuration

### Backend `.env` (Production)
```bash
MONGODB_URI=mongodb+srv://user:pass@production-cluster.mongodb.net/grocery-store
JWT_SECRET=use_a_very_long_random_string_from_crypto
PORT=10000
NODE_ENV=production
FRONTEND_URL=https://your-production-domain.com

# Enable compression
COMPRESSION=true

# HTTPS configuration
HTTPS=true
```

### Frontend `.env.production` (Production)
```bash
REACT_APP_API_URL=https://your-api-domain.com/api
REACT_APP_ENV=production
# Disable console logs in production
GENERATE_SOURCEMAP=false
```

## ✅ Configuration Checklist

- [ ] MongoDB URI configured
- [ ] JWT secret set (32+ characters)
- [ ] Frontend URL configured in CORS
- [ ] NODE_ENV set to development/production
- [ ] Optional: Cloudinary credentials added
- [ ] Optional: Email configuration added
- [ ] Optional: WhatsApp configuration added
- [ ] API URL configured in frontend
- [ ] All sensitive data in .env (not hardcoded)
- [ ] .env added to .gitignore

## 🔍 Verify Configuration

```bash
# Backend - Check if .env is loaded
node -e "require('dotenv').config(); console.log(process.env.JWT_SECRET ? '✓ JWT_SECRET configured' : '✗ JWT_SECRET missing')"

# Frontend - Check API URL
grep -r "REACT_APP_API_URL" frontend/.env
```

## 📞 Configuration Support

If you need help:
1. Check the example .env files (.env.example)
2. Review service documentation (Cloudinary, MongoDB Atlas, etc.)
3. Check console output for configuration errors
4. Review environment variables in hosting provider dashboard

---

**All configured? Let's go! 🚀**
