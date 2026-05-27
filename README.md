# Student Activity Record System - Setup Guide

## 📋 Project Overview

Student Activity Record System (SARS) is a complete MERN stack application for managing student activities, projects, and portfolios with admin approval system.

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud)
- npm or yarn

### Installation

#### 1. Backend Setup

```bash
cd server
npm install
```

**Configure Environment Variables** - Update `.env`:
```
MONGODB_URI=mongodb://localhost:27017/student-activity
JWT_SECRET=your_super_secret_jwt_key_change_in_production
ADMIN_SECRET=your_admin_secret
PORT=5000
NODE_ENV=development
```

**Start Backend**:
```bash
npm run dev
```

#### Optional: Seed Development Data
```bash
npm run seed
```

This creates test accounts:
- admin@example.com / password
- faculty@example.com / password
- student1@example.com / password
- student2@example.com / password

#### 2. Frontend Setup

```bash
cd client
npm install
```

**Configure Environment Variables** - Update `.env`:
```
REACT_APP_API_URL=http://localhost:5000/api
```

**Start Frontend**:
```bash
npm start
```

The app will run on `http://localhost:3000`

---

## 📁 Project Structure

```
Smart Student Hub/
├── server/                    # Backend (Node.js + Express)
│   ├── config/               # Database configuration
│   ├── models/               # MongoDB schemas
│   ├── controllers/          # Business logic
│   ├── routes/               # API endpoints
│   ├── middleware/           # Auth, upload, error handling
│   ├── utils/                # Helpers and validators
│   ├── uploads/              # File storage
│   └── index.js              # Entry point
│
└── client/                    # Frontend (React)
    ├── src/
    │   ├── components/       # Reusable React components
    │   ├── pages/           # Page components
    │   ├── services/        # API calls & axios config
    │   ├── context/         # Auth context
    │   ├── utils/           # Helpers & constants
    │   ├── styles/          # Tailwind CSS
    │   └── App.js          # Main app component
    └── public/              # Static files
```

---

## 🔑 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `GET /api/auth/logout` - Logout user

### User/Student
- `GET /api/user/profile` - Get profile
- `PUT /api/user/update` - Update profile
- `GET /api/user/stats` - Get user stats
- `PUT /api/user/portfolio/toggle` - Toggle portfolio visibility

### Activities
- `POST /api/activity/add` - Add activity with certificate upload
- `GET /api/activity/my` - Get my activities
- `GET /api/activity/:id` - Get single activity
- `PUT /api/activity/:id` - Update activity
- `DELETE /api/activity/:id` - Delete activity

### Admin
- `GET /api/admin/students` - Get all students
- `GET /api/admin/activities/pending` - Get pending activities
- `PUT /api/admin/activity/:id/approve` - Approve activity
- `PUT /api/admin/activity/:id/reject` - Reject activity
- `GET /api/admin/stats` - Get admin statistics

### Leaderboard
- `GET /api/leaderboard` - Get leaderboard (public)
- `GET /api/leaderboard/rank/:userId` - Get user rank

### Projects
- `GET /api/project` - Get all projects
- `GET /api/project/:id` - Get project details
- `GET /api/project/user/:userId` - Get projects by user
- `POST /api/project/add` - Add new project
- `PUT /api/project/:id` - Update project
- `DELETE /api/project/:id` - Delete project

### Portfolio
- `GET /api/portfolio/:portfolioId` - Get public portfolio

---

## 🎯 Features

### Student Features
✅ Register and login
✅ Add/edit/delete activities with certificate uploads
✅ View dashboard with stats and charts
✅ Track points and ranking
✅ Create and manage projects with full case studies
✅ View leaderboard
✅ Create public portfolio with unique link
✅ Update profile with skills and social links

### Admin Features
✅ Dashboard with statistics
✅ View all students
✅ Approve/reject student activities
✅ Assign points to activities
✅ View pending activity list
✅ Manage students

### Public Features
✅ View public leaderboard
✅ Access public portfolios via unique links
✅ View project details

---

## 🔐 Authentication

The system uses JWT (JSON Web Tokens) for authentication:

1. User registers/logs in
2. Backend returns JWT token
3. Token stored in localStorage
4. Sent in Authorization header for protected routes
5. Token expires in 30 days

---

## 📊 Database Models

### User
- name, email, password (hashed)
- role (student/admin)
- portfolioId (unique)
- isPublic
- points, bio, skills
- socialLinks

### Activity
- studentId (ref User)
- title, type, date, description
- certificate (file path)
- status (pending/approved/rejected)
- points, rejectionReason
- approvedBy (ref User)

### Project
- title, description, problem, solution
- techStack, features
- screenshots, githubLink, liveLink
- workflow, challenges, futureImprovements
- createdBy (ref User)
- isPublished

---

## 🛠️ Technology Stack

### Backend
- **Node.js** - JavaScript runtime
- **Express.js** - Web framework
- **MongoDB** - NoSQL database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **Multer** - File uploads
- **bcryptjs** - Password hashing

### Frontend
- **React.js** - UI library
- **React Router** - Navigation
- **Axios** - HTTP client
- **Tailwind CSS** - Styling
- **Recharts** - Charts
- **React Icons** - Icons

---

## 📝 Demo Credentials

After seeding (create demo data):
```
Student Account:
Email: student@example.com
Password: password

Admin Account:
Email: admin@example.com
Password: password
```

---

## 🚀 Deployment

### Backend (Heroku)
```bash
cd server
heroku login
heroku create your-app-name
git push heroku main
```

### Frontend (Vercel)
```bash
cd client
npm run build
vercel --prod
```

---

## 🐛 Common Issues

### MongoDB Connection Error
- Ensure MongoDB is running locally or MongoDB Atlas is accessible
- Check MONGODB_URI in .env

### CORS Issues
- Backend CORS is configured for localhost:3000
- Update CLIENT_URL in server .env for production

### Port Already in Use
- Backend: Change PORT in .env
- Frontend: Set PORT=3001 npm start

---

## 📚 Additional Resources

- [Express.js Documentation](https://expressjs.com/)
- [React Documentation](https://react.dev/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Tailwind CSS](https://tailwindcss.com/)

---

## 👨‍💻 Development Tips

1. **Hot Reload**: Frontend has hot reload, backend requires nodemon
2. **Testing API**: Use Postman or Insomnia
3. **Database**: Use MongoDB Compass for visual database management
4. **Logging**: Check console for errors

---

## 📄 License

This project is open source and available under the MIT License.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

---

**Built with ❤️ using MERN Stack**
