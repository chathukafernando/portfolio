# 🎯 Full-Featured Portfolio Web Application

A complete, professional portfolio management system with a powerful admin panel and beautiful public-facing site. Perfect for Software QA Engineers and other tech professionals.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Running Locally](#running-locally)
- [Deployment](#deployment)
- [Usage Guide](#usage-guide)
- [API Documentation](#api-documentation)

## ✨ Features

### Admin Panel (Private Access)
- 🔐 **Secure Authentication** - JWT-based login system
- 📊 **Dashboard** - Overview with statistics
- 👤 **About Me Management** - Edit profile, bio, photo, highlights, and resume
- 💼 **Projects Management** - Full CRUD operations for projects
- ⚡ **Skills Management** - Categorized skills with proficiency levels
- 🎓 **Certifications** - Manage professional certifications
- 📧 **Contact Info** - Update contact details and social links
- 💬 **Messages** - View and manage contact form submissions
- 📱 **Responsive Design** - Works on all devices

### Public Portfolio Site
- 🏠 **Hero Section** - Eye-catching introduction
- 👨‍💻 **About Section** - Professional bio and highlights
- 🚀 **Projects Showcase** - Display your work with details
- 📊 **Skills Display** - Interactive skill bars with categories
- 🏆 **Certifications** - Professional achievements
- 📞 **Contact Form** - Let visitors reach out
- 🎨 **Modern UI/UX** - Clean design with animations
- 📱 **Fully Responsive** - Mobile, tablet, and desktop
- ⚡ **SEO-Friendly** - Optimized for search engines

## 🛠️ Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM
- **JWT** - Authentication
- **Multer** - File uploads
- **bcryptjs** - Password hashing

### Frontend (Admin Panel & Public Site)
- **React** - UI library
- **React Router** - Navigation
- **Axios** - HTTP client
- **React Toastify** - Notifications
- **CSS3** - Styling with animations

## 📁 Project Structure

```
portfolio-app/
├── backend/                    # Backend API
│   ├── models/                # MongoDB models
│   │   ├── User.js
│   │   ├── About.js
│   │   ├── Project.js
│   │   ├── Skill.js
│   │   ├── Certification.js
│   │   ├── ContactInfo.js
│   │   └── ContactMessage.js
│   ├── routes/                # API routes
│   │   ├── auth.js
│   │   ├── about.js
│   │   ├── projects.js
│   │   ├── skills.js
│   │   ├── certifications.js
│   │   ├── contact.js
│   │   └── upload.js
│   ├── middleware/            # Custom middleware
│   │   └── auth.js
│   ├── uploads/               # Uploaded files
│   ├── scripts/               # Utility scripts
│   │   └── seed.js
│   ├── server.js              # Entry point
│   ├── package.json
│   └── .env.example
│
├── admin-panel/               # Admin interface
│   ├── public/
│   └── src/
│       ├── components/        # React components
│       │   ├── Login.js
│       │   ├── Layout.js
│       │   ├── Dashboard.js
│       │   ├── AboutManager.js
│       │   ├── ProjectsManager.js
│       │   ├── SkillsManager.js
│       │   ├── CertificationsManager.js
│       │   ├── ContactManager.js
│       │   └── MessagesManager.js
│       ├── utils/
│       │   └── api.js
│       ├── App.js
│       └── index.js
│
└── public-site/               # Public portfolio
    ├── public/
    └── src/
        ├── components/        # React components
        │   ├── Navbar.js
        │   ├── Hero.js
        │   ├── About.js
        │   ├── Projects.js
        │   ├── Skills.js
        │   ├── Certifications.js
        │   ├── Contact.js
        │   └── Footer.js
        ├── utils/
        │   └── api.js
        ├── App.js
        └── index.js
```

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **MongoDB** (v4.4 or higher) - [Download](https://www.mongodb.com/try/download/community)
- **npm** or **yarn** - Comes with Node.js

## 🚀 Installation

### 1. Clone or Extract the Project

```bash
cd portfolio-app
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Install Admin Panel Dependencies

```bash
cd ../admin-panel
npm install
```

### 4. Install Public Site Dependencies

```bash
cd ../public-site
npm install
```

### 5. Configure Environment Variables

#### Backend (.env)
```bash
cd ../backend
cp .env.example .env
```

Edit `backend/.env`:
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/portfolio
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
```

#### Admin Panel (.env)
```bash
cd ../admin-panel
cp .env.example .env
```

Content:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

#### Public Site (.env)
```bash
cd ../public-site
cp .env.example .env
```

Content:
```env
REACT_APP_API_URL=http://localhost:5000/api
```

### 6. Seed the Database (Optional but Recommended)

This creates sample data and an admin user:

```bash
cd ../backend
npm run seed
```

**Default Admin Credentials:**
- Email: `admin@portfolio.com`
- Password: `admin123`

⚠️ **IMPORTANT:** Change these credentials after first login!

## 💻 Running Locally

You'll need to run three separate processes:

### Terminal 1 - Backend Server

```bash
cd backend
npm run dev
```

Backend runs on: `http://localhost:5000`

### Terminal 2 - Admin Panel

```bash
cd admin-panel
npm start
```

Admin Panel runs on: `http://localhost:3001`

### Terminal 3 - Public Portfolio Site

```bash
cd public-site
npm start
```

Public Site runs on: `http://localhost:3000`

## 🌐 Accessing the Applications

- **Public Portfolio:** http://localhost:3000
- **Admin Panel:** http://localhost:3001
- **Backend API:** http://localhost:5000

## 📖 Usage Guide

### Admin Panel

1. **Login**
   - Navigate to http://localhost:3001
   - Use credentials: `admin@portfolio.com` / `admin123`

2. **Dashboard**
   - View statistics and quick actions

3. **Manage About Me**
   - Update your name, tagline, and description
   - Upload profile photo
   - Add key highlights
   - Upload resume (PDF)

4. **Manage Projects**
   - Add new projects with title, description, role
   - List technologies used
   - Mark featured projects
   - Add project and GitHub links

5. **Manage Skills**
   - Categorize skills (QA, Automation, Programming, Cloud, Tools)
   - Set proficiency levels (0-100%)
   - Organize by category

6. **Manage Certifications**
   - Add certification details
   - Include issuing authority
   - Set issue and expiry dates
   - Add credential ID and verification link

7. **Update Contact Info**
   - Set email, phone, location
   - Add LinkedIn, GitHub, Twitter links
   - Enable/disable contact form

8. **View Messages**
   - Read messages from contact form
   - Mark as read
   - Delete messages

### Public Portfolio

Visitors can:
- View your profile and bio
- Browse your projects
- See your skills and proficiency levels
- View your certifications
- Contact you via the form
- Download your resume

## 🚀 Deployment

### Backend Deployment (Heroku, DigitalOcean, AWS)

1. **Set environment variables:**
   ```
   PORT=5000
   MONGODB_URI=your-production-mongodb-uri
   JWT_SECRET=your-secure-jwt-secret
   ```

2. **Build and deploy:**
   ```bash
   cd backend
   npm install --production
   node server.js
   ```

### Frontend Deployment (Netlify, Vercel, GitHub Pages)

#### Admin Panel

1. **Build:**
   ```bash
   cd admin-panel
   npm run build
   ```

2. **Set environment variable:**
   ```
   REACT_APP_API_URL=https://your-backend-url.com/api
   ```

3. **Deploy `build` folder**

#### Public Site

1. **Build:**
   ```bash
   cd public-site
   npm run build
   ```

2. **Set environment variable:**
   ```
   REACT_APP_API_URL=https://your-backend-url.com/api
   ```

3. **Deploy `build` folder**

### MongoDB Atlas (Cloud Database)

1. Create free account at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Create a cluster
3. Get connection string
4. Update `MONGODB_URI` in backend `.env`

### Deployment Platforms

#### Backend Options:
- **Heroku** - Easy deployment with Git
- **DigitalOcean** - VPS with full control
- **AWS EC2** - Scalable cloud hosting
- **Railway** - Modern deployment platform

#### Frontend Options:
- **Netlify** - Best for static sites, easy CI/CD
- **Vercel** - Excellent for React apps
- **GitHub Pages** - Free hosting for public repos
- **AWS S3 + CloudFront** - Enterprise solution

## 📚 API Documentation

### Authentication

**POST** `/api/auth/register`
- Register new admin user

**POST** `/api/auth/login`
- Login and get JWT token

**GET** `/api/auth/me`
- Get current user (requires auth)

### About

**GET** `/api/about`
- Get about information (public)

**PUT** `/api/about`
- Update about information (requires auth)

### Projects

**GET** `/api/projects`
- Get all projects (public)

**GET** `/api/projects/:id`
- Get single project (public)

**POST** `/api/projects`
- Create project (requires auth)

**PUT** `/api/projects/:id`
- Update project (requires auth)

**DELETE** `/api/projects/:id`
- Delete project (requires auth)

### Skills

**GET** `/api/skills`
- Get all skills (public)

**GET** `/api/skills/category/:category`
- Get skills by category (public)

**POST** `/api/skills`
- Create skill (requires auth)

**PUT** `/api/skills/:id`
- Update skill (requires auth)

**DELETE** `/api/skills/:id`
- Delete skill (requires auth)

### Certifications

**GET** `/api/certifications`
- Get all certifications (public)

**POST** `/api/certifications`
- Create certification (requires auth)

**PUT** `/api/certifications/:id`
- Update certification (requires auth)

**DELETE** `/api/certifications/:id`
- Delete certification (requires auth)

### Contact

**GET** `/api/contact/info`
- Get contact information (public)

**PUT** `/api/contact/info`
- Update contact information (requires auth)

**POST** `/api/contact/message`
- Submit contact form (public)

**GET** `/api/contact/messages`
- Get all messages (requires auth)

**DELETE** `/api/contact/messages/:id`
- Delete message (requires auth)

### File Upload

**POST** `/api/upload/single`
- Upload single file (requires auth)

**POST** `/api/upload/multiple`
- Upload multiple files (requires auth)

**DELETE** `/api/upload/:filename`
- Delete file (requires auth)

## 🔒 Security Notes

1. **Change default credentials** after first login
2. **Use strong JWT secret** in production
3. **Enable HTTPS** for production
4. **Implement rate limiting** for APIs
5. **Validate all inputs** on backend
6. **Use environment variables** for sensitive data
7. **Keep dependencies updated**

## 🐛 Troubleshooting

### MongoDB Connection Error
```
Error: connect ECONNREFUSED 127.0.0.1:27017
```
**Solution:** Ensure MongoDB is running:
```bash
# Windows
mongod

# Mac/Linux
sudo systemctl start mongod
```

### Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::5000
```
**Solution:** Change port in `.env` or kill process:
```bash
# Find process
lsof -ti:5000

# Kill process
kill -9 <PID>
```

### CORS Errors
**Solution:** Backend already configured with CORS. Ensure API URLs match in frontend `.env` files.

## 📝 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Feel free to fork, modify, and use this project for your own portfolio!

## 📞 Support

For issues or questions, please check the troubleshooting section or review the code comments.

---

**Built with ❤️ for QA Engineers and Tech Professionals**

Made with React, Node.js, Express, and MongoDB
