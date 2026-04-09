# Todo App

A simple Node.js todo application with user authentication and task management.

## Features

- User registration and login
- Create, view, update, and delete tasks
- Task states: pending, completed, deleted
- Filter tasks by status
- Responsive UI with Bootstrap
- MongoDB database
- Error handling and logging

## Prerequisites

- Node.js (v14 or higher)
- MongoDB (local or cloud instance)

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd todo-app
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory:
   ```
   PORT=3000
   MONGODB_URI=mongodb://localhost:27017/todoapp
   SESSION_SECRET=your-secret-key-here
   NODE_ENV=development
   ```

4. Start MongoDB (if running locally)

5. Run the application:
   ```bash
   npm start
   ```

   For development with auto-restart:
   ```bash
   npm run dev
   ```

6. Open your browser and navigate to `http://localhost:3000`

## Testing

Run tests with:
```bash
npm test
```

## Project Structure

```
todo-app/
├── config/
│   ├── database.js      # Database connection
│   └── passport.js      # Authentication configuration
├── middleware/
│   └── auth.js          # Authentication middleware
├── models/
│   ├── User.js          # User model
│   └── Task.js          # Task model
├── public/              # Static files (CSS, JS, images)
├── routes/
│   ├── auth.js          # Authentication routes
│   └── tasks.js         # Task management routes
├── tests/
│   ├── user.test.js     # User model tests
│   └── task.test.js     # Task model tests
├── views/               # EJS templates
│   ├── auth/
│   │   ├── login.ejs
│   │   └── signup.ejs
│   ├── tasks/
│   │   ├── index.ejs
│   │   └── new.ejs
│   ├── 404.ejs
│   └── error.ejs
├── .env                 # Environment variables
├── package.json
├── server.js            # Main application file
├── ER_DIAGRAM.md        # Entity Relationship Diagram
└── README.md
```

## API Endpoints

### Authentication
- `GET /auth/login` - Login page
- `POST /auth/login` - Login
- `GET /auth/signup` - Signup page
- `POST /auth/signup` - Signup
- `GET /auth/logout` - Logout

### Tasks
- `GET /tasks` - List tasks (with optional ?status=pending|completed filter)
- `GET /tasks/new` - New task form
- `POST /tasks` - Create task
- `PATCH /tasks/:id/status` - Update task status
- `DELETE /tasks/:id` - Delete task

## Deployment to Render

1. Create a Render account and connect your GitHub repository

2. Create a new Web Service

3. Configure the service:
   - **Runtime**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`

4. Add environment variables in Render dashboard:
   - `MONGODB_URI`: Your MongoDB connection string
   - `SESSION_SECRET`: A secure random string
   - `NODE_ENV`: production

5. For MongoDB, you can use:
   - MongoDB Atlas (cloud)
   - Or any other MongoDB hosting service

6. Deploy the application

## Technologies Used

- **Backend**: Node.js, Express.js
- **Database**: MongoDB with Mongoose
- **Authentication**: Passport.js with local strategy
- **Frontend**: EJS templates, Bootstrap 5
- **Security**: bcryptjs for password hashing
- **Logging**: Morgan
- **Testing**: Jest
- **Session Management**: express-session

## Security Features

- Password hashing with bcrypt
- Session-based authentication
- Input validation
- CSRF protection (via sessions)
- Secure headers

## Error Handling

- Global error handler for unhandled errors
- Local error handling in routes
- User-friendly error messages
- Development vs production error displays

## Logging

- HTTP request logging with Morgan
- Error logging to console
- Structured log format

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

## License

This project is licensed under the ISC License.