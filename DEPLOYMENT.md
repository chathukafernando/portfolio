# Deployment Guide

## Backend Deployment

### Option 1: Heroku

1. Install Heroku CLI
2. Login: `heroku login`
3. Create app: `heroku create your-portfolio-api`
4. Set environment variables:
   ```bash
   heroku config:set MONGODB_URI=your-mongodb-uri
   heroku config:set JWT_SECRET=your-secret
   ```
5. Deploy:
   ```bash
   git push heroku main
   ```

### Option 2: DigitalOcean

1. Create a Droplet (Ubuntu)
2. Install Node.js and MongoDB
3. Clone repository
4. Install dependencies: `npm install`
5. Set up PM2: `pm2 start server.js`
6. Configure Nginx as reverse proxy

### Option 3: Railway

1. Connect GitHub repository
2. Select backend folder
3. Add environment variables
4. Deploy automatically

## Frontend Deployment

### Option 1: Netlify

1. Build the app: `npm run build`
2. Drag and drop `build` folder to Netlify
3. Or connect GitHub repository
4. Set environment variables in Netlify dashboard

### Option 2: Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow prompts
4. Set environment variables in Vercel dashboard

### Option 3: GitHub Pages

1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to package.json:
   ```json
   "homepage": "https://yourusername.github.io/portfolio",
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d build"
   }
   ```
3. Deploy: `npm run deploy`

## MongoDB Atlas Setup

1. Create account at mongodb.com/cloud/atlas
2. Create a free cluster
3. Add database user
4. Whitelist IP (0.0.0.0/0 for all)
5. Get connection string
6. Replace in backend .env

## Environment Variables Checklist

### Backend (.env)
- PORT
- MONGODB_URI
- JWT_SECRET
- NODE_ENV=production

### Frontend (.env)
- REACT_APP_API_URL

## Post-Deployment

1. Test all API endpoints
2. Verify authentication
3. Test file uploads
4. Check CORS settings
5. Monitor logs for errors
6. Set up SSL/HTTPS
7. Configure custom domain

## SSL/HTTPS Setup

### Netlify/Vercel
- Automatic HTTPS

### Custom Server
1. Get SSL certificate (Let's Encrypt)
2. Configure Nginx/Apache
3. Redirect HTTP to HTTPS

## Monitoring

- Backend: PM2 logs, Heroku logs
- Frontend: Browser console, Sentry
- Database: MongoDB Atlas monitoring

## Backup Strategy

1. Automated MongoDB backups
2. Code in Git repository
3. Uploaded files backup
4. Environment variables documented
