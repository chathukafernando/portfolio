# GitHub Pages Deployment Guide

## Important Note
GitHub Pages can only host **static websites** (HTML, CSS, JavaScript). Your backend Node.js server needs a different hosting service.

## Hosting Solution

### 1. Frontend Sites (GitHub Pages) ✅
- **Public Site**: Your portfolio website
- **Admin Panel**: Your admin dashboard

### 2. Backend API (Alternative Service) ⚠️
Since GitHub Pages doesn't support Node.js, host your backend on:
- **Render.com** (Free tier, recommended)
- **Railway.app** (Free tier)
- **Heroku** (Paid)

---

## Step-by-Step Deployment

### Part 1: Setup GitHub Repository

```bash
# 1. Initialize git (if not already done)
cd d:\QA\2025\js\portfolio-app
git init

# 2. Create GitHub repository
# Go to github.com and create a new repository named "portfolio-app"

# 3. Add and commit your code
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/yourusername/portfolio-app.git
git push -u origin main
```

### Part 2: Deploy Backend to Render.com

1. Go to [render.com](https://render.com) and sign up
2. Click "New +" → "Web Service"
3. Connect your GitHub repository
4. Configure:
   - **Name**: portfolio-backend
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
   - **Environment Variables**:
     - `JWT_SECRET` = `your-secret-key-here`
5. Click "Create Web Service"
6. Copy your backend URL (e.g., `https://portfolio-backend.onrender.com`)

### Part 3: Update Frontend API URLs

Before deploying frontends, update the API URLs:

**public-site/.env.production** (create this file):
```
REACT_APP_API_URL=https://your-backend-url.onrender.com/api
```

**admin-panel/.env.production** (create this file):
```
REACT_APP_API_URL=https://your-backend-url.onrender.com/api
```

### Part 4: Deploy Public Site to GitHub Pages

```bash
# 1. Install gh-pages package
cd public-site
npm install --save-dev gh-pages

# 2. Update homepage in package.json
# Replace "yourusername" with your actual GitHub username
# "homepage": "https://yourusername.github.io/portfolio-app"

# 3. Deploy
npm run deploy
```

Your public site will be live at: `https://yourusername.github.io/portfolio-app`

### Part 5: Deploy Admin Panel to GitHub Pages

```bash
# 1. Install gh-pages package
cd ../admin-panel
npm install --save-dev gh-pages

# 2. Update homepage in package.json
# Replace "yourusername" with your actual GitHub username
# "homepage": "https://yourusername.github.io/portfolio-admin"

# 3. Create a new GitHub repository named "portfolio-admin"
# (Go to github.com and create it)

# 4. Initialize and deploy
git init
git add .
git commit -m "Initial admin panel"
git branch -M main
git remote add origin https://github.com/yourusername/portfolio-admin.git
git push -u origin main
npm run deploy
```

Your admin panel will be live at: `https://yourusername.github.io/portfolio-admin`

---

## Quick Commands Summary

```bash
# Deploy Public Site
cd public-site
npm install --save-dev gh-pages
npm run deploy

# Deploy Admin Panel (as separate repo)
cd ../admin-panel
npm install --save-dev gh-pages
npm run deploy
```

---

## Alternative: Single Repository Deployment

If you want both sites from one repository:

### Public Site (Main Page)
```bash
cd public-site
npm run deploy
# Will deploy to: https://yourusername.github.io/portfolio-app
```

### Admin Panel (Subdirectory)
Create a new branch `admin-gh-pages`:
```bash
cd admin-panel
npm run build
cd build
git init
git add .
git commit -m "Deploy admin"
git push -f origin HEAD:admin-gh-pages
```

Then in GitHub repo settings:
- Create another GitHub Pages source from `admin-gh-pages` branch
- Access at: Configure manually in repo settings

---

## Update Backend URL

**IMPORTANT**: Before deploying, replace `yourusername` with your GitHub username in:
- `public-site/package.json` → homepage field
- `admin-panel/package.json` → homepage field

And update backend API URL after deploying backend to Render.com.

---

## Testing Your Deployed Sites

1. **Backend**: `https://your-backend.onrender.com/api/health`
2. **Public Site**: `https://yourusername.github.io/portfolio-app`
3. **Admin Panel**: `https://yourusername.github.io/portfolio-admin`

---

## Troubleshooting

### Issue: Blank page after deployment
**Solution**: Check that homepage URL in package.json matches your GitHub Pages URL

### Issue: API calls failing
**Solution**: 
1. Verify backend is running on Render.com
2. Check CORS settings in backend
3. Ensure `.env.production` has correct API URL

### Issue: 404 errors
**Solution**: Add `"homepage": "."` if deploying to subdirectory

---

## Updating Your Sites

```bash
# Update and redeploy public site
cd public-site
# Make your changes
npm run deploy

# Update and redeploy admin panel
cd ../admin-panel
# Make your changes
npm run deploy
```

---

## CORS Configuration

Make sure your backend allows requests from your GitHub Pages URLs.

In `backend/server.js`, update CORS:
```javascript
const cors = require('cors');

app.use(cors({
  origin: [
    'https://yourusername.github.io',
    'http://localhost:3000',
    'http://localhost:3001'
  ]
}));
```

---

## Cost Breakdown

- **GitHub Pages**: FREE ✅
- **Render.com (Backend)**: FREE tier (750 hours/month) ✅
- **Total**: $0/month 🎉

---

## Need Help?

1. Check Render.com logs for backend errors
2. Check browser console for frontend errors
3. Verify all environment variables are set correctly
