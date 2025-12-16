# FastAPI Social Media Application

A modern FastAPI-based social media application with user authentication, image/video upload, and feed functionality.

## Features

- 🔐 **User Authentication** - JWT-based authentication using FastAPI Users
- 📸 **Media Upload** - Upload images and videos with ImageKit integration
- 📱 **Social Feed** - View posts from all users in chronological order
- 👤 **User Management** - User registration, login, password reset, and profile management
- 🔒 **Protected Routes** - Secure endpoints with authentication
- 🗄️ **Database** - SQLite database with SQLAlchemy ORM

## Tech Stack

- **FastAPI** - Modern, fast web framework for building APIs
- **FastAPI Users** - Authentication and user management
- **SQLAlchemy** - SQL toolkit and ORM
- **ImageKit** - Image and video hosting service
- **SQLite** - Lightweight database
- **Uvicorn** - ASGI server

## Prerequisites

- Python 3.13 or higher
- ImageKit account (for media uploads)

## Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd fastapi
   ```

2. **Create a virtual environment** (recommended)
   ```bash
   python -m venv venv
   
   # On Windows
   venv\Scripts\activate
   
   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**
   ```bash
   pip install -e .
   ```

4. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   SECRET=your-secret-key-here
   IMAGEKIT_PUBLIC_KEY=your-imagekit-public-key
   IMAGEKIT_PRIVATE_KEY=your-imagekit-private-key
   IMAGEKIT_URL_ENDPOINT=your-imagekit-url-endpoint
   ```

## Running the Application

1. **Start the server**
   ```bash
   python main.py
   ```
   
   Or using uvicorn directly:
   ```bash
   uvicorn app.app:app --reload --host 0.0.0.0 --port 8000
   ```

2. **Access the API**
   - API: http://localhost:8000
   - Interactive API docs: http://localhost:8000/docs
   - Alternative docs: http://localhost:8000/redoc

## API Endpoints

### Authentication

- `POST /auth/register` - Register a new user
- `POST /auth/jwt/login` - Login and get JWT token
- `POST /auth/forgot-password` - Request password reset
- `POST /auth/reset-password` - Reset password with token
- `POST /auth/request-verify-token` - Request email verification
- `POST /auth/verify` - Verify email with token

### Users

- `GET /users/me` - Get current user profile
- `PATCH /users/me` - Update current user profile

### Posts

- `POST /upload` - Upload an image or video (requires authentication)
  - Body: `multipart/form-data`
    - `file`: Image or video file
    - `Caption`: Optional caption text
  
- `GET /feed` - Get all posts in reverse chronological order (requires authentication)
  
- `DELETE /posts/{post_id}/` - Delete a post (requires authentication, owner only)

## Usage Examples

### Register a User

```bash
curl -X POST "http://localhost:8000/auth/register" \
  -H "Content-Type: application/json" \
  -d '{
    "email": "user@example.com",
    "password": "securepassword123"
  }'
```

### Login

```bash
curl -X POST "http://localhost:8000/auth/jwt/login" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "username=user@example.com&password=securepassword123"
```

### Upload a Post (with authentication)

```bash
curl -X POST "http://localhost:8000/upload" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN" \
  -F "file=@/path/to/image.jpg" \
  -F "Caption=My first post!"
```

### Get Feed

```bash
curl -X GET "http://localhost:8000/feed" \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## Project Structure

```
fastapi/
├── app/
│   ├── app.py          # Main FastAPI application and routes
│   ├── db.py           # Database models and session management
│   ├── user.py         # User authentication configuration
│   ├── schema.py       # Pydantic schemas
│   └── image.py        # ImageKit configuration
├── main.py             # Application entry point
├── pyproject.toml      # Project dependencies
├── .gitignore          # Git ignore rules
└── README.md           # This file
```

## Database

The application uses SQLite by default. The database file (`test.db`) is created automatically on first run.

### Models

- **User** - User accounts with authentication fields
- **Post** - Posts with images/videos, captions, and metadata

## Security

- JWT tokens for authentication
- Password hashing with bcrypt
- Protected routes require valid authentication
- Users can only delete their own posts

## Development

The application runs in development mode with auto-reload enabled. SQL queries are logged to the console for debugging.

## License

This project is open source and available under the MIT License.

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

