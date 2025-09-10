# Full Stack Application

A modern full-stack web application with a Node.js/Express backend and Next.js frontend.

## 🚀 Features

### Backend (Node.js/Express)
- RESTful API with Express.js
- CORS enabled for frontend communication
- Security middleware with Helmet
- Request logging with Morgan
- User management endpoints
- Post management endpoints
- Error handling middleware
- Health check endpoint

### Frontend (Next.js)
- Modern React with TypeScript
- Tailwind CSS for styling
- Responsive design
- User management interface
- Post management interface
- Real-time data fetching
- Error handling and loading states

## 📁 Project Structure

```
├── backend/
│   ├── routes/
│   │   ├── users.js      # User API endpoints
│   │   └── posts.js      # Post API endpoints
│   ├── config.js         # Configuration settings
│   ├── package.json      # Backend dependencies
│   └── server.js         # Main server file
├── frontend/
│   ├── src/
│   │   └── app/
│   │       ├── users/    # User pages
│   │       ├── posts/    # Post pages
│   │       └── page.tsx  # Home page
│   ├── package.json      # Frontend dependencies
│   └── next.config.js    # Next.js configuration
└── README.md
```

## 🛠️ Setup Instructions

### Prerequisites
- Node.js (v18 or higher)
- npm or yarn

### Backend Setup

1. Navigate to the backend directory:
   ```bash
   cd backend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

   The backend will be available at `http://localhost:5001`

### Frontend Setup

1. Navigate to the frontend directory:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

   The frontend will be available at `http://localhost:3000`

## 🚦 Running the Application

### Option 1: Run Both Servers Separately

1. **Terminal 1 - Backend:**
   ```bash
   cd backend
   npm run dev
   ```

2. **Terminal 2 - Frontend:**
   ```bash
   cd frontend
   npm run dev
   ```

### Option 2: Run from Root Directory

1. **Backend:**
   ```bash
   cd backend && npm run dev &
   ```

2. **Frontend:**
   ```bash
   cd frontend && npm run dev
   ```

## 📡 API Endpoints

### Users
- `GET /api/users` - Get all users
- `GET /api/users/:id` - Get user by ID
- `POST /api/users` - Create new user
- `PUT /api/users/:id` - Update user
- `DELETE /api/users/:id` - Delete user

### Posts
- `GET /api/posts` - Get all posts
- `GET /api/posts/:id` - Get post by ID
- `POST /api/posts` - Create new post
- `PUT /api/posts/:id` - Update post
- `DELETE /api/posts/:id` - Delete post

### Health Check
- `GET /api/health` - API health status

## 🎯 Usage

1. **Home Page**: View overview of users and posts
2. **Users Page**: Manage users (view, add, edit, delete)
3. **Posts Page**: Manage posts (view, add, edit, delete)
4. **Add User**: Create new user accounts
5. **Add Post**: Create new blog posts

## 🔧 Development

### Backend Development
- Uses nodemon for auto-restart during development
- Environment variables can be configured in `config.js`
- Add new routes in the `routes/` directory
- Middleware can be added in `server.js`

### Frontend Development
- Hot reload enabled for development
- TypeScript for type safety
- Tailwind CSS for styling
- Pages are in the `src/app/` directory

## 🚀 Production Build

### Backend
```bash
cd backend
npm start
```

### Frontend
```bash
cd frontend
npm run build
npm start
```

## 🐛 Troubleshooting

### Common Issues

1. **Port already in use:**
   - Backend: Change PORT in `backend/config.js`
   - Frontend: Use `npm run dev -- -p 3001`

2. **CORS errors:**
   - Ensure backend is running on port 5001
   - Check CORS configuration in `backend/server.js`

3. **API connection failed:**
   - Verify backend server is running
   - Check if port 5001 is accessible
   - Look at browser console for detailed errors

### Health Checks

- Backend health: `http://localhost:5001/api/health`
- Frontend: `http://localhost:3000`

## 📝 Next Steps

1. Add database integration (MongoDB, PostgreSQL, etc.)
2. Implement user authentication
3. Add data validation
4. Set up testing
5. Add environment configuration
6. Implement real-time features
7. Add API documentation

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License.
# quest-test
