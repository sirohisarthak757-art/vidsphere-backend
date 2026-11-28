# VidSphere Backend

A modular, production-structured RESTful backend API for a video streaming and social media platform built with **Node.js**, **Express.js**, and **MongoDB**.

## Tech Stack
- **Runtime & Framework:** Node.js, Express.js
- **Database & ODM:** MongoDB, Mongoose
- **Authentication & Security:** JWT (Access & Refresh Tokens), HTTP-only Cookies, bcrypt, CORS
- **Media Handling:** Multer, Cloudinary

## Key Features
- **Authentication & Authorization:** User registration, login, logout, password management, and route protection using JWT access/refresh tokens in HTTP-only cookies.
- **Relational Data Modeling:** Structured Mongoose schemas with references across users, videos, comments, likes, playlists, subscriptions, and tweets.
- **Media Upload Pipeline:** Multipart file parsing with Multer and cloud media storage via Cloudinary for avatars, cover images, and videos.
- **Centralized Error & Response Handling:** Custom `ApiError`, `ApiResponse`, and `asyncHandler` wrappers for consistent API contracts and clean debugging.

## Project Structure
```text
src/
├── controllers/   # Request handling and business logic
├── db/            # MongoDB connection setup
├── middlewares/   # JWT auth and Multer file upload middleware
├── models/        # Mongoose schemas (User, Video, Comment, Like, Playlist, Subscription, Tweet)
├── routes/        # Modular Express route definitions
├── utils/         # Custom error/response classes, async wrapper, Cloudinary utility
├── app.js         # Express app and middleware configuration
└── index.js       # Server entry point
```
