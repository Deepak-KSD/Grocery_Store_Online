# Deployment Guide

Complete step-by-step guide to deploy the Sri Alagunatchiyaman Stores e-commerce application.

## Table of Contents
1. [Backend Deployment (Render/Railway)](#backend-deployment)
2. [Frontend Deployment (Vercel)](#frontend-deployment)
3. [Database Setup (MongoDB Atlas)](#database-setup)
4. [Environment Configuration](#environment-configuration)
5. [Post-Deployment Testing](#post-deployment-testing)

---

## Backend Deployment

### Option A: Deploy on Render

#### Prerequisites
- Render account (https://render.com)
- GitHub account with repository

#### Step 1: Push Backend to GitHub
```bash
# Navigate to backend folder
cd backend

# Initialize git (if not already done)
git init
git add .
git commit -m "Initial commit: Backend setup"
git remote add origin https://github.com/yourusername/grocery-store-backend.git
git push -u origin main
```

#### Step 2: Connect Render
1. Go to Render dashboard (https://dashboard.render.com)
2. Click "New +" → Select "Web Service"
3. Connect your GitHub repository
4. Configure the service:
   - **Name:** `grocery-store-api`
   - **Environment:** `Node`
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Region:** Choose closest to your users

#### Step 3: Add Environment Variables
1. In Render dashboard, go to "Environment"
2. Add these variables:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/grocery-store?retryWrites=true&w=majority
   JWT_SECRET=your_very_secure_random_key_here
   NODE_ENV=production
   FRONTEND_URL=https://your-frontend-url.vercel.app
   PORT=10000
   ```

#### Step 4: Deploy
- Click "Deploy"
- Wait for deployment to complete
- Your backend URL: `https://grocery-store-api.onrender.com`

### Option B: Deploy on Railway

#### Step 1: Install Railway CLI
```bash
npm install -g railway
```

#### Step 2: Login & Initialize
```bash
railway login
railway init
```

#### Step 3: Connect MongoDB
```bash
railway add
# Select MongoDB plugin
```

#### Step 4: Set Environment Variables
```bash
railway variables set MONGODB_URI=your_mongodb_uri
railway variables set JWT_SECRET=your_secret_key
```

#### Step 5: Deploy
```bash
railway up
```

---

## Frontend Deployment

### Deploy on Vercel (Recommended)

#### Prerequisites
- Vercel account (https://vercel.com)
- GitHub repository

#### Step 1: Push Frontend to GitHub
```bash
cd frontend

git init
git add .
git commit -m "Initial commit: Frontend setup"
git remote add origin https://github.com/yourusername/grocery-store-frontend.git
git push -u origin main
```

#### Step 2: Connect Vercel
1. Go to Vercel (https://vercel.com)
2. Click "Import Project"
3. Select your GitHub repository
4. Configure:
   - **Framework:** React
   - **Root Directory:** `frontend/`
   - **Build Command:** `npm run build`
   - **Output Directory:** `build`

#### Step 3: Add Environment Variables
In Vercel dashboard:
1. Go to "Settings" → "Environment Variables"
2. Add:
   ```
   REACT_APP_API_URL=https://your-backend-url.onrender.com/api
   ```

#### Step 4: Deploy
- Click "Deploy"
- Vercel will automatically build and deploy
- Your frontend URL: `https://your-project.vercel.app`

#### Step 5: Configure Deployment
1. Add custom domain (optional)
2. Configure analytics
3. Set up CI/CD pipeline

---

## Database Setup

### MongoDB Atlas (Cloud)

#### Step 1: Create MongoDB Atlas Account
1. Go to https://www.mongodb.com/cloud/atlas
2. Sign up and create account
3. Create organization and project

#### Step 2: Create Cluster
1. Click "Create" a database cluster
2. Choose:
   - **Provider:** AWS/Google Cloud (choose based on your backend region)
   - **Region:** `ap-south-1` (for India) or closest region
   - **Cluster Tier:** M0 (Free) for testing
3. Click "Create"

#### Step 3: Configure Access
1. Go to "Database Access" → "Add New Database User"
2. Add username and strong password
3. Note: `mongodb+srv://username:password@cluster.mongodb.net/`

#### Step 4: Configure Network Access
1. Go to "Network Access" → "Add IP Address"
2. Add:
   - Your IP address
   - `0.0.0.0/0` (Allow all - for testing only, restrict in production)

#### Step 5: Get Connection String
1. Click "Connect" on your cluster
2. Choose "Connect your application"
3. Copy connection string: 
   ```
   mongodb+srv://username:password@cluster.mongodb.net/grocery-store?retryWrites=true&w=majority
   ```

#### Step 6: Initial Data Setup
```bash
# In your backend folder
npm install mongodb

# Run this script to insert initial data
node scripts/seedDatabase.js
```

---

## Environment Configuration

### Backend Production Environment
```env
# .env (Private - Never commit to Git)
MONGODB_URI=mongodb+srv://user:pass@cluster.mongodb.net/grocery-store
JWT_SECRET=use_a_very_long_random_string_min_32_chars
PORT=10000
NODE_ENV=production
FRONTEND_URL=https://your-frontend-domain.vercel.app

# Optional: Cloudinary for image uploads
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Optional: Email configuration
EMAIL_SERVICE=gmail
EMAIL_USER=your_email@gmail.com
EMAIL_PASSWORD=your_app_specific_password
```

### Frontend Production Environment
```env
# .env.local (Never commit to Git)
REACT_APP_API_URL=https://your-backend-domain.com/api
```

---

## Post-Deployment Testing

### Test Checklist

#### 1. Health Check
```bash
curl https://your-backend-url/api/health
# Should return: { success: true, message: "Server is running" }
```

#### 2. Database Connection
- Try to register a new user
- Check MongoDB Atlas to verify user is created

#### 3. Authentication Flow
```bash
# Register
curl -X POST https://your-backend-url/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"name":"Test","email":"test@example.com","password":"test123","confirmPassword":"test123"}'

# Login and copy token
curl -X POST https://your-backend-url/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"test@example.com","password":"test123"}'

# Get current user
curl -H "Authorization: Bearer YOUR_TOKEN" \
  https://your-backend-url/api/auth/me
```

#### 4. CORS Testing
Open browser console and test:
```javascript
fetch('https://your-backend-url/api/products')
  .then(res => res.json())
  .then(data => console.log(data))
```

#### 5. Frontend Testing
1. Open frontend URL
2. Register/Login
3. Browse products
4. Add to cart
5. Checkout
6. Verify order in admin dashboard

#### 6. Admin Panel Testing
1. Login as admin
2. Add a product
3. Edit product
4. View orders
5. Update order status

---

## Troubleshooting Deployment

### Backend Issues

#### "Cannot connect to MongoDB"
- Verify connection string in environment variables
- Check IP whitelist in MongoDB Atlas
- Ensure cluster is running

#### "PORT already in use"
- Change PORT variable to different port
- Or kill process using the port

#### "CORS Error"
- Verify FRONTEND_URL matches actual frontend URL
- Check case sensitivity

#### "JWT decode error"
- Ensure JWT_SECRET is same in both environments
- Check token format: `Bearer {token}`

### Frontend Issues

#### "API call fails"
- Check REACT_APP_API_URL is correct
- Open Network tab in DevTools
- Verify backend is running

#### "Page refresh loses cart data"
- Check localStorage is enabled
- Verify browser privacy settings

#### "Static assets 404"
- Check build output directory
- Verify public folder is deployed

---

## SSL/HTTPS Configuration

### Render & Vercel
- Automatically provides SSL certificates
- Redirects HTTP to HTTPS

### Custom Domain
1. In Vercel: Settings → Domains
2. Add CNAME record to DNS:
   ```
   your-domain.com → cname.vercel.app
   ```

---

## Performance Optimization

### Backend
```javascript
// Enable compression
const compression = require('compression');
app.use(compression());

// Add caching headers
app.use((req, res, next) => {
  res.setHeader('Cache-Control', 'public, max-age=86400');
  next();
});
```

### Frontend
1. Enable lazy loading for routes
2. Optimize images
3. Minify CSS/JS (automatic with `npm run build`)
4. Use CDN for static assets

---

## Monitoring & Maintenance

### Monitor Uptime
- Render: Built-in monitoring
- Vercel: Analytics dashboard
- Use external services: UptimeRobot, StatusPage

### View Logs
```bash
# Render
render logs -i <instance-id>

# View frontend errors
In Vercel: Analytics → Web Vitals
```

### Database Maintenance
- Regular backups (MongoDB Atlas automatic)
- Monitor data storage
- Clean up old orders (optional)

### Security Updates
- Keep dependencies updated
  ```bash
  npm audit
  npm audit fix
  ```
- Update environment variables regularly
- Rotate JWT secret periodically

---

## Success Indicators

✅ Backend API responding with status 200
✅ Frontend loading without errors
✅ User registration working
✅ Products displaying with images
✅ Cart functionality working
✅ Orders saving to database
✅ Admin panel accessible and functional
✅ Performance metrics acceptable

---

## Common Production URLs

After deployment, your URLs should look like:
- **Backend API:** `https://grocery-store-api.onrender.com/api`
- **Frontend:** `https://grocery-store.vercel.app`
- **MongoDB:** `mongodb+srv://cluster.mongodb.net/`

---

## Support During Deployment

If you encounter issues:
1. Check service status pages
2. Review environment variables
3. Check application logs
4. Verify all prerequisites are met
5. Contact hosting provider support

---

**Congratulations! Your e-commerce platform is now live! 🚀**
