# Professional Social Media App

A full-stack social media application built with modern technologies, featuring real-time messaging, media sharing, and comprehensive social features.

## 🚀 Features

### Backend Features
- **Authentication & Authorization**
  - JWT-based authentication with refresh tokens
  - Role-based access control (User, Admin, Moderator)
  - Email verification and password reset
  - Account lockout protection
  - Two-factor authentication support

- **User Management**
  - User profiles with customizable information
  - Profile and cover photo uploads
  - Follow/unfollow system with privacy controls
  - User blocking and reporting
  - User suggestions algorithm

- **Posts & Content**
  - Create posts with text, images, videos, and audio
  - Media upload to Cloudinary (base64)
  - Post visibility controls (public, followers, private)
  - Like, save, and share functionality
  - Hashtag and mention support
  - Post scheduling
  - Content reporting and moderation

- **Comments System**
  - Nested comments with reply support
  - Comment likes and reactions
  - Comment pinning for post authors
  - Comment reporting

- **Real-time Features**
  - Socket.IO integration for real-time updates
  - Live messaging with typing indicators
  - Real-time notifications
  - Online status tracking
  - Live streaming support

- **Messaging System**
  - Direct messaging between users
  - Group chat functionality
  - Media sharing in chats
  - Message read receipts
  - Chat participant management

- **Notifications**
  - Real-time push notifications
  - Email notifications
  - Notification preferences
  - Notification categories and priorities

- **Admin Panel**
  - User management and moderation
  - Content moderation tools
  - Analytics and reporting
  - System settings management
  - Report handling

- **Additional Features**
  - Automated cron jobs for maintenance
  - Email service integration
  - File upload with validation
  - Search functionality
  - Trending hashtags
  - Data analytics

### Frontend Features (In Progress)
- **Modern React Setup**
  - React 19 with Vite
  - TailwindCSS + DaisyUI for styling
  - React Query for data fetching
  - Zustand for state management
  - React Router for navigation

- **Authentication System**
  - Login/Register forms
  - Protected routes
  - Auth state management
  - Token refresh handling

- **Real-time Integration**
  - Socket.IO client setup
  - Real-time notifications
  - Live messaging
  - Online status indicators

## 🛠 Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: JWT
- **Real-time**: Socket.IO
- **File Storage**: Cloudinary
- **Email**: Nodemailer
- **Validation**: Express Validator
- **Security**: Helmet, CORS, Rate Limiting
- **Task Scheduling**: Node-cron

### Frontend
- **Framework**: React 19
- **Build Tool**: Vite
- **Styling**: TailwindCSS + DaisyUI
- **State Management**: Zustand
- **Data Fetching**: TanStack Query (React Query)
- **Routing**: React Router
- **Forms**: React Hook Form + Zod
- **Notifications**: React Hot Toast
- **Real-time**: Socket.IO Client
- **Animations**: Framer Motion

## 📁 Project Structure

```
Social Media App/
├── backend/
│   ├── config/
│   │   ├── database.js
│   │   └── cloudinary.js
│   ├── controllers/
│   │   ├── authController.js
│   │   ├── userController.js
│   │   ├── postController.js
│   │   ├── commentController.js
│   │   ├── notificationController.js
│   │   ├── chatController.js
│   │   └── adminController.js
│   ├── middleware/
│   │   ├── auth.js
│   │   ├── errorHandler.js
│   │   ├── notFound.js
│   │   └── validation.js
│   ├── models/
│   │   ├── User.js
│   │   ├── Post.js
│   │   ├── Comment.js
│   │   ├── Notification.js
│   │   └── Chat.js
│   ├── routes/
│   │   ├── auth.js
│   │   ├── user.js
│   │   ├── post.js
│   │   ├── comment.js
│   │   ├── notification.js
│   │   ├── chat.js
│   │   └── admin.js
│   ├── socket/
│   │   └── socketHandlers.js
│   ├── utils/
│   │   ├── jwt.js
│   │   ├── helpers.js
│   │   ├── email.js
│   │   └── cronJobs.js
│   └── server.js
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── ui/
│   │   │   ├── layout/
│   │   │   └── forms/
│   │   ├── pages/
│   │   ├── hooks/
│   │   │   ├── useAuth.js
│   │   │   └── useSocket.js
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── store/
│   │   │   ├── authStore.js
│   │   │   └── socketStore.js
│   │   ├── utils/
│   │   │   └── helpers.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
├── package.json
├── .env
└── README.md
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v18 or higher)
- MongoDB database
- Cloudinary account
- Email service (Gmail, SendGrid, etc.)

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd social-media-app
   ```

2. **Install dependencies**
   ```bash
   npm run install-all
   ```

3. **Environment Setup**
   - Copy `.env.example` to `.env`
   - Fill in your environment variables:
     - MongoDB connection string
     - JWT secret
     - Cloudinary credentials
     - Email service credentials

4. **Start the application**
   ```bash
   # Development mode (both backend and frontend)
   npm run dev
   
   # Backend only
   npm run server
   
   # Frontend only
   npm run client
   ```

### Environment Variables

```env
# Server Configuration
PORT=9000
NODE_ENV=development

# Database
MONGODB_URI=your_mongodb_connection_string

# JWT
JWT_SECRET=your_jwt_secret
JWT_EXPIRE=7d

# CORS
CLIENT_URL=http://localhost:5173
CORS_ORIGIN=http://localhost:5173

# Cloudinary
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Email
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_USER=your_email
EMAIL_PASS=your_app_password

# Admin
ADMIN_REGISTRATION_KEY=your_admin_key
ADMIN_NAME=Admin Name
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=admin_password
```

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/logout` - Logout user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/me` - Update profile
- `PUT /api/auth/change-password` - Change password
- `POST /api/auth/forgot-password` - Request password reset
- `POST /api/auth/reset-password/:token` - Reset password

### User Endpoints
- `GET /api/users/:identifier` - Get user profile
- `GET /api/users/search` - Search users
- `POST /api/users/:id/follow` - Follow/unfollow user
- `GET /api/users/:id/followers` - Get user followers
- `GET /api/users/:id/following` - Get user following

### Post Endpoints
- `GET /api/posts` - Get posts feed
- `POST /api/posts` - Create new post
- `GET /api/posts/:id` - Get single post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post
- `POST /api/posts/:id/like` - Like/unlike post
- `POST /api/posts/:id/save` - Save/unsave post

### Real-time Events
- `new-notification` - New notification received
- `new-message` - New chat message
- `user-typing` - User started typing
- `user-stopped-typing` - User stopped typing
- `post-like-updated` - Post like status changed

## 🔧 Development

### Backend Development
- Models use Mongoose with comprehensive validation
- Controllers follow RESTful conventions
- Middleware for authentication, validation, and error handling
- Socket.IO for real-time features
- Cron jobs for automated tasks

### Frontend Development
- Component-based architecture
- Custom hooks for reusable logic
- Zustand for state management
- React Query for server state
- TailwindCSS for styling

## 🚀 Deployment

### Backend Deployment
1. Set production environment variables
2. Build and deploy to your preferred platform (Heroku, AWS, etc.)
3. Ensure MongoDB and Cloudinary are configured

### Frontend Deployment
1. Build the frontend: `npm run build`
2. Deploy to static hosting (Vercel, Netlify, etc.)
3. Update API URLs in environment variables

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.

## 🆘 Support

For support, email support@example.com or create an issue in the repository.

---

## 🎯 Next Steps

### Immediate Tasks
1. Complete frontend components (Login, Register, Dashboard, etc.)
2. Implement post creation and feed components
3. Build chat interface
4. Create admin dashboard
5. Add mobile responsiveness
6. Implement push notifications
7. Add comprehensive testing
8. Performance optimization
9. Security enhancements
10. Documentation completion

### Future Enhancements
- Mobile app (React Native)
- Advanced analytics
- AI-powered content recommendations
- Video calling integration
- Story features
- Live streaming
- E-commerce integration
- Multi-language support
- Advanced moderation tools
- API rate limiting improvements# SOCIAL_LIFE
